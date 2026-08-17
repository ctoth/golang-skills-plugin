# Escape Analysis — Common LLM Mistakes
## Contents

- [1. Claiming "no allocation" with no -m evidence](#1-claiming-no-allocation-with-no--m-evidence)
- [2. fmt.Sprintf for number formatting (boxes every arg)](#2-fmtsprintf-for-number-formatting-boxes-every-arg)
- [3. Assuming a returned T always escapes](#3-assuming-a-returned-t-always-escapes)
- [4. Storing a concrete value into an any field](#4-storing-a-concrete-value-into-an-any-field)
- [5. Returning a closure that captures a local](#5-returning-a-closure-that-captures-a-local)
- [6. Re-make-ing a scratch slice instead of reusing a local](#6-re-make-ing-a-scratch-slice-instead-of-reusing-a-local)
- [7. \[\]byte(string) round-trips, unaware of the elision cases](#7-bytestring-round-trips-unaware-of-the-elision-cases)
- [8. Sending a pointer on a channel and assuming it stays on the stack](#8-sending-a-pointer-on-a-channel-and-assuming-it-stays-on-the-stack)
- [9. Misreading leaking param as an allocation](#9-misreading-leaking-param-as-an-allocation)
- [10. Drowning in all=-m noise and missing the package's own lines](#10-drowning-in-all-m-noise-and-missing-the-packages-own-lines)


Each entry is a wrong/right contrast with the **real `go build -gcflags=-m` line** (Go 1.26) and a citation. The compiler's output is the only proof of an allocation claim — "Full rules are too complex to describe, so check the `-m` output" ([CompilerOptimizations](https://go.dev/wiki/CompilerOptimizations)).

---

## 1. Claiming "no allocation" with no `-m` evidence

The address-taken / interface / closure rules are too subtle to eyeball; the compiler "must allocate the variable on the garbage-collected heap" whenever it cannot prove the variable dies with the frame ([FAQ](https://go.dev/doc/faq#stack_or_heap)).

```go
// WRONG — asserting a property you did not verify
// "This stays on the stack, no allocation." (no proof)
func New() *Buf { b := Buf{}; return &b }
```

```go
// RIGHT — run it and read the line
//   go build -gcflags=-m ./...
//   ./buf.go:2:2: moved to heap: b
// The claim was false: returning &b escapes. Return the value, or accept the heap.
func New() Buf { return Buf{} }
```

---

## 2. `fmt.Sprintf` for number formatting (boxes every arg)

`fmt`'s `...any` parameter boxes each argument onto the heap; `strconv` is typed and does not.

```go
// WRONG
func Show(n int) string { return fmt.Sprintf("%d", n) }
//   ./esc.go:21:27: n escapes to heap
```

```go
// RIGHT
func Show(n int) string { return strconv.Itoa(n) }
//   (no "escapes to heap" line for n)
```

`strconv.Itoa` / `AppendInt` take an `int`, never `any`, so the value stays on the stack ([strconv](https://pkg.go.dev/strconv)). On a hot path append into a reused buffer with `strconv.AppendInt(buf, n, 10)`.

---

## 3. Assuming a returned `*T` always escapes

A returned pointer escapes only if it actually outlives the frame *after inlining*. Inlining the constructor into a caller that drops the pointer keeps it on the caller's stack.

```go
// WRONG mental model — "any function returning *T allocates, so avoid pointers."
```

```go
// RIGHT — verify; the constructor is "can inline", so at a non-escaping
// call site the local need not be heap-allocated.
//   ./esc.go:11:6: can inline NewPoint
//   ./esc.go:12:2: moved to heap: p      // only when the result truly escapes
func NewPoint(x, y int) *Point { p := Point{x, y}; return &p }
```

The inlining mechanics belong to `go-perf-inlining`; the point here is *measure, don't assume* ([cmd/compile](https://pkg.go.dev/cmd/compile)).

---

## 4. Storing a concrete value into an `any` field

Interface boxing is not limited to `fmt` — any concrete-to-interface assignment escapes, including into a struct field.

```go
// WRONG — the int is boxed onto the heap every call
type Box struct{ v any }
func Store(b *Box, n int) { b.v = n }
//   ./more.go:8:41: n escapes to heap
```

```go
// RIGHT — concrete field type, no boxing
type Box struct{ v int }
func Store(b *Box, n int) { b.v = n }
//   (no escape; b does not escape)
```

Use a concrete field type when the stored type set is known ([FAQ](https://go.dev/doc/faq#stack_or_heap)).

---

## 5. Returning a closure that captures a local

A closure that outlives the frame moves its captured variables to the heap.

```go
// WRONG (when avoidable) — c is heap-allocated because the returned closure outlives Counter
func Counter() func() int {
	c := 0
	return func() int { c++; return c }
}
//   ./esc.go:36:2: moved to heap: c
//   ./esc.go:37:9: func literal escapes to heap
```

```go
// RIGHT — carry state in a stack-allocatable receiver when you don't need a returned closure
type counter struct{ c int }
func (x *counter) next() int { x.c++; return x.c }
```

A closure used and discarded *within* the frame does not force its captures to the heap; only one that escapes does ([CompilerOptimizations](https://go.dev/wiki/CompilerOptimizations)).

---

## 6. Re-`make`-ing a scratch slice instead of reusing a local

A `make` with a compiler-visible size that stays local "does not escape"; returning or unboundedly growing one escapes.

```go
// WRONG — fresh heap slice grown from nil every call
func collect(n int) []int {
	var s []int
	for i := 0; i < n; i++ { s = append(s, i) }
	return s
}
//   ./more.go:20:13: append escapes to heap
```

```go
// RIGHT — preallocate so it grows once; or keep a reused local with s = s[:0]
func collect(n int) []int {
	s := make([]int, 0, n) // one allocation, sized up front
	for i := 0; i < n; i++ { s = append(s, i) }
	return s
}
//   a bounded local that never leaves the frame prints:
//   ./esc.go:42:11: make([]int, 3) does not escape
```

Growth internals and reuse → `go-perf-slices` ([FAQ](https://go.dev/doc/faq#stack_or_heap)).

---

## 7. `[]byte(string)` round-trips, unaware of the elision cases

A general conversion copies onto the heap, but the compiler elides the copy for read-only `map` lookups and `for range`.

```go
// WRONG — converts (copies) just to look up
func get(m map[string]int, b []byte) int {
	k := string(b)
	return m[k]
}
//   string(b) escapes / allocates when materialized into k
```

```go
// RIGHT — the lookup form is elided, zero allocation
func get(m map[string]int, b []byte) int { return m[string(b)] }
//   ./more.go:14:63: string(b) does not escape
```

`for range string(b)` is elided the same way; zero-copy `unsafe.String` with its safety rules → `go-perf-strings-bytes-zerocopy` ([CompilerOptimizations](https://go.dev/wiki/CompilerOptimizations)).

---

## 8. Sending a pointer on a channel and assuming it stays on the stack

A pointer placed on a channel escapes — the receiver is invisible to the analysis.

```go
// WRONG — &Point escapes; the small value would have copied for free
func send(ch chan *Point, x, y int) { ch <- &Point{x, y} }
//   ./esc.go:58:7: &Point{...} escapes to heap
```

```go
// RIGHT — send the value when the struct is small and no shared mutation is needed
func send(ch chan Point, x, y int) { ch <- Point{x, y} }
//   (no heap allocation for the element)
```

The channel copies the element regardless, so the pointer buys nothing but GC pressure here ([CompilerOptimizations](https://go.dev/wiki/CompilerOptimizations)).

---

## 9. Misreading `leaking param` as an allocation

`leaking param: p to result` is a *flow* fact, not an allocation — it tells the **caller** the argument may escape there. It is not the same as `p escapes to heap`.

```go
// The line below does NOT mean Sink allocates:
func Sink(p *Point) any { return p }
//   ./more.go:26:11: leaking param: p to result ~r0 level=0
// Whether p's pointee is on the heap is decided where Sink is CALLED.
```

Contrast a param the callee keeps in-frame:

```go
func Add(p *Point) int { return p.X + p.Y }
//   ./esc.go:63:10: p does not escape
```

Reading `leaking param` as "this function heap-allocates" sends you optimizing the wrong frame ([cmd/compile](https://pkg.go.dev/cmd/compile)).

---

## 10. Drowning in `all=-m` noise and missing the package's own lines

`-gcflags=all=-m` prints decisions for the package **and every dependency** — pages of stdlib output that bury your lines.

```sh
# WRONG — buries your package under the entire dependency tree
go build -gcflags=all=-m ./...
```

```sh
# RIGHT — scope -m to the package you are analyzing
go build -gcflags='example.com/pkg=-m' ./...
# and add a second -m only when you need the flow:
go build -gcflags='example.com/pkg=-m -m' ./...
```

"`go build -gcflags=-S fmt` prints the disassembly only for package fmt, while `go build -gcflags=all=-S fmt` prints the disassembly for fmt and all its dependencies" ([go help build](https://pkg.go.dev/cmd/go#hdr-Compile_packages_and_dependencies)).
