# PGO — Common Mistakes (LLM-generated Go)
## Contents

- [1. Profiling a microbenchmark instead of production](#1-profiling-a-microbenchmark-instead-of-production)
- [2. Not committing default.pgo (or .gitignoring it)](#2-not-committing-defaultpgo-or-gitignoring-it)
- [3. Wrong filename or wrong directory](#3-wrong-filename-or-wrong-directory)
- [4. Feeding a heap/block/mutex profile to PGO](#4-feeding-a-heapblockmutex-profile-to-pgo)
- [5. Believing PGO only does inlining](#5-believing-pgo-only-does-inlining)
- [6. Expecting a large win](#6-expecting-a-large-win)
- [7. Setting the profile once and never refreshing it](#7-setting-the-profile-once-and-never-refreshing-it)
- [8. Fearing a feedback loop from profiling a PGO-built binary](#8-fearing-a-feedback-loop-from-profiling-a-pgo-built-binary)
- [9. Claiming a PGO speedup without measuring it](#9-claiming-a-pgo-speedup-without-measuring-it)


Each entry is a wrong/right contrast with a primary-source citation. Scope: the
PGO workflow — collecting, naming, committing, refreshing, and reasoning about
`default.pgo`. Inlining mechanics route to `go-perf-inlining`; devirtualization
to `go-perf-compiler-intrinsics`; profile collection to `go-perf-pprof-profiling`.

---

## 1. Profiling a microbenchmark instead of production

PGO only optimizes the call sites a profile flags as hot. A microbenchmark
flags the wrong ones, so the compiler spends its extra budget on cold code.

**Wrong** — build a profile from a synthetic loop:

```sh
go test -bench=BenchmarkHotPath -cpuprofile=cpu.pprof ./...
cp cpu.pprof ./default.pgo   # only "hot" path is the one the bench exercises
```

**Right** — capture from a representative production instance:

```sh
curl -o cpu.pprof "http://prod-instance:6060/debug/pprof/profile?seconds=30"
cp cpu.pprof ./default.pgo
```

> "collecting profiles directly from the production environment is recommended,
> and is the primary method that Go's PGO is designed for." Using an
> unrepresentative profile "is likely to result in a binary with little to no
> improvement in production." ([PGO guide](https://go.dev/doc/pgo))

---

## 2. Not committing `default.pgo` (or .gitignoring it)

The profile is a build input. Omitting it from source control means the same
commit builds differently in different checkouts, and `go get` users lose the
optimization.

**Wrong:**

```gitignore
# .gitignore
*.pgo          # "profiles are build artifacts" — no, they're build INPUTS
```

**Right** — commit the file alongside the code:

```sh
git add myapp/default.pgo
git commit -m "Add production CPU profile for PGO"
```

> "Storing profiles alongside your source code ensures that users automatically
> have access to the profile … and that builds remain reproducible."
> ([PGO blog](https://go.dev/blog/pgo)) — "profiles are an input to the build
> important for reproducible (and performant!) builds." ([PGO guide](https://go.dev/doc/pgo))

---

## 3. Wrong filename or wrong directory

Auto-detection keys on the exact name `default.pgo` in the **main package**
directory. Anything else is silently ignored — no error, no PGO.

**Wrong:**

```
myapp/
  cmd/server/main.go
  profiles/prod.pgo      # not named default.pgo, not in the main package dir
```

**Right:**

```
myapp/
  cmd/server/main.go
  cmd/server/default.pgo  # exact name, beside the main package
```

> "store a pprof CPU profile with filename `default.pgo` in the main package
> directory of the profiled binary. By default, `go build` will detect
> `default.pgo` files automatically and enable PGO." ([PGO guide](https://go.dev/doc/pgo))

---

## 4. Feeding a heap/block/mutex profile to PGO

PGO consumes a **CPU** profile. A memory or contention profile is not valid
input and will not produce the inlining/devirtualization wins.

**Wrong:**

```sh
curl -o default.pgo "http://prod:6060/debug/pprof/heap"   # heap, not CPU
```

**Right:**

```sh
curl -o default.pgo "http://prod:6060/debug/pprof/profile?seconds=30"  # CPU
```

> Profiles "from `runtime/pprof` and `net/http/pprof` can be used directly as
> the compiler input" — i.e. the CPU profile (`/debug/pprof/profile`), the same
> one those packages produce. ([PGO guide](https://go.dev/doc/pgo))

---

## 5. Believing PGO only does inlining

PGO also **devirtualizes** hot interface calls into direct calls, which can then
be inlined. Missing this means missing half of what PGO buys on
interface-heavy code.

**Wrong reasoning:** "All my hot calls are interface method calls, so PGO can't
help — it only inlines."

**Right:** an interface call PGO proves is dominated by one concrete type
becomes a guarded direct call to that type, which is then inlinable.

> "PGO builds can now devirtualize some interface method calls, adding a
> concrete call to the most common callee. This enables further optimization,
> such as inlining the callee." ([Go 1.21 release notes](https://go.dev/doc/go1.21))

(Dispatch/call-cost depth → `go-perf-compiler-intrinsics`.)

---

## 6. Expecting a large win

PGO is a free but modest optimization. Treating it as a major lever leads to
chasing it before algorithmic and allocation wins that are far larger.

**Wrong:** "Enable PGO to make this 2× faster."

**Right:** "PGO buys a measured few percent for free; the 2× comes from fixing
the O(n²) loop first."

> "As of Go 1.22, benchmarks for a representative set of Go programs show that
> building with PGO improves performance by around 2-14%." ([PGO guide](https://go.dev/doc/pgo))
> The 1.21 announcement measured "between 2% and 7% CPU usage improvements."
> ([PGO blog](https://go.dev/blog/pgo))

---

## 7. Setting the profile once and never refreshing it

A profile captures today's hot paths. As code is refactored, the profile drifts
out of sync and the win erodes.

**Wrong:** commit `default.pgo` during initial setup, never touch it again.

**Right:** a periodic job re-pulls a production CPU profile and updates
`default.pgo`.

> "degradation will slowly accumulate over time since code is rarely refactored
> *back* to its old form, so it is important to collect new profiles regularly
> to limit source skew from production." ([PGO guide](https://go.dev/doc/pgo))

---

## 8. Fearing a feedback loop from profiling a PGO-built binary

A common false worry: "If I profile a PGO-optimized binary and rebuild, the
performance will oscillate." Go is explicitly designed against this.

**Wrong:** keep a separate non-PGO binary in production just to collect "clean"
profiles, to avoid an imagined oscillation.

**Right:** profile the real (PGO-built) production binary and feed it back;
builds converge.

> "Go PGO is generally robust to skew between the profiled version … as well as
> to building with profiles collected from already-optimized binaries."
> *Iterative stability* "is the prevention of cycles of variable performance in
> successive PGO builds." ([PGO guide](https://go.dev/doc/pgo))

---

## 9. Claiming a PGO speedup without measuring it

PGO's win depends entirely on the profile being representative; a
non-representative one yields "little to no improvement." Asserting a number
without an A/B is the eyeball error.

**Wrong:** "Enabled PGO, it's ~10% faster now." (no measurement)

**Right:**

```sh
go test -run='^$' -bench=. -count=10 -pgo=off  > off.txt
go test -run='^$' -bench=. -count=10 -pgo=auto > on.txt
benchstat off.txt on.txt   # ~ means this binary didn't benefit measurably
```

> A non-representative profile "is likely to result in a binary with little to
> no improvement in production." ([PGO guide](https://go.dev/doc/pgo))
> (benchstat method → `go-perf-benchmarking-statistics`.)
