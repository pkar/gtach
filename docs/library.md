# Library

```go
package main

import (
    "context"
    "io"
    "log"
    "os"
    "path/filepath"

    "github.com/pkar/gtach"
)

func main() {
    dir, err := os.MkdirTemp("", "gtach-") // mode 0700
    if err != nil { log.Fatal(err) }
    defer os.RemoveAll(dir)
    socket := filepath.Join(dir, "session")
    session, err := gtach.Start(context.Background(), gtach.Options{
        Socket: socket,
        Command: []string{"sh", "-c", "printf 'hello\\n'"},
        WaitForClient: true,
    })
    if err != nil { log.Fatal(err) }
    defer session.Close()
    client, err := gtach.Dial(context.Background(), socket)
    if err != nil { log.Fatal(err) }
    defer client.Close()
    if err := client.Attach(); err != nil { log.Fatal(err) }
    if _, err := io.Copy(os.Stdout, client); err != nil { log.Fatal(err) }
    if err := session.Wait(); err != nil { log.Fatal(err) }
}
```

`Start` runs in the hosting process, not a daemon. Keep that process alive to preserve the session. Use the context or `Session.Close` to terminate it, and `Session.Wait` to get the command's exit error. `Close` is idempotent and returns the same exit error as `Wait`, including an error when it kills the command.

Set `Options.Replay` to retain and replay up to `gtach.ReplayLimit` (1 MiB) of recent output on each connection's first `Attach`. The library default is off, preserving live-only stream behavior. Replay and live output are ordered atomically; repeating `Attach` on one connection does not replay again.

`Client` implements `io.ReadWriteCloser`. `Dial` alone does not subscribe to output; call `Attach` before reading, or just `Write` and `Close` to push input. `Resize(rows, cols)` updates the shared PTY and `Redraw` requests a refresh. Closing a client does not close the session. The Dial context controls connection establishment only; close the client to interrupt later I/O.
