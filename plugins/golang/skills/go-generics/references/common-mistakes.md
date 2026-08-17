# Common Generics Mistakes
## Contents

- [1. Type parameter where an interface suffices (only a method is called)](#1-type-parameter-where-an-interface-suffices-only-a-method-is-called)
- [2. A generic with a single concrete caller](#2-a-generic-with-a-single-concrete-caller)
- [3. Reinventing slices.Contains / slices.Sort / maps.Keys](#3-reinventing-slicescontains-slicessort-mapskeys)
- [4. Constraint any when the body needs comparable or cmp.Ordered](#4-constraint-any-when-the-body-needs-comparable-or-cmpordered)
- [5. interface{} / any plus type switch where a type parameter keeps the type](#5-interface-any-plus-type-switch-where-a-type-parameter-keeps-the-type)
- [6. Over-constrained / too-clever multi-parameter generic](#6-over-constrained-too-clever-multi-parameter-generic)
- [7. Using == on a non-comparable type parameter](#7-using-on-a-non-comparable-type-parameter)
- [8. Forgetting ~ so named types don't satisfy the constraint](#8-forgetting-so-named-types-dont-satisfy-the-constraint)
- [9. Spelling out type arguments the compiler can infer](#9-spelling-out-type-arguments-the-compiler-can-infer)
- [10. Returning an interface element instead of a type parameter (losing the type)](#10-returning-an-interface-element-instead-of-a-type-parameter-losing-the-type)


Anti-patterns in LLM-generated Go generics code, each with wrong/right code and a primary-source citation. The recurring theme is reaching for a type parameter where a concrete type, an interface, or a standard-library function reads better. The policy root is `go-idiomatic-discipline` (premature generics = axis 2, over-abstraction); the generic-vs-interface boundary is shared with `go-interfaces`.

---

## 1. Type parameter where an interface suffices (only a method is called)

**The problem:** The body does nothing but call a method on the value, yet the model writes a type parameter "for generality." When all you do is call a method, an interface is simpler, reads better, and runs the same. "If all you need to do with a value of some type is call a method on that value, use an interface type, not a type parameter" ([When To Use Generics](https://go.dev/blog/when-generics)). And the explicit prohibition: "do not replace interface types with type parameters."

```go
// WRONG — type parameter, but the only operation is v.String()
func join[T fmt.Stringer](vs []T) string {
	parts := make([]string, len(vs))
	for i, v := range vs {
		parts[i] = v.String()
	}
	return strings.Join(parts, ",")
}

// RIGHT — an interface element says exactly this
func join(vs []fmt.Stringer) string {
	parts := make([]string, len(vs))
	for i, v := range vs {
		parts[i] = v.String()
	}
	return strings.Join(parts, ",")
}
```

*Source: [When To Use Generics](https://go.dev/blog/when-generics) ("use an interface type, not a type parameter"; "do not replace interface types with type parameters"). Depth: `go-interfaces`.*

---

## 2. A generic with a single concrete caller

**The problem:** The model parameterizes a function that has exactly one call site and one type. The type parameter buys nothing and costs a harder-to-read signature. "Avoid type parameters until you notice that you are about to write the exact same code multiple times" ([When To Use Generics](https://go.dev/blog/when-generics)). "Start by writing functions. It's easy to add type parameters later when it's clear that they will be useful."

```go
// WRONG — generic with one caller, one type
func sumField[T any](items []T, f func(T) int) int {
	total := 0
	for _, it := range items {
		total += f(it)
	}
	return total
}
func totalPrice(orders []Order) int { return sumField(orders, func(o Order) int { return o.Price }) }

// RIGHT — write the concrete function until a second element type needs the identical code
func totalPrice(orders []Order) int {
	total := 0
	for _, o := range orders {
		total += o.Price
	}
	return total
}
```

*Source: [When To Use Generics](https://go.dev/blog/when-generics) ("avoid type parameters until ... the exact same code multiple times"). Depth: `go-idiomatic-discipline` (axis 2).*

---

## 3. Reinventing `slices.Contains` / `slices.Sort` / `maps.Keys`

**The problem:** The model writes its own generic `Contains`, `IndexOf`, `Map`, or sort helper that the standard library already ships (Go 1.21+). Hand-rolled copies drift, go untested, and get duplicated across packages. Prefer the stdlib: `slices.Contains` is `func Contains[S ~[]E, E comparable](s S, v E) bool` ([slices](https://pkg.go.dev/slices)).

```go
// WRONG — reinventing a tested standard-library function
func contains[T comparable](s []T, v T) bool {
	for _, x := range s {
		if x == v {
			return true
		}
	}
	return false
}

// RIGHT — use the standard library
import "slices"

found := slices.Contains(s, v)
slices.Sort(xs) // func Sort[S ~[]E, E cmp.Ordered](x S)
```

*Source: [slices package](https://pkg.go.dev/slices); [maps package](https://pkg.go.dev/maps); [cmp package](https://pkg.go.dev/cmp). Depth: `go-slices-and-maps`.*

---

## 4. Constraint `any` when the body needs `comparable` or `cmp.Ordered`

**The problem:** The model declares `[T any]` and then uses `==` or `<` in the body — which does not compile, because `any` permits no such operation. The fix is the narrowest constraint that admits the operation: `comparable` for `==`/map keys, `cmp.Ordered` for `<`. `comparable` "denotes the set of all non-interface types that are strictly comparable" ([Spec — Type constraints](https://go.dev/ref/spec#Type_constraints)); `cmp.Ordered` "permits any ordered type: any type that supports the operators `< <= >= >`" ([cmp](https://pkg.go.dev/cmp)).

```go
// WRONG — `any` does not allow == ; this fails to compile
func index[T any](s []T, v T) int {
	for i, x := range s {
		if x == v { // invalid operation: x == v (incomparable types in type set)
			return i
		}
	}
	return -1
}

// RIGHT — require comparable for ==
func index[T comparable](s []T, v T) int {
	for i, x := range s {
		if x == v {
			return i
		}
	}
	return -1
}
```

*Source: [Spec — Type constraints](https://go.dev/ref/spec#Type_constraints) (`comparable`); [cmp](https://pkg.go.dev/cmp) (`Ordered`). Depth: `go-generics`.*

---

## 5. `interface{}` / `any` plus type switch where a type parameter keeps the type

**The problem:** The model writes `func(v any)` and type-switches inside, losing the static type and the compiler's help — the failure mode `interface{} says nothing` ([Go Proverbs](https://go-proverbs.github.io/)). When the code is genuinely identical across types, a type parameter keeps the type information and is "fully type checked at build time" ([When To Use Generics](https://go.dev/blog/when-generics)), and the return type is concrete instead of `any`.

```go
// WRONG — `any` in and out; the caller must assert the result back to a type
func first(s []any) any { return s[0] }
u := first(users).(User) // runtime assertion, no compiler check

// RIGHT — a type parameter preserves the element type end to end
func first[T any](s []T) T { return s[0] }
u := first(users) // u is User, checked at compile time
```

*Source: [Go Proverbs](https://go-proverbs.github.io/) ("interface{} says nothing"); [When To Use Generics](https://go.dev/blog/when-generics) ("fully type checked at build time"). Depth: `go-interfaces`.*

---

## 6. Over-constrained / too-clever multi-parameter generic

**The problem:** Asked to "make it generic," the model produces a signature with three type parameters and a bespoke constraint where one type parameter, or none, would do. Each extra type parameter is something the next reader must resolve. The Handbook guidance against this is general Go restraint: "Clear is better than clever" ([Go Proverbs](https://go-proverbs.github.io/)). Push the parameter count down to what the body actually distinguishes.

```go
// WRONG — three type parameters; K and the func obscure a simple map-over-slice
func transform[S ~[]E, E any, R any](s S, f func(E) R) []R {
	out := make([]R, len(s))
	for i, v := range s {
		out[i] = f(v)
	}
	return out
}
// ...but every caller uses []string -> []int, a single concrete function.

// RIGHT — if there is genuine reuse across element types, two parameters is the
// natural shape (element in, result out); if there is not, write it concrete.
func mapInts(s []string, f func(string) int) []int {
	out := make([]int, len(s))
	for i, v := range s {
		out[i] = f(v)
	}
	return out
}
```

*Source: [Go Proverbs](https://go-proverbs.github.io/) ("Clear is better than clever"); [When To Use Generics](https://go.dev/blog/when-generics) ("write code, not ... types"). Depth: `go-idiomatic-discipline`.*

---

## 7. Using `==` on a non-comparable type parameter

**The problem:** The model constrains with `comparable` (or assumes comparability) but instantiates with a type that panics on `==`, or tries `==` on a slice/func element. Slices, maps, and funcs are not strictly comparable: `[]byte` "does not implement comparable" ([Spec — Type constraints](https://go.dev/ref/spec#Type_constraints)). Use `slices.Equal` / a custom equality func for element types that can't use `==`.

```go
// WRONG — comparable rejects []byte; and even via reflection, == on slices panics
type Record struct{ Tags []string }
func dedupe[T comparable](xs []T) []T { /* ... uses a map[T]struct{} ... */ }
dedupe([]Record{...}) // Record contains a slice field -> not comparable, won't compile

// RIGHT — pass an equality function for non-comparable elements
func dedupeFunc[T any](xs []T, eq func(a, b T) bool) []T {
	var out []T
	for _, x := range xs {
		if !slices.ContainsFunc(out, func(y T) bool { return eq(x, y) }) {
			out = append(out, x)
		}
	}
	return out
}
```

*Source: [Spec — Type constraints](https://go.dev/ref/spec#Type_constraints) (slices/maps/funcs are not strictly comparable); [slices.ContainsFunc](https://pkg.go.dev/slices#ContainsFunc). Depth: `go-slices-and-maps`.*

---

## 8. Forgetting `~` so named types don't satisfy the constraint

**The problem:** The model writes a constraint with bare type terms (`int | float64`) instead of approximation terms (`~int | ~float64`). A named type like `type Celsius float64` then fails to satisfy it, because its *underlying* type is `float64` but it is not literally `float64`. "The expression `~string` means the set of all types whose underlying type is `string`" ([Intro Generics](https://go.dev/blog/intro-generics)); without `~`, only the exact predeclared type qualifies.

```go
// WRONG — bare terms; a named type built on these does NOT satisfy the constraint
type Number interface{ int | float64 }
type Celsius float64
func Sum[T Number](xs []T) T { /* ... */ }
_ = Sum([]Celsius{1, 2}) // Celsius does not satisfy Number (missing in type set)

// RIGHT — ~ admits any type whose underlying type is in the set
type Number interface{ ~int | ~float64 }
_ = Sum([]Celsius{1, 2}) // ok: underlying type of Celsius is float64
```

The standard library follows this: `cmp.Ordered` is built entirely from `~` terms ([cmp](https://pkg.go.dev/cmp)), so it accepts named types automatically. Prefer `cmp.Ordered` over a hand-rolled numeric union when you need ordering.

*Source: [Intro Generics](https://go.dev/blog/intro-generics) (`~T` = underlying type); [Spec — Type constraints](https://go.dev/ref/spec#Type_constraints) (the underlying type of `T` must be itself); [cmp](https://pkg.go.dev/cmp) (`Ordered` uses `~`). Depth: `go-generics`.*

---

## 9. Spelling out type arguments the compiler can infer

**The problem:** The model writes `slices.Sort[int](xs)` or `Max[float64](a, b)` when the argument types already determine the instantiation. Explicit type arguments here are noise. "In many cases the compiler can infer the type argument for `T` from the ordinary arguments," and then "calling generic functions looks no different than calling ordinary functions" ([Intro Generics](https://go.dev/blog/intro-generics)).

```go
// WRONG — redundant explicit type arguments
slices.Sort[int](xs)
m := Max[float64](2.5, 1.5)

// RIGHT — let inference do it
slices.Sort(xs)
m := Max(2.5, 1.5)
```

Write the explicit argument only when inference genuinely can't succeed (e.g. a `New[T]()`-style function with no value to infer from).

*Source: [Intro Generics](https://go.dev/blog/intro-generics) (type inference; omit type arguments when inferable). Depth: `go-generics`.*

---

## 10. Returning an interface element instead of a type parameter (losing the type)

**The problem:** A generic container stores `T` but a method returns `any`, throwing away the type the type parameter was supposed to preserve. The caller is forced back into a runtime assertion — the exact cost generics were meant to remove. Replacing an interface element with a type parameter "can permit the code to avoid type assertions, and to be fully type checked at build time" ([When To Use Generics](https://go.dev/blog/when-generics)); returning `any` discards that benefit.

```go
// WRONG — Get returns any; the caller must assert, defeating the generic
type Box[T any] struct{ v T }
func (b Box[T]) Get() any { return b.v }
n := intBox.Get().(int) // runtime assertion

// RIGHT — return T; the type is preserved and checked at compile time
type Box[T any] struct{ v T }
func (b Box[T]) Get() T { return b.v }
n := intBox.Get() // n is int, no assertion
```

*Source: [When To Use Generics](https://go.dev/blog/when-generics) ("avoid type assertions, and ... fully type checked at build time"). Depth: `go-generics`.*
