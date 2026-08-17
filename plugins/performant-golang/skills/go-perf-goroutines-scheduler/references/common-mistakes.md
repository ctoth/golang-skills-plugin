# Common Goroutine & Scheduler Performance Mistakes
## Contents

- [1. "Goroutines are cheap" used to justify unbounded fan-out](#1-goroutines-are-cheap-used-to-justify-unbounded-fan-out)
- [2. Hard-coding GOMAXPROCS in a container on Go 1.25](#2-hard-coding-gomaxprocs-in-a-container-on-go-125)
- [3. Pre-1.25 mindset: GOMAXPROCS = host cores under a CPU limit](#3-pre-125-mindset-gomaxprocs-host-cores-under-a-cpu-limit)
- [4. Expecting more goroutines than GOMAXPROCS to add parallelism](#4-expecting-more-goroutines-than-gomaxprocs-to-add-parallelism)
- [5. Blaming the scheduler for an off-CPU stall](#5-blaming-the-scheduler-for-an-off-cpu-stall)
- [6. Reading "scheduler overhead" that is really GC assist](#6-reading-scheduler-overhead-that-is-really-gc-assist)
- [7. A tight loop of blocking syscalls or cgo calls](#7-a-tight-loop-of-blocking-syscalls-or-cgo-calls)
- [8. Never observing the scheduler before guessing](#8-never-observing-the-scheduler-before-guessing)


Scheduler- and goroutine-cost anti-patterns in LLM-generated Go — the failures that cost throughput or
tail latency, distinct from the *lifetime/leak* failures owned by `go-concurrency-goroutines`. Each has
a wrong/right contrast and a primary-source citation. RIGHT examples build clean under `gofmt`,
`go vet`, and `go test` on Go 1.25/1.26. Pool *sizing* lives in `go-perf-worker-pools-throughput`;
this file holds the cost/scheduler depth.

---

## 1. "Goroutines are cheap" used to justify unbounded fan-out

**The problem:** The model reads "a goroutine is cheap" as "spawn freely" and writes one `go` per item
over input it does not control. A goroutine starts at ~2KB (`stackMin = 2048`,
[`stack.go`](https://go.dev/src/runtime/stack.go)) but each still costs a live stack, scheduler
bookkeeping, and GC scan work — so a million-item loop is a million live stacks and a run queue that
grows with load.

```go
// WRONG — one goroutine per item, count driven by unbounded input
for _, item := range millionItems {
	go handle(item)
}

// RIGHT — bound the fan-out (sizing: go-perf-worker-pools-throughput)
g, ctx := errgroup.WithContext(ctx)
g.SetLimit(runtime.GOMAXPROCS(0)) // CPU-bound: near the parallelism limit
for _, item := range millionItems {
	g.Go(func() error { return handle(ctx, item) })
}
if err := g.Wait(); err != nil {
	return err
}
```

*Source: [Go 1.4 release notes](https://go.dev/doc/go1.4) (2KB stacks). Depth: SKILL §1, §8. Routes: `go-perf-worker-pools-throughput`, `go-concurrency-goroutines`.*

---

## 2. Hard-coding GOMAXPROCS in a container on Go 1.25

**The problem:** The model "tunes" by calling `runtime.GOMAXPROCS(n)` (or setting the env var) at
startup. On Go 1.25 that **disables the container-aware default and the periodic updates** — both
"are automatically disabled if `GOMAXPROCS` is set manually via the `GOMAXPROCS` environment variable
or a call to `runtime.GOMAXPROCS`" ([Go 1.25](https://go.dev/doc/go1.25)). The "tuning" silently
opts out of the very behavior that prevents throttling.

```go
// WRONG — pins parallelism and opts out of the cgroup-aware default + updates
func init() { runtime.GOMAXPROCS(8) }

// RIGHT — trust the default; if something disabled it, re-enable explicitly
runtime.SetDefaultGOMAXPROCS() // "as if the GOMAXPROCS environment variable is not set"
```

*Source: [Go 1.25 release notes](https://go.dev/doc/go1.25), [`runtime.SetDefaultGOMAXPROCS`](https://pkg.go.dev/runtime#SetDefaultGOMAXPROCS). Depth: SKILL §4.*

---

## 3. Pre-1.25 mindset: GOMAXPROCS = host cores under a CPU limit

**The problem:** On Go before 1.25 (or with the container default disabled), `GOMAXPROCS` defaults to
`runtime.NumCPU()` — the *host's* cores, not the cgroup limit. A binary limited to 2 CPUs on a 64-core
node runs 64 Ps, oversubscribes, and the kernel throttles it: "Throttling … completely pauses
application execution for the remainder of the throttling period. The throttling period is typically
100ms, so throttling can cause substantial tail latency impact"
([blog](https://go.dev/blog/container-aware-gomaxprocs)).

```text
# WRONG — Go 1.24 binary, 64-core node, container limited to 2 CPUs
#   GOMAXPROCS defaults to 64 → throttled in 100ms bursts → p99 spikes

# RIGHT — upgrade to Go 1.25 (container-aware default), or set the limit:
GOMAXPROCS=2 ./server          # match the cgroup CPU limit
#   (or use uber-go/automaxprocs on older Go)
```

*Source: [container-aware GOMAXPROCS](https://go.dev/blog/container-aware-gomaxprocs). Depth: SKILL §4.*

---

## 4. Expecting more goroutines than GOMAXPROCS to add parallelism

**The problem:** Faced with a slow CPU-bound loop, the model spawns hundreds of goroutines expecting a
speedup. Parallelism is capped by **P**, not G: "`GOMAXPROCS` is a parallelism limit. If
`GOMAXPROCS=8` Go will never run more than 8 goroutines at a time"
([blog](https://go.dev/blog/container-aware-gomaxprocs)). Extra goroutines past `GOMAXPROCS` only
deepen run queues and add scheduling overhead.

```go
// WRONG — 1000 goroutines for CPU-bound work on an 8-P machine: no extra parallelism
for i := 0; i < 1000; i++ {
	go crunch(work[i])
}

// RIGHT — one worker per P; chunk the work across them
n := runtime.GOMAXPROCS(0)
var wg sync.WaitGroup
for w := 0; w < n; w++ {
	wg.Go(func() {
		for i := w; i < len(work); i += n {
			crunch(work[i])
		}
	})
}
wg.Wait()
```

*Source: [container-aware GOMAXPROCS](https://go.dev/blog/container-aware-gomaxprocs), [`proc.go`](https://go.dev/src/runtime/proc.go). Depth: SKILL §2, §3. (`wg.Go` is Go 1.25; see `go-concurrency-goroutines`.)*

---

## 5. Blaming the scheduler for an off-CPU stall

**The problem:** "Goroutines aren't parallel / the scheduler is slow," but the goroutines are actually
**blocked** on one lock or one channel — an off-CPU wait the scheduler can't fix and `GOMAXPROCS`
can't touch. An M "can be blocked or in a syscall w/o an associated P"
([`proc.go`](https://go.dev/src/runtime/proc.go)); the runnable count stays low because nobody is
runnable. This is a tracer/contention question.

```sh
# WRONG — cranking GOMAXPROCS to "fix" goroutines that are all blocked on one mutex
GOMAXPROCS=32 ./server   # still serialized through the lock

# RIGHT — confirm it's off-CPU, then find the contention
GODEBUG=schedtrace=1000 ./server     # low runnable count + idle Ps → off-CPU, not CPU-bound
go test -trace=trace.out ./...       # tracer: who is blocked on what
#   then shard/atomic the hot lock — go-perf-contention-and-sharding
```

*Source: [`proc.go`](https://go.dev/src/runtime/proc.go), [`runtime` GODEBUG](https://pkg.go.dev/runtime#hdr-Environment_Variables). Depth: SKILL §3, §6. Routes: `go-perf-execution-tracer`, `go-perf-block-mutex-profiles`, `go-perf-contention-and-sharding`.*

---

## 6. Reading "scheduler overhead" that is really GC assist

**The problem:** A CPU profile shows time the model attributes to "the runtime/scheduler," but it is
`runtime.gcAssistAlloc` — allocating goroutines drafted to help the collector. "A large amount of
cumulative time spent here (>5%) indicates that the application is likely out-pacing the GC with
respect to how fast it's allocating" ([GC guide](https://go.dev/doc/gc-guide)). No scheduler or
`GOMAXPROCS` change helps; the fix is fewer allocations.

```text
# WRONG — sees runtime.gcAssistAlloc in the profile, tunes GOMAXPROCS
# RIGHT — recognize GC assist; cut the allocation rate
go tool pprof cpu.prof
#   (pprof) top → runtime.gcAssistAlloc at 12% → allocation-bound, not scheduler-bound
#   → reduce allocs (go-perf-allocator-internals); GOMEMLIMIT/GOGC (go-perf-gc-tuning)
```

*Source: [GC guide](https://go.dev/doc/gc-guide). Depth: SKILL §7. Routes: `go-perf-gc-tuning`, `go-perf-allocator-internals`.*

---

## 7. A tight loop of blocking syscalls or cgo calls

**The problem:** Code makes one short blocking syscall (or cgo call) per tiny unit of work. Each block
detaches the P and may wake or spawn a fresh M to keep other goroutines running — "there is no limit
to the number of threads that can be blocked in system calls … those do not count against the
`GOMAXPROCS` limit" ([`runtime`](https://pkg.go.dev/runtime#hdr-Environment_Variables)) — so the
thread count and handoff overhead climb. Batch to cut the syscall count.

```go
// WRONG — one syscall per small write; repeated P-handoff + thread churn
for _, line := range lines {
	f.Write(line) // unbuffered: a syscall each
}

// RIGHT — coalesce into far fewer syscalls
w := bufio.NewWriter(f)
for _, line := range lines {
	w.Write(line)
}
if err := w.Flush(); err != nil {
	return err
}
```

*Source: [`runtime` env vars](https://pkg.go.dev/runtime#hdr-Environment_Variables), [`proc.go`](https://go.dev/src/runtime/proc.go). Depth: SKILL §5. Routes: `go-perf-buffered-io`, `go-perf-zerocopy-and-syscalls`.*

---

## 8. Never observing the scheduler before guessing

**The problem:** The model speculates about scheduler behavior with no measurement. The scheduler
reports its own state for free: "setting `schedtrace=X` causes the scheduler to emit a single line to
standard error every X milliseconds, summarizing the scheduler state"
([`runtime`](https://pkg.go.dev/runtime#hdr-Environment_Variables)). Read run-queue depth before
touching a knob.

```sh
# WRONG — "I think the scheduler is thrashing" with no data, then tune GOMAXPROCS

# RIGHT — measure first
GODEBUG=schedtrace=1000 ./server                  # summary line per second
GODEBUG=schedtrace=1000,scheddetail=1 ./server    # per-P/M/G detail
#   deep runnable queue + all Ps busy → CPU-saturated (need less work / more cores)
#   idle Ps + low runnable → off-CPU (mistake #5)
```

*Source: [`runtime` GODEBUG](https://pkg.go.dev/runtime#hdr-Environment_Variables). Depth: SKILL §6. Routes: `go-perf-godebug-and-metrics`, `go-perf-execution-tracer`.*
