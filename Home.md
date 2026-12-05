# Portly developer wiki

Portly is a zero-config CLI that shows what uses local TCP and UDP ports, which project owns each one, and stops the owner safely. One static Go binary for Linux, macOS and Windows.

This wiki is for people who want to **work on Portly**. If you only want to use it, read the [README](https://github.com/AnindyaMajumder/Portly/blob/main/README.md).

> A wrong stop ends someone else's process. In Portly, safety rules come before features. When in doubt, Portly refuses.

## Start here

| I want to | Read |
|---|---|
| Build and run it in 5 minutes | [Getting Started](Getting-Started) |
| Find where code lives | [Codebase Tour](Codebase-Tour) |
| Understand why `stop` refuses so often | [Stop Safety](Stop-Safety) |
| Know what to test before I commit | [Testing](Testing) |
| Make a common change | [Recipes](Recipes) |
| Use Portly from a script | [JSON Contract](JSON-Contract) |
| Write OS-specific code | [Platforms](Platforms) |
| Open a pull request | [Commits and PRs](Commits-and-PRs) |
| Cut a release | [Releasing](Releasing) |
| Fix a confusing failure | [Troubleshooting](Troubleshooting) |

## The repo wins

This wiki explains and points. The files in the repository are the source of truth:

- [AGENTS.md](https://github.com/AnindyaMajumder/Portly/blob/main/AGENTS.md): rules, safety invariants and commands for anyone, person or coding agent
- [CONTRIBUTING.md](https://github.com/AnindyaMajumder/Portly/blob/main/CONTRIBUTING.md): layout, test matrix, recipes
- [resources/ARCHITECTURE.md](https://github.com/AnindyaMajumder/Portly/blob/main/resources/ARCHITECTURE.md): the design and its reasons
- [resources/json.md](https://github.com/AnindyaMajumder/Portly/blob/main/resources/json.md) and [schema/portly.v1.schema.json](https://github.com/AnindyaMajumder/Portly/blob/main/schema/portly.v1.schema.json): the output contract

If this wiki and a repo file disagree, the repo file is right. Please fix the wiki.
