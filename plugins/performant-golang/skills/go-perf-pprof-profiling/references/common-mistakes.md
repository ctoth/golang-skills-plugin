# pprof — Common Mistakes (LLM-generated Go performance work)
## Contents

- [1. Debugging a memory leak with allocspace](#1-debugging-a-memory-leak-with-allocspace)
- [2. Reading flat time when the cost is cumulative](#2-reading-flat-time-when-the-cost-is-cumulative)
- [3. Profiling a microbenchmark that's too short to sample](#3-profiling-a-microbenchmark-thats-too-short-to-sample)
- [4. Collecting CPU and memory profiles simultaneously](#4-collecting-cpu-and-memory-profiles-simultaneously)
- [5. Exposing net/http/pprof on the public mux](#5-exposing-nethttppprof-on-the-public-mux)
- [6. Expecting labels to show up in a heap profile](#6-expecting-labels-to-show-up-in-a-heap-profile)
- [7. Confusing -diffbase with -base](#7-confusing--diffbase-with--base)
- [8. Forgetting runtime.GC() before a manual heap profile](#8-forgetting-runtimegc-before-a-manual-heap-profile)
- [9. Reaching for a CPU profile to explain latency or blocking](#9-reaching-for-a-cpu-profile-to-explain-latency-or-blocking)
- [10. Treating the heap profile's byte counts as exact](#10-treating-the-heap-profiles-byte-counts-as-exact)


Each item: the wrong reflex, the right move, and the primary source. Citations match `sources.yaml`.

---

## 1. Debugging a memory *leak* with `alloc_space`

**Wrong** — "memory keeps growing, let me look at what allocates the most":

```sh
go tool pprof -alloc_space http://localhost:6060/debug/pprof/heap
```

`alloc_*` is cumulative *churn* since program start — a buffer allocated and freed a million times tops this list but leaks nothing. A leak is what stays **live**.

**Right** — a leak is an `inuse_*` question; compare two live-heap snapshots over time:

```sh
go tool pprof -inuse_space http://localhost:6060/debug/pprof/heap          # what's resident now
go tool pprof -base=old.heap -inuse_space new.heap                          # what grew between snapshots
```

> "Pprof's `-inuse_space`, `-inuse_objects`, `-alloc_space`, and `-alloc_objects` flags select which to display, defaulting to `-inuse_space` (live objects, scaled by size)." — [runtime/pprof](https://pkg.go.dev/runtime/pprof)

The inverse is just as wrong: chasing GC/CPU pressure in `inuse_space`. GC churn lives in `alloc_*` — "the total number of bytes allocated since the program began (including garbage-collected bytes)" — and a short-lived buffer never appears in `inuse_*`.

---

## 2. Reading flat time when the cost is cumulative

**Wrong** — running `top`, seeing the request handler near the bottom with 2% flat, and concluding it's cheap. The handler's *body* is cheap; everything it calls is not.

**Right** — sort by cumulative, then walk into the callee:

```
(pprof) top -cum
(pprof) peek serveCheckout      # predecessors AND successors, untrimmed
(pprof) list expensiveCallee
```

> flat = "the number of samples in which the function was running (as opposed to waiting for a called function to return)"; cum = "the number of samples in which the function appeared (either running or waiting for a called function to return)." — [pprof blog](https://go.dev/blog/pprof)

`main.FindLoops` "was running in 10.6% of the samples, but it was on the call stack … in 84.1% of the samples" — a low-flat/high-cum function whose cost is in its callees, not its body.

---

## 3. Profiling a microbenchmark that's too short to sample

**Wrong** — `go test -bench=BenchmarkTiny -benchtime=10x -cpuprofile=cpu.prof`, then treating a 3-sample profile as truth.

**Right** — profile long enough to accumulate samples; at ~100 Hz you need seconds, not milliseconds:

```sh
go test -run='^$' -bench=BenchmarkEncode -benchtime=10s -cpuprofile=cpu.prof
```

> "the Go program stops about 100 times per second and records a sample." A 50 ms run yields ~5 samples — inside the noise. — [pprof blog](https://go.dev/blog/pprof)

(Deep recursion also under-attributes: "each stack sample only includes the bottom 100 stack frames.")

---

## 4. Collecting CPU and memory profiles simultaneously

**Wrong** — one handler that turns on `StartCPUProfile` and writes a heap profile in the same window, then trusting both numbers.

**Right** — collect one at a time.

> "precise memory profiling skews CPU profiles and goroutine blocking profiling affects scheduler trace … it is recommended to collect only a single profile at a time." — [Diagnostics](https://go.dev/doc/diagnostics)

---

## 5. Exposing `net/http/pprof` on the public mux

**Wrong** — `import _ "net/http/pprof"` in a service that serves customer traffic on `http.DefaultServeMux`, shipping `/debug/pprof/` to the internet:

```go
import _ "net/http/pprof"

func main() {
	http.HandleFunc("/api/", apiHandler)            // public
	log.Fatal(http.ListenAndServe(":8080", nil))    // /debug/pprof/ now public too
}
```

This leaks stack/heap internals and offers a free CPU-burn DoS via `?seconds=`.

**Right** — a separate, private admin listener (or a dedicated mux behind auth):

```go
import _ "net/http/pprof" // registers on DefaultServeMux

func main() {
	go func() { log.Println(http.ListenAndServe("localhost:6060", nil)) }() // private
	publicMux := http.NewServeMux()
	publicMux.HandleFunc("/api/", apiHandler)
	log.Fatal(http.ListenAndServe(":8080", publicMux)) // pprof NOT on this mux
}
```

> "If you are not using `DefaultServeMux`, you will have to register handlers with the mux you are using." — [net/http/pprof](https://pkg.go.dev/net/http/pprof)

---

## 6. Expecting labels to show up in a heap profile

**Wrong** — wrapping allocation-heavy work in `pprof.Do` and then trying `-tagfocus=handler=/checkout` on a **heap** profile to see per-handler allocations. The tags aren't there.

**Right** — labels attribute **CPU and goroutine** profiles only; use them on those, and attribute allocations by call site instead.

> "Currently only the CPU and goroutine profiles utilize any labels information." — [runtime/pprof](https://pkg.go.dev/runtime/pprof)

```go
pprof.Do(r.Context(), pprof.Labels("handler", r.URL.Path), func(ctx context.Context) {
	serve(ctx, w, r)
})
// go tool pprof -tagfocus=handler=/checkout cpu.prof   # CPU profile only
```

---

## 7. Confusing `-diff_base` with `-base`

**Wrong** — using `-base` for an A/B speed comparison and being confused that percentages don't look like "the change," or using `-diff_base` to subtract two cumulative heap snapshots and getting negatives that obscure the leak.

**Right** — match the flag to the job:

```sh
go tool pprof -diff_base=before.prof after.prof   # A/B: % relative to base total; negatives = got faster
go tool pprof -base=t1.heap t2.heap               # leak: subtract cumulative snapshots; values positive
```

> `-diff_base`: "Percentages in the output are relative to the total of samples in the diff base profile." `-base`: "percentages in the output are relative to the difference between the total for the source profile and the total for the base profile," all values positive. — [pprof README](https://github.com/google/pprof/blob/main/doc/README.md)

Add `-normalize` when the two runs had different durations/load so you compare proportions, not raw counts.

---

## 8. Forgetting `runtime.GC()` before a manual heap profile

**Wrong** — `pprof.WriteHeapProfile(f)` straight away, then reading `inuse_*` that's inflated by not-yet-collected garbage.

**Right** — force a GC so the live set is current:

```go
runtime.GC() // get up-to-date statistics
if err := pprof.WriteHeapProfile(f); err != nil {
	log.Fatal(err)
}
```

> The heap profile "reports statistics as of the most recently completed garbage collection." Forcing `runtime.GC()` makes "most recently completed" be *now*. — [runtime/pprof](https://pkg.go.dev/runtime/pprof)

---

## 9. Reaching for a CPU profile to explain latency or blocking

**Wrong** — a request is slow, so collect a CPU profile and find… nothing hot, because the time is spent **off-CPU** waiting on a lock, channel, or syscall.

**Right** — a CPU profile "determines where a program spends its time while actively consuming CPU cycles (as opposed to while sleeping or waiting for I/O)" ([Diagnostics](https://go.dev/doc/diagnostics)). Off-CPU waits are invisible to it. Route to the execution tracer (`go-perf-execution-tracer`) for scheduling/latency and to block/mutex profiles (`go-perf-block-mutex-profiles`) for contention.

---

## 10. Treating the heap profile's byte counts as exact

**Wrong** — reporting "this site allocated exactly 4,194,304 bytes" from a heap profile.

**Right** — the memory profiler **samples**; read rankings and magnitudes, not exact bytes.

> "the memory profiler only records information for approximately one block per half megabyte allocated (the '1-in-524288 sampling rate'), so these are approximations to the actual counts." — [pprof blog](https://go.dev/blog/pprof)
