# Common Go JSON Mistakes
## Contents

- [1. Unexported field expected to marshal](#1-unexported-field-expected-to-marshal)
- [2. omitempty on a time.Time / struct, expecting it to drop](#2-omitempty-on-a-timetime-struct-expecting-it-to-drop)
- [3. Decoding into interface{} and losing integer precision to float64](#3-decoding-into-interface-and-losing-integer-precision-to-float64)
- [4. Ignoring the Unmarshal error](#4-ignoring-the-unmarshal-error)
- [5. Slurping a stream into \[\]byte instead of using Decoder](#5-slurping-a-stream-into-byte-instead-of-using-decoder)
- [6. Not rejecting unknown fields when strictness matters](#6-not-rejecting-unknown-fields-when-strictness-matters)
- [7. Mismatched / typo'd tag name](#7-mismatched-typod-tag-name)
- [8. null where the client expects \[\] — nil vs empty slice](#8-null-where-the-client-expects-nil-vs-empty-slice)
- [9. Assuming output field order or whitespace is stable](#9-assuming-output-field-order-or-whitespace-is-stable)
- [10. Reaching for encoding/json/v2 in production](#10-reaching-for-encodingjsonv2-in-production)


Anti-patterns in LLM-generated Go `encoding/json`, each with wrong/right code and a primary-source
citation. The policy root (`go-idiomatic-discipline`) bans the swallowed error; this file holds the
depth for tags, the omitempty/omitzero trap, number precision, and streaming. RIGHT examples are taken
from a module that builds clean under `gofmt`, `go vet`, and `go test` on Go 1.26; the marshalled
outputs quoted below are the actual test output.

---

## 1. Unexported field expected to marshal

**The problem:** The model writes a lowercase struct field and expects it in the JSON. It is dropped silently — no error. "The json package only accesses the exported fields of struct types (those that begin with an uppercase letter)" ([JSON and Go](https://go.dev/blog/json)). This is the #1 "why is this field missing in the JSON" cause.

```go
// WRONG — token is unexported; output is {"Name":"prod"}, secret is gone, no error
type Config struct {
	Name  string
	token string
}

// RIGHT — export it; tag controls the wire name
type Config struct {
	Name  string `json:"name"`
	Token string `json:"token"`
}
```

*Source: [JSON and Go](https://go.dev/blog/json); [encoding/json](https://pkg.go.dev/encoding/json). Depth: this skill, §1.*

---

## 2. `omitempty` on a `time.Time` / struct, expecting it to drop

**The problem:** The model tags a `time.Time` (or any struct) `omitempty` and expects a zero value to vanish. `omitempty`'s "empty" is "false, 0, a nil pointer, a nil interface value, and any array, slice, map, or string of length zero" ([encoding/json](https://pkg.go.dev/encoding/json)) — a struct is never empty, so a zero `time.Time` leaks `"0001-01-01T00:00:00Z"`. `omitzero` (Go 1.24) "omits zero-valued `time.Time` values, which is a common source of friction" ([Go 1.24](https://go.dev/doc/go1.24)).

```go
// WRONG — Marshal(Post{}) => {"createdAt":"0001-01-01T00:00:00Z"}  (verified)
type Post struct {
	CreatedAt time.Time `json:"createdAt,omitempty"`
}

// RIGHT (Go 1.24+) — Marshal(Post{}) => {}  (verified)
type Post struct {
	CreatedAt time.Time `json:"createdAt,omitzero"`
}
```

*Source: [encoding/json](https://pkg.go.dev/encoding/json); [Go 1.24 release notes](https://go.dev/doc/go1.24). Depth: this skill, §3; routes to `go-time`.*

---

## 3. Decoding into `interface{}` and losing integer precision to `float64`

**The problem:** The model unmarshals into `any`/`map[string]any` and reads a large integer ID. "The default concrete Go types are: ... `float64` for JSON numbers" ([JSON and Go](https://go.dev/blog/json)); a 64-bit ID exceeds float64's exact range, so `12345678901234567` decodes to `12345678901234568` — a silent corruption.

```go
// WRONG — id is a float64; large ints are silently rounded
var m map[string]any
json.Unmarshal([]byte(`{"id":12345678901234567}`), &m)
id := m["id"].(float64) // 1.2345678901234568e16 (verified: WRONG digits)

// RIGHT (a) — typed struct: int64 is exact
type T struct{ ID int64 `json:"id"` }

// RIGHT (b) — dynamic shape: UseNumber preserves the literal text
dec := json.NewDecoder(r)
dec.UseNumber() // "unmarshal a number into an interface value as a Number instead of as a float64"
var m2 map[string]any
dec.Decode(&m2)
i, err := m2["id"].(json.Number).Int64() // 12345678901234567 (verified: exact)
```

*Source: [JSON and Go](https://go.dev/blog/json); [encoding/json#Number](https://pkg.go.dev/encoding/json#Number). Depth: this skill, §4.*

---

## 4. Ignoring the `Unmarshal` error

**The problem:** The model discards the error to keep the line linear, so a malformed body becomes a silently zero-valued struct. "Do not discard errors using `_` variables" ([CodeReviewComments](https://go.dev/wiki/CodeReviewComments#handle-errors)); `Unmarshal` reports malformed JSON, type mismatches, and unknown fields.

```go
// WRONG — bad JSON => empty cfg, no signal (policy-root violation)
var cfg Config
_ = json.Unmarshal(data, &cfg)

// RIGHT — check, wrap, return
var cfg Config
if err := json.Unmarshal(data, &cfg); err != nil {
	return Config{}, fmt.Errorf("parsing config: %w", err)
}
```

*Source: [CodeReviewComments — Handle Errors](https://go.dev/wiki/CodeReviewComments#handle-errors). Depth: policy root `go-idiomatic-discipline`; routes to `go-error-handling` for `%w`.*

---

## 5. Slurping a stream into `[]byte` instead of using `Decoder`

**The problem:** The model calls `io.ReadAll` on an HTTP body (or file) only to hand the bytes to `json.Unmarshal`, buffering the whole payload. "A `Decoder` reads and decodes JSON values from an input stream" ([encoding/json](https://pkg.go.dev/encoding/json)) — decode straight from the `io.Reader`.

```go
// WRONG — buffers the entire body just to parse it
b, _ := io.ReadAll(r.Body)
json.Unmarshal(b, &v)

// RIGHT — stream-decode; one pass
if err := json.NewDecoder(r.Body).Decode(&v); err != nil {
	return fmt.Errorf("decode request: %w", err)
}
```

Use `json.Unmarshal` only for a `[]byte` you already hold in full; use `Decoder` for an `io.Reader`.

*Source: [encoding/json](https://pkg.go.dev/encoding/json). Depth: this skill, §5.*

---

## 6. Not rejecting unknown fields when strictness matters

**The problem:** The model decodes a config or a strict API request and assumes a typo'd or stray key will be caught. Default decoding *silently ignores* unknown keys. `DisallowUnknownFields` "causes the Decoder to return an error when ... the input contains object keys which do not match any non-ignored, exported fields" ([encoding/json](https://pkg.go.dev/encoding/json)).

```go
// WRONG — {"name":"q","admin":true} decodes fine; "admin" is silently dropped
var u User
json.Unmarshal(data, &u)

// RIGHT — reject the unexpected key
dec := json.NewDecoder(r)
dec.DisallowUnknownFields()
if err := dec.Decode(&u); err != nil { // verified: json: unknown field "admin"
	return fmt.Errorf("decode user: %w", err)
}
```

*Source: [encoding/json](https://pkg.go.dev/encoding/json). Depth: this skill, §5.*

---

## 7. Mismatched / typo'd tag name

**The problem:** The model writes a tag that doesn't match the wire key (`json:"naem"`), or relies on the field name. Unmarshal's case-insensitive fallback ("An exported field named `"FOO"` or `"FoO"` or some other case-insensitive match" ([JSON and Go](https://go.dev/blog/json))) can make a wrong tag *appear* to work via the field name, then break on a rename. Make the tag exactly the wire name.

```go
// WRONG — tag misspelled; only "works" because the value also matches the field name
type User struct {
	Name string `json:"naem"` // wire key is "name"
}

// RIGHT — tag matches the wire contract exactly
type User struct {
	Name string `json:"name"`
}
```

*Source: [JSON and Go](https://go.dev/blog/json). Depth: this skill, §2.*

---

## 8. `null` where the client expects `[]` — nil vs empty slice

**The problem:** The model returns a `nil` slice and the client, expecting an array, chokes on JSON `null`. `encoding/json` marshals a nil slice as `null` and a non-nil empty slice as `[]`.

```go
// WRONG — Resp{Items: nil} => {"items":null}  (verified)
return Resp{Items: nil}

// RIGHT — initialize to an empty slice when the contract wants []
return Resp{Items: []string{}} // => {"items":[]}  (verified)
// or tag `json:"items,omitempty"` to drop the field when there are none
```

*Source: [encoding/json](https://pkg.go.dev/encoding/json); [jsonv2 blog](https://go.dev/blog/jsonv2-exp) (v2 changes this default). Depth: this skill, §8; routes to `go-slices-and-maps`.*

---

## 9. Assuming output field order or whitespace is stable

**The problem:** The model byte-compares marshalled output, or assumes pretty-printed spacing. `Marshal` emits fields in struct-declaration (then tag) order with **no** insignificant whitespace; `Encoder.Encode` adds a trailing newline; `MarshalIndent` is a separate call. Do not assert on raw bytes — unmarshal and compare values, or compare with a JSON-aware diff.

```go
// WRONG — brittle byte comparison against a hand-written string
if string(out) != `{"b":2,"a":1}` { ... } // order/whitespace assumptions

// RIGHT — compare decoded values, not bytes
var got, want map[string]any
json.Unmarshal(out, &got)
json.Unmarshal([]byte(expected), &want)
if !reflect.DeepEqual(got, want) { ... }
```

*Source: [encoding/json](https://pkg.go.dev/encoding/json). Depth: this skill, §5.*

---

## 10. Reaching for `encoding/json/v2` in production

**The problem:** The model imports `encoding/json/v2` for its nicer defaults. It is experimental and gated: "This package (encoding/json/v2) is experimental, and not subject to the Go 1 compatibility promise. It only exists when building with the `GOEXPERIMENT=jsonv2` environment variable set" ([encoding/json/v2](https://pkg.go.dev/encoding/json/v2)); "the API is unstable and may change in the future" ([jsonv2 blog](https://go.dev/blog/jsonv2-exp)).

```go
// WRONG — defaulting to the experiment in shipped code (won't build without GOEXPERIMENT)
import "encoding/json/v2"

// RIGHT — stable v1 until v2 graduates out of GOEXPERIMENT
import "encoding/json"
```

*Source: [encoding/json/v2](https://pkg.go.dev/encoding/json/v2); [jsonv2 blog](https://go.dev/blog/jsonv2-exp). Depth: this skill, §9; routes to `go-version-feature-map`.*
