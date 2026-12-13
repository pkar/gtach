# gtach

Run a command in a persistent PTY, detach, and attach again without stopping it. Pure Go, with a CLI and an importable library. Linux and macOS; no C compiler, cgo, external dtach binary, or terminal emulator.

Inspired by [dtach](https://github.com/crigler/dtach) by Ned T. Crigler. This is an independent implementation, not a source translation or a wire-compatible replacement. gtach clients connect only to gtach sessions.

## Disclaimer

This project was developed heavily with AI assistance. Treat the code as untrusted until you have reviewed and tested it for your use case. It has not had an independent security audit. No warranty is provided.

## Install

Install with Go 1.25 or newer:

```sh
go install github.com/pkar/gtach/cmd/gtach@latest
```

Download a binary from [releases](https://github.com/pkar/gtach/releases), or inspect and run the installer:

```sh
curl -fsSLO https://raw.githubusercontent.com/pkar/gtach/main/install.sh
sh install.sh
```

The installer verifies SHA-256 checksums for Linux amd64/arm64 and macOS arm64 binaries. On other Linux/macOS targets it builds the same release tag with Go. It installs to `~/.local/bin` by default; set `GTACH_INSTALL_DIR` to choose another directory. Checksums detect corruption; they are not independent signatures.

Build locally with `make`, or install to `~/.local/bin` with `make install`. Set `PREFIX` or `BINDIR` to override the destination.

## Use

Run `gtach` with no arguments in any directory. It starts your shell in a session that belongs to that directory. Press Ctrl-\ to detach, then run bare `gtach` from the same directory to resume that shell with its state intact. Use `exit` or Ctrl-D to end the shell.

```sh
gtach          # start this directory's shell, or resume it
gtach list     # automatic sessions, their directories and status
```

A named session runs any command on a socket you choose, in a directory with mode 0700:

```sh
mkdir -p "$HOME/.gtach"
chmod 700 "$HOME/.gtach"
gtach -A "$HOME/.gtach/shell" "$SHELL"                        # attach, or create and attach
gtach -n "$HOME/.gtach/job" sh -c 'exec ./long-running-job'   # create detached
gtach -a "$HOME/.gtach/job"                                   # attach to it
```

## Docs

| Doc | What's in it |
| --- | --- |
| [docs/cli.md](docs/cli.md) | the directory's shell, its prompt and environment, replay on attach, `list`, every mode and option |
| [docs/library.md](docs/library.md) | `Start`, `Dial` and `Client` from Go, and replay |
| [docs/boundaries.md](docs/boundaries.md) | who can reach a socket, what a session keeps in memory, what gtach leaves out |
| [docs/development.md](docs/development.md) | the checks and how a release is made |

## Security

Report a hole privately, as `SECURITY.md` says. Anyone who can connect to a session's socket can type into it.

## License

MIT (`LICENSE`), Copyright (c) 2026 pkar. `NOTICE` lists what's included from others. dtach remains a separate GPL-licensed project.
