# Common Slice and Map Mistakes
## Contents

- [1. append into a caller's shared slice mutates it](#1-append-into-a-callers-shared-slice-mutates-it)
- [2. A subslice retains a huge backing array (memory leak)](#2-a-subslice-retains-a-huge-backing-array-memory-leak)
- [3. Writing to a nil map panics](#3-writing-to-a-nil-map-panics)
- [4. Depending on map iteration order](#4-depending-on-map-iteration-order)
- [5. \[\]T{} vs nil confusion, and the JSON null-vs-\[\] trap](#5-t-vs-nil-confusion-and-the-json-null-vs--trap)
- [6. Reslicing without a 3-index expression, then appending, corrupts shared data](#6-reslicing-without-a-3-index-expression-then-appending-corrupts-shared-data)
- [7. Reinventing slices.Contains / slices.Index / a sort helper](#7-reinventing-slicescontains-slicesindex-a-sort-helper)
- [8. copy copies only min(len(dst), len(src)) — the silent short copy](#8-copy-copies-only-minlendst-lensrc-the-silent-short-copy)
- [9. Mutating slice elements through a range value copy (no effect)](#9-mutating-slice-elements-through-a-range-value-copy-no-effect)
- [10. slices.Clone / maps.Clone are shallow — sharing pointed-to data](#10-slicesclone-mapsclone-are-shallow-sharing-pointed-to-data)


Anti-patterns in LLM-generated Go slice and map code, each with wrong/right code and a primary-source citation. The recurring theme is forgetting that a slice is a *view* over a shared backing array, and that a map's zero value is a read-only nil. The policy root is `go-idiomatic-discipline`; the generic-package mechanics are shared with `go-generics`.

---

## 1. append into a caller's shared slice mutates it

**The problem:** A function receives a slice, takes a subslice, and appends to it — when capacity is sufficient, the append writes through the *shared* backing array and clobbers the caller's data. "If it has sufficient capacity, the destination is resliced to accommodate the new elements" ([builtin.append](https://pkg.go.dev/builtin#append)) — i.e. it mutates in place. The caller still holding the original sees it change underneath them.

```go
// WRONG — addID appends into the shared backing array; the caller's slice changes
func addID(ids []int, extra int) []int {
	return append(ids[:1], extra) // if cap(ids) > 1, this overwrites ids[1]
}
all := []int{10, 20, 30}
_ = addID(all, 99) // all is now [10 99 30] — surprise

// RIGHT — Clone (or a 3-index slice) so append cannot touch the caller's array
func addID(ids []int, extra int) []int {
	return append(slices.Clone(ids[:1]), extra)
}
```

*Source: [builtin.append](https://pkg.go.dev/builtin#append) ("If it has sufficient capacity, the destination is resliced"); [Slices intro](https://go.dev/blog/slices-intro) ("modifying the elements of a re-slice modifies the elements of the original"). Depth: `go-slices-and-maps` §1.*

---

## 2. A subslice retains a huge backing array (memory leak)

**The problem:** A function reads a few bytes out of a large buffer and returns `big[:n]`. Because re-slicing never copies, the small returned slice keeps the *entire* backing array alive. "The full array will be kept in memory until it is no longer referenced. Occasionally this can cause the program to hold all the data in memory when only a small piece of it is needed" ([Slices intro](https://go.dev/blog/slices-intro)).

```go
// WRONG — the 16-byte header pins the whole multi-MB payload in memory
func header(payload []byte) []byte { return payload[:16] }

// RIGHT — copy out the bytes you keep; the big array can be collected
func header(payload []byte) []byte { return slices.Clone(payload[:16]) }
// or: h := make([]byte, 16); copy(h, payload); return h
```

*Source: [Slices intro](https://go.dev/blog/slices-intro) ("The full array will be kept in memory until it is no longer referenced"); [slices.Clip](https://pkg.go.dev/slices#Clip). Depth: `go-slices-and-maps` §3.*

---

## 3. Writing to a nil map panics

**The problem:** The model declares a map with `var m map[K]V` (or leaves a struct's map field unset) and then assigns to it. The zero value of a map is nil, and "A `nil` map is equivalent to an empty map except that no elements may be added" ([Spec — Map types](https://go.dev/ref/spec#Map_types)) — the write is a runtime panic. *Reading* a nil map is fine.

```go
// WRONG — assignment to entry in nil map -> panic at runtime
var counts map[string]int
counts["a"]++ // panic: assignment to entry in nil map

// RIGHT — make the map (or use a literal) before writing
counts := make(map[string]int)
counts["a"]++ // ok

// Struct fields too: a zero-value struct's map field is nil until you init it.
type Bag struct{ items map[string]int }
b := &Bag{items: make(map[string]int)} // not just &Bag{}
```

*Source: [Spec — Map types](https://go.dev/ref/spec#Map_types) ("no elements may be added"). Verified: a recover-guarded test confirmed the write panics while a made map works. Depth: `go-slices-and-maps` §6.*

---

## 4. Depending on map iteration order

**The problem:** The model iterates a map with `range` and assumes a stable or sorted order — for output, for hashing, for a test assertion. Go randomizes it: "The iteration order is not specified and is not guaranteed to be the same from one call to the next" ([maps.Keys](https://pkg.go.dev/maps#Keys)); the spec says the same of `range`. The code passes on one machine and fails on the next (or flakes in CI).

```go
// WRONG — output order is randomized; test/diffs are nondeterministic
for name, score := range scores {
	fmt.Println(name, score)
}

// RIGHT — collect keys and sort for deterministic order
keys := make([]string, 0, len(scores))
for k := range scores {
	keys = append(keys, k)
}
sort.Strings(keys) // or: slices.Sorted(maps.Keys(scores)) on Go 1.23+
for _, k := range keys {
	fmt.Println(k, scores[k])
}
```

*Source: [maps.Keys](https://pkg.go.dev/maps#Keys) ("The iteration order is not specified and is not guaranteed to be the same from one call to the next"); [Spec — For statements](https://go.dev/ref/spec#For_range). Verified: 8 distinct first keys observed over 200 range loops of one map. Depth: `go-slices-and-maps` §6.*

---

## 5. `[]T{}` vs nil confusion, and the JSON null-vs-[] trap

**The problem:** The model writes `s := []T{}` everywhere "to be safe," or relies on `s == nil` as a meaningful signal. nil and empty are functionally equivalent for `len`/`range`/`append`: "They are functionally equivalent ... but the nil slice is the preferred style" ([CodeReviewComments](https://go.dev/wiki/CodeReviewComments#declaring-empty-slices)). The *one* real difference is JSON: nil marshals to `null`, `[]T{}` to `[]`.

```go
// WRONG — needless non-nil empty slice, and a nil-check used as a signal
items := []string{}        // prefer nil for "no elements"
if items == nil { /* ... */ } // brittle: use len(items) == 0

// RIGHT — nil is the idiomatic empty slice; check with len
var items []string         // nil, but range/append/len all work
if len(items) == 0 { /* ... */ }

// Deliberate exception: a JSON API that must emit [] not null
type Resp struct {
	Tags []string `json:"tags"`
}
r := Resp{Tags: []string{}} // marshals "tags":[]  ; nil would give "tags":null
```

*Source: [CodeReviewComments — Declaring Empty Slices](https://go.dev/wiki/CodeReviewComments#declaring-empty-slices) ("the nil slice is the preferred style"; "a `nil` slice encodes to `null`"); [Google Style — Nil slices](https://google.github.io/styleguide/go/decisions#nil-slices). Depth: `go-slices-and-maps` §4, `go-json`.*

---

## 6. Reslicing without a 3-index expression, then appending, corrupts shared data

**The problem:** Code holds two subslices of one array and appends to the first, expecting an independent grow. Without a 3-index cap, the first subslice's spare capacity overlaps the second, and append overwrites it. A 3-index slice `s[low:high:max]` caps capacity so append must reallocate.

```go
// WRONG — head has spare capacity into tail's region; append clobbers tail
buf := []int{1, 2, 3, 4, 5}
head := buf[:2]          // len 2, cap 5
tail := buf[2:]          // [3 4 5]
head = append(head, 99)  // writes buf[2] -> tail is now [99 4 5]

// RIGHT — 3-index caps head's capacity; append allocates a fresh array
head := buf[:2:2]        // len 2, cap 2
head = append(head, 99)  // reallocates; tail untouched -> [3 4 5]
```

*Source: [Slices intro](https://go.dev/blog/slices-intro) (re-slicing shares the array); [Mechanics of append](https://go.dev/blog/slices) (store the result; reallocation on overflow). Verified: `orig[:2:2]` left the original unchanged where `orig[:2]` did not. Depth: `go-slices-and-maps` §1, §3.*

---

## 7. Reinventing `slices.Contains` / `slices.Index` / a sort helper

**The problem:** The model hand-writes a membership loop, an index search, or a bespoke sort that `slices` has shipped since Go 1.21. The copies drift, go untested, and spread across packages. `slices.Contains` is `func Contains[S ~[]E, E comparable](s S, v E) bool` ([slices](https://pkg.go.dev/slices#Contains)).

```go
// WRONG — reinventing a tested standard-library function
func contains(s []string, v string) bool {
	for _, x := range s {
		if x == v {
			return true
		}
	}
	return false
}

// RIGHT — use the standard library
found := slices.Contains(s, v)
i := slices.Index(s, v) // -1 if absent
slices.Sort(s)          // ascending; slices.SortFunc(s, cmp) for custom order
```

*Source: [slices package](https://pkg.go.dev/slices) (Contains, Index, Sort, SortFunc). Depth: `go-slices-and-maps` §5, `go-generics` §6.*

---

## 8. `copy` copies only min(len(dst), len(src)) — the silent short copy

**The problem:** The model `make`s a destination with *capacity* but zero *length*, then `copy(dst, src)` and wonders why `dst` is empty. `copy` is bounded by length, not capacity: it "returns the number of elements copied, which will be the minimum of `len(src)` and `len(dst)`" ([builtin.copy](https://pkg.go.dev/builtin#copy)). A length-0 destination copies nothing.

```go
// WRONG — dst has cap 5 but len 0; copy copies min(0, len(src)) = 0 elements
dst := make([]int, 0, len(src))
n := copy(dst, src) // n == 0; dst is still empty

// RIGHT — give dst a length, or just Clone
dst := make([]int, len(src))
copy(dst, src)            // n == len(src)
// or simply:
dst := slices.Clone(src)
```

*Source: [builtin.copy](https://pkg.go.dev/builtin#copy) ("the minimum of `len(src)` and `len(dst)`"). Depth: `go-slices-and-maps` §3.*

---

## 9. Mutating slice elements through a range value copy (no effect)

**The problem:** The model ranges over a slice and assigns to the loop variable expecting to mutate the elements. The range variable is a *copy*; writing to it changes nothing. Mutate through the index instead (or use a pointer element type).

```go
// WRONG — v is a copy; the slice is unchanged
prices := []Item{{Cost: 10}, {Cost: 20}}
for _, v := range prices {
	v.Cost *= 2 // modifies the copy, not prices[i]
}
// prices still {10, 20}

// RIGHT — index to mutate the real element
for i := range prices {
	prices[i].Cost *= 2
}
```

*Source: [Spec — For statements](https://go.dev/ref/spec#For_range) (the range variable is assigned a copy of each element); [Effective Go](https://go.dev/doc/effective_go). Depth: `go-slices-and-maps` §1.*

---

## 10. `slices.Clone` / `maps.Clone` are shallow — sharing pointed-to data

**The problem:** The model uses `slices.Clone` or `maps.Clone` expecting a deep copy, then mutates an element's pointed-to value and is surprised the original changed too. Both are explicitly shallow: "The elements are copied using assignment, so this is a shallow clone" ([slices.Clone](https://pkg.go.dev/slices#Clone)); for maps, "the new keys and values are set using ordinary assignment" ([maps.Clone](https://pkg.go.dev/maps#Clone)). A `[]*T`, `[][]byte`, or `map[K][]V` clone shares the inner data.

```go
// WRONG — Clone is shallow; both slices share the same *User, so this leaks the edit
orig := []*User{{Name: "a"}}
cp := slices.Clone(orig)
cp[0].Name = "b" // orig[0].Name is now "b" too — same pointer

// RIGHT — deep-copy the elements you intend to own independently
cp := make([]*User, len(orig))
for i, u := range orig {
	dup := *u
	cp[i] = &dup
}
```

*Source: [slices.Clone](https://pkg.go.dev/slices#Clone) ("shallow clone"); [maps.Clone](https://pkg.go.dev/maps#Clone) ("ordinary assignment"). Depth: `go-slices-and-maps` §3, §7.*
