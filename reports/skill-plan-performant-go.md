# Phase 2 Skill Plan: Performant / Fast Go

Decomposition of the Phase 1 research (`reports/skill-research-performant-go.md`) into a concrete, buildable set of agent skills. Methodology per the `skill-plan` skill: one skill = one coherent surface with its own primary sources and its own cluster of LLM mistakes; every skill routes correctness/idiom back to the existing `golang` marketplace and owns only the performance/throughput/allocation depth.

Target Go version: 1.25 (Aug 2025) / 1.26 (Feb 2026). All `[VERIFY]` flags from research are carried into "Open Questions" below.

---

## 1. Skill Set Overview

**Total: 1 foundation + 29 leaf skills = 30 skills.** This is intentionally at the upper end (the user asked for deep, "many many" coverage and to lean toward more, not fewer). Every leaf below was checked against the bar "can it stand alone with its own primary sources AND its own cluster of LLM mistakes" — all 29 pass. The handful of closest-call merges (where research itself noted a fold option) are surfaced in §5 as reversible levers the user can pull to collapse the set toward ~26 if desired.

**Naming scheme:** every skill is `go-perf-*` (kebab-case). This namespaces the plugin cleanly against the sibling `golang` marketplace's `go-*` skills and makes the routing direction obvious: `go-perf-sync-pool` (this plugin, performance depth) routes its correctness rules to `go-sync-primitives` (the marketplace, idiom/correctness).

**Thesis (one paragraph):** The existing `go-performance` skill is the *measure-first overview* — it owns the discipline headline (profile → change one thing → measure), the tool-selection table at altitude, benchstat/pprof/escape/PGO basics, and the "free runtime wins." This plugin is **the deep engineering layer beneath that overview**: the pprof subcommands and labels, the execution tracer and flight recorder, allocator internals and `sync.Pool` mechanics, GC pacer/`GOMEMLIMIT` tuning, field alignment and false sharing, bounds-check elimination, SIMD, zero-copy I/O, contention diagnosis and sharding, and the statistical method behind a trustworthy A/B. `go-performance` stays the router/parent; `go-perf-methodology` is its **deep peer** — the foundation every other `go-perf-*` skill defers its "should I even do this / how do I know it worked" judgment to. Each leaf skill opens by routing correctness to the relevant `go-*` marketplace skill, then claims only the performance depth that overview-level skills leave on the table.

**Shared frontmatter (every skill):**

```yaml
allowed-tools: Read, Glob, Grep
compatibility: "Claude Code, Codex CLI, Gemini CLI"
```

---

## 2. Foundation Skill

### `go-perf-methodology` ⭐ FOUNDATION / reference implementation (build FIRST)

This is the deep peer of `go-performance` and the reference implementation for the whole plugin — its structure, citation density, routing block, and `references/` layout are the template every other `go-perf-*` skill copies.

- **name:** `go-perf-methodology`
- **description:**
  > Guides performance engineering in Go as a measure-first discipline at depth — the tool-selection matrix (when a benchmark answers the question vs a CPU profile vs the execution tracer vs a heap profile vs escape analysis), Brendan Gregg's USE method for resource saturation, statistical rigor over single-run eyeballing, allocation-rate as the dominant GC lever, perf budgets, micro-vs-macro benchmark design, and gating regressions in CI. Defers the high-level loop (profile, change one thing, measure) to go-performance and owns the depth beneath it. Auto-invokes when planning a Go optimization, choosing which diagnostic to run, setting a perf budget, or deciding whether a change is worth it, and on "make this faster", "is this worth optimizing", "which profiler do I use" requests. The root every other go-perf-* skill defers its "should I" judgment to.
- **Scope — OWNS:** the decision layer — *which* tool answers *which* question, USE method, statistical/methodological rigor at depth, perf budgets, CI regression gating philosophy, the order of operations when a real system is slow. **ROUTES:** the high-level 3-step loop and the altitude tool table → `go-performance`; benchmark mechanics → `go-testing-advanced`; the statistics themselves → `go-perf-benchmarking-statistics`.
- **Primary sources:** Rob Pike "Notes on Programming in C" (https://www.lysator.liu.se/c/pikestyle.html); Knuth premature-optimization; Brendan Gregg USE method (https://www.brendangregg.com/usemethod.html); dgryski go-perfbook (https://github.com/dgryski/go-perfbook); Go Diagnostics (https://go.dev/doc/diagnostics).
- **Top LLM mistakes corrected:** (1) optimizing with no profile at all; (2) choosing the wrong diagnostic — reaching for a CPU profile when the problem is latency/scheduling (a tracer job); (3) trusting one benchmark run as proof; (4) optimizing a cold path for a big % win that moves nothing; (5) no CI gate, so regressions land silently; (6) confusing "fast in a microbenchmark" with "fast in production."
- **Dependencies:** none (root). Referenced BY every other `go-perf-*` skill.

---

## 3. Per-Skill Specs (29 leaf skills)

### Benchmarking & measurement

#### `go-perf-benchmarking-statistics`
- **description:**
  > Guides trustworthy Go benchmark measurement — running each side at least 10 times with -count and feeding old.txt/new.txt to benchstat, reading its confidence interval, p-value (Mann-Whitney U) and geomean instead of eyeballing one ns/op, the difference between a real delta and a "~" no-significant-difference, designing micro-vs-macro benchmarks that don't lie, reproducible environments (perflock, pinned CPU governor, fixed GOMAXPROCS, disabled turbo), b.ReportMetric/SetBytes for custom throughput units, and gating regressions in CI. Auto-invokes when comparing benchmark runs, running benchstat, writing a perf A/B, or setting up a benchmark environment, and on "is this change real", "did this actually get faster", "why are my benchmarks noisy" requests. Routes b.Loop/ReportAllocs/ResetTimer/RunParallel mechanics to go-testing-advanced.
- **Scope — OWNS:** the statistical method and benchmark *design* — benchstat, p-values, geomean, sample size, reproducible env, perflock, A/B method, CI gating, "microbenchmarks lie." **ROUTES:** loop mechanics (`for b.Loop()`, `b.ReportAllocs`, `b.ResetTimer`, `b.RunParallel`, the sink/DCE trap) → `go-testing-advanced`; the altitude benchstat mention → `go-performance`.
- **Primary sources:** https://pkg.go.dev/golang.org/x/perf/cmd/benchstat ; benchmath/benchproc/benchseries packages; https://go.dev/wiki/BenchmarkFormat ; https://pkg.go.dev/golang.org/x/perf/benchfmt ; https://dave.cheney.net/2013/06/30/how-to-write-benchmarks-in-go ; https://github.com/aclements/perflock ; https://pkg.go.dev/testing#B ; https://github.com/dgryski/go-perfbook.
- **Top LLM mistakes corrected:** (1) declaring a winner from two single `ns/op` numbers; (2) omitting `-benchmem`; (3) `-count=1` so the U-test has no power; (4) leaving `-run=.` so package tests run during the bench; (5) treating a cache-hot, GC-free, uncontended microbenchmark as production truth; (6) `b.StopTimer`/`StartTimer` in a tight loop, which itself dominates.
- **Dependencies:** `go-perf-methodology`.

### Profiling & tracing

#### `go-perf-pprof-profiling`
- **description:**
  > Guides deep pprof use beyond top/list — the full CPU and heap workflow (top, top -cum, list, disasm, peek, web, tree), the inuse_space-vs-alloc_space / inuse_objects-vs-alloc_objects distinction that trips everyone up, differential profiling with -diff_base/-base to compare two profiles, profile labels (pprof.Do/pprof.Labels) for per-endpoint attribution, and safely exposing net/http/pprof in production plus continuous profiling with Pyroscope/Parca. Auto-invokes when profiling CPU or heap, reading a pprof profile, attributing allocations, diffing profiles, adding profile labels, or wiring up production/continuous profiling, and on "where is the time going", "what is allocating", "profile this server" requests. Routes the altitude pprof intro to go-performance and block/mutex contention profiles to go-perf-block-mutex-profiles.
- **Scope — OWNS:** CPU+heap pprof at depth, all subcommands, `-cum`, inuse-vs-alloc, differential profiling, labels, and production/continuous profiling (net/http/pprof safety, Pyroscope/Parca, diffing over time). **ROUTES:** the headline pprof intro → `go-performance`; contention (block/mutex/goroutine) → `go-perf-block-mutex-profiles`; latency/scheduling visualization → `go-perf-execution-tracer`.
- **Primary sources:** https://go.dev/doc/diagnostics ; https://go.dev/blog/pprof ; https://pkg.go.dev/runtime/pprof ; https://pkg.go.dev/net/http/pprof ; https://pkg.go.dev/runtime/pprof#Do ; https://rakyll.org/profiler-labels/ ; https://github.com/google/pprof/blob/main/doc/README.md ; https://grafana.com/oss/pyroscope/ ; https://www.parca.dev/.
- **Top LLM mistakes corrected:** (1) confusing `-inuse_space` (live now) with `-alloc_space` (cumulative since start); (2) never using labels, so per-handler attribution is impossible; (3) not knowing differential profiling exists; (4) profiling CPU and memory at once and skewing both; (5) exposing `net/http/pprof` on a public port; (6) not sampling in production / not diffing profiles over time.
- **Dependencies:** `go-perf-methodology`; pairs with `go-perf-block-mutex-profiles`, `go-perf-execution-tracer`.

#### `go-perf-block-mutex-profiles`
- **description:**
  > Guides contention diagnosis in Go — the block, mutex, and goroutine profiles that are OFF by default and need runtime.SetBlockProfileRate(n) and runtime.SetMutexProfileFraction(n) before they record anything, reading them to find which lock or channel goroutines are stalling on, the goroutine profile for leak and pile-up detection, and connecting a hot mutex back to a sharding or batching fix. Auto-invokes when diagnosing lock or channel contention, enabling block/mutex profiling, reading a goroutine dump, or chasing "why is this blocking", "where is the contention", "goroutines are piling up" requests. Routes lock correctness to go-sync-primitives, the sharding fix to go-perf-contention-and-sharding, and CPU/heap profiling to go-perf-pprof-profiling.
- **Scope — OWNS:** block/mutex/goroutine profiles, the rate/fraction enablement gotcha, reading contention. **ROUTES:** CPU/heap → `go-perf-pprof-profiling`; the actual contention *fix* → `go-perf-contention-and-sharding` and `go-perf-atomics-vs-locks`; lock correctness → `go-sync-primitives`.
- **Primary sources:** https://go.dev/doc/diagnostics ; https://pkg.go.dev/runtime#SetBlockProfileRate ; https://pkg.go.dev/runtime#SetMutexProfileFraction ; https://pkg.go.dev/net/http/pprof ; https://github.com/google/pprof/blob/main/doc/README.md.
- **Top LLM mistakes corrected:** (1) expecting a block/mutex profile to have data without setting the rate/fraction; (2) not knowing the goroutine profile reveals leaks/pile-ups; (3) reaching for a CPU profile to explain blocking (CPU profile is blind to off-CPU waits); (4) leaving block profiling at an expensive rate in production; (5) reading a mutex profile but not translating it into sharding/batching.
- **Dependencies:** `go-perf-methodology`, `go-perf-pprof-profiling`; pairs with `go-perf-contention-and-sharding`.

#### `go-perf-execution-tracer`
- **description:**
  > Guides the Go execution tracer for latency, scheduling, and GC problems that pprof cannot see — runtime/trace plus go tool trace, instrumenting code with trace regions, tasks, and logs (trace.WithRegion/NewTask/Log), reading the goroutine-analysis and scheduler-latency views, and the Go 1.25 flight recorder (trace.FlightRecorder) that keeps a sliding in-memory window and snapshots AFTER a bad event fires so you capture the trace of the incident, not the aftermath. Auto-invokes when investigating tail latency, scheduler stalls, goroutine blocking over time, or GC pauses, when adding trace regions/tasks, or on "why is this slow sometimes", "capture a trace when X happens", "what is the scheduler doing" requests. Routes CPU hotspots to go-perf-pprof-profiling and GC tuning to go-perf-gc-tuning.
- **Scope — OWNS:** `runtime/trace`, `go tool trace`, regions/tasks/logs, the flight recorder (1.25), latency/scheduling/GC visualization. **ROUTES:** CPU hotspot attribution → `go-perf-pprof-profiling`; GC knob tuning → `go-perf-gc-tuning`; scheduler internals → `go-perf-goroutines-scheduler`.
- **Primary sources:** https://pkg.go.dev/runtime/trace ; https://go.dev/doc/diagnostics#execution-tracer ; https://go.dev/blog/execution-traces-2024 ; https://pkg.go.dev/runtime/trace#WithRegion ; https://pkg.go.dev/runtime/trace#NewTask ; https://go.dev/blog/flight-recorder.
- **Top LLM mistakes corrected:** (1) reaching for pprof when the question is latency/scheduling (the tracer's job); (2) not knowing the flight recorder exists for "capture the trace after the bad thing happened"; (3) never instrumenting with regions/tasks, so the timeline is unreadable; (4) collecting a trace but not knowing which view answers which question; (5) leaving full tracing on continuously (overhead) instead of the flight recorder window.
- **Dependencies:** `go-perf-methodology`; pairs with `go-perf-goroutines-scheduler`, `go-perf-gc-tuning`.

### Compiler / allocation analysis

#### `go-perf-escape-analysis`
- **description:**
  > Guides reading Go escape analysis to know what actually heap-allocates — running go build -gcflags=-m (and -m -m for the reasoning), interpreting "moved to heap"/"escapes to heap"/"does not escape", and recognizing the triggers that force the heap: returning a pointer to a local that outlives the frame, boxing a concrete value into an interface/any (including every fmt argument), closures capturing by reference, and slices/maps/elements the compiler cannot bound. Auto-invokes when checking whether code allocates, reading -gcflags=-m output, reducing heap pressure, or on "does this escape", "why is this allocating", "stack or heap" requests. Routes the altitude escape intro to go-performance and inlining's effect on escape to go-perf-inlining.
- **Scope — OWNS:** reading `-gcflags=-m`/`-m=2`, the full catalog of escape triggers, stack-vs-heap reasoning. **ROUTES:** the headline escape intro → `go-performance`; how inlining can keep a returned pointer on the caller's stack → `go-perf-inlining`; allocator cost of an escape → `go-perf-allocator-internals`.
- **Primary sources:** https://github.com/golang/go/wiki/CompilerOptimizations ; `src/cmd/compile/internal/escape/`; https://dave.cheney.net/2014/06/07/five-things-that-make-go-fast ; https://dave.cheney.net/2018/01/08/gos-hidden-pragmas ; https://pkg.go.dev/cmd/compile#hdr-Compiler_Directives.
- **Top LLM mistakes corrected:** (1) asserting "this doesn't allocate" with no `-m` evidence; (2) not knowing interface/`any` boxing escapes; (3) believing a returned `*T` always escapes (inlining can keep it on-stack); (4) assuming small structs never heap-allocate; (5) ignoring that `fmt.Sprintf` and append-to-an-escaping-slice force heap; (6) misreading the multi-level `-m -m`.
- **Dependencies:** `go-perf-methodology`; tightly cross-linked with `go-perf-inlining`, `go-perf-allocator-internals`.

#### `go-perf-inlining`
- **description:**
  > Guides Go inlining as a performance lever — mid-stack inlining, the ~80-node cost budget, and what blocks a function from inlining (historically closures over loops, defer, recover, go statements, type switches), reading "can inline"/"inlining call to" from -gcflags=-m, forcing or preventing it with //go:noinline, and why inlining matters downstream: it unlocks bounds-check elimination and devirtualization and lets PGO inline measured-hot calls. Auto-invokes when checking why a function is or isn't inlined, tuning a hot leaf function, reading inlining diagnostics, or on "why won't this inline", "make this hot path inline", "reduce call overhead" requests. Routes BCE to go-perf-bounds-check-elimination, devirtualization/PGO to go-perf-pgo, and escape interaction to go-perf-escape-analysis.
- **Scope — OWNS:** mid-stack inlining, the budget, inlining blockers, `//go:noinline`, inlining's role as enabler. **ROUTES:** BCE → `go-perf-bounds-check-elimination`; PGO-driven inlining + devirtualization → `go-perf-pgo`; escape interaction → `go-perf-escape-analysis`.
- **Primary sources:** https://dave.cheney.net/2020/04/25/inlining-optimisations-in-go ; https://github.com/golang/go/wiki/CompilerOptimizations ; https://pkg.go.dev/cmd/compile#hdr-Compiler_Directives.
- **Top LLM mistakes corrected:** (1) not knowing the inlining budget exists or what blows it; (2) assuming `defer`/`recover`/closures are free in a hot leaf; (3) reaching for `//go:noinline` without understanding it; (4) not realizing inlining is the precondition for BCE/devirtualization; (5) hand-splitting a function to "force inlining" without checking `-m`.
- **Dependencies:** `go-perf-methodology`, `go-perf-escape-analysis`; enables `go-perf-bounds-check-elimination`, `go-perf-pgo`.

#### `go-perf-bounds-check-elimination`
- **description:**
  > Guides writing bounds-check-friendly Go — how the compiler proves an index is in range and elides the check, the hoisting idiom (_ = s[n-1] or slicing s = s[:n] once up front) that lets a loop drop per-iteration checks, why re-indexing s[i] repeatedly defeats BCE, and verifying every elimination with go build -gcflags='-d=ssa/check_bce/debug=1'. Auto-invokes when optimizing a tight indexing loop, eliminating bounds checks, reading BCE diagnostics, or on "remove the bounds check", "why is this loop checking bounds", "make this array loop faster" requests. Routes inlining (a precondition for some BCE) to go-perf-inlining and slice mechanics to go-slices-and-maps.
- **Scope — OWNS:** BCE-friendly loop patterns, the SSA debug verification flag, the bounds-proof idioms. **ROUTES:** inlining as precondition → `go-perf-inlining`; slice semantics → `go-slices-and-maps`; SIMD as the next step → `go-perf-simd`.
- **Primary sources:** https://go101.org/article/bounds-check-elimination.html ; `go build -gcflags='-d=ssa/check_bce/debug=1'`; https://github.com/golang/go/wiki/CompilerOptimizations.
- **Top LLM mistakes corrected:** (1) re-indexing `s[i]` multiple times per iteration, re-checking each time; (2) not hoisting a single proof (`_ = s[n-1]`) before the loop; (3) claiming a loop is bounds-check-free with no SSA-debug evidence; (4) reordering index expressions in a way the prover can't follow; (5) over-using `unsafe` to dodge a check the compiler would have elided anyway.
- **Dependencies:** `go-perf-methodology`, `go-perf-inlining`.

#### `go-perf-compiler-intrinsics`
- **description:**
  > Guides Go's compiler intrinsics and microarchitecture targeting — using math/bits (LeadingZeros, TrailingZeros, OnesCount, RotateLeft) which the compiler lowers to single CPU instructions instead of hand-rolled bit loops, choosing a GOAMD64 level (v1-v4) or GOARM64/GORISCV64 for deployment-known CPUs to unlock newer instructions, and understanding the register-based calling convention (1.17+) and real function-call overhead. Auto-invokes when writing bit-manipulation code, counting bits, choosing a build target microarchitecture, reasoning about call overhead, or on "faster popcount", "use the CPU instruction", "what GOAMD64 should I build" requests. Routes SIMD vectorization to go-perf-simd, inlining to go-perf-inlining, and bit/number correctness to the relevant go-* skills.
- **Scope — OWNS:** `math/bits` intrinsics, `GOAMD64`/`GOARM64`/`GORISCV64` levels, register calling convention, call-overhead reasoning. **ROUTES:** vectorization → `go-perf-simd`; inlining → `go-perf-inlining`; PGO devirtualization → `go-perf-pgo`.
- **Primary sources:** https://pkg.go.dev/math/bits ; https://go.dev/wiki/MinimumRequirements#amd64 ; https://go.dev/doc/install/source#environment ; https://pkg.go.dev/cmd/compile#hdr-Compiler_Directives.
- **Top LLM mistakes corrected:** (1) hand-rolling popcount/clz instead of `math/bits.OnesCount`/`LeadingZeros`; (2) not knowing `GOAMD64=v3` exists for known-modern fleets; (3) assuming interface calls are free (they block inlining unless devirtualized); (4) ignoring the register calling convention when reasoning about call cost; (5) reaching for assembly where an intrinsic already exists.
- **Dependencies:** `go-perf-methodology`; pairs with `go-perf-inlining`, `go-perf-simd`.

#### `go-perf-pgo`
- **description:**
  > Guides Profile-Guided Optimization end-to-end, deeper than the overview's name-drop — collecting a representative CPU profile from production (not a synthetic microbenchmark), committing it as default.pgo in the main package so go build auto-enables it and builds stay reproducible, and what PGO actually buys: more aggressive inlining of measured-hot functions and devirtualization of interface calls into direct (inlinable) calls. Auto-invokes when setting up PGO, collecting or refreshing a default.pgo, reasoning about devirtualization, or on "enable PGO", "why isn't my profile helping", "speed up hot interface calls" requests. Routes the PGO headline to go-performance, inlining mechanics to go-perf-inlining, and profile collection to go-perf-pprof-profiling.
- **Scope — OWNS:** PGO workflow at depth, `default.pgo` lifecycle, devirtualization, profile representativeness. **ROUTES:** the headline PGO mention → `go-performance`; inlining mechanics → `go-perf-inlining`; collecting the profile → `go-perf-pprof-profiling`.
- **Primary sources:** https://go.dev/doc/pgo ; https://go.dev/blog/pgo.
- **Top LLM mistakes corrected:** (1) collecting the PGO profile from a synthetic benchmark instead of production; (2) not committing `default.pgo`, breaking reproducibility; (3) never refreshing the profile as code drifts; (4) not knowing PGO does devirtualization, not just inlining; (5) expecting huge wins (it's a measured 2–14%, free but modest).
- **Dependencies:** `go-perf-methodology`, `go-perf-inlining`, `go-perf-pprof-profiling`.

#### `go-perf-simd`
- **description:**
  > Guides vectorization in Go — the experimental simd package (Go 1.26, GOEXPERIMENT=simd, amd64-only, 128/256/512-bit vector types like Int8x16/Float64x8 with an explicitly unstable API), when SIMD is worth it (wide data-parallel hot loops the profile proves dominant) versus the Plan 9 assembly fallback for portable hand-vectorization, and the //go:noescape contract for assembly declarations. Auto-invokes when vectorizing a hot numeric loop, evaluating the 1.26 simd experiment, writing or reviewing Go assembly for performance, or on "use SIMD", "vectorize this", "can I parallelize this loop at the instruction level" requests. Routes intrinsics to go-perf-compiler-intrinsics and BCE (do that first) to go-perf-bounds-check-elimination.
- **Scope — OWNS:** the 1.26 `simd` experiment, Plan 9 assembly for vectorization, `//go:noescape`, the "is SIMD worth it" decision. **ROUTES:** scalar intrinsics → `go-perf-compiler-intrinsics`; BCE prerequisite → `go-perf-bounds-check-elimination`; the measure-first gate → `go-perf-methodology`.
- **Primary sources:** https://github.com/golang/go/issues/73787 (simd proposal); `GOEXPERIMENT=simd`; https://go.dev/doc/asm ; https://pkg.go.dev/cmd/compile#hdr-Compiler_Directives.
- **Top LLM mistakes corrected:** (1) not knowing the 1.26 `simd` experiment exists; (2) treating the experimental API as stable; (3) reaching for SIMD before proving the loop is the bottleneck; (4) writing `//go:noescape` on assembly that actually leaks pointers (UB); (5) assuming SIMD is cross-arch (it's amd64-only in the experiment).
- **Dependencies:** `go-perf-methodology`, `go-perf-compiler-intrinsics`, `go-perf-bounds-check-elimination`.

### Memory, allocation & GC

#### `go-perf-allocator-internals`
- **description:**
  > Guides what an allocation actually costs in Go — the runtime allocator path (mcache to mcentral to mheap), size classes and how rounding up to the next class wastes memory, the tiny allocator that packs small no-pointer objects, and the crucial scan-vs-no-scan span distinction (pointer-free objects land in no-scan spans the GC never has to walk). Auto-invokes when reasoning about allocation cost, sizing objects to size classes, reducing GC scan work, or on "what does this allocation cost", "why is the GC scanning so much", "how big is this really" requests. Routes escape analysis (what allocates) to go-perf-escape-analysis, struct field layout to go-perf-struct-layout, and GC tuning to go-perf-gc-tuning.
- **Scope — OWNS:** allocator internals, size classes, tiny allocator, mcache/mcentral/mheap, scan-vs-no-scan spans, true cost of "1 alloc." **ROUTES:** what escapes → `go-perf-escape-analysis`; field ordering → `go-perf-struct-layout`; GC knobs → `go-perf-gc-tuning`; pooling → `go-perf-sync-pool`.
- **Primary sources:** `src/runtime/malloc.go`, `src/runtime/sizeclasses.go`, `src/runtime/mheap.go`, `src/runtime/mcache.go`; https://andrestc.com/post/go-memory-allocation-pt1/ ; https://go.dev/doc/gc-guide ; `src/runtime/mbitmap.go`.
- **Top LLM mistakes corrected:** (1) treating "1 alloc/op" as a fixed cost regardless of size class; (2) not knowing pointer-free structs skip GC scanning; (3) ignoring size-class rounding waste; (4) assuming many small allocs are as cheap as one big one; (5) not realizing the tiny allocator packs sub-16B no-pointer objects.
- **Dependencies:** `go-perf-methodology`, `go-perf-escape-analysis`; pairs with `go-perf-struct-layout`, `go-perf-gc-tuning`.

#### `go-perf-sync-pool`
- **description:**
  > Guides sync.Pool as a performance tool, deeper than its "items are transient" rule — the per-P private/shared structure and the victim cache that lets an item survive exactly one GC, why you store POINTERS (or pointer-wrapping structs) not values to avoid boxing on Get, resetting an object's state before Put, and when a pool actually helps (high-churn fungible scratch like byte buffers under load) versus when it hurts (low churn, or retaining large buffers that bloat live heap). Auto-invokes when adding or reviewing a sync.Pool, pooling buffers, reducing allocation churn, or on "should I pool this", "why is my pool not helping", "reuse these buffers" requests. Routes the transient-items rule and copylock to go-sync-primitives.
- **Scope — OWNS:** `sync.Pool` performance engineering — per-P pools, victim cache, GC interaction, pointer-vs-value, reset discipline, helps-vs-hurts. **ROUTES:** the "items are transient" correctness rule, copylock → `go-sync-primitives`; the altitude pool mention → `go-performance`; allocator cost → `go-perf-allocator-internals`.
- **Primary sources:** https://pkg.go.dev/sync#Pool ; `src/sync/pool.go`; https://go.dev/doc/gc-guide.
- **Top LLM mistakes corrected:** (1) pooling values not pointers, so `Get` boxes/escapes anyway; (2) forgetting to reset state before `Put` (stale data leaks across uses); (3) assuming pooled items persist; (4) pooling on a low-churn path where it's pure overhead; (5) retaining oversized buffers in the pool, inflating live heap; (6) using a pool where a per-goroutine reused buffer would be simpler.
- **Dependencies:** `go-perf-methodology`, `go-perf-allocator-internals`; routes to `go-sync-primitives`.

#### `go-perf-struct-layout`
- **description:**
  > Guides struct memory layout for performance — how field ordering and alignment create padding (a poorly ordered struct can be much larger than necessary), ordering fields largest-to-smallest to minimize padding, the fieldalignment analyzer (go vet pass, fieldalignment -fix ./...) to catch it mechanically, verifying with unsafe.Sizeof/Alignof/Offsetof, making structs pointer-free so the GC skips them, and struct-of-arrays vs array-of-structs for cache-friendly access. Auto-invokes when defining or reviewing a struct's fields, shrinking a hot struct, running fieldalignment, choosing SoA vs AoS, or on "why is this struct so big", "reduce padding", "make this cache-friendly" requests. Routes false-sharing/cache-line padding to go-perf-false-sharing and GC scan cost to go-perf-allocator-internals.
- **Scope — OWNS:** field alignment/padding, `fieldalignment`, `unsafe.Sizeof/Alignof/Offsetof`, pointer-free structs for GC, the SoA-vs-AoS layout decision. **ROUTES:** cache-line padding to prevent false sharing → `go-perf-false-sharing`; GC scan cost → `go-perf-allocator-internals`; ring buffers/intrusive structures → `go-perf-data-oriented-layout`.
- **Primary sources:** https://pkg.go.dev/golang.org/x/tools/go/analysis/passes/fieldalignment ; https://research.swtch.com/godata ; `unsafe.Sizeof`/`Alignof`/`Offsetof`; https://github.com/dgryski/go-perfbook.
- **Top LLM mistakes corrected:** (1) ignoring field order, leaving padding bloat; (2) not running `fieldalignment`; (3) not realizing pointer-free structs avoid GC scanning; (4) guessing struct size instead of `unsafe.Sizeof`; (5) defaulting to AoS where SoA would be far more cache-friendly.
- **Dependencies:** `go-perf-methodology`, `go-perf-allocator-internals`; cross-linked with `go-perf-false-sharing`, `go-perf-data-oriented-layout`.

#### `go-perf-false-sharing`
- **description:**
  > Guides eliminating false sharing in Go — when independent variables that two cores write land on the same 64-byte cache line, every write bounces the line between cores and silently tanks scalability, most often with per-shard or per-CPU counters; the fix is padding hot fields to a cache line with [N]byte padding or cpu.CacheLinePad from golang.org/x/sys/cpu, and recognizing the symptom (a parallel benchmark that doesn't scale with cores). Auto-invokes when writing per-core/per-shard counters or hot concurrent fields, diagnosing poor multi-core scaling, padding to cache lines, or on "why doesn't this scale", "false sharing", "pad this counter" requests. Routes struct layout to go-perf-struct-layout, atomics to go-perf-atomics-vs-locks, and contention profiling to go-perf-block-mutex-profiles.
- **Scope — OWNS:** false sharing as a distinct cache-coherency mental model, `cpu.CacheLinePad`, padding hot counters, the non-scaling symptom. **ROUTES:** general field layout/padding → `go-perf-struct-layout`; atomic counter cost → `go-perf-atomics-vs-locks`; measuring it → `go-perf-benchmarking-statistics`.
- **Primary sources:** https://en.wikipedia.org/wiki/False_sharing ; https://pkg.go.dev/golang.org/x/sys/cpu#CacheLinePad ; https://github.com/dgryski/go-perfbook.
- **Top LLM mistakes corrected:** (1) packing per-core counters adjacently, causing line bouncing; (2) blaming the algorithm when a parallel benchmark won't scale; (3) not knowing `cpu.CacheLinePad` exists; (4) padding the wrong field or under-padding (<64B); (5) over-padding everything, wasting memory where there's no contention.
- **Dependencies:** `go-perf-methodology`, `go-perf-struct-layout`; pairs with `go-perf-atomics-vs-locks`.

#### `go-perf-gc-tuning`
- **description:**
  > Guides Go GC tuning, deeper than the overview's free-wins headline — GOGC (relative heap-growth target) vs GOMEMLIMIT (absolute soft memory cap) and how they interact, the pacer's cost model, why memory ballast is obsolete in 2026 (superseded by GOMEMLIMIT since 1.19), reading GODEBUG=gctrace=1 and the modern runtime/metrics GC names (/gc/heap/allocs:bytes, /gc/pauses:seconds, /gc/gogc:percent, /gc/gomemlimit:bytes), Green Tea GC (1.25 experiment, default 1.26), and the fact that the biggest GC lever is usually reducing allocation rate, not turning knobs. Auto-invokes when tuning GOGC/GOMEMLIMIT, reading gctrace, diagnosing GC overhead or OOMs, or on "tune the GC", "reduce GC pressure", "GOGC or GOMEMLIMIT" requests. Routes allocation reduction to go-perf-allocator-internals and tail latency to go-perf-tail-latency.
- **Scope — OWNS:** `GOGC`, `GOMEMLIMIT`, pacer model, ballast-is-obsolete, `gctrace`, GC `runtime/metrics`, Green Tea GC, allocation-rate-as-primary-lever. **ROUTES:** reducing allocations at the source → `go-perf-allocator-internals`, `go-perf-sync-pool`; p99/coordinated-omission methodology → `go-perf-tail-latency`; the runtime/metrics catalog → `go-perf-godebug-and-metrics`.
- **Primary sources:** https://go.dev/doc/gc-guide ; https://pkg.go.dev/runtime/debug#SetMemoryLimit ; https://go.dev/blog/greenteagc ; https://github.com/golang/go/issues/73581 ; https://blog.twitch.tv/en/2019/04/10/go-memory-ballast-how-i-learnt-to-stop-worrying-and-love-the-heap/ (note: superseded); `src/runtime/metrics/description.go`.
- **Top LLM mistakes corrected:** (1) adding a GC ballast in 2026 instead of `GOMEMLIMIT`; (2) confusing GOGC (relative) with GOMEMLIMIT (absolute); (3) tuning GOGC for latency when the real fix is fewer allocations; (4) setting GOMEMLIMIT with no GOGC floor (GC thrashing); (5) using `runtime.ReadMemStats` instead of `runtime/metrics`; (6) assuming Go STW pauses are long.
- **Dependencies:** `go-perf-methodology`, `go-perf-allocator-internals`; pairs with `go-perf-tail-latency`, `go-perf-godebug-and-metrics`.

#### `go-perf-tail-latency`
- **description:**
  > Guides tail-latency engineering in Go — measuring p99/p999 rather than the mean, avoiding coordinated omission in load tests (Gil Tene: a dropped slow request hides the worst latencies), using HDR-style histograms, reading /gc/pauses:seconds and /sched/latencies:seconds from runtime/metrics, and the central insight that lowering allocation rate lowers GC frequency which is the dominant tail-latency lever, ahead of any GC knob. Auto-invokes when investigating tail/p99 latency, designing a load test, measuring latency distributions, or on "why are p99 spikes happening", "reduce tail latency", "my load test latencies look wrong" requests. Routes GC knobs to go-perf-gc-tuning, the tracer to go-perf-execution-tracer, and scheduler latency to go-perf-goroutines-scheduler.
- **Scope — OWNS:** tail-latency methodology — p99/p999, coordinated omission, histograms, allocation-rate→GC-frequency framing, scheduler/GC latency metrics. **ROUTES:** GC knobs → `go-perf-gc-tuning`; capturing a latency incident → `go-perf-execution-tracer` (flight recorder); scheduler stalls → `go-perf-goroutines-scheduler`.
- **Primary sources:** https://go.dev/doc/gc-guide#Latency ; https://www.youtube.com/watch?v=lJ8ydIuPFeU (Gil Tene, coordinated omission); `runtime/metrics` `/gc/pauses:seconds`, `/sched/latencies:seconds`.
- **Top LLM mistakes corrected:** (1) reporting the mean for a latency-sensitive service; (2) coordinated omission in the load generator; (3) tuning GOGC when fewer allocations is the real fix; (4) assuming Go STW dominates the tail (it's sub-ms); (5) not reading scheduler-latency metrics for off-CPU stalls.
- **Dependencies:** `go-perf-methodology`, `go-perf-gc-tuning`; pairs with `go-perf-execution-tracer`.

### Data structures (perf depth)

#### `go-perf-slices`
- **description:**
  > Guides high-throughput slice usage beyond correctness — the growslice growth factors (roughly 2x while small, tapering toward ~1.25x when large; cite the source, not folklore), preallocating with make([]T, 0, n) or slices.Grow when the final size is known to avoid repeated grow-and-copy, reusing a slice with s = s[:0] to keep capacity across iterations, batching appends, and using a slice-backed ring buffer instead of an allocating container/list. Auto-invokes when appending in a loop, sizing a slice, reusing slice buffers, building a ring buffer, or on "preallocate this", "stop reallocating", "why so many allocations in this append loop" requests. Routes slice aliasing/3-index/Clone correctness to go-slices-and-maps and SoA layout to go-perf-data-oriented-layout.
- **Scope — OWNS:** growth internals, prealloc as a throughput lever, `slices.Grow`/`Clip` for perf, buffer reuse, batching, slice-backed ring buffers. **ROUTES:** aliasing/3-index/`Clone`/nil correctness → `go-slices-and-maps`; SoA/intrusive structures → `go-perf-data-oriented-layout`; allocator cost → `go-perf-allocator-internals`.
- **Primary sources:** https://go.dev/blog/slices-intro ; `src/runtime/slice.go` `growslice`; https://pkg.go.dev/slices ; https://github.com/dgryski/go-perfbook.
- **Top LLM mistakes corrected:** (1) appending in a loop with no prealloc (repeated `growslice`); (2) not reusing via `s = s[:0]`; (3) re-`make`-ing instead of resetting; (4) assuming a fixed 2x growth at all sizes; (5) using `container/list` (allocates per node) where a slice ring buffer fits.
- **Dependencies:** `go-perf-methodology`, `go-perf-allocator-internals`; routes to `go-slices-and-maps`.

#### `go-perf-maps`
- **description:**
  > Guides high-performance Go maps — the Swiss Tables implementation (default since 1.24, GOEXPERIMENT=noswissmap to A/B) and its memory/CPU profile, preallocating with make(map[K]V, n), the cost of the key type (string hashing vs integer keys), map[K]struct{} vs map[K]bool for sets (memory), clear(m) (1.21) instead of re-make, the fact that a large map never shrinks (rebuild to reclaim), and when a sorted slice or a switch beats a map outright. Auto-invokes when sizing a map, choosing a set representation, clearing or rebuilding a map, picking a key type, or on "make this map faster", "why is this map using so much memory", "map or slice here" requests. Routes nil-map/iteration-order/Clone correctness to go-slices-and-maps.
- **Scope — OWNS:** Swiss Tables internals, prealloc, key-cost, set patterns by cost, `clear()` perf, never-shrink, when-not-to-use-a-map. **ROUTES:** nil-map panic, iteration-order, `maps.Clone`/`Keys` correctness → `go-slices-and-maps`; sharded concurrent maps → `go-perf-contention-and-sharding`.
- **Primary sources:** https://go.dev/blog/swisstable ; https://www.datadoghq.com/blog/engineering/go-swiss-tables/ ; https://www.datadoghq.com/blog/engineering/go-memory-regression/ ; https://themsaid.com/map-internals-go-1-24 ; https://pkg.go.dev/builtin#clear.
- **Top LLM mistakes corrected:** (1) no prealloc when the size is known; (2) `map[string]bool` where `map[string]struct{}` halves memory; (3) re-`make`-ing instead of `clear(m)`; (4) not knowing large maps never shrink; (5) using a map where a sorted slice/switch is faster; (6) assuming map iteration is cheap and ordered.
- **Dependencies:** `go-perf-methodology`, `go-perf-allocator-internals`; routes to `go-slices-and-maps`, `go-perf-contention-and-sharding`.

#### `go-perf-data-oriented-layout`
- **description:**
  > Guides data-oriented design in Go for cache efficiency — struct-of-arrays vs array-of-structs (iterate one hot field across many records without dragging cold fields through cache), hand-rolled intrusive linked structures instead of the interface-boxed, per-node-allocating container/list and container/ring, arena-style slab reuse, and laying data out for sequential, predictable access the prefetcher loves. Auto-invokes when designing a hot data structure, choosing SoA vs AoS, replacing container/list, optimizing cache access patterns, or on "make this cache-friendly", "data-oriented", "this struct iteration is slow" requests. Routes field alignment/padding to go-perf-struct-layout, slice reuse to go-perf-slices, and false sharing to go-perf-false-sharing.
- **Scope — OWNS:** SoA-vs-AoS as a data-layout discipline, intrusive structures, cache-friendly access patterns, slab/arena-style reuse. **ROUTES:** field padding/alignment → `go-perf-struct-layout`; slice growth/reuse → `go-perf-slices`; false sharing → `go-perf-false-sharing`. (Closest-call merge — see §5.)
- **Primary sources:** https://github.com/dgryski/go-perfbook ; `container/ring`, `container/list` (counter-examples); Data-Oriented Design literature.
- **Top LLM mistakes corrected:** (1) defaulting to AoS where SoA is far more cache-friendly; (2) using `container/list` (per-node alloc, interface boxing) for hot paths; (3) chasing pointers across the heap in a hot loop; (4) ignoring access-pattern locality entirely; (5) not reusing slab storage for short-lived graphs.
- **Dependencies:** `go-perf-methodology`, `go-perf-struct-layout`, `go-perf-slices`.

### Strings / bytes / encoding (perf depth)

#### `go-perf-strings-bytes-zerocopy`
- **description:**
  > Guides zero-allocation string and byte handling in Go — strings.Builder (with Grow) and pooled bytes.Buffer with Reset instead of += or per-call allocation, the strconv.Append* family (AppendInt/AppendQuote into a reused buffer) instead of fmt.Sprintf, the unsafe.String/unsafe.Slice (1.20) zero-copy conversions WITH their read-only/lifetime safety rules, and the compiler's conversion-elision special cases (m[string(b)] lookups and for range string(b) don't copy). Auto-invokes when building strings, converting between string and []byte in hot paths, formatting numbers, using unsafe.String/Slice, or on "stop allocating in this string code", "faster than Sprintf", "avoid the []byte to string copy" requests. Routes string/rune correctness and the +=/Builder rule to go-strings-bytes-runes.
- **Scope — OWNS:** Builder/Buffer pooling for perf, `strconv.Append*`, `unsafe.String`/`unsafe.Slice` with safety rules, conversion-elision cases, allocation accounting of conversions. **ROUTES:** string-is-bytes/indexing/`len`/rune correctness and the basic `+=`-vs-Builder rule → `go-strings-bytes-runes`; pooling mechanics → `go-perf-sync-pool`.
- **Primary sources:** https://pkg.go.dev/strings#Builder ; https://pkg.go.dev/bytes#Buffer ; https://pkg.go.dev/unsafe#String ; https://pkg.go.dev/unsafe#Slice ; https://pkg.go.dev/strconv ; https://github.com/dgryski/go-perfbook.
- **Top LLM mistakes corrected:** (1) `string(b)`/`[]byte(s)` round-trips in hot loops (copies), unaware of the elision special cases; (2) `fmt.Sprintf("%d", n)` where `strconv.AppendInt` is far cheaper; (3) `unsafe.String` without guaranteeing immutability (UB); (4) building strings with `+=`; (5) re-allocating a `bytes.Buffer` per call instead of pool+Reset.
- **Dependencies:** `go-perf-methodology`, `go-perf-sync-pool`; routes to `go-strings-bytes-runes`.

#### `go-perf-encoding-json`
- **description:**
  > Guides high-performance JSON in Go — encoding/json/v2 plus the jsontext package (Go 1.25 experiment, GOEXPERIMENT=jsonv2) and its large decode/encode speedups and streaming via MarshalEncode/UnmarshalDecode, reusing a json.Decoder/Encoder across calls instead of per-call Marshal/Unmarshal, cutting reflection cost, using json.RawMessage to defer or skip decoding of unused subtrees, and streaming large documents instead of buffering. Auto-invokes when encoding or decoding JSON in a hot path, evaluating json/v2, reusing decoders, streaming JSON, or on "make JSON faster", "reduce JSON allocations", "should I use json/v2" requests. Routes struct-tag and streaming-basics correctness to go-json.
- **Scope — OWNS:** json/v2 + jsontext performance, decoder/encoder reuse, avoiding reflection cost, streaming, `json.RawMessage` for skipping work. **ROUTES:** struct-tag semantics, marshal/unmarshal correctness, streaming basics → `go-json`; zero-copy byte handling → `go-perf-strings-bytes-zerocopy`.
- **Primary sources:** https://go.dev/blog/jsonv2-exp ; https://pkg.go.dev/encoding/json/v2 ; https://pkg.go.dev/encoding/json/jsontext ; https://github.com/golang/go/issues/71845.
- **Top LLM mistakes corrected:** (1) `json.Marshal`/`Unmarshal` per call instead of reusing an Encoder/Decoder; (2) decoding the whole document when `RawMessage` could skip subtrees; (3) buffering a huge payload instead of streaming; (4) not knowing json/v2 exists or its experiment flag; (5) ignoring reflection cost on a hot encode path.
- **Dependencies:** `go-perf-methodology`; routes to `go-json`, `go-perf-strings-bytes-zerocopy`.

### Concurrency performance

#### `go-perf-goroutines-scheduler`
- **description:**
  > Guides the cost and scheduling of goroutines for throughput — the real per-goroutine cost (small stack, but not free at scale), the GMP scheduler model (goroutines, OS threads, processors) and how work-stealing and GOMAXPROCS shape parallelism, container-aware GOMAXPROCS (Go 1.25, reads cgroup CPU limits, re-checks ~every 30s, GODEBUG containermaxprocs=0/updatemaxprocs=0, runtime.SetDefaultGOMAXPROCS), and observing the scheduler with GODEBUG=schedtrace. Auto-invokes when reasoning about goroutine cost, setting GOMAXPROCS, running in a CPU-limited container, reading schedtrace, or on "how many goroutines is too many", "GOMAXPROCS in Kubernetes", "why is the scheduler thrashing" requests. Routes goroutine lifetime/leak correctness to go-concurrency-goroutines and pool sizing to go-perf-worker-pools-throughput.
- **Scope — OWNS:** goroutine cost, GMP/work-stealing, container-aware GOMAXPROCS (1.25), `schedtrace`. **ROUTES:** lifetime/leaks/WaitGroup correctness → `go-concurrency-goroutines`; pool sizing/bounded fan-out → `go-perf-worker-pools-throughput`; scheduler-latency tracing → `go-perf-execution-tracer`.
- **Primary sources:** `src/runtime/proc.go`; https://golang.org/s/go11sched (Vyukov scheduler design); https://go.dev/blog/container-aware-gomaxprocs ; https://github.com/golang/go/issues/73193.
- **Top LLM mistakes corrected:** (1) assuming goroutines are free at unbounded scale; (2) pre-1.25 mindset: `GOMAXPROCS`=host cores under a container CPU limit → throttling; (3) setting GOMAXPROCS manually and disabling the container default unknowingly; (4) not knowing about the ~30s re-check / `SetDefaultGOMAXPROCS`; (5) never reading `schedtrace` to see runnable-queue depth.
- **Dependencies:** `go-perf-methodology`; routes to `go-concurrency-goroutines`; pairs with `go-perf-worker-pools-throughput`.

#### `go-perf-atomics-vs-locks`
- **description:**
  > Guides choosing atomics vs locks for performance — the real cost (an uncontended sync.Mutex is roughly a couple of atomics; under contention it becomes a futex with spinning), preferring typed sync/atomic (atomic.Int64/Pointer) over a Mutex for a single word, why RWMutex is often SLOWER than Mutex for short critical sections (higher overhead plus its own cache contention) so it pays only when reads vastly dominate and sections are long, and lock-free counter patterns. Auto-invokes when choosing between an atomic and a mutex, reaching for RWMutex, building a concurrent counter, or on "atomic or mutex here", "is RWMutex faster", "lock-free counter" requests. Routes copylock/Mutex-correctness/atomic-API rules to go-sync-primitives, memory-ordering correctness to go-race-and-memory-model, and false-sharing of counters to go-perf-false-sharing.
- **Scope — OWNS:** atomic-vs-mutex *cost*, RWMutex perf pitfalls, lock-free patterns, the throughput angle of memory ordering. **ROUTES:** copylock, the "typed atomics over free funcs" rule, Mutex correctness → `go-sync-primitives`; happens-before/ordering *correctness* → `go-race-and-memory-model`; counter false sharing → `go-perf-false-sharing`.
- **Primary sources:** https://pkg.go.dev/sync/atomic ; `src/sync/mutex.go`; https://github.com/dgryski/go-perfbook.
- **Top LLM mistakes corrected:** (1) reaching for RWMutex by reflex for short critical sections; (2) using a Mutex for a single-word counter where an atomic fits; (3) assuming atomics are always cheaper (contended atomics also bounce cache lines); (4) ignoring memory-ordering semantics of atomics; (5) packing atomic counters so they false-share.
- **Dependencies:** `go-perf-methodology`; routes to `go-sync-primitives`, `go-race-and-memory-model`; pairs with `go-perf-false-sharing`.

#### `go-perf-contention-and-sharding`
- **description:**
  > Guides reducing lock contention for throughput — recognizing a contended global mutex or sync.Map under heavy writes from a mutex profile, sharding state into N independent buckets keyed by hash so cores rarely collide, when sync.Map's two documented cases (read-mostly, or disjoint key sets) actually win vs a sharded map[K]V with its own Mutex for write-heavy loads, and batching/amortizing work under a single lock acquisition. Auto-invokes when a lock is hot, choosing sync.Map vs a sharded map, designing concurrent shared state, or on "reduce lock contention", "shard this map", "sync.Map or mutex map" requests. Routes mutex-profile reading to go-perf-block-mutex-profiles, atomic-vs-lock cost to go-perf-atomics-vs-locks, and sync.Map/Mutex correctness to go-sync-primitives.
- **Scope — OWNS:** contention reduction via sharding, sync.Map-vs-sharded (benchmarked), batching under a lock. **ROUTES:** finding the contention → `go-perf-block-mutex-profiles`; atomic-vs-lock cost → `go-perf-atomics-vs-locks`; sync.Map's two cases / Mutex correctness → `go-sync-primitives`; map perf → `go-perf-maps`.
- **Primary sources:** https://pkg.go.dev/sync#Map ; sharded-map pattern (N shards by hash); `src/runtime/chan.go`; https://github.com/dgryski/go-perfbook.
- **Top LLM mistakes corrected:** (1) a single global mutex/sync.Map under heavy writes instead of sharding; (2) assuming sync.Map is always faster (it's worse for write-heavy/general use); (3) not batching to amortize lock acquisition; (4) sharding without a good hash, creating hot shards; (5) reaching for a channel-as-mutex where sharding is the real fix.
- **Dependencies:** `go-perf-methodology`, `go-perf-block-mutex-profiles`; routes to `go-sync-primitives`, `go-perf-maps`.

#### `go-perf-worker-pools-throughput`
- **description:**
  > Guides worker-pool and fan-out design for throughput — sizing the pool to the workload (CPU-bound near GOMAXPROCS, I/O-bound higher), bounding concurrency with errgroup.SetLimit / golang.org/x/sync/semaphore instead of spawning one goroutine per item, collapsing duplicate concurrent work with singleflight, batching items to amortize per-op overhead, and when a buffered channel pipeline beats a mutex-shared queue (and when its lock+copy cost does not). Auto-invokes when building a worker pool, bounding goroutine fan-out, batching work, deduplicating concurrent requests, or on "limit concurrency", "size this worker pool", "stop spawning unbounded goroutines" requests. Routes goroutine lifetime/errgroup correctness to go-concurrency-goroutines and scheduler/GOMAXPROCS to go-perf-goroutines-scheduler.
- **Scope — OWNS:** pool sizing, bounded fan-out, `errgroup.SetLimit`/`semaphore`/`singleflight` as throughput tools, batching, channel-vs-alternative cost. **ROUTES:** goroutine lifetime, `errgroup` correctness, "keep libraries synchronous" → `go-concurrency-goroutines`; scheduler/GOMAXPROCS → `go-perf-goroutines-scheduler`; channel semantics → `go-channels-select`.
- **Primary sources:** https://pkg.go.dev/golang.org/x/sync/errgroup#Group.SetLimit ; https://pkg.go.dev/golang.org/x/sync/semaphore ; https://pkg.go.dev/golang.org/x/sync/singleflight ; `src/runtime/chan.go`; https://github.com/dgryski/go-perfbook.
- **Top LLM mistakes corrected:** (1) unbounded goroutine fan-out (no `SetLimit`/semaphore); (2) one goroutine per item with no batching; (3) sizing a CPU-bound pool far above GOMAXPROCS; (4) duplicate concurrent work that `singleflight` would collapse; (5) using channels as a counter/queue where the lock+copy cost dominates.
- **Dependencies:** `go-perf-methodology`, `go-perf-goroutines-scheduler`; routes to `go-concurrency-goroutines`.

### I/O & syscalls

#### `go-perf-buffered-io`
- **description:**
  > Guides buffered I/O for throughput in Go — wrapping readers/writers in bufio (NewReaderSize/NewWriterSize) to coalesce many small reads/writes into few syscalls and always Flush-ing a bufio.Writer, using io.Copy / io.CopyBuffer (reusing one buffer) instead of manual read/write loops, implementing or exploiting ReaderFrom/WriterTo fast paths, and sizing bufio.Scanner's Buffer so long lines don't hit the default 64KB token limit and panic. Auto-invokes when doing file/network/stream I/O, copying between reader and writer, scanning large lines, batching small writes, or on "this I/O is slow", "one syscall per write", "scanner token too long" requests. Routes zero-copy sendfile/splice and writev to go-perf-zerocopy-and-syscalls.
- **Scope — OWNS:** `bufio` Reader/Writer/Scanner sizing and Flush discipline, `io.Copy`/`CopyBuffer`, ReaderFrom/WriterTo fast paths, scanner buffer sizing. **ROUTES:** sendfile/splice zero-copy and writev batching → `go-perf-zerocopy-and-syscalls`; buffer pooling → `go-perf-sync-pool`.
- **Primary sources:** https://pkg.go.dev/bufio ; https://pkg.go.dev/io#Copy ; https://pkg.go.dev/io#ReaderFrom ; https://pkg.go.dev/io#WriterTo.
- **Top LLM mistakes corrected:** (1) unbuffered writes (one syscall each); (2) forgetting `bufio.Writer.Flush`; (3) `io.ReadAll` on unbounded input; (4) not reusing the buffer in `io.CopyBuffer`; (5) `bufio.Scanner` panicking on lines over the 64KB default without a sized `Buffer`.
- **Dependencies:** `go-perf-methodology`; pairs with `go-perf-zerocopy-and-syscalls`.

#### `go-perf-zerocopy-and-syscalls`
- **description:**
  > Guides zero-copy and syscall-reduction in Go — letting io.Copy use the kernel sendfile/splice fast paths automatically (os.File and net.TCPConn implement ReaderFrom/WriterTo on Linux) instead of copying file-to-socket through userspace, writev via net.Buffers to send many buffers in one syscall, mmap (golang.org/x/exp/mmap) for large random-access files, and generally batching to cut syscall count. Auto-invokes when copying file to socket, sending many buffers, memory-mapping a file, reducing syscall overhead, or on "zero-copy", "use sendfile", "too many syscalls", "writev" requests. Routes buffered I/O and io.Copy basics to go-perf-buffered-io, and syscall/race correctness to the relevant go-* skills.
- **Scope — OWNS:** sendfile/splice (auto via `io.Copy`), `net.Buffers` writev, mmap, syscall batching/reduction. **ROUTES:** bufio and `io.Copy` basics → `go-perf-buffered-io`; concurrency around I/O → `go-perf-worker-pools-throughput`.
- **Primary sources:** https://pkg.go.dev/io#Copy ; `src/internal/poll/sendfile_linux.go`, `splice_linux.go`; https://pkg.go.dev/net#Buffers ; https://pkg.go.dev/golang.org/x/exp/mmap.
- **Top LLM mistakes corrected:** (1) copying file→socket in userspace instead of letting `io.Copy` use sendfile; (2) many separate `Write` calls where `net.Buffers` (writev) sends one syscall; (3) reading a huge file into memory instead of mmap; (4) not knowing `os.File`/`net.TCPConn` already implement the zero-copy interfaces; (5) a syscall per small message with no batching.
- **Dependencies:** `go-perf-methodology`, `go-perf-buffered-io`.

### Tooling (cross-cutting reference)

#### `go-perf-godebug-and-metrics`
- **description:**
  > Guides Go's runtime knobs and in-process observability — the GODEBUG variables for performance work (gctrace, scavtrace, schedtrace/scheddetail, inittrace, allocfreetrace, madvdontneed, plus the new containermaxprocs/updatemaxprocs/greenteagc toggles), the modern runtime/metrics package (sampled names like /sched/goroutines:goroutines, /sched/latencies:seconds, /gc/heap/allocs:bytes, /gc/gogc:percent, /gc/gomemlimit:bytes — preferred over runtime.ReadMemStats), and exposing metrics via expvar. Auto-invokes when enabling a GODEBUG trace, reading runtime metrics, instrumenting a process for perf, choosing runtime/metrics vs ReadMemStats, or on "what GODEBUG do I set", "read runtime metrics", "instrument GC/scheduler" requests. Routes GC tuning to go-perf-gc-tuning and OS-level profilers to go-perf-os-tooling.
- **Scope — OWNS:** the GODEBUG catalog for perf, `runtime/metrics` names and usage, `expvar`. A reference skill. **ROUTES:** acting on GC metrics → `go-perf-gc-tuning`; scheduler interpretation → `go-perf-goroutines-scheduler`; OS profilers → `go-perf-os-tooling`.
- **Primary sources:** https://pkg.go.dev/runtime#hdr-Environment_Variables ; https://go.dev/doc/godebug ; `src/runtime/extern.go`; https://pkg.go.dev/runtime/metrics ; `src/runtime/metrics/description.go`; https://pkg.go.dev/expvar.
- **Top LLM mistakes corrected:** (1) using `runtime.ReadMemStats` (stop-the-world, coarse) instead of `runtime/metrics`; (2) not knowing the GODEBUG perf knobs exist; (3) wrong GODEBUG syntax / combining traces that swamp output; (4) hand-rolling metrics instead of `expvar`/`runtime/metrics`; (5) unaware of the 1.25/1.26 container/greentea toggles.
- **Dependencies:** `go-perf-methodology`; pairs with `go-perf-gc-tuning`, `go-perf-goroutines-scheduler`.

#### `go-perf-os-tooling`
- **description:**
  > Guides OS-level performance tooling for when Go's own tools aren't enough — Linux perf (perf record -g / perf report) and flame graphs for whole-system and kernel-time attribution that pprof can't see, bpftrace/bcc for ad-hoc kernel tracing, perflock to serialize benchmarks and pin clocks for reproducible numbers, and correlating an OS-level view with a Go pprof/trace view. Auto-invokes when a Go profiler can't explain the cost, attributing kernel/syscall time, generating flame graphs, stabilizing a benchmark machine, or on "use Linux perf", "flame graph", "the time is in the kernel", "stabilize my benchmarks" requests. Routes Go-native profiling to go-perf-pprof-profiling, the tracer to go-perf-execution-tracer, and benchmark statistics to go-perf-benchmarking-statistics.
- **Scope — OWNS:** Linux `perf`, flame graphs, bpftrace/bcc, perflock, correlating OS-level and Go-level views. **ROUTES:** Go-native CPU/heap profiling → `go-perf-pprof-profiling`; latency/scheduling tracing → `go-perf-execution-tracer`; benchstat statistics → `go-perf-benchmarking-statistics`.
- **Primary sources:** https://www.brendangregg.com/perf.html ; bpftrace; https://github.com/aclements/perflock ; https://github.com/dgryski/go-perfbook.
- **Top LLM mistakes corrected:** (1) reaching only for pprof when the cost is in the kernel/syscalls (perf's domain); (2) not stabilizing the machine (perflock, CPU governor) before benchmarking; (3) not knowing flame graphs consume the same pprof format; (4) ignoring bpftrace for ad-hoc kernel questions; (5) misattributing OS scheduling/throttling to Go code.
- **Dependencies:** `go-perf-methodology`; pairs with `go-perf-pprof-profiling`, `go-perf-benchmarking-statistics`.

---

## 4. Recommended Build Order

Foundation first as the reference implementation; then batches of 2–3, grouped so skills that share sources and cross-link are drafted together (a drafter can reuse research and keep routing consistent within a batch).

- **Batch 0 — Foundation (build alone, first):**
  1. `go-perf-methodology` ⭐ (sets the template: structure, citation density, routing block, `references/common-mistakes.md` + `references/sources.yaml`)

- **Batch 1 — Measurement core (the evidence layer everything cites):**
  2. `go-perf-benchmarking-statistics`
  3. `go-perf-pprof-profiling`

- **Batch 2 — Profiling depth:**
  4. `go-perf-block-mutex-profiles`
  5. `go-perf-execution-tracer`

- **Batch 3 — Escape & inlining (compiler allocation analysis):**
  6. `go-perf-escape-analysis`
  7. `go-perf-inlining`

- **Batch 4 — Allocation & pooling:**
  8. `go-perf-allocator-internals`
  9. `go-perf-sync-pool`

- **Batch 5 — Memory layout:**
  10. `go-perf-struct-layout`
  11. `go-perf-false-sharing`
  12. `go-perf-data-oriented-layout`

- **Batch 6 — GC & latency:**
  13. `go-perf-gc-tuning`
  14. `go-perf-tail-latency`

- **Batch 7 — Data structures:**
  15. `go-perf-slices`
  16. `go-perf-maps`

- **Batch 8 — Strings & encoding:**
  17. `go-perf-strings-bytes-zerocopy`
  18. `go-perf-encoding-json`

- **Batch 9 — Concurrency performance (two sub-batches):**
  19. `go-perf-goroutines-scheduler`
  20. `go-perf-atomics-vs-locks`
  21. `go-perf-contention-and-sharding`
  22. `go-perf-worker-pools-throughput`

- **Batch 10 — Compiler low-level:**
  23. `go-perf-bounds-check-elimination`
  24. `go-perf-compiler-intrinsics`

- **Batch 11 — PGO & SIMD:**
  25. `go-perf-pgo`
  26. `go-perf-simd`

- **Batch 12 — I/O & syscalls:**
  27. `go-perf-buffered-io`
  28. `go-perf-zerocopy-and-syscalls`

- **Batch 13 — Tooling reference (cross-cutting; build last so they can route to finished skills):**
  29. `go-perf-godebug-and-metrics`
  30. `go-perf-os-tooling`

---

## 5. Open Questions / Flags

**Version facts to double-check before drafting the affected skill:**
- **SIMD import path (1.26):** research flagged `[VERIFY]` — likely `simd` or `archsimd`. Confirm the exact package path and the current vector-type/op names against the Go tree at draft time (`go-perf-simd`). The API is explicitly unstable.
- **json/v2 status (1.25):** confirm it is still behind `GOEXPERIMENT=jsonv2` at draft time and whether 1.26 changes its status (`go-perf-encoding-json`).
- **Green Tea GC:** research says 1.25 experiment (`GOEXPERIMENT=greenteagc`), default in 1.26 (opt out `GOEXPERIMENT=nogreenteagc`). Confirm the 1.26 default and the opt-out spelling (`go-perf-gc-tuning`).
- **1.26 trace UI / tracer changes:** `[VERIFY]` any 1.26 `go tool trace` UI changes; the low-overhead tracer story is 1.21–1.22 (cite the 2024 blog) (`go-perf-execution-tracer`).
- **Arenas:** mention only as "frozen/discouraged, no GA path" wherever allocation alternatives come up (`go-perf-allocator-internals`); do not give it its own skill.
- **growslice factors:** cite `src/runtime/slice.go`, not folklore — the exact small/large thresholds have shifted across versions (`go-perf-slices`).

**Genuine merge/split decisions for the user to weigh in on** (current plan keeps them SEPARATE, honoring "lean toward more"; each is a reversible lever to collapse toward ~26 skills if desired):
1. **`go-perf-data-oriented-layout` ↔ `go-perf-struct-layout`** — closest call. SoA/AoS appears in both. Kept separate because data-oriented adds intrusive structures, slab reuse, and access-pattern locality with its own sources (dgryski perfbook DOD) and its own mistake cluster (`container/list` allocates). *Collapse option:* fold into `go-perf-struct-layout`.
2. **`go-perf-false-sharing` ↔ `go-perf-struct-layout`** — research notes it "could fold into struct-layout" but recommends separate (distinct cache-coherency mental model, distinct `cpu.CacheLinePad` source, distinct non-scaling symptom). Kept separate.
3. **Continuous/production profiling** — folded INTO `go-perf-pprof-profiling` as a section (net/http/pprof safety + Pyroscope/Parca) rather than a 31st skill, since it shares the pprof sources. *Split option:* promote to `go-perf-continuous-profiling` if the user wants the production-profiling discipline standalone (would make 32).
4. **`go-perf-escape-analysis` ↔ `go-perf-inlining`** — tightly coupled; research offered a combined `go-perf-escape-and-inlining`. Kept separate (each independently deep, own sources, own mistakes).
5. **`go-perf-buffered-io` ↔ `go-perf-zerocopy-and-syscalls`** — research offered a combined `go-perf-io-throughput`. Kept separate given depth on each side.

**Count note:** the plan lands at 30 total (1 foundation + 29 leaves), one above the soft "~28" target, deliberately — every leaf clears the stand-alone bar and the user asked to lean toward more. Pulling lever 1 above (fold `go-perf-data-oriented-layout` into `go-perf-struct-layout`) would bring it to 28 leaves if a tighter set is preferred.
