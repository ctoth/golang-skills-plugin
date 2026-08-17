# Common Allocator-Internals Mistakes
## Contents

- [1. Treating allocs/op as the whole cost](#1-treating-allocsop-as-the-whole-cost)
- [2. Trusting unsafe.Sizeof as the allocated size](#2-trusting-unsafesizeof-as-the-allocated-size)
- [3. Adding a pointer field to a hot, long-lived struct](#3-adding-a-pointer-field-to-a-hot-long-lived-struct)
- [4. Assuming small objects are tiny-packed regardless of contents](#4-assuming-small-objects-are-tiny-packed-regardless-of-contents)
- [5. Believing "many small allocs" ≈ "one big alloc"](#5-believing-many-small-allocs-one-big-alloc)
- [6. Reaching for GOGC/GOMEMLIMIT before cutting allocation rate](#6-reaching-for-gogcgomemlimit-before-cutting-allocation-rate)
- [7. Forgetting that large objects bypass the per-P cache](#7-forgetting-that-large-objects-bypass-the-per-p-cache)


Allocator anti-patterns in LLM-generated Go performance work — the failures that survive even after
"removing allocations," because the model reasons in `allocs/op` instead of *size class × scannable
bytes × allocation rate*. Each has a wrong/right contrast and a primary-source citation, mostly into
the Go runtime tree. RIGHT examples build clean under `gofmt`, `go vet`, and `go test` on Go 1.26.
*Whether* a value escapes lives in `go-perf-escape-analysis`; field layout lives in
`go-perf-struct-layout`; GC knobs live in `go-perf-gc-tuning`.

---

## 1. Treating `allocs/op` as the whole cost

**The problem:** The model removes one allocation, sees `allocs/op` drop 2→1, and declares victory —
but the remaining alloc is a 32 KB pointer-bearing buffer that the GC re-scans every cycle. The
allocation *count* is the cheap part: the small-object fast path is a lock-free per-P bump/bitmap scan
([`malloc.go:27-33`](https://github.com/golang/go/blob/master/src/runtime/malloc.go)). The real cost
is size class (bytes) and scannability (recurring GC work).

```text
# WRONG — "down to 1 alloc/op, done."
BenchmarkEncode-8   1 allocs/op   # but that 1 alloc is a 32KB []*Record (scannable, class 67)

# RIGHT — read the heap profile in bytes, and check scannability
go test -bench=Encode -benchmem
go tool pprof -alloc_space ./bench.test mem.prof   # bytes allocated, not just count
#   → the survivor is large AND scannable; that, not the count, is the cost
```

*Source: [`malloc.go:11-13,27-33`](https://github.com/golang/go/blob/master/src/runtime/malloc.go);
[GC Guide](https://go.dev/doc/gc-guide) (cost ∝ live heap × per-byte scan). Depth: SKILL §1, §5.*

---

## 2. Trusting `unsafe.Sizeof` as the allocated size

**The problem:** The model shrinks a struct from 40 to 36 bytes and claims a memory win. Both round
**up** to the same size class (class 5, 48 bytes), so the heap footprint is identical. "Small
allocation sizes … are rounded to one of about 70 size classes"
([`malloc.go:11-13`](https://github.com/golang/go/blob/master/src/runtime/malloc.go)); the class sizes
are `8, 16, 24, 32, 48, 64, …` ([`sizeclasses.go:98`](https://github.com/golang/go/blob/master/src/internal/runtime/gc/sizeclasses.go)).

```go
// WRONG — "I shrank it from 40 to 36 bytes, that saves memory"
//   40 and 36 both allocate from class 5 (48 bytes). Zero saved.

// RIGHT — only a class-crossing shrink saves bytes
type T struct { // unsafe.Sizeof == 32 → class 4 (32B), exact fit
	a, b, c, d int64
}
// going from 40B (class 5, 48B slot) to 32B (class 4, 32B slot) saves a real 16B/object
```

*Source: [`sizeclasses.go:6-24,98`](https://github.com/golang/go/blob/master/src/internal/runtime/gc/sizeclasses.go).
Depth: SKILL §2.*

---

## 3. Adding a pointer field to a hot, long-lived struct

**The problem:** The model adds a `*Parent` or `string` back-reference to a node type held in a large
slice. That flips every element from a **noscan** span to a **scan** span — the GC now walks the whole
array each cycle. "The noscan spanClass contains only noscan objects, which do not contain pointers
and thus do not need to be scanned by the garbage collector"
([`mheap.go` spanClass doc](https://github.com/golang/go/blob/master/src/runtime/mheap.go)); "using
indices into a slice … instead of pointers, can aid in reducing GC costs"
([GC Guide](https://go.dev/doc/gc-guide)).

```go
// WRONG — every Node now scannable; GC walks all 1e6 of them each cycle
type Node struct { Value int64; Parent *Node }

// RIGHT — index into a backing slice; Node is pointer-free → noscan, GC skips it
type Node struct { Value int64; Parent int32 } // -1 == none
nodes := make([]Node, 0, 1_000_000)
```

*Source: [`mheap.go`](https://github.com/golang/go/blob/master/src/runtime/mheap.go);
[GC Guide](https://go.dev/doc/gc-guide). Depth: SKILL §4.*

---

## 4. Assuming small objects are tiny-packed regardless of contents

**The problem:** The model assumes any sub-16-byte object is coalesced by the tiny allocator. The tiny
allocator only packs **pointer-free** subobjects: "The subobjects must be noscan (don't have
pointers)" ([`malloc.go:1228-1230`](https://github.com/golang/go/blob/master/src/runtime/malloc.go)),
block size 16 (`TinySize = 16`,
[`sizeclasses.go:94`](https://github.com/golang/go/blob/master/src/internal/runtime/gc/sizeclasses.go)).
A 12-byte struct with a pointer takes a full class slot and is scannable.

```go
// WRONG — "it's 12 bytes, the tiny allocator will pack several together"
type pair struct { n int32; p *T } // has a pointer → NOT tiny-packed, scannable

// RIGHT — pointer-free sub-16B values are tiny-packed (small strings, scalars, small []byte)
//   ~12% fewer allocs / ~20% less heap on a json benchmark (malloc.go:1249-1252)
b := make([]byte, 8) // noscan, eligible for tiny packing
```

*Source: [`malloc.go:1226-1252`](https://github.com/golang/go/blob/master/src/runtime/malloc.go).
Depth: SKILL §3.*

---

## 5. Believing "many small allocs" ≈ "one big alloc"

**The problem:** The model treats `1000` small node allocations as equivalent to one 1000-element
buffer. They differ on two axes: each small object pays its own size-class rounding waste (a 24-byte
node in a 24-byte class still incurs tail waste —
[`sizeclasses.go:9`](https://github.com/golang/go/blob/master/src/internal/runtime/gc/sizeclasses.go)),
and if scannable, each is walked individually by the GC. One contiguous noscan slice is one object the
GC skips entirely.

```go
// WRONG — 1e6 individually-allocated, pointer-linked nodes (scannable, fragmented)
list := container.New() // per-node alloc + interface boxing + scan

// RIGHT — one backing slice; contiguous, one GC object, noscan if elements are pointer-free
nodes := make([]Node, 1_000_000) // Node = {int64; int32 index}
```

*Source: [`sizeclasses.go`](https://github.com/golang/go/blob/master/src/internal/runtime/gc/sizeclasses.go);
[GC Guide](https://go.dev/doc/gc-guide). Depth: SKILL §5. Layout → `go-perf-data-oriented-layout`.*

---

## 6. Reaching for `GOGC`/`GOMEMLIMIT` before cutting allocation rate

**The problem:** GC overhead shows up in `gctrace`, so the model raises `GOGC` to run the collector
less often. That trades latency for memory and treats the symptom. "GC CPU costs are largely
determined by allocation rate and the cost per byte to scan memory"
([GC Guide](https://go.dev/doc/gc-guide)) — the lever is *allocation rate × scannable bytes*, not the
trigger threshold.

```text
# WRONG — GOGC=400 to "reduce GC overhead"  (now uses 4x memory, OOM risk, tail unchanged)

# RIGHT — attack the rate and scannability first
#   1. heap profile -alloc_space → what allocates most bytes/sec
#   2. make hot structs pointer-free (noscan) and pool reusable buffers
#   3. only then consider GOGC/GOMEMLIMIT  → go-perf-gc-tuning
```

*Source: [GC Guide](https://go.dev/doc/gc-guide). Depth: SKILL §5. Knobs → `go-perf-gc-tuning`;
reuse → `go-perf-sync-pool`.*

---

## 7. Forgetting that large objects bypass the per-P cache

**The problem:** The model expects every allocation to hit the cheap lock-free path. Objects over
32 KB (`MaxSmallSize = 32768`,
[`sizeclasses.go:86`](https://github.com/golang/go/blob/master/src/internal/runtime/gc/sizeclasses.go))
go straight to the `mheap`: "Allocating and freeing a large object uses the mheap directly, bypassing
the mcache and mcentral" ([`malloc.go:62-63`](https://github.com/golang/go/blob/master/src/runtime/malloc.go)).
A loop that allocates 64 KB scratch buffers pays the heap path (and possibly the OS) each time.

```go
// WRONG — fresh 64KB buffer per call; each is a large alloc straight to mheap
func process(r io.Reader) { buf := make([]byte, 64<<10); _ = buf /* ... */ }

// RIGHT — reuse the large buffer (pool or caller-owned) to avoid the mheap path per call
var bufPool = sync.Pool{New: func() any { b := make([]byte, 64<<10); return &b }}
```

*Source: [`malloc.go:44-47,62-63`](https://github.com/golang/go/blob/master/src/runtime/malloc.go);
[`sizeclasses.go:86`](https://github.com/golang/go/blob/master/src/internal/runtime/gc/sizeclasses.go).
Depth: SKILL §1. Pooling → `go-perf-sync-pool`.*
