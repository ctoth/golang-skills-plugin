# golang-skills

A Claude Code plugin: 25 agent skills for writing and reviewing idiomatic, modern Go (1.21–1.26).

Each skill is a focused guide on one area of Go — error handling, concurrency, interfaces, generics, testing, modules, and so on. Skills auto-invoke when you write or edit the relevant code, and you can call any of them by name. They cite primary sources (the Go blog, spec, package docs) and call out the specific traps older training data still emits.

## Install

This repo is a Claude Code marketplace. Add it, then install the plugin:

```
/plugin marketplace add ctoth/golang-skills-plugin
/plugin install golang@golang-skills-marketplace
```

Or point at a local clone:

```
/plugin marketplace add /path/to/golang-skills-plugin
```

Skills work in Claude Code, Codex CLI, and Gemini CLI.

## Skills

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

## Layout

```
.claude-plugin/marketplace.json   marketplace manifest
plugins/golang/
  .claude-plugin/plugin.json      plugin manifest
  skills/<skill-name>/
    SKILL.md                      the guide (frontmatter + body)
    references/
      common-mistakes.md          worked wrong/right examples
      sources.yaml                cited primary sources
```

`reports/` holds the research and planning notes the skills were built from.

## License

MIT
