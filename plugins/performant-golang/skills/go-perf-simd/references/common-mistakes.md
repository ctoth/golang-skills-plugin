# go-perf-simd — Common Mistakes

LLM-generated Go SIMD/assembly anti-patterns, each with a wrong/right contrast and a citation. SIMD is the **last** lever — most of these mistakes are "reached for SIMD too early or got the unsafe details wrong."

---

## 1. Reaching for SIMD before profiling proves the loop dominates

**Wrong:** "This pixel loop could be vectorized — let me write AVX assembly." (No profile; the loop may be 2% of runtime.)

**Right:** Confirm with a CPU profile that one tight, data-parallel loop dominates, then exhaust algorithm, SoA layout, and bounds-check elimination first. A 2× win on 5% of runtime is 2.5% total (Amdahl). The measure-first gate is **`go-perf-methodology`**; layout is **`go-perf-data-oriented-layout`**; BCE is **`go-perf-bounds-check-elimination`**.

> Order of operations: algorithm/data structure first, Go-specific tweaks second, `unsafe`/assembly last ([go-perfbook](https://github.com/dgryski/go-perfbook)).

---

## 2. Assuming Go autovectorizes like GCC/LLVM

**Wrong:** "Go's compiler will vectorize this `for` loop at `-O2`, so I don't need to do anything." (Go has no `-O2`, and its autovectorization is limited.)

**Right:** Expect scalar code from a scalar loop. If you need vector instructions, you must reach for `simd/archsimd` (experimental, §6) or hand assembly (§4) — the existence of the experimental package is itself the admission that Go source had no portable way to emit SIMD before it ([Go 1.26](https://go.dev/doc/go1.26)).

---

## 3. Treating the `simd/archsimd` API as stable

**Wrong:** `import "simd/archsimd"` in production code, pinned to method names, no experiment guard.

**Right:** Treat it as experimental and isolated behind a build tag and a scalar fallback. "The API is not yet considered stable" ([Go 1.26](https://go.dev/doc/go1.26)) and it is "not subject to the Go 1 compatibility promise" ([`simd/archsimd`](https://pkg.go.dev/simd/archsimd)). It was already renamed from `simd` to `simd/archsimd` mid-development ([#76473](https://github.com/golang/go/issues/76473)) — expect more breaking changes.

---

## 4. Forgetting `GOEXPERIMENT=simd` / assuming the package always exists

**Wrong:** `go build ./...` then surprise that `simd/archsimd` won't resolve.

**Right:** The package "only exists when building with the `GOEXPERIMENT=simd` environment variable set" ([`simd/archsimd`](https://pkg.go.dev/simd/archsimd)); build with `GOEXPERIMENT=simd go build ./...` and gate the file with `//go:build goexperiment.simd && amd64`. CI and every teammate must opt in too.

---

## 5. Assuming SIMD in Go is cross-platform

**Wrong:** Ship a `simd/archsimd` path and assume it runs on the arm64 build too.

**Right:** The experiment is amd64-only: "It is currently available on the amd64 architecture" and "the API [is] intentionally architecture-specific and thus non-portable" ([Go 1.26](https://go.dev/doc/go1.26)). Hand assembly is worse — one `.s` file per `GOARCH`, as `internal/bytealg` shows with `compare_amd64.s`, `compare_arm64.s`, `compare_ppc64x.s`, … ([bytealg](https://github.com/golang/go/tree/master/src/internal/bytealg)). Always keep a pure-Go fallback.

---

## 6. Putting `//go:noescape` on assembly that actually leaks a pointer

**Wrong:** Slapping `//go:noescape` on every asm stub "because it's faster," when the routine stashes an argument pointer somewhere that outlives the call.

**Right:** Only use it when the assembly genuinely does not let argument pointers escape. The directive "must be followed by a function declaration without a body … It specifies that the function does not allow any of the pointers passed as arguments to escape into the heap or into the values returned" ([cmd/compile](https://pkg.go.dev/cmd/compile)). The compiler *trusts* this for escape analysis — a false promise is silent memory corruption, not a compile error.

---

## 7. Writing the asm stub without a Go prototype or `go vet` check

**Wrong:** A bare `.s` file with hand-guessed argument offsets and no Go declaration.

**Right:** "Assembly functions should always be given Go prototypes, both to provide pointer information for the arguments and results and to let `go vet` check that the offsets … are correct" ([Go asm](https://go.dev/doc/asm)). The stdlib pattern is a Go stub (`//go:noescape func IndexByte(b []byte, c byte) int`) plus the per-arch `.s` implementation ([indexbyte_native.go](https://github.com/golang/go/blob/master/src/internal/bytealg/indexbyte_native.go)).

---

## 8. Forgetting that assembly bypasses bounds checks and the race detector

**Wrong:** "It's assembly, so it's correct and fast." Then an off-by-one in the loop tail reads out of bounds with no panic, and a data race inside the routine never trips `-race`.

**Right:** Know what you gave up: the assembler does no `[i]` range checking, and `-race` instruments compiled Go, not `.s` files. Keep the unsafe region tiny, fuzz it against the pure-Go fallback, and handle the vector-width remainder with an explicit scalar tail.

---

## 9. Hand-writing assembly where an intrinsic already exists

**Wrong:** A hand-rolled SSE popcount or bit-scan loop in `.s`.

**Right:** `math/bits` (`OnesCount`, `LeadingZeros`, `TrailingZeros`, `RotateLeft`) is already lowered to single CPU instructions by the compiler, and `GOAMD64=v3` unlocks newer instruction sets with zero assembly. Route both to **`go-perf-compiler-intrinsics`** before writing any `.s`.

---

## 10. Vectorizing an array-of-structs / tiny slice and losing

**Wrong:** Vectorizing a loop over `[]struct{X,Y,Z float64}` touching only `X`, or over a 12-element slice.

**Right:** SIMD wants contiguous lanes (struct-of-arrays) and arrays large enough to amortize setup and tail handling. AoS strides past cold fields so lanes don't load in one instruction; tiny slices lose to scalar code. Fix the layout first — **`go-perf-data-oriented-layout`**.
