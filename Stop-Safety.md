# Stop Safety

`portly stop` ends processes on someone's machine. A wrong stop is worse than no stop, so Portly **refuses rather than guesses**. Most of the code in `stopper` exists to prove the target is still the one the user approved.

## Three rules of thumb

1. **Discovery describes, policy decides, executors act.** Signal calls exist only in executors, and executors accept only an approved, revalidated `StopTarget`. `tests/arch` checks this.
2. **Missing evidence means refuse.** If something we could not read might change the target, we stop nothing.
3. **Names never grant permission.** A process called `node` or a project with high confidence is not a reason to stop it.

## Revalidation, right before the signal

```mermaid
sequenceDiagram
  participant U as User
  participant A as app
  participant S as stopper
  participant OS
  A->>S: Decide(snapshot)
  S-->>A: StopPlan
  A->>U: show targets, other ports, children
  U-->>A: y (or --yes)
  A->>S: Run(target)
  S->>OS: pin process
  S->>OS: new snapshot
  S->>S: Decide again, compare with plan
  S->>OS: re-read identity and the same socket
  S->>OS: pin still alive?
  S->>OS: graceful signal
  S->>OS: target gone, socket gone, port free twice 1 s apart?
  S-->>A: Outcome
```

Nothing slow happens between the re-read and the signal.

## The invariants, in plain words

| # | Rule |
|---|---|
| 1 | Force kill only with `--force`, after a graceful stop was delivered and the target still holds the port (or no graceful method exists), after a second confirmation, with every check rerun. Container graceful stop always uses `t=-1`; if the engine rejects it, report it, never retry without. |
| 2 | Never signal an unvalidated PID. Pin, new snapshot, policy again, compare, re-read, check pin, signal. |
| 3 | Never guess among owners. Ambiguous, unresolved, protected, supervised or forwarder: refuse. |
| 4 | `--yes` skips only prompts. It never implies `--force`. `--force` and `--expect` skip no check. |
| 5 | A bare port means TCP. UDP needs `/udp`. |
| 6 | Never run sudo. Print the command. |
| 7 | Success only when the target is gone, its socket is gone, and the port is free twice, 1 s apart. |
| 8 | Never read other processes' environment variables. |
| 9 | Process-derived text is hostile: sanitize for terminals, mask secrets everywhere. |
| 10 | Never guess a project name without evidence. |
| 11 | One plan per command, grouped by target. Show every other endpoint and child affected. A target refused under one port is not stopped through another. |
| 12 | Stop a container only through an engine proven local, never the one Portly runs in. |
| 13 | Printed commands quote or omit process-derived names. |
| 14 | Stop is refused on an OS whose evidence gate has not passed. |

## Every rule needs three tests

For any rule you add or touch, write:

- one test where it **allows**
- one where it **refuses**
- one where **state changes in between** (PID reused, socket closed after the prompt, owner restarted)

The stop policy needs 100% coverage: `make cover`.

## Before you change stop code

Read [.agents/skills/portly-security](https://github.com/AnindyaMajumder/Portly/blob/main/.agents/skills/portly-security/SKILL.md). It is the threat model and checklist for `stopper`, `discovery`, `docker`, `project` and `textsafe`.

Source of truth: [ARCHITECTURE.md](https://github.com/AnindyaMajumder/Portly/blob/main/resources/ARCHITECTURE.md) section 10, [AGENTS.md](https://github.com/AnindyaMajumder/Portly/blob/main/AGENTS.md) "Safety invariants"
