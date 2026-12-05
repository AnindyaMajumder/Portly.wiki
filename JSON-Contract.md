# JSON Contract

Scripts and agents use `--json`. Its shape, reason codes and exit statuses are a **frozen 1.x contract**: fields may be added, never changed or removed.

## Rules

- stdout is data, stderr is diagnostics.
- `--json` prints **exactly one document**, errors included.
- `--help`, `--version` and `completion` always print text.
- Values that can't be read are `null`.
- Change [schema/portly.v1.schema.json](https://github.com/AnindyaMajumder/Portly/blob/main/schema/portly.v1.schema.json) **before** the code.

| Command | Fields besides `schema_version`, `command`, `error`, `warnings` |
|---|---|
| `portly --json` | `ports`, `hidden_udp` |
| `portly 8000 --json` | `ports` |
| `portly stop 8000 --json` | `plan_id`, `targets`, `results` |
| `portly update --json` | `update` |

## Two-step stop from a script

`stop --json` never prompts. Without `--yes` it stops nothing and returns a `plan_id`:

```sh
plan=$(portly stop 8000 --json | jq -r .plan_id)
# show the plan to a person, then:
portly stop 8000 --yes --json --expect "$plan"
```

If the targets changed in between, the whole command is refused with `target_changed`. The id is not a secret and authorizes nothing.

## Exit statuses

| Exit | Meaning |
|---|---|
| 0 | ok, also a lookup of a free port |
| 1 | internal error, failed update |
| 2 | bad usage |
| 3 | nothing listening |
| 4 | permission denied or owner unresolved |
| 5 | refused |
| 6 | confirmation required or cancelled |
| 7 | signalled but not `stopped` |
| 8 | several ports with different outcomes |

The reason code for each status is in [resources/json.md](https://github.com/AnindyaMajumder/Portly/blob/main/resources/json.md). Adding one: see [Recipes](Recipes#add-a-reason-code).

Source of truth: [resources/json.md](https://github.com/AnindyaMajumder/Portly/blob/main/resources/json.md), [schema/portly.v1.schema.json](https://github.com/AnindyaMajumder/Portly/blob/main/schema/portly.v1.schema.json)
