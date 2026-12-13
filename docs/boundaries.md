# Boundaries

The socket's immediate parent must exist, belong to the current uid, and have mode 0700. Keep all ancestor directories trusted too. The socket is mode 0600. Anyone who can connect has full access to the session, including command input; this is not a multi-user security boundary.

Existing paths, including stale sockets, are never removed during startup. Confirm a stale session is dead before removing its socket yourself. Normal shutdown removes the socket. Unix socket path-length limits apply.

CLI sessions retain the last 1 MiB of output in server memory, including output while detached; older bytes are discarded. Library sessions discard detached output unless `Options.Replay` is enabled. PTY output and environment variables are not logged to disk. Upgrading the client does not upgrade an already-running server: existing sessions keep their original replay limit (or stay live-only if created before replay support) until you finish their commands and start new sessions. `-c` and newly created `-A` sessions preserve initial output until the first client attaches. A library session with `WaitForClient` also waits if the command has already exited; cancel or close it if no client will attach. Slow clients are disconnected when their output queue (up to 256 KiB of live output plus a 1 MiB replay snapshot) fills or a write stalls for one second, rather than blocking the command or other clients. Final output drains for up to one second after command exit and queued socket output for up to one more second.

There is no dtach socket interoperability, socket executable-bit status indicator, automatic stale-socket deletion, long-path workaround, or terminal-state replay. Redraw is selected per client. Terminating the server kills the command's original process group and closes the PTY; commands that deliberately escape into separate sessions are not supervised.

The pure-Go dependencies are `creack/pty`, `x/sys`, and `x/term`. Building with `CGO_ENABLED=0` is tested. Windows is not supported.
