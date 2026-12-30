# Changelog

Notable changes to this repository, newest first. Each PR adds a Changie
fragment under `.changes/unreleased/`; merging to `main` releases them.

## v0.4.0 - 2026-12-30

### Changed

* Dependency updates, and a change of the Dockerfile goes to the model review

## v0.3.1 - 2026-12-28

### Fixed

* Dependency updates: chore(container): update image node to c88745c (#28)

## v0.3.0 - 2026-12-21

### Added

* A tier file for the merge check and a CODEOWNERS file with the same owner-only paths, so that the reviewer App can review the agent pull requests here and a review ruleset can require the review of the owner on those paths (design 0011 of tnwks-coe).

## v0.2.5 - 2026-12-20

### Security

* The privacy check reads PRIVACY_TERMS from the environment privacy, which deploys from main and v* tags only, and a PR is checked by privacy-pr.yaml with the checker of main (app-repo-template v0.20.3).

## v0.2.4 - 2026-12-19

### Fixed

* Release: the caller passes RELEASE_APP_PRIVATE_KEY by name again, so the release job in the environment release gets its key.

### Security

* The release job takes RELEASE_APP_PRIVATE_KEY from the environment release, which deploys from main only, instead of a repository secret (github-workflows v1.17.0).

## v0.2.3 - 2026-12-14

### Fixed

* Dependency updates: chore(container): update image node to bb1bfa8 (#17)

## v0.2.2 - 2026-11-30

### Fixed

* Dependency updates: chore(container): update image node to be979e5 (#9)

## v0.2.1 - 2026-11-23

### Fixed

* Dependency updates: chore(container): update image node to e9f565d (#5)

## v0.2.0 - 2026-11-22

### Changed

* The image builds the upstream ssh-mcp at tag v2.27.1. Upstream changed the command classifier only: commands inside the shell grammar, behind interpreter options and in split filters get the class of what they run, which closes two published advisories. The tool list, the tool schemas, the config, the audit log and the SSH handling did not change

## v0.1.0 - 2026-11-21

### Added

* The image of the host server: the upstream ssh-mcp at tag v2.26.0, built from its commit with the steps of its own Dockerfile and no change of code, and its test against a fake host (bearer token, allowed hosts, the pinned tool list, a read as a normal user, a strict host key)
