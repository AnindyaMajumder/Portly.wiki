# Releasing

## How a release happens

```mermaid
flowchart LR
  tag["maintainer pushes v* tag"] --> wf[".github/workflows/release.yml"]
  wf --> gr["GoReleaser, pinned version"]
  gr --> out["archives, deb, rpm, apk, Arch packages<br/>signed checksums, SBOM"]
  out --> smoke["install, update, uninstall<br/>on Linux, macOS, Windows"]
```

Only maintainers tag. Nobody runs `goreleaser release` by hand.

## Before tagging

Follow the [release-check playbook](https://github.com/AnindyaMajumder/Portly/blob/main/.agents/skills/release-check/SKILL.md):

1. `make check-all` passes.
2. `make snapshot`, then run one archive's binary and check `--version`.
3. `CHANGELOG.md` has the version. Schema, reason codes and exit codes are unchanged within 1.x.
4. The latest CI run on `main` is green for every OS.
5. Evidence gates passed per OS, or stop stays refused there. Release notes state the support tiers.

## Build it locally

```sh
make snapshot   # same packages as a release, publishes nothing, output in dist/
make packages   # install and remove each Linux package in throwaway containers
```

## Versions

SemVer. The [JSON Contract](JSON-Contract) is the compatibility contract. Until 1.0.0 every release is a pre-release, so `portly update` answers "Only pre-releases are published" and users update by running the newer install command.

Source of truth: [CONTRIBUTING.md](https://github.com/AnindyaMajumder/Portly/blob/main/CONTRIBUTING.md) "Releases", [ARCHITECTURE.md](https://github.com/AnindyaMajumder/Portly/blob/main/resources/ARCHITECTURE.md) section 15
