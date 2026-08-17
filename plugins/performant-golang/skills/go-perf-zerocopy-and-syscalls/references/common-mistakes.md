# Zero-Copy & Syscall Mistakes (LLM-Generated Go)
## Contents

- [1. Hand-rolled read/write loop instead of sendfile](#1-hand-rolled-readwrite-loop-instead-of-sendfile)
- [2. Wrapping the file in bufio.Reader — silently defeats sendfile](#2-wrapping-the-file-in-bufioreader-silently-defeats-sendfile)
- [3. Wrapping the destination conn — ReadFrom is no longer the TCP one](#3-wrapping-the-destination-conn-readfrom-is-no-longer-the-tcp-one)
- [4. N Write calls for header + body + trailer](#4-n-write-calls-for-header-body-trailer)
- [5. Reusing a net.Buffers value after a partial write](#5-reusing-a-netbuffers-value-after-a-partial-write)
- [6. mmap a small or sequentially-streamed file](#6-mmap-a-small-or-sequentially-streamed-file)
- [7. Reading from an mmap.ReaderAt after Close (use-after-unmap)](#7-reading-from-an-mmapreaderat-after-close-use-after-unmap)
- [8. Reaching for raw syscall.Mmap/writev before measuring](#8-reaching-for-raw-syscallmmapwritev-before-measuring)
- [9. Expecting zero-copy on every OS / with OAPPEND](#9-expecting-zero-copy-on-every-os-with-oappend)


Each entry: the wrong pattern an LLM tends to emit, the corrected version, and the
primary-source reason. Source paths are in the live Go tree (`src/...`); see `sources.yaml`.

---

## 1. Hand-rolled read/write loop instead of `sendfile`

```go
// WRONG — copies every byte through userspace; one read + one write per chunk.
buf := make([]byte, 32*1024)
for {
	n, err := file.Read(buf)
	if n > 0 {
		conn.Write(buf[:n])
	}
	if err == io.EOF {
		break
	}
	if err != nil {
		return err
	}
}
```

```go
// RIGHT — one sendfile(2); data goes disk → socket inside the kernel.
_, err := io.Copy(conn, file) // conn *net.TCPConn, file *os.File
```

`io.Copy` uses `dst.ReadFrom` when available ([io.Copy](https://pkg.go.dev/io#Copy)), and
`(*TCPConn).readFrom` dispatches to `sendFile` → `syscall.Sendfile`
(`src/net/tcpsock_posix.go`, `src/net/sendfile.go`, `src/internal/poll/sendfile_unix.go`).

---

## 2. Wrapping the file in `bufio.Reader` — silently defeats `sendfile`

```go
// WRONG — bufio.Reader is not a syscall.Conn; sendFile's type assertion fails,
// so io.Copy falls back to genericReadFrom (a userspace copy loop).
io.Copy(conn, bufio.NewReader(file))
```

```go
// RIGHT — pass the *os.File directly; *io.LimitedReader is also fine (it's unwrapped).
io.Copy(conn, file)
io.Copy(conn, io.LimitReader(file, max)) // still sendfile — LimitedReader is peeled off
```

`sendFile` requires `r.(syscall.Conn)`, and `*io.LimitedReader` is explicitly unwrapped
(`src/net/sendfile.go`). Buffering layers hide the concrete type.

---

## 3. Wrapping the destination conn — `ReadFrom` is no longer the TCP one

```go
// WRONG — bufio.Writer{} is the dst now; io.Copy calls bufio.Writer.ReadFrom,
// which is a userspace buffer loop, not the *TCPConn sendfile path.
bw := bufio.NewWriter(conn)
io.Copy(bw, file)
bw.Flush()
```

```go
// RIGHT — copy file → conn directly (sendfile), then use bufio only for the
// small framed writes that actually benefit from coalescing.
io.Copy(conn, file)
```

The fast path lives on `*net.TCPConn.ReadFrom` (`src/net/tcpsock_posix.go`); a wrapper that
isn't a `*TCPConn` can't reach it.

---

## 4. N `Write` calls for header + body + trailer

```go
// WRONG — three write(2) syscalls.
conn.Write(header)
conn.Write(body)
conn.Write(trailer)
```

```go
// RIGHT — one writev(2).
parts := net.Buffers{header, body, trailer}
_, err := parts.WriteTo(conn)
```

`net.Buffers` "is optimized into an OS-specific batch write operation (such as 'writev')"
([net.Buffers](https://pkg.go.dev/net#Buffers)); it reaches `(*poll.FD).Writev`
(`src/net/writev_unix.go`, `src/internal/poll/writev.go`).

---

## 5. Reusing a `net.Buffers` value after a partial write

```go
// WRONG — WriteTo consumes v in place; on a short write v is now partially drained,
// and reusing it resends the wrong bytes.
bufs := net.Buffers{a, b, c}
bufs.WriteTo(conn)
bufs.WriteTo(conn2) // bufs may be empty/partial here
```

```go
// RIGHT — rebuild the Buffers for each destination (cheap; it's just a slice header).
net.Buffers{a, b, c}.WriteTo(conn)
net.Buffers{a, b, c}.WriteTo(conn2)
```

"WriteTo modifies the slice v as well as v[i]" ([net.Buffers](https://pkg.go.dev/net#Buffers)).

---

## 6. `mmap` a small or sequentially-streamed file

```go
// WRONG — mmap/munmap + page-table setup overhead to read a 4 KB config once.
r, _ := mmap.Open("config.json")
defer r.Close()
data := make([]byte, r.Len())
r.ReadAt(data, 0)
```

```go
// RIGHT — for small or sequential reads, a plain read is fewer syscalls overall.
data, err := os.ReadFile("config.json")
```

mmap pays off for **large, random-access, read-mostly** files; for small/sequential data the
setup cost dominates. `golang.org/x/exp/mmap` exposes `At`/`ReadAt` for that random-access case
([mmap](https://pkg.go.dev/golang.org/x/exp/mmap)).

---

## 7. Reading from an `mmap.ReaderAt` after `Close` (use-after-unmap)

```go
// WRONG — Close unmaps the region; a later ReadAt touches freed memory → SIGSEGV (not a panic).
r, _ := mmap.Open("index.dat")
r.Close()
b := r.At(0) // segfault
```

```go
// RIGHT — keep the ReaderAt open for its whole read lifetime; Close once, last.
r, err := mmap.Open("index.dat")
if err != nil {
	return err
}
defer r.Close()
// ... all reads happen here, before the deferred Close ...
```

"it is not safe to call Close and reading methods concurrently"
([mmap](https://pkg.go.dev/golang.org/x/exp/mmap)); the mapping's lifetime is the caller's
responsibility — a read after unmap is a segfault.

---

## 8. Reaching for raw `syscall.Mmap`/`writev` before measuring

```go
// WRONG — hand-rolled syscall.Mmap with manual EINTR handling, added "for performance"
// with no profile showing syscalls are the bottleneck.
b, _ := syscall.Mmap(int(f.Fd()), 0, size, syscall.PROT_READ, syscall.MAP_SHARED)
```

```go
// RIGHT — start with bufio + io.Copy; profile (strace -c) before dropping lower.
//   go-perf-os-tooling shows how to confirm syscall cost is real.
data, err := os.ReadFile(name) // or bufio + io.Copy for streaming
```

Most services spend negligible time in raw syscalls vs allocation/serialization; the
standard-library zero-copy paths already cover file→socket, socket→socket, file→file and
`writev`. Drop to `golang.org/x/sys/unix` only when the stdlib can't express the call.

---

## 9. Expecting zero-copy on every OS / with `O_APPEND`

```go
// WRONG ASSUMPTION — "io.Copy is always sendfile."
dst, _ := os.OpenFile("out.log", os.O_APPEND|os.O_WRONLY, 0644)
io.Copy(dst, src) // src *os.File — but O_APPEND disables copy_file_range/splice
```

```go
// RIGHT — if you need the kernel fast path for file→file, don't open the dst O_APPEND.
dst, _ := os.Create("out.dat")
io.Copy(dst, src) // copy_file_range(2) on kernel >= 5.3
```

`(*File).readFrom` skips zero-copy when `f.appendMode` is set (`src/os/zero_copy_linux.go`),
and `copy_file_range` is gated on kernel ≥ 5.3 (`src/internal/poll/copy_file_range_linux.go`).
The code stays correct on macOS/Windows but falls back to a userspace copy.
