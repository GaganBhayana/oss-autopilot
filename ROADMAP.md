# Roadmap (Nov 2026 – Nov 2027)

One product in active build at a time, plus the shared engine; the others do foundation work (pure logic, parsers, fixtures, docs) on a rotation so every repo moves every week.

| Phase | Dates | Focus | Exit gate |
| --- | --- | --- | --- |
| 0. Engine | 23 Nov – 21 Dec 2026 | forge-core M1: GitHub App kit, evidence core, LLM layer, sandbox interface | v0.1.0 tagged; used by proof |
| 1. PRoof | 23 Nov 2026 – 29 Jan 2027 | PRoof MVP: evidence card, repro, policy file, AI summary | GitHub App live on 3 real repos; launch post |
| 2. BumpFix | 1 Feb – 12 Apr 2027 | npm + Python upgrade fixer, recipe base | 20 real upgrade PRs fixed; recipe site live |
| 3. FlakeHound | 12 Apr – 24 May 2027 | JUnit ingestion, detection, clustering, AI root cause, quarantine PRs | Running on 10 repos |
| 4. ToolTrust | 24 May – 19 Jul 2027 | Crawler, static rules, sandboxed dynamic checks, grades site | 2,000 packages graded publicly |
| 5. HarnessCI | 19 Jul – 20 Sep 2027 | Task mining, harness adapters, PR diff reports | Action published; leaderboard v1 |
| 6. Harden | 20 Sep – 30 Nov 2027 | v1.0 releases, docs, talks, integrations | All five at v1.0 |

## Status

- 2026-11-22: repos created, plans and backlogs written, autopilot scheduled.
- 2026-11-29 (W48): 21 PRs merged. forge-core M1 is 8/13, proof M0 is 8/11, and each rotation repo is 2 tasks in. No releases yet; proof M0 is expected to finish next week.
- 2026-12-06 (W49): 21 task PRs merged plus 5 backlog PRs. forge-core M1 is complete (13/13) and M2 is 2/7; proof M0 is complete (11/11). Releases [forge-core v0.1.0](https://github.com/GaganBhayana/forge-core/releases/tag/v0.1.0) and [proof v0.0.0](https://github.com/GaganBhayana/proof/releases/tag/v0.0.0) were made by the owner the same day (autopilot sessions can't push tags or create releases), and proof's PR-012b is unblocked.
- 2026-12-13 (W50): 21 task PRs merged plus 4 planning PRs. forge-core M2 is complete (7/7) and M3 is 2/6; proof M1 is 8/11 and its launch-bar tasks are planned. The forge-core v0.2.0 release commit is merged ([#25](https://github.com/GaganBhayana/forge-core/pull/25)), but the tag and release wait on the owner: this session can't push tags or create releases. Until then proof's PR-013b and PR-015 are blocked.
- 2026-12-24 (W52, covers 14 – 24 Dec): 44 task PRs merged plus 5 backlog PRs. forge-core M3 is complete and M4 is 6/8; flakehound, tooltrust and harnessci M0 are complete. proof's app wiring still waits on the forge-core v0.2.0 tag, and five releases wait on the owner.
