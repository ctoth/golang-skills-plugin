# Common Map Performance Mistakes
## Contents

- [1. No prealloc when the final size is known](#1-no-prealloc-when-the-final-size-is-known)
- [2. Assuming delete frees memory](#2-assuming-delete-frees-memory)
- [3. Re-make-ing a map you refill every cycle instead of clear](#3-re-make-ing-a-map-you-refill-every-cycle-instead-of-clear)
- [4. map\[K\]bool for a set](#4-mapkbool-for-a-set)
- [5. Keying a hot map on a large string, array, or struct](#5-keying-a-hot-map-on-a-large-string-array-or-struct)
- [6. A map where a switch or sorted slice wins (small N)](#6-a-map-where-a-switch-or-sorted-slice-wins-small-n)
- [7. Pointer-heavy key/element types in a large, long-lived map](#7-pointer-heavy-keyelement-types-in-a-large-long-lived-map)
- [8. Quoting the 60% microbenchmark figure as the app-level win](#8-quoting-the-60-microbenchmark-figure-as-the-app-level-win)


Map performance anti-patterns in LLM-generated Go — sizing, key choice, memory reclamation, and
map-vs-slice errors. Each has a wrong/right contrast and a primary-source citation. The skill
(`go-perf-maps`) owns the performance layer; map *correctness* (nil-map panic, iteration order,
`maps.Clone`) is **`go-slices-and-maps`**. RIGHT examples build clean under `gofmt`, `go vet`, and
`go test` on Go 1.26. Source-file citations refer to the Go tree under `src/internal/runtime/maps/`
(the Swiss Tables implementation introduced in Go 1.24).

---

## 1. No prealloc when the final size is known

**The problem:** Building a map from a slice of known length without a size hint forces the map to
grow and reinsert its entries repeatedly as it fills. `make(map[K]V, n)` sizes the directory once —
`NewMap` "Set[s] initial capacity to hold hint entries without growing in the average case"
(`src/internal/runtime/maps/map.go` `NewMap`).

```go
// WRONG — grows + reinserts as it fills past each table's load factor.
func index(rows []Row) map[string]Row {
	m := make(map[string]Row)
	for _, r := range rows {
		m[r.ID] = r
	}
	return m
}

// RIGHT — one allocation sized for the whole input.
func index(rows []Row) map[string]Row {
	m := make(map[string]Row, len(rows))
	for _, r := range rows {
		m[r.ID] = r
	}
	return m
}
```

*Source: `src/internal/runtime/maps/map.go` `NewMap`. Depth: SKILL §2.*

---

## 2. Assuming `delete` frees memory

**The problem:** Deleting entries does not return the backing storage. Deletion marks slots empty or
leaves tombstones that are "only completely cleared during grow" (`src/internal/runtime/maps/map.go`
header) — there is no shrink path, the still-open
[golang/go#20135 "runtime: shrink map as elements are deleted"](https://github.com/golang/go/issues/20135).
A map that peaked at 1M entries stays resident at that size after deletes.

```go
// WRONG — "I deleted everything, so the memory is back." It is not.
for k := range cache {
	delete(cache, k)
}
// cache still holds the directory + tables sized for the peak.

// RIGHT — drop the reference; the GC reclaims the old backing store.
cache = make(map[string]Entry)
```

*Source: [golang/go#20135](https://github.com/golang/go/issues/20135);
`src/internal/runtime/maps/map.go`. Depth: SKILL §4.*

---

## 3. Re-`make`-ing a map you refill every cycle instead of `clear`

**The problem:** When a map is emptied and refilled to a similar size each iteration, re-`make`-ing
throws away the backing storage and re-grows it from scratch. `clear(m)` "deletes all entries,
resulting in an empty map" ([builtin `clear`](https://pkg.go.dev/builtin#clear)) while **keeping** the
allocated tables — exactly what a refill loop wants. (Note: `clear` is the right tool to *reuse*, not
to *release*; see mistake 2.)

```go
// WRONG — new allocation + re-grow every tick.
for range ticker.C {
	seen := make(map[string]struct{}, 0)
	scan(seen)
}

// RIGHT — allocate once, clear-and-reuse; capacity is retained.
seen := make(map[string]struct{}, expected)
for range ticker.C {
	clear(seen)
	scan(seen)
}
```

*Source: [builtin `clear`](https://pkg.go.dev/builtin#clear) (Go 1.21);
`src/internal/runtime/maps/map.go` `Clear`. Depth: SKILL §4.*

---

## 4. `map[K]bool` for a set

**The problem:** A set needs only key presence, so the value type should be zero-width. `struct{}` "has
size zero" ([Go spec](https://go.dev/ref/spec#Size_and_alignment_guarantees)), so `map[K]struct{}`
stores no per-entry value bytes, whereas `map[K]bool` spends a byte per entry on a value you never
read — and invites the present-false-vs-absent ambiguity.

```go
// WRONG — a wasted value byte per entry; `seen[id]` conflates false and absent.
seen := map[string]bool{}
seen[id] = true

// RIGHT — zero value storage; membership via comma-ok.
seen := map[string]struct{}{}
seen[id] = struct{}{}
if _, ok := seen[id]; ok { /* ... */ }
```

*Source: [Go spec — Size and alignment guarantees](https://go.dev/ref/spec#Size_and_alignment_guarantees).
Depth: SKILL §5.*

---

## 5. Keying a hot map on a large string, array, or struct

**The problem:** Every lookup/insert/delete hashes the key and compares it. The runtime's fast-string
path adds a "quick equality test" only for keys "longer than 64 [bytes]" precisely because "string
hashing and equality might be expensive" (`src/internal/runtime/maps/runtime_faststr.go`); a big
array/struct key pays that cost on every op. Key on a short, fixed-width identifier when one exists.

```go
// WRONG — a 256-byte array key: hash + compare all 256 bytes every op.
type Key [256]byte
m := make(map[Key]Record)

// RIGHT — key on a small stable id (int or short fixed array);
// keep the heavy bytes in the value.
m := make(map[uint64]Record) // id hashes/compares in a couple of instructions
```

*Source: `src/internal/runtime/maps/runtime_faststr.go` (the 64-byte quick-equality threshold).
Depth: SKILL §3.*

---

## 6. A map where a `switch` or sorted slice wins (small N)

**The problem:** For a handful of keys, a map's hash + probe + scattered-memory access loses to a
branch-predictable, cache-friendly slice scan or a compiler-lowered `switch`; "it's very easy for
lookup tables to be far away in memory" ([go-perfbook](https://github.com/dgryski/go-perfbook)).

```go
// WRONG — a map literal consulted on a hot path for 3 fixed keys.
var method = map[string]int{"GET": 0, "POST": 1, "PUT": 2}
n := method[s]

// RIGHT — a switch (no hashing, no allocation) for a tiny fixed set;
// a sorted slice + slices.BinarySearch for a small mostly-static set.
var n int
switch s {
case "GET":
	n = 0
case "POST":
	n = 1
default:
	n = 2
}
```

*Source: [go-perfbook](https://github.com/dgryski/go-perfbook). Depth: SKILL §7.*

---

## 7. Pointer-heavy key/element types in a large, long-lived map

**The problem:** The GC scans map storage for pointers (the runtime tracks/clears pointers in slots on
delete — `typ.Key.Pointers()` in `src/internal/runtime/maps/map.go` `Delete`). A `map[string]*T` makes
every live entry GC work; a pointer-free `map[K]V` lands in storage the collector need not walk. For a
large, persistent map, store a value or an index instead of a `*T`.

```go
// WRONG — both the string header and the *T are pointers the GC must scan,
// on every cycle, for a map that stays resident.
m := make(map[string]*Record, 1<<20)

// RIGHT — pointer-free key and value: no GC scan of the map's backing arrays.
m := make(map[uint64]Record, 1<<20) // or map[uint64]int into a []Record arena
```

*Source: `src/internal/runtime/maps/map.go` `Delete` (pointer handling). Depth: SKILL §6; allocator
no-scan spans → `go-perf-allocator-internals`.*

---

## 8. Quoting the 60% microbenchmark figure as the app-level win

**The problem:** Swiss Tables (Go 1.24) makes "map operations … up to 60% faster than in Go 1.23" in
*microbenchmarks*, but "some edge cases do regress" and the "full application" figure is "a geometric
mean CPU time improvement of around 1.5%" ([Swiss Tables blog](https://go.dev/blog/swisstable)).
Quoting 60% as a whole-program expectation is wrong; and Swiss Tables did **not** change the
never-shrink behavior (mistake 2).

```text
# WRONG — "upgrading to 1.24 makes our service ~60% faster on map-heavy work."
# RIGHT — expect a low single-digit whole-program win (~1.5% geomean); A/B it
#         with GOEXPERIMENT=noswissmap vs default and benchstat before claiming.
```

*Source: [Swiss Tables blog](https://go.dev/blog/swisstable); [Go 1.24](https://go.dev/doc/go1.24).
Depth: SKILL §1.*
