# Commits and PRs

## Commits

One logical change per commit, committed as you go. Code and its tests in the same commit.

`<type>: <what changed>`, subject line only, lower case after the colon, no full stop, at most 80 characters. `make hooks` enforces the format and runs `make check` on code commits.

| Type | Use for | Example |
|---|---|---|
| `feat` | new behaviour users see | `feat: enable single-process stops on macos and windows` |
| `fix` | wrong behaviour corrected | `fix: match package names to the release files` |
| `test` | tests only | `test: cover the windows inherited socket rule` |
| `refactor` | same behaviour, better code | `refactor: fix staticcheck findings` |
| `perf` | faster or smaller | |
| `docs` | documentation, changelog | `docs: release 0.8.6` |
| `build` | Makefile, GoReleaser, scripts, dependencies | `build: add git hooks for commit subject and make check` |
| `ci` | GitHub workflows | `ci: fix the windows cmd version check` |
| `chore` | anything else | `chore: update gitignore` |

## Pull requests

One topic per PR. CI must be green on every OS before review. The title follows the commit format. The [template](https://github.com/AnindyaMajumder/Portly/blob/main/.github/pull_request_template.md) asks for:

| Section | Write |
|---|---|
| What and why | what changes for the user, the problem, the issue link |
| How it was tested | each command and its result; new tests by name; for safety rules the allow, refuse and state-change tests |
| Safety and contract | invariants touched and why they hold; schema, reason code, exit status or golden changes. "None" if nothing applies |
| Not verified | platforms you could not test |

Update `README.md`, `resources/ARCHITECTURE.md`, `resources/json.md`, the schema and `CHANGELOG.md` in the same PR when the change affects them.

Security problems go through [SECURITY.md](https://github.com/AnindyaMajumder/Portly/blob/main/SECURITY.md), not a public issue.

Source of truth: [AGENTS.md](https://github.com/AnindyaMajumder/Portly/blob/main/AGENTS.md) "Commits" and "Pull requests"
