# Common Stale-Go Mistakes (Pre-Modern Patterns to Modernize)
## Contents

- [1. The x := x loop-variable copy (unnecessary since 1.22)](#1-the-x-x-loop-variable-copy-unnecessary-since-122)
- [2. for i := 0; i < b.N; i++ benchmarks (use b.Loop, 1.24)](#2-for-i-0-i-bn-i-benchmarks-use-bloop-124)
- [3. Hand-rolled min/max (builtins since 1.21)](#3-hand-rolled-minmax-builtins-since-121)
- [4. for i := 0; i < n; i++ where range n reads better (1.22)](#4-for-i-0-i-n-i-where-range-n-reads-better-122)
- [5. omitempty on a time.Time (use omitzero, 1.24)](#5-omitempty-on-a-timetime-use-omitzero-124)
- [6. The errors.As out-parameter dance (use errors.AsType\[T\], 1.26)](#6-the-errorsas-out-parameter-dance-use-errorsastypet-126)
- [7. The tools.go blank-import hack (use tool directives, 1.24)](#7-the-toolsgo-blank-import-hack-use-tool-directives-124)
- [8. Manual key-collection-and-sort loops (use maps.Keys + slices.Sorted, 1.23)](#8-manual-key-collection-and-sort-loops-use-mapskeys-slicessorted-123)
- [9. Setting the go directive too low for a feature you use](#9-setting-the-go-directive-too-low-for-a-feature-you-use)
- [10. The &x boxing dance for an optional pointer field (use new(expr), 1.26)](#10-the-x-boxing-dance-for-an-optional-pointer-field-use-newexpr-126)


Anti-patterns in LLM-generated Go that emit **pre-modern** code — written for an older Go than the
module declares. Each shows the STALE pattern, the MODERN form, the `go` directive that gates the
modern form, and a primary-source citation. The policy root (`go-idiomatic-discipline`) says
"idiomatic means *current* idiomatic"; this file is the high-frequency list of where current and
stale diverge. The modern forms were verified to compile and run on Go 1.26.0.

The governing rule (this skill, §2): **check the module's `go` directive, then use the modern form it
unlocks.** Using a feature newer than the directive is a compile error (see #9); using a stale form
when the directive permits the modern one is the failure the rest of this file catches.

---

## 1. The `x := x` loop-variable copy (unnecessary since 1.22)

**The problem:** Inside a `for _, v := range xs` loop the model copies the loop variable (`v := v`)
before a goroutine, closure, or `t.Parallel()` subtest — defending against the pre-1.22 capture bug
where every iteration shared one variable. Since Go 1.22, "each iteration of the loop creates new
variables, to avoid accidental sharing bugs" ([go1.22](https://go.dev/doc/go1.22)). On a `go 1.22+`
module the copy is dead weight that obscures intent. (On a `go 1.21` module it is still required — the
fix is gated on the `go` line, so the real question is the directive, not reflexively copying.)

```go
// STALE (needless on go 1.22+) — the per-iteration copy the language now does for you
for _, tc := range cases {
	tc := tc // <- delete this on go 1.22+
	t.Run(tc.name, func(t *testing.T) {
		t.Parallel()
		check(tc.input)
	})
}

// MODERN (go 1.22+) — the loop variable is already per-iteration
for _, tc := range cases {
	t.Run(tc.name, func(t *testing.T) {
		t.Parallel()
		check(tc.input)
	})
}
```

*Source: [go1.22 — Changes to the language](https://go.dev/doc/go1.22). Version-table: 1.22.*

---

## 2. `for i := 0; i < b.N; i++` benchmarks (use `b.Loop`, 1.24)

**The problem:** The model writes the classic `b.N` benchmark loop. On Go 1.24+, "Benchmarks may now
use the faster and less error-prone `testing.B.Loop` method to perform benchmark iterations like
`for b.Loop() { ... }` in place of the typical loop structures involving `b.N`" — it runs setup once
per `-count` and keeps parameters/results alive, "preventing the compiler from fully optimizing away
the loop body" ([go1.24](https://go.dev/doc/go1.24)). The old form silently measures nothing when the
optimizer deletes a result that is never used.

```go
// STALE — manual b.N loop; setup re-runs, optimizer may delete the body
func BenchmarkParse(b *testing.B) {
	data := makeInput()
	b.ResetTimer()
	for i := 0; i < b.N; i++ {
		_ = parse(data)
	}
}

// MODERN (go 1.24+) — b.Loop keeps results alive and runs setup once
func BenchmarkParse(b *testing.B) {
	data := makeInput()
	for b.Loop() {
		parse(data)
	}
}
```

*Source: [go1.24 — testing.B.Loop](https://go.dev/doc/go1.24). Version-table: 1.24. Owner: go-testing-advanced.*

---

## 3. Hand-rolled `min`/`max` (builtins since 1.21)

**The problem:** The model writes a generic `Max[T]`/`Min[T]` helper (or an `if a > b` ternary dance)
for something the language now provides. Go 1.21 added builtins: "The new functions `min` and `max`
compute the smallest (or largest, for `max`) value of a fixed number of given arguments"
([go1.21](https://go.dev/doc/go1.21)). They work on any ordered type and take any number of arguments.

```go
// STALE — a helper for what the language already has
func maxInt(a, b int) int {
	if a > b {
		return a
	}
	return b
}
hi := maxInt(x, y)

// MODERN (go 1.21+) — the builtin, variadic, any ordered type
hi := max(x, y)        // also: max(a, b, c), min(p, q)
```

*Source: [go1.21 — Changes to the language](https://go.dev/doc/go1.21). Version-table: 1.21. Owner: go-slices-and-maps.*

---

## 4. `for i := 0; i < n; i++` where `range n` reads better (1.22)

**The problem:** The model writes a C-style three-clause loop to run a body `n` times with an index it
only uses as a counter. Go 1.22 added range-over-int: "'For' loops may now range over integers"
([go1.22](https://go.dev/doc/go1.22)). `for i := range n` is the modern form when you need `0..n-1`,
and `for range n` when you need none of the index.

```go
// STALE — three-clause loop for a simple count
for i := 0; i < n; i++ {
	emit(i)
}

// MODERN (go 1.22+) — range over the integer
for i := range n {
	emit(i)
}
// when the index is unused: for range n { tick() }
```

*Source: [go1.22 — Changes to the language](https://go.dev/doc/go1.22). Version-table: 1.22.*

---

## 5. `omitempty` on a `time.Time` (use `omitzero`, 1.24)

**The problem:** The model tags a `time.Time` field `omitempty` expecting a zero time to be dropped.
It never is — `omitempty` only omits empty *JSON* scalars/slices/maps, and a `time.Time` struct is
never "empty." Go 1.24 added `omitzero`: "unlike `omitempty`, `omitzero` omits zero-valued `time.Time`
values, which is a common source of friction"; if the type has an `IsZero() bool` method "that will be
used to determine whether the value is zero" ([go1.24](https://go.dev/doc/go1.24)).

```go
// STALE / BUGGY — a zero time.Time still marshals as "0001-01-01T00:00:00Z"
type Event struct {
	Name string    `json:"name"`
	At   time.Time `json:"at,omitempty"` // does NOT omit a zero time
}

// MODERN (go 1.24+) — omitzero drops the zero time entirely
type Event struct {
	Name string    `json:"name"`
	At   time.Time `json:"at,omitzero"`
}
```

*Source: [go1.24 — omitzero](https://go.dev/doc/go1.24). Version-table: 1.24. Owner: go-json.*

---

## 6. The `errors.As` out-parameter dance (use `errors.AsType[T]`, 1.26)

**The problem:** The model declares a target variable, passes its address to `errors.As`, then checks
the bool and uses the variable — a three-step ritual with an easy-to-get-wrong `&`. Go 1.26 added the
generic form: "The new `AsType` function is a generic version of `As`. It is type-safe, faster, and,
in most cases, easier to use" ([go1.26](https://go.dev/doc/go1.26)). It returns `(E, bool)` directly.

```go
// STALE — declare, take address, check, then use
var nf *NotFoundError
if errors.As(err, &nf) {
	log.Printf("missing key %s", nf.Key)
}

// MODERN (go 1.26+) — one expression, no out-param, type in the call
if nf, ok := errors.AsType[*NotFoundError](err); ok {
	log.Printf("missing key %s", nf.Key)
}
```

*Source: [go1.26 — errors.AsType](https://go.dev/doc/go1.26). Version-table: 1.26. Owner: go-error-handling.*

---

## 7. The `tools.go` blank-import hack (use `tool` directives, 1.24)

**The problem:** On a Go 1.24+ module the model still pins build/test tools with a fake `tools.go` file
full of blank imports and a build tag. Go 1.24's `tool` directives "remove the need for the previous
workaround of adding tools as blank imports to a file conventionally named 'tools.go'"
([go1.24](https://go.dev/doc/go1.24)), and `go tool` runs them.

```go
// STALE (pre-1.24 hack) — a non-building file that exists only to retain the dep
//go:build tools
package tools
import _ "golang.org/x/tools/cmd/stringer"
```

```bash
# MODERN (go 1.24+) — a real directive in go.mod, runnable via go tool
go get -tool golang.org/x/tools/cmd/stringer
go tool stringer -type=Pill
```

*Source: [go1.24 — Tool directives](https://go.dev/doc/go1.24). Version-table: 1.24. Owner: go-modules-and-versioning §7.*

---

## 8. Manual key-collection-and-sort loops (use `maps.Keys` + `slices.Sorted`, 1.23)

**The problem:** The model collects map keys into a slice with an append loop, sorts the slice, then
ranges it — boilerplate the iterator stdlib now expresses in one line. Go 1.23 added iterator
functions: `maps.Keys` "returns an iterator over keys in a map" and `slices.Sorted` "collects values
from an iterator into a new slice, and then sorts the slice" ([go1.23](https://go.dev/doc/go1.23)).

```go
// STALE — collect, sort, range
keys := make([]string, 0, len(m))
for k := range m {
	keys = append(keys, k)
}
sort.Strings(keys)
for _, k := range keys {
	use(k, m[k])
}

// MODERN (go 1.23+) — one expression yields sorted keys
for _, k := range slices.Sorted(maps.Keys(m)) {
	use(k, m[k])
}
```

*Source: [go1.23 — Iterators / slices & maps functions](https://go.dev/doc/go1.23). Version-table: 1.23. Owner: go-slices-and-maps, go-iterators-rangefunc.*

---

## 9. Setting the `go` directive too low for a feature you use

**The problem:** The model writes a range-over-func (or per-iteration-loop-dependent code) but leaves
the `go.mod` at `go 1.21`, then is surprised by a compile error or wrong behavior. "the compiler
rejects use of language features introduced after the version specified by the `go` directive"
([Modules Reference](https://go.dev/ref/mod)). The directive is the gate: a 1.23 feature needs a `go
1.23+` line. Raise it deliberately (it also raises the floor for consumers — see
`go-modules-and-versioning` §4).

```
// STALE / BROKEN — code uses a range-over-func, but the directive forbids it
go 1.21
// => compile error: "range over func requires go1.23 or later"

// MODERN — declare the version the feature needs
go 1.23
```

```bash
# Set it with the tool, not by hand
go mod edit -go=1.23
```

*Source: [Modules Reference — go directive](https://go.dev/ref/mod); [Go Toolchains](https://go.dev/doc/toolchain). Version-table: §1. Owner: go-modules-and-versioning §4.*

---

## 10. The `&x` boxing dance for an optional pointer field (use `new(expr)`, 1.26)

**The problem:** To get a `*int` (or any `*T`) for an optional/serialized field, the model introduces a
temporary variable just to take its address — a two-line dance Go 1.26 collapses. "The built-in `new`
function ... now allows its operand to be an expression, specifying the initial value of the variable"
— "particularly useful when working with serialization packages ... that use a pointer to represent an
optional value" ([go1.26](https://go.dev/doc/go1.26)).

```go
// STALE — temp variable solely to take its address
age := yearsSince(born)
p := Person{Name: name, Age: &age}

// MODERN (go 1.26+) — new with an initializer expression, inline
p := Person{Name: name, Age: new(yearsSince(born))}
```

*Source: [go1.26 — new(expr)](https://go.dev/doc/go1.26). Version-table: 1.26.*
