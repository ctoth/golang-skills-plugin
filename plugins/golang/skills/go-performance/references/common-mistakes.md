# Common Performance Mistakes
## Contents

- [1. Optimizing without a profile — guessing the hot spot](#1-optimizing-without-a-profile-guessing-the-hot-spot)
- [2. Trading clarity for unmeasured speed](#2-trading-clarity-for-unmeasured-speed)
- [3. Eyeballing one benchmark run instead of using benchstat](#3-eyeballing-one-benchmark-run-instead-of-using-benchstat)
- [4. Not preallocating a slice of known size](#4-not-preallocating-a-slice-of-known-size)
- [5. Returning a pointer that forces a needless heap escape](#5-returning-a-pointer-that-forces-a-needless-heap-escape)
- [6. \[\]byte↔string conversion inside a hot loop](#6-bytestring-conversion-inside-a-hot-loop)
- [7. Claiming "no allocations" without -benchmem / b.ReportAllocs()](#7-claiming-no-allocations-without--benchmem-breportallocs)
- [8. Not profiling a slow server — guessing instead of net/http/pprof](#8-not-profiling-a-slow-server-guessing-instead-of-nethttppprof)
- [9. interface{}/any boxing in a hot loop](#9-interfaceany-boxing-in-a-hot-loop)
- [10. Tuning the GC before measuring that GC is the bottleneck](#10-tuning-the-gc-before-measuring-that-gc-is-the-bottleneck)


Anti-patterns in LLM-generated Go performance work, each with wrong/right code and a primary-source
citation. The skill (`go-performance`) owns the measure-first discipline; this file holds the depth
on the recurring failures. RIGHT examples build clean under `gofmt`, `go vet`, and `go test` on Go
1.26. Benchmark *mechanics* (the `b.Loop` loop, the sink/dead-code trap) live in
`go-testing-advanced`; this file assumes them.

---

## 1. Optimizing without a profile — guessing the hot spot

**The problem:** Asked to "make it faster," the model rewrites whatever looks slow — a tidy loop, a
`fmt.Sprintf` — without ever measuring where time actually goes. "Bottlenecks occur in surprising
places, so don't try to second guess and put in a speed hack until you've proven that's where the
bottleneck is" ([Pike](https://www.lysator.liu.se/c/pikestyle.html)). The fix is not code; it is a
profile that names the cost.

```go
// WRONG — "this loop looks slow, let me hand-unroll it" with zero evidence
func sum(xs []int) int {
	s := 0
	for i := 0; i < len(xs); i += 4 { // micro-opt on an unprofiled, probably-cold path
		s += xs[i]
		if i+1 < len(xs) { s += xs[i+1] }
		if i+2 < len(xs) { s += xs[i+2] }
		if i+3 < len(xs) { s += xs[i+3] }
	}
	return s
}
```

```sh
# RIGHT — profile first; let the data point at the real hot function
go test -bench=. -cpuprofile=cpu.prof
go tool pprof -top cpu.prof          # is `sum` even in the top N? usually not.
```

*Source: [Notes on Programming in C](https://www.lysator.liu.se/c/pikestyle.html); [Diagnostics](https://go.dev/doc/diagnostics). Depth: SKILL §1, §3.*

---

## 2. Trading clarity for unmeasured speed

**The problem:** The model obfuscates readable code — inlining a helper by hand, swapping a clear
loop for a bit-twiddling trick — for a speedup it never measured. This is the axis-2 failure of
`go-idiomatic-discipline`: correct, shipped, and a cost the next reader pays for nothing. "We should
forget about small efficiencies, say about 97% of the time: premature optimization is the root of
all evil" ([Knuth, 1974]). The bar for sacrificing clarity is a benchmark or profile that names the
win.

```go
// WRONG — unreadable "fast" branchless trick, no benchmark proving it matters
func abs(x int32) int32 { m := x >> 31; return (x ^ m) - m }

// RIGHT — clear; optimize only if a profile says abs is hot (it won't be)
func abs(x int32) int32 {
	if x < 0 {
		return -x
	}
	return x
}
```

*Source: Knuth, *Structured Programming with go to Statements* (1974); [Go Proverbs](https://go-proverbs.github.io/) ("Clear is better than clever"). Depth: SKILL §1, §8.*

---

## 3. Eyeballing one benchmark run instead of using benchstat

**The problem:** The model runs each version once, sees `182 ns/op` vs `179 ns/op`, and declares a
win. That delta is inside the noise — CPU frequency scaling, GC, and scheduling swamp it. "Each
benchmark should be run at least 10 times to gather a statistically significant sample of results"
([benchstat](https://pkg.go.dev/golang.org/x/perf/cmd/benchstat)), and benchstat reports a `~` when
there is "no statistically significant difference."

```sh
# WRONG — one run each, "3 ns faster, ship it"
go test -bench=BenchmarkX            # old: 182 ns/op
go test -bench=BenchmarkX            # new: 179 ns/op  ← noise, not a result

# RIGHT — ≥10 runs each, let benchstat judge significance
go test -run='^$' -bench=BenchmarkX -count=10 > old.txt
go test -run='^$' -bench=BenchmarkX -count=10 > new.txt
benchstat old.txt new.txt            # prints delta with p-value, or ~ if not significant
```

*Source: [benchstat](https://pkg.go.dev/golang.org/x/perf/cmd/benchstat). Depth: SKILL §2.*

---

## 4. Not preallocating a slice of known size

**The problem:** The model appends into a `nil` slice when the final length is already known, so the
backing array is grown and copied repeatedly. `make([]T, 0, n)` allocates the backing array once.
Verified delta: appending 1024 ints with no prealloc was **25208 B/op, 12 allocs/op**; with the
capacity hint, **0 B/op, 0 allocs/op**.

```go
// WRONG — nil slice grows and copies O(log n) times
func squares(n int) []int {
	var out []int
	for i := 0; i < n; i++ {
		out = append(out, i*i)
	}
	return out
}

// RIGHT — one allocation; len stays 0, cap is n, append never reallocs
func squares(n int) []int {
	out := make([]int, 0, n)
	for i := 0; i < n; i++ {
		out = append(out, i*i)
	}
	return out
}
```

*Source: measured with `go test -benchmem`; see `go-slices-and-maps`. Depth: SKILL §5.*

---

## 5. Returning a pointer that forces a needless heap escape

**The problem:** The model returns `*T` from a constructor for a small, copyable struct "to avoid
copying," but returning the address of a local makes it escape to the heap — turning a free stack
value into GC work. `go build -gcflags=-m` reports `moved to heap`. For a small struct, returning
the value is cheaper than the allocation.

```go
// WRONG — &local escapes: "./x.go:NN: moved to heap: p"
type Point struct{ X, Y int }
func NewPoint(x, y int) *Point { p := Point{x, y}; return &p }

// RIGHT — return the value; it stays on the caller's stack, zero allocs
func NewPoint(x, y int) Point { return Point{x, y} }
```

```sh
go build -gcflags=-m ./...   # confirm: the value version shows no "moved to heap"
```

*Source: [cmd/compile](https://pkg.go.dev/cmd/compile) (`-m` prints optimization decisions). Depth: SKILL §4.*

---

## 6. `[]byte`↔`string` conversion inside a hot loop

**The problem:** The model converts between `[]byte` and `string` on every iteration; each
conversion copies the bytes. In a hot loop those copies dominate. Work in one representation, and
build output with `strings.Builder` rather than `+=` (which reallocates the whole string each time).
Verified: naive `+=` join was **216 B/op, 7 allocs/op**; `strings.Builder` with one `Grow`, **48
B/op, 1 allocs/op**.

```go
// WRONG — += reallocates the full string every iteration
func join(parts []string) string {
	var s string
	for _, p := range parts {
		s += p
	}
	return s
}

// RIGHT — one Grow, then WriteString: a single backing buffer
func join(parts []string) string {
	var b strings.Builder
	n := 0
	for _, p := range parts {
		n += len(p)
	}
	b.Grow(n)
	for _, p := range parts {
		b.WriteString(p)
	}
	return b.String()
}
```

*Source: measured with `go test -benchmem`; see `go-strings-bytes-runes`. Depth: SKILL §5.*

---

## 7. Claiming "no allocations" without `-benchmem` / `b.ReportAllocs()`

**The problem:** The model asserts a function is allocation-free but runs the benchmark without
`-benchmem` (or `b.ReportAllocs()`), so the output has no `B/op` or `allocs/op` columns to back the
claim. `0 allocs/op` is a result you must actually print before you can stand behind it.

```sh
# WRONG — no alloc columns; "this doesn't allocate" is unproven
go test -bench=BenchmarkBuild
# BenchmarkBuild-32   24888777   49.11 ns/op        ← no B/op, no allocs/op

# RIGHT — -benchmem (or b.ReportAllocs in the benchmark) prints the proof
go test -bench=BenchmarkBuild -benchmem
# BenchmarkBuild-32   24888777   49.11 ns/op   48 B/op   1 allocs/op
```

*Source: [pkg.go.dev/testing](https://pkg.go.dev/testing) (`B.ReportAllocs`); mechanics in `go-testing-advanced` §3. Depth: SKILL §2.*

---

## 8. Not profiling a slow server — guessing instead of `net/http/pprof`

**The problem:** A live service is slow and the model speculates about causes instead of attaching a
profiler. `net/http/pprof`, imported for its side effect, exposes profiles over HTTP with no code
beyond the import: it "serves via its HTTP server runtime profiling data" under paths that "all
begin with `/debug/pprof/`" ([net/http/pprof](https://pkg.go.dev/net/http/pprof)). It is "safe to
profile programs in production" ([Diagnostics](https://go.dev/doc/diagnostics)).

```go
// WRONG — no profiling hook; the on-call engineer is left guessing at 3am
func main() { http.ListenAndServe(":8080", apiMux) }

// RIGHT — import for side effect, expose pprof on a private port
import _ "net/http/pprof"

func main() {
	go func() { log.Println(http.ListenAndServe("localhost:6060", nil)) }()
	http.ListenAndServe(":8080", apiMux)
}
// go tool pprof http://localhost:6060/debug/pprof/profile?seconds=30
```

*Source: [net/http/pprof](https://pkg.go.dev/net/http/pprof); [Diagnostics](https://go.dev/doc/diagnostics). Depth: SKILL §3.*

---

## 9. `interface{}`/`any` boxing in a hot loop

**The problem:** The model funnels concrete values through `any` (or `fmt.Sprint`, whose `...any`
boxes every argument) in a hot path. Assigning a concrete value to an interface heap-allocates it;
`go build -gcflags=-m` shows the escape. Keep the hot path concrete, and prefer `strconv` over `fmt`
for number formatting.

```go
// WRONG — fmt.Sprint boxes the int into an `any` every iteration → escapes to heap
func keys(ids []int) []string {
	out := make([]string, 0, len(ids))
	for _, id := range ids {
		out = append(out, fmt.Sprint(id))
	}
	return out
}

// RIGHT — strconv.Itoa takes a concrete int, no boxing
func keys(ids []int) []string {
	out := make([]string, 0, len(ids))
	for _, id := range ids {
		out = append(out, strconv.Itoa(id))
	}
	return out
}
```

*Source: [cmd/compile](https://pkg.go.dev/cmd/compile) (`-m` shows the escape). Depth: SKILL §4–5.*

---

## 10. Tuning the GC before measuring that GC is the bottleneck

**The problem:** The model reaches for `GOGC`/`GOMEMLIMIT` or a `sync.Pool` as the first move,
before any profile shows GC is the cost. The win usually lives in *not allocating* (preallocation,
fewer conversions), which a heap profile points at directly — and `sync.Pool` is for fungible
scratch only: "Any item stored in the Pool may be removed automatically at any time without
notification" ([sync.Pool](https://pkg.go.dev/sync#Pool)). Modern runtimes also cut GC overhead for
free (Green Tea GC, default in 1.26).

```go
// WRONG — pooling objects that must persist; pooled items can vanish at any time
var userPool = sync.Pool{New: func() any { return &User{} }}
func loadUser(id int) *User {
	u := userPool.Get().(*User) // this object outlives the call — wrong tool
	u.ID = id
	return u // caller keeps it; Pool may have handed the same one out twice
}

// RIGHT — measure first (heap profile), reduce allocs at the source; Pool only for scratch
var bufPool = sync.Pool{New: func() any { return new(bytes.Buffer) }}
func render(w io.Writer, d Data) {
	buf := bufPool.Get().(*bytes.Buffer)
	defer func() { buf.Reset(); bufPool.Put(buf) }() // fungible scratch, returned promptly
	// ... write into buf, then flush to w ...
}
```

*Source: [sync.Pool](https://pkg.go.dev/sync#Pool); [Go 1.26](https://go.dev/doc/go1.26) (Green Tea GC); see `go-sync-primitives`. Depth: SKILL §5, §7–8.*
