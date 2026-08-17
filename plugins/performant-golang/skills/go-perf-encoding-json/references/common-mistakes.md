# Common JSON-Performance Mistakes
## Contents

- [1. json.Marshal per call on a hot path, discarding the buffer](#1-jsonmarshal-per-call-on-a-hot-path-discarding-the-buffer)
- [2. Slurping the whole body into memory before unmarshaling](#2-slurping-the-whole-body-into-memory-before-unmarshaling)
- [3. Decoding into map\[string\]any when the shape is known](#3-decoding-into-mapstringany-when-the-shape-is-known)
- [4. Parsing a large subtree you never use](#4-parsing-a-large-subtree-you-never-use)
- [5. Loading a huge JSON array instead of streaming its elements](#5-loading-a-huge-json-array-instead-of-streaming-its-elements)
- [6. Returning a pooled buffer's Bytes() to the caller](#6-returning-a-pooled-buffers-bytes-to-the-caller)
- [7. Claiming encoding/json/v2 is the default or stable](#7-claiming-encodingjsonv2-is-the-default-or-stable)
- [8. Expecting a faster Marshal from json/v2 (it's a decode win)](#8-expecting-a-faster-marshal-from-jsonv2-its-a-decode-win)
- [9. Adopting easyjson/jsoniter on faith instead of measuring](#9-adopting-easyjsonjsoniter-on-faith-instead-of-measuring)
- [10. Treating tags / omitempty as the performance lever](#10-treating-tags-omitempty-as-the-performance-lever)


JSON anti-patterns in LLM-generated Go performance work — the recurring ways `encoding/json` is used in
a way that allocates too much, re-parses too much, or reaches for the wrong tool. Each has a wrong/right
contrast and a primary-source citation. The skill (`go-perf-encoding-json`) owns the performance depth;
this file holds the recurring failures. RIGHT examples build clean under `gofmt`, `go vet`, and
`go test` on Go 1.25 / 1.26. JSON *correctness* (struct tags, `omitempty`/`omitzero`, the `float64`
precision trap, `DisallowUnknownFields`) lives in `go-json`; `sync.Pool` mechanics live in
`go-perf-sync-pool`; "is JSON even the bottleneck" lives in `go-perf-methodology`.

---

## 1. `json.Marshal` per call on a hot path, discarding the buffer

**The problem:** "Marshal returns the JSON encoding of v" — a freshly allocated `[]byte` **every call**
([encoding/json](https://pkg.go.dev/encoding/json)). In a per-request handler that allocation rate
drives GC frequency. Reuse a `bytes.Buffer` (pooled) with an `Encoder`, which "writes the JSON encoding
of v to the stream" directly ([encoding/json](https://pkg.go.dev/encoding/json)).

```go
// WRONG — a new buffer allocated on every request
func writeJSON(w http.ResponseWriter, v any) {
	b, _ := json.Marshal(v) // alloc per call; error dropped (see go-json)
	w.Write(b)
}

// RIGHT — encode straight to the ResponseWriter (an io.Writer); no intermediate []byte
func writeJSON(w http.ResponseWriter, v any) error {
	if err := json.NewEncoder(w).Encode(v); err != nil {
		return fmt.Errorf("encode response: %w", err)
	}
	return nil
}
```

*Source: [encoding/json](https://pkg.go.dev/encoding/json). Depth: SKILL §1–§2. Pooling: `go-perf-sync-pool`.*

---

## 2. Slurping the whole body into memory before unmarshaling

**The problem:** `io.ReadAll` then `Unmarshal` holds the entire payload in memory before parsing starts.
A `Decoder` "reads and decodes JSON values from an input stream" and "introduces its own buffering"
([encoding/json](https://pkg.go.dev/encoding/json)) — decode straight from the reader.

```go
// WRONG — two passes, full payload buffered in memory
b, _ := io.ReadAll(r.Body)
json.Unmarshal(b, &v)

// RIGHT — one streaming pass
if err := json.NewDecoder(r.Body).Decode(&v); err != nil {
	return fmt.Errorf("decode request: %w", err)
}
```

*Source: [encoding/json](https://pkg.go.dev/encoding/json). Depth: SKILL §2, §5.*

---

## 3. Decoding into `map[string]any` when the shape is known

**The problem:** unmarshaling into an interface allocates a `map[string]any` and **boxes every field**
into an `interface{}`: Unmarshal stores "`float64`, for JSON numbers ... `map[string]any`, for JSON
objects" ([encoding/json](https://pkg.go.dev/encoding/json)). A typed struct writes fields by offset —
no map, no per-field box, no assertion to read them back.

```go
// WRONG — map alloc + interface box per field + assertions everywhere
var m map[string]any
json.Unmarshal(data, &m)
name := m["name"].(string)
qty := int(m["qty"].(float64))

// RIGHT — decode into the shape you need
type Order struct {
	Name string `json:"name"`
	Qty  int    `json:"qty"`
}
var o Order
if err := json.Unmarshal(data, &o); err != nil {
	return fmt.Errorf("decode order: %w", err)
}
```

*Source: [encoding/json](https://pkg.go.dev/encoding/json). Depth: SKILL §3. Precision trap: `go-json`.*

---

## 4. Parsing a large subtree you never use

**The problem:** the model decodes an entire envelope into fully typed structs even though only a
discriminator is read up front, paying to parse a large `Data` subtree on every message. `json.RawMessage`
"can be used to delay JSON decoding" ([encoding/json](https://pkg.go.dev/encoding/json)) — capture the
subtree as raw bytes and decode it only in the branch that needs it.

```go
// WRONG — Payload always fully decoded, even when Type doesn't need it
type Msg struct {
	Type    string         `json:"type"`
	Payload map[string]any `json:"payload"` // big, eagerly parsed every time
}

// RIGHT — Payload stays raw; parsed lazily per case
type Msg struct {
	Type    string          `json:"type"`
	Payload json.RawMessage `json:"payload"`
}
func dispatch(b []byte) error {
	var m Msg
	if err := json.Unmarshal(b, &m); err != nil {
		return err
	}
	if m.Type == "metric" { // only this branch pays the decode cost
		var mt Metric
		return json.Unmarshal(m.Payload, &mt)
	}
	return nil // large payloads of other types never parsed
}
```

*Source: [encoding/json](https://pkg.go.dev/encoding/json). Depth: SKILL §4.*

---

## 5. Loading a huge JSON array instead of streaming its elements

**The problem:** unmarshaling a multi-gigabyte `[...]` into one `[]T` forces the whole array into memory.
Stream element-by-element: "Token returns the next JSON token" and "More reports whether there is another
element in the current array or object being parsed" ([encoding/json](https://pkg.go.dev/encoding/json)).

```go
// WRONG — entire array materialized at once
var all []Record
json.NewDecoder(r).Decode(&all) // O(file size) memory

// RIGHT — constant memory, one element at a time
dec := json.NewDecoder(r)
if _, err := dec.Token(); err != nil { // opening '['
	return err
}
for dec.More() {
	var rec Record
	if err := dec.Decode(&rec); err != nil {
		return fmt.Errorf("decode element: %w", err)
	}
	process(rec)
}
```

*Source: [encoding/json](https://pkg.go.dev/encoding/json). Depth: SKILL §5. I/O sizing: `go-perf-buffered-io`.*

---

## 6. Returning a pooled buffer's `Bytes()` to the caller

**The problem:** pooling the encode buffer is right, but returning `buf.Bytes()` hands out a slice that
aliases storage the pool will reuse — the next `Get` overwrites the caller's data. Copy it out before
returning the buffer.

```go
// WRONG — buf goes back to the pool; the returned slice is now a time bomb
func encode(v any) []byte {
	buf := bufPool.Get().(*bytes.Buffer)
	buf.Reset()
	json.NewEncoder(buf).Encode(v)
	out := buf.Bytes() // aliases pooled storage!
	bufPool.Put(buf)
	return out
}

// RIGHT — copy out, then return the buffer
func encode(v any) ([]byte, error) {
	buf := bufPool.Get().(*bytes.Buffer)
	defer func() { buf.Reset(); bufPool.Put(buf) }()
	if err := json.NewEncoder(buf).Encode(v); err != nil {
		return nil, fmt.Errorf("encode: %w", err)
	}
	return append([]byte(nil), buf.Bytes()...), nil
}
```

*Source: [encoding/json](https://pkg.go.dev/encoding/json) (Encoder). Depth: SKILL §2. Pooling: `go-perf-sync-pool`.*

---

## 7. Claiming `encoding/json/v2` is the default or stable

**The problem:** the model writes `import "encoding/json/v2"` in ordinary production code, or asserts v2
is now standard. It is an **opt-in Go 1.25 experiment**: it "can be enabled by setting the environment
variable `GOEXPERIMENT=jsonv2` at build time" ([Go 1.25](https://go.dev/doc/go1.25)) and "is experimental,
and not subject to the Go 1 compatibility promise. It only exists when building with the
`GOEXPERIMENT=jsonv2` environment variable set" ([encoding/json/v2](https://pkg.go.dev/encoding/json/v2)).

```text
# WRONG — assert v2 is the default; import it in normal code
"Use encoding/json/v2, it's the faster standard package now."   # it is NOT default

# RIGHT — keep v1 in source; A/B the new engine via the experiment, no code change
GOEXPERIMENT=jsonv2 go test ./...   # v1 is reimplemented on v2 under the flag
#   "Marshaling and unmarshaling behavior is unaffected, but the text of errors ... may change"
```

When the flag *is* set, v1 "uses the new JSON implementation" with behavior unaffected
([Go 1.25](https://go.dev/doc/go1.25)) — so you get the decode speedup ("decoding is substantially
faster") without importing v2 at all.

*Source: [Go 1.25](https://go.dev/doc/go1.25), [encoding/json/v2](https://pkg.go.dev/encoding/json/v2). Depth: SKILL §7. Version: `go-version-feature-map`.*

---

## 8. Expecting a faster Marshal from json/v2 (it's a decode win)

**The problem:** the model reaches for v2 (or its experiment) hoping to speed up encoding. v2's gain is
overwhelmingly on the decode side: "In general, encoding performance is at parity between the
implementations and decoding is substantially faster in the new one" ([Go 1.25](https://go.dev/doc/go1.25));
the blog measures `Unmarshal` "improvements of up to 10x" while `Marshal` is "roughly at parity"
([jsonv2 blog](https://go.dev/blog/jsonv2-exp)). If marshaling is the bottleneck, the lever is fewer
allocations (§1) or a codegen library (§9), not v2.

```text
# WRONG — "switch to json/v2 to make our Marshal-heavy export faster"   # ~parity, no win

# RIGHT — for a marshal-bound path: pool the buffer (§1), or measure a codegen library;
#   reserve json/v2 for decode-heavy workloads where it's "up to 10x"
```

*Source: [Go 1.25](https://go.dev/doc/go1.25), [jsonv2 blog](https://go.dev/blog/jsonv2-exp). Depth: SKILL §7.*

---

## 9. Adopting easyjson/jsoniter on faith instead of measuring

**The problem:** the model swaps in a third-party library citing its README's headline multiplier as if it
were guaranteed. easyjson "outperforms the standard `encoding/json` package by a factor of 4-5x"
([easyjson](https://github.com/mailru/easyjson)) and jsoniter is "a high-performance 100% compatible
drop-in replacement," yet its own README warns "always benchmark with your own workload. The result
depends heavily on the data input" ([jsoniter](https://github.com/json-iterator/go)). A codegen step
(easyjson) or runtime dependency (jsoniter) is real maintenance cost; justify it with a profile and a
benchstat A/B on representative data, not a vendor number.

```text
# WRONG — "easyjson is 5x faster, swapping it in"   # untested on this workload; new codegen step

# RIGHT — profile first (go-perf-methodology); if encoding/json dominates, A/B on real data:
go test -bench=Encode -benchmem ./...            # stdlib baseline, n>=10
#   ...then the candidate library, feed both to benchstat; adopt only on a significant, real win
```

*Source: [easyjson](https://github.com/mailru/easyjson), [jsoniter](https://github.com/json-iterator/go). Depth: SKILL §8. Measurement: `go-perf-methodology`.*

---

## 10. Treating tags / `omitempty` as the performance lever

**The problem:** the model adds or removes `omitempty` "for speed," or rewrites tags expecting a hot-path
win. Tags are parsed once per type and cached; `omitempty` adds only a per-field zero-check and trims
output bytes — a secondary effect. The real levers are allocation count (§1–§3) and avoiding reflection
(§7–§9). Choose `omitempty`/`omitzero` for **correctness** (`go-json` owns that, including the zero
`time.Time` leak), not as an optimization.

```go
// WRONG — reasoning: "add omitempty everywhere to make marshaling fast"
type T struct {
	A string `json:"a,omitempty"` // motivated by speed — negligible effect
	B int    `json:"b,omitempty"`
}

// RIGHT — omitempty/omitzero is a wire-contract decision (go-json); for speed,
//   cut allocations: reuse the encoder, decode into typed structs, stream large inputs.
```

*Source: [encoding/json](https://pkg.go.dev/encoding/json). Depth: SKILL §6. Correctness: `go-json`.*
