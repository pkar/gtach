# CLI

Run `gtach` with no arguments in any directory. It detects the invoking shell and starts that shell interactively, so its normal startup files configure the prompt. If the parent is not a recognized shell or cannot be inspected, it uses exported `$SHELL`, then `/bin/sh` as a last resort. This also handles Bash with an unexported `SHELL` or a `SHELL` value that names a different login shell. Press Ctrl-\ to detach, then run bare `gtach` from the same directory to resume that shell with its state intact. Use `exit` or Ctrl-D to end the shell; the next invocation starts a new session. Use `gtach --help` for usage.

New automatic Bash, Zsh, Fish, and POSIX-style shell sessions prefix the prompt with `[g] ` while retaining the user's normal prompt configuration. Bash and Zsh prompt hooks run first, so themes that update the prompt each command keep working. CLI commands also receive `GTACH=1` for custom prompt themes and other session-aware tools. Explicitly launched commands and other shells receive the environment marker but are not wrapped. Startup scripts are kept in the private socket directory, not in your dotfiles, and contain no copied environment values. Existing sessions keep their original prompt until restarted.

On attach, CLI sessions replay their last 1 MiB of output so an idle prompt and recent command output are visible without typing. No extra redraw is sent by default: sending Ctrl-L after replay would clear the shell's restored output. Use `-r ctrl_l` or `-r winch` explicitly when an application needs a redraw. Output produced while detached is included. This is raw output replay, not a reconstructed screen: the retained tail can start mid-line or mid-escape sequence, and full-screen programs may still need a redraw. Replayed terminal controls are interpreted by your terminal just like live output.

New sessions inherit the caller's exported environment, including `PATH`, and start in the caller's current directory. The interactive shell can still change its environment through startup files. Reattaching preserves the running shell's environment rather than replacing it with the attaching terminal's environment. Aliases and unexported shell variables are not inherited. Configure your prompt in the shell's normal startup file (for example `.bashrc` or `.zshrc`); ad hoc, unexported prompt changes in the outer shell cannot be copied. Existing `/bin/sh` sessions stay `/bin/sh`: exit one normally and run bare `gtach` again to use the detected shell.

Use `gtach list` or `gtach --list` without a TTY to show automatic sessions, their directory labels, socket paths, and status (`active`, `stale`, or `unreachable`). For explicitly named sessions, use `gtach list "$HOME/.gtach"` to inspect that socket directory. Listing probes connections without attaching or sending input, and never removes stale sockets. An active socket means a connection succeeded, not that a client is attached. Only sockets in the selected directory are listed; gtach does not scan the filesystem for custom sockets.

Each resolved directory path gets one session per user. Symlink aliases share a session; different directories get separate sessions. Changing directories inside the session does not change its identity, and renaming the original directory gives it a new identity. Automatic sockets live under `/tmp/gtach-<uid>/`, not in the project, in a directory owned by you with mode 0700. Directory paths are hashed to keep socket names short. Private `.json` sidecars store directory labels only, never environment variables; labels for finished sessions may remain but are not listed without a socket. Older sessions show `"-"` until bare `gtach` is run again from their directory; explicit sockets without metadata also show `"-"`. Existing unsafe directories and stale sockets are refused, not replaced.

## Named sessions

For explicit session names, create a private socket directory and start a shell:

```sh
mkdir -p "$HOME/.gtach"
chmod 700 "$HOME/.gtach"
gtach -A "$HOME/.gtach/shell" "$SHELL"
```

Press Ctrl-\ to detach. Reattach with `gtach -a "$HOME/.gtach/shell"`. Multiple clients can attach and type into the same session. The last resize wins.

## Modes

| Mode | Behavior |
| --- | --- |
| no arguments | Start or resume the current directory's shell |
| `-a SOCKET` | Attach to an existing session |
| `-A SOCKET [COMMAND ...]` | Attach, or create and attach if absent |
| `-c SOCKET COMMAND ...` | Create and attach; fail if the path exists |
| `-n SOCKET COMMAND ...` | Create detached and return after startup |
| `-N SOCKET COMMAND ...` | Create detached with the server in the foreground |
| `-p SOCKET` | Copy stdin verbatim to the command |

For explicit modes, place options after the socket and before the command. Use `--` to end options. Arguments after the command are passed through unchanged; no shell is inserted.

## Options

| Option | Behavior |
| --- | --- |
| `-e '^A'` | Change the detach key; default is `'^\'` |
| `-E` | Disable detach-key processing |
| `-z` | Send Ctrl-Z to the command instead of suspending the client |
| `-r none` | Do not request a redraw; default |
| `-r ctrl_l` | Send Ctrl-L only in noncanonical, no-echo mode |
| `-r winch` | Signal the PTY foreground process group with SIGWINCH |
| `--version` | Print the binary version; use without a mode |
| `--help`, `-h` | Print usage without starting a session |
| `--list`, `list` | List sessions; optionally pass a socket directory |

By default Ctrl-Z suspends the client and restores the local terminal. Resume it with your shell's `fg`. Ctrl-C is forwarded to the PTY. Closing the client or losing its terminal leaves the command running. Exit the command normally to end the session; send SIGTERM to a foreground `-N` server to terminate it.

```sh
gtach -n "$HOME/.gtach/job" sh -c 'exec ./long-running-job'
printf 'echo hello\n' | gtach -p "$HOME/.gtach/shell"
gtach -a "$HOME/.gtach/shell" -e '^A' -r winch
```

Interactive attach requires a TTY on stdin. `-n`, `-N`, and `-p` do not. `-N` returns the command's success/failure; an attaching client returns success when the connection ends, not the remote command's exit status.
