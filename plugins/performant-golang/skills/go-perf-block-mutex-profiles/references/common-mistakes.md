# Common Block/Mutex/Goroutine Profile Mistakes
## Contents

- [1. Expecting a block/mutex profile to have data without enabling it](#1-expecting-a-blockmutex-profile-to-have-data-without-enabling-it)
- [2. Confusing the block rate (nanoseconds) with the mutex rate (1-in-n)](#2-confusing-the-block-rate-nanoseconds-with-the-mutex-rate-1-in-n)
- [3. Reaching for a CPU profile to explain a blocking/latency problem](#3-reaching-for-a-cpu-profile-to-explain-a-blockinglatency-problem)
- [4. Looking for the contention at the Unlock instead of walking up to the holder](#4-looking-for-the-contention-at-the-unlock-instead-of-walking-up-to-the-holder)
- [5. Reading mutex sample values as absolute wall-clock seconds](#5-reading-mutex-sample-values-as-absolute-wall-clock-seconds)
- [6. Not using the goroutine profile to find a leak or pile-up](#6-not-using-the-goroutine-profile-to-find-a-leak-or-pile-up)
- [7. Leaving block profiling at rate = 1 in production](#7-leaving-block-profiling-at-rate-1-in-production)
- [8. Running block profiling and the execution tracer together and trusting both](#8-running-block-profiling-and-the-execution-tracer-together-and-trusting-both)
- [9. Treating a high block-profile entry on a wait-by-design path as a bug](#9-treating-a-high-block-profile-entry-on-a-wait-by-design-path-as-a-bug)
- [10. Stopping at "the lock is hot" without routing to a fix](#10-stopping-at-the-lock-is-hot-without-routing-to-a-fix)


Contention-diagnosis anti-patterns in LLM-generated Go performance work. Each has a wrong/right
contrast and a primary-source citation. The skill (`go-perf-block-mutex-profiles`) owns *finding*
contention; the *fix* (sharding, atomics) routes to `go-perf-contention-and-sharding` /
`go-perf-atomics-vs-locks`, and lock *correctness* to `go-sync-primitives`. RIGHT examples build
clean under `gofmt`, `go vet`, and `go test` on Go 1.26.

---

## 1. Expecting a block/mutex profile to have data without enabling it

**The problem:** The model collects `/debug/pprof/mutex` (or runs `go tool pprof` on it), sees an
empty profile, and concludes "no lock contention." Both profiles are "not enabled by default"
([Diagnostics](https://go.dev/doc/diagnostics)); `net/http/pprof` records nothing until you call the
enabler in your own code ([net/http/pprof](https://pkg.go.dev/net/http/pprof)). An empty profile
means *unset rate*, not *no contention*.

```go
// WRONG — import the endpoint and assume mutex data appears
import _ "net/http/pprof"
// ... /debug/pprof/mutex is registered but EMPTY: nothing ever called SetMutexProfileFraction.

// RIGHT — enable the rates explicitly at startup
func init() {
	runtime.SetBlockProfileRate(10000)   // ~1 sample per 10µs blocked
	runtime.SetMutexProfileFraction(100) // ~1 of every 100 contention events
}
// Verify before trusting an "empty" result:
//   if runtime.SetMutexProfileFraction(-1) == 0 { panic("mutex profiling is OFF") }
```

*Source: [Diagnostics](https://go.dev/doc/diagnostics), [net/http/pprof](https://pkg.go.dev/net/http/pprof). Depth: SKILL §2.*

---

## 2. Confusing the block rate (nanoseconds) with the mutex rate (1-in-n)

**The problem:** The model passes the same number to both, or treats `SetBlockProfileRate(rate)` as
"1 in `rate` events." Block's `rate` is "one blocking event per `rate` **nanoseconds** spent blocked"
([SetBlockProfileRate](https://pkg.go.dev/runtime#SetBlockProfileRate)); mutex's is "on average
`1/rate` events are reported" ([SetMutexProfileFraction](https://pkg.go.dev/runtime#SetMutexProfileFraction)).
Different units, different meaning.

```go
// WRONG — thinks both mean "1 in N"; this block setting samples ~1 per 100ns blocked (very heavy)
runtime.SetBlockProfileRate(100)
runtime.SetMutexProfileFraction(100)

// RIGHT — block rate is ns-of-blocked-time per sample; mutex rate is 1-of-n events
runtime.SetBlockProfileRate(10000)   // 10µs of aggregate blocked time per sample
runtime.SetMutexProfileFraction(100) // 1 in 100 contention events
// To capture EVERYTHING in a local repro, both take 1:
runtime.SetBlockProfileRate(1)
runtime.SetMutexProfileFraction(1)
```

*Source: [SetBlockProfileRate](https://pkg.go.dev/runtime#SetBlockProfileRate), [SetMutexProfileFraction](https://pkg.go.dev/runtime#SetMutexProfileFraction). Depth: SKILL §3, §4.*

---

## 3. Reaching for a CPU profile to explain a blocking/latency problem

**The problem:** A request is slow "sometimes"; the model collects a CPU profile and finds nothing,
because a CPU profile "determines where a program spends its time while actively consuming CPU cycles
(as opposed to while sleeping or waiting for I/O)" — **blind to off-CPU waits**
([Diagnostics](https://go.dev/doc/diagnostics)). A goroutine parked on a lock burns no CPU.

```sh
# WRONG — CPU profile for a "blocked on a lock" question; the wait isn't on-CPU
go tool pprof http://host:6060/debug/pprof/profile   # shows on-CPU work, silent on the stall

# RIGHT — block/mutex profiles see the off-CPU wait (after enabling the rate)
go tool pprof http://host:6060/debug/pprof/block     # who is waiting, on what
go tool pprof http://host:6060/debug/pprof/mutex     # which lock holder makes others wait
```

*Source: [Diagnostics](https://go.dev/doc/diagnostics). Depth: SKILL §1, §9. Routes: `go-perf-execution-tracer`.*

---

## 4. Looking for the contention at the `Unlock` instead of walking up to the holder

**The problem:** The mutex profile points the model at `sync.Mutex.Unlock`, and it "fixes" the unlock.
But "stack traces correspond to the end of the critical section causing contention … reported … at
`sync.Mutex.Unlock`" ([runtime/pprof](https://pkg.go.dev/runtime/pprof)) — the unlock is just where
the contention is *attributed*; the cost is the long critical section *above* it.

```sh
# WRONG — stops at the leaf frame
(pprof) top   # top frame: sync.(*Mutex).Unlock — "the mutex is the problem"

# RIGHT — walk up to the holder of the long critical section
(pprof) peek sync.*Unlock          # show callers of Unlock
(pprof) list main.\(\*Store\).Save # the caller holding the lock too long — the real target
#   → fix: shrink the section / shard the state (go-perf-contention-and-sharding)
```

*Source: [runtime/pprof](https://pkg.go.dev/runtime/pprof). Depth: SKILL §6.*

---

## 5. Reading mutex sample values as absolute wall-clock seconds

**The problem:** The model sees "5s" of mutex contention in a profile that ran for 1 second and calls
it impossible or a bug. The docs: "if a caller holds a lock for 1s while 5 other goroutines are
waiting for the entire second … its unlock call stack will report **5s** of contention"
([runtime/pprof](https://pkg.go.dev/runtime/pprof)). Values aggregate *per waiter* and scale by
`1/rate`, so they routinely exceed wall time.

```text
# WRONG — "the profile says 5s but the test ran 1s, the numbers are broken"

# RIGHT — 5 waiters × 1s each = 5s of aggregate inflicted wait; read it as RELATIVE magnitude.
#   Compare lock A (5s) vs lock B (0.2s) to rank contention; don't expect it to sum to wall time.
```

*Source: [runtime/pprof](https://pkg.go.dev/runtime/pprof). Depth: SKILL §6.*

---

## 6. Not using the goroutine profile to find a leak or pile-up

**The problem:** Goroutine count climbs and memory grows; the model reaches for a heap profile and
misses that the goroutines themselves (and their stacks) are the leak. The goroutine profile gives
"stack traces of all current goroutines" ([pprof](https://pkg.go.dev/runtime/pprof)); `debug=2`
"prints goroutine stacks in the same form used when a Go program dies due to an unrecovered panic"
([runtime/pprof](https://pkg.go.dev/runtime/pprof)).

```sh
# WRONG — only a heap profile for a goroutine leak; never inspects goroutine stacks
go tool pprof http://host:6060/debug/pprof/heap

# RIGHT — track the count, then dump the stacks
#   /sched/goroutines:goroutines (runtime/metrics) climbing monotonically = a leak
curl 'http://host:6060/debug/pprof/goroutine?debug=2' > g.txt
#   → thousands stuck on the same chan recv / ctx.Done() that never fires
#   On Go 1.26+, /debug/pprof/goroutineleak isolates the proven leaks.
```

*Source: [runtime/pprof](https://pkg.go.dev/runtime/pprof). Depth: SKILL §7. Routes: `go-concurrency-goroutines`.*

---

## 7. Leaving block profiling at `rate = 1` in production

**The problem:** The model enables profiling with `SetBlockProfileRate(1)` and ships it. `rate = 1`
means "include every blocking event" ([SetBlockProfileRate](https://pkg.go.dev/runtime#SetBlockProfileRate)) —
every channel op and lock wait in the whole process records a sample, needless overhead under load.

```go
// WRONG — records every blocking event in production
runtime.SetBlockProfileRate(1)

// RIGHT — coarse rate in prod; reserve rate=1 for a controlled local repro
runtime.SetBlockProfileRate(10000) // ~1 sample / 10µs blocked — actionable, cheap
// ...collect, analyze, then optionally disable:
runtime.SetBlockProfileRate(0)     // off (rate <= 0)
```

*Source: [SetBlockProfileRate](https://pkg.go.dev/runtime#SetBlockProfileRate), [Diagnostics](https://go.dev/doc/diagnostics). Depth: SKILL §8.*

---

## 8. Running block profiling and the execution tracer together and trusting both

**The problem:** The model enables block profiling *and* runs `go tool trace` at once, then trusts the
scheduler view. "Some diagnostics tools may interfere … goroutine blocking profiling affects scheduler
trace. Use tools in isolation to get more precise info" ([Diagnostics](https://go.dev/doc/diagnostics)).
Block profiling perturbs the scheduling the trace is trying to measure.

```sh
# WRONG — block profiling on while capturing a trace; the scheduler view is skewed
#   (SetBlockProfileRate(1) active) + curl .../debug/pprof/trace?seconds=5

# RIGHT — one diagnostic at a time
runtime.SetBlockProfileRate(0)                              # disable block profiling
curl 'http://host:6060/debug/pprof/trace?seconds=5' > t.out
go tool trace t.out                                        # clean scheduler-latency view
```

*Source: [Diagnostics](https://go.dev/doc/diagnostics). Depth: SKILL §8. Routes: `go-perf-execution-tracer`.*

---

## 9. Treating a high block-profile entry on a wait-by-design path as a bug

**The problem:** A worker goroutine blocks on its job channel between tasks; the block profile shows
large cumulative time there, and the model "optimizes" the legitimate wait. The block profile value is
**wall time spent blocked**, summed across goroutines — a path *designed* to wait (a `WaitGroup.Wait`,
a worker pulling from a channel) naturally accrues block time. Judge against expectation.

```text
# WRONG — "main.worker blocks for 30s in the block profile, it must be the bottleneck"
#   (it's an idle worker correctly waiting for work)

# RIGHT — high block time on a wait-by-design path is normal.
#   Contention is excess time on paths that should NOT be waiting (a hot Mutex, a full buffered chan).
#   Corroborate with the MUTEX profile and goroutine state before acting.
```

*Source: [runtime/pprof](https://pkg.go.dev/runtime/pprof). Depth: SKILL §5, §9.*

---

## 10. Stopping at "the lock is hot" without routing to a fix

**The problem:** The model reports "the mutex is contended" and stops, or bolts an `RWMutex` on by
reflex. The profile *finds* contention; removing it is a separate discipline — shard the state, shrink
the section, or move a single word to an atomic. (`RWMutex` is often *slower* than `Mutex` for short
sections — `go-perf-atomics-vs-locks`.)

```text
# WRONG — "mutex profile shows contention on the cache lock" → swap Mutex for RWMutex and ship

# RIGHT — translate the finding into the right fix:
#   - single contended word (counter, pointer)        → atomic            (go-perf-atomics-vs-locks)
#   - one big map/struct behind one lock, write-heavy  → shard by hash     (go-perf-contention-and-sharding)
#   - many tiny ops under the lock                     → batch under one acquisition
#   Confirm the win with benchstat (go-perf-benchmarking-statistics), not by eyeballing.
```

*Source: [runtime/pprof](https://pkg.go.dev/runtime/pprof). Depth: SKILL §6. Routes: `go-perf-contention-and-sharding`, `go-perf-atomics-vs-locks`.*
