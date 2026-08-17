# Common Audience & Tradeoff Mistakes
## Contents

- [1. Library forces an allocation on every caller](#1-library-forces-an-allocation-on-every-caller)
- [2. Library copies a \[\]byte into a string just to read it](#2-library-copies-a-byte-into-a-string-just-to-read-it)
- [3. Library exposes unsafe in its public API](#3-library-exposes-unsafe-in-its-public-api)
- [4. Library over-fits one caller's microbenchmark](#4-library-over-fits-one-callers-microbenchmark)
- [5. App developer micro-optimizes a cold path](#5-app-developer-micro-optimizes-a-cold-path)
- [6. No pprof labels, so the SRE can't slice the profile at 3am](#6-no-pprof-labels-so-the-sre-cant-slice-the-profile-at-3am)
- [7. No GOMEMLIMIT, so the pod OOM-kills instead of GCing](#7-no-gomemlimit-so-the-pod-oom-kills-instead-of-gcing)
- [8. A clever unsafe trick taxes every future reader for 3ns on a cold path](#8-a-clever-unsafe-trick-taxes-every-future-reader-for-3ns-on-a-cold-path)
- [9. Library hides a per-call allocation it never documents](#9-library-hides-a-per-call-allocation-it-never-documents)
- [10. "Make it faster" with no named audience](#10-make-it-faster-with-no-named-audience)


The failures here are not "this code is slow." They are **audience errors**: a change that is right for
one reader and wrong for another, made without naming who you are writing for. The library author and
the application developer make *opposite* correct calls on the same line (§2 vs §3 of the SKILL); the
SRE and the next reader are silent stakeholders who pay later. Each entry below is a wrong/right
*audience* contrast with a primary-source citation. RIGHT examples build clean under `gofmt`, `go vet`,
and `go test` on Go 1.25/1.26. The measure-first method is `go-perf-methodology`; the dual-axis policy
is `go-idiomatic-discipline`.

---

## 1. Library forces an allocation on every caller

**The problem:** A package API returns a freshly allocated `string`/`[]byte` on a path callers invoke
in *their* hot loop, with no zero-alloc alternative. The library author cannot profile the caller, so
the only safe move is to **not foreclose** the caller's hot path — "avoid the temptation to optimize
upfront for every single use case … You can neither read minds nor predict the future"
([go-perfbook](https://github.com/dgryski/go-perfbook)). Forcing the alloc is *premature pessimization*:
"writing code that is slower than it needs to be … when equivalently complex code would be faster"
(Herb Sutter, via [go-perfbook](https://github.com/dgryski/go-perfbook)).

```go
// WRONG (library) — every caller eats one allocation per call; no opt-out
func (e *Encoder) Hex(b []byte) string { return hex.EncodeToString(b) }

// RIGHT (library) — offer the Append form; the caller owns (and can reuse) the buffer → 0 allocs
func (e *Encoder) AppendHex(dst, b []byte) []byte { return hex.AppendEncode(dst, b) }
// keep an EncodeToString convenience too — but the hot caller now has a zero-alloc path
```

*Source: [go-perfbook](https://github.com/dgryski/go-perfbook); [encoding/hex AppendEncode](https://pkg.go.dev/encoding/hex#AppendEncode). Depth: SKILL §2. Routes: `go-perf-strings-bytes-zerocopy`.*

---

## 2. Library copies a `[]byte` into a `string` just to read it

**The problem:** A library function takes `string` for a read-only argument, forcing every caller who
already holds a `[]byte` (the common case for I/O and network code) to allocate a copy at the call
site. Accepting `[]byte` (or both, via a sibling) lets the caller avoid the copy entirely — the stdlib
does this with `bytes` mirroring `strings` and `m[string(b)]`-style no-copy keys.

```go
// WRONG (library) — caller has a []byte from a socket; this signature forces a string copy
func ParseHeader(s string) (Header, error)

// RIGHT (library) — accept []byte; the caller passes bytes with no copy, string callers do string(b)
func ParseHeader(b []byte) (Header, error)
// (or offer both ParseHeader(string) and ParseHeaderBytes([]byte), as bytes/strings do)
```

*Source: [go-perfbook](https://github.com/dgryski/go-perfbook) (common case); [Go Proverbs](https://go-proverbs.github.io/). Depth: SKILL §2. Routes: `go-perf-strings-bytes-zerocopy`.*

---

## 3. Library exposes `unsafe` in its public API

**The problem:** To save a copy, a package returns a string that aliases a caller-owned (or
internally-pooled) `[]byte` via `unsafe.String`, or exports a type whose contract depends on the caller
honoring an aliasing/lifetime invariant. The caller cannot audit your invariants, and the race detector
and `go vet` won't catch a violation. `unsafe` may live *inside* the implementation behind a safe,
copying-by-contract signature — never in the exported surface.

```go
// WRONG (library) — public API hands back a string aliasing a pooled buffer; caller can't see the rule
func (d *Decoder) Token() string { return unsafe.String(&d.buf[0], d.n) } // dangles when buf is reused

// RIGHT (library) — the public contract returns an owned copy; unsafe (if any) stays internal
func (d *Decoder) Token() string { return string(d.buf[:d.n]) } // safe by contract; alias only internally
```

*Source: [Go Proverbs](https://go-proverbs.github.io/) ("Clear is better than clever"); [go-perfbook](https://github.com/dgryski/go-perfbook). Depth: SKILL §2, §5. Routes: `go-perf-strings-bytes-zerocopy`, `go-perf-simd`.*

---

## 4. Library over-fits one caller's microbenchmark

**The problem:** One user reports a 3% slowdown on their workload; the maintainer complicates the API
(an extra config knob, a specialized fast path) to win that one benchmark — taxing every *other* caller
with a worse API. The library author optimizes the **distribution** of unknown callers, not one sample.
go-perfbook's escape hatch: "a reasonable answer might be 'Then use this other package over here'. A
package should 'do one thing well'" ([go-perfbook](https://github.com/dgryski/go-perfbook)).

```go
// WRONG (library) — a mode flag bolted on to win one reporter's bench; now everyone reasons about it
func New(opts ...Option) *Client // ...with WithUltraFastModeForUserXWorkload()

// RIGHT (library) — keep the API clear for the distribution; point the outlier at a specialized package
func New(opts ...Option) *Client // documented allocation behavior; no one-caller special case
```

*Source: [go-perfbook](https://github.com/dgryski/go-perfbook) ("do one thing well"). Depth: SKILL §2.*

---

## 5. App developer micro-optimizes a cold path

**The problem:** The application developer — who *can* profile — instead hand-optimizes a function that
never appears hot (startup config parsing, a once-per-deploy migration), trading clarity for nothing.
The app dev's bar is "the profile ranked this in the top of `-cum`." Amdahl: "doubling speed in a
routine consuming 5% of runtime yields only 2.5% total improvement"
([go-perfbook](https://github.com/dgryski/go-perfbook)); and "the fastest code is the code that's never
run" ([go-perfbook](https://github.com/dgryski/go-perfbook)) — first ask if it runs hot at all.

```text
# WRONG (app) — "I made loadConfig 3x faster!"  (loadConfig runs once at boot, 0.02% of runtime)
#   net effect: ~0.006%, paid for in readability the team now maintains

# RIGHT (app) — profile ranks the real cost; optimize the top of -cum, leave cold code clear
go tool pprof -top -cum cpu.prof   # the request path is 70% of CPU — that is where clarity may be spent
```

*Source: [go-perfbook](https://github.com/dgryski/go-perfbook) (Amdahl, "code that's never run"). Depth: SKILL §3, §6. Routes: `go-perf-methodology`.*

---

## 6. No `pprof` labels, so the SRE can't slice the profile at 3am

**The problem:** The service exposes `net/http/pprof`, but every request type lands in the same
unlabeled CPU profile. On-call pulls a profile during an incident and sees one undifferentiated blob —
they can't tell whether `/checkout` or `/search` is burning the CPU. Labels cost nothing in clarity and
make the running service diagnosable under fire.

```go
// WRONG (app) — handler does the work with no labels; the prod profile can't be sliced by endpoint
func handle(w http.ResponseWriter, r *http.Request) { doWork(r.Context(), r) }

// RIGHT (app) — label the work by request type; on-call slices ONE profile by endpoint
func handle(w http.ResponseWriter, r *http.Request) {
	pprof.Do(r.Context(), pprof.Labels("endpoint", r.URL.Path), func(ctx context.Context) {
		doWork(ctx, r)
	})
}
```

*Source: [runtime/pprof Labels](https://pkg.go.dev/runtime/pprof#Labels). Depth: SKILL §4. Routes: `go-perf-pprof-profiling`.*

---

## 7. No `GOMEMLIMIT`, so the pod OOM-kills instead of GCing

**The problem:** A containerized service has a hard memory cap but no soft limit set, so a transient
allocation spike pushes it past the cgroup limit and the kernel OOM-kills the pod — a crash loop the SRE
has to firefight — instead of the runtime collecting harder and absorbing the spike as a latency blip.
`GOMEMLIMIT` (a soft limit) makes the GC work harder near the ceiling rather than letting the heap run
into the hard cap.

```text
# WRONG — no soft limit; a spike crosses the cgroup hard cap → OOMKilled → restart → repeat
#   (the SRE sees CrashLoopBackOff, not a metric they can reason about)

# RIGHT — soft limit below the cgroup cap; the runtime GCs harder under pressure instead of dying
GOMEMLIMIT=3500MiB ./server     # container limit 4GiB; leave headroom for non-heap memory
```

*Source: [Go GC Guide — GOMEMLIMIT](https://go.dev/doc/gc-guide). Depth: SKILL §4. Routes: `go-perf-gc-tuning`.*

---

## 8. A clever `unsafe` trick taxes every future reader for 3ns on a cold path

**The problem:** A contributor replaces a clear conversion with an `unsafe` pointer trick that shaves
3ns — on a path no profile flagged. It is not a speedup the service can feel; it is a latent
aliasing/lifetime bug that every future reader must re-audit before touching the function, and the race
detector can't see it. "Optimization is a form of refactoring … at the cost of readability"
([go-perfbook](https://github.com/dgryski/go-perfbook)); the next reader is the audience, and "Clear is
better than clever" ([Go Proverbs](https://go-proverbs.github.io/)).

```go
// WRONG — unsafe alias to "save" 3ns on a cold path; every future edit must re-verify the lifetime
func key(b []byte) string { return unsafe.String(&b[0], len(b)) } // and panics on len(b)==0

// RIGHT — the obvious conversion; on a cold path the copy is free in practice and the code is auditable
func key(b []byte) string { return string(b) }
```

*Source: [go-perfbook](https://github.com/dgryski/go-perfbook); [Go Proverbs](https://go-proverbs.github.io/). Depth: SKILL §5, §6. Routes: `go-idiomatic-discipline`, `go-perf-strings-bytes-zerocopy`.*

---

## 9. Library hides a per-call allocation it never documents

**The problem:** A package method allocates on every call, but the doc comment is silent. A caller
optimizing *their* hot path can't see the cost without a heap profile, and a `New`-style constructor
that only zeroes fields forces a heap object where a useful zero value would have cost nothing. The
library author owes callers a documented allocation contract and a usable zero value — "Make the zero
value useful" ([Go Proverbs](https://go-proverbs.github.io/)).

```go
// WRONG (library) — undocumented per-call alloc + a constructor that only zeroes
func NewBuffer() *Buffer { return &Buffer{} }       // forces a heap object on every caller
func (b *Buffer) Add(x int) { b.s = append(b.s, x) } // doc says nothing about growth/alloc

// RIGHT (library) — zero value works; document allocation behavior so the hot caller can plan
type Buffer struct{ s []int } // usable at zero value, like bytes.Buffer / strings.Builder
// Add appends x; it may allocate when capacity is exceeded. Call Grow(n) to preallocate.
func (b *Buffer) Add(x int) { b.s = append(b.s, x) }
```

*Source: [Go Proverbs](https://go-proverbs.github.io/) ("Make the zero value useful"); [strings.Builder](https://pkg.go.dev/strings#Builder). Depth: SKILL §2. Routes: `go-perf-slices`.*

---

## 10. "Make it faster" with no named audience

**The problem:** The request is "make this faster," and the model trades clarity for speed without
asking *for whom* — shipping an `Append` form into a cold app path, or an `unsafe` trick into a public
library API, or hand-tuning a function the SRE then can't read in a flame graph. "Faster" is undefined
until the audience is named: the library author optimizes the distribution of unknown callers, the app
dev the profiled hot path, the SRE diagnosability, the next reader pays for everything else.

```text
# WRONG — jump straight to a micro-optimization; no audience, no profile, no idea who benefits

# RIGHT — name the audience first, and it tells you which way clarity-vs-speed bends:
#   library author?  → don't pessimize the common case; offer Append/[]byte; no unsafe in the API
#   app developer?   → profile; optimize only the proven hot path (go-perf-methodology)
#   SRE?             → labels, runtime/metrics, GOMEMLIMIT — free, no clarity cost
#   next reader?     → "Clear is better than clever"; spend clarity only on a measured win
```

*Source: [go-perfbook](https://github.com/dgryski/go-perfbook); [Go Proverbs](https://go-proverbs.github.io/). Depth: SKILL §1, §6. Routes: `go-idiomatic-discipline`, `go-perf-methodology`.*
