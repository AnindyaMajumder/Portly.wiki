# Recipes

## Change terminal output

1. Edit `internal/cli` (rendering lives only there).
2. `go test ./internal/cli -update`
3. Review every changed file in `internal/cli/testdata/`.
4. Every error must say what to do next. stdout is data, stderr is diagnostics.

Playbook: [portly-output](https://github.com/AnindyaMajumder/Portly/blob/main/.agents/skills/portly-output/SKILL.md)

## Add a reason code

All four must agree or the contract tests fail:

1. `schema/portly.v1.schema.json` (first, the schema leads)
2. `internal/domain/reason.go`, with its exit status
3. `resources/json.md`
4. `internal/cli/messages.go`, the explanation and next step

Codes and exit statuses never change within 1.x. Adding is fine.

## Add OS-specific code

1. Give every OS the same function, each in its suffixed file: `_linux.go`, `_darwin.go`, `_windows.go`, or `_unix.go` for both Unixes.
2. `make vet` compiles all three. `make cross` builds every release target.

Playbook: [portly-platform](https://github.com/AnindyaMajumder/Portly/blob/main/.agents/skills/portly-platform/SKILL.md)

## Add a flag or command

1. Cobra code goes in `internal/cli`, the behaviour in an `app` use case.
2. If it changes JSON, update the schema first, then [resources/json.md](https://github.com/AnindyaMajumder/Portly/blob/main/resources/json.md).
3. Update help golden files and the [README](https://github.com/AnindyaMajumder/Portly/blob/main/README.md) command table.

## Add a package or interface

- A new capability is a new module under `internal/modules/`. It imports only `domain`; `tests/arch/rules.go` lists what each layer may import.
- No `utils`, `helpers` or `common` packages.
- Declare an interface in the package that **uses** it, and only when tests or several implementations need one.

Playbook: [portly-architecture](https://github.com/AnindyaMajumder/Portly/blob/main/.agents/skills/portly-architecture/SKILL.md)

## Add a dependency

Open an issue first. New dependencies, config files, daemons, databases, cgo and the Docker SDK are discussed before code.

## Code style that the build enforces

- Every function, tests included, starts with a 1-2 line comment. No comment is longer than 2 lines.
- One job per function, about 50 lines. Early returns.
- Wrap an error once, with context. Never log and return.

Source of truth: [CONTRIBUTING.md](https://github.com/AnindyaMajumder/Portly/blob/main/CONTRIBUTING.md) "Recipes", [AGENTS.md](https://github.com/AnindyaMajumder/Portly/blob/main/AGENTS.md)
