# Common Struct-Layout Mistakes
## Contents

- [1. Interleaving small and large fields, leaving padding bloat](#1-interleaving-small-and-large-fields-leaving-padding-bloat)
- [2. Guessing the size instead of measuring with unsafe.Sizeof](#2-guessing-the-size-instead-of-measuring-with-unsafesizeof)
- [3. Not running fieldalignment — computing padding by hand (and getting it wrong)](#3-not-running-fieldalignment-computing-padding-by-hand-and-getting-it-wrong)
- [4. Running -fix and skipping the tests (offsets changed)](#4-running--fix-and-skipping-the-tests-offsets-changed)
- [5. Reordering a cold/rare struct for size, at the cost of readability](#5-reordering-a-coldrare-struct-for-size-at-the-cost-of-readability)
- [6. Not knowing pointer-free structs skip GC scanning](#6-not-knowing-pointer-free-structs-skip-gc-scanning)
- [7. Confusing Sizeof of a header with the data it points to](#7-confusing-sizeof-of-a-header-with-the-data-it-points-to)
- [8. Blindly packing a concurrently-written struct (causing false sharing)](#8-blindly-packing-a-concurrently-written-struct-causing-false-sharing)
- [9. Assuming small structs never heap-allocate or never cost cache](#9-assuming-small-structs-never-heap-allocate-or-never-cost-cache)


Struct-layout anti-patterns in LLM-generated Go — wasted padding, guessed sizes, missed
pointer-free wins, and reordering applied where it shouldn't be. Each has a wrong/right contrast
and a primary-source citation. The skill (`go-perf-struct-layout`) owns the decision layer; this
file holds the recurring failures. All numbers are measured under `go1.26.0`; RIGHT examples build
clean under `gofmt`, `go vet`, and `go test` on Go 1.26. Struct *correctness/idiom* lives in
`go-naming-and-style`; GC scan-span mechanics live in `go-perf-allocator-internals`.

---

## 1. Interleaving small and large fields, leaving padding bloat

**The problem:** The model writes fields in "logical" order — a flag, an id, a flag, a count — and
each small field forces padding before the next aligned field. A field of alignment `a` "must start
at an offset that is a multiple of `a`," and the struct size rounds "up to a multiple of the largest
element" ([Padding is hard](https://dave.cheney.net/2015/10/09/padding-is-hard)).

```go
// WRONG — 40 bytes (measured); 21 of them are padding
type Event struct {
	flag    bool    // 0
	id      uint64  // 8   (7 pad after flag)
	enabled bool    // 16
	count   uint32  // 20
	ratio   float64 // 24  (pad to align float64)
	active  bool    // 32  (7 trailing pad → 40)
}

// RIGHT — 24 bytes (measured); largest alignment first, the holes collapse
type Event struct {
	id      uint64  // 0
	ratio   float64 // 8
	count   uint32  // 16
	flag    bool    // 20
	enabled bool    // 21
	active  bool    // 22  (1 trailing pad → 24)
}
```

A 40% reduction with no field changed. *Source: [Padding is hard](https://dave.cheney.net/2015/10/09/padding-is-hard); [Go spec](https://go.dev/ref/spec#Size_and_alignment_guarantees). Depth: SKILL §2.*

---

## 2. Guessing the size instead of measuring with `unsafe.Sizeof`

**The problem:** The model claims "this struct is 24 bytes" by adding field sizes in its head — and
omits the padding. `unsafe.Sizeof` "for a struct … includes any padding introduced by field
alignment," and it is a compile-time constant, so measuring is free ([unsafe](https://pkg.go.dev/unsafe#Sizeof)).

```go
// WRONG — "bool + int64 + bool = 10 bytes" (ignores alignment)
type T struct { a bool; b int64; c bool }
// actual: 24 bytes

// RIGHT — let the compiler tell you, and see the holes with Offsetof
fmt.Println(unsafe.Sizeof(T{}))      // 24
fmt.Println(unsafe.Offsetof(T{}.b))  // 8  ← 7-byte hole after a
```

*Source: [unsafe](https://pkg.go.dev/unsafe#Sizeof), [unsafe#Offsetof](https://pkg.go.dev/unsafe#Offsetof). Depth: SKILL §4.*

---

## 3. Not running `fieldalignment` — computing padding by hand (and getting it wrong)

**The problem:** The model reasons about offsets manually instead of running the tool that does it
exactly and rewrites the struct. `fieldalignment` "finds structs that would use less memory if their
fields were sorted … and provides a suggested edit with the most compact order"
([fieldalignment](https://pkg.go.dev/golang.org/x/tools/go/analysis/passes/fieldalignment)).

```sh
# WRONG — hand-counting padding in review comments

# RIGHT — install the standalone analyzer and let -fix rewrite it
go install golang.org/x/tools/go/analysis/passes/fieldalignment/cmd/fieldalignment@latest
fieldalignment ./...        # e.g. "s.go:3:10: struct of size 40 could be 24"
fieldalignment -fix ./...   # reorders fields largest-first; then run your tests
```

It is *not* in `vet`/`gopls` because its findings "very rarely indicate a significant problem" — so
it must be installed and run on purpose ([fieldalignment](https://pkg.go.dev/golang.org/x/tools/go/analysis/passes/fieldalignment)).
*Depth: SKILL §3.*

---

## 4. Running `-fix` and skipping the tests (offsets changed)

**The problem:** The model accepts `fieldalignment -fix` blindly. Reordering is size-safe but
changes binary field offsets — breaking `unsafe.Offsetof`-based code, `cgo` structs, `encoding/binary`
over the struct, and reflection that assumes a field order.

```go
// WRONG — -fix reorders, but this code assumed the old layout
//   binary.Read(r, binary.LittleEndian, &header)  // wire format depends on field order!

// RIGHT — reorder only structs with no layout dependency, then re-run tests
//   - pure in-memory structs: safe to -fix
//   - wire/cgo/unsafe structs: leave the order, it is a contract, not a hint
```

*Source: [fieldalignment](https://pkg.go.dev/golang.org/x/tools/go/analysis/passes/fieldalignment). Depth: SKILL §3.*

---

## 5. Reordering a cold/rare struct for size, at the cost of readability

**The problem:** The model "optimizes" every struct's layout, including config structs built once at
startup, trading the readable grouping of related fields for bytes that never matter. Layout is a
performance lever only where the struct is hot and numerous.

```go
// WRONG — scrambling a once-per-process config struct to save 8 bytes
type Config struct { // reordered to compact, now unreadable, allocated exactly once
	maxConns int64; timeout int64; tlsEnabled bool; debug bool; name string
}

// RIGHT — keep the order that reads best on a cold struct; gate reordering on a measured win
type Config struct {
	Name       string
	MaxConns   int64
	Timeout    time.Duration
	TLSEnabled bool
	Debug      bool
}
```

The "should I shrink this?" decision is `go-perf-methodology`'s — reorder when a profile or alloc
count says the footprint matters, not reflexively. *Depth: SKILL §5; routes to `go-perf-methodology`.*

---

## 6. Not knowing pointer-free structs skip GC scanning

**The problem:** The model keeps a `*T` field (or a `string`/slice) in a hot struct without realizing
the GC must then scan it every cycle. `fieldalignment` reports "pointer bytes": `struct{ uint32;
string }` "have 16 pointer bytes because the garbage collector has to scan up through the string's
inner pointer," vs `struct{ string; uint32 }` with "8" ([fieldalignment](https://pkg.go.dev/golang.org/x/tools/go/analysis/passes/fieldalignment)).

```go
// WRONG — pointer in a hot, numerous struct → GC scans every element every cycle
type Node struct { val int64; next *Node }  // []Node lives in a scanned span

// RIGHT — pointer-free struct (index into a slab) → allocated in a no-scan span
type Node struct { val int64; next uint32 } // 0 = nil; GC never walks []Node
```

Removing pointers (not merely reordering) is what removes scan work. *Depth: SKILL §6; routes to `go-perf-allocator-internals`.*

---

## 7. Confusing `Sizeof` of a header with the data it points to

**The problem:** The model computes `unsafe.Sizeof(s)` on a slice/string/map and reports it as the
memory used, missing the backing array. `Sizeof` "does not include any memory possibly referenced by
x. For instance, if x is a slice, Sizeof returns the size of the slice descriptor"
([unsafe](https://pkg.go.dev/unsafe#Sizeof)).

```go
// WRONG — "this slice uses 24 bytes" for a 1M-element []int64
fmt.Println(unsafe.Sizeof(big)) // 24 — that's just ptr+len+cap

// RIGHT — header is fixed; the data is len*elem
total := unsafe.Sizeof(big) + uintptr(cap(big))*unsafe.Sizeof(big[0])
```

*Source: [unsafe](https://pkg.go.dev/unsafe#Sizeof). Depth: SKILL §4.*

---

## 8. Blindly packing a concurrently-written struct (causing false sharing)

**The problem:** The model applies "most compact order" to a struct whose fields are written by
different goroutines, packing two hot counters onto one 64-byte cache line — every write by one core
invalidates the other's line. `fieldalignment` itself warns: "the most compact order is not always
the most efficient … two variables each updated by its own goroutine [may] occupy the same CPU cache
line … 'false sharing'" ([fieldalignment](https://pkg.go.dev/golang.org/x/tools/go/analysis/passes/fieldalignment)).

```go
// WRONG — compact, but hitA and hitB are written by different goroutines → false sharing
type Stats struct { hitA atomic.Int64; hitB atomic.Int64 } // same cache line

// RIGHT — SEPARATE the hot fields onto distinct cache lines (the inverse of compacting)
type Stats struct {
	hitA atomic.Int64
	_    cpu.CacheLinePad // golang.org/x/sys/cpu
	hitB atomic.Int64
}
```

This is the one case where you deliberately *add* padding. *Source: [fieldalignment](https://pkg.go.dev/golang.org/x/tools/go/analysis/passes/fieldalignment). Depth: SKILL §6; routes to `go-perf-false-sharing`.*

---

## 9. Assuming small structs never heap-allocate or never cost cache

**The problem:** The model treats struct size as cosmetic, assuming "small structs are free." Size
decides cache footprint and size class: a 64-byte cache line holds two 24-byte structs but only one
40-byte one, so an oversized struct halves effective cache density on a `[]T` iteration, and a larger
struct may land in a larger allocator size class.

```go
// WRONG — "it's just a struct, order doesn't matter" on a slice iterated millions of times
type Particle struct { alive bool; x, y, z float64; id uint32; visible bool } // 40 bytes

// RIGHT — shrink it; more elements per cache line on the hot iteration
type Particle struct { x, y, z float64; id uint32; alive, visible bool } // 32 bytes
```

*Source: [Padding is hard](https://dave.cheney.net/2015/10/09/padding-is-hard); size-class depth in `go-perf-allocator-internals`. Depth: SKILL §5.*
