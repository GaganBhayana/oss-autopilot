M1 App wiring: PRoof now runs against real pull requests, as a GitHub App or as a GitHub Action. It collects a PR snapshot over the GitHub API, reads `.proof.yml` from the base commit, and posts a sticky evidence card, labels and a check run.

This tag points at the merge of #36, the last M1 task. Work merged since then (#37, #38; M2) is not part of this release. `package.json` still says 0.0.0: PRoof is not published to npm.

## Pipeline
- Pipeline skeleton with collectors and actions (#12)
- Depend on forge-core (#18; now pinned to v0.3.0)

## Collect
- Map GitHub API responses to snapshots (#14)
- Collectors over the GitHub API (#19)
- Read `.proof.yml` from the base commit, so a PR cannot change its own policy (#34)

## Act
- Plan label changes and the check run (#15)
- Sticky card, labels and check run (#20)

## Events and entry points
- Parse the `/proof recheck` command (#21)
- Event handlers for PR events and `/proof recheck` (#22)
- GitHub App entry (#35)
- GitHub Action packaging (#36)
