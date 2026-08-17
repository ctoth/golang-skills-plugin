# Common Construction and Enum Mistakes
## Contents

- [1. A constructor that only zeroes fields](#1-a-constructor-that-only-zeroes-fields)
- [2. Positional composite literal that breaks when a field is added](#2-positional-composite-literal-that-breaks-when-a-field-is-added)
- [3. Mutable package-level global for state](#3-mutable-package-level-global-for-state)
- [4. Functional options for a one- or two-field type](#4-functional-options-for-a-one--or-two-field-type)
- [5. Wrong allocator: make for a struct, new for a slice](#5-wrong-allocator-make-for-a-struct-new-for-a-slice)
- [6. Writing to a nil map field because the zero value wasn't made useful](#6-writing-to-a-nil-map-field-because-the-zero-value-wasnt-made-useful)
- [7. Enum starting at zero, making the zero value a silent member](#7-enum-starting-at-zero-making-the-zero-value-a-silent-member)
- [8. An iota enum with no String() method](#8-an-iota-enum-with-no-string-method)
- [9. Untyped constants used as a pseudo-enum](#9-untyped-constants-used-as-a-pseudo-enum)
- [10. Assuming a switch over an enum is exhaustive](#10-assuming-a-switch-over-an-enum-is-exhaustive)


Anti-patterns in LLM-generated Go around how a value comes into existence, each with wrong/right code and a primary-source citation. Mistakes 1–6 are zero-value and construction errors; mistakes 7–10 are typed-constant / enum errors. The policy root is `go-idiomatic-discipline`; depth for adjacent topics is routed per item.

---

## 1. A constructor that only zeroes fields

**The problem:** Asked to "add a constructor," the model writes a `New` that does nothing but `return &T{}`. It adds an import, a call, and a name to maintain, for a value the caller could have written with `&T{}`, `new(T)`, or `var t T`. Go designs types so the zero value is usable. "the zero value of each type can be used without further initialization" ([Effective Go](https://go.dev/doc/effective_go#data)); "Make the zero value useful" ([Go Proverbs](https://go-proverbs.github.io/)).

```go
// WRONG — New does nothing the zero value can't.
func NewBuffer() *Buffer { return &Buffer{} }
buf := NewBuffer()

// RIGHT — no constructor; the zero value is ready.
var buf Buffer // or &Buffer{} / new(Buffer)
```

A constructor is warranted only when it enforces an invariant, validates input, or wires a required dependency.

*Source: [Effective Go — Data](https://go.dev/doc/effective_go#data); [Go Proverbs](https://go-proverbs.github.io/). Depth: `go-idiomatic-discipline` (axis 2).*

---

## 2. Positional composite literal that breaks when a field is added

**The problem:** The model initializes a struct by position. The day a field is reordered or inserted, every value silently shifts to the wrong field — and across packages it may not even compile. Keyed literals are reorder- and addition-proof: with labels "the initializers can appear in any order, with the missing ones left as their respective zero values" ([Effective Go](https://go.dev/doc/effective_go#composite_literals)).

```go
// WRONG — positional; inserting a field misassigns every value after it.
r := csv.Reader{',', '#', 4, false, false, false, false}

// RIGHT — keyed; names the fields it sets, leaves the rest at zero.
r := csv.Reader{Comma: ',', Comment: '#', FieldsPerRecord: 4}
```

"Struct literals must specify field names for types defined outside the current package" ([Google Decisions](https://google.github.io/styleguide/go/decisions#literal-field-names)). `go vet`'s `composites` check catches this for imported types.

*Source: [Effective Go — Composite literals](https://go.dev/doc/effective_go#composite_literals); [Google Decisions — Field names](https://google.github.io/styleguide/go/decisions#literal-field-names). Depth: `go-tooling-and-static-analysis` (vet composites).*

---

## 3. Mutable package-level global for state

**The problem:** The model stores configuration or a dependency in a package variable and mutates it. Tests can't isolate it, two callers stomp on each other, and behavior depends on init order. "Avoid mutating global variables, instead opting for dependency injection" ([Uber Go Style Guide](https://github.com/uber-go/guide/blob/master/style.md#avoid-mutable-globals)).

```go
// WRONG — global state every test and caller fights over.
var timeNow = time.Now

func sign(msg string) string { return signWithTime(msg, timeNow()) }

// RIGHT — inject it as a struct field.
type signer struct{ now func() time.Time }

func newSigner() *signer { return &signer{now: time.Now} }
func (s *signer) Sign(msg string) string { return signWithTime(msg, s.now()) }
```

The Google guide permits exported globals only "under the strictest of scrutiny," preferring "explicit function arguments or struct field assignment" ([Google Decisions](https://google.github.io/styleguide/go/decisions#global-variables)).

*Source: [Uber Go Style Guide — Avoid Mutable Globals](https://github.com/uber-go/guide/blob/master/style.md#avoid-mutable-globals); [Google Decisions — Global variables](https://google.github.io/styleguide/go/decisions#global-variables). Depth: `go-idiomatic-discipline` (axis 1).*

---

## 4. Functional options for a one- or two-field type

**The problem:** Having heard "functional options are idiomatic," the model wraps a trivial type in `WithX` constructors. For a type with one or two fields, it is pure ceremony — three helper functions and an `Option` type where a keyed literal would do. The pattern is for APIs with *many optional* params you expect to grow: use it "especially if you already have three or more arguments" ([Uber Go Style Guide](https://github.com/uber-go/guide/blob/master/style.md#functional-options)).

```go
// WRONG — options machinery around a single field.
type Logger struct{ level int }
type Option func(*Logger)
func WithLevel(l int) Option { return func(o *Logger) { o.level = l } }
func New(opts ...Option) *Logger { /* loop */ }

// RIGHT — a keyed literal says everything.
l := &Logger{level: 2}
```

*Source: [Uber Go Style Guide — Functional Options](https://github.com/uber-go/guide/blob/master/style.md#functional-options). Depth: `go-idiomatic-discipline` (axis 2 — over-abstraction).*

---

## 5. Wrong allocator: `make` for a struct, `new` for a slice

**The problem:** The model confuses the three allocators. `make` is "for slices, maps, and channels only" and returns an initialized value, not a pointer; `new`/`&T{}` give a zeroed value of any type. A `new([]int)` returns "a pointer to a `nil` slice value" — useless for appending. "Remember that `make` applies only to maps, slices and channels and does not return a pointer" ([Effective Go](https://go.dev/doc/effective_go#allocation_make)).

```go
// WRONG — new gives a *[]int pointing at a nil slice; make can't build a struct.
s := new([]int)          // *[]int → nil slice; *s = append(*s, 1) is awkward
t := make(File)          // compile error: File is not slice/map/chan

// RIGHT — make for the reference types; new/&T{} for everything else.
s := make([]int, 0, 8)   // ready to append
t := new(File)           // or &File{}
```

*Source: [Effective Go — Allocation with make](https://go.dev/doc/effective_go#allocation_make) and [with new](https://go.dev/doc/effective_go#allocation_new). Depth: `go-slices-and-maps`.*

---

## 6. Writing to a nil map field because the zero value wasn't made useful

**The problem:** A struct has a `map` field, the model declares the struct without initializing the map, and the first write panics with "assignment to entry in nil map." A reachable nil map means the zero value is *not* useful — either initialize lazily on first write or in the warranted constructor.

```go
// WRONG — the zero Registry has a nil map; Add panics on first call.
type Registry struct{ items map[string]int }

func (r *Registry) Add(k string) { r.items[k]++ } // panic: nil map

// RIGHT — make the zero value useful with a lazy init (reads of a nil map are fine).
func (r *Registry) Add(k string) {
	if r.items == nil {
		r.items = make(map[string]int)
	}
	r.items[k]++
}
```

*Source: [Effective Go — Maps](https://go.dev/doc/effective_go#maps); [Go Proverbs](https://go-proverbs.github.io/) ("Make the zero value useful"). Depth: `go-slices-and-maps` (nil-map write panic).*

---

## 7. Enum starting at zero, making the zero value a silent member

**The problem:** The model writes `const ( Add = iota; ... )`, so `Add` is `0`. Now any unset `Operation` — a zero struct field, a `var op Operation`, a failed decode — is silently `Add`, indistinguishable from a deliberate choice. "Since variables have a 0 default value, you should usually start your enums on a non-zero value" ([Uber Go Style Guide](https://github.com/uber-go/guide/blob/master/style.md#start-enums-at-one)).

```go
// WRONG — a zero-valued Operation is silently "Add".
const ( Add Operation = iota; Subtract; Multiply )

// RIGHT — start at one, or reserve zero as an explicit Unknown sentinel.
const ( Add Operation = iota + 1; Subtract; Multiply )
// or:
const ( UnknownOp Operation = iota; Add; Subtract; Multiply )
```

The exception: start at zero when "the zero value case is the desirable default behavior" ([Uber Go Style Guide](https://github.com/uber-go/guide/blob/master/style.md#start-enums-at-one)).

*Source: [Uber Go Style Guide — Start Enums at One](https://github.com/uber-go/guide/blob/master/style.md#start-enums-at-one). Depth: `go-zero-values-and-construction`.*

---

## 8. An `iota` enum with no `String()` method

**The problem:** The enum prints as a raw integer in logs and errors (`status 3`), forcing the reader to count the `const` block. Implement `String()` so it satisfies `fmt.Stringer`, and prefer generating it. `stringer` is "a tool to automate the creation of methods that satisfy the `fmt.Stringer` interface" ([stringer](https://pkg.go.dev/golang.org/x/tools/cmd/stringer)).

```go
// WRONG — Weekday(3) prints as "3"; no String().
type Weekday int
const ( Sunday Weekday = iota + 1; Monday; Tuesday )

// RIGHT — generate the String() method, kept in sync with the constants.
//go:generate stringer -type=Weekday
type Weekday int
const ( Sunday Weekday = iota + 1; Monday; Tuesday )
```

For wire/JSON stability, add `MarshalText`/`UnmarshalText` so the name is the stored form.

*Source: [stringer](https://pkg.go.dev/golang.org/x/tools/cmd/stringer); [Effective Go — Constants](https://go.dev/doc/effective_go#constants). Depth: `go-tooling-and-static-analysis` (go:generate); `go-json` (marshaling).*

---

## 9. Untyped constants used as a pseudo-enum

**The problem:** The model uses bare `string` or `int` constants where a typed enum belongs. Any string flows in, the compiler checks nothing, and typos become runtime bugs. A *named type* lets the compiler reject the wrong value.

```go
// WRONG — untyped string consts; any string is accepted at call sites.
const ( StatusActive = "active"; StatusClosed = "closed" )
func setStatus(s string) { /* "activ" compiles fine */ }

// RIGHT — a typed enum the compiler can police.
type Status int
const ( StatusActive Status = iota + 1; StatusClosed )
func setStatus(s Status) { /* only a Status compiles */ }
```

*Source: [Effective Go — Constants](https://go.dev/doc/effective_go#constants); [Go Spec — Iota](https://go.dev/ref/spec#Iota). Depth: `go-zero-values-and-construction`.*

---

## 10. Assuming a `switch` over an enum is exhaustive

**The problem:** The model writes a `switch` covering today's enum members and assumes adding a member later will flag it. Go performs **no** exhaustiveness check — the stale `switch` compiles silently and the new case falls through. There is no language fix; use the `exhaustive` linter, and keep an honest `default`.

```go
// WRONG — silently incomplete when a new Weekday is added; no compiler help.
func isWeekend(d Weekday) bool {
	switch d {
	case Saturday, Sunday:
		return true
	}
	return false // every other (and future) value silently lands here
}

// RIGHT — a default that surfaces the unexpected value, plus the exhaustive linter in CI.
func label(d Weekday) (string, error) {
	switch d {
	case Saturday, Sunday:
		return "weekend", nil
	case Monday, Tuesday, Wednesday, Thursday, Friday:
		return "weekday", nil
	default:
		return "", fmt.Errorf("unknown weekday: %d", int(d))
	}
}
```

*Source: [Go Spec — Iota](https://go.dev/ref/spec#Iota) (typed constants; no exhaustiveness in the language). Depth: `go-tooling-and-static-analysis` (the `exhaustive` linter).*
