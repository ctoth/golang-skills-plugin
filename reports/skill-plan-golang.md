# Skill Build Plan: Idiomatic Modern Go (Go 1.22–1.26)

Phase 2 planning artifact. Turns `reports/skill-research-golang.md` (29 candidates) into an
ordered, deduplicated build plan for the drafting phase. Quality/structure bar = the existing
TypeScript skill set (`../typescript-skills-plugin/plugins/typescript/skills/`): a dual-axis
POLICY-ROOT skill every other skill routes to; heavy inline primary-source citation; cross-references
via "see go-X for Y"; reference files (`common-mistakes.md`, `sources.yaml`, domain-specific).

**Headline decisions**
- **25 skills** (1 policy-root + 24), up from the TS set's 12. Lands at the comprehensive end of
  the requested 18–24; the one-over is deliberate and justified in §1 (modern-Go modernization is
  the project's defining constraint, so `go-version-feature-map` earns a standalone slot).
- **Foundation / policy-root: `go-idiomatic-discipline`** — the "errors are values + clear-is-better-
  than-clever + don't fight the language" spine. Built FIRST; the quality reference all other drafters match.
- Five research candidates are merged away (typed-nil→interfaces, doc-comments→naming,
  workspaces→modules, error-control-flow→error-handling, enums/iota→construction). Justified in §1.

---

## 1. Final Skill List

Naming: kebab-case, `go-` prefix (matches research). Types: **POLICY-ROOT**, **TECHNIQUE**
(authoring-correctness), **DETECTION/TOOLING**, **HUMAN-EXPERIENCE**, **TESTING**. Many skills are
multi-dimensional; the tag is the *primary* lens, secondary noted in prose.

### Wave 0 — Foundation

**1. go-idiomatic-discipline** — *POLICY-ROOT*
Scope: the dual-axis spine — handle errors honestly and don't fight Go (floor), and don't over-
abstract or out-clever the language (ceiling); the hub every other skill routes back to.
Absorbs: synthesis (no single candidate; draws the "errors are values / simplicity / accept-interfaces-
return-structs / don't reach for generics" theme distributed across #1, #8, #10, #21, plus Go Proverbs).
Seeds: https://go.dev/doc/effective_go · https://go.dev/wiki/CodeReviewComments · https://google.github.io/styleguide/go/guide · https://go-proverbs.github.io/ (and https://go.dev/talks/2015/simplicity-is-complicated.slide)
(Dual axis described fully in §2.)

### Wave 1 — Technical-Correctness Core

**2. go-error-handling** — *TECHNIQUE*
Scope: errors as values — wrap with `%w`, inspect with `errors.Is`/`As` (+ `errors.AsType` 1.26),
sentinel vs typed errors, message conventions, `errors.Join`, handle-once, named-return+`defer`
decoration, and line-of-sight early return for the error path.
Absorbs: **#1 error-handling + #2 error-control-flow** (tightly coupled; splitting them invites the
exact redundancy §3 forbids — wrapping and the control-flow that carries it are one topic).
Seeds: https://go.dev/blog/go1.13-errors · https://go.dev/blog/errors-are-values · https://pkg.go.dev/errors · https://go.dev/wiki/CodeReviewComments#error-strings · https://google.github.io/styleguide/go/best-practices#error-handling

**3. go-defer-panic-recover** — *TECHNIQUE*
Scope: `defer` semantics (LIFO, arg-eval-at-statement, open-coded cost, loop-defer pitfall); panic
only for programmer errors; `recover` only in a deferred func and only to convert a boundary panic to an error.
Absorbs: #21.
Seeds: https://go.dev/blog/defer-panic-and-recover · https://go.dev/wiki/CodeReviewComments#dont-panic · https://google.github.io/styleguide/go/decisions#dont-panic · https://go.dev/ref/spec#Defer_statements

**4. go-interfaces** — *TECHNIQUE*
Scope: accept interfaces / return structs, small consumer-side interfaces, interface pollution, stdlib
interfaces, embedding — **and** the typed-nil gotcha (a `(*T)(nil)` in an `error`/`any` is non-nil).
Absorbs: **#8 interfaces + #9 typed-nil** (research-recommended merge; typed-nil is an interface-
representation fact, not a standalone topic).
Seeds: https://go.dev/wiki/CodeReviewComments#interfaces · https://go.dev/doc/effective_go#interfaces · https://google.github.io/styleguide/go/best-practices#interfaces · https://go.dev/doc/faq#nil_error

**5. go-concurrency-goroutines** — *TECHNIQUE*
Scope: goroutine lifetime — never start one you can't stop; tie to `context` or `WaitGroup`; don't
spawn in libraries; `WaitGroup.Go` (1.25), `errgroup` with `SetLimit`.
Absorbs: #3.
Seeds: https://go.dev/blog/pipelines · https://google.github.io/styleguide/go/best-practices#goroutine-lifetimes · https://pkg.go.dev/golang.org/x/sync/errgroup · https://go.dev/doc/go1.25

**6. go-channels-select** — *TECHNIQUE*
Scope: directionality in signatures, sender-owns-and-closes, `chan struct{}` signals, nil-channel
disable trick, `select`/`default`, buffered-vs-unbuffered as a synchronization decision.
Absorbs: #4.
Seeds: https://go.dev/blog/pipelines · https://go.dev/ref/spec#Channel_types · https://go.dev/doc/effective_go#concurrency · https://go.dev/wiki/CodeReviewComments

**7. go-context** — *TECHNIQUE*
Scope: `ctx` first param, never stored in a struct; derive + `defer cancel()`; value-key discipline;
`WithCancelCause`/`WithoutCancel`/`AfterFunc`; checking `ctx.Err()`/`Done()` in loops.
Absorbs: #5.
Seeds: https://go.dev/blog/context · https://pkg.go.dev/context · https://go.dev/blog/context-and-structs · https://google.github.io/styleguide/go/decisions#contexts

**8. go-sync-primitives** — *TECHNIQUE*
Scope: zero-value `Mutex`, never copy a lock (`copylocks`), small critical sections, `Once`/`OnceFunc`,
typed `sync/atomic`, `sync.Map` only-when, `sync.Pool` reset/never-assume-survival.
Absorbs: #6.
Seeds: https://pkg.go.dev/sync · https://pkg.go.dev/sync/atomic · https://google.github.io/styleguide/go/decisions#mutexes · https://github.com/uber-go/guide/blob/master/style.md#synchronisation

**9. go-race-and-memory-model** — *DETECTION/TOOLING* (correctness)
Scope: what a data race is, happens-before, "it passed once" is not proof, `go test -race` in CI,
`testing/synctest` (1.25) for deterministic concurrency tests.
Absorbs: #7.
Seeds: https://go.dev/ref/mem · https://go.dev/doc/articles/race_detector · https://go.dev/blog/race-detector · https://go.dev/doc/go1.25

**10. go-generics** — *TECHNIQUE*
Scope: when type params earn their place vs behavioral interfaces; constraints (`comparable`, `~T`,
`any`); prefer `slices`/`maps` helpers; don't generify prematurely; generic aliases (1.24), self-ref (1.26).
Absorbs: #10.
Seeds: https://go.dev/blog/when-generics · https://go.dev/blog/intro-generics · https://pkg.go.dev/slices · https://go.dev/doc/go1.24

**11. go-slices-and-maps** — *TECHNIQUE*
Scope: slice = view (ptr/len/cap); append-aliasing bugs; preallocation/`s[:0]` reuse; nil vs empty;
map randomized order + no concurrent write; the `slices`/`maps` packages; `clear`; `slices.Clip` leak fix.
Absorbs: #14.
Seeds: https://go.dev/blog/slices · https://pkg.go.dev/slices · https://pkg.go.dev/maps · https://go.dev/doc/effective_go#slices

**12. go-strings-bytes-runes** — *TECHNIQUE*
Scope: `string`↔`[]byte` copy cost; `strings.Builder` not `+=` in loops; bytes vs runes vs UTF-8;
`for i,r := range s`; the `string(intValue)` rune trap; `strconv` over `fmt` in hot paths.
Absorbs: #15.
Seeds: https://go.dev/blog/strings · https://pkg.go.dev/strings#Builder · https://pkg.go.dev/unicode/utf8 · https://go.dev/blog/normalization

**13. go-json** — *TECHNIQUE*
Scope: struct tags, `omitempty` vs `omitzero` (1.24), exported-fields-only, streaming
`Decoder`/`DisallowUnknownFields`, `json.Number` precision, custom marshalers, json/v2 (1.25 experiment).
Absorbs: #16.
Seeds: https://pkg.go.dev/encoding/json · https://go.dev/blog/json · https://go.dev/doc/go1.24 · https://pkg.go.dev/encoding/json/v2

**14. go-time** — *TECHNIQUE*
Scope: wall+monotonic clock, `.Equal`/`.Before` not `==`, reference-layout formatting (`2006-01-02`),
`time.Duration` literals, always-stop tickers/timers, ctx deadlines over ad-hoc timers, 1.23 sync timer channels.
Absorbs: #17.
Seeds: https://pkg.go.dev/time · https://go.dev/blog/time · https://go.dev/doc/go1.23

**15. go-zero-values-and-construction** — *TECHNIQUE*
Scope: design types whose zero value is useful; avoid constructors that only zero; keyed composite
literals; functional options vs config struct; **and** typed constants via `iota`, `Stringer`/`go:generate
stringer`, start-at-one / explicit-Unknown, no compiler exhaustiveness (use the `exhaustive` linter).
Absorbs: **#13 zero-values + #27 enums-iota-stringer** (both are value-modeling: how you bring a value
into existence honestly — the zero-value end and the constant/enum end of the same concern).
Seeds: https://go.dev/doc/effective_go#composite_literals · https://google.github.io/styleguide/go/decisions#zero-value-mutex · https://github.com/uber-go/guide/blob/master/style.md#functional-options · https://go.dev/ref/spec#Iota · https://pkg.go.dev/golang.org/x/tools/cmd/stringer

**16. go-iterators-rangefunc** — *TECHNIQUE*
Scope: `iter.Seq`/`Seq2`, writing push iterators, honoring `yield`'s `bool`, `Pull`/`Pull2`, stdlib
iterator returns (`slices.All`, `maps.Keys`), and *when not to* (return the slice you already have).
Absorbs: #28.
Seeds: https://go.dev/blog/range-functions · https://pkg.go.dev/iter · https://go.dev/doc/go1.23 · https://go.dev/wiki/RangefuncExperiment

### Wave 2 — Human-Experience / Testing-Reality / Process-Integration

**17. go-naming-and-style** — *HUMAN-EXPERIENCE* (readability)
Scope: MixedCaps + initialism casing (`URL`,`ID`), no `Get` prefix, package names (no `util`/`common`),
short consistent receivers, `gofmt`-decides, line-of-sight — **and** doc comments (full-sentence,
identifier-first, package doc, `Deprecated:`, examples-as-docs).
Absorbs: **#11 naming + #12 doc-comments** (research-recommended merge; both are "how the code reads to a human").
Seeds: https://go.dev/doc/effective_go#names · https://go.dev/wiki/CodeReviewComments#initialisms · https://go.dev/doc/comment · https://google.github.io/styleguide/go/decisions#naming

**18. go-slog-logging** — *HUMAN-EXPERIENCE* (the on-call reader)
Scope: `log/slog` over `log`/`fmt.Println`; attrs/levels/handlers; `InfoContext`; `slog.Group`/`With`;
typed attrs in hot paths; don't log-and-return; don't log secrets; configure at the edges.
Absorbs: #18.
Seeds: https://go.dev/blog/slog · https://pkg.go.dev/log/slog · https://google.github.io/styleguide/go/decisions#logging

**19. go-testing-tabledriven** — *TESTING*
Scope: table tests + `t.Run` subtests, `t.Helper`, `t.Cleanup`, `t.Parallel` (+ 1.22 loop var removes
`tc := tc`), golden files / `testdata/`, `cmp.Diff` over `reflect.DeepEqual`.
Absorbs: #19.
Seeds: https://go.dev/wiki/TableDrivenTests · https://pkg.go.dev/testing · https://go.dev/blog/subtests · https://google.github.io/styleguide/go/decisions#test-functions

**20. go-testing-advanced** — *TESTING*
Scope: native fuzzing, benchmarks with `for b.Loop()` (1.24) + `b.ReportAllocs`, `testing/synctest`
(1.25), coverage, and the stdlib-vs-testify stance (prefer stdlib + go-cmp).
Absorbs: #20.
Seeds: https://go.dev/security/fuzz/ · https://pkg.go.dev/testing#B · https://pkg.go.dev/testing/synctest · https://go.dev/doc/go1.24

**21. go-modules-and-versioning** — *PROCESS/TOOLING*
Scope: `go.mod`/`go.sum`, semantic import versioning (`/v2`), MVS (minimum, not latest),
`replace`/`retract`, the `go` directive gating semantics vs the toolchain line, `tool` directives (1.24)
— **and** `go.work` workspaces for multi-module local dev (vs scattered `replace`).
Absorbs: **#22 modules + #24 workspaces** (research-recommended merge).
Seeds: https://go.dev/ref/mod · https://go.dev/blog/using-go-modules · https://go.dev/doc/modules/version-numbers · https://go.dev/doc/tutorial/workspaces

**22. go-project-layout** — *PROCESS/HUMAN-EXPERIENCE*
Scope: `internal/`, `cmd/<name>/`, package-by-responsibility not by layer, the "standard layout" myth,
avoid `util`/`common`/`models` grab-bags, keep `main` thin, flat-is-fine-for-small.
Absorbs: #23.
Seeds: https://go.dev/doc/modules/layout · https://go.dev/blog/package-names · https://google.github.io/styleguide/go/best-practices#package-size · https://go.dev/doc/effective_go#package-names

**23. go-tooling-and-static-analysis** — *DETECTION/TOOLING*
Scope: `gofmt`/`gofumpt`, `go vet` (incl. 1.25 `waitgroup`/`hostport`), staticcheck, golangci-lint
(configure, don't enable-all), `govulncheck`, build tags (`//go:build`), `go generate`, and the 1.26
`go fix` modernizers / `//go:fix inline` — the CI gate that *detects* what the authoring skills teach.
Absorbs: #25 (and the *tooling/modernization* half of #29).
Seeds: https://staticcheck.dev/docs/ · https://golangci-lint.run/ · https://go.dev/blog/govulncheck · https://pkg.go.dev/cmd/vet · https://go.dev/doc/go1.26

**24. go-performance** — *TECHNIQUE/TESTING*
Scope: measure-first (`-bench -benchmem`, `pprof`, benchstat), escape analysis (`-gcflags=-m`),
allocation reduction, PGO (`default.pgo`), container-aware `GOMAXPROCS` (1.25) / Green Tea GC (1.26),
no premature optimization.
Absorbs: #26.
Seeds: https://go.dev/doc/pgo · https://go.dev/blog/pprof · https://go.dev/doc/diagnostics · https://go.dev/doc/go1.25

**25. go-version-feature-map** — *TOOLING/REFERENCE* (cross-cutting)
Scope: which idiom is available given the module's `go` directive, and prefer-the-modern-builtin —
the 1.21→1.26 feature table (`min`/`max`/`clear`, loop var, range-int, iterators, generic aliases,
`omitzero`/`tool`/`b.Loop`, `synctest`/`WaitGroup.Go`, `errors.AsType`/`new(expr)`/Green Tea GC).
Absorbs: #29.
Seeds: https://go.dev/doc/go1.21 · https://go.dev/doc/go1.22 · https://go.dev/doc/go1.23 · https://go.dev/doc/go1.24 · https://go.dev/doc/go1.25 · https://go.dev/doc/go1.26 · https://go.dev/blog/loopvar-preview

**Cut/merged from the 29 candidates:** #2→#1, #9→#8, #12→#11, #24→#22, #27→#15. Net authoring topics
preserved; nothing dropped, only consolidated where two candidates named one concern.

---

## 2. The Policy-Root Skill: `go-idiomatic-discipline`

The TS root (`typescript-type-safety-discipline`) is a **dual-axis** policy: axis 1 = too fast (escape
hatches that satisfy the type-*checker* not the type-*system*), axis 2 = too clever (over-built types);
meta-rule = "sound AND simple." Go's root mirrors this shape exactly, with Go-native axes.

**Why a discipline spine, not error-handling, is the root.** The root must be the skill *every* other
skill routes back to. Error-handling is routed to by *many* skills but not naturally by naming, layout,
or modules. The "clear is better than clever / don't fight the language / errors are values" discipline
*is* the common parent of all of them: interfaces→don't over-abstract; generics→don't reach first;
naming→idiomatic over clever; layout→no `util` grab-bags; testing→stdlib over framework. So discipline
is the true hub; `go-error-handling` is a first-class Wave-1 skill whose *floor* the root states and
whose *depth* the root routes to (precisely how the TS root states the escape-hatch bans but routes
union-narrowing depth to `typescript-discriminated-unions`).

**Dual axis (the central thesis):**

- **Axis 1 — too sloppy / fighting Go (the floor).** Under time pressure the model writes Java/Python-
  in-Go and silences the compiler instead of satisfying the language: discarding errors (`_ = f()`,
  bare `err` ignored), `panic` for ordinary failures, exceptions-via-panic/recover, `Get`-prefixed
  getters, needless OOP/inheritance fantasies, mutable package globals. The Go-native equivalent of
  the escape hatches. **Errors are values — never silently discarded** is the headline rule, stated
  here and routed to `go-error-handling` for depth.
- **Axis 2 — too clever / over-abstracted (the ceiling).** Asked to "make it idiomatic / robust," the
  model over-builds: an interface per struct (interface pollution), generics with one implementation,
  a constructor that only zeroes, a 200-line clever generic, deep framework scaffolding for a 50-line
  tool. "The bigger the interface, the weaker the abstraction"; "a little copying is better than a
  little dependency"; "clear is better than clever" (Go Proverbs). Named here, routed to
  `go-interfaces` / `go-generics` / `go-project-layout` for the specifics.
- **Meta-rule — clear AND correct.** Code that ignores an error is wrong (axis 1). Code that is correct
  but needlessly abstract/clever is *also* wrong (axis 2) — it compiles, it ships, and it is still a
  wrong answer because the next reader pays for it. "Make it idiomatic" is satisfied only when both hold.

Grounding sources: Go Proverbs (go-proverbs.github.io), Effective Go, CodeReviewComments, the Google
Style Guide's "Overview/Guide" (clarity, simplicity, least mechanism), Rob Pike "Simplicity is
Complicated." Built first; it is the worked example of the citation density, dual-axis framing, and
routing discipline that every other drafter copies.

---

## 3. Scope Boundaries (no two skills cover the same ground)

The prompt's named overlap pairs, resolved. Format: **A owns X; routes to B for Y.**

**Concurrency cluster (the biggest dedup risk — 5 skills):**
- **go-concurrency-goroutines** owns goroutine *lifetime/ownership* (start/stop, leaks, errgroup,
  WaitGroup.Go, library-spawning ban). Routes to **go-context** for *how* a goroutine is cancelled, to
  **go-channels-select** for *how* it signals/communicates, to **go-sync-primitives** for `WaitGroup`
  mechanics and shared-state locking, to **go-race-and-memory-model** for whether its shared access is safe.
- **go-channels-select** owns channel *mechanics* (directionality, who-closes, nil-channel, select,
  buffering). Routes to goroutines for *lifetime*, to context for *cancellation signaling* (a `Done()`
  channel is a context concern), to **go-iterators-rangefunc** for the channel-vs-iterator choice.
- **go-context** owns *propagation and cancellation* (first-arg, no-struct-storage, derive/cancel,
  value keys, deadlines). Routes to goroutines for *who-stops-the-goroutine*, to channels for `Done()`
  channel mechanics, to **go-error-handling** for `context.Canceled`/`DeadlineExceeded` as values.
- **go-sync-primitives** owns *shared-memory synchronization* (Mutex/RWMutex/Once/atomic/Pool/Map,
  copylocks). Routes to race for *why* synchronization is required, to goroutines for `WaitGroup`
  lifetime, to **go-performance** for `sync.Pool` as an allocation technique.
- **go-race-and-memory-model** owns the *definition and detection* of races (happens-before, `-race`,
  synctest). Routes to sync/channels for the *fixes*, to **go-testing-advanced** for `synctest`'s test
  API, to **go-tooling-and-static-analysis** for wiring `-race` into CI.

**Errors cluster:**
- **go-error-handling** owns everything about errors-as-values: wrapping, Is/As, sentinel/typed,
  message strings, handle-once, named-return+`defer` *error decoration*. Routes to
  **go-defer-panic-recover** for *defer mechanics* (LIFO, arg-eval, loop-defer) and for *when panic is
  legitimate*; routes to **go-slog-logging** for the log-side of "handle once"; routes to
  **go-interfaces** for the typed-nil-error representation fact.
- **go-defer-panic-recover** owns `defer`/`panic`/`recover` *mechanics and policy*. Routes to
  error-handling for the `defer`-based Close-error-capture *pattern* (it teaches the mechanism; error-
  handling teaches the idiom that uses it) and for "return an error instead of panicking."

**Interfaces vs typed-nil vs generics:**
- **go-interfaces** owns interface *design* + the typed-nil gotcha (merged). Routes to **go-generics**
  for the parametric-vs-behavioral-polymorphism decision, to error-handling for declaring `error`
  (not `*MyError`) returns, to go-zero-values for "accept interfaces, return structs."
- **go-generics** owns type parameters/constraints and the "don't reach first" rule. Routes to
  interfaces for "an interface is the right tool here," to go-slices-and-maps for the `slices`/`maps`
  generic stdlib.

**Value-modeling cluster:**
- **go-zero-values-and-construction** owns zero-value-usefulness, constructors/options, composite
  literals, AND typed constants/iota/Stringer/enums (merged). Routes to **go-naming-and-style** for
  *constant/identifier naming*, to **go-json** for enum (un)marshaling and `omitzero`, to
  **go-slices-and-maps** for the nil-map-write panic.

**Style cluster:**
- **go-naming-and-style** owns identifiers, package names, receivers, formatting, line-of-sight, AND
  doc comments (merged). Routes to **go-project-layout** for *package decomposition* (it owns package
  *names*; layout owns package *boundaries*), to error-handling for *error-string* conventions
  specifically, to go-zero-values for constructor naming.

**Testing pair:**
- **go-testing-tabledriven** owns test *structure* (tables, subtests, helpers, cleanup, parallel,
  golden, cmp.Diff). Routes to **go-testing-advanced** for fuzz/bench/synctest, to race for `-race`.
- **go-testing-advanced** owns fuzzing, benchmarks, synctest, coverage, testify-stance. Routes back to
  tabledriven for base structure, to **go-performance** for *interpreting* benchmark results and pprof,
  to race for the memory-model basis of synctest.

**Modules / layout / workspaces:**
- **go-modules-and-versioning** owns `go.mod`/`go.sum`/MVS/SIV/`replace`/`retract`/`tool`/the `go`
  directive AND workspaces (merged). Routes to **go-project-layout** for *directory structure*, to
  **go-tooling-and-static-analysis** for `govulncheck`/`go mod tidy` in CI, to **go-version-feature-map**
  for "the `go` line gates which language semantics you may use."
- **go-project-layout** owns directory/package *boundaries* (`internal/`, `cmd/`, package-by-
  responsibility). Routes to modules for `go.mod`, to naming for package *names*, to interfaces for
  consumer-side placement.

**Tooling vs version-map vs performance:**
- **go-tooling-and-static-analysis** owns the *tools* (fmt/vet/lint/govulncheck/go-fix/generate) and CI
  wiring. Routes to **go-version-feature-map** for "which idiom does this Go version allow" (it runs the
  modernizers; version-map is the human-readable table of *what* they modernize to).
- **go-version-feature-map** owns the per-release feature table and the "gate idioms on the `go`
  directive" rule. Routes to tooling for `go fix`/`modernize`, and is *referenced by* nearly every
  authoring skill for version floors.
- **go-performance** owns measurement/escape-analysis/PGO/GC. Routes to sync (Pool), strings/slices
  (allocation), testing-advanced (benchmark mechanics).

---

## 4. Cross-Reference Map (routing graph; root is the hub)

Every skill links **to** and **from** `go-idiomatic-discipline` (omitted below for brevity — it is universal).

| Skill | Routes TO (see X for Y) |
|---|---|
| go-error-handling | defer-panic-recover (defer mechanics, panic policy); context (Canceled/DeadlineExceeded); interfaces (typed-nil error); slog (handle-once log side) |
| go-defer-panic-recover | error-handling (Close-error idiom, return-vs-panic) |
| go-interfaces | generics (behavioral vs parametric); error-handling (declare `error` return); zero-values (accept-interfaces/return-structs) |
| go-concurrency-goroutines | context; channels; sync; race; error-handling (errgroup first-error) |
| go-channels-select | goroutines; context (Done); iterators (channel vs iterator) |
| go-context | goroutines; channels; error-handling |
| go-sync-primitives | race; goroutines (WaitGroup); performance (sync.Pool) |
| go-race-and-memory-model | sync; channels; testing-advanced (synctest); tooling (-race in CI) |
| go-generics | interfaces; slices-and-maps; version-feature-map (generic aliases) |
| go-slices-and-maps | strings-bytes-runes (backing array, conversions); performance (prealloc); iterators (slices.All); json (nil vs empty) |
| go-strings-bytes-runes | slices-and-maps; performance (alloc) |
| go-json | time (omitzero/time.Time); slices-and-maps (nil slice); version-feature-map (omitzero, jsonv2) |
| go-time | json; testing-advanced (synctest); context (deadlines) |
| go-zero-values-and-construction | interfaces; sync (zero-value mutex); slices-and-maps (nil map); json (enum marshal/omitzero); naming (constant names) |
| go-iterators-rangefunc | slices-and-maps; channels; version-feature-map (1.23) |
| go-naming-and-style | project-layout (package boundaries); error-handling (error strings); zero-values (constructor naming) |
| go-slog-logging | error-handling (handle once); context (InfoContext) |
| go-testing-tabledriven | testing-advanced; race (-race); version-feature-map (loop var 1.22) |
| go-testing-advanced | testing-tabledriven; race (synctest); performance (benchmarks); tooling |
| go-modules-and-versioning | project-layout; tooling (govulncheck); version-feature-map (go directive) |
| go-project-layout | modules; naming (package names); interfaces (consumer-side) |
| go-tooling-and-static-analysis | race (-race CI); version-feature-map (modernizers); naming (gofmt) |
| go-performance | sync (Pool); slices-and-maps; strings-bytes-runes; testing-advanced; version-feature-map (PGO/GC) |
| go-version-feature-map | tooling (go fix/modernize); referenced by ~all authoring skills |

---

## 5. Build Order / Batches

Foundation first; then skills that others route to come earlier within each wave. Batches are
parallel-safe (no intra-batch dependency); waves are sequential gates.

**Wave 0 — foundation (1 skill, built alone, human-reviewed before any Wave 1 drafting):**
- go-idiomatic-discipline ← the quality reference for all subsequent drafters.

**Wave 1 — technical-correctness core (15 skills, 5 batches):**
- 1a: go-error-handling, go-defer-panic-recover, go-interfaces
- 1b: go-concurrency-goroutines, go-channels-select, go-context
- 1c: go-sync-primitives, go-race-and-memory-model
- 1d: go-generics, go-slices-and-maps, go-strings-bytes-runes
- 1e: go-json, go-time, go-zero-values-and-construction, go-iterators-rangefunc

**Wave 2 — human-experience / testing-reality / process-integration (9 skills, 4 batches):**
- 2a: go-naming-and-style, go-slog-logging
- 2b: go-testing-tabledriven, go-testing-advanced
- 2c: go-modules-and-versioning, go-project-layout
- 2d: go-tooling-and-static-analysis, go-performance, go-version-feature-map

Rationale: Wave 1 is where LLM-error density is highest (errors, concurrency leaks, typed-nil, slice
aliasing, omitempty). go-version-feature-map is built last because it cross-references the authoring
skills it modernizes — easier to write once their idioms are settled.

---

## 6. Coverage-Dimensions Pre-Check

| Dimension | Coverage | Carried by |
|---|---|---|
| **Technical Correctness** | **Strong (over-covered)** | errors, defer/panic, interfaces+typed-nil, 5-skill concurrency cluster, generics, slices/maps, strings, json, time, construction/enums, iterators |
| **Testing Reality** | **Strong** | testing-tabledriven, testing-advanced (fuzz/bench/synctest), race (-race/synctest), performance (benchmark discipline) |
| **Process Integration** | **Strong** | modules (go.mod lifecycle), tooling (CI: fmt/vet/lint/govulncheck/-race), version-feature-map (go-directive gating), project-layout (repo setup), performance (profiling stage) |
| **Human Experience** | **Adequate but distributed — flag** | naming-and-style (reviewer reading clever code), slog (on-call reading logs), project-layout (teammate navigating the repo), error-handling (teammate debugging a swallowed error), goroutines (on-call paged by a leak), typed-nil (debugging an always-non-nil error) |

**Well-covered:** Technical Correctness, Testing Reality, Process Integration.

**Thin / needs attention:** Human Experience is *present in every relevant skill but owned by none* —
there is no single "who suffers" skill the way the technical dimension has a clear home. This is
acceptable (the TS set is the same), but it means each Wave-2 drafter (and goroutines/error-handling
in Wave 1) must be explicitly instructed to foreground the **who-suffers** lens: name the on-call
engineer paged at 3am by the leaked goroutine, the teammate who loses an afternoon to the `_ = err`
that swallowed the root cause, the reviewer who has to reverse-engineer the 200-line clever generic.
Recommend the orchestrator add a one-line "who suffers when this is done badly" requirement to every
Phase-3 drafter prompt rather than spinning a separate HE skill. No Wave-2-only gap large enough to add skills.

---

## 7. Open Questions for the Human Gate

1. **25 vs 24 skills.** I kept `go-version-feature-map` standalone (one over the nominal 24) because
   *modern* Go 1.22–1.26 is the project's defining constraint and many skills route to it for version
   floors. The lever to hit 24: fold its content into `go-tooling-and-static-analysis` (as research
   note #29 suggested) and demote the feature table to a reference file. Keep standalone? (My default: **yes, keep.**)
2. **testify stance.** Research recommends "prefer stdlib + go-cmp; testify is a dependency." Confirm
   `go-testing-advanced` takes an opinionated **default-stdlib, testify-discouraged-not-banned** line
   (acknowledging `require` vs `assert` fatal-behavior nuance). (My default: **yes.**)
3. **1.26 / experimental features.** Date is June 2026; I treat Go 1.26 as **released** and json/v2 +
   Green Tea GC per their 1.25/1.26 status. Drafters will cite `go1.26` release notes as primary. If
   1.26 slipped in reality, version-feature-map and the `errors.AsType`/`go fix`/MultiHandler mentions
   need a "tip/unreleased" caveat. Confirm 1.26-as-released. (My default: **yes, per the stated date.**)
4. **Concurrency granularity.** I split concurrency into 5 skills (goroutines/channels/context/sync/race)
   — the largest cluster. This matches the research candidates and maximizes comprehensiveness, but if
   the human wants a tighter set, goroutines+channels could merge into `go-concurrency-patterns`
   (−1 skill). (My default: **keep 5** — each has distinct, high-density failure modes and clean boundaries per §3.)
