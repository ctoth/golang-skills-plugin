# Common Table-Driven Testing Mistakes
## Contents

- [1. No subtests — one bare loop hides failures and can't run one case](#1-no-subtests-one-bare-loop-hides-failures-and-cant-run-one-case)
- [2. Helper without t.Helper() — failures point at the helper, not the case](#2-helper-without-thelper-failures-point-at-the-helper-not-the-case)
- [3. tc := tc shown as still needed — it is dead code on Go 1.22+](#3-tc-tc-shown-as-still-needed-it-is-dead-code-on-go-122)
- [4. t.Fatal in a spawned goroutine — does not stop the test, and is a documented misuse](#4-tfatal-in-a-spawned-goroutine-does-not-stop-the-test-and-is-a-documented-misuse)
- [5. reflect.DeepEqual where cmp.Diff gives a readable failure](#5-reflectdeepequal-where-cmpdiff-gives-a-readable-failure)
- [6. want/got order reversed in the message](#6-wantgot-order-reversed-in-the-message)
- [7. Hand-rolled temp dirs and manual teardown instead of t.TempDir/t.Cleanup](#7-hand-rolled-temp-dirs-and-manual-teardown-instead-of-ttempdirtcleanup)
- [8. Testing unexported internals when the public API suffices](#8-testing-unexported-internals-when-the-public-api-suffices)
- [9. Shared mutable state across parallel subtests](#9-shared-mutable-state-across-parallel-subtests)
- [10. t.Errorf where the test should stop — dereferencing after a failed precondition](#10-terrorf-where-the-test-should-stop-dereferencing-after-a-failed-precondition)


Anti-patterns in LLM-generated Go tests, each with wrong/right code and a primary-source citation.
The skill (`go-testing-tabledriven`) owns test *structure*; this file holds the depth on the
recurring failures. RIGHT examples are taken from a module that builds clean under `gofmt`,
`go vet`, and `go test -v` (including `-race`) on Go 1.26.

---

## 1. No subtests — one bare loop hides failures and can't run one case

**The problem:** The model loops over cases calling `t.Errorf` directly, with no `t.Run`. One failing row blends into the others, the output never names the case, and you cannot run a single case from the command line. Wrap each case in a subtest so it is isolated, named, and individually runnable: subtests "can be singled out on the command line using the `-run` … flag" ([Subtests](https://go.dev/blog/subtests)).

```go
// WRONG — no t.Run: failures are unnamed, and `go test -run TestCount/two_words` is impossible
for _, tc := range tests {
	if got := Count(tc.in); got != tc.want {
		t.Errorf("Count(%q) = %d, want %d", tc.in, got, tc.want)
	}
}

// RIGHT — each case is an isolated, named, separately-runnable subtest
for _, tc := range tests {
	t.Run(tc.name, func(t *testing.T) {
		if got := Count(tc.in); got != tc.want {
			t.Errorf("Count(%q) = %d, want %d", tc.in, got, tc.want)
		}
	})
}
```

*Source: [Go Wiki — TableDrivenTests](https://go.dev/wiki/TableDrivenTests); [Subtests](https://go.dev/blog/subtests). Depth: SKILL §1–2.*

---

## 2. Helper without `t.Helper()` — failures point at the helper, not the case

**The problem:** A shared assertion helper omits `t.Helper()`, so every failure across every case reports the one `t.Errorf` line *inside* the helper. You cannot tell which case failed from the file:line. "Helper marks the calling function as a test helper function. When printing file and line information, that function will be skipped" ([pkg.go.dev/testing](https://pkg.go.dev/testing)).

```go
// WRONG — failures all report this function's interior line
func assertEqual(t *testing.T, got, want int) {
	if got != want {
		t.Errorf("got %d, want %d", got, want)
	}
}

// RIGHT — t.Helper() makes the failure report the CALLER's line
func assertEqual(t *testing.T, got, want int) {
	t.Helper()
	if got != want {
		t.Errorf("got %d, want %d", got, want)
	}
}
```

*Source: [pkg.go.dev/testing](https://pkg.go.dev/testing); [Google Style Guide](https://google.github.io/styleguide/go/decisions#mark-test-helpers). Depth: SKILL §3.*

---

## 3. `tc := tc` shown as still needed — it is dead code on Go 1.22+

**The problem:** The model emits the pre-1.22 loop-variable copy before a parallel subtest, presenting it as required. Since Go 1.22 each iteration creates a fresh variable, so the copy does nothing: "In Go 1.22, each iteration of the loop creates new variables, to avoid accidental sharing bugs" ([Go 1.22](https://go.dev/doc/go1.22)). On a module declaring `go 1.22` or later, delete it.

```go
// WRONG (on go 1.22+) — `tc := tc` is a leftover no-op the model copied from old tutorials
for _, tc := range tests {
	tc := tc
	t.Run(tc.name, func(t *testing.T) {
		t.Parallel()
		// ...
	})
}

// RIGHT — per-iteration scoping makes the copy unnecessary
for _, tc := range tests {
	t.Run(tc.name, func(t *testing.T) {
		t.Parallel()
		// ...
	})
}
```

*Source: [Go 1.22 release notes](https://go.dev/doc/go1.22). Depth: SKILL §4; see `go-version-feature-map`.*

---

## 4. `t.Fatal` in a spawned goroutine — does not stop the test, and is a documented misuse

**The problem:** The model calls `t.Fatal`/`t.Fatalf` from inside a `go func(){…}` started by the test. `Fatal` calls `FailNow`, and "FailNow must be called from the goroutine running the test or benchmark function, not from other goroutines created during the test. Calling FailNow does not stop those other goroutines" ([pkg.go.dev/testing](https://pkg.go.dev/testing)). The goroutine keeps running; the test may not fail as intended.

```go
// WRONG — Fatal from a child goroutine: undefined which test it aborts, goroutine continues
go func() {
	if err := do(); err != nil {
		t.Fatalf("do: %v", err) // calls FailNow from the wrong goroutine
	}
}()

// RIGHT — report with Errorf (safe from any goroutine), or send the error back to the test goroutine
go func() {
	if err := do(); err != nil {
		t.Errorf("do: %v", err)
	}
}()
```

*Source: [pkg.go.dev/testing](https://pkg.go.dev/testing). Depth: SKILL §6.*

---

## 5. `reflect.DeepEqual` where `cmp.Diff` gives a readable failure

**The problem:** The model compares structs/maps with `reflect.DeepEqual`, so a failure is a flat `false` with no indication of which field differs — and `DeepEqual` "is sensitive to changes in unexported fields and other implementation details" ([Google Style Guide](https://google.github.io/styleguide/go/decisions#test-error-semantics)). `cmp.Diff` "returns a human-readable report of the differences" ([pkg.go.dev/cmp](https://pkg.go.dev/github.com/google/go-cmp/cmp)).

```go
// WRONG — prints nothing useful; you only learn that something, somewhere, differs
if !reflect.DeepEqual(got, want) {
	t.Errorf("got %v, want %v", got, want)
}

// RIGHT — the diff names the exact differing field
if diff := cmp.Diff(want, got); diff != "" {
	t.Errorf("Frequency(%q) mismatch (-want +got):\n%s", in, diff)
}
```

*Source: [Google Style Guide](https://google.github.io/styleguide/go/decisions#test-error-semantics); [pkg.go.dev/cmp](https://pkg.go.dev/github.com/google/go-cmp/cmp). Depth: SKILL §8.*

---

## 6. want/got order reversed in the message

**The problem:** The model prints the expected value before the actual one — `"expected %d, got %d"` with `want` first — so a reader misreads which number the code produced. The convention is actual-first: "Test outputs should include the actual value that the function returned before printing the value that was expected" ([Google Style Guide](https://google.github.io/styleguide/go/decisions#got-before-want)). With `cmp.Diff` the same rule fixes the *argument* order.

```go
// WRONG — want first; also doesn't name the function or input
t.Errorf("expected %d, got %d", tc.want, got)

// RIGHT — function, input, got, then want
t.Errorf("Count(%q) = %d, want %d", tc.in, got, tc.want)

// RIGHT — cmp.Diff(want, got), labeled to match
t.Errorf("Parse(%q) mismatch (-want +got):\n%s", tc.in, cmp.Diff(tc.want, got))
```

*Source: [Google Style Guide — Got before want](https://google.github.io/styleguide/go/decisions#got-before-want) and [Identify the function](https://google.github.io/styleguide/go/decisions#identify-the-function). Depth: SKILL §7.*

---

## 7. Hand-rolled temp dirs and manual teardown instead of `t.TempDir`/`t.Cleanup`

**The problem:** The model creates a temp directory with `os.MkdirTemp` and a trailing `defer os.RemoveAll`, or opens a resource in a helper and `defer`s its close *inside the helper* (so it closes before the test uses it). Use `t.TempDir()`, which is "automatically removed when the test and all its subtests complete," and `t.Cleanup`, which runs "when the test (or subtest) and all its subtests complete … in last added, first called order" ([pkg.go.dev/testing](https://pkg.go.dev/testing)).

```go
// WRONG — defer in a helper fires when the helper returns, not when the test ends;
// and a panic before RemoveAll leaks the directory
func newStore(t *testing.T) *Store {
	dir, _ := os.MkdirTemp("", "store")
	defer os.RemoveAll(dir) // runs NOW, before the caller can use the store
	return Open(dir)
}

// RIGHT — TempDir auto-cleans; Cleanup ties teardown to the TEST's lifetime
func newStore(t *testing.T) *Store {
	t.Helper()
	s := Open(t.TempDir())
	t.Cleanup(s.Close)
	return s
}
```

*Source: [pkg.go.dev/testing](https://pkg.go.dev/testing). Depth: SKILL §5.*

---

## 8. Testing unexported internals when the public API suffices

**The problem:** The model writes `package foo` (internal) tests that poke unexported helpers, coupling the test to implementation details that legitimately change. Prefer an **external test package** `package foo_test` so the test exercises the exported surface the way callers do; reserve internal tests for logic the public API genuinely cannot reach.

```go
// WRONG — internal test reaching into an unexported helper that may be refactored away
package foo

func TestNormalizeHelper(t *testing.T) {
	if normalize("Go ") != "go" { // tests a private detail, not behavior
		t.Fail()
	}
}

// RIGHT — external test package exercises the public API as a caller sees it
package foo_test

func TestFrequency(t *testing.T) {
	got := foo.Frequency("Go go")
	// ...
}
```

*Source: [Go Wiki — TableDrivenTests](https://go.dev/wiki/TableDrivenTests) (test the behavior, not the implementation). Depth: SKILL §10.*

---

## 9. Shared mutable state across parallel subtests

**The problem:** Parallel subtests close over and mutate a variable declared *outside* the loop — a shared `buf`, counter, or map — producing a data race the `-race` detector flags and flaky results. Keep each case's state local to its subtest; `t.Parallel` subtests "run in parallel with (and only with) other parallel tests" ([pkg.go.dev/testing](https://pkg.go.dev/testing)), so anything they share must be immutable or synchronized.

```go
// WRONG — every parallel subtest writes the shared `results` map: data race
results := map[string]int{}
for _, tc := range tests {
	t.Run(tc.name, func(t *testing.T) {
		t.Parallel()
		results[tc.name] = Count(tc.in) // concurrent write
	})
}

// RIGHT — state stays local to the subtest; nothing shared is mutated
for _, tc := range tests {
	t.Run(tc.name, func(t *testing.T) {
		t.Parallel()
		if got := Count(tc.in); got != tc.want {
			t.Errorf("Count(%q) = %d, want %d", tc.in, got, tc.want)
		}
	})
}
```

*Source: [pkg.go.dev/testing](https://pkg.go.dev/testing); [Subtests](https://go.dev/blog/subtests). Depth: SKILL §4; race detail in `go-race-and-memory-model`.*

---

## 10. `t.Errorf` where the test should stop — dereferencing after a failed precondition

**The problem:** The inverse of overusing `Fatal`. The model uses `t.Errorf` after a setup step that returned an error or a nil value, then dereferences it on the next line — turning a clean failure into a nil-pointer panic that masks the real message. When the rest of the test cannot run, use `t.Fatalf`, which "stops its execution by calling runtime.Goexit" ([pkg.go.dev/testing](https://pkg.go.dev/testing)).

```go
// WRONG — Errorf continues; the next line dereferences a nil cfg and panics
cfg, err := Load(path)
if err != nil {
	t.Errorf("load: %v", err)
}
use(cfg.Field) // panic if cfg is nil — buries the real error

// RIGHT — Fatalf stops this test when the precondition failed
cfg, err := Load(path)
if err != nil {
	t.Fatalf("load: %v", err)
}
use(cfg.Field)
```

*Source: [pkg.go.dev/testing](https://pkg.go.dev/testing). Depth: SKILL §6.*
