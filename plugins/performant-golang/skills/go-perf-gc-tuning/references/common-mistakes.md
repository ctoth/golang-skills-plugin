# Common GC-Tuning Mistakes
## Contents

- [1. Tuning a knob before lowering the allocation rate](#1-tuning-a-knob-before-lowering-the-allocation-rate)
- [2. Confusing GOGC (relative ratio) with GOMEMLIMIT (absolute cap)](#2-confusing-gogc-relative-ratio-with-gomemlimit-absolute-cap)
- [3. Setting a GOMEMLIMIT the process can't honor (thrashing)](#3-setting-a-gomemlimit-the-process-cant-honor-thrashing)
- [4. GOGC=off with no memory limit on an unbounded-heap service](#4-gogcoff-with-no-memory-limit-on-an-unbounded-heap-service)
- [5. Adding a memory ballast in 2026](#5-adding-a-memory-ballast-in-2026)
- [6. Misreading GODEBUG=gctrace output / using ReadMemStats to monitor](#6-misreading-godebuggctrace-output-using-readmemstats-to-monitor)
- [7. Ignoring mark-assist time as the high-allocation-rate tell](#7-ignoring-mark-assist-time-as-the-high-allocation-rate-tell)
- [8. Reading a GC delta across a 1.25→1.26 upgrade without re-baselining](#8-reading-a-gc-delta-across-a-125126-upgrade-without-re-baselining)
- [9. Calling runtime.GC() on a hot path to "control" collection](#9-calling-runtimegc-on-a-hot-path-to-control-collection)


GC-tuning anti-patterns in LLM-generated Go — reaching for a knob before measuring, confusing the two
knobs, configuring an unhonorable limit, and carrying obsolete tricks forward. Each has a wrong/right
contrast and a primary-source citation. The skill (`go-perf-gc-tuning`) owns the knobs; this file holds
the depth on the recurring failures. RIGHT examples build clean under `gofmt`, `go vet`, and `go test`
on Go 1.25 / 1.26. *Which* objects allocate is a heap-profile question → `go-perf-pprof-profiling`;
whether GC is even the bottleneck → `go-perf-methodology`.

---

## 1. Tuning a knob before lowering the allocation rate

**The problem:** Told "too much time in GC," the model immediately bumps `GOGC` or sets `GOMEMLIMIT`,
trading memory for CPU, when the real fix is to allocate less — which cuts GC CPU *and* tail latency at
no memory cost. The GC's cost is paced by allocation: "GC frequency = (Allocation rate) / (New heap
memory)" ([GC Guide](https://go.dev/doc/gc-guide)), and "reducing GC frequency may also lead to latency
improvements … not only [from] modifying tuning parameters … but also … the optimizations" that reduce
allocation ([GC Guide](https://go.dev/doc/gc-guide)).

```sh
# WRONG — knob first, no idea what is allocating
GOGC=400 ./server   # papers over a high alloc rate; doubles RAM, may still be GC-bound under load

# RIGHT — find and cut the allocations first; tune only if still GC-bound
go tool pprof -alloc_space http://host:6060/debug/pprof/heap   # which call sites allocate?
#   → reuse buffers (sync.Pool), prealloc slices, stop boxing into interfaces; re-measure GC%
```

*Source: [GC Guide](https://go.dev/doc/gc-guide). Depth: SKILL §1, §6. Routes: `go-perf-pprof-profiling`.*

---

## 2. Confusing GOGC (relative ratio) with GOMEMLIMIT (absolute cap)

**The problem:** The model treats `GOGC` as a memory ceiling — e.g. "set `GOGC=512MB`" — but `GOGC` is a
unitless *percentage* of the live heap, not bytes. `GOGC` default 100 means the GC triggers at "Live
heap + (Live heap + GC roots) * GOGC / 100" ([GC Guide](https://go.dev/doc/gc-guide)); the absolute byte
cap is `GOMEMLIMIT`, "a numeric value in bytes with an optional unit suffix"
([runtime env vars](https://pkg.go.dev/runtime#hdr-Environment_Variables)).

```sh
# WRONG — GOGC is a ratio, not bytes; this is nonsense / ignored
GOGC=512MiB ./server

# RIGHT — ratio for growth trade-off; byte suffix for the cap
GOGC=200 ./server            # collect when heap grows to ~3x live (more RAM, less GC CPU)
GOMEMLIMIT=900MiB ./server   # absolute soft ceiling
```

*Source: [GC Guide](https://go.dev/doc/gc-guide); [runtime env vars](https://pkg.go.dev/runtime#hdr-Environment_Variables). Depth: SKILL §2, §3.*

---

## 3. Setting a GOMEMLIMIT the process can't honor (thrashing)

**The problem:** To "prevent OOMs," the model sets `GOMEMLIMIT` right at (or below) the container limit,
near the live-heap size. When live heap approaches the cap the GC runs "constantly … to maintain an
impossible memory limit," the program **thrashes**, and "an indefinite stall is worse than an
out-of-memory condition, which tends to result in a much faster failure"
([GC Guide](https://go.dev/doc/gc-guide)). The guide is explicit: **"Don't** set a memory limit to avoid
out-of-memory conditions when a program is already close to its environment's memory limits"
([GC Guide](https://go.dev/doc/gc-guide)).

```sh
# WRONG — limit at the container ceiling, no headroom; live heap ~480MiB
GOMEMLIMIT=512MiB ./server   # transient spike → constant GC → indefinite stall

# RIGHT — leave 5–10% headroom AND keep a GOGC floor so the cap is a backstop, not a treadmill
GOGC=50 GOMEMLIMIT=460MiB ./server   # GC paces below the cap; limit only catches spikes
```

*Source: [GC Guide](https://go.dev/doc/gc-guide) (thrashing; "don't set a memory limit … close to … limits"; 5–10% headroom). Depth: SKILL §5.*

---

## 4. GOGC=off with no memory limit on an unbounded-heap service

**The problem:** Chasing throughput, the model sets `GOGC=off` on a long-running server. That is "GOGC
to a value of infinity, as the amount of new memory before a GC is triggered is unbounded"
([GC Guide](https://go.dev/doc/gc-guide)) — the heap grows until OOM. `GOGC=off` is only safe with a
memory limit, since "even when GOGC is set to off, the memory limit is still respected"
([GC Guide](https://go.dev/doc/gc-guide)).

```go
// WRONG — disables GC with no ceiling on a service that allocates forever
func init() { debug.SetGCPercent(-1) } // heap → ∞ → OOM

// RIGHT — off is fine only paired with a soft cap (the resource-economy pattern)
func init() {
	debug.SetGCPercent(-1)
	debug.SetMemoryLimit(900 << 20) // 900 MiB; GC fires only as the heap nears the cap
}
```

*Source: [GC Guide](https://go.dev/doc/gc-guide) (GOGC=off = ∞; limit respected even when off). Depth: SKILL §2, §4.*

---

## 5. Adding a memory ballast in 2026

**The problem:** From pre-1.19 blog lore, the model adds `make([]byte, 10<<30)` to suppress frequent GC.
The ballast is a fragile proxy ("inflate the heap so the doubling rule fires later"); the runtime now
expresses the actual intent directly. `GOMEMLIMIT` (Go 1.19) is "a soft memory limit for the runtime"
([runtime env vars](https://pkg.go.dev/runtime#hdr-Environment_Variables)) and supersedes the trick.

```go
// WRONG — obsolete ballast hack
ballast := make([]byte, 10<<30)
_ = ballast

// RIGHT — state the intent: don't GC until near this many bytes
debug.SetMemoryLimit(10 << 30) // or GOMEMLIMIT=10GiB; respected even with GOGC=off
```

*Source: [Twitch, 2019 — superseded](https://blog.twitch.tv/en/2019/04/10/go-memory-ballast-how-i-learnt-to-stop-worrying-and-love-the-heap/); [runtime env vars](https://pkg.go.dev/runtime#hdr-Environment_Variables) (GOMEMLIMIT). Depth: SKILL §9.*

---

## 6. Misreading GODEBUG=gctrace output / using ReadMemStats to monitor

**The problem:** The model reads the wrong field of a `gctrace` line (e.g. calls the `2%` "pause time")
or polls the stop-the-world `runtime.ReadMemStats` in a loop to watch the heap. The `#%` is the
"percentage of time spent in GC since program start," the STW pauses are the small `clock` phase
numbers, and the modern path is `runtime/metrics`, not `ReadMemStats`
([runtime env vars](https://pkg.go.dev/runtime#hdr-Environment_Variables)).

```go
// WRONG — ReadMemStats stops the world on every call; coarse and perturbing
var m runtime.MemStats
for range time.Tick(time.Second) {
	runtime.ReadMemStats(&m) // STW each second
	_ = m.HeapAlloc
}

// RIGHT — sampled, non-STW runtime/metrics
samples := []metrics.Sample{{Name: "/gc/heap/allocs:bytes"}, {Name: "/sched/pauses/total/gc:seconds"}}
metrics.Read(samples)
```

*Source: [runtime env vars](https://pkg.go.dev/runtime#hdr-Environment_Variables) (gctrace fields; runtime/metrics names). Depth: SKILL §7. Routes: `go-perf-godebug-and-metrics`.*

---

## 7. Ignoring mark-assist time as the high-allocation-rate tell

**The problem:** Seeing high GC CPU, the model lowers `GOGC` (more frequent GC) — the opposite of what
helps — instead of reading the assist breakdown. In `gctrace` the mark/scan CPU triple is "assist time
(GC performed in line with allocation), background GC time, and idle GC time"
([runtime env vars](https://pkg.go.dev/runtime#hdr-Environment_Variables)). Rising **assist** means
goroutines are being conscripted to collect because they out-allocate the background workers; the fix is
to allocate less or *raise* `GOGC`, not lower it.

```text
# WRONG — "GC CPU is high, lower GOGC" → more GCs → even more assist → worse
GOGC=50 ./server

# RIGHT — read the assist column; cut allocations (§1) or RAISE GOGC to collect less often
GODEBUG=gctrace=1 ./server
#   ...0.14+0.31/1.1/0+0.032 ms cpu...   ← first of the /-triple is assist; if it dominates, allocate less
```

*Source: [runtime env vars](https://pkg.go.dev/runtime#hdr-Environment_Variables) (assist/background/idle breakdown). Depth: SKILL §6, §7.*

---

## 8. Reading a GC delta across a 1.25→1.26 upgrade without re-baselining

**The problem:** The model benchmarks before and after a Go upgrade and credits its code change for a GC
improvement that was actually **Green Tea GC** flipping on. It was an opt-in experiment in 1.25
(`GOEXPERIMENT=greenteagc`, [Go 1.25](https://go.dev/doc/go1.25)) and "is now enabled by default" in 1.26
([Go 1.26](https://go.dev/doc/go1.26)) — a "10–40% reduction in garbage collection overhead" shift in the
baseline ([Go 1.26](https://go.dev/doc/go1.26)) that has nothing to do with the diff under test.

```sh
# WRONG — different Go toolchains across the A/B; Green Tea confounds the result
go1.25 test -bench=. > old.txt   # experiment OFF
go1.26 test -bench=. > new.txt   # Green Tea default ON → "my change cut GC 20%!" (it didn't)

# RIGHT — pin one toolchain; isolate Green Tea as its own measured change
go1.26 test -bench=. > old.txt
go1.26 test -bench=. > new.txt   # same runtime both sides
# to measure Green Tea itself: GOEXPERIMENT=nogreenteagc vs default, same toolchain
```

*Source: [Go 1.25](https://go.dev/doc/go1.25); [Go 1.26](https://go.dev/doc/go1.26) (Green Tea default, opt-out `nogreenteagc`). Depth: SKILL §10. Routes: `go-perf-methodology`.*

---

## 9. Calling runtime.GC() on a hot path to "control" collection

**The problem:** To "keep memory low," the model sprinkles `runtime.GC()` into request handling. Each
call forces a full collection (it shows as `(forced)` in `gctrace`,
[runtime env vars](https://pkg.go.dev/runtime#hdr-Environment_Variables)), defeating the concurrent
pacer and adding STW pauses to the very path it meant to speed up. Heap size is controlled declaratively
by `GOGC`/`GOMEMLIMIT`, not imperatively per request.

```go
// WRONG — force a full GC inside the handler
func handle(w http.ResponseWriter, r *http.Request) {
	defer runtime.GC() // STW + full collection on every request
	// ...
}

// RIGHT — set the policy once; let the pacer schedule collection concurrently
func init() { debug.SetMemoryLimit(900 << 20) } // GC fires as needed, off the request path
```

*Source: [runtime env vars](https://pkg.go.dev/runtime#hdr-Environment_Variables) ((forced) GC); [GC Guide](https://go.dev/doc/gc-guide) (declarative pacing). Depth: SKILL §4, §7.*
