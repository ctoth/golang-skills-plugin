# Common Go Channel & Select Mistakes
## Contents

- [1. Closing a channel from the receiver side](#1-closing-a-channel-from-the-receiver-side)
- [2. Closing a channel that has multiple senders](#2-closing-a-channel-that-has-multiple-senders)
- [3. Sending on a closed channel](#3-sending-on-a-closed-channel)
- [4. Picking a buffer size to hide a synchronization bug](#4-picking-a-buffer-size-to-hide-a-synchronization-bug)
- [5. Dropping the , ok so a closed channel's zero looks like real data](#5-dropping-the-ok-so-a-closed-channels-zero-looks-like-real-data)
- [6. select with default in a tight loop — busy-waiting](#6-select-with-default-in-a-tight-loop-busy-waiting)
- [7. A closed channel left in a select — busy-loop fixed with the nil trick](#7-a-closed-channel-left-in-a-select-busy-loop-fixed-with-the-nil-trick)
- [8. A goroutine blocked forever on a send nobody receives (leak)](#8-a-goroutine-blocked-forever-on-a-send-nobody-receives-leak)
- [9. Using a channel where a Mutex is simpler](#9-using-a-channel-where-a-mutex-is-simpler)
- [10. Ranging over a channel the sender never closes](#10-ranging-over-a-channel-the-sender-never-closes)


Anti-patterns in LLM-generated Go channel code, each with wrong/right code and a primary-source
citation. The policy root (`go-idiomatic-discipline`) bans fighting the language; this file holds the
channel-mechanics depth. RIGHT examples are taken from a module that builds clean under `gofmt`,
`go vet`, and `go test` on Go 1.26.

---

## 1. Closing a channel from the receiver side

**The problem:** The model closes a channel in the receiving goroutine to "tell the sender to stop." Closing means "no more values will be sent" ([Spec — Close](https://go.dev/ref/spec#Close)), so it belongs to the sender. A receiver that closes leaves the real sender's next send to panic. To signal "stop" *to* a sender, use a separate done channel the sender selects on.

```go
// WRONG — receiver closes the data channel; the producer's next send panics
func consume(ch chan int) {
	for v := range ch {
		if v < 0 {
			close(ch) // receiver must never close — sender now panics on send
			return
		}
	}
}

// RIGHT — signal the sender with a done channel; the SENDER closes its data channel
func consume(ch <-chan int, done chan<- struct{}) {
	for v := range ch {
		if v < 0 {
			close(done) // ask the producer to stop; it owns and closes ch
			return
		}
	}
}
```

*Source: [Spec — Close](https://go.dev/ref/spec#Close); [Pipelines](https://go.dev/blog/pipelines). Depth: SKILL §3.*

---

## 2. Closing a channel that has multiple senders

**The problem:** Several goroutines send on one channel, and one of them closes it when "done." A second sender then sends on the closed channel (panic), or a second sender also closes it (panic). "Sending to or closing a closed channel causes a run-time panic" ([Spec — Close](https://go.dev/ref/spec#Close)). With fan-in, no individual sender may close; close once after *all* senders have finished, coordinated by a `WaitGroup`.

```go
// WRONG — each worker closes out; the first close makes every other worker's send/close panic
func fanIn(workers []worker, out chan<- int) {
	for _, w := range workers {
		go func(w worker) {
			for v := range w.results() {
				out <- v
			}
			close(out) // multiple closers → panic
		}(w)
	}
}

// RIGHT — workers only send; a single closer closes once after all have stopped
func fanIn(workers []worker, out chan int) {
	var wg sync.WaitGroup
	for _, w := range workers {
		wg.Add(1)
		go func(w worker) {
			defer wg.Done()
			for v := range w.results() {
				out <- v
			}
		}(w)
	}
	go func() { wg.Wait(); close(out) }() // exactly one close, after the last send
}
```

*Source: [Spec — Close](https://go.dev/ref/spec#Close). Depth: SKILL §3; goroutine lifetime in `go-concurrency-goroutines`.*

---

## 3. Sending on a closed channel

**The problem:** The model reuses or sends to a channel after closing it — e.g. closes in a cleanup path, then a late goroutine sends. The send is fatal and cannot be recovered into a normal flow: "A send on a closed channel proceeds by causing a run-time panic" ([Spec — Send](https://go.dev/ref/spec#Send_statements)). The fix is structural — stop every sender before closing — not a `recover`.

```go
// WRONG — close, then a straggler send panics the process
close(ch)
go func() { ch <- compute() }() // may run after close → panic

// RIGHT — ensure all sends are done before the close (sender owns the close)
go func() {
	defer close(ch)   // close happens only after the send below completes
	ch <- compute()
}()
```

*Source: [Spec — Send](https://go.dev/ref/spec#Send_statements). Depth: SKILL §4.*

---

## 4. Picking a buffer size to hide a synchronization bug

**The problem:** A send "blocks forever," so the model enlarges the buffer until the symptom disappears — `make(chan T, 1000)`. The buffer only delays the block and hides backpressure. "Channels should usually have a size of one or be unbuffered ... Any other size must be subject to a high level of scrutiny" ([Uber](https://github.com/uber-go/guide/blob/master/style.md#channel-size-is-one-or-none)). The real fix is a receiver, or a buffer sized to a *real* bound.

```go
// WRONG — magic buffer to stop a send from blocking; nobody is reading, so it breaks again at scale
out := make(chan Result, 1000)
for _, j := range jobs {
	out <- process(j) // works until job 1001, then blocks anyway
}

// RIGHT — unbuffered with a concurrent receiver (synchronized handoff) ...
out := make(chan Result)
go func() {
	for _, j := range jobs {
		out <- process(j)
	}
	close(out)
}()
for r := range out { use(r) }

// RIGHT — ... or a buffer sized to a known, finite count
out := make(chan Result, len(jobs)) // exactly len(jobs) sends, never more
```

*Source: [Uber — Channel Size is One or None](https://github.com/uber-go/guide/blob/master/style.md#channel-size-is-one-or-none). Depth: SKILL §5.*

---

## 5. Dropping the `, ok` so a closed channel's zero looks like real data

**The problem:** The model receives with `v := <-ch` and treats the result as a value. After the channel closes, the receive keeps returning the zero value immediately ([Spec — Receive](https://go.dev/ref/spec#Receive_operator)), so a bare receive cannot tell "sender sent 0" from "channel closed." The comma-ok form reports it: `ok` is "false if it is a zero value generated because the channel is closed and empty" ([Spec — Receive](https://go.dev/ref/spec#Receive_operator)).

```go
// WRONG — after close, this spins forever feeding 0 into process(); the zero is not real data
for {
	v := <-ch
	process(v)
}

// RIGHT — comma-ok stops the loop when the channel is closed
for {
	v, ok := <-ch
	if !ok {
		break
	}
	process(v)
}

// RIGHT — range is the same rule, packaged
for v := range ch {
	process(v)
}
```

*Source: [Spec — Receive operator](https://go.dev/ref/spec#Receive_operator). Depth: SKILL §4.*

---

## 6. `select` with `default` in a tight loop — busy-waiting

**The problem:** The model wraps a blocking receive in `select { case ...: default: }` inside a `for`, expecting "wait for a value." Because `default` runs whenever no case is ready ([Spec — Select](https://go.dev/ref/spec#Select_statements)), the loop spins at full CPU polling the channel. If you want to wait, drop the `default` and let the select block; use `default` only for a genuine one-shot non-blocking try.

```go
// WRONG — pegs a CPU core spinning when ch is empty
for {
	select {
	case v := <-ch:
		process(v)
	default:
		// nothing to do — but we loop right back and spin
	}
}

// RIGHT — no default: the select blocks until a value (or cancellation) is ready
for {
	select {
	case v := <-ch:
		process(v)
	case <-ctx.Done():
		return ctx.Err()
	}
}
```

*Source: [Spec — Select statements](https://go.dev/ref/spec#Select_statements). Depth: SKILL §7.*

---

## 7. A closed channel left in a `select` — busy-loop fixed with the nil trick

**The problem:** A `select` loop multiplexes two input channels; when one closes, its `case v, ok := <-in` becomes *permanently ready* (a closed channel always proceeds), so the select fires it on every iteration with the zero value and burns CPU. Setting the closed channel's variable to `nil` disables that case — "communication on nil channels can never proceed" ([Spec — Select](https://go.dev/ref/spec#Select_statements)).

```go
// WRONG — after a closes, `case <-a` is always ready and spins, never letting b make progress
for {
	select {
	case v := <-a:
		out <- v       // once a is closed: fires forever with v == 0
	case v := <-b:
		out <- v
	}
}

// RIGHT — nil out each channel as it closes; the loop ends when both are nil
for a != nil || b != nil {
	select {
	case v, ok := <-a:
		if !ok {
			a = nil    // disable this case
			continue
		}
		out <- v
	case v, ok := <-b:
		if !ok {
			b = nil
			continue
		}
		out <- v
	}
}
```

*Source: [Spec — Select statements](https://go.dev/ref/spec#Select_statements); [Spec — Receive operator](https://go.dev/ref/spec#Receive_operator). Depth: SKILL §8.*

---

## 8. A goroutine blocked forever on a send nobody receives (leak)

**The problem:** A goroutine sends on an unbuffered channel, but the receiver took an early return (timeout, error, found-what-it-wanted) and will never receive. The sender blocks on the send forever and the goroutine — plus everything it holds — leaks. "A send on an unbuffered channel can proceed if a receiver is ready" ([Spec — Send](https://go.dev/ref/spec#Send_statements)); if none ever will, the send never completes. Give the sender an escape via `select` on a done/ctx channel (or size the buffer to the exact number of sends).

```go
// WRONG — if the caller returns after the first result, the second goroutine blocks on send forever
func first(a, b func() int) int {
	ch := make(chan int) // unbuffered
	go func() { ch <- a() }()
	go func() { ch <- b() }()
	return <-ch // takes one value; the other goroutine is stuck on its send → leak
}

// RIGHT — buffer for every sender so no send blocks, OR select on ctx.Done() in the senders
func first(a, b func() int) int {
	ch := make(chan int, 2) // room for both sends; the unread one just sits in the buffer
	go func() { ch <- a() }()
	go func() { ch <- b() }()
	return <-ch
}
```

*Source: [Spec — Send statements](https://go.dev/ref/spec#Send_statements). Depth: SKILL §5; goroutine leaks owned by `go-concurrency-goroutines`.*

---

## 9. Using a channel where a `Mutex` is simpler

**The problem:** The model guards one shared counter or map behind a goroutine-plus-channel "server" because "share memory by communicating." For protecting a single piece of state, that imports a concurrency primitive's full failure surface (deadlock, leak, panic) to do a lock's job. "Channels orchestrate; mutexes serialize" ([Go Proverbs](https://go-proverbs.github.io/)) — hand-offs want a channel; shared-state protection wants a `Mutex`.

```go
// WRONG — a whole goroutine + channels to protect one integer
type Counter struct{ inc chan struct{}; get chan chan int }
// ... plus a run loop, a started goroutine to leak, and a select ...

// RIGHT — a zero-value Mutex guarding the field
type Counter struct {
	mu sync.Mutex
	n  int
}

func (c *Counter) Inc()      { c.mu.Lock(); c.n++; c.mu.Unlock() }
func (c *Counter) Value() int { c.mu.Lock(); defer c.mu.Unlock(); return c.n }
```

*Source: [Go Proverbs](https://go-proverbs.github.io/); [Effective Go](https://go.dev/doc/effective_go). Depth: SKILL §10; `Mutex` mechanics owned by `go-sync-primitives`.*

---

## 10. Ranging over a channel the sender never closes

**The problem:** A consumer does `for v := range ch` but the producer finishes without `close(ch)`. `range` receives until the channel is closed ([Spec — Receive](https://go.dev/ref/spec#Receive_operator)); with no close, it blocks forever after the last value and the consumer goroutine hangs (a "why does my range over a channel never end" deadlock). The sender must close when its sends are done: "stages close their outbound channels when all the send operations are done" ([Pipelines](https://go.dev/blog/pipelines)).

```go
// WRONG — producer never closes; the range below blocks forever after the 3 sends
func produce(ch chan<- int) {
	for i := 0; i < 3; i++ {
		ch <- i
	}
	// missing close(ch) — the consumer's range hangs
}

// RIGHT — the sender closes when done; range then terminates cleanly
func produce(ch chan<- int) {
	defer close(ch)
	for i := 0; i < 3; i++ {
		ch <- i
	}
}
```

*Source: [Spec — Receive operator](https://go.dev/ref/spec#Receive_operator); [Pipelines](https://go.dev/blog/pipelines). Depth: SKILL §4, §3.*
