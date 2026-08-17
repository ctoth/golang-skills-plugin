# Common Go Strings / Bytes / Runes Mistakes
## Contents

- [1. += in a loop instead of strings.Builder](#1-in-a-loop-instead-of-stringsbuilder)
- [2. string(someInt) expecting the digits](#2-stringsomeint-expecting-the-digits)
- [3. Indexing a string expecting a character](#3-indexing-a-string-expecting-a-character)
- [4. len(s) as a character count for Unicode](#4-lens-as-a-character-count-for-unicode)
- [5. Iterating bytes when you meant runes](#5-iterating-bytes-when-you-meant-runes)
- [6. fmt.Sprintf("%d", n) on a hot path instead of strconv.Itoa](#6-fmtsprintfd-n-on-a-hot-path-instead-of-strconvitoa)
- [7. Needless \[\]byte(s) / string(b) round-trips](#7-needless-bytes-stringb-round-trips)
- [8. Mutating a string by assignment](#8-mutating-a-string-by-assignment)
- [9. Copying a non-zero strings.Builder](#9-copying-a-non-zero-stringsbuilder)
- [10. strings.Split(s, " ") where Fields was meant; manual index instead of Cut](#10-stringssplits-where-fields-was-meant-manual-index-instead-of-cut)


Anti-patterns in LLM-generated Go text handling, each with wrong/right code and a primary-source
citation. The policy root (`go-idiomatic-discipline`) says "prefer the most standard tools"; this
file holds the depth for the byte-vs-rune, conversion-cost, and string-building rules. RIGHT examples
are taken from a module that builds clean under `gofmt`, `go vet`, and `go test` on Go 1.26.

---

## 1. `+=` in a loop instead of `strings.Builder`

**The problem:** The model accumulates a string with `out += piece` inside a loop. Strings are immutable, so each `+=` allocates a new string and copies the entire accumulated result — O(n²) total work and one garbage string per iteration. `strings.Builder` grows a single buffer: "A Builder is used to efficiently build a string using Write methods. It minimizes memory copying" ([pkg.go.dev/strings](https://pkg.go.dev/strings#Builder)).

```go
// WRONG — reallocates and recopies the whole accumulator every iteration: O(n²)
var out string
for _, p := range parts {
	out += p
}

// RIGHT — one growing buffer; the zero value is ready to use
var b strings.Builder
for _, p := range parts {
	b.WriteString(p)
}
out := b.String()
```

*Source: [pkg.go.dev/strings#Builder](https://pkg.go.dev/strings#Builder). Depth: SKILL.md §5.*

---

## 2. `string(someInt)` expecting the digits

**The problem:** The model writes `string(n)` to turn an `int` into its decimal text and gets the *code point* instead: `string(65)` is `"A"`, not `"65"`. "Converting a signed or unsigned integer value to a string type yields a string containing the UTF-8 representation of the integer ... `string(65) == "A"`" ([Go spec](https://go.dev/ref/spec#Conversions)). `go vet` (stringintconv) flags it: such conversions "return the UTF-8 representation of the Unicode code point x, and not a decimal string representation of x as one might expect" ([cmd/vet](https://pkg.go.dev/cmd/vet)).

```go
// WRONG — "A", and `go vet` reports stringintconv
s := string(n)

// RIGHT — the digits
s := strconv.Itoa(n) // "65"

// RIGHT — if you truly meant the code point, say so (vet is satisfied)
s := string(rune(n)) // "A"
```

*Source: [Go spec — Conversions](https://go.dev/ref/spec#Conversions); [cmd/vet](https://pkg.go.dev/cmd/vet). Depth: SKILL.md §4.*

---

## 3. Indexing a string expecting a character

**The problem:** The model writes `s[i]` to read the i-th character. Indexing returns a `byte`: "indexing a string accesses individual bytes, not characters" ([The Go Blog](https://go.dev/blog/strings)). For any multibyte rune, `s[i]` is a fragment of the UTF-8 encoding, not the character.

```go
s := "héllo" // 'é' = 0xC3 0xA9

// WRONG — s[1] is the byte 0xC3, half of 'é'
fmt.Printf("%c", s[1]) // 'Ã'

// RIGHT — decode the rune, or index a []rune if you need random rune access
r, _ := utf8.DecodeRuneInString(s[1:])
fmt.Printf("%c", r) // 'é'
```

*Source: [Strings, bytes, runes and characters in Go](https://go.dev/blog/strings). Depth: SKILL.md §1.*

---

## 4. `len(s)` as a character count for Unicode

**The problem:** The model uses `len(s)` to count characters. `len` returns the **byte** count; for non-ASCII text it overcounts. The rune count is a separate function.

```go
s := "héllo"

// WRONG — 6 (é is two bytes), not the 5 characters the model expects
n := len(s)

// RIGHT — the character (rune) count
n := utf8.RuneCountInString(s) // 5
```

*Source: [pkg.go.dev/unicode/utf8](https://pkg.go.dev/unicode/utf8) (`RuneCountInString`); [The Go Blog](https://go.dev/blog/strings). Depth: SKILL.md §2.*

---

## 5. Iterating bytes when you meant runes

**The problem:** The model walks a string with `for i := 0; i < len(s); i++` and treats `s[i]` as a character. That loop visits **bytes**; a `for range` loop "decodes one UTF-8-encoded rune on each iteration" ([The Go Blog](https://go.dev/blog/strings)), with the index jumping by each rune's byte width.

```go
s := "héllo"

// WRONG — splits 'é' into two bogus "characters"
for i := 0; i < len(s); i++ {
	process(s[i]) // a byte, mangled for multibyte runes
}

// RIGHT — range decodes runes; i is the byte offset, r is the character
for _, r := range s {
	process(r) // a rune
}
```

*Source: [Strings, bytes, runes and characters in Go](https://go.dev/blog/strings). Depth: SKILL.md §3.*

---

## 6. `fmt.Sprintf("%d", n)` on a hot path instead of `strconv.Itoa`

**The problem:** The model formats a single primitive with `fmt.Sprintf`, pulling in reflection and format-string parsing for what is a direct conversion. "Package strconv implements conversions to and from string representations of basic data types" ([pkg.go.dev/strconv](https://pkg.go.dev/strconv)); Uber's guide prefers `strconv` over `fmt` because it is faster for primitive↔string conversion ([Uber](https://github.com/uber-go/guide/blob/master/style.md#prefer-strconv-over-fmt)).

```go
// WRONG (in a loop / hot path) — reflection for a trivial int→string
s := fmt.Sprintf("%d", n)

// RIGHT — direct
s := strconv.Itoa(n)
```

`fmt` is fine for human-facing multi-value messages; the rule is about the per-item conversion.

*Source: [pkg.go.dev/strconv](https://pkg.go.dev/strconv); [Uber Go Style Guide](https://github.com/uber-go/guide/blob/master/style.md#prefer-strconv-over-fmt). Depth: SKILL.md §6.*

---

## 7. Needless `[]byte(s)` / `string(b)` round-trips

**The problem:** The model converts the same string to `[]byte` (or back) repeatedly, or converts to feed an API that already accepts the other form. Each conversion allocates and copies: "Converting a slice of bytes to a string type yields a string whose successive bytes are the elements of the slice" ([Go spec](https://go.dev/ref/spec#Conversions)). Uber: avoid repeated string-to-byte conversions — convert once and capture the result ([Uber](https://github.com/uber-go/guide/blob/master/style.md#avoid-repeated-string-to-byte-conversions)).

```go
// WRONG — fresh allocation + copy of the constant on every iteration
for _, line := range lines {
	w.Write([]byte(prefix))
}

// RIGHT — convert once; or skip the conversion with a string-accepting API
prefixBytes := []byte(prefix)
for _, line := range lines {
	w.Write(prefixBytes)
	io.WriteString(w, line) // no []byte() needed at all
}
```

*Source: [Go spec — Conversions](https://go.dev/ref/spec#Conversions); [Uber Go Style Guide](https://github.com/uber-go/guide/blob/master/style.md#avoid-repeated-string-to-byte-conversions). Depth: SKILL.md §7.*

---

## 8. Mutating a string by assignment

**The problem:** The model writes `s[0] = 'H'` (or expects to edit a string in place). A string is read-only: "In Go, a string is in effect a read-only slice of bytes" ([The Go Blog](https://go.dev/blog/strings)), so the assignment does not compile. Mutation goes through a `[]byte` (or `[]rune`) round-trip, which copies — by design.

```go
// WRONG — does not compile: cannot assign to s[0]
s[0] = 'H'

// RIGHT — convert, mutate, convert back (two copies, intentional)
b := []byte(s)
b[0] = 'H'
s = string(b)
```

For rune-level edits (e.g. uppercasing a multibyte character), convert to `[]rune` instead, since one rune may span several bytes.

*Source: [Strings, bytes, runes and characters in Go](https://go.dev/blog/strings). Depth: SKILL.md §1, §7.*

---

## 9. Copying a non-zero `strings.Builder`

**The problem:** The model passes a `strings.Builder` by value, returns it, or assigns it to another variable after writing to it. The Builder tracks an internal buffer with a copy-check; "Do not copy a non-zero Builder" ([pkg.go.dev/strings](https://pkg.go.dev/strings#Builder)). A copied Builder panics on the next write (`strings: illegal use of non-zero Builder copied by value`).

```go
// WRONG — passing the Builder by value copies it; the callee's writes panic
func addAll(b strings.Builder, parts []string) { ... }

// RIGHT — pass a pointer; the one buffer is shared
func addAll(b *strings.Builder, parts []string) {
	for _, p := range parts {
		b.WriteString(p)
	}
}
```

*Source: [pkg.go.dev/strings#Builder](https://pkg.go.dev/strings#Builder). Depth: SKILL.md §5.*

---

## 10. `strings.Split(s, " ")` where `Fields` was meant; manual index instead of `Cut`

**The problem:** Two related reaches past the standard tool. (a) The model splits on a single space and then filters empty strings to handle runs of whitespace — `strings.Fields` already does exactly that: it splits on "one or more consecutive white space characters ... Every element of the returned slice is non-empty" ([pkg.go.dev/strings](https://pkg.go.dev/strings#Fields)). (b) The model hand-codes an `Index`+slice to split a key from a value, risking an off-by-one or a `-1` panic — `strings.Cut` (Go 1.18) returns the not-found case as a boolean.

```go
// WRONG — leaves empty strings on double spaces; needs manual filtering
words := strings.Split(line, " ")

// RIGHT — Fields collapses whitespace runs and drops empties
words := strings.Fields(line)

// WRONG — panics when '=' is absent (i == -1)
i := strings.Index(pair, "=")
k, v := pair[:i], pair[i+1:]

// RIGHT — Cut reports found-ness; no panic, no off-by-one
k, v, ok := strings.Cut(pair, "=")
if !ok {
	return fmt.Errorf("no '=' in %q", pair)
}
```

*Source: [pkg.go.dev/strings#Fields](https://pkg.go.dev/strings#Fields); [pkg.go.dev/strings#Cut](https://pkg.go.dev/strings#Cut). Depth: SKILL.md §8.*
