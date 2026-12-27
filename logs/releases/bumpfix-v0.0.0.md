First tagged snapshot of BumpFix: the M0 foundation. Pure logic only, with no I/O: it recognises upgrade PRs, reads the failures they cause and checks proposed fixes.

This tag points at the merge of #14, the last M0 task. #12 (BF-015, M1) merged before it and is included; work merged after it (#15 to #18) is not part of this release.

## Detect upgrades
- Semver parsing and range checks (#1)
- Version bumps in `package.json` diffs (#2)
- Bumps in Python manifests (#3)
- Recognise upgrade PRs (#4)

## Read failures
- TypeScript compiler errors from CI logs (#5)
- Jest and Vitest failures (#7)
- pytest and Python import errors (#8)

## Context and recipes
- Changelog sections between two versions (#9)
- Recipe schema and matcher (#10)
- Lexers and import reader for the call-site finder (#12)

## Verify and report
- Anti-cheat verifier: refuses fixes that delete or weaken tests (#11)
- Fix summary for the commit message and PR comment (#14)
