# Common Idiomatic-Go Mistakes
## Contents

- [1. Discarding an error with ](#1-discarding-an-error-with)
- [2. panic for an ordinary, recoverable failure](#2-panic-for-an-ordinary-recoverable-failure)
- [3. Deep nesting instead of line-of-sight early return](#3-deep-nesting-instead-of-line-of-sight-early-return)
- [4. Get-prefixed getters and getter/setter classes](#4-get-prefixed-getters-and-gettersetter-classes)
- [5. Mutable package-level globals as configuration](#5-mutable-package-level-globals-as-configuration)
- [6. An interface for every struct, defined on the producer side (axis 2)](#6-an-interface-for-every-struct-defined-on-the-producer-side-axis-2)
- [7. Premature generics where an interface or concrete type fits (axis 2)](#7-premature-generics-where-an-interface-or-concrete-type-fits-axis-2)
- [8. A constructor that only zeroes (axis 2)](#8-a-constructor-that-only-zeroes-axis-2)
- [9. Framework scaffolding for a small program (axis 2)](#9-framework-scaffolding-for-a-small-program-axis-2)


Anti-patterns in LLM-generated Go, each with wrong/right code and a primary-source citation. Mistakes 1–5 are axis-1 (too sloppy — fighting Go). Mistakes 6–9 are axis-2 (too clever — over-abstracted). Each rule is stated by the policy root; the owning skill (named per item) holds the depth.

---

## 1. Discarding an error with `_`

**The problem:** A function returns an error and the model throws it away with `_` (or ignores the second return value entirely) to keep the code linear. The error was the only signal that the operation failed; discarding it turns a real failure into silent, corrupt success. "Do not discard errors using `_` variables. If a function returns an error, check it to make sure the function succeeded. Handle the error, return it, or, in truly exceptional situations, panic" ([CodeReviewComments](https://go.dev/wiki/CodeReviewComments#handle-errors)).

```go
// WRONG — a write failure is invisible; the caller believes the data was saved
_ = os.WriteFile(path, data, 0o644)

// RIGHT — check, add context, return
if err := os.WriteFile(path, data, 0o644); err != nil {
	return fmt.Errorf("writing %s: %w", path, err)
}
```

*Source: [Go Proverbs](https://go-proverbs.github.io/) ("Errors are values"); [CodeReviewComments — Handle Errors](https://go.dev/wiki/CodeReviewComments#handle-errors). Depth: `go-error-handling`.*

---

## 2. `panic` for an ordinary, recoverable failure

**The problem:** Coming from exception languages, the model `panic`s on a failure the caller could reasonably handle (bad input, a missing file, a failed lookup). In Go, `panic` is for programmer bugs, not control flow. "Don't use panic for normal error handling. Use error and multiple return values" ([CodeReviewComments](https://go.dev/wiki/CodeReviewComments#dont-panic)).

```go
// WRONG — a malformed user-supplied port crashes the whole process
func parsePort(s string) int {
	n, err := strconv.Atoi(s)
	if err != nil {
		panic(err)
	}
	return n
}

// RIGHT — return the error; let the caller decide
func parsePort(s string) (int, error) {
	n, err := strconv.Atoi(s)
	if err != nil {
		return 0, fmt.Errorf("invalid port %q: %w", s, err)
	}
	return n, nil
}
```

*Source: [CodeReviewComments — Don't Panic](https://go.dev/wiki/CodeReviewComments#dont-panic); [Go Proverbs](https://go-proverbs.github.io/) ("Don't panic"). Depth: `go-defer-panic-recover`.*

---

## 3. Deep nesting instead of line-of-sight early return

**The problem:** The model nests the happy path inside `if err == nil { ... }` blocks, pushing the real logic to the right and burying it under error branches. Go's convention is the reverse: "keep the normal code path at a minimal indentation, and indent the error handling, dealing with it first" ([CodeReviewComments](https://go.dev/wiki/CodeReviewComments#indent-error-flow)).

```go
// WRONG — happy path drifts rightward, hard to scan
func load(path string) (*Doc, error) {
	f, err := os.Open(path)
	if err == nil {
		defer f.Close()
		d, err := parse(f)
		if err == nil {
			return d, nil
		}
		return nil, err
	}
	return nil, err
}

// RIGHT — handle the error first, return, keep the happy path flat
func load(path string) (*Doc, error) {
	f, err := os.Open(path)
	if err != nil {
		return nil, fmt.Errorf("opening %s: %w", path, err)
	}
	defer f.Close()
	d, err := parse(f)
	if err != nil {
		return nil, fmt.Errorf("parsing %s: %w", path, err)
	}
	return d, nil
}
```

*Source: [CodeReviewComments — Indent Error Flow](https://go.dev/wiki/CodeReviewComments#indent-error-flow). Depth: `go-naming-and-style`.*

---

## 4. `Get`-prefixed getters and getter/setter classes

**The problem:** The model ports Java/C# bean conventions — `GetX`/`SetX` pairs around plain fields. Go drops the `Get`: "it's neither idiomatic nor necessary to put `Get` into the getter's name. If you have a field called `owner` ... the getter method should be called `Owner` ... not `GetOwner`" ([Effective Go](https://go.dev/doc/effective_go)). And most fields need no accessors at all.

```go
// WRONG — Java beans in Go
type User struct{ name string }

func (u *User) GetName() string  { return u.name }
func (u *User) SetName(n string) { u.name = n }

// RIGHT — exported field if it's just data; or a Get-less getter if access must be mediated
type User struct{ Name string }
// ...or, when a read needs to stay a method:
func (u *User) Name() string { return u.name }
```

*Source: [Effective Go — Getters](https://go.dev/doc/effective_go); [Google Go Style Guide — Getters](https://google.github.io/styleguide/go/decisions#getters) ("use `Counts` over `GetCounts`"). Depth: `go-naming-and-style`.*

---

## 5. Mutable package-level globals as configuration

**The problem:** The model stores config or shared state in exported package variables, mutated at runtime. This couples every caller through hidden state, defeats tests, and invites data races. "prefer explicit function arguments or struct field assignment or much less frequently and under the strictest of scrutiny exported global variables" ([Google Go Style Guide](https://google.github.io/styleguide/go/decisions#global-variables)).

```go
// WRONG — global mutable state; tests and concurrent callers fight over it
var Timeout = 30 * time.Second

func Fetch(url string) (*Response, error) {
	// reads the package global
}

// RIGHT — carry config on a value the caller constructs
type Client struct {
	Timeout time.Duration
}

func (c *Client) Fetch(url string) (*Response, error) {
	// reads c.Timeout
}
```

*Source: [Google Go Style Guide — Global Variables](https://google.github.io/styleguide/go/decisions#global-variables). Depth: `go-zero-values-and-construction`.*

---

## 6. An interface for every struct, defined on the producer side (axis 2)

**The problem:** Asked to make code "testable" or "robust," the model emits a `FooInterface` mirroring `Foo`'s whole method set, in the package that implements it, "for mocking." Go places interfaces at the consumer and keeps them small. "Go interfaces generally belong in the package that uses values of the interface type, not the package that implements those values"; "Do not define interfaces on the implementor side of an API 'for mocking'"; "Do not define interfaces before they are used" ([CodeReviewComments](https://go.dev/wiki/CodeReviewComments#interfaces)). "The bigger the interface, the weaker the abstraction" ([Go Proverbs](https://go-proverbs.github.io/)).

```go
// WRONG — producer-side interface mirroring the whole struct, one implementation
type StoreInterface interface {
	Get(id string) (*Item, error)
	Put(i *Item) error
	Delete(id string) error
	List() ([]*Item, error)
}

type Store struct{ /* ... */ }

// RIGHT — return the concrete type; let each consumer declare the small interface it needs
type Store struct{ /* ... */ }

func (s *Store) Get(id string) (*Item, error) { /* ... */ }

// in the consumer's package, the only method it actually uses:
type itemGetter interface {
	Get(id string) (*Item, error)
}
```

*Source: [CodeReviewComments — Interfaces](https://go.dev/wiki/CodeReviewComments#interfaces); [Go Proverbs](https://go-proverbs.github.io/). Depth: `go-interfaces`.*

---

## 7. Premature generics where an interface or concrete type fits (axis 2)

**The problem:** The model parameterizes a function over a type that has exactly one caller, or where a method call is all that's needed — adding type-parameter machinery for no reuse. "If all you need to do with a value of some type is call a method on that value, use an interface type, not a type parameter"; "You should avoid type parameters until you notice that you are about to write the exact same code multiple times" ([When To Use Generics](https://go.dev/blog/when-generics)).

```go
// WRONG — a type parameter that only ever calls a method: an interface is simpler
func WriteAll[W io.Writer](w W, chunks [][]byte) error {
	for _, c := range chunks {
		if _, err := w.Write(c); err != nil {
			return err
		}
	}
	return nil
}

// RIGHT — accept the interface directly
func WriteAll(w io.Writer, chunks [][]byte) error {
	for _, c := range chunks {
		if _, err := w.Write(c); err != nil {
			return err
		}
	}
	return nil
}
```

*Source: [When To Use Generics](https://go.dev/blog/when-generics). Depth: `go-generics`.*

---

## 8. A constructor that only zeroes (axis 2)

**The problem:** The model writes `NewT()` that just returns `&T{}`, adding ceremony where Go's zero value already works. "Make the zero value useful" ([Go Proverbs](https://go-proverbs.github.io/)) — `bytes.Buffer`, `sync.Mutex`, and `strings.Builder` are all usable at their zero value with no constructor.

```go
// WRONG — a constructor that adds nothing over the zero value
type Counter struct{ n int }

func NewCounter() *Counter { return &Counter{} }

// RIGHT — the zero value is ready to use
type Counter struct{ n int }

func (c *Counter) Inc() { c.n++ }

// var c Counter   // usable immediately, no constructor
```

*Source: [Go Proverbs](https://go-proverbs.github.io/) ("Make the zero value useful"). Depth: `go-zero-values-and-construction`.*

---

## 9. Framework scaffolding for a small program (axis 2)

**The problem:** Asked for a small tool, the model generates a deep `pkg/`/`internal/`/`api/`/`service/` tree, `util` and `common` grab-bag packages, and a dependency-injection container — for a program that is a few hundred lines. "A little copying is better than a little dependency" ([Go Proverbs](https://go-proverbs.github.io/)); flat is fine for small modules, and `main` should stay thin.

```
WRONG — cargo-culted layout around a 200-line CLI:
  cmd/app/main.go
  internal/service/...
  internal/repository/...
  pkg/util/util.go        // grab-bag
  pkg/common/common.go    // grab-bag
  internal/container/di.go

RIGHT — flat, named for what it provides:
  main.go
  parse.go
  report.go
  go.mod
```

*Source: [Go Proverbs](https://go-proverbs.github.io/) ("A little copying is better than a little dependency"); [Effective Go — package names](https://go.dev/doc/effective_go). Depth: `go-project-layout`.*
