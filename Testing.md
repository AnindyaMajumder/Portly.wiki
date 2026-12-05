# Testing

## Make targets

| Target | Runs | Needs |
|---|---|---|
| `make check` | format, vet for every OS, architecture rules, unit tests with `-race`, build | Go, gcc |
| `make cover` | 85% overall, 100% of the stop policy | Go |
| `make fuzz` | every parser for `FUZZTIME` (default 10s) | Go |
| `make lint` / `make vuln` | staticcheck on every OS / govulncheck | the tools installed |
| `make cross` | builds every release target | Go |
| `make e2e` | real listeners, real stops of servers the tests start | Linux |
| `make gate` | evidence gates with real gunicorn, uvicorn, Django, Flask | Linux, `tests/e2e/gate-requirements.txt` |
| `make docker-test` | throwaway labelled containers | Docker |
| `make distro-test` | static binary in Alpine, Debian, Fedora, Arch, openSUSE | images already pulled |
| `make perf` | time, memory and size budgets | Go |
| `make cycles` | 1,000 stops in a throwaway container (`CYCLES=n`) | Docker, ~30 min |
| `make packages` | install and remove each Linux package | Docker, `make snapshot` output |
| `make check-all` | everything above except `cycles` and `packages` | all of the above |

## What to run for what you changed

| You changed | Run |
|---|---|
| any Go file, `go.mod`, `go.sum`, `Makefile` | `make check`, always |
| stopper, discovery, app stop, docker | also `make e2e`, plus `make docker-test` for docker |
| an `_<os>.go` file | also `make cross` |
| output, help, errors, JSON | also `go test ./internal/cli -update`, then read every changed golden file |
| a parser | also `make fuzz` |
| the stop policy | also `make cover` |
| docs only | nothing, but check every command and path you mention exists |

## Golden files

Terminal output is compared with `internal/cli/testdata/*.golden`. After an intended output change:

```sh
go test ./internal/cli -update
git diff internal/cli/testdata
```

Read the diff. A golden file is a contract with users, not a snapshot to rubber-stamp.

## Ground rules

- Tests use the standard library `testing` package only.
- Every package ships unit tests in the same commit as its code.
- Tests may only stop processes and containers **they started**. The machine belongs to someone.
- The `portly_evidence` build tag opens the evidence gates for tests and refuses anything that is not a child of the test binary or a labelled test container. It is never released.
- If your machine can't run a test (macOS, Windows, ARM, Docker), say so under "Not verified" in the PR. Never claim it passed.

## Never run

`sudo`, `kill`/`pkill`/`killall` or `portly stop` on a port you did not open, `docker stop/kill/rm/system prune`, `goreleaser release` without `--snapshot`.

Source of truth: [CONTRIBUTING.md](https://github.com/AnindyaMajumder/Portly/blob/main/CONTRIBUTING.md) "Tests", [AGENTS.md](https://github.com/AnindyaMajumder/Portly/blob/main/AGENTS.md) "Test before every commit", [Makefile](https://github.com/AnindyaMajumder/Portly/blob/main/Makefile)
