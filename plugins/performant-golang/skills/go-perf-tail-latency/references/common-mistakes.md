# Common Tail-Latency Mistakes
## Contents

- [1. Reporting the mean (or median) for a latency SLO](#1-reporting-the-mean-or-median-for-a-latency-slo)
- [2. Trusting a closed-loop load generator's tail (coordinated omission)](#2-trusting-a-closed-loop-load-generators-tail-coordinated-omission)
- [3. Averaging percentiles across instances or time](#3-averaging-percentiles-across-instances-or-time)
- [4. Tuning GOGC/GOMEMLIMIT before cutting the allocation rate](#4-tuning-gogcgomemlimit-before-cutting-the-allocation-rate)
- [5. Blaming the stop-the-world pause for the tail](#5-blaming-the-stop-the-world-pause-for-the-tail)
- [6. Ignoring scheduler latency (the off-CPU stall)](#6-ignoring-scheduler-latency-the-off-cpu-stall)
- [7. A huge allocation / pointer-heavy heap that lengthens the GC scan](#7-a-huge-allocation-pointer-heavy-heap-that-lengthens-the-gc-scan)
- [8. Trying to catch a p999 spike with a periodic sampler](#8-trying-to-catch-a-p999-spike-with-a-periodic-sampler)


Anti-patterns in LLM-generated Go latency work — the failures that make a p99 number wrong, or that
optimize the wrong lever. Each has a wrong/right contrast and a primary-source citation. The skill
(`go-perf-tail-latency`) owns the methodology; this file holds the recurring failures. RIGHT examples
build clean under `gofmt` and `go vet` on Go 1.26. GC knob detail lives in `go-perf-gc-tuning`; the
tracer/flight recorder in `go-perf-execution-tracer`; contention profiles in
`go-perf-block-mutex-profiles`.

---

## 1. Reporting the mean (or median) for a latency SLO

**The problem:** Asked "how fast is the service," the model reports an average. Latency "is a product
of the moment-to-moment execution of the program and not just an aggregation of costs"
([GC guide](https://go.dev/doc/gc-guide)) — the mean buries the heavy right tail that GC, scheduling,
and contention create, and a user session that fans out to many backend calls feels the *slowest* one,
not the average.

```text
# WRONG — "average latency is 4ms, we're fast"
#   the mean is dominated by the fast majority; the p999 that users hit is 2.1s

# RIGHT — report the tail; a fan-out page is as slow as its slowest call
#   p50 = 3ms   p99 = 380ms   p999 = 2.1s   ← optimize and SLO against these
```

*Source: [GC guide](https://go.dev/doc/gc-guide), Latency. Depth: SKILL §1.*

---

## 2. Trusting a closed-loop load generator's tail (coordinated omission)

**The problem:** The model load-tests with a client that sends a request, waits for the response, then
sends the next. That client *coordinates* with the server: during a stall it issues nothing, so it
records one slow sample instead of the many requests a real arrival process would have queued behind
the stall. "Since each connection will only begin to send a request after receiving a response, high
latency responses result in the load generator coordinating with the server to avoid measurement
during high latency periods" ([wrk2](https://github.com/giltene/wrk2), Gil Tene).

```text
# WRONG — closed-loop: for each conn { send(); waitForResponse() }
#   a 2s stall records ONE 2s sample, omitting the ~hundreds that queued behind it
#   reported p99 = 9ms   ← off by orders of magnitude once the server struggles

# RIGHT — open-loop, constant rate, intended-start-time correction
wrk2 -R 5000 -t8 -c200 -d60s http://host/    # -R holds the rate through stalls; HdrHistogram
#   or: vegeta attack -rate=5000 -duration=60s   # fires at a fixed rate regardless of responses
#   reported p99 = 380ms   ← the tail the closed-loop client hid
```

wrk2 "measures response latency from the time the transmission *should* have occurred according to the
constant throughput configured for the run" ([wrk2](https://github.com/giltene/wrk2)).

*Source: [wrk2 README](https://github.com/giltene/wrk2). Depth: SKILL §2.*

---

## 3. Averaging percentiles across instances or time

**The problem:** The model has a p99 per machine (or per minute) and takes their arithmetic mean to get
a fleet/global p99. A percentile is a quantile of a distribution; the mean of two p99s is not the p99
of the combined traffic and can be wildly off when load is skewed.

```text
# WRONG — fleet_p99 = mean(host_a.p99, host_b.p99)        # meaningless
#         hour_p99  = mean(minute_1.p99 … minute_60.p99)  # also meaningless

# RIGHT — merge the underlying histograms, then read the quantile from the merge
#   HdrHistogram / runtime/metrics Float64Histogram values are additive: sum the
#   bucket counts across hosts/windows, then quantile the merged histogram.
```

*Source: SKILL §1, §3 (histograms are additive; quantiles are not). Depth: SKILL §3.*

---

## 4. Tuning GOGC/GOMEMLIMIT before cutting the allocation rate

**The problem:** Asked to "reduce GC pause latency," the model reaches first for `GOGC` or
`GOMEMLIMIT`. The dominant tail lever is **fewer allocations** → fewer GC cycles → fewer mark-assist
windows: "reducing GC frequency may also lead to latency improvements … not only [from] tuning
parameters, like increasing GOGC and/or the memory limit, but also … the optimizations [that cut
allocation]" ([GC guide](https://go.dev/doc/gc-guide)). The knob is lever 2; allocation is lever 1.

```text
# WRONG — first move is GOGC=300 / GOMEMLIMIT=… to "make the GC pause less"
#   the same allocation rate still triggers assists; the tax just relocates

# RIGHT — cut allocations first (escape analysis, sync.Pool, buffer reuse),
#         THEN give headroom with GOGC/GOMEMLIMIT if cycles are still too frequent
go build -gcflags=-m ./...     # find escapes  → go-perf-escape-analysis
#   then route GOGC/GOMEMLIMIT to go-perf-gc-tuning
```

*Source: [GC guide](https://go.dev/doc/gc-guide). Depth: SKILL §4 (lever 1 vs 2). Routes: `go-perf-gc-tuning`.*

---

## 5. Blaming the stop-the-world pause for the tail

**The problem:** The model assumes a Go latency spike is the GC's STW pause and goes hunting for pause
length. Go's collector "is not fully stop-the-world and does most of its work concurrently with the
application … primarily to reduce application latencies" ([GC guide](https://go.dev/doc/gc-guide)); the
STW parts are brief mark↔sweep transitions. The tail is far more often the **mark-assist tax** on
allocating goroutines and **scheduler latency** — `runtime.gcAssistAlloc` time ">5%" means "the
application is likely out-pacing the GC" ([GC guide](https://go.dev/doc/gc-guide)).

```text
# WRONG — "p999 spiked, it must be a long STW pause" → tune pause targets
#   Go STW is a brief transition; this rarely dominates

# RIGHT — look at the assist tax and scheduling first
go tool pprof cpu.prof   # is runtime.gcAssistAlloc >5% cumulative? → out-pacing the GC (lever 1)
#   read /sched/latencies:seconds for runnable-but-not-running stalls (lever 3)
```

*Source: [GC guide](https://go.dev/doc/gc-guide) (concurrent GC; gcAssistAlloc >5%). Depth: SKILL §4.*

---

## 6. Ignoring scheduler latency (the off-CPU stall)

**The problem:** The model collects a CPU profile, finds the handler cheap, and concludes the service
is fast — missing that goroutines are **runnable but not running**. `/sched/latencies:seconds` is the
"distribution of the time goroutines have spent in the scheduler in a runnable state before actually
running" ([runtime/metrics](https://pkg.go.dev/runtime/metrics)); a CPU profile is blind to this
off-CPU wait.

```go
// WRONG — only a CPU profile; concludes "handler is 200µs, we're fine"
//   meanwhile goroutines wait 40ms for a P under load — invisible to pprof

// RIGHT — read the scheduler-latency histogram and quantile it
s := []metrics.Sample{{Name: "/sched/latencies:seconds"}}
metrics.Read(s)
h := s[0].Value.Float64Histogram() // quantile h for p99 runnable→running wait
// a rising p99 here ⇒ GOMAXPROCS too low, too many goroutines, or long GC mark phases
```

*Source: [runtime/metrics](https://pkg.go.dev/runtime/metrics). Depth: SKILL §3, §4 (lever 3). Routes: `go-perf-execution-tracer`.*

---

## 7. A huge allocation / pointer-heavy heap that lengthens the GC scan

**The problem:** The model builds a hot structure as a large graph of pointers (e.g.
`map[K]*Big`, a slice of pointer-ful structs, a multi-MB buffer churned per request). The GC must scan
every pointer in the mark phase — "Pointer writes requiring additional work while the GC is in the
mark phase" and "Running goroutines must be suspended for their roots to be scanned" are both listed
latency sources ([GC guide](https://go.dev/doc/gc-guide)). Pointer-free data is skipped by the
scanner entirely.

```go
// WRONG — pointer-ful hot map: every entry is a pointer the GC must scan each cycle
var cache map[int64]*Record // millions of entries ⇒ long mark phase ⇒ tail spikes

// RIGHT — value layout + indices, so the backing array is pointer-free (no-scan)
var records []Record            // contiguous, pointer-free if Record has no pointers
var index map[int64]int         // key → slice index; the values never enter the scan set
```

*Source: [GC guide](https://go.dev/doc/gc-guide) (mark-phase scan cost). Depth: SKILL §4 (lever 5). Routes: `go-perf-allocator-internals`, `go-perf-struct-layout`.*

---

## 8. Trying to catch a p999 spike with a periodic sampler

**The problem:** To investigate a rare spike, the model runs a CPU profile or a periodic trace and
averages over a minute — washing the spike out. A p999 event is rare by definition; you must capture
the trace **at** the event. The execution tracer's **flight recorder** (`trace.FlightRecorder`, Go
1.25) keeps a sliding in-memory window and is snapshotted *after* the slow request fires.

```text
# WRONG — go tool pprof over 60s; the one bad request is 0.1% of samples → invisible

# RIGHT — flight recorder snapshots the trace OF the incident
#   keep a sliding trace window; on a slow-request event, write the snapshot
#   → you get the scheduler/GC timeline around the spike, not the calm after
```

Mechanism and API → `go-perf-execution-tracer`.

*Source: SKILL §3 (flight recorder). Routes: `go-perf-execution-tracer`.*
