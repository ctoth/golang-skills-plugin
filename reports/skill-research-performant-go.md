# Phase 1 Domain Research: Performant Go Skills

Research for a LARGE set of agent skills on writing **fast, low-allocation, high-throughput Go** (the deep performance-engineering discipline). Target: Go 1.25 (released Aug 2025) / Go 1.26 (releasing Feb 2026). Knowledge cutoff Jan 2026; reference Go tree cloned at tip (commit dated 2026-06-25, effectively 1.26 dev). Where a version claim is below-certainty it is flagged **[VERIFY]**.

This report maps the whole landscape so the planning phase can decompose it into many focused, DEEP skills. It is explicitly NOT a rewrite of the existing single overview skill `go-performance` (which already owns the measure-first *discipline* and the *basics* of pprof/escape/alloc/PGO/runtime-wins). Every area below is meant to go deeper than that overview.

---

## 0. Context: the existing `golang-skills-plugin` and where NOT to duplicate

The sibling plugin `C:\Users\Q\code\golang-skills-plugin\plugins\golang\skills` already ships 25 skills. The performance-relevant ones and their *claimed ownership* (read from their SKILL.md front-matter and routing notes) are:

| Existing skill | Owns (do NOT duplicate; ROUTE to it) | Performance gap it leaves (skill-worthy DEPTH for THIS plugin) |
|---|---|---|
| **go-performance** | The measure-first *loop* (profile → change one thing → measure), the *table* of which tool answers which question, benchstat at a high level, PGO at a high level, "free runtime wins" headline. Explicitly routes benchmark mechanics → go-testing-advanced and sync.Pool → go-sync-primitives. | Everything *below the headline*: pprof subcommands, label-based profiling, the execution tracer, allocator internals, GC pacer/tuning, field alignment, BCE, SIMD, zero-copy I/O, contention profiling. This plugin is the deep layer under it. **go-performance becomes the parent/router; the new FOUNDATION skill is its peer.** |
| **go-testing-advanced** | `for b.Loop()` (1.24), `b.ReportAllocs`, `b.ResetTimer`, `b.RunParallel`, the dead-code/sink trap, fuzzing, `testing/synctest`. | benchstat *statistics* (p-values, geomean, A/B methodology), benchmark *design* (micro vs macro, measuring under load, reproducible env / perflock), CI regression gating. The *mechanics* stay there; the *statistical method and design* are new. |
| **go-slices-and-maps** | Slice-is-a-view/aliasing, append realloc, 3-index, Clone/Clip, nil map, map order, prealloc *as correctness*, `slices`/`maps` stdlib. | Performance depth: growth-factor internals, Swiss Tables (1.24) internals, map memory/CPU costs, struct-of-arrays, ring buffers, set patterns by cost, `clear()` perf, pointer-free element types for GC. |
| **go-strings-bytes-runes** | string = read-only bytes, indexing yields byte, `len` is bytes, range decodes runes, `strings.Builder` vs `+=`, strconv vs fmt, `string(int)` trap. | Performance depth: `unsafe.String`/`unsafe.Slice` (1.20) zero-copy conversions, `[]byte` reuse/pooling, `bytes.Buffer` pooling, encoding hot paths, allocation accounting of conversions. |
| **go-sync-primitives** | Mutex/RWMutex copy rules, Once, typed atomics over free funcs, sync.Map's two cases, sync.Pool "items are transient". | Performance depth: atomic-vs-mutex *cost*, RWMutex contention pitfalls, sharded maps vs sync.Map *benchmarked*, sync.Pool *deep* (per-P pools, victim cache, GC interaction), false sharing / cache-line padding. |
| **go-concurrency-goroutines** | Goroutine lifetime/leaks, WaitGroup, errgroup `SetLimit`, "keep libraries synchronous." | Performance depth: goroutine *cost* and scheduler internals, GOMAXPROCS (container-aware 1.25), worker-pool *sizing/batching* for throughput, channel cost vs alternatives, singleflight, semaphore as a throughput tool. |
| **go-race-and-memory-model** | What a data race *is*, happens-before, `-race`, synctest for determinism. | Mostly orthogonal. Atomics-for-performance overlaps lightly; route the *correctness* of memory ordering here, own only the *cost/throughput* angle. |
| **go-json** | json correctness/idioms (struct tags, streaming basics). [VERIFY exact scope] | encoding/json/v2 + jsontext (1.25 experiment) *performance*, decode/encode hot paths, `json.Decoder` reuse, avoiding reflection cost. |

**Routing rule for the plan:** every new skill must open by routing *correctness/idiom* back to the existing skill and claim only the *performance/throughput/allocation* depth. The new FOUNDATION skill (proposed `go-perf-methodology`) is the deep peer of `go-performance`.

---

## 1. Benchmarking deeply

**What / why skill-worthy.** A benchmark is the unit of evidence for every other perf skill. The mechanics (`b.Loop`) live in `go-testing-advanced`, but the *statistical method* and *design* are a deep, mistake-dense surface that LLMs routinely get wrong: they eyeball one noisy run, compare single numbers, leave `-benchmem` off, and write micro-benchmarks that the compiler deletes or that lie about production behavior. High frequency + high error rate ⇒ skill-worthy, distinct from the mechanics skill.

**Primary sources.**
- `for b.Loop()` semantics: https://pkg.go.dev/testing#B.Loop ("runs each benchmark function only once per measurement", keeps args/results alive so the optimizer can't eliminate the body — fixes the old sink trap).
- `b.N`, `ReportAllocs`, `ResetTimer`, `StopTimer`, `RunParallel`, `SetParallelism`: https://pkg.go.dev/testing#B
- benchstat + the `perf` module: https://pkg.go.dev/golang.org/x/perf/cmd/benchstat and the `benchmath`/`benchproc`/`benchseries` packages (cloned at `~/src/perf`). benchstat computes a confidence interval and a p-value (default Mann–Whitney U test) and a geomean across benchmarks.
- benchmark format spec (what benchstat parses): https://go.dev/wiki/BenchmarkFormat ; parser at https://pkg.go.dev/golang.org/x/perf/benchfmt
- Dave Cheney, "How to write benchmarks in Go": https://dave.cheney.net/2013/06/30/how-to-write-benchmarks-in-go
- dgryski go-perfbook benchmarking section: https://github.com/dgryski/go-perfbook

**Key APIs / flags / commands.**
- `go test -run='^$' -bench=. -benchmem -count=10 > old.txt` then `benchstat old.txt new.txt` (≥10 counts so the U-test has power; `-count` drives sample size).
- `benchstat -col /impl old.txt new.txt`, geomean row, `±` CI, `p=` column, `~` = no statistically significant difference.
- `b.ReportMetric(x, "unit/op")` for custom throughput/latency units.
- `b.SetBytes(n)` to get MB/s; `b.RunParallel` + `b.SetParallelism(k)` for contended throughput.
- Environment: `perflock` (https://github.com/aclements/perflock) to serialize benchmarks and pin clocks; pin CPU governor to `performance`, disable turbo, `taskset`/isolated CPUs, `GOMAXPROCS` fixed.

**Common LLM mistakes.** Comparing a single `ns/op` from two runs and declaring a winner; omitting `-benchmem`; using `for i := 0; i < b.N; i++` plus a `_ = result` that doesn't actually defeat DCE; running `-count=1`; benchmarking with the package's tests still matching (`-run=.`); treating a microbenchmark as production truth (cache-hot, no GC pressure, no contention); not resetting the timer after expensive setup; calling `b.StopTimer`/`StartTimer` in a tight loop (skews and can dominate).

**Skill split.** OWN as **`go-perf-benchmarking-statistics`** (benchstat, p-values, geomean, count, reproducible environment, perflock, A/B method, CI regression gating, micro-vs-macro design, "microbenchmarks lie"). Route the *loop mechanics* (`b.Loop`, ReportAllocs, ResetTimer, RunParallel) to existing `go-testing-advanced`.

**1.25/1.26 facts.** `b.Loop` is 1.24 (already in go-testing-advanced). No major 1.25/1.26 benchmarking API change observed.

---

## 2. Profiling deeply

**What / why skill-worthy.** pprof + the execution tracer are a huge surface that the overview skill only touches (CPU/heap top/list/web). The *full* toolset — block/mutex/goroutine/threadcreate profiles, profile **labels**, differential profiling, `-cum`, `list`/`disasm`, continuous profiling, and especially the **execution tracer** (`go tool trace`, `runtime/trace` regions/tasks, the new **flight recorder**) — is deep enough for multiple skills. LLMs know `go tool pprof` exists but rarely use labels, the tracer, or differential profiles, and frequently confuse heap `-inuse_space` vs `-alloc_space`.

**Primary sources.**
- Diagnostics overview: https://go.dev/doc/diagnostics
- Profiling Go programs (blog, classic): https://go.dev/blog/pprof
- `runtime/pprof`: https://pkg.go.dev/runtime/pprof ; `net/http/pprof`: https://pkg.go.dev/net/http/pprof
- Profile labels: https://pkg.go.dev/runtime/pprof#Do and `pprof.Labels`/`WithLabels` ; blog https://rakyll.org/profiler-labels/
- pprof tool README (top/list/peek/disasm/web/-cum/-diff_base): https://github.com/google/pprof/blob/main/doc/README.md
- Execution tracer: https://pkg.go.dev/runtime/trace ; `go tool trace`: https://go.dev/doc/diagnostics#execution-tracer ; "More powerful Go execution traces" (1.21+ streaming tracer): https://go.dev/blog/execution-traces-2024
- trace **regions/tasks/logs**: https://pkg.go.dev/runtime/trace#WithRegion , `#NewTask` , `#Log`
- **Flight recorder (1.25)**: https://go.dev/blog/flight-recorder and `trace.FlightRecorder` in https://pkg.go.dev/runtime/trace (source `src/runtime/trace/flightrecorder.go`). Keeps a sliding window of the last few seconds in memory; `FlightRecorder.WriteTo()` snapshots on a triggering event. At most one active recorder; can coexist with `trace.Start`.
- Continuous profiling: Grafana Pyroscope https://grafana.com/oss/pyroscope/ , Parca https://www.parca.dev/ , Polar Signals; all consume the standard pprof format.

**Key APIs / flags / commands.**
- Profile types: `-cpuprofile`, `-memprofile`, `-blockprofile`, `-mutexprofile`; live via `import _ "net/http/pprof"` then `go tool pprof http://host/debug/pprof/{profile,heap,goroutine,block,mutex,threadcreate,allocs}`.
- Enable block/mutex sampling: `runtime.SetBlockProfileRate(n)`, `runtime.SetMutexProfileFraction(n)` (off by default — common gap).
- Heap views: `-inuse_space` (default), `-inuse_objects`, `-alloc_space`, `-alloc_objects` (cumulative since start).
- pprof commands: `top`, `top -cum`, `list <func>`, `disasm <func>`, `peek`, `web`, `tree`; differential `pprof -diff_base=old.prof new.prof` or `-base`.
- Labels: `pprof.Do(ctx, pprof.Labels("handler","/api"), func(ctx){...})` then `pprof -tagfocus`/group by label.
- Tracer: `trace.Start(w)`/`trace.Stop()`; `curl host/debug/pprof/trace?seconds=5 > t.out`; `go tool trace t.out`.

**Common LLM mistakes.** Forgetting block/mutex profiles need a rate set; confusing inuse vs alloc heap views; never using labels (so per-endpoint attribution is impossible); reaching for pprof when the problem is *latency/scheduling* (where the **tracer** is the right tool); not knowing the flight recorder exists for "capture the trace *after* the bad thing happened"; exposing `net/http/pprof` on a public port (security).

**Skill split.** Likely THREE skills: **`go-perf-pprof-profiling`** (CPU+heap+the workflow, top/list/disasm, -cum, differential, labels), **`go-perf-block-mutex-profiles`** (contention diagnosis — block/mutex/goroutine profiles, SetBlockProfileRate/SetMutexProfileFraction; pairs tightly with the concurrency skills), and **`go-perf-execution-tracer`** (runtime/trace, go tool trace, regions/tasks, flight recorder 1.25, latency/scheduling/GC visualization). Plus a cross-cut **`go-perf-continuous-profiling`** (pprof in production, net/http/pprof safely, Pyroscope/Parca, diff over time) — could fold into pprof skill if keeping count down, but it is its own discipline.

**1.25/1.26 facts.** Flight recorder is **1.25** (verified, https://go.dev/blog/flight-recorder). The low-overhead streaming/“frame pointer” tracer landed across 1.21–1.22 and was refined since; cite the 2024 blog. [VERIFY] any 1.26 trace UI changes.

---

## 3. Escape analysis & stack/heap, inlining

**What / why skill-worthy.** Whether a value lives on the stack or heap determines allocation and GC pressure; inlining unlocks further optimizations (and BCE). LLMs make constant errors here: claiming "this doesn't allocate" without checking `-gcflags=-m`, not knowing that returning a pointer, storing into an interface, capturing in a closure, or passing to an `interface{}`/`any` parameter (e.g. `fmt`) forces heap. They also misread the multi-level `-m -m`. Deep, high-frequency, very mistake-prone ⇒ strong standalone skill (deeper than the overview's one-paragraph treatment).

**Primary sources.**
- Compiler optimizations / how to read `-m`: https://github.com/golang/go/wiki/CompilerOptimizations and the source `src/cmd/compile/internal/escape/` (escape analysis) and `src/cmd/compile/internal/inline/`.
- "Escape analysis" — Dave Cheney "Friday pop quiz" / "Go's hidden #pragmas": https://dave.cheney.net/2018/01/08/gos-hidden-pragmas and https://dave.cheney.net/2014/06/07/five-things-that-make-go-fast
- Inlining: https://dave.cheney.net/2020/04/25/inlining-optimisations-in-go (mid-stack inlining, the cost budget ~80 nodes, what blocks inlining: closures over loops historically, `defer`, `recover`, `go`, type switches, etc.).
- `//go:noinline`, `//go:noescape`, `//go:nosplit` pragmas: https://pkg.go.dev/cmd/compile#hdr-Compiler_Directives

**Key APIs / flags / commands.**
- `go build -gcflags='-m'` (decisions), `-m -m` (more verbose reasoning), `-gcflags='-m=2'`.
- Inlining diagnostics: `-gcflags='-m'` prints "can inline" / "inlining call to"; `-gcflags=-l` disables inlining; `GODEBUG`/`-d` for deeper.
- Per-package targeting: `-gcflags='pkg=...=-m'` or `-gcflags='all=-m'`.
- Pragmas: `//go:noinline`, `//go:noescape` (assembly decls), `//go:nosplit`, `//go:registerparams`.

**Common LLM mistakes.** Asserting non-allocation without `-m`; not knowing interface conversion/`any` boxing escapes; thinking a returned `*T` always escapes (it does if it outlives the frame, but inlining can keep it on the caller stack); believing small structs never heap-allocate; ignoring that `fmt.Sprintf`/`append` to escaping slice forces heap; misusing `//go:noescape` (unsafe — only valid when the asm truly doesn't leak).

**Skill split.** **`go-perf-escape-analysis`** (reading `-gcflags=-m`, what forces heap: returned pointers, interface boxing, closures, slice/map element escape, `any` params) and **`go-perf-inlining`** (mid-stack inlining, the budget, what blocks it, `//go:noinline`, PGO-driven inlining, why inlining matters for BCE/devirtualization). These are tightly coupled; could be ONE skill `go-perf-escape-and-inlining` if minimizing — but the user wants many, and each is independently deep. Recommend two, cross-linked.

---

## 4. Memory & allocation (allocator, pools, GC tuning surface)

**What / why skill-worthy.** The runtime allocator (size classes, tiny allocator, mcache→mcentral→mheap), `sync.Pool` internals, struct alignment/padding, false sharing, pointer-free structs reducing GC scan, and GC knobs (GOGC/GOMEMLIMIT/pacer) are each deep. This is the richest cluster and clearly fans out into several skills. LLMs misuse sync.Pool (store pointers vs values, forget reset), ignore field alignment, add obsolete GC "ballast," and conflate GOGC with GOMEMLIMIT.

**Primary sources.**
- **GC guide** (the canonical doc — pacer, GOGC, GOMEMLIMIT, the cost model, latency): https://go.dev/doc/gc-guide
- Allocator internals: source `src/runtime/malloc.go` (size classes table `src/runtime/sizeclasses.go`, tiny allocator, mcache/mcentral/mheap), `src/runtime/mheap.go`, `src/runtime/mcache.go`. Commentary: https://andrestc.com/post/go-memory-allocation-pt1/ and the runtime malloc.go header comment.
- `sync.Pool`: https://pkg.go.dev/sync#Pool (per-P private/shared, victim cache survives one GC), source `src/sync/pool.go`. "Any item may be removed at any time."
- `GOMEMLIMIT` / soft memory limit: https://go.dev/doc/gc-guide#Memory_limit and https://pkg.go.dev/runtime/debug#SetMemoryLimit ; `GOGC`/`SetGCPercent`.
- Field alignment / padding: `fieldalignment` analyzer https://pkg.go.dev/golang.org/x/tools/go/analysis/passes/fieldalignment ; `unsafe.Sizeof`/`Alignof`/`Offsetof`. Russ Cox "Go Data Structures": https://research.swtch.com/godata
- False sharing & cache lines: https://en.wikipedia.org/wiki/False_sharing ; Go practice — pad to 64B (`[64]byte` padding, or `cpu.CacheLinePad` from `golang.org/x/sys/cpu`). https://pkg.go.dev/golang.org/x/sys/cpu#CacheLinePad
- Pointer-free objects reduce GC scan (no-scan spans): GC guide + `src/runtime/mbitmap.go` (heap arena scan bits). dgryski perfbook "reduce pointers."
- **Green Tea GC**: https://go.dev/blog/greenteagc and proposal https://github.com/golang/go/issues/73581
- Arenas (experimental, on hold): https://github.com/golang/go/issues/51317 — `arena` package was behind `GOEXPERIMENT=arenas`, **currently frozen/discouraged, not on a path to GA**; mention as "do not rely on."
- Ballast obsolete: Twitch ballast article https://blog.twitch.tv/en/2019/04/10/go-memory-ballast-how-i-learnt-to-stop-worrying-and-love-the-heap/ — note it is **superseded by GOMEMLIMIT (1.19+)**.

**Key APIs / flags / commands.**
- `GOGC` (default 100), `debug.SetGCPercent`, `GOGC=off`.
- `GOMEMLIMIT` (e.g. `GOMEMLIMIT=900MiB`), `debug.SetMemoryLimit`.
- `GODEBUG=gctrace=1` (per-GC line), `GODEBUG=scavtrace=1`, `GODEBUG=madvdontneed=1`, `GODEBUG=allocfreetrace=1` (very verbose, every alloc/free), `GODEBUG=inittrace=1`.
- `runtime/metrics` (the modern way — sampled names like `/gc/heap/allocs:bytes`, `/gc/pauses:seconds`, `/gc/gogc:percent`, `/gc/gomemlimit:bytes`, `/gc/scan/heap:bytes`, `/cpu/classes/gc/total:cpu-seconds`; verified from `src/runtime/metrics/description.go`). Prefer over `runtime.ReadMemStats`.
- `unsafe.Sizeof/Alignof/Offsetof`; `fieldalignment -fix ./...`.
- `GOEXPERIMENT=greenteagc` (1.25), default in 1.26.

**Common LLM mistakes.** sync.Pool: storing values not pointers (so `Get` boxes/escapes), forgetting to reset state before `Put`, assuming items persist; adding a GC ballast in 2026 (use GOMEMLIMIT); confusing GOGC (relative growth) with GOMEMLIMIT (absolute soft cap); ignoring struct field ordering (padding bloat); not realizing pointer-free structs skip GC scanning; tuning GOGC blindly without the pacer model.

**Skill split (rich — multiple skills).**
- **`go-perf-allocator-internals`** — size classes, tiny allocator, mcache/mcentral/mheap, what "1 alloc" really costs, no-scan vs scan spans.
- **`go-perf-sync-pool`** — sync.Pool deep (per-P, victim cache, GC interaction, reset discipline, when it helps vs hurts). Routes the "items are transient" rule to go-sync-primitives; owns the *performance engineering*.
- **`go-perf-struct-layout`** — field alignment/padding, fieldalignment, AoS vs SoA, pointer-free structs for GC, `unsafe.Sizeof`.
- **`go-perf-false-sharing`** — cache lines, padding hot counters, `cpu.CacheLinePad`. (Could fold into struct-layout, but it's a distinct mental model; recommend separate, cross-linked.)
- **`go-perf-gc-tuning`** — GOGC, GOMEMLIMIT, pacer, ballast-is-obsolete, gctrace, runtime/metrics, allocation-rate reduction. (Overlaps area 10; merge.)
- **`go-perf-green-tea-gc`** — could be a short note inside gc-tuning rather than its own skill (it's an opaque runtime change, little code surface). Recommend fold into gc-tuning.

---

## 5. Data structures, slices & maps (performance depth)

**What / why skill-worthy.** Beyond the correctness owned by `go-slices-and-maps`: growth factors, preallocation as a *throughput* lever, Swiss Tables (1.24) internals and their memory/CPU profile, map key cost (string hashing), `clear()` semantics/perf, set patterns by cost, struct-of-arrays, ring buffers, intrusive/linked structures. LLMs default to naive `append` without prealloc, use `map[string]struct{}` sets without considering cost, and don't know Swiss Tables changed map behavior.

**Primary sources.**
- Swiss Tables: https://go.dev/blog/swisstable ; disable via `GOEXPERIMENT=noswissmap` (1.24); Datadog field reports https://www.datadoghq.com/blog/engineering/go-swiss-tables/ and the memory-regression follow-up https://www.datadoghq.com/blog/engineering/go-memory-regression/
- Slice internals & growth: https://go.dev/blog/slices-intro and `src/runtime/slice.go` `growslice` (growth ~2x small, ~1.25x large; the exact thresholds changed over versions — cite source not folklore).
- `clear` builtin (1.21): https://pkg.go.dev/builtin#clear (maps: deletes all keys incl. NaN; slices: zeroes elements).
- Maps internals 1.24: https://themsaid.com/map-internals-go-1-24
- SoA / data-oriented design: dgryski go-perfbook https://github.com/dgryski/go-perfbook ; "Data-Oriented Design" general.
- Ring buffers / intrusive lists: `container/ring`, `container/list` (note: interface-based, allocates; hand-rolled intrusive is faster).

**Key APIs / flags / commands.** `make([]T, 0, n)`, `make(map[K]V, n)` (prealloc hint), `slices.Grow`, `slices.Clip`, `clear(m)`/`clear(s)`, `copy`. `GOEXPERIMENT=noswissmap` to A/B the map impl.

**Common LLM mistakes.** No prealloc when length is known; appending in a loop causing repeated `growslice`; using a map where a slice/sorted-slice or a switch would be faster; `map[string]bool` vs `map[string]struct{}` (memory); not using `clear()` (1.21) and instead re-`make`-ing; assuming map iteration is cheap/ordered; ignoring that large maps never shrink (must rebuild).

**Skill split.** **`go-perf-slices`** (growth, prealloc, `slices.Grow`, reuse, batching, avoiding realloc) and **`go-perf-maps`** (Swiss Tables, prealloc, key-cost, set patterns, clear(), never-shrink, when-not-to-use-a-map). Plus **`go-perf-data-oriented-layout`** (SoA vs AoS, ring buffers, intrusive structures, cache-friendly access) — overlaps struct-layout (area 4); could merge into one "data-oriented design" skill. Route correctness to existing go-slices-and-maps.

---

## 6. Strings / bytes / encoding (performance depth)

**What / why skill-worthy.** `strings.Builder`, zero-copy `unsafe.String`/`unsafe.Slice` (1.20), `[]byte` reuse, `bytes.Buffer` pooling, strconv vs fmt in hot paths, encoding hot paths, json/v2. The correctness layer is `go-strings-bytes-runes`; the *zero-copy and allocation* layer is deeper and very mistake-prone (LLMs do `[]byte(s)`/`string(b)` round-trips in hot loops, use `fmt.Sprintf` where `strconv` is 10x cheaper, build strings with `+=`).

**Primary sources.**
- `strings.Builder`: https://pkg.go.dev/strings#Builder (Grow, don't copy after use). `bytes.Buffer`: https://pkg.go.dev/bytes#Buffer.
- Zero-copy conversions (1.20): https://pkg.go.dev/unsafe#String and https://pkg.go.dev/unsafe#Slice ; the safe idioms replacing the old reflect.StringHeader hack. Note the **read-only / lifetime hazards**.
- strconv vs fmt: https://pkg.go.dev/strconv (Append* family: `strconv.AppendInt(buf, n, 10)` avoids allocation).
- **encoding/json/v2 + jsontext (1.25 experiment)**: https://go.dev/blog/jsonv2-exp , https://pkg.go.dev/encoding/json/v2 , https://pkg.go.dev/encoding/json/jsontext ; proposal https://github.com/golang/go/issues/71845 . Enabled via `GOEXPERIMENT=jsonv2`. Big decode/encode speedups, streaming via `MarshalEncode`/`UnmarshalDecode`, `jsontext.Encoder/Decoder`.
- dgryski perfbook strings section.

**Key APIs / flags / commands.** `strings.Builder.Grow`, `strconv.Append*`, `unsafe.String(&b[0], len(b))`, `unsafe.Slice`, `bytes.Buffer` + `sync.Pool`, `io.WriteString`, `utf8.AppendRune`. `GOEXPERIMENT=jsonv2`.

**Common LLM mistakes.** `string(b)`/`[]byte(s)` copies in hot paths (not knowing the compiler elides *some* via special cases like `m[string(b)]` and `for range string(b)`, but not in general); `fmt.Sprintf("%d", n)` instead of `strconv.Itoa`/`AppendInt`; using `unsafe.String` without guaranteeing immutability (UB); building strings with `+=`; re-allocating a `bytes.Buffer` per call instead of pooling/Reset.

**Skill split.** **`go-perf-strings-bytes-zerocopy`** (Builder/Buffer pooling, strconv.Append, unsafe.String/Slice with safety rules, conversion elision special cases) and **`go-perf-encoding-json`** (json/v2 + jsontext, decoder reuse, avoiding reflection, streaming, `json.RawMessage`). Route json correctness to existing go-json, string correctness to go-strings-bytes-runes.

---

## 7. Concurrency performance

**What / why skill-worthy.** Goroutine cost & scheduler, GOMAXPROCS (container-aware 1.25), atomic vs mutex *cost*, sync.Map vs sharded, RWMutex contention, false sharing, lock-free patterns, channel cost vs alternatives, worker pools/batching, singleflight, errgroup limits, semaphore. The existing concurrency/sync skills own *correctness/lifetime*; the *throughput/contention* engineering is a distinct, deep cluster. LLMs spawn unbounded goroutines, pick RWMutex by reflex, use channels where atomics/sharding win, and don't size worker pools to the workload.

**Primary sources.**
- Scheduler (GMP) design: https://go.dev/src/runtime/proc.go header; Dmitry Vyukov "Scalable Go Scheduler Design Doc" https://golang.org/s/go11sched ; "Analysis of the Go runtime scheduler" talks.
- **Container-aware GOMAXPROCS (1.25)**: https://go.dev/blog/container-aware-gomaxprocs ; proposal https://github.com/golang/go/issues/73193 . Reads cgroup v1 (`cpu.cfs_quota_us`/`cpu.cfs_period_us`) / v2 (`cpu.max`); re-checks ~every 30s. GODEBUG `containermaxprocs=0` disables cgroup default, `updatemaxprocs=0` disables the periodic re-check. New `runtime.SetDefaultGOMAXPROCS()`.
- atomics: https://pkg.go.dev/sync/atomic ; cost vs mutex — mutex is a futex under contention; uncontended mutex ~ a couple atomics. Source `src/sync/mutex.go` (spin + semaphore).
- `sync.Map` two cases: https://pkg.go.dev/sync#Map ; sharded-map pattern (N shards by hash) for write-heavy.
- `singleflight`: https://pkg.go.dev/golang.org/x/sync/singleflight ; `semaphore`: https://pkg.go.dev/golang.org/x/sync/semaphore ; `errgroup` SetLimit: https://pkg.go.dev/golang.org/x/sync/errgroup#Group.SetLimit
- Channel cost: source `src/runtime/chan.go` (lock + copy; buffered vs unbuffered); "channels are not free" — dgryski perfbook.
- False sharing in concurrent counters: `cpu.CacheLinePad`.

**Key APIs / flags / commands.** `runtime.GOMAXPROCS`, `runtime.SetDefaultGOMAXPROCS` (1.25), `GOMAXPROCS` env, `atomic.Int64/Pointer`, `sync.Map`, sharded `[]struct{ mu; m }`, worker pool with bounded channel + N workers, `errgroup.SetLimit(n)`, `semaphore.NewWeighted`, batching to amortize lock/syscall.

**Common LLM mistakes.** Unbounded goroutine fan-out (no SetLimit/semaphore); RWMutex when write fraction is high (RWMutex has higher overhead than Mutex for short critical sections and its own cache contention); a single global mutex/sync.Map under heavy writes instead of sharding; channels as a counter (slow) where `atomic` fits; one goroutine per item with no batching; ignoring container CPU limits (pre-1.25 GOMAXPROCS=host cores → throttling).

**Skill split.** **`go-perf-goroutines-scheduler`** (goroutine cost, GMP scheduler, GOMAXPROCS container-aware 1.25, schedtrace), **`go-perf-atomics-vs-locks`** (atomic vs mutex cost, RWMutex pitfalls, lock-free patterns, false-sharing counters — overlaps area 4 false sharing), **`go-perf-contention-and-sharding`** (sync.Map vs sharded, reducing lock contention, batching, mutex profiles tie-in), **`go-perf-worker-pools-throughput`** (pool sizing, bounded fan-out, errgroup/semaphore/singleflight, channel-vs-alternative). Route correctness/lifetime to existing go-concurrency-goroutines and go-sync-primitives.

**1.25 fact.** Container-aware GOMAXPROCS verified (https://go.dev/blog/container-aware-gomaxprocs); the GODEBUG toggles and 30s re-check confirmed.

---

## 8. Compiler & low-level (BCE, intrinsics, SIMD, microarchitecture)

**What / why skill-worthy.** Bounds-check elimination, function-call overhead, devirtualization (incl. PGO-driven), `math/bits` intrinsics, GOAMD64/GOARCH microarchitecture levels, Plan 9 assembly, and the **new experimental `simd` package (1.26)** are advanced but high-leverage. LLMs almost never write BCE-friendly loops, don't know GOAMD64=v3 exists, and have no idea about the 1.26 SIMD package.

**Primary sources.**
- BCE: https://go101.org/article/bounds-check-elimination.html ; verify with `go build -gcflags='-d=ssa/check_bce/debug=1'`.
- `math/bits` (compiler intrinsics: LeadingZeros, OnesCount, etc.): https://pkg.go.dev/math/bits
- Microarchitecture levels: `GOAMD64` (v1–v4) https://go.dev/wiki/MinimumRequirements#amd64 and https://go.dev/doc/install/source#environment ; `GOARM64`, `GOARM`, `GORISCV64`.
- Assembly (Plan 9): https://go.dev/doc/asm ; `//go:noescape` for asm decls.
- Devirtualization + PGO: https://go.dev/doc/pgo (PGO does profile-guided inlining and **devirtualization** of interface calls); https://go.dev/blog/pgo
- **SIMD package (1.26 experiment)**: proposal https://github.com/golang/go/issues/73787 ; `GOEXPERIMENT=simd`, amd64 only, 128/256/512-bit vectors (`Int8x16`, `Float64x8`, ops like `Int8x16.Add`). API explicitly unstable. [VERIFY package import path — likely `simd` / `archsimd`.]
- Pragmas: `//go:noinline`, `//go:nosplit`, `//go:noescape`, `//go:registerparams`, `//go:linkname` (https://pkg.go.dev/cmd/compile#hdr-Compiler_Directives). Register-based calling convention (1.17+) reduced call overhead.

**Key APIs / flags / commands.** `GOAMD64=v3 go build`; `-gcflags='-d=ssa/check_bce/debug=1'`; `math/bits`; `default.pgo`; `GOEXPERIMENT=simd`; `go tool compile -S` / `go build -gcflags=-S` (asm dump); `go tool objdump`.

**Common LLM mistakes.** Re-indexing `s[i]` repeatedly defeating BCE; not hoisting `_ = s[n-1]` to prove bounds; ignoring GOAMD64 levels for deployment-known CPUs; hand-rolling popcount instead of `math/bits.OnesCount`; assuming interface calls are free (they block inlining unless devirtualized); attempting SIMD without knowing the 1.26 experiment exists.

**Skill split.** **`go-perf-bounds-check-elimination`** (BCE patterns, verifying with the SSA debug flag), **`go-perf-compiler-intrinsics`** (`math/bits`, GOAMD64/GOARCH levels, register calling convention, function-call overhead), **`go-perf-pgo`** (profile-guided optimization end-to-end: collect, `default.pgo`, devirtualization+inlining — deeper than the overview's headline), **`go-perf-simd`** (the 1.26 `simd` experiment + assembly fallback, when to reach for it). PGO arguably its own skill because the overview only name-drops it.

---

## 9. I/O & syscalls

**What / why skill-worthy.** Buffered I/O, `io.Copy`/`ReadFrom`/`WriteTo` fast paths, zero-copy (sendfile/splice), reducing/batching syscalls, readv/writev, mmap, net perf. LLMs write unbuffered byte-at-a-time I/O, `ioutil.ReadAll` huge files, ignore that `io.Copy` auto-uses `sendfile`, and make a syscall per small write.

**Primary sources.**
- `bufio`: https://pkg.go.dev/bufio (Reader/Writer/Scanner; remember to `Flush`).
- `io.Copy` and the `ReaderFrom`/`WriterTo` interfaces (auto zero-copy): https://pkg.go.dev/io#Copy , `#ReaderFrom`, `#WriterTo`. On Linux `os.File`/`net.TCPConn` implement these and use `sendfile`/`splice` — source `src/internal/poll/sendfile_linux.go`, `splice_linux.go`.
- Zero-copy net: `(*TCPConn).ReadFrom` → splice; `(*TCPConn).WriteTo`.
- mmap: `golang.org/x/exp/mmap` https://pkg.go.dev/golang.org/x/exp/mmap or syscall `Mmap`.
- readv/writev: `net.Buffers` (writev) https://pkg.go.dev/net#Buffers ; `(*os.File).ReadFrom`.
- Reducing syscalls / batching: writev via `net.Buffers`, `bufio` to coalesce.

**Key APIs / flags / commands.** `bufio.NewReaderSize`/`NewWriterSize` + `Flush`; `io.Copy`/`io.CopyBuffer` (reuse buffer); `net.Buffers` for writev; `sendfile` (automatic); `bufio.Scanner` with `Buffer` for large lines.

**Common LLM mistakes.** Unbuffered writes (one syscall each); forgetting `bufio.Writer.Flush`; `io.ReadAll` on unbounded input; not reusing the buffer in `io.CopyBuffer`; copying file→socket in userspace instead of letting `io.Copy` use sendfile; `bufio.Scanner` default 64KB token limit panics on long lines.

**Skill split.** **`go-perf-buffered-io`** (bufio, io.Copy/CopyBuffer, ReaderFrom/WriterTo, scanner sizing, flush discipline) and **`go-perf-zerocopy-and-syscalls`** (sendfile/splice, net.Buffers writev, mmap, batching syscalls, reducing syscall count). Could be one skill `go-perf-io-throughput`; recommend two given depth.

---

## 10. Latency & GC tuning (tail latency)

**What / why skill-worthy.** Tail latency (p99/p999), GC tuning for latency vs throughput, GOMEMLIMIT vs GOGC tradeoffs, STW pauses, allocation-rate reduction. Overlaps area 4's GC knobs — recommend ONE `go-perf-gc-tuning` skill that covers both the knobs and the latency framing, plus a distinct latency-methodology angle.

**Primary sources.** GC guide latency section https://go.dev/doc/gc-guide#Latency ; Go GC is concurrent mark-sweep with sub-ms STW; `GODEBUG=gctrace=1` pause column; `runtime/metrics` `/gc/pauses:seconds` (histogram), `/sched/latencies:seconds`. Tail-latency methodology: Gil Tene "How NOT to Measure Latency" (coordinated omission) https://www.youtube.com/watch?v=lJ8ydIuPFeU ; HDR histograms.

**Key APIs / flags / commands.** `GOMEMLIMIT` to cap heap and trade throughput for staying under memory; `GOGC` higher = fewer GCs = more throughput but more memory; `/gc/pauses:seconds` and `/sched/latencies:seconds` from runtime/metrics; reduce allocation rate to reduce GC frequency (the biggest latency lever).

**Common LLM mistakes.** Measuring mean not p99; coordinated omission in load tests; tuning GOGC for latency when the real fix is fewer allocations; assuming Go STW is long (it's sub-ms); setting GOMEMLIMIT without a small GOGC floor (thrashing risk).

**Skill split.** **`go-perf-gc-tuning`** (GOGC/GOMEMLIMIT/pacer/ballast-obsolete/gctrace — merges area 4's GC bullet) and **`go-perf-tail-latency`** (p99/p999, coordinated omission, allocation-rate→GC-frequency, scheduler latency metrics). Two skills; tail-latency is a methodology skill.

---

## 11. Tooling

**What / why skill-worthy.** The full toolbox: benchstat, pprof, `go tool trace`, perflock, `-gcflags`, GODEBUG (gctrace, schedtrace, scheddetail, allocfreetrace, inittrace, madvdontneed, plus the new containermaxprocs/updatemaxprocs/greenteagc), `runtime/metrics`, `expvar`, Linux `perf`/`perf_event`, bcc/bpftrace, dgryski go-perfbook. Mostly folds INTO the relevant skills, but a **GODEBUG + runtime/metrics reference skill** is worth standing up because it's cross-cutting and LLMs don't know the knobs.

**Primary sources.**
- GODEBUG list: https://pkg.go.dev/runtime#hdr-Environment_Variables and the GODEBUG history page https://go.dev/doc/godebug ; `src/runtime/extern.go` (verified: `gctrace`, `schedtrace`, `scheddetail`, `inittrace`, `madvdontneed`).
- `runtime/metrics`: https://pkg.go.dev/runtime/metrics (prefer over `ReadMemStats`); names verified from `src/runtime/metrics/description.go` (e.g. `/sched/goroutines:goroutines`, `/sched/latencies:seconds`, `/gc/gogc:percent`, `/gc/gomemlimit:bytes`).
- `expvar`: https://pkg.go.dev/expvar
- perflock: https://github.com/aclements/perflock
- Linux perf / flame graphs: https://www.brendangregg.com/perf.html ; bpftrace.
- dgryski go-perfbook: https://github.com/dgryski/go-perfbook (the canonical community perf reference).

**Key commands.** `GODEBUG=gctrace=1,schedtrace=1000`, `go test -gcflags=...`, `go tool pprof`, `go tool trace`, `benchstat`, `perflock go test ...`, `perf record -g ./bin && perf report`.

**Skill split.** **`go-perf-godebug-and-metrics`** (the runtime knobs + runtime/metrics/expvar observability — a reference skill) and **`go-perf-os-tooling`** (Linux perf, flame graphs, bpftrace, perflock — when Go's own tools aren't enough). The rest folds into the specific skills (benchstat→benchmarking, pprof→profiling).

---

## 12. Methodology / process

**What / why skill-worthy.** When to optimize, USE method, micro vs macro, A/B with benchstat, CI perf-regression gating, perf budgets, the Go performance mantras, reproducible benchmarks. This is the **FOUNDATION** skill — the deep peer of the existing `go-performance` overview. It owns the *discipline at depth*: the order of operations, choosing the right tool for the question (CPU profile vs tracer vs benchmark), Brendan Gregg's USE method, statistical rigor, and not trusting microbenchmarks.

**Primary sources.** Rob Pike's rules / "Notes on Programming in C" https://www.lysator.liu.se/c/pikestyle.html ; Knuth premature-optimization; Brendan Gregg USE method https://www.brendangregg.com/usemethod.html ; dgryski go-perfbook https://github.com/dgryski/go-perfbook ; Go diagnostics https://go.dev/doc/diagnostics ; benchstat statistics.

**Common LLM mistakes.** Optimizing without a profile; choosing the wrong diagnostic (pprof for a latency/scheduling problem); trusting one benchmark run; optimizing a cold path; not gating regressions in CI.

**Skill split.** **`go-perf-methodology`** = **FOUNDATION**. Every other `go-perf-*` skill routes its "should I even do this / how do I know it worked" back here. It defers the high-level loop to the existing `go-performance` overview and adds the depth (tool selection matrix, USE method, statistical rigor, CI gating, budgets).

---

## Cross-cutting version facts (verified this session)

| Fact | Version | How to enable / source |
|---|---|---|
| `for b.Loop()` benchmark loop | 1.24 | https://pkg.go.dev/testing#B.Loop (owned by go-testing-advanced) |
| Swiss Tables built-in map | 1.24 | default; `GOEXPERIMENT=noswissmap` to disable. https://go.dev/blog/swisstable |
| `unsafe.String`/`unsafe.Slice` zero-copy | 1.20 | https://pkg.go.dev/unsafe#String |
| `clear` builtin | 1.21 | https://pkg.go.dev/builtin#clear |
| GOMEMLIMIT soft memory limit | 1.19 | https://go.dev/doc/gc-guide#Memory_limit |
| Container-aware GOMAXPROCS | **1.25** | automatic; GODEBUG `containermaxprocs=0`/`updatemaxprocs=0`; `runtime.SetDefaultGOMAXPROCS`. https://go.dev/blog/container-aware-gomaxprocs |
| Green Tea GC | **1.25** experiment (`GOEXPERIMENT=greenteagc`), **default in 1.26** | https://go.dev/blog/greenteagc , issue #73581 |
| encoding/json/v2 + jsontext | **1.25** experiment (`GOEXPERIMENT=jsonv2`) | https://go.dev/blog/jsonv2-exp , issue #71845 |
| Trace flight recorder (`trace.FlightRecorder`) | **1.25** | https://go.dev/blog/flight-recorder |
| Experimental `simd` package | **1.26** (`GOEXPERIMENT=simd`, amd64, 128/256/512-bit) | issue #73787 — API unstable [VERIFY import path] |
| Arenas (`GOEXPERIMENT=arenas`) | frozen/discouraged, no GA path | issue #51317 — mention as "do not rely on" |
| Register-based calling convention | 1.17+ | reduced call overhead |

---

## PROPOSED SKILL LIST (candidate names, kebab-case, grouped)

**FOUNDATION (others depend on this):**
- **`go-perf-methodology`** ⭐ FOUNDATION — measure-first at depth: tool-selection matrix (benchmark vs CPU profile vs tracer vs heap), USE method, statistical rigor, CI perf-gating, perf budgets, micro-vs-macro. Routes the high-level loop to existing `go-performance`.

**Benchmarking & measurement:**
- `go-perf-benchmarking-statistics` — benchstat, p-values, geomean, `-count`, reproducible environment, perflock, A/B method, CI regression gating, "microbenchmarks lie." (mechanics → go-testing-advanced)

**Profiling & tracing:**
- `go-perf-pprof-profiling` — CPU + heap pprof workflow, top/list/disasm, `-cum`, inuse-vs-alloc, differential profiling, profile labels.
- `go-perf-block-mutex-profiles` — contention diagnosis: block/mutex/goroutine profiles, SetBlockProfileRate/SetMutexProfileFraction.
- `go-perf-execution-tracer` — runtime/trace, `go tool trace`, regions/tasks/logs, flight recorder (1.25), latency/scheduling/GC visualization.
- `go-perf-continuous-profiling` — net/http/pprof safely in prod, Pyroscope/Parca, diffing profiles over time. (could fold into pprof)

**Compiler / allocation analysis:**
- `go-perf-escape-analysis` — reading `-gcflags=-m`, what forces heap (returned pointers, interface boxing, closures, `any` params, slice/map element escape).
- `go-perf-inlining` — mid-stack inlining, the budget, what blocks it, `//go:noinline`, inlining's role in BCE/devirtualization.
- `go-perf-bounds-check-elimination` — BCE-friendly loops, verifying with the SSA debug flag.
- `go-perf-compiler-intrinsics` — `math/bits`, GOAMD64/GOARCH microarchitecture levels, register calling convention, call overhead.
- `go-perf-pgo` — profile-guided optimization end-to-end: collect, `default.pgo`, devirtualization + inlining.
- `go-perf-simd` — the 1.26 `simd` experiment + Plan 9 assembly fallback; when to reach for vectorization.

**Memory, allocation & GC:**
- `go-perf-allocator-internals` — size classes, tiny allocator, mcache/mcentral/mheap, scan vs no-scan spans, true cost of "1 alloc."
- `go-perf-sync-pool` — sync.Pool deep (per-P, victim cache, GC interaction, reset discipline, when it hurts). (rule → go-sync-primitives)
- `go-perf-struct-layout` — field alignment/padding, `fieldalignment`, pointer-free structs for GC, `unsafe.Sizeof`. (AoS/SoA may live here)
- `go-perf-false-sharing` — cache lines, padding hot counters, `cpu.CacheLinePad`.
- `go-perf-gc-tuning` — GOGC, GOMEMLIMIT, pacer, ballast-is-obsolete, gctrace, Green Tea GC, allocation-rate reduction. (merges areas 4+10 GC)
- `go-perf-tail-latency` — p99/p999, coordinated omission, allocation-rate→GC-frequency, scheduler latency metrics.

**Data structures (perf depth; correctness → go-slices-and-maps):**
- `go-perf-slices` — growth internals, prealloc, `slices.Grow`, reuse/batching, avoiding realloc.
- `go-perf-maps` — Swiss Tables (1.24), prealloc, key-cost, set patterns, `clear()`, never-shrink, when-not-to-use-a-map.
- `go-perf-data-oriented-layout` — SoA vs AoS, ring buffers, intrusive structures, cache-friendly access. (may merge with struct-layout)

**Strings / bytes / encoding (perf depth):**
- `go-perf-strings-bytes-zerocopy` — Builder/Buffer pooling, `strconv.Append*`, `unsafe.String`/`Slice` with safety rules, conversion-elision special cases.
- `go-perf-encoding-json` — json/v2 + jsontext (1.25), decoder reuse, avoiding reflection, streaming. (correctness → go-json)

**Concurrency performance (correctness → go-concurrency-goroutines / go-sync-primitives):**
- `go-perf-goroutines-scheduler` — goroutine cost, GMP scheduler, container-aware GOMAXPROCS (1.25), schedtrace.
- `go-perf-atomics-vs-locks` — atomic-vs-mutex cost, RWMutex pitfalls, lock-free patterns.
- `go-perf-contention-and-sharding` — sync.Map vs sharded maps, reducing lock contention, batching (pairs with block/mutex profiles).
- `go-perf-worker-pools-throughput` — pool sizing, bounded fan-out, errgroup `SetLimit`/semaphore/singleflight, channel-vs-alternative.

**I/O & syscalls:**
- `go-perf-buffered-io` — bufio, `io.Copy`/`CopyBuffer`, ReaderFrom/WriterTo, scanner sizing, flush discipline.
- `go-perf-zerocopy-and-syscalls` — sendfile/splice, `net.Buffers` writev, mmap, batching/reducing syscalls.

**Tooling (cross-cutting reference):**
- `go-perf-godebug-and-metrics` — GODEBUG knobs (gctrace/schedtrace/allocfreetrace/inittrace/containermaxprocs/greenteagc), `runtime/metrics`, expvar.
- `go-perf-os-tooling` — Linux `perf`, flame graphs, bpftrace, perflock for when Go's own tools aren't enough.

**Count: 1 foundation + ~28 candidate skills.** Mergers available if the plan wants fewer (escape+inlining; struct-layout+false-sharing+data-oriented; the two I/O skills; continuous-profiling into pprof; green-tea into gc-tuning) — but the user asked for many, and each listed skill is independently deep with its own primary sources and its own cluster of LLM mistakes.
