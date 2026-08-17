# Common Interface Mistakes
## Contents

- [1. Producer-side interface created "for mocking"](#1-producer-side-interface-created-for-mocking)
- [2. An interface mirroring a whole struct's method set](#2-an-interface-mirroring-a-whole-structs-method-set)
- [3. Defining the interface before a second implementation exists](#3-defining-the-interface-before-a-second-implementation-exists)
- [4. Returning an interface instead of a concrete type](#4-returning-an-interface-instead-of-a-concrete-type)
- [5. any / interface{} parameter where a concrete type or behavior fits](#5-any-interface-parameter-where-a-concrete-type-or-behavior-fits)
- [6. Re-listing methods instead of embedding to compose](#6-re-listing-methods-instead-of-embedding-to-compose)
- [7. Inventing an interface where a standard-library one exists](#7-inventing-an-interface-where-a-standard-library-one-exists)
- [8. Returning a concrete MyError type → the typed-nil bug](#8-returning-a-concrete-myerror-type-the-typed-nil-bug)
- [9. A pointer-receiver type used where a value satisfies the interface](#9-a-pointer-receiver-type-used-where-a-value-satisfies-the-interface)
- [10. No compile-time check that an exported type satisfies its interface](#10-no-compile-time-check-that-an-exported-type-satisfies-its-interface)


Anti-patterns in LLM-generated Go interface code, each with wrong/right code and a primary-source citation. Mistakes 1–7 are design errors (over-abstraction and misplacement); mistakes 8–10 are the typed-nil / receiver representation traps. The policy root is `go-idiomatic-discipline`; depth for adjacent topics is routed per item.

---

## 1. Producer-side interface created "for mocking"

**The problem:** Asked to make code "testable," the model exports a `FooInterface` next to `Foo`, in the package that implements it, so tests can mock it. Go places interfaces at the consumer and tests against the real type. "Do not define interfaces on the implementor side of an API 'for mocking'; instead, design the API so that it can be tested using the public API of the real implementation" ([CodeReviewComments](https://go.dev/wiki/CodeReviewComments#interfaces)). "Do not define back doors or export test double implementations of an interface solely for testing" ([Google Decisions](https://google.github.io/styleguide/go/decisions#interfaces)).

```go
// WRONG — producer package exports an interface mirroring its own struct
package store

type StoreInterface interface {
	Get(id string) (*Item, error)
}

func New() StoreInterface { return &store{} }

// RIGHT — producer returns the concrete type; the consumer declares what it uses
package store

type Store struct{ /* ... */ }
func (s *Store) Get(id string) (*Item, error) { /* ... */ }
func New() *Store { return &Store{} }
```

*Source: [CodeReviewComments — Interfaces](https://go.dev/wiki/CodeReviewComments#interfaces); [Google Go Style Guide — Decisions](https://google.github.io/styleguide/go/decisions#interfaces). Depth: `go-idiomatic-discipline` (axis 2).*

---

## 2. An interface mirroring a whole struct's method set

**The problem:** The model emits one big interface listing every method of a struct — a "manager" interface. The wider the interface, the fewer types can satisfy it and the more breaks on change. "The bigger the interface, the weaker the abstraction" ([Go Proverbs](https://go-proverbs.github.io/)). Idiomatic Go interfaces have one or two methods ([Effective Go](https://go.dev/doc/effective_go#interfaces)).

```go
// WRONG — a 6-method "manager" interface; almost nothing satisfies it
type UserManager interface {
	Create(u *User) error
	Update(u *User) error
	Delete(id string) error
	Get(id string) (*User, error)
	List() ([]*User, error)
	Count() (int, error)
}

// RIGHT — each consumer declares only the method it needs
type userGetter interface {
	Get(id string) (*User, error)
}
```

*Source: [Go Proverbs](https://go-proverbs.github.io/) ("The bigger the interface, the weaker the abstraction"); [Effective Go — Interfaces](https://go.dev/doc/effective_go#interfaces). Depth: `go-idiomatic-discipline`.*

---

## 3. Defining the interface before a second implementation exists

**The problem:** The model abstracts speculatively — one struct, one interface, "in case we need to swap it later." Without a real second use, the interface's shape is a guess. "Do not define interfaces before they are used: without a realistic example of usage, it is too difficult to see whether an interface is even necessary, let alone what methods it ought to contain" ([CodeReviewComments](https://go.dev/wiki/CodeReviewComments#interfaces)). "Avoid creating interfaces until a real need exists" ([Google Decisions](https://google.github.io/styleguide/go/decisions#interfaces)).

```go
// WRONG — interface with exactly one implementation and one caller
type Notifier interface{ Notify(msg string) error }
type emailNotifier struct{}
func (e emailNotifier) Notify(msg string) error { /* ... */ }

// RIGHT — use the concrete type until a second implementation actually appears
type EmailNotifier struct{}
func (e EmailNotifier) Notify(msg string) error { /* ... */ }
```

*Source: [CodeReviewComments — Interfaces](https://go.dev/wiki/CodeReviewComments#interfaces); [Google Go Style Guide — Decisions](https://google.github.io/styleguide/go/decisions#interfaces). Depth: `go-idiomatic-discipline`.*

---

## 4. Returning an interface instead of a concrete type

**The problem:** A constructor returns an interface, hiding the concrete type. Callers lose access to other methods, and the package can't add methods without API churn. "Functions should take interfaces as arguments but return concrete types" ([Google Decisions](https://google.github.io/styleguide/go/decisions#interfaces)); returning concrete types means "new methods can be added to implementations without requiring extensive refactoring" ([CodeReviewComments](https://go.dev/wiki/CodeReviewComments#interfaces)).

```go
// WRONG — returns an interface; the concrete type and its other methods are hidden
func NewBuffer() io.ReadWriter { return &buffer{} }

// RIGHT — return the concrete type; callers can still use it as an io.ReadWriter
func NewBuffer() *Buffer { return &Buffer{} }
```

*Source: [Google Go Style Guide — Decisions](https://google.github.io/styleguide/go/decisions#interfaces); [CodeReviewComments — Interfaces](https://go.dev/wiki/CodeReviewComments#interfaces). Depth: `go-zero-values-and-construction`.*

---

## 5. `any` / `interface{}` parameter where a concrete type or behavior fits

**The problem:** The model types a parameter `any` (or `interface{}`), then type-switches inside. It defeats the type system and pushes failure to runtime. "interface{} says nothing" ([Go Proverbs](https://go-proverbs.github.io/)).

```go
// WRONG — `any` accepts everything and guarantees nothing
func PrintLen(v any) {
	switch x := v.(type) {
	case string:
		fmt.Println(len(x))
	case []byte:
		fmt.Println(len(x))
	}
}

// RIGHT — name the behavior; or use a generic constraint for real reuse
func PrintLen(v fmt.Stringer) { fmt.Println(len(v.String())) }
```

*Source: [Go Proverbs](https://go-proverbs.github.io/) ("interface{} says nothing"). Depth: `go-generics` (interface vs type parameter).*

---

## 6. Re-listing methods instead of embedding to compose

**The problem:** The model writes a composite interface by copying method signatures from smaller interfaces, duplicating the source of truth. Go composes interfaces by embedding. "it's easier and more evocative to embed the two interfaces to form the new one" ([Effective Go](https://go.dev/doc/effective_go#embedding)).

```go
// WRONG — re-lists Read and Write; drifts out of sync with io.Reader/io.Writer
type ReadWriter interface {
	Read(p []byte) (n int, err error)
	Write(p []byte) (n int, err error)
}

// RIGHT — embed the standard small interfaces
type ReadWriter interface {
	io.Reader
	io.Writer
}
```

*Source: [Effective Go — Embedding](https://go.dev/doc/effective_go#embedding). Depth: `go-idiomatic-discipline`.*

---

## 7. Inventing an interface where a standard-library one exists

**The problem:** The model defines its own `Writable`/`Stringable` interface for behavior the stdlib already names (`io.Writer`, `fmt.Stringer`). A custom interface can't accept the thousands of types that already satisfy the standard one. Prefer the stdlib interfaces ([Effective Go](https://go.dev/doc/effective_go#interfaces)).

```go
// WRONG — a bespoke interface nothing else implements
type Writable interface{ WriteTo([]byte) error }
func Save(w Writable, b []byte) error { return w.WriteTo(b) }

// RIGHT — accept io.Writer; files, buffers, conns, and strings.Builder all satisfy it
func Save(w io.Writer, b []byte) error {
	_, err := w.Write(b)
	return err
}
```

*Source: [Effective Go — Interfaces](https://go.dev/doc/effective_go#interfaces) (small interfaces named for the method, `io.Writer`). Depth: `go-idiomatic-discipline`.*

---

## 8. Returning a concrete `*MyError` type → the typed-nil bug

**The problem:** A function declares its return as the concrete `*MyError` (or returns a `*MyError` variable from an `error`-typed function). On success the pointer is nil, but the `error` interface that receives it holds `(T=*MyError, V=nil)` and is therefore non-nil. "Such an interface value will therefore be non-`nil` *even when the pointer value `V` inside is* `nil`" ([Go FAQ](https://go.dev/doc/faq#nil_error)). The caller's `if err != nil` fires on the success path.

```go
// WRONG — returns the concrete pointer; (T=*MyError, V=nil) is a non-nil error
func validate(bad bool) error {
	var p *MyError
	if bad {
		p = &MyError{Msg: "bad input"}
	}
	return p // caller's err != nil is ALWAYS true
}

// RIGHT — declare error return, return explicit nil on success
func validate(bad bool) error {
	if bad {
		return &MyError{Msg: "bad input"}
	}
	return nil
}
```

*Source: [Go FAQ — Why is my nil error value not equal to nil?](https://go.dev/doc/faq#nil_error); [The Laws of Reflection](https://go.dev/blog/laws-of-reflection) (interface = (value, type) pair). Depth: `go-error-handling`.*

---

## 9. A pointer-receiver type used where a value satisfies the interface

**The problem:** The model stores a value (not a pointer) of a type whose methods use pointer receivers into an interface, and the build fails — or it stores it in a map and can't call the method. "Methods with pointer receivers can only be called on pointers or addressable values" ([Uber Go Style Guide](https://github.com/uber-go/guide/blob/master/style.md#receivers-and-interfaces)). A pointer-receiver method is in the *pointer's* method set only.

```go
// WRONG — S has pointer-receiver methods; the value does not satisfy F
type S struct{}
func (s *S) f() {}

var i F = S{}   // DOES NOT COMPILE: S has no f in its method set

// RIGHT — use the pointer (or give f a value receiver if it doesn't mutate)
var i F = &S{}
```

*Source: [Uber Go Style Guide — Receivers and Interfaces](https://github.com/uber-go/guide/blob/master/style.md#receivers-and-interfaces); [Effective Go — Pointers vs. Values](https://go.dev/doc/effective_go#pointers_vs_values). Depth: `go-interfaces`.*

---

## 10. No compile-time check that an exported type satisfies its interface

**The problem:** An exported type is meant to implement an interface (e.g. `http.Handler`), but nothing verifies it. A typo in the method signature silently drops the implementation — the wrong path is taken at runtime instead of failing the build. Add the blank-identifier assertion. "To guarantee that the implementation is correct, a global declaration using the blank identifier can be used" ([Effective Go](https://go.dev/doc/effective_go#interface_checks)); it "will fail to compile if `*Handler` ever stops matching" ([Uber Go Style Guide](https://github.com/uber-go/guide/blob/master/style.md#verify-interface-compliance)).

```go
// WRONG — a signature typo (ServeHTTPS) compiles, but *Handler no longer implements http.Handler
type Handler struct{}
func (h *Handler) ServeHTTPS(w http.ResponseWriter, r *http.Request) {}

// RIGHT — the assertion catches the mistake at compile time
type Handler struct{}

var _ http.Handler = (*Handler)(nil)

func (h *Handler) ServeHTTP(w http.ResponseWriter, r *http.Request) {}
```

*Source: [Effective Go — Interface checks](https://go.dev/doc/effective_go#interface_checks); [Uber Go Style Guide — Verify Interface Compliance](https://github.com/uber-go/guide/blob/master/style.md#verify-interface-compliance). Depth: `go-interfaces`.*
