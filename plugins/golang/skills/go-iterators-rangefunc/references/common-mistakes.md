# Common Iterator (Range-over-func) Mistakes
## Contents

- [1. Ignoring yield's bool return (panic on the next yield after stop)](#1-ignoring-yields-bool-return-panic-on-the-next-yield-after-stop)
- [2. Writing an iterator for a slice you already have](#2-writing-an-iterator-for-a-slice-you-already-have)
- [3. Not calling stop on iter.Pull (goroutine leak)](#3-not-calling-stop-on-iterpull-goroutine-leak)
- [4. Seq vs Seq2 confusion (wrong arity in yield or range)](#4-seq-vs-seq2-confusion-wrong-arity-in-yield-or-range)
- [5. Reusing a single-use iterator twice](#5-reusing-a-single-use-iterator-twice)
- [6. Skipping cleanup on early stop (resource leak on break)](#6-skipping-cleanup-on-early-stop-resource-leak-on-break)
- [7. Reinventing slices.Values / maps.Keys / slices.Collect](#7-reinventing-slicesvalues-mapskeys-slicescollect)
- [8. Using an iterator where a channel (or plain slice) is the right tool](#8-using-an-iterator-where-a-channel-or-plain-slice-is-the-right-tool)
- [9. Mutating the source under a stdlib map/slice iterator](#9-mutating-the-source-under-a-stdlib-mapslice-iterator)
- [10. Forgetting the trailing-error pattern for a fallible sequence](#10-forgetting-the-trailing-error-pattern-for-a-fallible-sequence)


Anti-patterns in LLM-generated Go iterators, each with wrong/right code and a primary-source citation. The recurring theme is ignoring `yield`'s `bool` return, and reaching for an iterator where a slice (or the standard library) is simpler. The policy root is `go-idiomatic-discipline` (iterator-for-fashion = axis 2, over-abstraction); the generic mechanics are shared with `go-generics`, the data side with `go-slices-and-maps`.

---

## 1. Ignoring `yield`'s bool return (panic on the next yield after stop)

**The problem:** The model calls `yield(v)` and discards the result, so when the consumer `break`s — making `yield` return `false` — the iterator keeps going and calls `yield` again, which panics. This is *the* range-over-func bug. "Yield panics if called after it returns false" ([iter](https://pkg.go.dev/iter)); the runtime "checks if it is called after it has returned false or after the loop itself has exited. In either case, it will panic" ([RangefuncExperiment](https://go.dev/wiki/RangefuncExperiment)).

```go
// WRONG — yield's return is dropped; a break in the consumer makes the next yield panic
func Count(n int) iter.Seq[int] {
	return func(yield func(int) bool) {
		for i := 0; i < n; i++ {
			yield(i) // no check: keeps yielding after the consumer is done -> panic
		}
	}
}

// RIGHT — stop the instant yield returns false
func Count(n int) iter.Seq[int] {
	return func(yield func(int) bool) {
		for i := 0; i < n; i++ {
			if !yield(i) {
				return
			}
		}
	}
}
```

*Source: [iter](https://pkg.go.dev/iter) ("Yield panics if called after it returns false"); [RangefuncExperiment](https://go.dev/wiki/RangefuncExperiment) ("it will panic"). Depth: this skill §3.*

---

## 2. Writing an iterator for a slice you already have

**The problem:** The model wraps an in-memory slice in an `iter.Seq` "to be modern," when returning the `[]T` is simpler, indexable, re-rangeable, and `len`-able. An iterator earns its place only for lazy/large/computed/streaming sequences or custom traversal — not for data already sitting in a slice. This is axis 2 (over-abstraction) of `go-idiomatic-discipline`.

```go
// WRONG — an iterator over an already-materialized slice, for fashion
func (s *Store) IDs() iter.Seq[int] {
	return func(yield func(int) bool) {
		for _, id := range s.ids { // s.ids is already a []int
			if !yield(id) {
				return
			}
		}
	}
}

// RIGHT — return the slice; the caller ranges it directly and can index/len it
func (s *Store) IDs() []int { return s.ids }

// (If you specifically want a read-only sequence without copying, slices.Values(s.ids)
// is the deliberate one-liner — not a hand-written closure.)
```

*Source: `go-idiomatic-discipline` (axis 2, "clear is better than clever"); [slices.Values](https://pkg.go.dev/slices#Values). Depth: this skill §7.*

---

## 3. Not calling `stop` on `iter.Pull` (goroutine leak)

**The problem:** The model converts a push iterator with `iter.Pull` but never calls the returned `stop`, leaking the goroutine that drives the push iterator. `stop` "must be called when the caller is no longer interested in next values and next has not yet signaled that the sequence is over ... Typically, callers should `defer stop()`" ([iter](https://pkg.go.dev/iter)).

```go
// WRONG — Pull without stop; early return leaks the underlying goroutine
func head[V any](seq iter.Seq[V]) (V, bool) {
	next, _ := iter.Pull(seq) // stop discarded
	return next()
}

// RIGHT — defer stop() the instant you Pull
func head[V any](seq iter.Seq[V]) (V, bool) {
	next, stop := iter.Pull(seq)
	defer stop()
	return next()
}
```

*Source: [iter](https://pkg.go.dev/iter) ("Stop ... must be called ... Typically, callers should defer stop()"). Depth: this skill §5.*

---

## 4. `Seq` vs `Seq2` confusion (wrong arity in yield or range)

**The problem:** The model declares an `iter.Seq[V]` but tries to yield a pair (or declares `iter.Seq2[K,V]` and ranges it with one variable, or vice versa). `Seq` yields one value; `Seq2` yields two — "Seq2 represents a sequence of paired values, conventionally key-value or index-value pairs" ([iter](https://pkg.go.dev/iter)). The yield signature and the `for ... range` variable count must match the type.

```go
// WRONG — Seq[V] has a one-arg yield, but the body yields an index too
func enumerate[V any](s []V) iter.Seq[V] {
	return func(yield func(V) bool) {
		for i, v := range s {
			if !yield(i, v) { // compile error: too many arguments to yield
				return
			}
		}
	}
}

// RIGHT — pairs need Seq2 and a two-arg yield (this is exactly slices.All)
func enumerate[V any](s []V) iter.Seq2[int, V] {
	return func(yield func(int, V) bool) {
		for i, v := range s {
			if !yield(i, v) {
				return
			}
		}
	}
}
// for i, v := range enumerate(s) { ... }   // two range vars for Seq2
```

*Source: [iter](https://pkg.go.dev/iter) (Seq vs Seq2 definitions); [slices.All](https://pkg.go.dev/slices#All) (`iter.Seq2[int, E]`). Depth: this skill §1.*

---

## 5. Reusing a single-use iterator twice

**The problem:** The model ranges the same iterator value twice expecting the same elements, but the iterator wraps a one-shot source (an `io.Reader`, a `sql.Rows`, a channel) that cannot rewind. Most iterators are reusable — "Calling the iterator again walks the sequence again" — but "single-use iterators ... typically report values from a data stream that cannot be rewound to start over" ([iter](https://pkg.go.dev/iter)). The second range yields nothing (or panics on a closed source).

```go
// WRONG — Lines wraps an io.Reader; the second range gets nothing (reader is drained)
lines := Lines(r)
for l := range lines { first = append(first, l) }
for l := range lines { second = append(second, l) } // empty: the reader is exhausted

// RIGHT — materialize once if you need to traverse multiple times
all := slices.Collect(Lines(r)) // []string, now re-rangeable and indexable
for _, l := range all { /* pass 1 */ }
for _, l := range all { /* pass 2 */ }
```

*Source: [iter](https://pkg.go.dev/iter) ("single-use iterators ... cannot be rewound"); [slices.Collect](https://pkg.go.dev/slices#Collect). Depth: this skill §6, §7.*

---

## 6. Skipping cleanup on early stop (resource leak on break)

**The problem:** The iterator opens a resource (file, rows, lock) but only releases it on the *full-run* path, so a consumer `break` (yield → `false`, iterator returns early) leaks it. On stop the iterator must "[do] any cleanup that may be required" ([Range over func](https://go.dev/blog/range-functions)). The fix is `defer` the cleanup inside the iterator function so every return path — full or early — runs it.

```go
// WRONG — Close only runs if the loop completes; an early break leaks the file
func ReadAll(path string) iter.Seq[string] {
	return func(yield func(string) bool) {
		f, _ := os.Open(path)
		sc := bufio.NewScanner(f)
		for sc.Scan() {
			if !yield(sc.Text()) {
				return // f is never closed on this path
			}
		}
		f.Close() // only reached on full completion
	}
}

// RIGHT — defer the cleanup so early stop and full run both release it
func ReadAll(path string) iter.Seq[string] {
	return func(yield func(string) bool) {
		f, err := os.Open(path)
		if err != nil {
			return
		}
		defer f.Close() // runs on every return path
		sc := bufio.NewScanner(f)
		for sc.Scan() {
			if !yield(sc.Text()) {
				return
			}
		}
	}
}
```

*Source: [Range over func](https://go.dev/blog/range-functions) ("doing any cleanup that may be required"). Depth: this skill §3.*

---

## 7. Reinventing `slices.Values` / `maps.Keys` / `slices.Collect`

**The problem:** The model hand-writes a closure to iterate a slice's elements or a map's keys, or to gather an iterator into a slice, when Go 1.23 already ships the tested function. "[Values](https://pkg.go.dev/slices#Values) returns an iterator over slice elements"; "[Keys](https://pkg.go.dev/maps#Keys) returns an iterator over keys in m"; "[Collect](https://pkg.go.dev/slices#Collect) collects values from seq into a new slice" ([Go 1.23 release notes](https://go.dev/doc/go1.23)).

```go
// WRONG — hand-rolled iterator over a slice's elements; this is slices.Values
func values[T any](s []T) iter.Seq[T] {
	return func(yield func(T) bool) {
		for _, v := range s {
			if !yield(v) {
				return
			}
		}
	}
}

// RIGHT — use the standard library
seq := slices.Values(s)                 // iter.Seq[T]
keys := slices.Sorted(maps.Keys(m))     // ordered key slice, one line
out := slices.Collect(seq)              // materialize an iterator into []T
```

*Source: [Go 1.23 release notes](https://go.dev/doc/go1.23); [slices](https://pkg.go.dev/slices); [maps](https://pkg.go.dev/maps). Depth: `go-slices-and-maps`.*

---

## 8. Using an iterator where a channel (or plain slice) is the right tool

**The problem:** The model writes an `iter.Seq` to move values *between goroutines*, where a channel is the actual concurrency primitive; or it builds an elaborate iterator pipeline for a tiny fixed set where a slice literal is clearer. A push iterator is an in-process, synchronous, single-consumer sequence — it is not a concurrency mechanism. Pick by the job: `iter.Seq` for lazy in-process sequences, a channel when crossing goroutines or fanning out, a slice when the data is small and already in hand.

```go
// WRONG — an iterator used as a cross-goroutine pipe (it isn't one)
func produce() iter.Seq[Job] { /* spawns goroutines, races on yield ... */ }

// RIGHT — crossing goroutines is a channel's job
func produce(ctx context.Context) <-chan Job {
	ch := make(chan Job)
	go func() {
		defer close(ch)
		// ... send on ch, select on ctx.Done() ...
	}()
	return ch
}
```

*Source: `go-channels-select` (channel mechanics and ownership); `go-idiomatic-discipline` (axis 2). Depth: this skill §10; `go-channels-select`.*

---

## 9. Mutating the source under a stdlib map/slice iterator

**The problem:** The model adds to or deletes from a map while ranging `maps.Keys(m)`/`maps.Values(m)`, or appends to a slice while ranging `slices.Values(s)`, assuming the iterator snapshots. It does not: these iterators read the live collection, with the same "iteration order is not specified" and concurrent-modification hazards as a built-in `for range` over the map. The data-side rules (no concurrent map write, randomized order) are owned by `go-slices-and-maps`.

```go
// WRONG — deleting from m while iterating maps.Keys(m): same hazard as a raw map range
for k := range maps.Keys(m) {
	if stale(k) {
		delete(m, k) // mutating the live map mid-iteration
	}
}

// RIGHT — collect the keys first, then mutate
for _, k := range slices.Collect(maps.Keys(m)) {
	if stale(k) {
		delete(m, k) // m is no longer being iterated
	}
}
```

*Source: [maps.Keys](https://pkg.go.dev/maps#Keys) ("iteration order is not specified"); `go-slices-and-maps` (no concurrent map write). Depth: `go-slices-and-maps`.*

---

## 10. Forgetting the trailing-error pattern for a fallible sequence

**The problem:** The model writes `iter.Seq[Record]` for a sequence that can fail mid-stream (DB rows, network), leaving no way to surface the error — so it swallows it or panics. A fallible iterator is `iter.Seq2[V, error]`: yield `(value, nil)` per element, `(zero, err)` on failure, and the consumer checks `err` each step. Swallowing the error is axis 1 of `go-idiomatic-discipline`.

```go
// WRONG — Seq[Record] has nowhere to put the scan error; it gets dropped
func rows(q *sql.Rows) iter.Seq[Record] {
	return func(yield func(Record) bool) {
		for q.Next() {
			var r Record
			_ = q.Scan(&r.ID) // error discarded — silent data loss
			if !yield(r) {
				return
			}
		}
	}
}

// RIGHT — Seq2[Record, error]; surface the error, consumer checks it each step
func rows(q *sql.Rows) iter.Seq2[Record, error] {
	return func(yield func(Record, error) bool) {
		defer q.Close()
		for q.Next() {
			var r Record
			if err := q.Scan(&r.ID); err != nil {
				yield(Record{}, err)
				return
			}
			if !yield(r, nil) {
				return
			}
		}
		if err := q.Err(); err != nil {
			yield(Record{}, err)
		}
	}
}
// for rec, err := range rows(q) { if err != nil { return err } ... }
```

*Source: [iter](https://pkg.go.dev/iter) (Seq2 paired values); `go-error-handling` (never discard errors, `%w` wrapping). Depth: this skill §8; `go-error-handling`.*
