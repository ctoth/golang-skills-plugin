# Common Advanced-Testing Mistakes
## Contents

- [1. for i := 0; i < b.N; i++ instead of for b.Loop() (Go 1.24)](#1-for-i-0-i-bn-i-instead-of-for-bloop-go-124)
- [2. Benchmark body optimized away — no sink, no b.Loop](#2-benchmark-body-optimized-away-no-sink-no-bloop)
- [3. Measuring allocations without b.ReportAllocs()](#3-measuring-allocations-without-breportallocs)
- [4. Expensive setup counted in the measurement (legacy b.N)](#4-expensive-setup-counted-in-the-measurement-legacy-bn)
- [5. Flaky time.Sleep concurrency test instead of testing/synctest](#5-flaky-timesleep-concurrency-test-instead-of-testingsynctest)
- [6. Fuzz test with no seed corpus and no property asserted](#6-fuzz-test-with-no-seed-corpus-and-no-property-asserted)
- [7. Calling F methods (or retaining input) inside the fuzz target](#7-calling-f-methods-or-retaining-input-inside-the-fuzz-target)
- [8. Chasing 100% coverage as a target](#8-chasing-100-coverage-as-a-target)
- [9. Reaching for testify by default on new code](#9-reaching-for-testify-by-default-on-new-code)
- [10. assert where the test must stop — nil-deref after a failed check](#10-assert-where-the-test-must-stop-nil-deref-after-a-failed-check)


Anti-patterns in LLM-generated Go benchmarks, fuzz tests, and concurrency tests, each with
wrong/right code and a primary-source citation. The skill (`go-testing-advanced`) owns the
techniques; this file holds the depth on the recurring failures. RIGHT examples build clean under
`gofmt`, `go vet`, and `go test` (including `-race`) on Go 1.26. Test *structure* mistakes
(subtests, helpers, `cmp.Diff`, `t.Fatal` in a goroutine) live in `go-testing-tabledriven`.

---

## 1. `for i := 0; i < b.N; i++` instead of `for b.Loop()` (Go 1.24)

**The problem:** The model emits the legacy `b.N` loop by default. On Go 1.24+ the modern form is
`for b.Loop()`, which is "faster and less error-prone": it runs setup once per `-count` and keeps
results alive against the optimizer ([Go 1.24](https://go.dev/doc/go1.24)). The `b.N` form reruns
setup on every re-measurement and gives you no dead-code protection.

```go
// WRONG (on go 1.24+) — legacy loop; setup re-runs each measurement, no liveness guarantee
func BenchmarkParse(b *testing.B) {
	in := loadCorpus()
	for i := 0; i < b.N; i++ {
		Parse(in)
	}
}

// RIGHT — b.Loop: setup runs once, results kept alive, timer auto-managed
func BenchmarkParse(b *testing.B) {
	in := loadCorpus()
	for b.Loop() {
		Parse(in)
	}
}
```

*Source: [Go 1.24 release notes](https://go.dev/doc/go1.24); [pkg.go.dev/testing](https://pkg.go.dev/testing#B.Loop). Depth: SKILL §2.*

---

## 2. Benchmark body optimized away — no sink, no `b.Loop`

**The problem:** A legacy `b.N` benchmark calls a pure function and discards the result, so the
compiler deletes the call and reports a meaningless near-zero `ns/op`. `b.Loop` prevents this
because "arguments to and results from function calls and assigned variables within the loop are
kept alive" ([testing](https://pkg.go.dev/testing#B.Loop)). If you stay on `b.N`, assign to a
package-level sink so the call cannot be elided.

```go
// WRONG — result discarded; optimizer may delete Fib(30) entirely → fake "0.30 ns/op"
func BenchmarkFib(b *testing.B) {
	for i := 0; i < b.N; i++ {
		Fib(30)
	}
}

// RIGHT — b.Loop keeps the result alive
func BenchmarkFib(b *testing.B) {
	for b.Loop() {
		Fib(30)
	}
}

// RIGHT (legacy b.N) — sink to a package var so the call survives
var sink int

func BenchmarkFib(b *testing.B) {
	var n int
	for i := 0; i < b.N; i++ {
		n = Fib(30)
	}
	sink = n
}
```

*Source: [pkg.go.dev/testing](https://pkg.go.dev/testing#B.Loop). Depth: SKILL §3.*

---

## 3. Measuring allocations without `b.ReportAllocs()`

**The problem:** The model claims a function is allocation-free but never enables alloc reporting,
so the benchmark output has no `B/op` or `allocs/op` columns to back the claim. `b.ReportAllocs()`
"enables malloc statistics for this benchmark … but it only affects the benchmark function that
calls ReportAllocs" ([testing](https://pkg.go.dev/testing)). `0 allocs/op` is a result you must
actually print.

```go
// WRONG — no alloc data; "this doesn't allocate" is unproven
func BenchmarkBuild(b *testing.B) {
	for b.Loop() {
		Build()
	}
}

// RIGHT — ReportAllocs makes B/op and allocs/op appear (run with -benchmem or this call)
func BenchmarkBuild(b *testing.B) {
	b.ReportAllocs()
	for b.Loop() {
		Build()
	}
}
```

*Source: [pkg.go.dev/testing](https://pkg.go.dev/testing). Depth: SKILL §3.*

---

## 4. Expensive setup counted in the measurement (legacy `b.N`)

**The problem:** In a `b.N`-style benchmark the model does costly setup *inside* or before the loop
without resetting the timer, so build/load time pollutes the per-op number. `b.ResetTimer()`
"zeroes the elapsed benchmark time and memory allocation counters" ([testing](https://pkg.go.dev/testing)).
(With `b.Loop` this is automatic — it "resets the benchmark timer the first time it is called.")

```go
// WRONG — buildLargeTree() time is folded into every reported ns/op
func BenchmarkLookup(b *testing.B) {
	tree := buildLargeTree()
	for i := 0; i < b.N; i++ {
		tree.Lookup(key)
	}
}

// RIGHT (legacy b.N) — reset after setup
func BenchmarkLookup(b *testing.B) {
	tree := buildLargeTree()
	b.ResetTimer()
	for i := 0; i < b.N; i++ {
		tree.Lookup(key)
	}
}

// RIGHT (modern) — b.Loop resets on its first call; setup before the loop is free
func BenchmarkLookup(b *testing.B) {
	tree := buildLargeTree()
	for b.Loop() {
		tree.Lookup(key)
	}
}
```

*Source: [pkg.go.dev/testing](https://pkg.go.dev/testing#B.Loop). Depth: SKILL §2–3.*

---

## 5. Flaky `time.Sleep` concurrency test instead of `testing/synctest`

**The problem:** The model "waits for a goroutine" with `time.Sleep`, making the test both slow and
racy — too short and it flakes, too long and it wastes wall-clock time. `testing/synctest` (stable
1.25) runs the code in a bubble where "time is virtualized … the clock moves forward
instantaneously if all goroutines in the bubble are blocked" ([Go 1.25](https://go.dev/doc/go1.25)),
and `synctest.Wait` "blocks until every goroutine within the current bubble … is durably blocked"
([synctest](https://pkg.go.dev/testing/synctest)).

```go
// WRONG — real sleep: 100ms wasted on success, flaky failure under load
func TestExpire(t *testing.T) {
	c := NewCache(50 * time.Millisecond)
	c.Put("k", "v")
	time.Sleep(100 * time.Millisecond) // hope the entry expired by now
	if _, ok := c.Get("k"); ok {
		t.Error("entry should have expired")
	}
}

// RIGHT — synctest: fake clock, deterministic, instant
func TestExpire(t *testing.T) {
	synctest.Test(t, func(t *testing.T) {
		c := NewCache(50 * time.Millisecond)
		c.Put("k", "v")
		time.Sleep(100 * time.Millisecond) // advances the fake clock instantly
		synctest.Wait()                    // let background expiry settle
		if _, ok := c.Get("k"); ok {
			t.Error("entry should have expired")
		}
	})
}
```

*Source: [Go 1.25 release notes](https://go.dev/doc/go1.25); [pkg.go.dev/testing/synctest](https://pkg.go.dev/testing/synctest). Depth: SKILL §4; see `go-race-and-memory-model`.*

---

## 6. Fuzz test with no seed corpus and no property asserted

**The problem:** The model writes a `FuzzXxx` that calls the function but never `f.Add`s a seed and
never checks an invariant. With no seeds the engine starts blind; with no assertion it can only
catch outright panics, missing every wrong-but-not-crashing output. Seed with `f.Add` (entries
"must have types which are identical to the fuzzing arguments") and assert a property
([go.dev/security/fuzz](https://go.dev/security/fuzz/)).

```go
// WRONG — no seeds, no property: only finds panics, and starts from nothing
func FuzzDecode(f *testing.F) {
	f.Fuzz(func(t *testing.T, b []byte) {
		Decode(b) // result ignored; a silently-wrong decode passes
	})
}

// RIGHT — seed the corpus and assert a round-trip invariant
func FuzzDecode(f *testing.F) {
	f.Add([]byte{0x01, 0x02})
	f.Add([]byte("hello"))
	f.Fuzz(func(t *testing.T, b []byte) {
		v, err := Decode(b)
		if err != nil {
			return // malformed input is allowed; only well-formed must round-trip
		}
		if got := Encode(v); !bytes.Equal(got, b) {
			t.Errorf("Encode(Decode(%x)) = %x, want %x", b, got, b)
		}
	})
}
```

*Source: [go.dev/security/fuzz](https://go.dev/security/fuzz/). Depth: SKILL §1.*

---

## 7. Calling `*F` methods (or retaining input) inside the fuzz target

**The problem:** Inside `f.Fuzz` the model calls `f.Error`/`f.Fatal`/`f.Add`, or stashes the input
slice in a package variable. The fuzz body gets a `*testing.T`, not the `*F`: "ff must not call any
*F methods … Use the corresponding *T method instead," and "No mutable input arguments, or pointers
to them, should be retained between executions of the fuzz function, as the memory backing them may
be mutated" ([pkg.go.dev/testing](https://pkg.go.dev/testing)).

```go
// WRONG — uses f.* inside the target and retains the input slice
func FuzzScan(f *testing.F) {
	f.Add([]byte("x"))
	f.Fuzz(func(t *testing.T, b []byte) {
		if err := Scan(b); err != nil {
			f.Errorf("scan: %v", err) // f.* not allowed here
		}
		lastInput = b // retaining fuzz-owned memory — may be mutated later
	})
}

// RIGHT — use the *T parameter; copy if you must keep bytes
func FuzzScan(f *testing.F) {
	f.Add([]byte("x"))
	f.Fuzz(func(t *testing.T, b []byte) {
		if err := Scan(b); err != nil {
			t.Errorf("Scan(%x): %v", b, err)
		}
	})
}
```

*Source: [pkg.go.dev/testing](https://pkg.go.dev/testing). Depth: SKILL §1.*

---

## 8. Chasing 100% coverage as a target

**The problem:** The model treats the coverage percentage as a goal, writing brittle tests for
trivial getters and unreachable error branches to move the number. Coverage counts which
*statements executed*, not whether anything was asserted — "If executing the test suite causes 80%
of the package's source statements to be run, we say that the test coverage is 80%"
([go.dev/blog/cover](https://go.dev/blog/cover)). Use the red regions in `-html` to find untested
*branches that matter*, not to chase a KPI.

```go
// WRONG — a test that executes a line but asserts nothing: 100% "covered", 0% tested
func TestName(t *testing.T) {
	u := User{Name: "x"}
	_ = u.Name() // line runs, coverage counts it, no assertion at all
}

// RIGHT — assert behavior; let coverage reveal gaps, don't game it
func TestName(t *testing.T) {
	u := User{Name: "x"}
	if got := u.Name(); got != "x" {
		t.Errorf("Name() = %q, want %q", got, "x")
	}
}
```

*Source: [go.dev/blog/cover](https://go.dev/blog/cover). Depth: SKILL §5.*

---

## 9. Reaching for testify by default on new code

**The problem:** Asked to "write tests," the model adds `github.com/stretchr/testify` reflexively in
a package that has no third-party test deps. The idiomatic default for new code is stdlib `testing`
+ `go-cmp`: "Do not create 'assertion libraries' as helpers for testing … Instead of creating a
domain-specific language for testing, use Go itself" ([Google Style Guide](https://google.github.io/styleguide/go/decisions#assert)).
Discouraged, not banned — match an existing testify codebase; just don't introduce it by reflex.

```go
// WRONG (new package, no existing testify) — pulls a dependency to restate got/want
import "github.com/stretchr/testify/assert"

func TestAdd(t *testing.T) {
	assert.Equal(t, 5, Add(2, 3))
}

// RIGHT — stdlib keeps the got/want and failure semantics visible, zero deps
func TestAdd(t *testing.T) {
	if got := Add(2, 3); got != 5 {
		t.Errorf("Add(2, 3) = %d, want %d", got, 5)
	}
}
```

*Source: [Google Style Guide — assert](https://google.github.io/styleguide/go/decisions#assert); [pkg.go.dev/testify](https://pkg.go.dev/github.com/stretchr/testify). Depth: SKILL §6.*

---

## 10. `assert` where the test must stop — nil-deref after a failed check

**The problem:** When using testify, the model uses `assert` (which continues) after a precondition,
then dereferences the result — turning a clean failure into a nil-pointer panic. `require`
"implements the same assertions as the `assert` package but stops test execution when a test fails"
([pkg.go.dev/testify](https://pkg.go.dev/github.com/stretchr/testify)). Mirror of the stdlib
`t.Errorf`-vs-`t.Fatalf` rule (see `go-testing-tabledriven` §6). Note: `require` calls `FailNow`, so
like `t.Fatal` it must run on the test goroutine, never a spawned one.

```go
// WRONG — assert continues; the next line dereferences a nil cfg and panics
cfg, err := Load(path)
assert.NoError(t, err)
assert.Equal(t, "prod", cfg.Env) // panic if cfg is nil — buries the real error

// RIGHT — require stops the test when the precondition failed
cfg, err := Load(path)
require.NoError(t, err)
assert.Equal(t, "prod", cfg.Env)
```

*Source: [pkg.go.dev/testify](https://pkg.go.dev/github.com/stretchr/testify); [pkg.go.dev/testing](https://pkg.go.dev/testing) (FailNow goroutine rule). Depth: SKILL §6.*
