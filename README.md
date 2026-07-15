# golang-skills

A cross-agent skill marketplace with two plugins of agent skills for Go:

- **`golang`** — 25 skills for writing and reviewing idiomatic, modern Go (1.21–1.26).
- **`performant-golang`** — 34 deep performance-engineering skills, the layer beneath `go-performance`.

Each skill is a focused guide on one area. Skills auto-invoke when you write or edit the relevant code, and you can call any of them by name. They cite primary sources (the Go blog, spec, package docs) and call out the specific traps older training data still emits.

## Install

### Claude Code

This repo remains a Claude Code marketplace. Add it, then install whichever plugin you want:

```
/plugin marketplace add ctoth/golang-skills-plugin
/plugin install golang@golang-skills-marketplace
/plugin install performant-golang@golang-skills-marketplace
```

Or point at a local clone:

```
/plugin marketplace add /path/to/golang-skills-plugin
```

### Codex

Codex can use the native plugin manifests in each plugin root:

```
codex plugin marketplace add ctoth/golang-skills-plugin
codex plugin add golang@golang-skills-marketplace
codex plugin add performant-golang@golang-skills-marketplace
```

For a local clone, point Codex at the repo root:

```
codex plugin marketplace add /path/to/golang-skills-plugin
codex plugin add golang@golang-skills-marketplace
codex plugin add performant-golang@golang-skills-marketplace
```

`marketplace add` registers the repository; each `plugin add` command installs one
of its plugins. The Codex marketplace is `.agents/plugins/marketplace.json`; each
plugin also has a native `.codex-plugin/plugin.json`.

### Antigravity

Antigravity consumes the same open Agent Skills format directly from skill folders. Install the skill folders you want into one of Antigravity's skill locations:

- Project scope: copy or link `plugins/golang/skills/<skill-name>/` or `plugins/performant-golang/skills/<skill-name>/` into `<project-root>/.agents/skills/`.
- Global Antigravity scope: copy or link selected skill folders into `~/.gemini/config/skills/`.
- Antigravity CLI global scope: copy or link selected skill folders into `~/.gemini/antigravity-cli/skills/`.

Do not edit the copied skill contents; the canonical source remains under `plugins/*/skills/` in this repository.

## `golang` skills

| Skill | Covers |
|---|---|
| `go-idiomatic-discipline` | The dual-axis root: handle errors honestly (floor) without over-abstracting (ceiling). Every other skill routes back here. |
| `go-error-handling` | Errors as values — `%w` wrapping, `errors.Is`/`As`/`AsType`, sentinel vs typed errors, `errors.Join`. |
| `go-defer-panic-recover` | LIFO defer semantics, when to panic, recover only at boundaries, the loop-defer leak. |
| `go-concurrency-goroutines` | Goroutine lifetime and ownership — never start one you can't stop; `WaitGroup`, `errgroup`, worker pools. |
| `go-channels-select` | Channel directionality, who closes, comma-ok/range idioms, buffered vs unbuffered, `select` with `default` and the nil-channel trick. |
| `go-context` | `context.Context` discipline — first param, derive-and-cancel, `Done()`/`Err()`, cause/AfterFunc, request-scoped values. |
| `go-sync-primitives` | `Mutex`/`RWMutex` (never copy), `Once`, typed `sync/atomic`, `sync.Map`, `sync.Pool`. |
| `go-race-and-memory-model` | What a data race actually is, happens-before, the `-race` detector, `testing/synctest`. |
| `go-interfaces` | Accept interfaces / return structs, small consumer-side interfaces, and the typed-nil-error gotcha. |
| `go-generics` | When a type parameter earns its place vs an interface; constraints, inference, generic aliases. |
| `go-iterators-rangefunc` | Push iterators (`iter.Seq`/`Seq2`), honoring `yield`'s bool, `iter.Pull`, and not iteratorizing a slice you already have. |
| `go-slices-and-maps` | Slices as views (the aliasing/append bug), nil maps, randomized iteration, the `slices`/`maps` stdlib. |
| `go-strings-bytes-runes` | Strings as UTF-8 bytes, byte vs rune indexing, `string(int)` trap, `strings.Builder`, `strconv` vs `fmt`. |
| `go-json` | `encoding/json` — exported-only fields, struct tags, `omitempty` vs `omitzero`, `float64` decoding, streams. |
| `go-time` | Never `==` on `time.Time`, the reference layout (`2006-01-02`), `Duration` literals, timers, `time.Since`. |
| `go-slog-logging` | Structured logging with `log/slog` over `fmt.Println` debugging; typed attrs, levels, handlers. |
| `go-zero-values-and-construction` | Useful zero values, keyed literals, `new` vs `&T{}` vs `make`, functional options, iota enums. |
| `go-naming-and-style` | MixedCaps, initialisms, `-er` interfaces, receiver names, package naming, doc comments. |
| `go-project-layout` | Start flat, thin `main` behind `cmd/`, `internal/` for privacy, package by responsibility, no `util` grab-bags. |
| `go-modules-and-versioning` | `go.mod`/`go.sum` via the tool, MVS, `/v2` import paths, `go mod tidy`, `tool` directives, workspaces. |
| `go-testing-tabledriven` | Table tests, `t.Run` subtests, `t.Helper`, `t.Cleanup`, `t.Parallel`, golden files. |
| `go-testing-advanced` | Fuzzing, `b.Loop` benchmarks, `testing/synctest`, coverage, stdlib over testify. |
| `go-performance` | Measure first — `-bench`/`benchstat`, pprof, escape analysis, allocation reduction, PGO. |
| `go-tooling-and-static-analysis` | The CI gate — `gofmt`, `go vet`, `staticcheck`, `golangci-lint`, `govulncheck`, `-race`. |
| `go-version-feature-map` | Go 1.21→1.26 feature reference and modernization rules keyed to the module's `go` directive. |

## `performant-golang` skills

The deep performance-engineering layer. `go-performance` in the `golang` plugin is the measure-first entry point; these 34 skills are the depth beneath it.

| Skill | Covers |
|---|---|
| `go-perf-methodology` | Measure-first discipline at depth — the tool-selection matrix, when to profile vs benchmark vs trace. |
| `go-perf-benchmarking-statistics` | Trustworthy measurement — `-count`≥10, `benchstat` significance, controlling noise. |
| `go-perf-pprof-profiling` | The full pprof workflow — CPU/heap from benchmarks and `net/http/pprof`, `top`/`list`/`web`. |
| `go-perf-execution-tracer` | `runtime/trace` at depth — regions, tasks, logs; reading the trace viewer. |
| `go-perf-block-mutex-profiles` | Contention diagnosis — block, mutex, and goroutine profiles (and why they're off by default). |
| `go-perf-godebug-and-metrics` | Runtime observability — `GODEBUG` trace knobs (gctrace, schedtrace) and `runtime/metrics`. |
| `go-perf-os-tooling` | OS-level tooling — Linux `perf stat`/`record`, flame graphs, hardware counters. |
| `go-perf-escape-analysis` | Reading `-gcflags=-m` to keep values on the stack. |
| `go-perf-inlining` | What the inliner does, the cost budget, and how to keep hot functions inlinable. |
| `go-perf-bounds-check-elimination` | How the SSA BCE pass works and how to write index code it can prove safe. |
| `go-perf-compiler-intrinsics` | `math/bits` intrinsics and microarchitecture tuning. |
| `go-perf-simd` | Vectorization via hand-written Plan 9 assembly; when it's worth it. |
| `go-perf-allocator-internals` | Size classes, the tiny allocator, rounding waste. |
| `go-perf-gc-tuning` | `GOGC` vs `GOMEMLIMIT`, the off+limit pattern, thrashing. |
| `go-perf-sync-pool` | `sync.Pool` as a GC-pressure reliever — per-P pools, the victim cache. |
| `go-perf-struct-layout` | Field alignment, padding, and ordering to shrink struct size. |
| `go-perf-false-sharing` | Cache-line contention across cores and how to pad it away. |
| `go-perf-data-oriented-layout` | Struct-of-Arrays vs Array-of-Structs and when SoA wins. |
| `go-perf-slices` | `growslice` factors, preallocation, avoiding hidden reallocation. |
| `go-perf-maps` | Swiss Tables (1.24), preallocation, map performance. |
| `go-perf-strings-bytes-zerocopy` | `strings.Builder`, `strconv.Append*`, avoiding `[]byte`↔`string` copies. |
| `go-perf-encoding-json` | Reflection/allocation cost, pooled Encoder/Decoder, faster JSON. |
| `go-perf-buffered-io` | `bufio` to batch small reads/writes into few large syscalls. |
| `go-perf-zerocopy-and-syscalls` | `io.Copy` → `sendfile`/`splice`, reducing syscalls. |
| `go-perf-goroutines-scheduler` | Stack cost, the G-M-P model, work-stealing. |
| `go-perf-worker-pools-throughput` | Bounded fan-out vs goroutine-per-item, pool sizing. |
| `go-perf-atomics-vs-locks` | When typed `sync/atomic` beats a mutex, and when it doesn't. |
| `go-perf-contention-and-sharding` | Lock striping by hash; shard count and padding. |
| `go-perf-tail-latency` | p99/p999 over the mean; coordinated omission, open-loop load. |
| `go-perf-pgo` | Profile-Guided Optimization with a representative production profile. |
| `go-perf-code-review` | Reviewing Go for performance — free wins vs premature pessimization. |
| `go-perf-budgets-and-lifecycle` | Where perf work belongs in the lifecycle; keeping it from rotting. |
| `go-perf-production-incidents` | Diagnosing a live incident — OOMKill, GC death-spiral, CPU pegged. |
| `go-perf-audience-and-tradeoffs` | Framing a perf decision by audience — library author vs service owner. |

## Layout

```
.claude-plugin/marketplace.json   Claude marketplace manifest (lists both plugins)
.agents/plugins/marketplace.json  Codex marketplace manifest (lists both plugins)
plugins/
  golang/
    .claude-plugin/plugin.json    Claude plugin manifest
    .codex-plugin/plugin.json     Codex plugin manifest
    skills/<skill-name>/
      SKILL.md                    the guide (frontmatter + body)
      references/
        common-mistakes.md        worked wrong/right examples
        sources.yaml              cited primary sources
  performant-golang/              same structure
```

`reports/` holds the research and planning notes the skills were built from.

## License

MIT
