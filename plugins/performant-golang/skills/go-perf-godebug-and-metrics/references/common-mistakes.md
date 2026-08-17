# Common GODEBUG & runtime/metrics Mistakes
## Contents

- [1. Polling runtime.ReadMemStats on a timer](#1-polling-runtimereadmemstats-on-a-timer)
- [2. Hardcoding the deprecated /gc/pauses:seconds](#2-hardcoding-the-deprecated-gcpausesseconds)
- [3. Hardcoding metric names instead of discovering with All()](#3-hardcoding-metric-names-instead-of-discovering-with-all)
- [4. Mishandling a histogram metric as a scalar](#4-mishandling-a-histogram-metric-as-a-scalar)
- [5. Computing allocation rate from a single read](#5-computing-allocation-rate-from-a-single-read)
- [6. Reaching for allocfreetrace to find allocations](#6-reaching-for-allocfreetrace-to-find-allocations)
- [7. Typo'd or wrong-layer GODEBUG setting](#7-typod-or-wrong-layer-godebug-setting)
- [8. Confusing a GODEBUG compatibility toggle with a trace knob](#8-confusing-a-godebug-compatibility-toggle-with-a-trace-knob)
- [9. Re-implementing memstats/Go metrics instead of expvar/the Go collector](#9-re-implementing-memstatsgo-metrics-instead-of-expvarthe-go-collector)


Anti-patterns in LLM-generated Go runtime-observability code — reading the wrong stat with the wrong
tool, polling a stop-the-world API, hardcoding a deprecated metric, or mangling a GODEBUG setting.
Each has a wrong/right contrast and a primary-source citation. RIGHT examples build clean under
`gofmt`, `go vet`, and `go test` on Go 1.25 / 1.26. The skill (`go-perf-godebug-and-metrics`) owns
*what to look at*; acting on the reading routes to `go-perf-gc-tuning` / `go-perf-goroutines-scheduler`.

---

## 1. Polling `runtime.ReadMemStats` on a timer

**The problem:** Asked to "track heap usage," the model loops `runtime.ReadMemStats` on a ticker.
That call **stops the world** every time — its implementation opens with
`stw := stopTheWorld(stwReadMemStats)` ([mstats.go](https://github.com/golang/go/blob/master/src/runtime/mstats.go)) —
so a 1 Hz scrape injects a global pause once a second across the whole process.

```go
// WRONG — a global STW pause on every scrape
var m runtime.MemStats
for range time.Tick(time.Second) {
	runtime.ReadMemStats(&m) // stops the world each call
	gauge.Set(float64(m.HeapAlloc))
}

// RIGHT — runtime/metrics is the general, non-STW replacement; reuse the slice
samples := []metrics.Sample{{Name: "/memory/classes/heap/objects:bytes"}}
for range time.Tick(time.Second) {
	metrics.Read(samples)
	gauge.Set(float64(samples[0].Value.Uint64()))
}
```

*Source: [mstats.go ReadMemStats](https://github.com/golang/go/blob/master/src/runtime/mstats.go); [runtime/metrics](https://pkg.go.dev/runtime/metrics). Depth: SKILL §4–5.*

---

## 2. Hardcoding the deprecated `/gc/pauses:seconds`

**The problem:** The model reads GC pauses from `/gc/pauses:seconds`, whose description now reads
*"Deprecated. Prefer the identical `/sched/pauses/total/gc:seconds`."*
([description.go](https://github.com/golang/go/blob/master/src/runtime/metrics/description.go)).

```go
// WRONG — deprecated name
s := []metrics.Sample{{Name: "/gc/pauses:seconds"}}

// RIGHT — the identical successor; /sched/pauses/stopping/gc:seconds is the stop-only subset
s := []metrics.Sample{{Name: "/sched/pauses/total/gc:seconds"}}
metrics.Read(s)
h := s[0].Value.Float64Histogram() // Buckets + Counts → p99 GC pause
```

*Source: [description.go](https://github.com/golang/go/blob/master/src/runtime/metrics/description.go). Depth: SKILL §4. Methodology: `go-perf-tail-latency`.*

---

## 3. Hardcoding metric names instead of discovering with `All()`

**The problem:** A hardcoded name that does not exist on the running Go version yields a
`KindBad` value, and the model reads it as zero. `metrics.All()` lists exactly what *this* runtime
supports; iterate it (or guard on `Kind`) so a renamed/absent metric is caught, not silently zeroed.

```go
// WRONG — assumes the name exists; silently KindBad on an older/newer runtime
s := []metrics.Sample{{Name: "/sched/latency:seconds"}} // typo: latencies, not latency
metrics.Read(s)
_ = s[0].Value.Float64Histogram() // panics: value is KindBad, not a histogram

// RIGHT — build the sample set from the runtime's own catalog
want := map[string]bool{"/sched/latencies:seconds": true}
var samples []metrics.Sample
for _, d := range metrics.All() {
	if want[d.Name] {
		samples = append(samples, metrics.Sample{Name: d.Name})
	}
}
metrics.Read(samples)
```

*Source: [runtime/metrics](https://pkg.go.dev/runtime/metrics) (All, KindBad). Depth: SKILL §4.*

---

## 4. Mishandling a histogram metric as a scalar

**The problem:** The model calls `.Float64()` (or `.Uint64()`) on a `KindFloat64Histogram` metric like
`/sched/latencies:seconds` or `/sched/pauses/total/gc:seconds`. The right value is a distribution with
`Buckets` and `Counts`; reading it as a scalar panics or discards the whole tail.

```go
// WRONG — a histogram is not a single number
s := []metrics.Sample{{Name: "/sched/latencies:seconds"}}
metrics.Read(s)
fmt.Println(s[0].Value.Float64()) // panics: kind is KindFloat64Histogram

// RIGHT — Buckets[i]..Buckets[i+1] holds Counts[i] samples; compute a quantile
h := s[0].Value.Float64Histogram()
var total uint64
for _, c := range h.Counts {
	total += c
}
```

*Source: [runtime/metrics](https://pkg.go.dev/runtime/metrics) (Float64Histogram). Depth: SKILL §4.*

---

## 5. Computing allocation *rate* from a single read

**The problem:** `/gc/heap/allocs:bytes` is **cumulative** ("Cumulative sum of memory allocated to the
heap by the application" — [description.go](https://github.com/golang/go/blob/master/src/runtime/metrics/description.go)).
A single sample is a since-startup total, not a rate. The dominant GC lever is allocation *rate*, which
is the **slope** between two reads — so you must subtract two samples over a known interval.

```text
# WRONG — "allocs is 4.2 GB, that's the allocation rate"   (no: that's lifetime total)

# RIGHT — rate = (allocs(t2) - allocs(t1)) / (t2 - t1)
read /gc/heap/allocs:bytes at t1 and t2; the delta over the interval is bytes/sec
```

*Source: [description.go](https://github.com/golang/go/blob/master/src/runtime/metrics/description.go) (Cumulative flag). Depth: SKILL §4. Act: `go-perf-gc-tuning`.*

---

## 6. Reaching for `allocfreetrace` to find allocations

**The problem:** The model suggests `GODEBUG=allocfreetrace=1` to find what allocates. That knob —
which emitted a stack trace on *every* allocation and free — is removed from the modern runtime (absent
from `src/runtime/extern.go` and `src/runtime/*.go` in the Go 1.26 tree) and was never viable in
production anyway. Allocation questions belong to a heap profile or the execution tracer.

```sh
# WRONG — removed knob; even when it existed it traced every alloc (astronomical overhead)
GODEBUG=allocfreetrace=1 ./server

# RIGHT — a heap profile attributes allocations by call site, cheaply
go tool pprof -alloc_space http://localhost:6060/debug/pprof/heap
```

*Source: SKILL §2 (grep of the Go 1.26 runtime tree). Routes: `go-perf-pprof-profiling`, `go-perf-execution-tracer`.*

---

## 7. Typo'd or wrong-layer GODEBUG setting

**The problem:** "Unrecognized settings in the `GODEBUG` environment variable are ignored"
([godebug](https://go.dev/doc/godebug)). A misspelled key (`gctrac=1`, `schedtrace=1000ms`) produces no
error and no output — the model concludes "GC tracing shows nothing" when tracing never turned on.
`schedtrace` takes a bare integer count of **milliseconds**, not a duration string.

```sh
# WRONG — silently ignored; no trace ever prints
GODEBUG=gctrac=1 ./server
GODEBUG=schedtrace=1000ms ./server   # value must be a bare integer (ms)

# RIGHT
GODEBUG=gctrace=1 ./server
GODEBUG=schedtrace=1000 ./server     # one scheduler line every 1000 ms
```

*Source: [godebug](https://go.dev/doc/godebug); [runtime](https://pkg.go.dev/runtime#hdr-Environment_Variables). Depth: SKILL §1–2.*

---

## 8. Confusing a GODEBUG compatibility toggle with a trace knob

**The problem:** The model treats `containermaxprocs` (a compatibility toggle for the Go 1.25
container-aware `GOMAXPROCS`, `{Name: "containermaxprocs", … Changed: 25}` —
[godebugs/table.go](https://github.com/golang/go/blob/master/src/internal/godebugs/table.go)) as if it
emitted a trace, or sets a *trace* knob like `gctrace` in `go.mod`'s `godebug` directive where it has no
effect. Compatibility toggles have go.mod-derived defaults and a `/godebug/non-default-behavior/*:events`
counter; trace knobs are environment-only stderr instrumentation.

```text
# WRONG — gctrace in a go.mod godebug directive (trace knobs are not compatibility settings)
godebug ( gctrace=1 )

# RIGHT — compatibility toggle belongs in go.mod / //go:debug; trace knob belongs in the env
//  go.mod:        godebug ( containermaxprocs=0 )
//  at run time:   GODEBUG=gctrace=1 ./server
```

*Source: [godebug](https://go.dev/doc/godebug); [godebugs/table.go](https://github.com/golang/go/blob/master/src/internal/godebugs/table.go). Depth: SKILL §1.*

---

## 9. Re-implementing `memstats`/Go metrics instead of `expvar`/the Go collector

**The problem:** The model hand-rolls gauges that mirror runtime fields. `expvar` already publishes
`cmdline` and `memstats` at `/debug/vars` on import ([expvar](https://pkg.go.dev/expvar)), and the
Prometheus client's `GoCollector` already sources `/gc/*` and `/sched/*` from `runtime/metrics`. Bridge,
don't reinvent — and don't expose the endpoint publicly.

```go
// WRONG — manual gauge that duplicates a metric the runtime already exports
heap := expvar.NewInt("heap_bytes")
go func() {
	var m runtime.MemStats
	for range time.Tick(time.Second) {
		runtime.ReadMemStats(&m) // STW, and redundant
		heap.Set(int64(m.HeapAlloc))
	}
}()

// RIGHT — publish straight from runtime/metrics via expvar.Func (lazy, non-STW)
expvar.Publish("heap_objects_bytes", expvar.Func(func() any {
	s := []metrics.Sample{{Name: "/memory/classes/heap/objects:bytes"}}
	metrics.Read(s)
	return s[0].Value.Uint64()
}))
```

*Source: [expvar](https://pkg.go.dev/expvar); [runtime/metrics](https://pkg.go.dev/runtime/metrics). Depth: SKILL §6.*
