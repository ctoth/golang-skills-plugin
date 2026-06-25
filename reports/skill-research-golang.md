# Domain Research: Idiomatic Modern Go Skills (Go 1.22–1.26, June 2026)

Phase 1 domain map for an AI-agent skill set (SKILL.md files) covering modern, idiomatic Go.
Target: more comprehensive than a 12-skill TypeScript set. This document seeds a planning agent.

Each candidate records: the idiomatic rule, the common LLM/beginner mistake it corrects, primary-source URLs, and overlaps.

---

## Primary Source Anchors (cite these repeatedly)

- Go Spec: https://go.dev/ref/spec
- Effective Go: https://go.dev/doc/effective_go
- Go Code Review Comments (wiki): https://go.dev/wiki/CodeReviewComments
- Go Wiki index: https://go.dev/wiki/
- Google Go Style Guide (guide / decisions / best-practices): https://google.github.io/styleguide/go/ , https://google.github.io/styleguide/go/decisions , https://google.github.io/styleguide/go/best-practices
- Uber Go Style Guide: https://github.com/uber-go/guide/blob/master/style.md
- Go Memory Model: https://go.dev/ref/mem
- Go Modules Reference: https://go.dev/ref/mod
- Effective error handling (1.13): https://go.dev/blog/go1.13-errors
- Pipelines & cancellation: https://go.dev/blog/pipelines
- Context: https://go.dev/blog/context
- Race Detector: https://go.dev/blog/race-detector and https://go.dev/doc/articles/race_detector
- Defer/Panic/Recover: https://go.dev/blog/defer-panic-and-recover
- slog: https://go.dev/blog/slog and https://pkg.go.dev/log/slog
- When To Use Generics: https://go.dev/blog/when-generics ; Intro: https://go.dev/blog/intro-generics
- Range over func: https://go.dev/blog/range-functions
- Loop var fix (1.22): https://go.dev/blog/loopvar-preview ; https://go.dev/wiki/LoopvarExperiment
- Release notes: https://go.dev/doc/go1.21 , /go1.22 , /go1.23 , /go1.24 , /go1.25 , /go1.26
- staticcheck: https://staticcheck.dev/docs/ ; golangci-lint: https://golangci-lint.run/ ; govulncheck: https://go.dev/blog/govulncheck ; PGO: https://go.dev/doc/pgo

---

## Candidate Skills (one-line scope each)

1. **go-error-handling** — wrapping with `%w`, `errors.Is/As`, sentinel vs typed errors, message conventions, `errors.Join`, `errors.AsType` (1.26).
2. **go-error-control-flow** — named returns + `defer` to decorate/close errors, when to wrap vs add context vs return bare, the "handle once" rule.
3. **go-concurrency-goroutines** — goroutine lifetime, never start one you can't stop, leak avoidance, `WaitGroup`/`WaitGroup.Go` (1.25), `errgroup`.
4. **go-channels-select** — directionality, who-closes ownership, nil-channel tricks, `select`/`default`, buffered vs unbuffered, signal channels (`chan struct{}`).
5. **go-context** — propagation as first arg, never store in a struct, cancellation/deadlines, value-key discipline, `WithCancelCause`/`WithoutCancel` (1.21).
6. **go-sync-primitives** — `Mutex`/`RWMutex` (don't copy, zero value), `Once`, `atomic` typed values, `sync.Map` only-when, `sync.Pool` discipline.
7. **go-race-and-memory-model** — what a data race is, the happens-before model, `-race` in CI/tests, common false-confidence patterns.
8. **go-interfaces** — accept interfaces/return structs, keep interfaces small + consumer-side, interface pollution, `io.Reader/Writer`, embedding.
9. **go-typed-nil-gotcha** — nil interface vs interface holding typed-nil pointer; returning concrete error types.
10. **go-generics** — type params, constraints, `comparable`, inference, the slices/maps packages, "don't reach for generics first."
11. **go-naming-and-style** — MixedCaps, initialism casing (`URL`,`ID`), package names, no `Get` prefix, receiver names, line-of-sight/early return.
12. **go-doc-comments** — comment as full sentence starting with the identifier, package docs, `Deprecated:`, examples as docs.
13. **go-zero-values-and-construction** — make zero value useful, avoid needless constructors, composite literals, functional options vs config struct.
14. **go-slices-and-maps** — slice aliasing/append surprises, capacity/preallocation, copy semantics, `slices`/`maps` stdlib, `clear`, nil vs empty.
15. **go-strings-bytes-runes** — `[]byte`/`string` conversion cost, `strings.Builder`, runes vs bytes, UTF-8, `unicode/utf8`.
16. **go-json** — struct tags, `omitempty` vs `omitzero` (1.24), `json.Number`, streaming decode, unknown fields, time formatting, json/v2 (1.25 experiment).
17. **go-time** — monotonic vs wall clock, `time.Duration` literals, layout-constant formatting, timers/tickers cleanup, `Equal` not `==`.
18. **go-slog-logging** — structured logging, attrs/levels, handlers, context, replacing `log`/`fmt.Print` debugging, `slog.Group`.
19. **go-testing-tabledriven** — table tests, `t.Run` subtests, `t.Helper`, `t.Cleanup`, `t.Parallel` (+ 1.22 loop var), golden files.
20. **go-testing-advanced** — fuzzing, benchmarks (`b.Loop` 1.24, `b.ReportAllocs`), `testing/synctest` (1.25), coverage, stdlib vs testify.
21. **go-defer-panic-recover** — defer semantics/cost/ordering, loop-defer pitfall, panic only for programmer errors, recover only in deferred funcs.
22. **go-modules-and-versioning** — `go.mod`/`go.sum`, semantic import versioning, MVS, `replace`/`retract`, `go get`/`go mod tidy`, toolchain lines, `tool` directives (1.24).
23. **go-project-layout** — `internal/`, `cmd/`, package-by-responsibility, the "standard layout" myth, avoid `util`/`common`/`base`.
24. **go-workspaces** — `go.work` for multi-module local dev vs `replace`.
25. **go-tooling-lint** — `gofmt`/`gofumpt`, `go vet`, staticcheck, golangci-lint, `govulncheck`, build tags, `go generate`, `go fix`/modernizers (1.26).
26. **go-performance** — escape analysis, allocation reduction, preallocation, `pprof`, benchmarking discipline, PGO, avoiding premature optimization.
27. **go-enums-iota-stringer** — typed constants via `iota`, `Stringer`, `go:generate stringer`, exhaustiveness pitfalls.
28. **go-iterators-rangefunc** — `iter.Seq`/`Seq2`, writing push iterators, `for range` over functions (1.23), when not to.
29. **go-version-feature-map** — `min`/`max`/`clear` (1.21), loop var (1.22), range-int (1.22), iterators (1.23), generic aliases (1.24), `omitzero`/`tool`/`b.Loop`/weak/`testing/synctest` (1.24/1.25), green-tea GC, self-referential generics + `errors.AsType` + `new(expr)` (1.26).

(15–25 requested; 29 listed so the planner can merge/cut. Natural merges noted per section.)

---

## 1. Error Handling

**Idiomatic rules**
- Errors are values; handle them, don't just propagate blindly. Return `error` as the last value.
- Wrap with `fmt.Errorf("doing X: %w", err)` to preserve the chain; inspect with `errors.Is` (sentinel) and `errors.As` (typed). Don't string-match error text.
- Sentinel errors: `var ErrNotFound = errors.New("not found")` — exported, comparable with `errors.Is`. Use sparingly (they become API).
- Custom error types implement `Error() string`; expose data via fields and match with `errors.As`.
- Error strings: lowercase, no trailing punctuation, no capitalization (they get concatenated). https://go.dev/wiki/CodeReviewComments#error-strings
- Add context at each layer but don't repeat ("failed to ..." chains). Decide wrap vs not: wrap to add caller context; don't wrap if you're exposing an internal type you don't want as API.
- `errors.Join` (1.20) for multiple errors; iterate with `errors.Is/As` over the tree.
- `errors.AsType[T]` (1.26) is the generic, type-safe form of `errors.As`.

**Common LLM/beginner mistakes**
- Using `%v` instead of `%w` (breaks `errors.Is/As`), or wrapping when the caller shouldn't see internals.
- `if err.Error() == "not found"` string comparison.
- Capitalized / punctuated error strings ("Failed to open file.").
- Returning `errors.New` inside hot loops; comparing wrapped errors with `==`.
- Overusing panics for ordinary failures.

**Primary sources**
- https://go.dev/blog/go1.13-errors (wrapping, Is/As)
- https://go.dev/blog/errors-are-values
- https://pkg.go.dev/errors (Is, As, Join, Unwrap)
- https://go.dev/wiki/CodeReviewComments#error-strings and #dont-panic
- https://google.github.io/styleguide/go/decisions#errors

**Overlaps:** control-flow (#2), defer-based close (#21), context cancellation errors (#5).

---

## 2. Error Control Flow (named returns, defer-decorate, handle-once)

**Rules**
- Named return + `defer` to add context or capture `Close` errors:
  `defer func() { if cerr := f.Close(); err == nil { err = cerr } }()`.
- Handle an error exactly once: either log OR return, not both.
- Early return / line-of-sight: keep the happy path at minimal indentation, return on error. https://google.github.io/styleguide/go/best-practices#error-handling
- Don't decorate with redundant "error" / "failed" words.

**Mistakes**
- Ignoring `Close()` errors on writers; `defer f.Close()` on a file being written.
- Log-and-return double reporting.
- Deeply nested `if err == nil { ... }` instead of early returns.

**Primary sources**
- https://google.github.io/styleguide/go/best-practices#error-handling
- https://go.dev/blog/defer-panic-and-recover (defer mechanics)
- https://go.dev/wiki/CodeReviewComments#indent-error-flow

**Overlaps:** #1, #21.

---

## 3. Concurrency — Goroutines & Lifetime

**Rules**
- Never start a goroutine without knowing how/when it stops. Tie lifetime to a `context.Context` or a `WaitGroup`.
- "Don't create goroutines in libraries; let the caller control concurrency." https://google.github.io/styleguide/go/best-practices#goroutine-lifetimes
- Use `sync.WaitGroup`; in 1.25+ prefer `wg.Go(func(){...})` which does Add/Done for you. https://pkg.go.dev/sync#WaitGroup.Go
- Use `golang.org/x/sync/errgroup` for fan-out with first-error + cancellation; `SetLimit` for bounded concurrency. https://pkg.go.dev/golang.org/x/sync/errgroup
- Pass loop variables correctly — since 1.22 the per-iteration scope fix removes the classic capture bug, but the module must declare `go 1.22+`.

**Mistakes**
- Leaked goroutines blocked on a channel nobody closes / a context nobody cancels.
- `go func(){ ... }()` capturing a loop var in pre-1.22 modules.
- Library spawning background goroutines the caller can't stop.
- WaitGroup `Add` inside the goroutine (race) — vet's new `waitgroup` analyzer (1.25) catches misplaced Add.

**Primary sources**
- https://go.dev/blog/pipelines
- https://google.github.io/styleguide/go/best-practices#goroutine-lifetimes
- https://pkg.go.dev/golang.org/x/sync/errgroup
- https://go.dev/doc/go1.25 (waitgroup vet analyzer, WaitGroup.Go)

**Overlaps:** channels (#4), context (#5), race (#7).

---

## 4. Channels & Select

**Rules**
- Channel directionality in signatures: `<-chan T` / `chan<- T`.
- The sender owns the channel and closes it; never close from the receiver; never close twice. Closing signals "no more values."
- Use `chan struct{}` for pure signals (done/quit).
- Nil channels block forever — useful to disable a `select` case dynamically.
- `select` with `default` for non-blocking; `for range ch` to drain until closed.
- Unbuffered = synchronization point; buffered = decoupling with a known bound. Don't pick buffer sizes by superstition.

**Mistakes**
- Closing a channel to "stop" receivers from the receiver side; double close → panic.
- Sending on a closed channel → panic.
- Using channels where a `Mutex` is simpler ("share memory by communicating" is not absolute).
- Unbounded buffered channels masking backpressure.

**Primary sources**
- https://go.dev/blog/pipelines (fan-in/out, done channel, cancellation)
- https://go.dev/ref/spec#Channel_types and #Close
- https://go.dev/wiki/CodeReviewComments (synchronization)
- Effective Go concurrency: https://go.dev/doc/effective_go#concurrency

**Overlaps:** #3, #5.

---

## 5. Context

**Rules**
- `ctx context.Context` is the first parameter, named `ctx`; never store it in a struct. https://pkg.go.dev/context
- Propagate the incoming context; derive with `WithCancel`/`WithTimeout`/`WithDeadline`; always `defer cancel()`.
- Context values are for request-scoped data crossing API boundaries, not optional params; use a private key type to avoid collisions.
- `WithCancelCause`/`Cause` (1.20) to attach a reason; `WithoutCancel`, `WithDeadlineCause`, `AfterFunc` (1.21).
- Check `ctx.Err()` / `<-ctx.Done()` in long loops; return `context.Canceled`/`DeadlineExceeded`.

**Mistakes**
- Storing context in a struct field; passing `context.TODO()` everywhere in production paths.
- Using context values to pass required function arguments.
- Forgetting `defer cancel()` (leaks the timer/goroutine).
- `string` map keys for context values (collisions).

**Primary sources**
- https://go.dev/blog/context
- https://pkg.go.dev/context
- https://go.dev/blog/context-and-structs (don't store in structs)
- https://google.github.io/styleguide/go/decisions#contexts

**Overlaps:** #3, #4.

---

## 6. Sync Primitives

**Rules**
- Zero `sync.Mutex` is ready to use; embed by value, never copy a struct containing one (vet `copylocks`).
- Keep the critical section small; `RWMutex` only when reads dominate and contention is measured.
- `sync.Once` for one-time init; `sync.OnceFunc/OnceValue` (1.21).
- Prefer `sync/atomic` typed values (`atomic.Int64`, `atomic.Pointer[T]`, 1.19) over the old function forms.
- `sync.Map` only for specific patterns (append-only / disjoint key sets across goroutines); otherwise a plain map + Mutex is faster and clearer.
- `sync.Pool` for transient, reconstructable objects (e.g. buffers); never assume an object survives; reset on Put. GC clears it.

**Mistakes**
- Copying a `Mutex`/`WaitGroup`/struct-with-lock (pass by pointer).
- Reaching for `sync.Map` by default.
- Storing pointers to managed memory in `sync.Pool` and leaking; not resetting buffers.
- Using `atomic` for multi-word invariants (need a Mutex).

**Primary sources**
- https://pkg.go.dev/sync (Mutex, RWMutex, Once, Pool, Map)
- https://pkg.go.dev/sync/atomic (typed atomics)
- https://github.com/uber-go/guide/blob/master/style.md#synchronisation
- https://google.github.io/styleguide/go/decisions#mutexes

**Overlaps:** #7, performance/sync.Pool (#26).

---

## 7. Race Detector & Memory Model

**Rules**
- A data race = two goroutines access the same memory concurrently, at least one a write, without synchronization. It's a bug even if "it works."
- The Go memory model defines happens-before; don't rely on it informally — use channels/locks/atomics.
- Run `go test -race` and build/CI with `-race`; it has runtime cost so use in tests, not prod.
- `testing/synctest` (1.25) gives deterministic, virtualized-time concurrency tests.

**Mistakes**
- "It passed once" as proof of correctness; visibility assumptions without synchronization.
- Using a plain `bool` flag across goroutines instead of atomic/channel.

**Primary sources**
- https://go.dev/ref/mem
- https://go.dev/doc/articles/race_detector and https://go.dev/blog/race-detector
- https://go.dev/doc/go1.25 (testing/synctest graduated)

**Overlaps:** #3, #6.

---

## 8. Interfaces & API Design

**Rules**
- "Accept interfaces, return concrete (structs)." Define interfaces at the consumer, keep them small (1–3 methods). https://go.dev/wiki/CodeReviewComments#interfaces
- Don't add an interface "just in case" (interface pollution); add it when there's a second implementation or a real test seam.
- Prefer stdlib interfaces (`io.Reader`, `io.Writer`, `fmt.Stringer`, `error`).
- Embedding for composition; name single-method interfaces with `-er`.
- `any` (alias for `interface{}`, 1.18) only when genuinely heterogeneous; prefer generics or concrete types.

**Mistakes**
- Defining a giant interface mirroring a struct's whole method set, on the producer side.
- "One interface per struct" / `FooInterface` naming.
- Overusing `any` and runtime type switches where generics fit.

**Primary sources**
- https://go.dev/wiki/CodeReviewComments#interfaces
- https://go.dev/doc/effective_go#interfaces
- https://google.github.io/styleguide/go/best-practices#interfaces
- https://github.com/uber-go/guide/blob/master/style.md#verify-interface-compliance

**Overlaps:** typed-nil (#9), generics (#10).

---

## 9. Typed-nil Interface Gotcha

**Rules**
- An interface is nil only if both its type and value are nil. A `(*T)(nil)` stored in an `error`/`any` is non-nil.
- Don't return a concrete pointer typed as `error` from a variable that may be nil — return `nil` explicitly. Declare the function return as `error`, not `*MyError`.

**Mistakes**
- `func f() error { var e *MyErr; ...; return e }` → caller's `err != nil` is always true.

**Primary sources**
- https://go.dev/doc/faq#nil_error
- https://go.dev/tour/methods/12 (nil interface values)
- https://github.com/uber-go/guide/blob/master/style.md#avoid-mutable-globals (adjacent; FAQ is primary)

**Overlaps:** #1, #8. Could be merged into #8.

---

## 10. Generics

**Rules**
- Use type parameters when functions operate identically over many types (containers, general algorithms) or to reduce repetitive `interface{}` + type assertions. https://go.dev/blog/when-generics
- Constraints: `comparable`, `any`, named constraint interfaces, `~T` for underlying types; `golang.org/x/exp/constraints` / inline.
- Prefer `slices`/`maps` stdlib generic helpers over hand-rolled loops where they read better.
- Don't use generics when: a single concrete type, when an interface method already abstracts behavior, or when it hurts readability.
- 1.24: generic type aliases. 1.26: a generic type may reference itself in its constraint list.

**Mistakes**
- Generifying prematurely; one-implementation generics.
- Using generics where an interface (behavioral polymorphism) is the right tool.
- Misusing `comparable` with types that panic on `==`.

**Primary sources**
- https://go.dev/blog/when-generics
- https://go.dev/blog/intro-generics
- https://pkg.go.dev/slices and https://pkg.go.dev/maps
- https://go.dev/doc/go1.24 (generic type aliases); https://go.dev/doc/go1.26 (self-referential)

**Overlaps:** #8, #14.

---

## 11. Naming & Idiomatic Style

**Rules**
- `MixedCaps`/`mixedCaps`, never underscores. Exported = capitalized.
- Initialisms keep case: `URL`, `ID`, `HTTP`, `userID`, `ServeHTTP` — not `Url`/`Id`. https://go.dev/wiki/CodeReviewComments#initialisms
- No `Get` prefix on getters; getter for `owner` is `Owner()`. https://go.dev/doc/effective_go#Getters
- Package names: short, lowercase, no underscores/plurals; avoid `util`, `common`, `base`, `helpers`. Don't stutter (`http.HTTPServer` → `http.Server`).
- Short receiver names (1–2 letters), consistent across methods; not `this`/`self`.
- Line-of-sight: early return, minimal nesting.
- Let `gofmt` decide formatting; don't argue.

**Mistakes**
- `GetUser`, `userId`, `HttpClient`, `myUtils` package, `this` receivers, snake_case identifiers.
- Stuttering names; over-long variable names for short scopes (idiomatic Go uses `i`, `r`, `buf`).

**Primary sources**
- https://go.dev/doc/effective_go#names
- https://go.dev/wiki/CodeReviewComments#initialisms and #receiver-names and #package-names
- https://google.github.io/styleguide/go/decisions#naming
- https://github.com/uber-go/guide/blob/master/style.md#naming

**Overlaps:** #12, #13.

---

## 12. Doc Comments

**Rules**
- Doc comment is a complete sentence beginning with the name: `// Foo does X.`
- Every exported identifier documented; package doc in one file (`// Package foo ...`).
- `Deprecated:` convention; runnable `Example` functions serve as tested docs.
- Use the gofmt-supported doc comment markup (lists, links, headings).

**Mistakes**
- Comments not starting with the identifier; restating the obvious; missing package docs.

**Primary sources**
- https://go.dev/doc/comment (Go Doc Comments)
- https://go.dev/blog/godoc and https://tip.golang.org/doc/comment
- https://google.github.io/styleguide/go/decisions#documentation

**Overlaps:** #11. Could merge into #11.

---

## 13. Zero Values & Construction

**Rules**
- Design types whose zero value is useful (`bytes.Buffer`, `sync.Mutex`, `sync.WaitGroup`).
- Avoid constructors that only set zero values; prefer composite literals with field names.
- For many optional params: functional options or a config struct over telescoping constructors.
- Keyed struct literals (`T{Name: x}`) so adding a field doesn't break call sites; vet flags unkeyed literals of imported structs.

**Mistakes**
- `NewThing()` that just returns `&Thing{}`; positional struct literals across packages; nil-map writes (`var m map[k]v; m[x]=y` panics — must `make`).

**Primary sources**
- https://go.dev/doc/effective_go#composite_literals and #data (allocation)
- https://google.github.io/styleguide/go/decisions#zero-value-mutex (zero value usefulness)
- https://github.com/uber-go/guide/blob/master/style.md#functional-options

**Overlaps:** #14 (nil maps/slices), #6.

---

## 14. Slices & Maps

**Rules**
- A slice is a view (ptr/len/cap); `append` may or may not alias the backing array — subtle aliasing bugs after slicing.
- Preallocate with `make([]T, 0, n)` when size is known; reuse via `s = s[:0]`.
- `nil` slice is valid and rangeable; distinguish nil vs empty when it matters (JSON).
- Maps are unordered; iteration order is randomized intentionally; not safe for concurrent write.
- Use the `slices` package (`Sort`, `Contains`, `Index`, `Equal`, `Clone`, `SortFunc`, `Compact`, `BinarySearch`, `Delete`) and `maps` (`Keys`/`Values` returning iterators in 1.23, `Clone`, `Equal`).
- `clear(m)`/`clear(s)` builtin (1.21).

**Mistakes**
- Assuming `append` copies; mutating shared backing arrays; `b := a[1:3]` then append clobbering `a`.
- Re-implementing sort/contains instead of `slices`.
- Writing to a nil map; relying on map order.
- Memory leak: slicing a huge slice keeps the whole backing array alive (use `slices.Clip` / copy).

**Primary sources**
- https://go.dev/blog/slices-intro (and https://go.dev/blog/slices for append/aliasing)
- https://pkg.go.dev/slices and https://pkg.go.dev/maps
- https://go.dev/doc/effective_go#slices
- https://go.dev/blog/maps

**Overlaps:** #10, #15, #16.

---

## 15. Strings, Bytes, Runes

**Rules**
- `string`↔`[]byte` conversions copy; avoid in hot paths. Build with `strings.Builder` (not `+=` in loops).
- Strings are UTF-8 bytes; `len(s)` is bytes, `for i,r := range s` yields runes; use `utf8.RuneCountInString` for character count.
- `bytes.Buffer`/`strings.Builder`/`bufio` for streaming; `strconv` for number conversion (not `fmt.Sprintf` for hot paths).

**Mistakes**
- `s += x` accumulation in loops (O(n^2) allocs).
- Indexing a string and expecting a character (gets a byte).
- `string(intValue)` thinking it formats a number (it's a rune).

**Primary sources**
- https://go.dev/blog/strings
- https://pkg.go.dev/strings#Builder and https://pkg.go.dev/bytes#Buffer
- https://pkg.go.dev/unicode/utf8
- https://go.dev/blog/normalization

**Overlaps:** #26 (allocations), #14.

---

## 16. JSON (encoding/json + json/v2)

**Rules**
- Struct tags: `json:"name,omitempty"`; exported fields only are (un)marshaled.
- `omitempty` omits empty *JSON* values but NOT zero structs/`time.Time`; `omitzero` (added in 1.24) omits Go zero values / `IsZero()`-true values — use for `time.Time`, `netip.Addr`.
- Use `json.Decoder` for streams; `DisallowUnknownFields` to reject extras; `json.Number` to avoid float precision loss.
- Custom (un)marshal via `MarshalJSON`/`UnmarshalJSON` or `encoding.TextMarshaler`.
- json/v2 (1.25 experiment, `GOEXPERIMENT=jsonv2`): faster, better defaults, `jsontext` low-level; case-sensitive by default, different nil-slice handling.

**Mistakes**
- Expecting `omitempty` to drop a zero `time.Time` or zero struct.
- Lowercase (unexported) fields silently dropped.
- Large-int precision loss decoding into `float64`/`any`.
- Decoding untrusted JSON without size limits / unknown-field handling.

**Primary sources**
- https://pkg.go.dev/encoding/json (tags, omitempty/omitzero)
- https://go.dev/blog/json (JSON and Go)
- https://go.dev/doc/go1.24 (omitzero) ; https://go.dev/blog/jsonv2-exp
- https://pkg.go.dev/encoding/json/v2

**Overlaps:** #17 (time), #14 (nil slices).

---

## 17. Time

**Rules**
- `time.Time` carries wall + monotonic clock; compare with `.Before/.After/.Equal`, not `==`; subtract for durations.
- Format/parse use the reference layout `2006-01-02 15:04:05` (Mon Jan 2 ...), not strftime.
- `time.Duration` is int64 nanoseconds; use typed literals `5 * time.Second`.
- Always stop tickers/timers (`defer t.Stop()`); since 1.23 timer channels are GC-able and synchronous (`asynctimerchan`).
- Use `ctx` deadlines for timeouts rather than ad-hoc timers when possible.

**Mistakes**
- strftime-style format strings; `==` on times across marshaling (monotonic stripped).
- Leaking tickers; sleeping in tests instead of `synctest`.

**Primary sources**
- https://pkg.go.dev/time (Layout constants, monotonic clocks)
- https://go.dev/blog/time (older but canonical layout)
- https://go.dev/doc/go1.23 (synchronous timer channels)

**Overlaps:** #16, #7 (synctest).

---

## 18. Structured Logging (log/slog)

**Rules**
- Prefer `log/slog` (1.21) over `log`/`fmt.Println` for application logging; structured key/value attrs, levels, handlers (Text/JSON).
- Pass `ctx` (`slog.InfoContext`); use `slog.Group`, `With` for shared attrs; strongly-typed `slog.Int/String/...` over the variadic any form in hot paths.
- Don't log-and-return-error (handle once); don't log secrets; one logger config at the edges.
- 1.25: `GroupAttrs`; 1.26: `slog.NewMultiHandler`.

**Mistakes**
- `fmt.Printf` debugging left in; unstructured string concatenation; logging the same error at every layer.

**Primary sources**
- https://go.dev/blog/slog
- https://pkg.go.dev/log/slog
- https://google.github.io/styleguide/go/decisions#logging (logging discipline)

**Overlaps:** #1/#2 (handle once), #5.

---

## 19. Testing — Table-Driven & Structure

**Rules**
- Table-driven tests with a slice of named cases; `t.Run(tc.name, ...)` subtests; descriptive case names.
- `t.Helper()` in assertion helpers so failures point at the caller; `t.Cleanup()` over manual defers for setup teardown.
- `t.Parallel()` for independent cases; pre-1.22 capture the range var (`tc := tc`) — unnecessary in 1.22+ modules.
- Golden files (`-update` flag) for large expected outputs; `testdata/` dir is ignored by the build.
- Use `cmp.Diff` (`google/go-cmp`) for readable struct diffs.

**Mistakes**
- One giant test without subtests; helpers without `t.Helper()`; parallel tests sharing the loop var (pre-1.22) or shared mutable state.
- Asserting with `reflect.DeepEqual` where `cmp.Diff` is clearer.

**Primary sources**
- https://go.dev/wiki/TableDrivenTests
- https://pkg.go.dev/testing (Run, Helper, Cleanup, Parallel)
- https://go.dev/blog/subtests
- https://google.github.io/styleguide/go/decisions#test-functions

**Overlaps:** #20, #29 (loop var).

---

## 20. Testing — Fuzzing, Benchmarks, synctest

**Rules**
- Native fuzzing (1.18): `func FuzzX(f *testing.F)`, `f.Add` seeds, `f.Fuzz`; corpus in `testdata/fuzz`.
- Benchmarks: 1.24 `for b.Loop()` replaces the manual `for i:=0;i<b.N;i++` (prevents dead-code elimination, runs setup once); `b.ReportAllocs()`, `b.ResetTimer()`; benchstat for comparisons.
- `testing/synctest` (1.25 stable) for deterministic concurrency/time tests.
- stdlib `testing` is sufficient for most; testify adds assertions/mocks/suites but is a dependency and `require` vs `assert` differ in fatal behavior — prefer stdlib + go-cmp for new code.
- Run `-race`, measure `-cover`.

**Mistakes**
- Benchmarks the optimizer deletes (no use of result) — 1.24 `b.Loop` fixes this.
- Time-based sleeps for concurrency tests instead of synctest.
- Reaching for testify reflexively.

**Primary sources**
- https://go.dev/blog/fuzz-beta and https://go.dev/security/fuzz/
- https://pkg.go.dev/testing#B (and https://go.dev/doc/go1.24 b.Loop)
- https://pkg.go.dev/testing/synctest (https://go.dev/doc/go1.25)

**Overlaps:** #19, #7, #26.

---

## 21. Defer, Panic, Recover

**Rules**
- `defer` runs LIFO at function return; args evaluated at the `defer` statement, not at execution.
- Don't `defer` in a loop expecting per-iteration cleanup — it stacks until the function returns; wrap the body in a function or close explicitly.
- Defer cost is negligible since 1.14 (open-coded) — don't avoid it for micro-perf in normal paths.
- Panic only for truly unrecoverable / programmer errors; return errors otherwise. Don't panic across package boundaries.
- `recover` only works in a deferred function; use it to convert a panic at a boundary (e.g. per-request handler) into an error, then re-establish invariants.

**Mistakes**
- `for { f, _ := os.Open(...); defer f.Close() }` leaking fds until function end.
- Using panic/recover as exceptions for control flow.
- `recover()` called outside a deferred func (returns nil, does nothing).

**Primary sources**
- https://go.dev/blog/defer-panic-and-recover
- https://go.dev/wiki/CodeReviewComments#dont-panic
- https://google.github.io/styleguide/go/decisions#dont-panic
- https://go.dev/ref/spec#Defer_statements

**Overlaps:** #1, #2.

---

## 22. Modules & Versioning

**Rules**
- `go.mod` (module path, `go` directive/toolchain, requires) + `go.sum` (checksums, commit it). `go mod tidy` keeps deps accurate.
- Semantic Import Versioning: v2+ has `/v2` in the module path and import path.
- Minimal Version Selection: the build uses the minimum version satisfying all requirements — deterministic, no SAT solver.
- `replace` for local/forked deps (dev only ideally); `retract` to pull bad releases; `exclude` rarely.
- The `go` line gates language semantics (e.g. 1.22 loop var). Toolchain line manages the Go version; 1.25 no longer auto-adds it.
- 1.24 `tool` directives + `go tool` replace the `tools.go` blank-import hack.

**Mistakes**
- Editing `go.sum` by hand; not committing it; importing v2+ without `/v2`.
- Believing the latest version is auto-selected (it's MVS minimum).
- `replace` left in a published module.

**Primary sources**
- https://go.dev/ref/mod (modules reference: MVS, SIV, replace/retract)
- https://go.dev/blog/using-go-modules
- https://go.dev/doc/modules/version-numbers
- https://go.dev/doc/go1.24 (tool directives)

**Overlaps:** #23, #24, #25.

---

## 23. Project Layout

**Rules**
- `internal/` enforces import boundaries; `cmd/<name>/` for binaries; package by responsibility/domain, not by layer.
- There is no official "standard project layout" — the popular `golang-standards/project-layout` repo is community, not blessed; the official guidance is the modules layout doc.
- Avoid `util`/`common`/`helpers`/`models` grab-bag packages; name packages for what they provide.
- Keep `main` thin; flat is fine for small modules.

**Mistakes**
- Cargo-culting a deep `pkg/`/`internal/`/`api/` tree for a tiny tool.
- Layer-based packages (`controllers`, `services`, `repositories`) causing import cycles.

**Primary sources**
- https://go.dev/doc/modules/layout (official "Organizing a Go module")
- https://go.dev/doc/effective_go#package-names
- https://google.github.io/styleguide/go/best-practices#package-size
- https://go.dev/blog/package-names

**Overlaps:** #11, #22.

---

## 24. Workspaces (go.work)

**Rules**
- `go work init` / `go.work` for editing multiple local modules together — better than scattering `replace` directives.
- Don't commit `go.work` to a library repo (it's a local dev convenience); add to `.gitignore` typically.

**Primary sources**
- https://go.dev/doc/tutorial/workspaces
- https://go.dev/ref/mod#workspaces
- https://go.dev/blog/get-familiar-with-workspaces

**Overlaps:** #22. Could merge into #22.

---

## 25. Tooling & Static Analysis

**Rules**
- `gofmt` is non-negotiable; `gofumpt` for a stricter superset. Don't hand-format.
- `go vet` catches real bugs (printf, copylocks, loopclosure, struct tags); run in CI. New 1.25 analyzers: `waitgroup`, `hostport`.
- `staticcheck` (SA/ST/S1000 checks) and `golangci-lint` (meta-runner aggregating many linters) for deeper analysis; configure, don't enable everything blindly.
- `govulncheck` scans for known CVEs in *called* code paths (not just imported) using the Go vuln DB.
- Build tags: `//go:build linux` (new form) gate files; `go:generate` automates codegen (`stringer`, mocks).
- 1.26 `go fix` becomes the home of "modernizers" + `//go:fix inline` directives.

**Mistakes**
- Skipping `go vet`/race in CI; enabling all golangci-lint linters and drowning in noise.
- Old `// +build` tags; ignoring govulncheck.

**Primary sources**
- https://pkg.go.dev/cmd/vet and https://staticcheck.dev/docs/
- https://golangci-lint.run/
- https://go.dev/blog/govulncheck and https://pkg.go.dev/golang.org/x/vuln/cmd/govulncheck
- https://pkg.go.dev/cmd/go#hdr-Build_constraints (build tags), https://go.dev/blog/generate

**Overlaps:** #11 (gofmt), #26 (pprof).

---

## 26. Performance

**Rules**
- Measure first: `go test -bench -benchmem`, `pprof` (CPU/heap/block/mutex), benchstat; don't optimize from intuition.
- Understand escape analysis (`go build -gcflags=-m`): values escaping to the heap cause allocs; keep small, non-escaping values on the stack.
- Reduce allocations: preallocate slices/maps, reuse buffers (`sync.Pool`/`s[:0]`), avoid `[]byte`↔`string` copies, use `strconv` over `fmt`.
- PGO (1.21+ GA): commit `default.pgo`, the compiler inlines/devirtualizes hot paths for ~2–14% gains.
- Green Tea GC default in 1.26 (10–40% GC overhead reduction); container-aware GOMAXPROCS (1.25).

**Mistakes**
- Premature optimization; micro-benchmarks that the optimizer deletes (use 1.24 `b.Loop`); guessing instead of profiling.
- Pointer-everything causing heap pressure; `interface{}` boxing in hot loops.

**Primary sources**
- https://go.dev/doc/pgo and https://go.dev/blog/pgo
- https://go.dev/blog/pprof and https://pkg.go.dev/runtime/pprof
- https://go.dev/doc/diagnostics
- https://go.dev/doc/go1.25 / go1.26 (GOMAXPROCS, Green Tea GC)

**Overlaps:** #6 (sync.Pool), #14, #15, #20.

---

## 27. Enums via iota + Stringer

**Rules**
- Typed constant blocks with `iota`: `type Color int; const ( Red Color = iota; Green; Blue )`.
- Implement `String()` (or `go:generate stringer -type=Color`) for readable output; consider `MarshalText` for JSON/enum stability.
- Start at 1 or add an explicit `_`/`Unknown` zero if the zero value should be invalid.
- Go has no real enums — exhaustiveness isn't checked by the compiler; use the `exhaustive` linter.

**Mistakes**
- Untyped/plain `const` ints losing type safety; relying on zero value silently; assuming switch exhaustiveness.

**Primary sources**
- https://go.dev/ref/spec#Iota
- https://pkg.go.dev/golang.org/x/tools/cmd/stringer
- https://go.dev/doc/effective_go#constants
- https://github.com/uber-go/guide/blob/master/style.md#start-enums-at-one

**Overlaps:** #13, #16.

---

## 28. Iterators / Range-over-func (1.23)

**Rules**
- `iter.Seq[V] = func(yield func(V) bool)` and `iter.Seq2[K,V]`; consumed by `for v := range seq`.
- Return `bool` from yield to allow early break; honor it (stop producing when yield returns false). Use `Pull`/`Pull2` to convert push→pull when you need manual stepping.
- Stdlib now returns iterators: `slices.All/Values/Sorted`, `maps.Keys/Values` (1.23).
- Don't write iterators for trivial slices you already have — return the slice. Use iterators for lazy/streaming/large or non-slice sequences.

**Mistakes**
- Ignoring yield's `bool` (can't break / leaks resources).
- Over-engineering iterators where a slice or channel is simpler.

**Primary sources**
- https://go.dev/blog/range-functions
- https://pkg.go.dev/iter
- https://go.dev/doc/go1.23 (range over func, slices/maps iterators)
- https://go.dev/wiki/RangefuncExperiment

**Overlaps:** #14, #4 (vs channels).

---

## 29. Go Version Feature Map (cross-cutting skill / reference)

A skill that tells the agent which idioms are available given the module's `go` directive, and to prefer modern builtins/stdlib.

- **1.21**: `min`, `max`, `clear` builtins; `slices`/`maps`/`cmp` stdlib packages promoted; `log/slog`; `sync.OnceFunc/OnceValue/OnceValues`; `context.WithoutCancel`/`AfterFunc`/`WithDeadlineCause`; PGO GA. https://go.dev/doc/go1.21
- **1.22**: per-iteration loop variable scope (the big one); `for range n` over an integer; `math/rand/v2`; enhanced `http.ServeMux` routing patterns. https://go.dev/doc/go1.22 , https://go.dev/blog/loopvar-preview
- **1.23**: range-over-func + `iter` package; `slices`/`maps` iterator funcs; `unique` package; synchronous timer channels. https://go.dev/doc/go1.23
- **1.24**: generic type aliases; `tool` directives in go.mod; `omitzero` JSON tag; `testing.B.Loop`; `weak` package + improved finalizers (`runtime.AddCleanup`); `os.Root`; Swiss-table maps (faster runtime maps). https://go.dev/doc/go1.24
- **1.25**: `testing/synctest` stable; `encoding/json/v2` experiment (`GOEXPERIMENT=jsonv2`); container-aware GOMAXPROCS; `sync.WaitGroup.Go`; Green Tea GC experiment; vet `waitgroup`/`hostport`; flight recorder. https://go.dev/doc/go1.25
- **1.26**: `errors.AsType[T]`; `new(expr)` with initializer expressions; self-referential generic constraints; Green Tea GC default; `go fix` modernizers + `//go:fix inline`; `slog.NewMultiHandler`; experimental goroutine-leak profile. https://go.dev/doc/go1.26

**Common LLM mistake this corrects:** emitting pre-1.22 `tc := tc` loop-var copies, `for i:=0;i<b.N;i++` benchmarks, hand-rolled `Contains`/`min`/`max`, or `interface{}` instead of `any` — i.e. writing code for an old Go it wasn't told it's on. Also: using features newer than the module's `go` directive allows.

**Overlaps:** touches nearly every other skill; best as a cross-reference "modernization" skill paired with `go fix`/golangci-lint `modernize`.

---

## Suggested Skill Grouping / Merge Notes for the Planner

- **Merge candidates:** #9→#8 (typed-nil into interfaces); #12→#11 (doc comments into style); #24→#22 (workspaces into modules). That yields ~26 distinct skills, still well above the 12-skill TS baseline.
- **Highest LLM-error-density (build first):** #1 error wrapping, #3/#5 goroutine-lifetime+context leaks, #9 typed-nil, #14 slice aliasing, #16 omitempty/omitzero, #19/#20 testing modern idioms, #29 version-aware modernization, #21 loop-defer.
- **Foundational/reference (lower error density but high value):** #11 naming, #22 modules, #25 tooling.
- **Cross-cutting:** #29 should be referenced by most other skills (gate idioms on the `go` directive).

## Coverage Check vs. Requested Areas
All 13 requested areas are covered: 1 errors (#1,#2), 2 concurrency (#3,#4,#6,#7), 3 interfaces (#8,#9), 4 generics (#10), 5 style/naming (#11,#12,#13), 6 stdlib (#14,#15,#16,#17,#18), 7 testing (#19,#20), 8 modules/layout (#22,#23,#24), 9 tooling (#25), 10 performance (#26), 11 defer/panic/recover (#21), 12 context (#5), 13 extras: enums/iota (#27), iterators (#28), version map incl. 1.22 loop var / range-int / min-max-clear / generic aliases (#29).
