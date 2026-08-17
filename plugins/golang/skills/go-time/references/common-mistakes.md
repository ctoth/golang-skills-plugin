# Common Go Time Mistakes
## Contents

- [1. Comparing time.Time with ==](#1-comparing-timetime-with)
- [2. strftime-style layout instead of the reference date](#2-strftime-style-layout-instead-of-the-reference-date)
- [3. Bare integer where a Duration is wanted (time.Sleep(1) sleeps 1ns)](#3-bare-integer-where-a-duration-is-wanted-timesleep1-sleeps-1ns)
- [4. Assuming a Duration literal 5 means seconds](#4-assuming-a-duration-literal-5-means-seconds)
- [5. Using the wall clock to measure elapsed time](#5-using-the-wall-clock-to-measure-elapsed-time)
- [6. A time.Ticker that is never Stop()ped](#6-a-timeticker-that-is-never-stopped)
- [7. time.After in a hot select loop](#7-timeafter-in-a-hot-select-loop)
- [8. Ignoring the time.Parse error](#8-ignoring-the-timeparse-error)
- [9. Comparing/keying times across zones without Equal](#9-comparingkeying-times-across-zones-without-equal)
- [10. Treating the zero time.Time as "now" or "unset", or using omitempty](#10-treating-the-zero-timetime-as-now-or-unset-or-using-omitempty)


Anti-patterns in LLM-generated Go `time` code, each with wrong/right code and a primary-source
citation. The policy root (`go-idiomatic-discipline`) bans the swallowed `time.Parse` error; this file
holds the depth for `==`-vs-`Equal`, the reference layout, `Duration` units, timers/tickers, and
elapsed-time measurement. RIGHT examples come from a module that builds clean under `gofmt`, `go vet`,
and `go test` on Go 1.26; the behaviors marked "verified" are the actual test output.

---

## 1. Comparing `time.Time` with `==`

**The problem:** The model uses `==` to compare two times and is surprised when values for the same instant test unequal. `==` compares every struct field — the wall reading, the monotonic reading, and the `Location`. "Note that the Go == operator compares not just the time instant but also the Location and the monotonic clock reading" ([time](https://pkg.go.dev/time)). A `time.Now()` value carries a monotonic reading; the same value after a JSON/DB round-trip does not, so `==` is false even though they name the same instant.

```go
// WRONG — same instant, but == is false when one side lost its monotonic reading
if got == want { ... }

// RIGHT — Equal compares the instant and handles a missing monotonic reading
if got.Equal(want) { ... }
```

*Source: [time](https://pkg.go.dev/time); [time, Monotonic Clocks](https://pkg.go.dev/time#hdr-Monotonic_Clocks). Verified: `time.Now()` vs its marshal round-trip — `==` is false, `.Equal()` is true. Depth: this skill, §1.*

---

## 2. strftime-style layout instead of the reference date

**The problem:** The model writes `%Y-%m-%d` (or `%H:%M:%S`) into `Format`/`Parse`. Go's layout is the reference time `Mon Jan 2 15:04:05 MST 2006` arranged as you want it, not `%`-directives — so the `%Y` is emitted as literal text.

```go
// WRONG — directives are not interpreted; output contains literal "%Y-%m-%d"
s := t.Format("%Y-%m-%d")

// RIGHT — the reference date IS the layout (or use the named constant)
s := t.Format("2006-01-02")     // => "2026-06-25"  (verified)
s = t.Format(time.DateOnly)     // same thing, named
```

*Source: [time](https://pkg.go.dev/time); [time constants](https://pkg.go.dev/time#pkg-constants). Verified: `Format("2006-01-02")` => `"2026-06-25"`. Depth: this skill, §2.*

---

## 3. Bare integer where a `Duration` is wanted (`time.Sleep(1)` sleeps 1ns)

**The problem:** The model passes a plain number to a duration parameter, expecting seconds. "A Duration represents the elapsed time between two instants as an int64 nanosecond count" ([time](https://pkg.go.dev/time)) — so `time.Sleep(1)` sleeps one *nanosecond*, and `WithTimeout(ctx, 30)` is a 30-nanosecond deadline.

```go
// WRONG — nanoseconds; effectively no sleep / no timeout
time.Sleep(5)
ctx, cancel := context.WithTimeout(ctx, 30)

// RIGHT — multiply by the unit constant
time.Sleep(5 * time.Second)
ctx, cancel := context.WithTimeout(ctx, 30*time.Second)
```

*Source: [time](https://pkg.go.dev/time). Verified: `time.Duration(1) != time.Second`; `time.Second == 1_000_000_000` ns. Depth: this skill, §3.*

---

## 4. Assuming a `Duration` literal `5` means seconds

**The problem:** A variant of #3 in arithmetic: the model writes `timeout := 5` and later passes `timeout` to a duration API, or computes `n * 60` expecting minutes. The unit must be a `time.X` constant; otherwise the value is nanoseconds.

```go
// WRONG — retries after 5 nanoseconds, not 5 seconds
backoff := time.Duration(5)
time.Sleep(backoff)

// RIGHT — attach the unit
backoff := 5 * time.Second
// from an external number n:
backoff = time.Duration(n) * time.Second
```

*Source: [time](https://pkg.go.dev/time). Verified: `time.Duration(5) != 5*time.Second`. Depth: this skill, §3.*

---

## 5. Using the wall clock to measure elapsed time

**The problem:** The model subtracts two wall-clock times (or strips the monotonic reading first) to time an operation. An NTP correction or DST change can make the result negative or wrong. `time.Since` "is shorthand for `time.Now().Sub(t)`" ([time](https://pkg.go.dev/time)) and uses the monotonic clock, which only moves forward.

```go
// WRONG — Round(0) drops the monotonic reading; subtraction is wall-clock, jumpy
start := time.Now().Round(0)
do()
elapsed := time.Now().Sub(start)

// RIGHT — Since uses the monotonic reading; non-negative, jump-immune
start := time.Now()
do()
elapsed := time.Since(start)
```

*Source: [time](https://pkg.go.dev/time); [time, Monotonic Clocks](https://pkg.go.dev/time#hdr-Monotonic_Clocks). Verified: `time.Since(start) >= 0`. Depth: this skill, §4.*

---

## 6. A `time.Ticker` that is never `Stop()`ped

**The problem:** The model creates a ticker in a loop and never stops it, so it keeps firing after the loop is done. Even on Go 1.23+ (where an unreferenced ticker can be GC'd) you should `Stop()` for correctness — to stop the work — and the doc note that "The Stop method is no longer necessary to help the garbage collector" ([time](https://pkg.go.dev/time)) is about memory, not about whether ticks keep arriving.

```go
// WRONG — ticker is never stopped; keeps ticking, and on <1.23 it also leaks
ticker := time.NewTicker(time.Second)
for range ticker.C { poll() }

// RIGHT — defer Stop; exit on context cancellation
ticker := time.NewTicker(time.Second)
defer ticker.Stop()
for {
	select {
	case <-ctx.Done():
		return ctx.Err()
	case <-ticker.C:
		poll()
	}
}
```

*Source: [time](https://pkg.go.dev/time); [Go 1.23](https://go.dev/doc/go1.23). Depth: this skill, §5; routes to `go-concurrency-goroutines`, `go-context`.*

---

## 7. `time.After` in a hot `select` loop

**The problem:** The model puts `time.After(d)` in a `select` inside a frequently-iterating loop. Each iteration allocates a new timer; pre-1.23 each lived until it fired (a leak under a fast inner channel), and even on 1.23+ it is needless allocation. Prefer a single context deadline or one reusable `NewTimer`.

```go
// WRONG — a fresh timer every iteration
for {
	select {
	case v := <-work:
		handle(v)
	case <-time.After(time.Minute):
		return errTimeout
	}
}

// RIGHT — one deadline for the whole loop
ctx, cancel := context.WithTimeout(ctx, time.Minute)
defer cancel()
for {
	select {
	case v := <-work:
		handle(v)
	case <-ctx.Done():
		return ctx.Err()
	}
}
```

*Source: [time](https://pkg.go.dev/time); [Go 1.23](https://go.dev/doc/go1.23). Depth: this skill, §5; routes to `go-context`.*

---

## 8. Ignoring the `time.Parse` error

**The problem:** The model discards the error from `time.Parse`, so a malformed timestamp becomes the zero `Time` (`0001-01-01T00:00:00Z`) with no signal. `Parse` returns `(Time, error)`; the error reports a layout mismatch, an out-of-range field, or a bad zone.

```go
// WRONG — bad input => zero Time, silently (policy-root violation)
t, _ := time.Parse(time.RFC3339, raw)

// RIGHT — check, wrap, return
t, err := time.Parse(time.RFC3339, raw)
if err != nil {
	return time.Time{}, fmt.Errorf("parsing timestamp %q: %w", raw, err)
}
```

*Source: [time](https://pkg.go.dev/time); [CodeReviewComments — Handle Errors](https://go.dev/wiki/CodeReviewComments#handle-errors). Verified: a mismatched layout returns a non-nil error. Depth: this skill, §6; routes to `go-error-handling`.*

---

## 9. Comparing/keying times across zones without `Equal`

**The problem:** The model compares times from different `Location`s (or uses a raw `time.Time` as a map key) and gets wrong results, because `==` compares the `Location` pointer too. `t.Equal(u)` compares the instant regardless of zone or monotonic state; for a map key, normalize first.

```go
// WRONG — same instant in different zones; == is false, map lookups miss
m := map[time.Time]string{}
m[utcTime] = "x"
_, ok := m[utcTime.In(loc)] // ok == false

// RIGHT — compare with Equal; key on a normalized form
if a.Equal(b) { ... }
m2 := map[int64]string{utcTime.UnixNano(): "x"} // stable key, zone-independent
```

*Source: [time](https://pkg.go.dev/time). Depth: this skill, §1 and §7.*

---

## 10. Treating the zero `time.Time` as "now" or "unset", or using `omitempty`

**The problem:** The model assumes `time.Time{}` is the current time or a usable sentinel, or tags it `omitempty` expecting it to drop. The zero value is `0001-01-01 00:00:00 UTC`; use `t.IsZero()` to test it, and in JSON use `omitzero` (Go 1.24) — `omitempty` never drops a struct, so it leaks `"0001-01-01T00:00:00Z"`.

```go
// WRONG — omitempty does NOT drop a zero time.Time; field leaks the year-1 date
type Post struct {
	CreatedAt time.Time `json:"createdAt,omitempty"`
}

// RIGHT — IsZero to test; omitzero (1.24) to drop in JSON
if !p.CreatedAt.IsZero() { ... }
type Post2 struct {
	CreatedAt time.Time `json:"createdAt,omitzero"`
}
```

*Source: [time](https://pkg.go.dev/time); [Go 1.24](https://go.dev/doc/go1.24). Depth: routes to `go-json` (owns omitzero) and `go-version-feature-map` (1.24 floor).*
