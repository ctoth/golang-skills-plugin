# Common Bounds-Check-Elimination Mistakes
## Contents

- [1. Claiming a loop is bounds-check-free with no evidence](#1-claiming-a-loop-is-bounds-check-free-with-no-evidence)
- [2. Adding a hint to a canonical loop that is already clean](#2-adding-a-hint-to-a-canonical-loop-that-is-already-clean)
- [3. Re-slicing inside the loop instead of once before it](#3-re-slicing-inside-the-loop-instead-of-once-before-it)
- [4. Assuming the constant-index hint transfers to variable offsets](#4-assuming-the-constant-index-hint-transfers-to-variable-offsets)
- [5. Indexing a second slice without proving its length](#5-indexing-a-second-slice-without-proving-its-length)
- [6. A bound that doesn't survive a non-inlined helper](#6-a-bound-that-doesnt-survive-a-non-inlined-helper)
- [7. Shipping -gcflags=-B to "remove the checks"](#7-shipping--gcflags-b-to-remove-the-checks)
- [8. Reaching for unsafe to dodge a check the compiler already elides](#8-reaching-for-unsafe-to-dodge-a-check-the-compiler-already-elides)


Anti-patterns in LLM-generated Go around bounds-check elimination (BCE) — claims made without
evidence, idioms misapplied, and the `-B` footgun. Each has a wrong/right contrast and a primary
citation. The `Found IsInBounds` / `Found IsSliceInBounds` lines shown were produced on **Go 1.26**
with `go build -gcflags="-d=ssa/check_bce/debug=1" .`. RIGHT examples build clean under `gofmt` and
`go vet`. The skill (`go-perf-bounds-check-elimination`) owns the idioms; this file holds the
mistake-level depth. Slice semantics live in `go-slices-and-maps`; the "is it worth it" gate in
`go-perf-methodology`; inlining in `go-perf-inlining`.

---

## 1. Claiming a loop is bounds-check-free with no evidence

**The problem:** The model asserts "this loop has no bounds checks" from inspection. The only
trustworthy evidence is the SSA debug flag — confidence is not proof.

```sh
# RIGHT — ask the compiler; silence for an expression means it was eliminated
go build -gcflags="-d=ssa/check_bce/debug=1" .
# ./x.go:7:11: Found IsInBounds   ← this index was NOT eliminated
```

The flag "prints a line for every bounds check that the compiler could not eliminate"
([go101 BCE](https://go101.org/article/bounds-check-elimination.html); flag confirmed by running it
on Go 1.26). No line for an index = eliminated.

*Source: go101 BCE; measured. Depth: SKILL §1.*

---

## 2. Adding a hint to a canonical loop that is already clean

**The problem:** The model "optimizes" `for i := range b { b[i] }` by prepending `_ = b[len(b)-1]`.
Measured on 1.26, the plain loop already emits **zero** `Found IsInBounds` — the hint is dead code.

```go
// WRONG — the hint does nothing; the loop guard already proves i < len(b)
func zero(b []byte) {
	_ = b[len(b)-1] // noise — and panics when len(b)==0!
	for i := range b {
		b[i] = 0
	}
}

// RIGHT — the obvious loop is already check-free
func zeroBCE(b []byte) {
	for i := range b {
		b[i] = 0
	}
}
```

The hint is also a latent panic on the empty slice. The loop condition `i < len(b)` is what the
prover uses ([CompilerOptimizations](https://github.com/golang/go/wiki/CompilerOptimizations)).

*Source: measured on Go 1.26; CompilerOptimizations wiki. Depth: SKILL §2.*

---

## 3. Re-slicing inside the loop instead of once before it

**The problem:** The model re-slices on every iteration, re-introducing an `IsSliceInBounds` check
each time instead of proving the bound once.

```go
// WRONG — slice expression re-checked every iteration
func sum(b []byte) int {
	n := 0
	for i := 0; i < len(b); i++ {
		n += int(b[:len(b)][i]) // pointless re-slice; check per iter
	}
	return n
}

// RIGHT — index directly; the loop guard already eliminates the check
func sumBCE(b []byte) int {
	n := 0
	for i := 0; i < len(b); i++ {
		n += int(b[i])
	}
	return n
}
```

*Source: measured on Go 1.26. Depth: SKILL §2, §4.*

---

## 4. Assuming the constant-index hint transfers to variable offsets

**The problem:** The model writes `_ = b[i+2]` expecting `b[i]`, `b[i+1]`, `b[i+2]` to all go free.
Measured, only the *identical* `b[i+2]` is freed — `b[i]` and `b[i+1]` stay checked, because the
prover cannot establish `i >= 0`.

```go
// WRONG — assumes one assert covers all three; two checks survive
func writeVar(b []byte, i int) {
	_ = b[i+2] // Found IsInBounds (the assert)
	b[i] = 1   // Found IsInBounds — STILL checked
	b[i+1] = 2 // Found IsInBounds — STILL checked
	b[i+2] = 3 // free
}

// RIGHT — constant offsets from the base ARE provable: one check total
func writeConst(b []byte) {
	_ = b[2]  // one IsInBounds; proves len(b) > 2
	b[0] = 1  // free
	b[1] = 2  // free
	b[2] = 3  // free
}
```

For variable strides, restructure to a counted loop the prover already handles rather than trusting
the hint ([go101 BCE](https://go101.org/article/bounds-check-elimination.html)).

*Source: measured on Go 1.26; go101 BCE. Depth: SKILL §3.*

---

## 5. Indexing a second slice without proving its length

**The problem:** A two-slice loop checks the *unproven* slice every iteration. The range proves
`a[i]`; nothing yet proves `b[i]`.

```go
// WRONG — b[i] checked every iteration (Found IsInBounds on b[i])
func scale(a, b []int) {
	for i := range a {
		b[i] = a[i] * 2
	}
}

// RIGHT — cut b to len(a) once; loop body goes clean (one IsSliceInBounds)
func scaleBCE(a, b []int) {
	b = b[:len(a)]
	for i := range a {
		b[i] = a[i] * 2
	}
}
```

*Source: measured on Go 1.26. Depth: SKILL §4.*

---

## 6. A bound that doesn't survive a non-inlined helper

**The problem:** The model factors indexing into a helper and is surprised the check returns. Across
a call boundary the compiler re-checks; only inlining lets the caller's proof reach the index.

```go
// WRONG — at() carries its own check at every call site
func at(b []byte, i int) byte { return b[i] }

func sum(b []byte) int {
	n := 0
	for i := range b {
		n += int(at(b, i)) // check inside at(), unless it inlines
	}
	return n
}

// RIGHT — index inline so the loop's proof eliminates the check
func sumBCE(b []byte) int {
	n := 0
	for i := range b {
		n += int(b[i])
	}
	return n
}
```

Inlining is frequently BCE's precondition; the budget and `//go:noinline` live in
`go-perf-inlining` ([Cheney, Inlining optimisations in Go](https://dave.cheney.net/2020/04/25/inlining-optimisations-in-go)).

*Source: Cheney, inlining; measured on Go 1.26. Depth: SKILL §5.*

---

## 7. Shipping `-gcflags=-B` to "remove the checks"

**The problem:** The model disables bounds checking globally and calls the loop "optimized." `-B`
deletes the **safety net**, not the redundancy — out-of-range now corrupts memory silently instead of
panicking.

```sh
# WRONG — disables all bounds checks; an OOB access is now UB, not a panic
go build -gcflags=-B .

# RIGHT — use -B ONLY to measure the ceiling, then leave the checks in
go test -bench=Hot -count=10 > checked.txt
go test -bench=Hot -count=10 -gcflags=-B > nochecks.txt
benchstat checked.txt nochecks.txt   # how much do the surviving checks actually cost?
```

`-B` "disables bounds checking" program-wide ([cmd/compile](https://pkg.go.dev/cmd/compile)). If the
ceiling gap is small (it usually is), the checks aren't your bottleneck.

*Source: cmd/compile flag docs; measured on Go 1.26. Depth: SKILL §6.*

---

## 8. Reaching for `unsafe` to dodge a check the compiler already elides

**The problem:** The model rewrites a clean indexed loop with `unsafe.Add`/`unsafe.Slice` pointer
arithmetic to "skip the bounds check" — but the canonical loop had no surviving check to skip, so the
`unsafe` buys nothing and forfeits memory safety.

```go
// WRONG — unsafe to remove a check that was never there
func sum(b []byte) int {
	n := 0
	p := unsafe.Pointer(&b[0])
	for i := 0; i < len(b); i++ {
		n += int(*(*byte)(unsafe.Add(p, i)))
	}
	return n
}

// RIGHT — verify first; the plain loop already emits zero Found IsInBounds
func sumBCE(b []byte) int {
	n := 0
	for i := 0; i < len(b); i++ {
		n += int(b[i])
	}
	return n
}
```

Run the `check_bce` flag before assuming a check exists. If a real check survives a hot loop and
removing it matters, prefer vectorization (`go-perf-simd`) to hand-`unsafe` pointer math.

*Source: measured on Go 1.26. Depth: SKILL §6, §7.*
