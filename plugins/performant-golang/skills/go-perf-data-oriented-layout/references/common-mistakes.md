# Common Data-Oriented Layout Mistakes
## Contents

- [1. Defaulting to Array-of-Structs when the loop reads one field](#1-defaulting-to-array-of-structs-when-the-loop-reads-one-field)
- [2. A \[\]T of small values you iterate](#2-a-t-of-small-values-you-iterate)
- [3. A pointer-linked list/tree on the hot path](#3-a-pointer-linked-listtree-on-the-hot-path)
- [4. Index-encoding a graph with no evidence the GC is the cost](#4-index-encoding-a-graph-with-no-evidence-the-gc-is-the-cost)
- [5. container/list (or container/ring) on a hot path](#5-containerlist-or-containerring-on-a-hot-path)
- [6. Holding a T into a slice across an append](#6-holding-a-t-into-a-slice-across-an-append)
- [7. Assuming a precomputed lookup table is always a win](#7-assuming-a-precomputed-lookup-table-is-always-a-win)
- [8. Choosing SoA when the loop reads most fields of each element](#8-choosing-soa-when-the-loop-reads-most-fields-of-each-element)


Layout anti-patterns in LLM-generated Go performance work — the recurring failures in *how data is
arranged for the cache and the GC*, not how it's computed. Each has a wrong/right contrast and a
primary-source citation. The skill (`go-perf-data-oriented-layout`) owns the SoA-vs-AoS / `[]T`-vs-`[]*T`
/ indices-as-pointers decision layer; this file holds the depth on the recurring failures. RIGHT
examples build clean under `gofmt` and `go vet` on Go 1.26. Field *padding within* a struct lives in
`go-perf-struct-layout`; the noscan-span mechanics live in `go-perf-allocator-internals`; the
should-I gate lives in `go-perf-methodology`.

---

## 1. Defaulting to Array-of-Structs when the loop reads one field

**The problem:** A wide struct is iterated field-wise, but stored as `[]Struct`, so every pass drags
all the cold fields through cache. SoA wins "in proportion to the cold bytes you stop dragging" — for
a 128-byte record summed on one field, ~1.7× on a 5950X (Go 1.26). go-perfbook frames the choice as
"SOA vs AOS layouts: row-major vs. column major" ([go-perfbook](https://github.com/dgryski/go-perfbook)).

```go
// WRONG — one-field sum pulls 128 bytes/elem through cache; only 8 are used
type Body struct {
	Mass float64
	_    [15]float64 // position, velocity, color, ... cold here
}

func totalMass(bs []Body) float64 {
	var m float64
	for i := range bs {
		m += bs[i].Mass
	}
	return m
}

// RIGHT — pack the hot field; the loop streams one tight []float64
func totalMass(mass []float64) float64 {
	var m float64
	for _, x := range mass {
		m += x
	}
	return m
}
```

*Source: [go-perfbook](https://github.com/dgryski/go-perfbook). Depth: SKILL §2.*

---

## 2. A `[]*T` of small values you iterate

**The problem:** The model stores a collection as `[]*Account` "to avoid copying." Each element is a
separate heap object reached by an indirection (random-access misses) **and** a pointer the GC must
scan. The GC Guide: "More pointers means more GC work, because at minimum the GC needs to visit all
the pointers in the program" ([GC Guide](https://go.dev/doc/gc-guide)).

```go
type Account struct {
	Balance int64
	ID      int64
}

// WRONG — scattered heap objects; the slice is full of scanned pointers
func total(as []*Account) int64 {
	var t int64
	for _, a := range as {
		t += a.Balance
	}
	return t
}

// RIGHT — contiguous values; pointer-free Account makes []Account a noscan span
func total(as []Account) int64 {
	var t int64
	for i := range as {
		t += as[i].Balance
	}
	return t
}
```

*Source: [GC Guide](https://go.dev/doc/gc-guide). Depth: SKILL §3. Routes: `go-perf-allocator-internals`.*

---

## 3. A pointer-linked list/tree on the hot path

**The problem:** A graph is built from `*Node` links, so every node is a heap allocation, every link
is a GC-scanned pointer, and traversal is a chain of cache misses. The GC Guide recommends the index
form directly: "using indices into a[n] slice, for example, instead of pointers, can aid in reducing
GC costs" ([GC Guide](https://go.dev/doc/gc-guide)).

```go
// WRONG — pointer tree: per-node alloc, scanned pointers, random-access traversal
type NodeP struct {
	Val         int64
	Left, Right *NodeP
}

// RIGHT — all nodes in one noscan []Node; int32 links (-1 == nil) also halve link size
type Node struct {
	Val         int64
	Left, Right int32
}

type Tree struct{ nodes []Node }

func (t *Tree) add(v int64) int32 {
	t.nodes = append(t.nodes, Node{Val: v, Left: -1, Right: -1})
	return int32(len(t.nodes) - 1)
}
```

*Source: [GC Guide](https://go.dev/doc/gc-guide). Depth: SKILL §4.*

---

## 4. Index-encoding a graph with no evidence the GC is the cost

**The problem:** Having learned "indices beat pointers," the model rewrites every small struct into
index form, sacrificing type-safety for a win that never existed — the loop was never GC- or
cache-bound. The GC Guide gates the technique: it "is only worth doing if it's clear that the object
graph is complex and the GC is spending a lot of time marking and scanning"
([GC Guide](https://go.dev/doc/gc-guide)).

```text
# WRONG — convert a 200-element config tree to int32 indices "for performance"
#   (built once at startup, never on the hot path; GC time ≈ 0)

# RIGHT — confirm the graph is large AND the GC is mark/scan-bound first
GODEBUG=gctrace=1 ./app          # is GC CPU actually high?
go tool pprof http://host/debug/pprof/heap   # is this graph the live-heap / scan cost?
#   → only then trade *T for int32 handles
```

*Source: [GC Guide](https://go.dev/doc/gc-guide). Depth: SKILL §4. Routes: `go-perf-methodology`.*

---

## 5. `container/list` (or `container/ring`) on a hot path

**The problem:** The model reaches for `container/list` for a queue or LRU. Every element is a
heap-allocated `*Element` holding an `interface{}` value (boxing), and traversal chases pointers — the
opposite of what the cache wants: "caches prefer the predictable access of scanning a slice to the
effectively random access of chasing a pointer" ([go-perfbook](https://github.com/dgryski/go-perfbook)).

```go
// WRONG — per-node alloc + interface boxing + pointer chasing
import "container/list"

q := list.New()
q.PushBack(int64(42)) // 42 escapes into an interface, node heap-allocated

// RIGHT — slice-backed ring buffer: contiguous, pointer-free, zero per-op alloc
type Ring struct {
	buf        []int64
	head, tail int
}

func (r *Ring) push(v int64) { r.buf = append(r.buf, v) }
```

*Source: [go-perfbook](https://github.com/dgryski/go-perfbook). Depth: SKILL §5. Routes: `go-perf-slices`.*

---

## 6. Holding a `*T` into a slice across an append

**The problem:** Using a slab/arena but caching the `*Node` a handle resolves to, then appending — a
`growslice` moves the backing array and the cached pointer now dangles into freed memory. The index
handle survives the move; the pointer does not.

```go
// WRONG — p dangles if alloc() triggers a growslice
p := slab.get(h)
child := slab.alloc(Node{Val: 1}) // backing array may move here
p.Left = child                    // writing through a stale pointer

// RIGHT — resolve the handle AFTER the last append; keep int32, not *Node
child := slab.alloc(Node{Val: 1})
slab.get(h).Left = child // fresh resolve into the current backing array
```

*Source: slice-grow semantics, [go-perfbook](https://github.com/dgryski/go-perfbook). Depth: SKILL §5. Routes: `go-perf-slices`, `go-slices-and-maps`.*

---

## 7. Assuming a precomputed lookup table is always a win

**The problem:** The model adds a big precomputed table to "avoid recomputing," but the table lives in
cold memory, so each access is a cache miss costing more than the arithmetic it replaced.
go-perfbook: "It's very easy for lookup tables to be 'far away' in memory (and therefore expensive to
access) making it faster to just recompute a value every time it's needed"
([go-perfbook](https://github.com/dgryski/go-perfbook)).

```go
// WRONG — 64 KB table touched at random; every lookup is a likely cache miss
var squares [8192]int32 // far away in memory on a sparse access pattern

func f(i int32) int32 { return squares[i] }

// RIGHT — recompute; an integer multiply is cheaper than a DRAM miss
func f(i int32) int32 { return i * i }
```

Measure both — a small, densely-accessed table that stays in L1 still wins; the rule is "don't assume."

*Source: [go-perfbook](https://github.com/dgryski/go-perfbook). Depth: SKILL §6.*

---

## 8. Choosing SoA when the loop reads most fields of each element

**The problem:** Over-applying SoA. If the hot loop reads *all* (or most) fields of each element, SoA
splits one cache-resident struct across N distant arrays — N streams instead of one — and the natural
grouping is lost for no gain. SoA pays off in proportion to the *cold* bytes skipped; reading every
field skips none.

```go
// WRONG — SoA when every field is used per iteration: N separate streams, worse locality
func step(x, y, vx, vy []float64) {
	for i := range x {
		x[i] += vx[i] // touches 4 distant arrays per element
		y[i] += vy[i]
	}
}

// RIGHT — AoS keeps each element's fields on the same cache line when all are used
type P struct{ X, Y, VX, VY float64 }

func step(ps []P) {
	for i := range ps {
		ps[i].X += ps[i].VX // one contiguous stream
		ps[i].Y += ps[i].VY
	}
}
```

*Source: [go-perfbook](https://github.com/dgryski/go-perfbook) (SoA vs AoS: "do you need another X or do you need a Y?"). Depth: SKILL §2.*
