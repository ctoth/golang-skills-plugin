# Common Methodology Mistakes
## Contents

- [1. Optimizing without measuring which resource is saturated](#1-optimizing-without-measuring-which-resource-is-saturated)
- [2. Reaching for a CPU profile to explain a latency or blocking problem](#2-reaching-for-a-cpu-profile-to-explain-a-latency-or-blocking-problem)
- [3. Trusting a single benchmark run as proof](#3-trusting-a-single-benchmark-run-as-proof)
- [4. Chasing a lone "significant" row in a large benchmark table](#4-chasing-a-lone-significant-row-in-a-large-benchmark-table)
- [5. Treating a microbenchmark win as a production win](#5-treating-a-microbenchmark-win-as-a-production-win)
- [6. Running CPU and memory profiling simultaneously and trusting both](#6-running-cpu-and-memory-profiling-simultaneously-and-trusting-both)
- [7. Benchmarking on an unpinned machine](#7-benchmarking-on-an-unpinned-machine)
- [8. Measuring average latency / coordinated omission in the load test](#8-measuring-average-latency-coordinated-omission-in-the-load-test)
- [9. No performance-regression gate in CI](#9-no-performance-regression-gate-in-ci)
- [10. Optimizing a cold path for a big percentage that moves nothing](#10-optimizing-a-cold-path-for-a-big-percentage-that-moves-nothing)


Methodology anti-patterns in LLM-generated Go performance work — the failures that happen *before* a
line of optimization is written: wrong tool, wrong sample size, wrong machine, wrong question. Each
has a wrong/right contrast and a primary-source citation. The skill (`go-perf-methodology`) owns the
decision layer; this file holds the depth on the recurring failures. RIGHT examples build clean under
`gofmt`, `go vet`, and `go test` on Go 1.26. Benchmark *mechanics* (the `b.Loop` loop, the sink/DCE
trap) live in `go-testing-advanced`; benchstat *flags* live in `go-perf-benchmarking-statistics`.

---

## 1. Optimizing without measuring which resource is saturated

**The problem:** Asked to "make it faster," the model jumps straight to rewriting a function without
asking *which resource is the bottleneck*. If the service is lock-bound or GC-bound, a CPU-side
rewrite moves nothing. Brendan Gregg's USE method checks "utilization, saturation, and errors" "for
every resource" and "solves about 80% of server issues with 5% of the effort"
([Gregg](https://www.brendangregg.com/usemethod.html)). The tell is **saturation** (queue depth), not
utilization — a CPU at 60% with a deep run queue is more bottlenecked than one at 100% with none.

```text
# WRONG — "the JSON encoder looks slow, let me hand-roll it"
#   (service is actually blocked on a mutex; CPU sits at 55%)

# RIGHT — walk USE first: which resource is saturated?
GODEBUG=schedtrace=1000 ./server   # runnable-queue depth → scheduler saturation?
go tool pprof http://host:6060/debug/pprof/mutex   # lock contention? (enable first)
#   → mutex profile shows 90% of wall time waiting on one lock; the encoder was never the problem
```

*Source: [The USE Method](https://www.brendangregg.com/usemethod.html). Depth: SKILL §3.*

---

## 2. Reaching for a CPU profile to explain a latency or blocking problem

**The problem:** The request is slow "sometimes," so the model collects a CPU profile and finds
nothing — because a CPU profile "determines where a program spends its time while actively consuming
CPU cycles (as opposed to while sleeping or waiting for I/O)" and is **blind to off-CPU waits**
([Diagnostics](https://go.dev/doc/diagnostics)). Latency, scheduling, and blocking are the execution
tracer's and block/mutex profiles' job; the tracer is for "poorly parallelized execution" while pprof
"is not great for" it, and vice versa ([Diagnostics](https://go.dev/doc/diagnostics)).

```sh
# WRONG — CPU profile for a tail-latency / "blocked somewhere" question
go test -bench=. -cpuprofile=cpu.prof   # shows the on-CPU work, says nothing about the stall

# RIGHT — tracer for latency/scheduling; block/mutex profile for contention (enable it first)
go test -bench=. -trace=trace.out
go tool trace trace.out                 # scheduler-latency + goroutine-analysis views
# runtime.SetBlockProfileRate(1) then collect /debug/pprof/block for who is blocked on what
```

*Source: [Diagnostics](https://go.dev/doc/diagnostics). Depth: SKILL §1. Routes: `go-perf-execution-tracer`, `go-perf-block-mutex-profiles`.*

---

## 3. Trusting a single benchmark run as proof

**The problem:** The model runs each version once, sees `182 ns/op` vs `179 ns/op`, and declares a
win. n=1 has no statistical power — CPU frequency scaling, GC, and scheduling swamp a 3 ns delta.
"Each benchmark should be run at least 10 times to gather a statistically significant sample of
results," and benchstat reports `~` for "no statistically significant difference"
([benchstat](https://pkg.go.dev/golang.org/x/perf/cmd/benchstat)).

```sh
# WRONG — one run each, "3 ns faster, ship it"
go test -bench=BenchmarkX            # old: 182 ns/op
go test -bench=BenchmarkX            # new: 179 ns/op  ← noise, not a result

# RIGHT — n≥10 each; let the Mann–Whitney U-test judge significance
go test -run='^$' -bench=BenchmarkX -count=10 > old.txt
go test -run='^$' -bench=BenchmarkX -count=10 > new.txt
benchstat old.txt new.txt            # delta with p-value, or ~ if not significant
```

`~` is a valid, complexity-rejecting result: it means the change bought nothing measurable, so don't
ship the added complexity.

*Source: [benchstat](https://pkg.go.dev/golang.org/x/perf/cmd/benchstat). Depth: SKILL §4. Routes: `go-perf-benchmarking-statistics`.*

---

## 4. Chasing a lone "significant" row in a large benchmark table

**The problem:** The model runs 40 benchmarks, sees one row flip to a significant improvement, and
credits its change — ignoring that benchstat "uses an ɑ threshold of 0.05, which means it is expected
to show a difference 5% of the time even if there is no difference"
([benchstat](https://pkg.go.dev/golang.org/x/perf/cmd/benchstat)). In a 40-row table, ~2 false
positives are *expected* under the null hypothesis.

```text
# WRONG — "BenchmarkParseDate improved 4% (p=0.03), my refactor worked!"
#   (39 other rows are ~; this is the 1-in-20 the α threshold predicts)

# RIGHT — judge the suite, not a lone row
#   - look at the geomean row for the overall picture (proportional aggregate)
#   - a real win shows up coherently across related benchmarks, not in one isolated row
#   - if only the targeted benchmark moved AND it's p<0.01 with a large effect, trust it
```

*Source: [benchstat](https://pkg.go.dev/golang.org/x/perf/cmd/benchstat) (α=0.05, geomean). Depth: SKILL §4.*

---

## 5. Treating a microbenchmark win as a production win

**The problem:** The model proves a speedup on a cache-hot, GC-quiet, single-goroutine loop over one
tiny fixed input, then claims it for production. "Microbenchmarks help but full system testing is
best"; real input distributions change algorithm behavior ("quicksort is O(n²) when data is sorted"),
and "some issues not apparent on your laptop might be visible once deployed" at
"250k reqs/second on a 40 core server" ([go-perfbook](https://github.com/dgryski/go-perfbook)).

```go
// WRONG — bench reuses one 8-element slice that lives in L1; "lookup table is 3x faster"
var fixed = []int{1, 2, 3, 4, 5, 6, 7, 8}
func BenchmarkLookup(b *testing.B) {
	for b.Loop() {
		_ = lookup(fixed) // cache-hot, GC-quiet, no contention — best case that never ships
	}
}

// RIGHT — representative size/distribution; confirm with a macro bench or production profile
func BenchmarkLookup(b *testing.B) {
	data := realisticInputs(b) // production-scale n, real distribution, cold each iteration
	b.ResetTimer()
	for b.Loop() {
		_ = lookup(data)
	}
}
// then: validate the win on a system benchmark or a production CPU profile before claiming it
```

*Source: [go-perfbook](https://github.com/dgryski/go-perfbook). Depth: SKILL §5.*

---

## 6. Running CPU and memory profiling simultaneously and trusting both

**The problem:** The model collects `-cpuprofile` and `-memprofile` in the same run and reads both as
accurate. The diagnostics page is explicit: "Some diagnostics tools may interfere with each other.
For example, precise memory profiling skews CPU profiles, and goroutine blocking profiling affects
scheduler trace. Use tools in isolation to get more precise info"
([Diagnostics](https://go.dev/doc/diagnostics)).

```sh
# WRONG — one run, both profiles, both trusted as precise
go test -bench=. -cpuprofile=cpu.prof -memprofile=mem.prof
#   the memory profiler's bookkeeping perturbs the CPU samples

# RIGHT — isolate; one diagnostic per run when precision matters
go test -bench=. -cpuprofile=cpu.prof
go test -bench=. -memprofile=mem.prof
```

(`-benchmem` alloc *counters* are fine alongside a CPU profile — they're deterministic accounting,
not the sampling memory *profile* that perturbs CPU samples.)

*Source: [Diagnostics](https://go.dev/doc/diagnostics). Depth: SKILL §1.*

---

## 7. Benchmarking on an unpinned machine

**The problem:** The model reports "X is faster" from numbers produced on a laptop with turbo boost
on and a browser open. Frequency scaling alone makes the *same* code vary 20%+ run-to-run, so the
delta is inside the noise floor and the U-test has nothing to bite on. perflock pins both: it takes
"a system-wide lock while running command," its exclusive default "prevents any other perflock'd
command from running" (serializing benchmarks), and `-governor` (default 90%) sets the CPU frequency
"between the min and max" to defeat turbo ([perflock](https://github.com/aclements/perflock)).

```sh
# WRONG — turbo boost, noisy neighbors, n=1 → "looks 8% faster"
go test -bench=. -count=1

# RIGHT — serialize + pin the clock, then n≥10 for the U-test
perflock -governor 90% go test -run='^$' -bench=. -count=10 > new.txt
# also: governor=performance, turbo disabled, fixed GOMAXPROCS, quiesced machine
```

*Source: [perflock](https://github.com/aclements/perflock). Depth: SKILL §7. Routes: `go-perf-benchmarking-statistics`, `go-perf-os-tooling`.*

---

## 8. Measuring average latency / coordinated omission in the load test

**The problem:** The model reports the *mean* latency for a latency-sensitive service and runs a load
generator that waits for each request to finish before sending the next. That generator *coordinates*
with the system under test: during a stall it sends nothing, so it records one slow outlier instead
of the hundreds of requests that should have been issued — making the tail look far better than it is
(Gil Tene, [How NOT to Measure Latency](https://www.youtube.com/watch?v=lJ8ydIuPFeU)).

```text
# WRONG — closed-loop generator + report the mean
#   for i in N: send(); waitForResponse()   # stalls hide the worst latencies
#   report: avg = 4ms   ← catastrophically optimistic once the system struggles

# RIGHT — constant-rate (open-loop) generation + intended-start-time correction + percentiles
wrk2 -R 5000 -t8 -c200 -d60s http://host/   # -R holds the rate through stalls; HdrHistogram
#   report: p99 = 380ms, p999 = 2.1s   ← the tail the mean was hiding
```

In Go, read `/sched/pauses/total/gc:seconds` (`/gc/pauses:seconds` is its deprecated alias) and `/sched/latencies:seconds` from `runtime/metrics`, and remember
the dominant tail lever is usually lowering the allocation rate, not a GC knob.

*Source: Gil Tene, [How NOT to Measure Latency](https://www.youtube.com/watch?v=lJ8ydIuPFeU). Depth: SKILL §8. Routes: `go-perf-tail-latency`.*

---

## 9. No performance-regression gate in CI

**The problem:** The model adds a benchmark but never wires it into CI, so a future change quietly
regresses the hot path and no one notices until production. A regression that isn't gated lands
silently. The cheapest reliable gate is on `allocs/op` — it's deterministic per code path, far less
noisy than `ns/op`, so a 1→3 jump is a real regression even when timing is noisy.

```sh
# WRONG — benchmark exists but nothing runs it on PRs; regressions land unobserved

# RIGHT — gate PR vs base on the SAME runner; fail on a significant regression
git stash && go test -run='^$' -bench=. -benchmem -count=10 > base.txt && git stash pop
go test -run='^$' -bench=. -benchmem -count=10 > pr.txt
benchstat base.txt pr.txt   # CI fails if a tracked bench regresses past threshold (p<0.05),
                            #   or if allocs/op increases on a budgeted hot path
```

Prefer relative A/B (PR vs base, same job) over absolute `ns/op` floors — the CI runner is shared and
noisy — and treat `~` as "no regression."

*Source: [benchstat](https://pkg.go.dev/golang.org/x/perf/cmd/benchstat); [go-perfbook](https://github.com/dgryski/go-perfbook) (goals → budgets). Depth: SKILL §9.*

---

## 10. Optimizing a cold path for a big percentage that moves nothing

**The problem:** The model finds a function it can make 2× faster and does — without checking what
fraction of total runtime it consumes. Amdahl's law: "doubling speed in a routine consuming 5% of
runtime yields only 2.5% total improvement. Focus on bottlenecks consuming 80%+ of runtime"
([go-perfbook](https://github.com/dgryski/go-perfbook)). And first ask whether the work is needed at
all — "the fastest code is the code that's never run" ([go-perfbook](https://github.com/dgryski/go-perfbook)).

```text
# WRONG — "I made parseConfig 2x faster!"  (parseConfig runs once at startup, 0.1% of runtime)
#   net effect on the running service: ~0.05%, paid for in readability

# RIGHT — let the CPU profile rank by share, optimize the top of -cum, check Amdahl before starting
go tool pprof -top -cum cpu.prof   # is this function actually 80%+ of the cost? usually not
```

*Source: [go-perfbook](https://github.com/dgryski/go-perfbook) (Amdahl, "code that's never run"). Depth: SKILL §6.*
