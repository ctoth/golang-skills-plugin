# Buffered I/O — Common LLM Mistakes
## Contents

- [1. Unbuffered small writes — one syscall per call](#1-unbuffered-small-writes-one-syscall-per-call)
- [2. Forgetting Flush — silent data loss](#2-forgetting-flush-silent-data-loss)
- [3. Ignoring the Flush error (errors are deferred)](#3-ignoring-the-flush-error-errors-are-deferred)
- [4. bufio.Scanner token over 64 KB — silently truncated read](#4-bufioscanner-token-over-64-kb-silently-truncated-read)
- [5. Retaining Scanner.Bytes() past the next Scan](#5-retaining-scannerbytes-past-the-next-scan)
- [6. Zero-length buffer to io.CopyBuffer — panic](#6-zero-length-buffer-to-iocopybuffer-panic)
- [7. Hand-rolled copy loop instead of io.Copy's fast path](#7-hand-rolled-copy-loop-instead-of-iocopys-fast-path)
- [8. Wrapping a file in bufio only to feed io.Copy — disables sendfile](#8-wrapping-a-file-in-bufio-only-to-feed-iocopy-disables-sendfile)
- [9. os.ReadFile / io.ReadAll on huge or unbounded input](#9-osreadfile-ioreadall-on-huge-or-unbounded-input)
- [10. Default 4 KiB buffer for bulk streaming](#10-default-4-kib-buffer-for-bulk-streaming)


Each entry: the wrong pattern LLMs emit, the corrected version, and the primary-source citation. All Go is `gofmt`-clean on Go 1.25 / 1.26.

---

## 1. Unbuffered small writes — one syscall per call

A raw `*os.File.Write` "writes len(b) bytes from b to the File" ([os](https://pkg.go.dev/os#File.Write)) and crosses into the kernel every call. `bufio` exists to "wrap an io.Reader or io.Writer … [and] provide buffering" ([bufio](https://pkg.go.dev/bufio)) so the writes batch.

```go
// WRONG — one write(2) syscall per record.
for _, r := range records {
	io.WriteString(f, r) // f is *os.File
}

// RIGHT — batched, flushed once.
w := bufio.NewWriter(f)
for _, r := range records {
	io.WriteString(w, r)
}
if err := w.Flush(); err != nil {
	return err
}
```

---

## 2. Forgetting `Flush` — silent data loss

`Flush` "writes any buffered data to the underlying io.Writer" ([bufio](https://pkg.go.dev/bufio#Writer.Flush)). Without it, buffered bytes never reach the file and there is **no error** — the output is silently truncated.

```go
// WRONG — last <4KiB of data never written; file is truncated, no error.
w := bufio.NewWriter(f)
json.NewEncoder(w).Encode(payload)
return nil

// RIGHT.
w := bufio.NewWriter(f)
if err := json.NewEncoder(w).Encode(payload); err != nil {
	return err
}
return w.Flush()
```

---

## 3. Ignoring the `Flush` error (errors are deferred)

`bufio.Writer` defers I/O errors: "If an error occurs writing to a Writer, no more data will be accepted and all subsequent writes, and Writer.Flush, will return the error" ([bufio](https://pkg.go.dev/bufio#Writer)). A failing disk write can return nil from `Write` and surface **only** at `Flush`.

```go
// WRONG — discards the only place the write error appears.
defer w.Flush()

// RIGHT — capture it via a named return.
defer func() {
	if cerr := w.Flush(); err == nil {
		err = cerr
	}
}()
```

---

## 4. `bufio.Scanner` token over 64 KB — silently truncated read

The default token cap is `MaxScanTokenSize = 64 * 1024` ([bufio](https://pkg.go.dev/bufio#pkg-constants)). On a longer token, "Scanning stops unrecoverably at … a token too large to fit in the Scanner.Buffer" ([bufio](https://pkg.go.dev/bufio#Scanner.Scan)); `Scan` returns false and `Err()` returns `ErrTooLong` (`"bufio.Scanner: token too long"`) ([bufio](https://pkg.go.dev/bufio#pkg-variables)). It does not panic — so a loop that skips `Err()` quietly processes only a prefix.

```go
// WRONG — long line ends the loop early; no error noticed.
sc := bufio.NewScanner(f)
for sc.Scan() {
	process(sc.Text())
}
// (no sc.Err() check)

// RIGHT — raise the cap and check Err.
sc := bufio.NewScanner(f)
sc.Buffer(make([]byte, 0, 64*1024), 8*1024*1024)
for sc.Scan() {
	process(sc.Text())
}
if err := sc.Err(); err != nil {
	return err
}
```

---

## 5. Retaining `Scanner.Bytes()` past the next `Scan`

`Scanner.Bytes()` returns a slice that aliases the scanner's internal buffer; the next `Scan` overwrites it. Appending it to a slice stores a view that mutates underneath you.

```go
// WRONG — every element ends up aliasing the same (last) buffer contents.
var lines [][]byte
for sc.Scan() {
	lines = append(lines, sc.Bytes())
}

// RIGHT — copy, or use Text() (which allocates a string).
var lines [][]byte
for sc.Scan() {
	lines = append(lines, append([]byte(nil), sc.Bytes()...))
}
```

---

## 6. Zero-length buffer to `io.CopyBuffer` — panic

"if buf is nil, one is allocated; otherwise if it has zero length, CopyBuffer panics" ([io](https://pkg.go.dev/io#CopyBuffer)).

```go
// WRONG — panics at runtime.
io.CopyBuffer(dst, src, []byte{})

// RIGHT — nil (let it allocate) or a sized buffer to reuse.
buf := make([]byte, 64*1024)
io.CopyBuffer(dst, src, buf)
```

---

## 7. Hand-rolled copy loop instead of `io.Copy`'s fast path

`io.Copy` auto-selects a fast path: "If src implements WriterTo, the copy is implemented by calling src.WriteTo(dst). Otherwise, if dst implements ReaderFrom … dst.ReadFrom(src)" ([io](https://pkg.go.dev/io#Copy)). A manual loop forgoes the kernel `sendfile`/`splice` path that `*os.File`/`*net.TCPConn` provide.

```go
// WRONG — userspace byte shuffling; misses sendfile.
buf := make([]byte, 32*1024)
for {
	n, err := src.Read(buf)
	if n > 0 {
		dst.Write(buf[:n])
	}
	if err == io.EOF {
		break
	} else if err != nil {
		return err
	}
}

// RIGHT — lets the runtime pick WriterTo/ReaderFrom (sendfile).
_, err := io.Copy(dst, src)
return err
```

---

## 8. Wrapping a file in `bufio` *only* to feed `io.Copy` — disables sendfile

"If either src implements WriterTo or dst implements ReaderFrom, buf will not be used to perform the copy" ([io](https://pkg.go.dev/io#CopyBuffer)). A `bufio.Reader`/`Writer` wrapper does **not** forward `ReadFrom`/`WriteTo`, so wrapping hides the file's zero-copy method set.

```go
// WRONG — bufio wrapper hides *os.File's ReaderFrom; copy goes through userspace.
io.Copy(bufio.NewWriter(dstFile), bufio.NewReader(srcFile))

// RIGHT — pass the raw files so io.Copy can use sendfile.
_, err := io.Copy(dstFile, srcFile)
return err
```

---

## 9. `os.ReadFile` / `io.ReadAll` on huge or unbounded input

`os.ReadFile` returns the whole file as one `[]byte` ([os](https://pkg.go.dev/os#ReadFile)); `io.ReadAll` "reads from r until an error or EOF" ([io](https://pkg.go.dev/io#ReadAll)). On a multi-GB file or an untrusted stream that is an OOM.

```go
// WRONG — loads an arbitrarily large body fully into memory.
data, err := io.ReadAll(req.Body)

// RIGHT — cap it, or stream to the destination.
data, err := io.ReadAll(io.LimitReader(req.Body, 10<<20)) // 10 MiB cap
// or, for a large file → file copy:
_, err = io.Copy(dst, src) // peak memory = one buffer, not the file size
```

---

## 10. Default 4 KiB buffer for bulk streaming

`NewReader`/`NewWriter` use the default 4096-byte buffer (`defaultBufSize`, `src/bufio/bufio.go`); the docs only say "the default size" ([bufio](https://pkg.go.dev/bufio#NewReader)). Streaming megabytes 4 KiB at a time is still thousands of syscalls. Size to the workload with `NewReaderSize`/`NewWriterSize`, which give a buffer "at least the specified size" ([bufio](https://pkg.go.dev/bufio#NewReaderSize)).

```go
// WRONG — 4KiB buffer; ~256 syscalls per MiB.
r := bufio.NewReader(bigFile)

// RIGHT — 1MiB buffer for a large sequential read.
r := bufio.NewReaderSize(bigFile, 1<<20)
```
