# Codebase Tour

## Layers

Imports point down only. `tests/arch` fails the build otherwise.

```mermaid
flowchart TD
  cmd["cmd/portly<br/>wires modules, sets exit status"] --> cli
  cli["internal/cli<br/>flags, tables, JSON, prompts"] --> app
  cli --> textsafe["platform/textsafe<br/>escape stripping, secret masking"]
  app["internal/app<br/>use cases, the only place modules meet"] --> discovery & project & docker & stopper & updater
  discovery & project & docker & stopper & updater --> domain["internal/domain<br/>types, reason codes, pure rules"]
```

Modules never import each other. If two modules need to cooperate, `app` combines them.

| Path | Job | Start reading at |
|---|---|---|
| `cmd/portly/` | wiring, exit status | `main.go` |
| `internal/cli/` | Cobra commands, rendering, JSON, prompts, error messages | `cli.go`, `stop.go`, `messages.go`, `testdata/*.golden` |
| `internal/app/` | `List`, `Inspect`, `Plan` and `Execute` a stop, `Update` | `report.go`, `stop.go`, `app.go` |
| `internal/domain/` | types, identity comparison, reason codes, exit statuses | `stop.go`, `identity.go`, `reason.go` |
| `internal/modules/discovery/` | sockets and processes per OS | `source_<os>.go`, `*_parse.go` |
| `internal/modules/project/` | which project a process belongs to | `detect.go` |
| `internal/modules/docker/` | stdlib client for the local Docker and Podman API | `list.go`, `stop.go`, `endpoint.go` |
| `internal/modules/stopper/` | pure stop policy, revalidation, executors, verification | `policy.go`, `run.go`, `verify.go` |
| `internal/modules/updater/` | find, verify, install releases | `updater.go` |
| `tests/arch/` | layer, library, signal-call and comment rules | `rules.go` |
| `tests/e2e/` | real listeners, real stops of servers the tests start | `stop_test.go` |

| Layer | Must not |
|---|---|
| `domain` | do I/O, import other Portly code |
| `modules/*` | import another module, print, exit |
| `app` | know about flags, colours or JSON |
| `cli` | decide what may be stopped |
| `cmd` | contain logic |

## How `portly stop 8000` flows

1. `cli` parses `8000` into a `domain.StopRequest` (a bare port means TCP).
2. `app.Plan` takes a `Snapshot` and calls `stopper.Decide`, which returns a `domain.StopPlan`: targets and refusals, grouped by target.
3. `cli` shows each target, the other endpoints and child processes it affects, and asks.
4. `app.Execute` calls `stopper.Run` per target: pin, new snapshot, decide again, compare with the plan, re-read identity and socket, check the pin is alive, signal, verify.
5. Each target ends in a `domain.Outcome`: `stopped`, `draining`, `still_listening`, `restarted`, `taken_over`, `pending` or `unknown`.

Listing is simpler: discovery and docker run in parallel, sockets are attributed to owners, projects are detected inside a 3 s deadline. A slow or failing source never fails the scan; its fields become unknown and a warning is added.

## Words used in the code

| Word | Means |
|---|---|
| Snapshot | one view of sockets and processes, completeness per endpoint: `complete`, `partial`, `unavailable` |
| Identity | process, socket and ownership identity are separate. A port number alone identifies none of them |
| Family | a verified parent and workers sharing one socket (gunicorn, node cluster) |
| Reloader | a parent that restarts its child (Django, Flask) |
| Forwarder | relays a port for something else (docker-proxy, sshd, VM managers). Always refused |
| Supervised | restarted by systemd, launchd or a process manager. Refused |
| Pin | a handle (pidfd on Linux) that keeps the process identity fixed until the signal |
| Approval | single-use `domain.Approval`, only `stopper` creates one |
| Plan id | hash of the targets, checked by `--expect` |
| Evidence gate | stop is enabled on an OS only after real-server tests passed there |
| Reason code | stable refusal name in `domain/reason.go`, mapped to an exit status |

## Dependencies

| Library | Allowed in |
|---|---|
| Cobra, Lip Gloss | `cli` |
| gopsutil | `discovery`, never on Linux, never for sockets |
| `golang.org/x/sys` | `discovery`, `stopper`, `docker` |

No Viper, Docker SDK, cgo, config file or daemon. A new dependency starts with an issue.

Source of truth: [ARCHITECTURE.md](https://github.com/AnindyaMajumder/Portly/blob/main/resources/ARCHITECTURE.md) sections 3 to 6, [AGENTS.md](https://github.com/AnindyaMajumder/Portly/blob/main/AGENTS.md) "Project map"
