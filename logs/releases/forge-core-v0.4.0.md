M4 Sandboxes: run untrusted commands in a locked-down Docker container, in the repository's own GitHub Actions workflow, or locally, under limits for a whole job. Full details are in the [0.4.0 section of CHANGELOG.md](https://github.com/GaganBhayana/forge-core/blob/v0.4.0/CHANGELOG.md).

This tag points at the merge of #44, the last M4 task. It also includes the first two M5 GitHub calls (#42, #43), which merged before it. #45 (FC-037) is not part of this release.

## Docker
- `docker run` arguments from a sandbox policy: no network, read-only root, dropped capabilities, non-root user, digest-pinned images (#32)
- Docker runner with timeouts, output caps and `docker kill` on timeout (#34)

## Limits
- `withRunLimits`: caps on runs, wall time and output for one job (#33)

## GitHub Actions
- Workflow dispatch and run lookups in the REST client (#35)
- Actions dispatch runner that runs a job in the repository's own workflow (#37)

## Artifacts
- Safe in-memory zip reader with zip-bomb caps (#36)
- Run artifacts from the local and Docker runners (#39)
- Actions run artifacts (#41)

## GitHub REST (first M5 calls)
- List pull requests, read an issue and a file (#42)
- Remove labels and create issues (#43)

## Docs
- "Choosing a runner" in the README and the v0.4.0 notes (#44)

Breaking: a 410 Gone is now `NOT_FOUND` for every call (it was `INVALID_INPUT`).
