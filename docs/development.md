# Development

```sh
go test -race ./...
CGO_ENABLED=0 go test ./...
go vet ./...
```

`make test` runs `go test ./...` and `make vet` runs `go vet ./...`. CI runs the three above on Linux and macOS, with a `gofmt` check and `sh -n install.sh`.

## Releasing

The release process follows [pkar/schain](https://github.com/pkar/schain): push a `v*` tag, pass tests on both OSes, cross-build stripped CGO-disabled binaries, generate `checksums.txt`, and publish a GitHub release with generated notes, `LICENSE` and `NOTICE`. Library versions use the same tags.

After merging and verifying main, create and push the next semver tag:

```sh
git switch main
git pull --ff-only
git tag -a vX.Y.Z -m vX.Y.Z
git push origin vX.Y.Z
```

`NOTICE` names the modules the binaries are built from. Change it with `go.mod`.
