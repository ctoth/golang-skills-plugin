# Go Version Feature Table (1.21 → 1.26)
## Contents

- [Go 1.21](#go-121)
- [Go 1.22](#go-122)
- [Go 1.23](#go-123)
- [Go 1.24](#go-124)
- [Go 1.25](#go-125)
- [Go 1.26](#go-126)
- [Quick "which version do I need" index](#quick-which-version-do-i-need-index)


The consolidated reference behind `go-version-feature-map`: for each release, the feature, the OLD /
stale pattern it replaces, the idiomatic MODERN form, and a primary-source release-note URL. Use it to
answer "what version is this from," "is there a newer way," and "does the module's `go` directive allow
this idiom." Verified against Go 1.26.0.

**The gate (this skill, §1):** the `go` line in `go.mod` "sets the language version the compiler
enforces" ([Go Toolchains](https://go.dev/doc/toolchain)); "the compiler rejects use of language
features introduced after the version specified by the `go` directive" ([Modules
Reference](https://go.dev/ref/mod)). A feature in the table is available only when the `go` line is at
least its version. **Language features** (loop vars, range-over-int, range-over-func, generic aliases,
`new(expr)`) are gated by the directive. **Stdlib additions** (`slices`, `slog`, `errors.AsType`) are
available whenever the *toolchain* is new enough, regardless of the directive — but raising the
directive is still the honest signal of the minimum Go you require.

The `LANG` column marks rows that are compiler-gated language/builtin features (must match the `go`
line) vs `STD` stdlib/tooling additions (toolchain-gated).

---

## Go 1.21

Release notes: https://go.dev/doc/go1.21

| Kind | Feature | Stale pattern it replaces | Modern form |
|---|---|---|---|
| LANG | `min` / `max` builtins | hand-rolled `Max[T]`/`Min[T]` helper or `if a>b` ternary | `max(a, b)`, `min(x, y, z)` (variadic, any ordered type) |
| LANG | `clear` builtin | `for k := range m { delete(m, k) }`; manual slice zeroing | `clear(m)` (empties a map), `clear(s)` (zeroes a slice) |
| STD | `slices` package | hand-rolled `Contains`/`IndexOf`/`Equal`/`sort.Slice` wrappers | `slices.Contains`, `slices.Index`, `slices.Sort`, `slices.Equal`, `slices.Clone` |
| STD | `maps` package | manual map clone/key loops | `maps.Clone`, `maps.Equal` |
| STD | `cmp` package | bespoke comparison helpers | `cmp.Compare`, `cmp.Less`, `cmp.Ordered` constraint |
| STD | `log/slog` | `log.Printf` / `fmt.Println` for app logging | `slog.Info("msg", "key", val)` structured logging |
| STD | `sync.OnceFunc`/`OnceValue`/`OnceValues` | a `sync.Once` plus a manually guarded variable | `var get = sync.OnceValue(expensiveInit)` |
| STD | `context.WithoutCancel` / `AfterFunc` / `WithDeadlineCause` | detaching/timeout cause workarounds | `context.WithoutCancel(ctx)`, `context.AfterFunc(ctx, fn)` |
| STD | PGO generally available | (new capability) | commit `default.pgo`; the compiler optimizes hot paths |

> "The new functions `min` and `max` compute the smallest (or largest, for `max`) value of a fixed
> number of given arguments." · "The new function `clear` deletes all elements from a map or zeroes all
> elements of a slice." — [go1.21](https://go.dev/doc/go1.21)

---

## Go 1.22

Release notes: https://go.dev/doc/go1.22 · Loop-var background: https://go.dev/blog/loopvar-preview

| Kind | Feature | Stale pattern it replaces | Modern form |
|---|---|---|---|
| LANG | **per-iteration loop variables** | `x := x` copy before a goroutine/closure/`t.Parallel()` | nothing — the loop variable is fresh each iteration |
| LANG | range over integer | `for i := 0; i < n; i++` (counter only) | `for i := range n` (or `for range n` when index unused) |
| STD | `math/rand/v2` | `math/rand` global-seed APIs | `math/rand/v2` (`IntN`, generic `N`, `ChaCha8`/`PCG`) |
| STD | `net/http.ServeMux` method+wildcard routing | a third-party router for simple cases | `mux.HandleFunc("GET /items/{id}", h)` |

> "Previously, the variables declared by a 'for' loop were created once and updated by each iteration.
> In Go 1.22, each iteration of the loop creates new variables, to avoid accidental sharing bugs." ·
> "'For' loops may now range over integers." — [go1.22](https://go.dev/doc/go1.22)

**Gate note:** the loop-variable change is tied to the module's `go` line. A `go 1.21` module keeps the
old shared-variable semantics even when built by a 1.26 toolchain.

---

## Go 1.23

Release notes: https://go.dev/doc/go1.23

| Kind | Feature | Stale pattern it replaces | Modern form |
|---|---|---|---|
| LANG | range-over-func iterators | bespoke `Each(func(...))` callbacks; channel-based iteration | `for v := range seq` where `seq` is `iter.Seq[V]` |
| STD | `iter` package | ad-hoc iteration interfaces | `iter.Seq[V]`, `iter.Seq2[K,V]`, `iter.Pull` |
| STD | `slices` iterator funcs | collect-then-sort loops | `slices.Sorted`, `slices.All`, `slices.Values`, `slices.Collect`, `slices.Backward` |
| STD | `maps` iterator funcs | manual key/value collection | `maps.Keys`, `maps.Values`, `maps.All`, `maps.Collect` |
| STD | `unique` package | hand-built interning maps | `unique.Make(v)` returning a `unique.Handle[T]` |
| STD | GC-able / synchronous timer channels | leaked unstopped timers; buffered-channel `Reset`/`Stop` races | unreferenced `Timer`/`Ticker` is collected; channel cap is 0 |

> The for-range clause "now accepts iterator functions of the following types `func(func() bool)`,
> `func(func(K) bool)`, `func(func(K, V) bool)`." — [go1.23](https://go.dev/doc/go1.23)

> "These new behaviors [timer GC] are only enabled when the main Go program is in a module with a
> `go.mod` `go` line using Go 1.23.0 or later." — [go1.23](https://go.dev/doc/go1.23)

---

## Go 1.24

Release notes: https://go.dev/doc/go1.24

| Kind | Feature | Stale pattern it replaces | Modern form |
|---|---|---|---|
| LANG | generic type aliases | non-parameterized alias workarounds | `type Set[T comparable] = map[T]struct{}` |
| STD | `omitzero` JSON tag | `omitempty` on `time.Time` (never omits a zero time) | `` `json:"at,omitzero"` `` |
| STD | `tool` directives in `go.mod` | the `tools.go` blank-import hack | `go get -tool ...`; `go tool <name>` |
| STD | `testing.B.Loop` | `for i := 0; i < b.N; i++` | `for b.Loop() { ... }` |
| STD | `weak` package | hand-built weak maps/caches | `weak.Pointer[T]` |
| STD | `runtime.AddCleanup` | `runtime.SetFinalizer` | `runtime.AddCleanup(p, fn, arg)` (multiple, interior, no cycle leaks) |
| STD | `os.Root` | manual path-traversal validation | `os.OpenRoot(dir)`; `root.Open(name)` confined to `dir` |
| STD | Swiss-table builtin maps | (transparent perf improvement) | no code change — faster `map` runtime |

> "unlike `omitempty`, `omitzero` omits zero-valued `time.Time` values, which is a common source of
> friction." · "Benchmarks may now use the faster and less error-prone `testing.B.Loop` method ... in
> place of the typical loop structures involving `b.N`." · `tool` directives "remove the need for the
> previous workaround of adding tools as blank imports to a file conventionally named 'tools.go'." —
> [go1.24](https://go.dev/doc/go1.24)

---

## Go 1.25

Release notes: https://go.dev/doc/go1.25 · (no language changes this release)

| Kind | Feature | Stale pattern it replaces | Modern form |
|---|---|---|---|
| STD | `sync.WaitGroup.Go` | `wg.Add(1); go func(){ defer wg.Done(); ... }()` | `wg.Go(func() { ... })` |
| STD | `testing/synctest` (stable) | `time.Sleep`-based flaky concurrency tests | `synctest.Test(t, func(t){...})` with virtual time |
| STD | `encoding/json/v2` (experiment) | `encoding/json` quirks (case-insensitive, nil-slice) | `GOEXPERIMENT=jsonv2`; `encoding/json/v2`, `jsontext` |
| STD | container-aware `GOMAXPROCS` | manual `GOMAXPROCS` tuning for cgroup CPU limits | automatic — honors cgroup CPU bandwidth on Linux |
| STD | `go vet` `waitgroup` analyzer | misplaced `wg.Add` inside the goroutine | vet flags it |
| STD | `go vet` `hostport` analyzer | `fmt.Sprintf("%s:%d", host, port)` (breaks on IPv6) | `net.JoinHostPort(host, port)` |
| STD | trace flight recorder | always-on expensive tracing for rare events | `runtime/trace.FlightRecorder` ring buffer + `WriteTo` |
| STD | Green Tea GC (experiment) | (opt-in perf) | `GOEXPERIMENT=greenteagc` |

> "The new `WaitGroup.Go` method makes the common pattern of creating and counting goroutines more
> convenient." · `testing/synctest` "has now graduated to general availability." — [go1.25](https://go.dev/doc/go1.25)

---

## Go 1.26

Release notes: https://go.dev/doc/go1.26

| Kind | Feature | Stale pattern it replaces | Modern form |
|---|---|---|---|
| LANG | `new(expr)` with initializer | temp variable just to take its address (`x := v; p := &x`) | `p := new(yearsSince(t))` |
| LANG | self-referential generic constraints | constraints that could not name the type being constrained | `type Adder[A Adder[A]] interface { Add(A) A }` |
| STD | `errors.AsType[T]` | `var t *E; errors.As(err, &t)` out-param dance | `t, ok := errors.AsType[*E](err)` |
| STD | `slog.NewMultiHandler` | hand-written fan-out handler | `slog.NewMultiHandler(h1, h2)` |
| TOOL | `go fix` modernizers + `//go:fix` | applying these rewrites by hand | `go fix ./...` auto-rewrites stale forms |
| RT | Green Tea GC (default) | (transparent perf improvement) | no code change — 10–40% less GC overhead in GC-heavy programs |

> "The new `AsType` function is a generic version of `As`. It is type-safe, faster, and, in most cases,
> easier to use." · "The built-in `new` function ... now allows its operand to be an expression,
> specifying the initial value of the variable." · `go fix` "is now the home of Go's *modernizers* ... a
> dependable, push-button way to update Go code bases to the latest idioms." — [go1.26](https://go.dev/doc/go1.26)

---

## Quick "which version do I need" index

| If you want to use… | Minimum `go` line |
|---|---|
| `min` / `max` / `clear`, `slices`/`maps`/`cmp`, `slog` | `go 1.21` |
| drop the `x := x` loop copy; `for i := range n` | `go 1.22` |
| `for range seq` (range-over-func), `iter`, `slices.Sorted`/`maps.Keys` | `go 1.23` |
| `omitzero`, `tool` directives, `b.Loop`, generic type aliases | `go 1.24` |
| `WaitGroup.Go`, `testing/synctest` | `go 1.25` |
| `errors.AsType[T]`, `new(expr)`, self-referential generics, `go fix` modernizers | `go 1.26` |
