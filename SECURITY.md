# Security

Report a hole privately: on GitHub, this repository's Security tab, then
"Report a vulnerability". Not in a public issue.

You get an answer within a week, and a fix or the reason there won't be
one before anything is made public. Only the latest release is fixed.

gtach has not had an independent security audit.

## What isn't a hole

- A session's socket is its only lock: anyone who can connect has the
  whole session, typing included. gtach makes the socket mode 0600 and
  refuses a socket directory that isn't yours with mode 0700. That keeps
  other users out. It doesn't separate programs running as you, and it
  doesn't stop root.
- Replay is raw. A CLI session keeps its last 1 MiB of output in the
  server's memory and sends it to each client that attaches, escape
  sequences included. Your terminal interprets them like live output.
- `checksums.txt` is in the same release as the binaries. It catches a
  bad download, not a tampered release.
