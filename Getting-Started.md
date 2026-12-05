# Getting Started

## You need

- Go 1.27.4 or later
- `make`
- A C compiler such as gcc. The race detector in `make check` needs cgo.
- Docker, only for the container tests

## Build, check, run

```sh
git clone https://github.com/AnindyaMajumder/Portly.git
cd Portly
make hooks        # once per clone: commit subject check, make check before code commits
make check        # format, vet for every OS, architecture rules, unit tests with -race, build
bin/portly        # list your ports
bin/portly 8000   # details for one port
```

`make help` lists every target.

## Run one test

```sh
go test ./internal/modules/stopper -run TestRefusals/shared_by_strangers -v
```

## Try a stop without risk

Start your own listener, then stop it. Never point `portly stop` at a port you did not open yourself.

```sh
python3 -m http.server 8765 &
bin/portly stop 8765        # shows the plan, asks [y/N]
bin/portly stop 8765 --json # stops nothing, prints the plan and a plan_id
```

## Next

- [Codebase Tour](Codebase-Tour) to find your way around
- [Testing](Testing) to know what to run before a commit

Source of truth: [CONTRIBUTING.md](https://github.com/AnindyaMajumder/Portly/blob/main/CONTRIBUTING.md), [AGENTS.md](https://github.com/AnindyaMajumder/Portly/blob/main/AGENTS.md)
