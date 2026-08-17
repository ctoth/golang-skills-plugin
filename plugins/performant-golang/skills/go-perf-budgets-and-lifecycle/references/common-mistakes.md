# Common Lifecycle & Budget Mistakes
## Contents

- [1. Optimizing during feature development, before any profile exists](#1-optimizing-during-feature-development-before-any-profile-exists)
- [2. Reading "defer optimization" as license to pessimize](#2-reading-defer-optimization-as-license-to-pessimize)
- [3. No performance budget — "fast enough?" stays an opinion](#3-no-performance-budget-fast-enough-stays-an-opinion)
- [4. Budgeting ns/op instead of the deterministic allocs/op](#4-budgeting-nsop-instead-of-the-deterministic-allocsop)
- [5. No CI perf gate — a regression ships silently](#5-no-ci-perf-gate-a-regression-ships-silently)
- [6. Gating CI on an absolute ns/op threshold on a shared runner](#6-gating-ci-on-an-absolute-nsop-threshold-on-a-shared-runner)
- [7. Never re-baselining after a Go upgrade](#7-never-re-baselining-after-a-go-upgrade)
- [8. Setting a PGO profile once and letting it rot](#8-setting-a-pgo-profile-once-and-letting-it-rot)
- [9. Treating a microbenchmark/CI-green as proof the production SLO is met](#9-treating-a-microbenchmarkci-green-as-proof-the-production-slo-is-met)
- [10. Performance lives in one engineer's head](#10-performance-lives-in-one-engineers-head)


Process anti-patterns in how teams *place* and *sustain* Go performance work — the failures of
timing, budgeting, and team practice that surround the measure-first loop rather than living inside
it. Each has a wrong/right contrast and a primary-source citation. The skill
(`go-perf-budgets-and-lifecycle`) owns the lifecycle/process layer; this file holds the depth on the
recurring failures. The *statistics and commands* a budget runs on live in
`go-perf-benchmarking-statistics`; the *measure-first discipline* for a single optimization lives in
`go-perf-methodology`.

---

## 1. Optimizing during feature development, before any profile exists

**The problem:** Mid-feature, the model hand-tunes a function — inlines a helper, shaves an allocation,
reaches for `unsafe` — on a path nothing has profiled. This is premature optimization: "you can't
tell where a program is going to spend its time … don't put in a speed hack until you've proven that's
where the bottleneck is" ([Pike](https://www.lysator.liu.se/c/pikestyle.html)). Optimization is a
refactor that trades readability for speed ([go-perfbook](https://github.com/dgryski/go-perfbook)) —
a cost paid *after* a profile, not during the first draft.

```text
# WRONG — during the feature PR: "I made the encoder 2x faster with a manual byte buffer + unsafe"
#   no profile exists; the path may run 0.1% of the time; the reviewer now reads unsafe in a draft

# RIGHT — at design, write the budget; defer the tuning until something proves the path is hot
#   budget: "encode path: 0 allocs/op, p99 < 5ms"  (recorded in bench_test.go)
#   build the feature for clarity; let CI/staging tell you if you're missing the budget
```

*Source: [Pike](https://www.lysator.liu.se/c/pikestyle.html); [go-perfbook](https://github.com/dgryski/go-perfbook). Depth: SKILL §2. Routes: `go-perf-methodology`.*

---

## 2. Reading "defer optimization" as license to pessimize

**The problem:** Told not to optimize early, the model swings to the opposite error and writes code
"slower than it needs to be … when equivalently complex code would be faster" — premature
*pessimization* ([go-perfbook](https://github.com/dgryski/go-perfbook)). An `O(n²)` scan or a
per-iteration slice copy is not "we'll optimize later"; it's a wrong data-structure choice that is
nearly free to get right at design time and expensive to retrofit ("data dominates"
[[Pike](https://www.lysator.liu.se/c/pikestyle.html)]).

```go
// WRONG — "we'll optimize later": linear membership scan inside a loop → O(n²)
for _, id := range incoming {
	if contains(known, id) { // known is a []string scanned every iteration
		handle(id)
	}
}

// RIGHT — right data structure up front (not an optimization, just hygiene)
seen := make(map[string]struct{}, len(known))
for _, k := range known {
	seen[k] = struct{}{}
}
for _, id := range incoming {
	if _, ok := seen[id]; ok {
		handle(id)
	}
}
```

*Source: [go-perfbook](https://github.com/dgryski/go-perfbook) (premature pessimization). Depth: SKILL §2.*

---

## 3. No performance budget — "fast enough?" stays an opinion

**The problem:** The team ships hot-path code with no written goal, so "is this fast enough?" is
re-litigated in every review with no number to settle it. go-perfbook's step one is to "set
performance goals; confirm you're not meeting them" ([go-perfbook](https://github.com/dgryski/go-perfbook));
without that, there is nothing for CI to check and nothing a newcomer can read.

```text
# WRONG — code review thread: "is 8ms p99 fast enough?" "feels fine" "I think so" (no number, no gate)

# RIGHT — a budget written as an assertion, checkable by a machine
#   SLO budget:   handler p99 < 50ms          (monitored in prod)
#   bench budget: BenchmarkEncode 0 allocs/op  (gated in CI, the deterministic one first)
```

*Source: [go-perfbook](https://github.com/dgryski/go-perfbook) (set goals, confirm). Depth: SKILL §3.*

---

## 4. Budgeting `ns/op` instead of the deterministic `allocs/op`

**The problem:** The model writes the budget as a wall-clock threshold (`BenchmarkX < 200 ns/op`),
which flakes on every noisy or shared machine. `allocs/op` is *deterministic per code path* — it does
not move with CPU frequency, thermals, or a noisy neighbor — so it is the cheapest, most reliable
budget and the one to enforce first. A 1 → 3 allocs/op jump is a real regression even when `ns/op` is
buried in noise.

```text
# WRONG — time budget on a noisy/shared runner: flakes red on a slow runner, green on a fast one
#   assert BenchmarkEncode < 200 ns/op

# RIGHT — gate the deterministic signal; keep time advisory / relative
#   assert BenchmarkEncode allocs/op == 0   (hard gate: deterministic, never flakes)
#   ns/op: compare PR vs base with benchstat, treat ~ as "no regression"  (advisory)
```

*Source: SKILL §3–§4 (allocs/op determinism); commands → `go-perf-benchmarking-statistics`. Depth: SKILL §3.*

---

## 5. No CI perf gate — a regression ships silently

**The problem:** A benchmark exists but nothing runs it on PRs, so performance rots by a thousand
cuts: each PR adds an alloc too small to notice, until the hot path is 3× slower and no single commit
is to blame. A regression that isn't gated lands silently — usually discovered from a customer, not a
check.

```text
# WRONG — bench_test.go exists; CI never runs it; the hot path degrades across many "fine" PRs

# RIGHT — a required CI job: PR vs base on the SAME runner, benchstat, fail on regression
#   git switch --detach origin/main && go test -run='^$' -bench=. -benchmem -count=10 > base.txt
#   git switch --detach "$PR_SHA"   && go test -run='^$' -bench=. -benchmem -count=10 > pr.txt
#   benchstat base.txt pr.txt   # fail if a tracked bench regresses past threshold / allocs/op rises
```

(Full command mechanics and thresholds live in `go-perf-benchmarking-statistics`; this is the
*process* requirement that the gate exist and be a required check.)

*Source: [go-perfbook](https://github.com/dgryski/go-perfbook); [benchstat](https://pkg.go.dev/golang.org/x/perf/cmd/benchstat). Depth: SKILL §4. Routes: `go-perf-benchmarking-statistics`.*

---

## 6. Gating CI on an absolute `ns/op` threshold on a shared runner

**The problem:** Even with a gate, the model sets an *absolute* time floor (`fail if > 250 ns/op`) on
a shared CI runner whose clock varies run-to-run. The gate flakes — red on a busy runner, green on an
idle one — and the team learns to ignore it, which is worse than no gate. The fix is a *relative* A/B:
PR vs base in the same job cancels the runner out.

```text
# WRONG — absolute floor on a runner you don't control
#   if ns_per_op > 250 { fail }   # flakes with the runner's load; team mutes it

# RIGHT — relative comparison in one job; benchstat's ~ means "no regression"
#   run base and PR on the same runner, same invocation → benchstat → fail only on a
#   statistically significant regression (p<0.05), gate allocs/op as the hard, deterministic check
```

*Source: SKILL §4 (relative A/B); [benchstat](https://pkg.go.dev/golang.org/x/perf/cmd/benchstat) (`~`). Depth: SKILL §4.*

---

## 7. Never re-baselining after a Go upgrade

**The problem:** The team bumps the toolchain and keeps comparing against a baseline recorded on the
old runtime — so the gate is now measuring the *runtime change*, not the code change. A green budget
on the old toolchain is not evidence on the new one. Recent shifts that move the floor: Green Tea GC
becomes default in **1.26** ([Go 1.26](https://go.dev/doc/go1.26)), `GOMAXPROCS` becomes
container-aware in **1.25** ([Go 1.25](https://go.dev/doc/go1.25)), and Swiss Tables maps land in
**1.24** ([Go 1.24](https://go.dev/doc/go1.24)).

```text
# WRONG — upgrade 1.24 → 1.26, CI still diffs against base.txt recorded under 1.24
#   the whole GC/alloc baseline shifted; every result is now "regression" or "win" for the wrong reason

# RIGHT — on every toolchain bump: re-record the baseline, then reset the gate's comparison base
#   go test -run='^$' -bench=. -benchmem -count=10 > base.txt   # under the NEW toolchain
#   commit base.txt as the new reference; resume PR-vs-base gating
```

*Source: [Go 1.26](https://go.dev/doc/go1.26), [Go 1.25](https://go.dev/doc/go1.25), [Go 1.24](https://go.dev/doc/go1.24). Depth: SKILL §6. Routes: `go-version-feature-map`.*

---

## 8. Setting a PGO profile once and letting it rot

**The problem:** The team enables profile-guided optimization once, commits `default.pgo`, and never
touches it again. As the source drifts away from the code that produced the profile, the benefit
decays: "degradation will slowly accumulate over time since code is rarely refactored back to its old
form, so it is important to collect new profiles regularly to limit source skew from production"
([PGO](https://go.dev/doc/pgo)). The intended lifecycle is a *loop*, not a setup step.

```text
# WRONG — default.pgo committed in 2024, source has moved on; the profile now optimizes dead shapes

# RIGHT — schedule a recurring refresh (the documented PGO loop)
#   1. release a binary  2. collect a profile from PRODUCTION  3. rebuild from latest source with it
#   4. GOTO 2            (production is the recommended source of a representative profile)
```

*Source: [PGO](https://go.dev/doc/pgo) (source skew, the collect→rebuild loop). Depth: SKILL §6. Routes: `go-perf-pgo`.*

---

## 9. Treating a microbenchmark/CI-green as proof the production SLO is met

**The problem:** The bench is green and the CI gate passes, so the model declares the SLO met — but
the benchmark never saw production load, real input distributions, or contention. "Microbenchmarks
help but full system testing is best," and "some issues not apparent on your laptop might be visible
once deployed" at high request rates ([go-perfbook](https://github.com/dgryski/go-perfbook)). CI gates
a *benchmark*; the SLO is spent in *production*.

```text
# WRONG — "BenchmarkHandler is green in CI, so p99 < 50ms in prod"  (bench is single-goroutine, L1-hot)

# RIGHT — the budget lives at two layers; monitor the SLO where it's actually spent
#   CI:   gate the bench (catches per-PR regressions early, cheaply)
#   prod: monitor handler p99 against the SLO under real load; capture incidents and feed them back
```

*Source: [go-perfbook](https://github.com/dgryski/go-perfbook) (full-system testing). Depth: SKILL §5. Routes: `go-perf-production-incidents`, `go-perf-tail-latency`.*

---

## 10. Performance lives in one engineer's head

**The problem:** The service is fast because one person tuned it and carries the budgets, the
benchmarks, and the "measure first" rule in their head. When they leave, perf rots — nobody else knows
what the targets are or that the gate exists. An error budget works precisely because it "aligns
incentives and emphasizes joint ownership" ([SRE Book](https://sre.google/sre-book/embracing-risk/));
the same visibility is what makes a perf practice survive turnover.

```text
# WRONG — budgets and the bench suite are tribal knowledge; the CI gate is a non-required, ignored job

# RIGHT — make the practice legible in the repo so a newcomer can answer three questions:
#   - What are the budgets?  (tracked benchmarks + thresholds in bench_test.go, documented)
#   - Where is the gate?     (a REQUIRED CI check with benchstat output on the PR)
#   - What is the norm?      (no optimization PR without a benchstat A/B — measure first)
```

*Source: [SRE Book, Embracing Risk](https://sre.google/sre-book/embracing-risk/) (joint ownership). Depth: SKILL §7.*
