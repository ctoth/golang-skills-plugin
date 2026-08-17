# Common Zero-Copy String/Byte Mistakes
## Contents

- [1. Building a string with += in a loop (O(n²))](#1-building-a-string-with-in-a-loop-on²)
- [2. fmt.Sprintf for a trivial number→string in a hot path](#2-fmtsprintf-for-a-trivial-numberstring-in-a-hot-path)
- [3. Formatting into a fresh buffer instead of strconv.Append into a reused one](#3-formatting-into-a-fresh-buffer-instead-of-strconvappend-into-a-reused-one)
- [4. Re-converting the same value inside a loop](#4-re-converting-the-same-value-inside-a-loop)
- [5. Hoisting a conversion out of a compiler-elided special case](#5-hoisting-a-conversion-out-of-a-compiler-elided-special-case)
- [6. unsafe.String/unsafe.Slice over a buffer that is then mutated](#6-unsafestringunsafeslice-over-a-buffer-that-is-then-mutated)
- [7. unsafe.String(&b\[0\], len(b)) on a possibly-empty slice](#7-unsafestringb0-lenb-on-a-possibly-empty-slice)
- [8. Reaching for the deprecated reflect.StringHeader pattern](#8-reaching-for-the-deprecated-reflectstringheader-pattern)
- [9. Using bytes.Buffer to build a plain string](#9-using-bytesbuffer-to-build-a-plain-string)


Allocation anti-patterns in LLM-generated Go string and `[]byte` code — the ones that quietly add
allocations and copies to a hot path. Each has a wrong/right contrast and a primary-source citation.
The skill (`go-perf-strings-bytes-zerocopy`) owns the allocation accounting; correctness (a string is
read-only UTF-8 bytes, rune iteration, `string(int)`) lives in `go-strings-bytes-runes`. RIGHT
examples build clean under `gofmt`, `go vet`, and `go test` on Go 1.25/1.26.

---

## 1. Building a string with `+=` in a loop (O(n²))

**The problem:** strings are immutable, so each `+=` allocates a new backing array and copies the
*entire* accumulator — quadratic time and n-1 throwaway strings. `strings.Builder` grows one buffer
and "minimizes memory copying" ([strings](https://pkg.go.dev/strings#Builder)).

```go
// WRONG — O(n²): reallocates and recopies everything accumulated so far, every iteration
func join(parts []string) string {
	var s string
	for _, p := range parts {
		s += p
	}
	return s
}

// RIGHT — one growing buffer; with a size hint, a single allocation
func join(parts []string) string {
	var b strings.Builder
	n := 0
	for _, p := range parts {
		n += len(p)
	}
	b.Grow(n) // "at least n bytes can be written ... without another allocation"
	for _, p := range parts {
		b.WriteString(p)
	}
	return b.String()
}
```

*Source: [pkg.go.dev/strings#Builder](https://pkg.go.dev/strings#Builder). Depth: SKILL §1.*

---

## 2. `fmt.Sprintf` for a trivial number→string in a hot path

**The problem:** `Sprintf` boxes every argument into an `any` (an escape, see
`go-perf-escape-analysis`), parses the format string at runtime, and allocates the result. `strconv`
does a direct, reflection-free conversion.

```go
// WRONG — boxes n into an any, parses "%d", allocates: ~2 allocs/op
s := fmt.Sprintf("%d", n)

// RIGHT — direct, no boxing, no format parse
s := strconv.Itoa(n) // == FormatInt(int64(n), 10)
```

*Source: [pkg.go.dev/strconv](https://pkg.go.dev/strconv) ("Itoa is equivalent to FormatInt(int64(i), 10)"). Depth: SKILL §2.*

---

## 3. Formatting into a fresh buffer instead of `strconv.Append*` into a reused one

**The problem:** even after dropping `fmt`, allocating a new string/buffer per item still churns. The
`Append*` family writes into a caller-owned `dst` "and returns the extended buffer"
([strconv](https://pkg.go.dev/strconv)) — reuse `dst` and the conversion is **zero-alloc**.

```go
// WRONG — a new string per id, then a join: many allocations
var parts []string
for _, id := range ids {
	parts = append(parts, strconv.Itoa(id))
}
csv := strings.Join(parts, ",")

// RIGHT — append decimals straight into one reused buffer: 0 allocs in the loop body
buf := make([]byte, 0, len(ids)*4)
for i, id := range ids {
	if i > 0 {
		buf = append(buf, ',')
	}
	buf = strconv.AppendInt(buf, int64(id), 10)
}
csv := string(buf) // one copy out at the end
```

*Source: [pkg.go.dev/strconv](https://pkg.go.dev/strconv) (AppendInt appends "to dst and returns the extended buffer"). Depth: SKILL §2.*

---

## 4. Re-converting the same value inside a loop

**The problem:** `[]byte(s)` / `string(b)` copies every time. Converting a loop-invariant value on each
iteration multiplies the copy by the iteration count.

```go
// WRONG — fresh allocation + copy of prefix on every iteration
for _, line := range lines {
	w.Write([]byte(prefix))
	io.WriteString(w, line)
}

// RIGHT — convert the invariant once; many stdlib APIs also take a string directly
pb := []byte(prefix)
for _, line := range lines {
	w.Write(pb)
	io.WriteString(w, line) // no []byte(line) at all
}
```

*Source: [Go spec — Conversions](https://go.dev/ref/spec#Conversions) (byte-slice↔string conversions copy). Depth: SKILL §4.*

---

## 5. Hoisting a conversion out of a compiler-elided special case

**The problem:** `m[string(b)]` does **not** allocate — the compiler hashes the bytes directly. Binding
the conversion to a variable "to avoid recomputing it" *defeats* the elision and forces a real copy.

```go
// WRONG — key := string(b) forces an allocation the m[string(b)] form would have elided
key := string(b)
if v, ok := counts[key]; ok {
	return v
}

// RIGHT — keep the conversion in the index expression; no temporary string is built
if v, ok := counts[string(b)]; ok {
	return v
}
```

The same elision covers `string(b) == "x"` comparisons (and `switch string(b)`), and `range []byte(s)`.

*Source: [CompilerOptimizations wiki](https://go.dev/wiki/CompilerOptimizations) (map access `m[string(b)]` no alloc, gc 1.4+; comparison no alloc, gc 1.5+). Depth: SKILL §4.*

---

## 6. `unsafe.String`/`unsafe.Slice` over a buffer that is then mutated

**The problem:** zero-copy means the string *shares* the slice's memory. Mutating the slice afterward
mutates an immutable string — undefined behavior, with action-at-a-distance bugs.

```go
// WRONG — s aliases b; the next write corrupts s (UB)
s := unsafe.String(&b[0], len(b))
b[0] = 'X' // s now observes 'X' — strings must never change
cache[s] = struct{}{} // and the key is now wrong/poisoned

// RIGHT — if the bytes will change or be reused, COPY (this is what string(b) is for)
s := string(b) // immutable, independent; safe to keep and mutate b afterward
b[0] = 'X'
cache[s] = struct{}{}
```

*Source: [unsafe.String](https://pkg.go.dev/unsafe#String) ("the bytes passed to String must not be modified as long as the returned string value exists"). Depth: SKILL §5.*

---

## 7. `unsafe.String(&b[0], len(b))` on a possibly-empty slice

**The problem:** `&b[0]` indexes element 0 — on a zero-length slice that **panics** (index out of
range) before `unsafe.String` is ever called. The empty case must be guarded.

```go
// WRONG — panics on the empty input it is supposed to handle
func toString(b []byte) string {
	return unsafe.String(&b[0], len(b))
}

// RIGHT — guard the empty slice; "" needs no backing memory
func toString(b []byte) string {
	if len(b) == 0 {
		return ""
	}
	return unsafe.String(&b[0], len(b))
}
```

*Source: [unsafe.String](https://pkg.go.dev/unsafe#String) ("if ptr is nil and len is not zero, a run-time panic occurs"). Depth: SKILL §5.*

---

## 8. Reaching for the deprecated `reflect.StringHeader` pattern

**The problem:** the old `*(*string)(unsafe.Pointer(&b))` and `reflect.StringHeader`/`SliceHeader`
casts are deprecated and lifetime-fragile (the header struct can be GC'd independently of the data).
Go 1.20's `unsafe.String`/`unsafe.Slice` are the supported, clearer replacement.

```go
// WRONG — deprecated, fragile header aliasing
sh := (*reflect.StringHeader)(unsafe.Pointer(&s))
b := *(*[]byte)(unsafe.Pointer(&reflect.SliceHeader{Data: sh.Data, Len: sh.Len, Cap: sh.Len}))

// RIGHT — Go 1.20+ intrinsics with a defined contract
b := unsafe.Slice(unsafe.StringData(s), len(s)) // never write to b (string memory)
```

*Source: [unsafe.Slice](https://pkg.go.dev/unsafe#Slice), [unsafe.StringData](https://pkg.go.dev/unsafe#StringData). Depth: SKILL §5.*

---

## 9. Using `bytes.Buffer` to build a plain string

**The problem:** `bytes.Buffer.String()` **copies** the buffer's bytes into a new string;
`strings.Builder.String()` does not. For the build-a-string case, `Builder` is the cheaper tool and
the docs say so.

```go
// WRONG — extra copy at String(), plus Buffer carries read-machinery you don't need
var buf bytes.Buffer
buf.WriteString("a")
buf.WriteString("b")
s := buf.String() // copies

// RIGHT — Builder reinterprets its own buffer; no copy at String()
var b strings.Builder
b.WriteString("a")
b.WriteString("b")
s := b.String()
```

Use `bytes.Buffer` when the output is genuinely `[]byte` (e.g. an `io.Writer` sink) and pool it; use
`strings.Builder` when the output is a `string`.

*Source: [pkg.go.dev/bytes#Buffer](https://pkg.go.dev/bytes#Buffer) ("To build strings more efficiently, see the strings.Builder type"). Depth: SKILL §1, §3.*
