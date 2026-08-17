# go-perf-slices — Common Mistakes
## Contents

- [1. Appending in a loop with no preallocation](#1-appending-in-a-loop-with-no-preallocation)
- [2. make(\[\]T, n) then append — double the data](#2-maket-n-then-append-double-the-data)
- [3. Re-make-ing a scratch buffer each iteration](#3-re-make-ing-a-scratch-buffer-each-iteration)
- [4. Asserting "slices grow 2×" at all sizes](#4-asserting-slices-grow-2-at-all-sizes)
- [5. Growing an existing slice in a loop instead of slices.Grow once](#5-growing-an-existing-slice-in-a-loop-instead-of-slicesgrow-once)
- [6. Using append where copy into a sized destination fits](#6-using-append-where-copy-into-a-sized-destination-fits)
- [7. A \[\]T for a large slice that only needs values](#7-a-t-for-a-large-slice-that-only-needs-values)
- [8. Returning a tiny sub-slice that pins a huge backing array](#8-returning-a-tiny-sub-slice-that-pins-a-huge-backing-array)
- [9. Not capping capacity before handing a slice to an appender](#9-not-capping-capacity-before-handing-a-slice-to-an-appender)
- [10. container/list for a hot queue/stack](#10-containerlist-for-a-hot-queuestack)


Slice **performance** anti-patterns LLMs reproduce. Correctness bugs (aliasing, the
conditional-`append` mutation, nil-vs-empty) live in the sibling `go-slices-and-maps`;
this file is allocation/throughput only. Every "right" verified against Go 1.26.

---

## 1. Appending in a loop with no preallocation

The size is known from `len(src)`, yet the slice is grown from empty — O(log N)
allocations and copies (19 allocs for 10 000 `int`s, measured §2 of SKILL.md).

```go
// WRONG — repeated growslice + memmove
var out []Result
for _, r := range rows {
	out = append(out, f(r))
}

// RIGHT — one allocation, zero regrows
out := make([]Result, 0, len(rows))
for _, r := range rows {
	out = append(out, f(r))
}
```

Source: `make([]T, 0, n)` reserves the array once; `growslice` allocates a new array and
`memmove`s on every overflow ([src/runtime/slice.go](https://github.com/golang/go/blob/master/src/runtime/slice.go); [builtin.make](https://pkg.go.dev/builtin#make)).

---

## 2. `make([]T, n)` then `append` — double the data

Passing the length where capacity was meant produces `n` zero values *plus* the appended
ones.

```go
// WRONG — len n of zeroes, then append adds 2n total
buf := make([]int, n)
for _, v := range src {
	buf = append(buf, v) // buf is now [0,0,...,0, v0,v1,...]
}

// RIGHT — length 0, capacity n
buf := make([]int, 0, n)
for _, v := range src {
	buf = append(buf, v)
}
```

Source: "make([]int, 0, 10) allocates an underlying array of size 10 and returns a slice
of length 0 and capacity 10" ([builtin.make](https://pkg.go.dev/builtin#make)).

---

## 3. Re-`make`-ing a scratch buffer each iteration

A fresh allocation every pass where resetting length would reuse the backing array.

```go
// WRONG — allocates every iteration
for _, job := range jobs {
	line := make([]byte, 0, 256)
	line = render(line, job)
	out.Write(line)
}

// RIGHT — reset length, keep capacity; steady state ~0 allocs
var line []byte
for _, job := range jobs {
	line = line[:0]
	line = render(line, job)
	out.Write(line)
}
```

Source: `s = s[:0]` keeps `cap` and the backing array; re-slicing "does not copy the
slice's data" ([Slices intro](https://go.dev/blog/slices-intro)).

---

## 4. Asserting "slices grow 2×" at all sizes

The doubling only holds below capacity 256.

```go
// WRONG (belief) — "cap doubles forever, so growth is always 2x"

// RIGHT (runtime) — nextslicecap:
//   oldCap < 256        -> 2x   (doublecap)
//   oldCap >= 256        -> newcap += (newcap + 768) >> 2   (~1.25x + ~192)
//   then roundupsize to a size class adjusts cap again
```

Source: `nextslicecap`, `src/runtime/slice.go` — comment: "Transition from growing 2x for
small slices to growing 1.25x for large slices" ([slice.go](https://github.com/golang/go/blob/master/src/runtime/slice.go)).

---

## 5. Growing an existing slice in a loop instead of `slices.Grow` once

When the slice already exists you can't pass cap to `make`; hoist the regrow with
`slices.Grow`.

```go
// WRONG — N regrows on an already-allocated slice
for _, v := range more {
	acc = append(acc, transform(v))
}

// RIGHT — one regrow up front
acc = slices.Grow(acc, len(more))
for _, v := range more {
	acc = append(acc, transform(v))
}
```

Source: "After Grow(n), at least n elements can be appended to the slice without another
allocation" ([slices.Grow](https://pkg.go.dev/slices#Grow), Go 1.21).

---

## 6. Using `append` where `copy` into a sized destination fits

`copy` has no growth check and no reallocation when the destination is already sized.

```go
// WRONG — append forces a growth check (and realloc if cap is short)
dst := make([]byte, 0, len(src))
dst = append(dst, src...)

// RIGHT — fixed-length move, no growth path
dst := make([]byte, len(src))
copy(dst, src)
```

Source: "the number of elements it copies is the minimum of the lengths of the two
slices" ([Mechanics of append](https://go.dev/blog/slices)).

---

## 7. A `[]*T` for a large slice that only needs values

Pointer elements force the GC to scan every element each cycle for the slice's lifetime.

```go
// WRONG — []*Item: scanned on every GC, poor locality
items := make([]*Item, 0, n)
for i := range n {
	items = append(items, &Item{ID: i})
}

// RIGHT — []Item: no-scan span, contiguous, GC ignores the elements
items := make([]Item, 0, n)
for i := range n {
	items = append(items, Item{ID: i})
}
```

Source: `growslice` takes the pointer-free fast path `mallocgc(capmem, nil, false)` when
`!et.Pointers()` ([src/runtime/slice.go](https://github.com/golang/go/blob/master/src/runtime/slice.go)); layout depth → `go-perf-data-oriented-layout`.

---

## 8. Returning a tiny sub-slice that pins a huge backing array

The whole array stays live as long as any slice points into it — kilobytes served,
megabytes retained.

```go
// WRONG — 64-byte view keeps the whole read buffer alive
func header(buf []byte) []byte { return buf[:64] }

// RIGHT — copy out so the big array frees
func header(buf []byte) []byte { return slices.Clone(buf[:64]) }
```

Source: "The full array will be kept in memory until it is no longer referenced.
Occasionally this can cause the program to hold all the data in memory when only a small
piece of it is needed" ([Slices intro](https://go.dev/blog/slices-intro)).

---

## 9. Not capping capacity before handing a slice to an appender

Downstream `append` writes into capacity you still own, corrupting the parent's data
*and* sharing storage. `slices.Clip` / three-index forces a clean realloc.

```go
// WRONG — callee's append may scribble into the parent's backing array
giveTo(s[:n])

// RIGHT — cap == len, so the callee's first append reallocates
giveTo(slices.Clip(s[:n])) // or s[:n:n]
```

Source: "Clip removes unused capacity from the slice, returning s[:len(s):len(s)]"
([slices.Clip](https://pkg.go.dev/slices#Clip)). The aliasing-*correctness* angle → `go-slices-and-maps`.

---

## 10. `container/list` for a hot queue/stack

Each element is a separately heap-allocated node behind an interface — allocation and
pointer-chasing per element.

```go
// WRONG — one heap node per push, interface boxing, cache-hostile
q := list.New()
q.PushBack(v)

// RIGHT — slice-backed; append + s[:0] reuse, contiguous storage
q = append(q, v) // pop with q = q[1:] or a head index ring buffer
```

Source: a slice ring buffer reuses one backing array; `container/list` allocates per node
([go-perfbook](https://github.com/dgryski/go-perfbook)).
