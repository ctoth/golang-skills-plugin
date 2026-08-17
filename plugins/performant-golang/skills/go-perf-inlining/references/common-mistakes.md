# go-perf-inlining: common mistakes
## Contents

- [1. Claiming "inlined" with no evidence](#1-claiming-inlined-with-no-evidence)
- [2. "It's small, so it inlines" — ignoring the call tax](#2-its-small-so-it-inlines-ignoring-the-call-tax)
- [3. Treating defer as a pre-1.14-only inlining problem](#3-treating-defer-as-a-pre-114-only-inlining-problem)
- [4. Putting recover / go in a hot leaf you need inlined](#4-putting-recover-go-in-a-hot-leaf-you-need-inlined)
- [5. Reaching for //go:noinline expecting a speedup](#5-reaching-for-gonoinline-expecting-a-speedup)
- [6. Splitting a function "to force inlining" and never re-checking](#6-splitting-a-function-to-force-inlining-and-never-re-checking)
- [7. Expecting interface calls to inline](#7-expecting-interface-calls-to-inline)
- [8. Optimizing inlining on a cold path](#8-optimizing-inlining-on-a-cold-path)
- [9. Forgetting that the boosted budgets are special-case, not the norm](#9-forgetting-that-the-boosted-budgets-are-special-case-not-the-norm)


Wrong/right pairs for Go inlining. Every claim is cited; sources in
`sources.yaml`. Verify on the Go tree you ship against — the constants below
are read from `src/cmd/compile/internal/inline/inl.go` at Go tip (1.26 dev,
2026-06).

## 1. Claiming "inlined" with no evidence

```go
// WRONG: asserting inlining from intuition.
// "This little accessor is obviously inlined, so the call is free."
func (p *Point) X() int { return p.x }
```

```sh
# RIGHT: -m is the only proof. It prints the decision per function/call site.
go build -gcflags=-m ./...
# => can inline (*Point).X with cost 4 as: ...
# => inlining call to (*Point).X
```

`-m` is documented as "Print optimization decisions" (cmd/compile). Without it
you are guessing.

## 2. "It's small, so it inlines" — ignoring the call tax

```go
// WRONG: assuming size in lines == inlinability.
func handle(r *Req) error {
	validate(r) // each call charged inlineExtraCallCost = 57
	enrich(r)   // 57 again -> well over budget 80
	return save(r)
}
```

```go
// RIGHT: a function with nested calls usually will NOT inline; only the
// leaf helpers do. Check -m and inline the hot leaf, not the wrapper.
```

`inlineExtraCallCost = 57` and `inlineMaxBudget = 80` (`inl.go`). One nested
call is ~70% of the budget.

## 3. Treating `defer` as a pre-1.14-only inlining problem

```go
// WRONG: "open-coded defer (1.14) made defer cheap, so it inlines now."
func get(mu *sync.Mutex, m map[string]int, k string) int {
	mu.Lock()
	defer mu.Unlock() // still blocks inlining of get
	return m[k]
}
```

```go
// RIGHT: defer still hard-blocks inlining today. If get MUST inline on the
// hot path, drop the defer for an explicit Unlock and re-check -m.
func get(mu *sync.Mutex, m map[string]int, k string) int {
	mu.Lock()
	v := m[k]
	mu.Unlock()
	return v
}
```

`inl.go`: `case ir.OGO, ir.ODEFER, ir.OTAILCALL: v.reason = "unhandled op"`.
1.14 made `defer` cheap at *runtime*; it did not make deferring functions
inlinable.

## 4. Putting `recover` / `go` in a hot leaf you need inlined

```go
// WRONG: recover() hard-blocks inlining of this function.
func safeApply(f func(), x int) {
	defer func() { recover() }()
	f()
}
```

```go
// RIGHT: keep the recover in a thin, rarely-called wrapper; the hot work
// lives in a separate inlinable function.
```

`inl.go`: `case ir.ORECOVER: v.reason = "call to recover"`. `go`/`defer`/tail
calls are rejected the same way.

## 5. Reaching for `//go:noinline` expecting a speedup

```go
// WRONG: thinking this makes hot() faster.
//go:noinline
func hot(x int) int { return x * x }
```

```go
// RIGHT: //go:noinline only PREVENTS inlining (a benchmark/diagnostic tool).
// To make a function inline, shrink its cost until -m says "can inline";
// there is no //go:inline directive.
```

`//go:noinline` "specifies that calls to the function should not be inlined"
(cmd/compile directives). Use it to A/B the call's cost, not to optimize.

## 6. Splitting a function "to force inlining" and never re-checking

```go
// WRONG: split blindly, assume it worked, move on.
func step(s []byte) { fast(s); slowRarePath(s) }
```

```go
// RIGHT: hoist the cold/expensive path out, then VERIFY with -m and benchmark.
func step(s []byte) {
	fast(s) // small, inlinable
	if rare(s) {
		slowRarePath(s) // its own (noinline-able) function, off the hot path
	}
}
// go build -gcflags=-m ./...  -> confirm "inlining call to fast"
// benchstat old.txt new.txt   -> confirm it actually moved (go-perf-methodology)
```

A split is a hypothesis, not a result. Confirm with `-m`, then benchstat.

## 7. Expecting interface calls to inline

```go
// WRONG: assuming this dynamic dispatch inlines like a direct call.
func sum(rs []io.Reader, buf []byte) {
	for _, r := range rs {
		r.Read(buf) // indirect: target unknown at compile time
	}
}
```

```go
// RIGHT: a call through an interface is not inlined unless the compiler can
// prove the concrete type (devirtualization). PGO devirtualizes measured-hot
// interface calls and can then inline them -> see go-perf-pgo. If the type is
// statically known, use the concrete type so the call is direct.
```

Mid-stack inlining (proposal 19348, default Go 1.12) handles non-leaf
*direct* calls; indirect calls need devirtualization first.

## 8. Optimizing inlining on a cold path

```go
// WRONG: hand-tuning a startup/config function nobody calls in steady state
// to shave a call, ignoring code-size/icache cost.
```

```go
// RIGHT: inlining duplicates the body at every call site (code size, icache
// pressure) — that is the whole reason for the 80-node budget. Inline the hot
// path the profile proves, nothing else. Gate on go-perf-methodology.
```

## 9. Forgetting that the boosted budgets are special-case, not the norm

```text
WRONG: "the budget is 2000, my 300-node function inlines."
RIGHT: 80 is the normal budget. inlineHotMaxBudget = 2000 applies ONLY to a
       call site PGO marked hot; inlineClosureCalledOnceCost = 800 applies
       ONLY to a closure called exactly once (both in inl.go). Default code
       lives under 80.
```
