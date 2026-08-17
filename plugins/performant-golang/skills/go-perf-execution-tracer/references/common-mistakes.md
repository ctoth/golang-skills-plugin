# Common Execution-Tracer Mistakes
## Contents

- [1. Using the tracer to find a CPU/heap hot spot](#1-using-the-tracer-to-find-a-cpuheap-hot-spot)
- [2. Not knowing the flight recorder exists for "capture it after the bad thing happened"](#2-not-knowing-the-flight-recorder-exists-for-capture-it-after-the-bad-thing-happened)
- [3. Assuming trace.FlightRecorder is in the stdlib on Go ≤ 1.24](#3-assuming-traceflightrecorder-is-in-the-stdlib-on-go-124)
- [4. Never instrumenting with regions/tasks, so the timeline is unreadable](#4-never-instrumenting-with-regionstasks-so-the-timeline-is-unreadable)
- [5. Ending a region on a different goroutine (or non-nested)](#5-ending-a-region-on-a-different-goroutine-or-non-nested)
- [6. High-cardinality task/region/category names](#6-high-cardinality-taskregioncategory-names)
- [7. Collecting a CPU/memory profile and a trace in the same run, trusting both](#7-collecting-a-cpumemory-profile-and-a-trace-in-the-same-run-trusting-both)
- [8. Not deriving the blocking profiles a trace already contains](#8-not-deriving-the-blocking-profiles-a-trace-already-contains)
- [9. Diagnosing "poor parallelism" with a CPU profile](#9-diagnosing-poor-parallelism-with-a-cpu-profile)
- [10. Snapshotting the flight recorder on every anomalous request](#10-snapshotting-the-flight-recorder-on-every-anomalous-request)


Tracer anti-patterns in LLM-generated Go performance work — the failures that happen when the question
is *latency, scheduling, parallelism, or GC* but the tool, the collection method, or the annotation is
wrong. Each has a wrong/right contrast and a primary-source citation. The skill
(`go-perf-execution-tracer`) owns the tracer; this file holds the depth on recurring failures. RIGHT
examples build clean under `gofmt`/`go vet` on Go 1.25/1.26. Hot-spot profiling lives in
`go-perf-pprof-profiling`; the rate-gated block/mutex profiles in `go-perf-block-mutex-profiles`.

---

## 1. Using the tracer to find a CPU/heap hot spot

**The problem:** Asked "what's slow," the model captures a trace and hunts for the function eating CPU.
The tracer is the wrong tool for that: "it is not great for identifying hot spots such as analyzing the
cause of excessive memory or CPU usage. Use profiling tools instead first to address them"
([Diagnostics](https://go.dev/doc/diagnostics)). The tracer's edge is the *opposite* — off-CPU time,
where there is nothing to sample.

```sh
# WRONG — trace to answer "where does CPU time go"
go test -bench=. -trace=trace.out
go tool trace trace.out   # the timeline doesn't rank hot functions; this is a pprof job

# RIGHT — pprof for hot spots; the tracer for latency/scheduling/blocking
go test -bench=. -cpuprofile=cpu.prof
go tool pprof -top -cum cpu.prof
```

*Source: [Diagnostics](https://go.dev/doc/diagnostics). Depth: SKILL §1. Routes: `go-perf-pprof-profiling`.*

---

## 2. Not knowing the flight recorder exists for "capture it *after* the bad thing happened"

**The problem:** A spike happens once an hour; the model proposes leaving `trace.Start` running forever
and grepping a giant trace, or gives up because "you can't predict when to start tracing." The flight
recorder solves exactly this: it "continuously records the trace into an in-memory ring buffer," and
"when a significant event occurs, a program can call `FlightRecorder.WriteTo` to snapshot the last few
seconds of the trace to a file" ([Go 1.25](https://go.dev/doc/go1.25)).

```go
// WRONG — continuous trace.Start to a file, hoping to catch a rare spike (huge, expensive output)
trace.Start(hugeForeverFile)

// RIGHT — ring buffer in memory; snapshot only the window before the anomaly (Go 1.25 stdlib)
fr := trace.NewFlightRecorder(trace.FlightRecorderConfig{MinAge: 2 * time.Second, MaxBytes: 10 << 20})
fr.Start()
defer fr.Stop()
// in the request path:
if fr.Enabled() && time.Since(start) > sloThreshold {
	go snapshotOnce(fr) // fr.WriteTo(f), guarded by sync.Once
}
```

*Source: [Go 1.25](https://go.dev/doc/go1.25); [Flight Recorder blog](https://go.dev/blog/flight-recorder). Depth: SKILL §6.*

---

## 3. Assuming `trace.FlightRecorder` is in the stdlib on Go ≤ 1.24

**The problem:** The model writes `import "runtime/trace"` and `trace.NewFlightRecorder(...)` while
targeting Go 1.23/1.24, and the build fails — the stdlib API only exists from **1.25.0**. Before that
the flight recorder was **experimental in `golang.org/x/exp/trace`** with a different API
([execution-traces-2024](https://go.dev/blog/execution-traces-2024)).

```go
// WRONG on Go ≤1.24 — symbol does not exist in stdlib runtime/trace yet
import "runtime/trace"
fr := trace.NewFlightRecorder(trace.FlightRecorderConfig{}) // compile error pre-1.25

// RIGHT — gate on the toolchain; stdlib path on 1.25+, x/exp/trace on ≤1.24 (different API)
//   go.mod: go 1.25   → import "runtime/trace"
//   pre-1.25          → import "golang.org/x/exp/trace" (experimental)
```

*Source: [runtime/trace](https://pkg.go.dev/runtime/trace) (Added 1.25.0); [execution-traces-2024](https://go.dev/blog/execution-traces-2024). Depth: SKILL §6.*

---

## 4. Never instrumenting with regions/tasks, so the timeline is unreadable

**The problem:** The model traces a real service and stares at thousands of anonymous goroutines with
no idea which span is "decode" vs "DB call." Without user annotation the User-tasks view is empty.
`NewTask` gives "the latency distribution per task type" and regions mark spans within a goroutine
([runtime/trace](https://pkg.go.dev/runtime/trace)).

```go
// WRONG — no annotation; the trace shows runtime events but not your request structure
func handle(ctx context.Context, r *Req) { decode(r); query(ctx); encode(r) }

// RIGHT — a task per request, regions per phase, a log for context
func handle(ctx context.Context, r *Req) {
	ctx, task := trace.NewTask(ctx, "handle")
	defer task.End()
	func() { defer trace.StartRegion(ctx, "decode").End(); decode(r) }()
	func() { defer trace.StartRegion(ctx, "query").End(); query(ctx) }()
	func() { defer trace.StartRegion(ctx, "encode").End(); encode(r) }()
}
```

*Source: [runtime/trace](https://pkg.go.dev/runtime/trace) (NewTask, StartRegion). Depth: SKILL §5.*

---

## 5. Ending a region on a different goroutine (or non-nested)

**The problem:** The model starts a region, then calls `Region.End` from a worker goroutine it spawned,
or interleaves two regions so they overlap without nesting. The API requires neither: `End` "must be
called from the same goroutine where the region was started," and "within each goroutine, regions must
nest" ([runtime/trace](https://pkg.go.dev/runtime/trace)). For a span that crosses goroutines, use a
**task** (carried in the context), not a region.

```go
// WRONG — region ended on another goroutine; result is undefined in the trace
r := trace.StartRegion(ctx, "work")
go func() { doWork(); r.End() }() // End on a different goroutine

// RIGHT — same-goroutine, nested regions via defer; cross-goroutine span = a task
ctx, task := trace.NewTask(ctx, "pipeline") // task spans goroutines
defer task.End()
func() { defer trace.StartRegion(ctx, "work").End(); doWork() }() // region stays on one goroutine
```

*Source: [runtime/trace](https://pkg.go.dev/runtime/trace) (Region.End, NewTask). Depth: SKILL §5.*

---

## 6. High-cardinality task/region/category names

**The problem:** The model uses the request ID or a timestamp as the `taskType`/`regionType`/category,
exploding the unique-type count. The tools "may assume there are only a bounded number of unique task
types," and categories should be "only a handful" ([runtime/trace](https://pkg.go.dev/runtime/trace)).
High cardinality destroys the per-type latency aggregation. Per-request data goes in a `Log` *value*.

```go
// WRONG — unbounded unique types; per-type latency distribution becomes meaningless
ctx, task := trace.NewTask(ctx, "req-"+req.ID)       // one "type" per request
trace.Log(ctx, "user-"+req.UserID, "start")           // unbounded categories

// RIGHT — constant type; variable data as a Log value under a fixed category
ctx, task := trace.NewTask(ctx, "handleRequest")      // one bounded type
trace.Log(ctx, "userID", req.UserID)                  // category bounded, value varies
```

*Source: [runtime/trace](https://pkg.go.dev/runtime/trace) (NewTask, Log cardinality). Depth: SKILL §5.*

---

## 7. Collecting a CPU/memory profile and a trace in the same run, trusting both

**The problem:** The model adds `-trace`, `-cpuprofile`, and `-memprofile` to one `go test` invocation
and reads all three as precise. Diagnostics interfere: "precise memory profiling skews CPU profiles, and
goroutine blocking profiling affects scheduler trace. Use tools in isolation to get more precise info"
([Diagnostics](https://go.dev/doc/diagnostics)).

```sh
# WRONG — everything at once; the readings perturb each other
go test -bench=. -trace=t.out -cpuprofile=cpu.prof -memprofile=mem.prof

# RIGHT — one diagnostic per run when precision matters
go test -bench=. -trace=t.out
go test -bench=. -cpuprofile=cpu.prof
```

*Source: [Diagnostics](https://go.dev/doc/diagnostics). Depth: SKILL §9.*

---

## 8. Not deriving the blocking profiles a trace already contains

**The problem:** The model sees a stall in the timeline but can't name the call stacks responsible, and
re-runs the program with rate-gated block profiling — when the trace already holds the data. `go tool
trace -pprof=TYPE` emits pprof-format profiles for `net`, `sync`, `syscall`, and `sched` straight from
the trace ([cmd/trace](https://pkg.go.dev/cmd/trace)).

```sh
# WRONG — "I can see a stall but not which stack" → give up, or re-instrument from scratch
go tool trace trace.out   # timeline shows the gap, but you want the call tree

# RIGHT — derive the blocking call tree from the trace you already have
go tool trace -pprof=sync trace.out > sync.pprof
go tool pprof -top sync.pprof   # ranks the synchronization-blocked stacks
```

*Source: [cmd/trace](https://pkg.go.dev/cmd/trace) (-pprof=net/sync/syscall/sched). Depth: SKILL §4.*

---

## 9. Diagnosing "poor parallelism" with a CPU profile

**The problem:** A parallel job leaves cores idle; the model profiles CPU, sees `compute` "busy," and
concludes the algorithm is the cost — missing that the *idle* cores are the symptom and idleness has no
CPU samples. "A concurrency bottleneck where lots of goroutines block on the same channel might be quite
difficult to see in a CPU profile, because there's no execution to sample. But in an execution trace, the
*lack* of execution will show up with amazing clarity"
([execution-traces-2024](https://go.dev/blog/execution-traces-2024)).

```sh
# WRONG — CPU profile for a "why won't it scale" question; idle time is invisible
go test -bench=Parallel -cpuprofile=cpu.prof

# RIGHT — trace; Goroutine-analysis shows time in block(chan)/sched-wait, timeline shows idle gaps
go test -bench=Parallel -trace=trace.out
go tool trace trace.out   # workers are starved (block-chan), not slow
```

*Source: [execution-traces-2024](https://go.dev/blog/execution-traces-2024). Depth: SKILL §8. Routes: `go-perf-worker-pools-throughput`, `go-perf-goroutines-scheduler`.*

---

## 10. Snapshotting the flight recorder on every anomalous request

**The problem:** The model calls `fr.WriteTo` inline in the hot path on every slow request — serializing
writes (only one `WriteTo` may run at a time), blocking the request, and producing a pile of redundant
traces of the same incident. `WriteTo` notes "only one goroutine may execute WriteTo at a time"
([runtime/trace](https://pkg.go.dev/runtime/trace)); the blog guards it with `sync.Once` and runs it off
the hot path.

```go
// WRONG — synchronous WriteTo on every slow request, on the request goroutine
if time.Since(start) > slo {
	fr.WriteTo(mustCreate("snap.trace")) // blocks the request; floods with duplicates
}

// RIGHT — once per incident, off the hot path, guarded
var once sync.Once
if fr.Enabled() && time.Since(start) > slo {
	go once.Do(func() {
		f, _ := os.Create("snap.trace")
		defer f.Close()
		fr.WriteTo(f)
		fr.Stop()
	})
}
```

*Source: [runtime/trace](https://pkg.go.dev/runtime/trace) (WriteTo single-writer); [Flight Recorder blog](https://go.dev/blog/flight-recorder) (sync.Once pattern). Depth: SKILL §6.*
