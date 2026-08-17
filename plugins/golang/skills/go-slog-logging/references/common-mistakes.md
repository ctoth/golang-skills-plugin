# Common Go slog Logging Mistakes
## Contents

- [1. Odd number of key-value args → silent !BADKEY](#1-odd-number-of-key-value-args-silent-badkey)
- [2. fmt.Println / log.Printf instead of structured logging](#2-fmtprintln-logprintf-instead-of-structured-logging)
- [3. Log-and-return: handling the same error twice](#3-log-and-return-handling-the-same-error-twice)
- [4. Logging secrets, tokens, or PII](#4-logging-secrets-tokens-or-pii)
- [5. log.Fatal in a library — skipping every defer](#5-logfatal-in-a-library-skipping-every-defer)
- [6. String-concatenated context instead of attrs](#6-string-concatenated-context-instead-of-attrs)
- [7. No minimum level set — Debug spam or no control](#7-no-minimum-level-set-debug-spam-or-no-control)
- [8. Reconfiguring the logger everywhere instead of at the edge](#8-reconfiguring-the-logger-everywhere-instead-of-at-the-edge)
- [9. %v-ing an error into the message, losing its structure](#9-v-ing-an-error-into-the-message-losing-its-structure)
- [10. Repeating a shared attr on every call instead of With](#10-repeating-a-shared-attr-on-every-call-instead-of-with)


Anti-patterns in LLM-generated Go logging, each with wrong/right code and a primary-source citation.
The policy root (`go-idiomatic-discipline`) owns "errors are values, never silently discarded" and "no
mutable global reconfiguration"; `go-error-handling` owns "handle each error once." This file holds the
depth for the logging side. RIGHT examples are taken from a module that builds clean under `gofmt`,
`go vet`, and `go test` on Go 1.26.

---

## 1. Odd number of key-value args → silent `!BADKEY`

**The problem:** The model uses the convenient `slog.Info("msg", "k", v, ...)` form and drops or
duplicates one argument. slog does not error: a dangling string becomes a *value* under the synthetic
key `!BADKEY`, mislabeling the data. "If an argument is a string and this is not the last argument, the
following argument is treated as the value ... Otherwise, the argument is treated as a value with key
`!BADKEY`" ([pkg.go.dev/log/slog](https://pkg.go.dev/log/slog)). Use typed attrs, which can't misalign.

```go
// WRONG — "count" has no value; verified output:
//   {"level":"INFO","msg":"oops","user":"alice","!BADKEY":"count"}
slog.Info("oops", "user", "alice", "count")

// RIGHT — one typed constructor per field, impossible to misalign
slog.Info("ok", slog.String("user", "alice"), slog.Int("count", 3))
```

*Source: [pkg.go.dev/log/slog](https://pkg.go.dev/log/slog); [Go blog: slog](https://go.dev/blog/slog) ("added a vet check to catch common mistakes, but did not change the design"). Depth: this skill, §2.*

---

## 2. `fmt.Println` / `log.Printf` instead of structured logging

**The problem:** The model leaves `fmt.Println` debug prints in, or logs with `log.Printf("user %d: %v",
id, err)`. The result is prose with no level and no queryable fields — you can't filter by user or by
cause. A `JSONHandler` "writes Records ... as line-delimited JSON objects" a pipeline can index
([pkg.go.dev/log/slog](https://pkg.go.dev/log/slog)).

```go
// WRONG — unstructured; a log pipeline sees one opaque string
fmt.Println("got here", x)
log.Printf("user %d request failed: %v", id, err)

// RIGHT — message + typed attrs, queryable by user and status
slog.Error("request failed", slog.Int("user", id), slog.Any("err", err))
```

*Source: [Go blog: slog](https://go.dev/blog/slog); [pkg.go.dev/log/slog](https://pkg.go.dev/log/slog). Depth: this skill, §1.*

---

## 3. Log-and-return: handling the same error twice

**The problem:** The model logs an error *and* returns it, so every layer up the stack logs the same
failure — one incident becomes a wall of duplicate lines and nobody owns the failure. An error is
handled once. "If you return an error, it's usually better not to log it yourself but rather let the
caller handle it" ([Google Style Guide](https://google.github.io/styleguide/go/best-practices#error-handling)).

```go
// WRONG — logged here AND returned; logged again at every caller
if err != nil {
	slog.Error("get user failed", slog.Any("err", err))
	return err
}

// RIGHT — wrap and return; the top-level handler logs it once
if err != nil {
	return fmt.Errorf("get user %q: %w", id, err)
}
```

*Source: [Google Style Guide — best-practices](https://google.github.io/styleguide/go/best-practices#error-handling). Depth: this skill, §8; owner `go-error-handling`.*

---

## 4. Logging secrets, tokens, or PII

**The problem:** The model logs a password, API key, session token, or personal data as an attr. Logs
are durable and widely replicated — that secret now lives in every sink and backup for years. Log the
*fact* and an identifier, never the credential.

```go
// WRONG — token and password persisted to every log sink forever
slog.Info("login", slog.String("token", tok), slog.String("password", pw))

// RIGHT — log who and the outcome, not the secret
slog.Info("login ok", slog.String("user", user), slog.Bool("mfa", true))
```

Redact centrally with `HandlerOptions.ReplaceAttr`, or implement `slog.LogValuer` on the secret type so
it renders as `REDACTED`.

*Source: [pkg.go.dev/log/slog](https://pkg.go.dev/log/slog) (HandlerOptions.ReplaceAttr, LogValuer). Depth: this skill, §9.*

---

## 5. `log.Fatal` in a library — skipping every `defer`

**The problem:** The model calls `log.Fatal(err)` deep in a library on an ordinary failure. "Fatal is
equivalent to Print followed by a call to `os.Exit(1)`" ([pkg.go.dev/log](https://pkg.go.dev/log)), and
`os.Exit` runs no deferred functions — flushes, unlocks, and cleanup are all skipped, and the caller
can't recover. A library returns the error; only `main` decides to exit.

```go
// WRONG — kills the caller's process, skips all defers
func Load(path string) Config {
	data, err := os.ReadFile(path)
	if err != nil {
		log.Fatal(err)
	}
	// ...
}

// RIGHT — return the error as a value
func Load(path string) (Config, error) {
	data, err := os.ReadFile(path)
	if err != nil {
		return Config{}, fmt.Errorf("read config %s: %w", path, err)
	}
	// ...
}
```

*Source: [pkg.go.dev/log](https://pkg.go.dev/log) (Fatal = Print + os.Exit(1)). Depth: this skill, §10; owner `go-defer-panic-recover`.*

---

## 6. String-concatenated context instead of attrs

**The problem:** The model builds the context into the message with `fmt.Sprintf`, defeating the whole
point of structured logging — the "fields" are now inside one opaque string and can't be queried,
filtered, or aggregated.

```go
// WRONG — the structure is welded into the message text
slog.Info(fmt.Sprintf("user %s did %s at %d", user, action, ts))

// RIGHT — a stable message plus separable attrs
slog.Info("user action",
	slog.String("user", user), slog.String("action", action), slog.Int64("ts", ts))
```

A stable, low-cardinality `msg` ("user action") with the variable parts as attrs is what lets a log
system group and count events.

*Source: [Go blog: slog](https://go.dev/blog/slog) ("Everything has been turned into a key-value pair"). Depth: this skill, §1, §6.*

---

## 7. No minimum level set — Debug spam or no control

**The problem:** The model logs at `Debug` (or never sets a level) and is surprised by either silence or
a flood. The handler's `Level` is the filter: "Level reports the minimum record level that will be
logged. The handler discards records with lower levels. If Level is nil, the handler assumes LevelInfo"
([pkg.go.dev/log/slog](https://pkg.go.dev/log/slog)). Set it explicitly; use a `LevelVar` to change it at
runtime.

```go
// WRONG — no level configured; relying on the implicit default and surprised by it
h := slog.NewJSONHandler(os.Stderr, nil)

// RIGHT — explicit minimum; LevelVar flips verbosity without rebuilding the handler
var lvl slog.LevelVar // defaults to Info
h := slog.NewJSONHandler(os.Stderr, &slog.HandlerOptions{Level: &lvl})
lvl.Set(slog.LevelDebug)
```

*Source: [pkg.go.dev/log/slog](https://pkg.go.dev/log/slog) (HandlerOptions.Level, LevelVar). Depth: this skill, §4.*

---

## 8. Reconfiguring the logger everywhere instead of at the edge

**The problem:** The model constructs a handler and calls `slog.SetDefault` (or builds a fresh logger)
in multiple packages, so global logging state is rewritten from many places and the active config is
unpredictable. Configure once at the edge (`main`/startup); deeper code uses the default or a passed
`*slog.Logger`. "SetDefault makes l the default Logger, which is used by the top-level functions Info,
Debug and so on" ([pkg.go.dev/log/slog](https://pkg.go.dev/log/slog)) — call it once.

```go
// WRONG — every package resets the global logger to its own taste
func init() { slog.SetDefault(slog.New(slog.NewTextHandler(os.Stdout, nil))) }

// RIGHT — one call in main; the rest of the program just logs
func main() {
	slog.SetDefault(slog.New(slog.NewJSONHandler(os.Stderr,
		&slog.HandlerOptions{Level: slog.LevelInfo})))
	// ... run app; deeper code calls slog.Info(...) or takes a *slog.Logger ...
}
```

*Source: [pkg.go.dev/log/slog](https://pkg.go.dev/log/slog) (SetDefault); [Google Go Style Guide — Decisions](https://google.github.io/styleguide/go/decisions#global-variables) (no mutable global reconfiguration). Depth: this skill, §5; root `go-idiomatic-discipline`.*

---

## 9. `%v`-ing an error into the message, losing its structure

**The problem:** The model formats the error into the message text with `%v`, so the error is a string
fragment rather than a field. Give the error its own attr so the handler controls its rendering and a
log system can index it.

```go
// WRONG — the error is melted into the message; no "err" field to filter on
slog.Error(fmt.Sprintf("scan failed: %v", err))

// RIGHT — message + a dedicated error attr
slog.Error("scan failed", slog.Any("err", err))
```

`slog.Any` stores the value and lets the handler decide how to render it (a JSONHandler emits the
error's string under the `err` key). For repeated error logging consider a small helper, but keep the
error as an attr, not as message text.

*Source: [pkg.go.dev/log/slog](https://pkg.go.dev/log/slog) (Any returns an Attr for the supplied value). Depth: this skill, §1.*

---

## 10. Repeating a shared attr on every call instead of `With`

**The problem:** The model copies a request ID (or user, trace ID) into every log call by hand — verbose,
error-prone, and slower. `With` "returns a Logger that includes the given attributes in each output
operation" ([pkg.go.dev/log/slog](https://pkg.go.dev/log/slog)) and pre-formats them once.

```go
// WRONG — requestID hand-copied into every call; miss one and the trail breaks
slog.Info("received", slog.String("requestID", id))
slog.Info("validated", slog.String("requestID", id))

// RIGHT — bind it once; it rides every record from reqLog
reqLog := slog.Default().With(slog.String("requestID", id))
reqLog.Info("received")
reqLog.Info("validated")
```

Use `slog.Group` when the shared fields are naturally nested (e.g. a `db` group with host and port).

*Source: [pkg.go.dev/log/slog](https://pkg.go.dev/log/slog) (With, Group). Depth: this skill, §6.*
