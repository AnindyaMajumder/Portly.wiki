# Platforms

## What works where

| Capability | Linux | macOS | Windows |
|---|---|---|---|
| List and inspect | Full | Full | Full, connected UDP not distinguishable |
| Graceful stop, single owner | amd64 and arm64 | Yes | No graceful method |
| Graceful stop, process family | Verified families | No | No |
| Force kill | amd64 and arm64 | Yes | Yes |
| Docker containers | amd64 and arm64 | After its evidence gate | After its evidence gate |
| Podman containers | List only | List only | List only |

Stop is enabled on an OS only after its **evidence gate** passed: real-server tests on that OS (`gate_<os>.go` in `stopper`, `make gate`).

## How each OS is read

| | Linux | macOS | Windows |
|---|---|---|---|
| Sockets | `/proc/net/{tcp,udp}{,6}` | `/usr/sbin/lsof`, cross-checked with `netstat` | `GetExtendedTcpTable`, `GetExtendedUdpTable` |
| Owner | socket inode in `/proc/*/fd` | reported by lsof | owner PID, checked against bind time |
| Process details | `/proc/PID/*` | sysctl, gopsutil, `/bin/ps` | process handle, gopsutil |

gopsutil is never used on Linux and never for sockets. External programs run by absolute path, with separate arguments, a minimal environment and a deadline.

## Writing OS code

- OS code lives only in `_linux.go`, `_darwin.go`, `_windows.go` or `_unix.go` files.
- Every OS gets the same function in its own file.
- `make vet` compiles for every OS; `make cross` builds every release target.
- If you can't run it natively, write it under "Not verified" in the PR.

## Release tiers

| Tier | Targets |
|---|---|
| Supported | Linux amd64/arm64, macOS 13+ amd64/arm64, Windows amd64 |
| Tested in part | Linux 386, armv6, armv7, s390x; Windows 386, arm64 |
| Build only | Linux riscv64, ppc64le |

Playbook: [portly-platform](https://github.com/AnindyaMajumder/Portly/blob/main/.agents/skills/portly-platform/SKILL.md). Source of truth: [ARCHITECTURE.md](https://github.com/AnindyaMajumder/Portly/blob/main/resources/ARCHITECTURE.md) sections 7 and 13
