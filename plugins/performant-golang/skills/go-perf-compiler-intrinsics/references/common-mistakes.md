# Common Compiler-Intrinsics & Microarchitecture Mistakes
## Contents

- [1. Hand-rolling popcount instead of bits.OnesCount](#1-hand-rolling-popcount-instead-of-bitsonescount)
- [2. Hand-rolling a rotate with shifts (and getting the edge cases wrong)](#2-hand-rolling-a-rotate-with-shifts-and-getting-the-edge-cases-wrong)
- [3. Computing ⌊log2⌋ or "highest set bit" with a loop instead of bits.Len](#3-computing-log2-or-highest-set-bit-with-a-loop-instead-of-bitslen)
- [4. Splitting a 128-bit product by hand instead of bits.Mul64](#4-splitting-a-128-bit-product-by-hand-instead-of-bitsmul64)
- [5. Assuming GOAMD64=v1 (the default) emits a bare POPCNT](#5-assuming-goamd64v1-the-default-emits-a-bare-popcnt)
- [6. Setting GOAMD64=v3/v4 for binaries that run on unknown CPUs](#6-setting-goamd64v3v4-for-binaries-that-run-on-unknown-cpus)
- [7. Reasoning about call overhead with a pre-1.17 stack-ABI model](#7-reasoning-about-call-overhead-with-a-pre-117-stack-abi-model)
- [8. Benchmarking atomics under -race](#8-benchmarking-atomics-under--race)
- [9. Keeping a hot call interface-typed when the concrete type is knowable](#9-keeping-a-hot-call-interface-typed-when-the-concrete-type-is-knowable)
- [10. Writing assembly where an intrinsic already exists](#10-writing-assembly-where-an-intrinsic-already-exists)


Anti-patterns in LLM-generated Go around compiler intrinsics and microarchitecture targeting — the
recurring failures where a model hand-rolls work the compiler already lowers to one instruction,
misjudges a build flag, or reasons about call cost with an obsolete model. Each has a wrong/right
contrast and a primary-source citation. RIGHT examples build clean under `gofmt`/`go vet` on Go 1.26.
The authoritative intrinsic list is `src/cmd/compile/internal/ssagen/intrinsics.go` (the `intrinsics.go`
line numbers below are from the Go 1.26 tree). Vectorization → `go-perf-simd`; PGO → `go-perf-pgo`;
atomic correctness → `go-race-and-memory-model`.

---

## 1. Hand-rolling popcount instead of `bits.OnesCount`

**The problem:** Asked to count set bits, the model writes a shift-and-mask loop (or the SWAR hack). It
is slower *and* less readable than the intrinsic, which the compiler lowers to a single `POPCNT`
(`intrinsics.go` L1202; `OpPopCount64`). `math/bits` states its functions "may be implemented directly
by the compiler, for better performance" ([math/bits](https://pkg.go.dev/math/bits)).

```go
// WRONG — a loop the compiler will not turn into POPCNT
func count(x uint64) int {
	n := 0
	for x != 0 {
		n += int(x & 1)
		x >>= 1
	}
	return n
}

// RIGHT — one POPCNT (at GOAMD64>=v2), a feature-checked POPCNT at v1
func count(x uint64) int { return bits.OnesCount64(x) }
```

*Source: [math/bits](https://pkg.go.dev/math/bits); `intrinsics.go` L1202. Depth: SKILL §1.*

---

## 2. Hand-rolling a rotate with shifts (and getting the edge cases wrong)

**The problem:** `x<<k | x>>(64-k)` looks like a rotate but is undefined-shaped at `k == 0` (shifts by
64) and `k >= 64`, and the compiler may not pattern-match it to `ROL`. `bits.RotateLeft64` is an
intrinsic (`OpRotateLeft64`, `intrinsics.go` L1098) that handles `k` correctly modulo the width.

```go
// WRONG — broken at k==0 / k>=64, may not lower to ROL
y := x<<k | x>>(64-k)

// RIGHT — one ROL, correct for all k
y := bits.RotateLeft64(x, k)
```

*Source: [math/bits](https://pkg.go.dev/math/bits); `intrinsics.go` L1098. Depth: SKILL §1.*

---

## 3. Computing `⌊log2⌋` or "highest set bit" with a loop instead of `bits.Len`

**The problem:** The model loops to find the bit length / index of the top set bit. `bits.Len64` is an
intrinsic (`OpBitLen64`, `intrinsics.go` L1010) backed by `BSR`/`LZCNT`, and `bits.LeadingZeros64`
"trivially calls `Len`" (`intrinsics.go` L1057), so both are one instruction.

```go
// WRONG — O(bits) loop
n := 0
for v := x; v > 0; v >>= 1 {
	n++
}

// RIGHT — bits.Len64(x) == ⌊log2 x⌋+1 for x>0, one instruction
n := bits.Len64(x)
```

*Source: [math/bits](https://pkg.go.dev/math/bits); `intrinsics.go` L1010, L1057. Depth: SKILL §1.*

---

## 4. Splitting a 128-bit product by hand instead of `bits.Mul64`

**The problem:** To get the high 64 bits of a 64×64 product, the model splits each operand into 32-bit
halves and reassembles — slow and error-prone. `bits.Mul64` is an intrinsic (`OpMul64uhilo`,
`intrinsics.go` L1258) emitting one `MULQ` with the full 128-bit result; `math/big` itself uses it
(`mulWW` alias, L1348).

```go
// WRONG — manual 32-bit splitting for the high word
xhi, xlo := x>>32, x&0xffffffff
// ...several more lines, easy to get wrong...

// RIGHT — one MULQ, full 128-bit result
hi, lo := bits.Mul64(x, y)
```

For multi-word add/subtract, `bits.Add64`/`bits.Sub64` (carry-aware, `intrinsics.go` L1264/L1271) chain
without branching on the carry.

*Source: [math/bits](https://pkg.go.dev/math/bits); `intrinsics.go` L1258, L1264, L1348. Depth: SKILL §2.*

---

## 5. Assuming `GOAMD64=v1` (the default) emits a bare `POPCNT`

**The problem:** The model claims `bits.OnesCount64` "compiles to one `POPCNT` instruction" without
qualification. At the **default `GOAMD64=v1`** the compiler can't assume the CPU has `POPCNT`, so it
emits a **runtime feature check** branching on `X86HasPOPCNT` with a pure-Go fallback (`intrinsics.go`
L1107-1135). Only at `GOAMD64=v2`+ is it an unconditional `POPCNT` (`if cfg.goamd64 >= 2`, L1107).

```sh
# WRONG — assume one instruction, ship default build
go build ./...

# RIGHT — for a known-modern fleet, raise the floor to drop the feature check
GOAMD64=v3 go build ./...      # also unlocks AVX2/BMI; SIGILLs on pre-Haswell CPUs
go build -gcflags=-S ./... | grep -E 'POPCNT|CALL'   # verify the lowering
```

*Source: `intrinsics.go` L1107; [MinimumRequirements](https://go.dev/wiki/MinimumRequirements). Depth: SKILL §3.*

---

## 6. Setting `GOAMD64=v3`/`v4` for binaries that run on unknown CPUs

**The problem:** The model bumps `GOAMD64` for speed without owning the deployment hardware. A `v3`
binary uses `AVX2`/`BMI`/`LZCNT` and **crashes with an illegal-instruction fault** on any CPU below
Haswell. `GOAMD64=v1` is "the baseline … that all 64-bit x86 processors can execute"
([MinimumRequirements](https://go.dev/wiki/MinimumRequirements)); higher levels are a promise about the
target.

```text
# WRONG — public release artifact built at v4; SIGILLs on most user machines
GOAMD64=v4 go build -o app ./cmd/app

# RIGHT — raise the floor ONLY for hardware you control (e.g. your own fleet);
#         ship the default v1 for portable/public binaries
GOAMD64=v3 go build -o app-internal ./cmd/app   # internal cluster, known >= Haswell
go build -o app-public ./cmd/app                # v1, runs anywhere
```

*Source: [MinimumRequirements](https://go.dev/wiki/MinimumRequirements). Depth: SKILL §3.*

---

## 7. Reasoning about call overhead with a pre-1.17 stack-ABI model

**The problem:** The model refuses to factor out a small helper "to avoid call overhead," or inlines by
hand citing stack-spill cost. Since Go 1.17 arguments and results pass in **registers**, a change that
"has shown about a 5% performance improvement … and reduction in binary sizes of around 2% for amd64"
([Go 1.17](https://go.dev/blog/go1.17)). A small call is a few register moves, not a frame setup.

```go
// WRONG mindset — "inline this by hand, the call to a 2-arg helper is expensive"

// RIGHT — small focused functions are cheap (register ABI) and inline well;
//         let the compiler decide (go-perf-inlining), keep the code readable
func clamp(x, hi int) int { // args in registers, no stack spill
	if x > hi {
		return hi
	}
	return x
}
```

*Source: [Go 1.17](https://go.dev/blog/go1.17). Depth: SKILL §5. Routes: `go-perf-inlining`.*

---

## 8. Benchmarking atomics under `-race`

**The problem:** The model measures `sync/atomic` or `atomic.Int64` performance in a `-race` build and
reports the number. Atomic intrinsics are **disabled under the race detector** ("Note: these are
disabled by flag_race", `intrinsics.go` L1298), so the race build pays a real function call where the
production build emits a `LOCK`-prefixed instruction — the benchmark measures the wrong thing.

```sh
# WRONG — race build, atomic intrinsics disabled, numbers are not production
go test -race -bench=BenchmarkCounter

# RIGHT — benchmark the production lowering (no -race); use -race for correctness runs only
go test -bench=BenchmarkCounter -count=10
```

*Source: `intrinsics.go` L1298. Depth: SKILL §6. Routes: `go-perf-atomics-vs-locks`, `go-race-and-memory-model`.*

---

## 9. Keeping a hot call interface-typed when the concrete type is knowable

**The problem:** The model passes a concrete value as an interface through a hot path "for flexibility."
The interface call is indirect through the itable and **blocks inlining**. When the concrete type is
statically provable the compiler devirtualizes — "converts indirect calls on interface values whose
type can be determined statically into direct calls to the concrete method (which often enables
inlining)" ([PGO blog](https://go.dev/blog/pgo)) — but only if you let the type stay visible.

```go
// WRONG — hot loop calls through an interface the compiler can't resolve
func read(rs []io.Reader, buf []byte) {
	for _, r := range rs {
		r.Read(buf)
	}
}

// RIGHT — keep the concrete type on the hot path so the call devirtualizes (and inlines);
//         or, when one type dominates at runtime, let PGO add the type guard (go-perf-pgo)
func read(fs []*os.File, buf []byte) {
	for _, f := range fs {
		f.Read(buf)
	}
}
```

*Source: [PGO blog](https://go.dev/blog/pgo). Depth: SKILL §7. Routes: `go-perf-pgo`.*

---

## 10. Writing assembly where an intrinsic already exists

**The problem:** The model drops to Plan 9 assembly (or `cgo`) for popcount, byte-swap, or a rotate —
work the compiler already lowers to one instruction. Assembly is unportable, unchecked by escape
analysis, and defeats inlining. Reserve it for vectorization with no intrinsic (→ `go-perf-simd`).

```text
# WRONG — hand-written POPCNT assembly stub + //go:noescape decl
//go:noescape
func popcnt(x uint64) int   // + a .s file per arch

# RIGHT — the intrinsic is already one instruction on every arch that has it
bits.OnesCount64(x)
# verify: go build -gcflags=-S | grep POPCNT  (a POPCNT, not a CALL)
```

*Source: [math/bits](https://pkg.go.dev/math/bits); `intrinsics.go` L1202. Depth: SKILL §8. Routes: `go-perf-simd`.*
