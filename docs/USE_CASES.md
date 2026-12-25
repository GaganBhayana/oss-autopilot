# Use cases

What each tool in this portfolio is for, who would use it, and, as of 25 Dec 2026, what works and what does not yet. Every "works today" line names the code it rests on. Everything else is **planned** and names its task in that repo's `docs/TASKS.md`.

The facts were checked on 25 Dec 2026 against these `main` commits: forge-core `6a3ab12`, proof `bd851a8`, bumpfix `4242f92`, flakehound `cc09d32`, tooltrust `89258f2`, harnessci `b06920d`. The test counts come from each repo's offline check (`tsc` plus `node --test`), run that day.

## At a glance

| Product | Problem | Main users | Usable today as | Not yet | Launch target and gate (ROADMAP.md) |
| --- | --- | --- | --- | --- | --- |
| forge-core | Every trustworthy dev tool rebuilds webhooks, sandboxing, model calls and reports | Developers building GitHub Apps or CI bots | A TypeScript library from Git (tag `v0.1.0`, or `main` for everything newer) | npm package, tags v0.2.0+, v1.0 API | Engine phase done 21 Dec 2026; npm and v1.0 in M5 (Mar 2027 on) |
| proof | Maintainers can't tell good PRs from low-effort or AI "slop" without reading them all | OSS maintainers, team leads reviewing agent-written PRs | An offline triage library plus an eval harness | GitHub App, Action, reproduction, AI summary | 29 Jan 2027; App live on 3 real repos |
| bumpfix | Major dependency upgrades fail CI and sit open for months | Developers and platform teams using Renovate or Dependabot | Parsers, a recipe matcher and an anti-cheat verifier | Fetching logs, any fixing, commits, the Action | 12 Apr 2027; 20 real upgrade PRs fixed, recipe site live |
| flakehound | Flaky tests waste CI time and teach teams to ignore red builds | Developers and teams on GitHub Actions | A JUnit parser, flaky detection, clustering, ranking, quarantine edits and reports | Upload Action, ingest service, PR comments, AI explanations, dashboard | 24 May 2027; running on 10 repos |
| tooltrust | Agents get MCP servers and skills with shell, file and credential access, but nobody grades them | Developers installing MCP servers or skills; security teams keeping allowlists | Static scanners, a grader, badges, version diffs and an npm crawler | Other crawlers, scan store, public site, API, CLI, dynamic runs | 19 Jul 2027; 2,000 packages graded publicly |
| harnessci | Teams change SKILL.md, AGENTS.md and MCP configs every week with no way to tell if agents got better or worse | Developers and teams who maintain agent configs | Building blocks: lint, task files and mining, a Claude Code adapter, worktrees, stats and a report | `harnessci run` CLI, Action, other harnesses, leaderboard | 20 Sep 2027; Action published, leaderboard v1 |

All six repos are public under Apache-2.0 and pre-alpha. None is on npm or GitHub Marketplace. The only tags are forge-core `v0.1.0` and proof `v0.0.0`. The products' `package.json` files say `"private": true`.

## forge-core

**Problem.** Each tool in this portfolio needs the same hard parts: receiving GitHub webhooks safely, calling the REST API as an App installation, running untrusted code in a sandbox, calling a model within a budget, and reporting findings as PR comments or SARIF. forge-core does these once, using only the Node 22 standard library (zero runtime dependencies, by design: PLAN.md, Goals).

**Who uses it.** Developers who build GitHub Apps, CI bots or AI-assisted review tools in TypeScript. Today the five products in this portfolio are its only users.

**Individual scenario.** A developer wants a small App that comments on new PRs in their own repository. They start from `examples/hello-app/`, which uses `createApp`, `createInstallationTokenCache` and `upsertStickyComment`, and run it locally through a smee.io proxy with the steps in `docs/hello-app.md`. To add a model call, they wrap the PR body with `asUntrustedData` and cap spend with `BudgetLedger`, as in `examples/llm.ts`.

**Enterprise scenario.** A platform team runs several internal bots and wants one reviewed engine. They pin a Git tag and configure models from YAML with `createProvider`. That can be a self-hosted endpoint through `openai-compatible`, with its own `pricing` and a hard `budget`. Untrusted code runs through `createDockerRunner`, which uses no network, a read-only root, all capabilities dropped and a non-root user. Each job is capped with `withRunLimits`, and logs are redacted.

**Works today** (1,116 tests; 1,113 pass, 3 skipped, 0 fail):
- `util`, `schema`, `evidence` (Markdown and SARIF 2.1.0) and webhook verify, parse and dedup: M1, in tag `v0.1.0`.
- App JWTs, installation tokens, check runs with annotations, `createApp`, the memory queue and the YAML-subset config loader: M2, on `main` (CHANGELOG `[0.2.0]`).
- Anthropic and OpenAI-compatible adapters, the price table, `completeJson`, `withCache` and `createProvider`: M3, on `main` (CHANGELOG `[0.3.0]`).
- The local and Docker runners, `withRunLimits`, the Actions dispatch runner, `readZip` and run artifacts: M4, 7 of 9 tasks, on `main` (CHANGELOG `[Unreleased]`).
- Every README example is a file in `examples/` that a test runs.

**Not yet:**
- The v0.2.0 and v0.3.0 tags. Their release commits are merged, but this session can't create releases, so the owner has to. The README's install line already names `#v0.3.0`, which does not resolve yet.
- Artifacts from Actions runs (FC-033b) and the M4 docs and v0.4.0 notes (FC-034).
- REST calls the products wait for: listing PRs, reading issues and file contents, labels, issues, branches and commits (FC-035 to FC-037).
- Fuzz tests, an API snapshot, docs pages and npm readiness (FC-038 to FC-042). It is not on npm.

## proof (PRoof)

**Problem.** Busy repositories get many low-effort and AI-generated PRs. Existing bots guess from surface signals and auto-close, which also drives off real first-time contributors (PLAN.md, Why). PRoof gathers evidence instead: the linked issue, diff scope, tests, CI, the project's own CONTRIBUTING rules and, opt-in, a reproduction. It then posts one evidence card with a priority (`review-now`, `needs-info`, `low-evidence`) from a published score. It never auto-closes by default, and being AI-assisted is never scored.

**Who uses it** (PLAN.md, Users and jobs): maintainers of busy repos, first-time contributors who want fast and fair feedback, and enterprise team leads who triage agent-written PRs before human review.

**Individual scenario** (once the App ships). A maintainer installs the App, leaves `.proof.yml` at its defaults, and sorts the PR queue by the priority label. A typo fix from a newcomer with no linked issue still lands in `review-now`, since docs-only and typo fixes earn `docsOnly` +15 and CONTRIBUTING exemptions such as "typo fixes need no issue" are honoured. A PR that deletes a failing test lands lower.

**Enterprise scenario** (once the App ships). A team lead turns on labels and the check run and tightens `weights` and `thresholds` in `.proof.yml`. Agent-written PRs then reach human review in evidence order. The provenance note shows which coding agents the commit trailers name, at 0 points.

**Works today** (1,013 tests pass):
- The whole triage pipeline as a library: checks, rules, scoring and the card (`triagePr`, `runPipeline`).
- GitHub collectors and actions on a read-only reader and a small writer (`createGitHubCollectors`, `createGitHubActions`), and the `/proof recheck` command and event handler (`createEventHandler`).
- The policy schema with safe defaults (`src/policy.ts`). Auto-close needs `enabled` and `confirm`.
- The offline eval, `npm run eval`, on 40 synthetic but realistic labelled cases (24 from first-time contributors). It passes its launch bar: first-time false positives 0.0% (0/24) and `review-now` precision 95.0% (19/20). Accuracy is 72.5% (29/40), and `low-evidence` recall is only 16.7% (2/12): most low-quality PRs are ranked `needs-info`, not `low-evidence`.

**Not yet:**
- There is no way to install it. The App server (PR-015) and the Action (PR-016) wait for a forge-core tag with the App kit (v0.2.0), and so does reading `.proof.yml` from the base commit (PR-013b).
- Before/after reproduction (PR-018, PR-018a), the AI summary (PR-019, PR-019a), the docs site and demo repo (PR-020, PR-020a), the churn-weight decision (PR-029) and optional auto-close (PR-031).
- The eval has no real public PRs yet, and nobody runs PRoof on a real repository.

## bumpfix (BumpFix)

**Problem.** Renovate and Dependabot open upgrade PRs, but they don't fix the code a breaking change affects. So majors fail CI and sit open, and dependency debt turns into security debt (PLAN.md, Why). BumpFix is meant to make those PRs pass: known recipes first, codemods second, a budgeted agent last, all verified by the project's own checks and anti-cheat rules. It never merges.

**Who uses it.** Developers whose Renovate or Dependabot PRs are red, and platform teams with many repositories and long-open upgrade PRs.

**Individual scenario** (today, as a library). A developer has a red `@types/react` 18 → 19 PR. They run the CI log through `parseTscLog` and the manifest diff through `diffPackageJsonText` and `classifyBump`. `matchRecipes` then finds `types-react-18-to-19-useref-argument` and says what to change.

**Enterprise scenario.** A platform team uses `verifyFixDiff` as a gate on any upgrade fix, from a person or an agent. It refuses diffs that delete or skip tests, add `any`, add a bare `@ts-ignore` or change more than 300 lines. Recipes the team writes go into a shared library, checked by `validateRecipe`.

**Works today** (296 tests pass):
- Semver and PEP 440 versions, bump detection in `package.json`, `requirements*.txt` and `pyproject.toml`, and spotting upgrade PRs.
- CI log parsers for `tsc`, Jest and Vitest, pytest and Python import errors, and changelog sections between two versions.
- The recipe schema and matcher, with 5 recipes in `recipes/` (Jest 30 matcher aliases, Next.js 15 async request APIs, two `@types/react` 19 changes, `uuid` 8 deep imports).
- The anti-cheat verifier, and a JS/TS and Python lexer and import reader for finding call sites (BF-015).

**Not yet:**
- The fix summary renderer (BF-011, the last M0 task).
- Everything that touches GitHub or CI: depending on forge-core, fetching CI logs, release notes, call sites over a repository, the fix ladder and agent step, commits, recipe capture and the Action (BF-012 to BF-019). Several of these wait for a forge-core tag after v0.1.0.
- Python recipes. There are no real fixes yet and no recipe site.

## flakehound (FlakeHound)

**Problem.** Flaky tests waste CI minutes and teach teams to ignore red builds. Paid tools exist; open-source ones cover one framework (PLAN.md, Why). FlakeHound reads JUnit results, detects flaky tests statistically (no model needed), groups failure signatures, explains likely causes with AI, and opens quarantine or fix PRs.

**Who uses it.** Developers and teams on GitHub Actions with JUnit-producing test runners.

**Individual scenario** (today, as a library). A developer downloads JUnit XML from recent runs. `normaliseJunit` reads it (jest-junit, Vitest, pytest, gotestsum, Maven Surefire, rspec_junit_formatter). `detectFlaky` flags tests that both pass and fail, with a Wilson interval and a minimum sample, and `rankFlaky` orders them by estimated wasted minutes. They then quarantine one with `quarantineJsTest`, `quarantinePytestTest` or `quarantineGoTest`, or with the pytest quarantine list in `docs/quarantine.md`.

**Enterprise scenario** (mostly planned). A team runs the upload Action on every workflow and gets "known flaky, safe to rerun" PR comments and quarantine PRs with expiry dates and tracking issues. It plans from wasted-time trends. Only test names and traces leave the runner (PLAN.md, Privacy).

**Works today** (311 tests pass):
- A minimal, safe XML parser, JUnit normalising, run metadata and upload payload validation.
- Wilson intervals, flaky detection, failure signatures and clustering, and ranking with a wasted-time estimate.
- Quarantine edits for JavaScript/TypeScript, pytest and Go, with an expiry note, and the PR summary and weekly report renderers.
- One catch: `src/index.ts` exports only `VERSION`, so users import from module paths. FH-D1 covers this.

**Not yet:**
- The upload Action, ingest API, storage, detector job and PR comment, AI explainer, and quarantine PR and issue (FH-011 to FH-016). None of the M1 service exists.
- Trends, settings, dashboard and hosted-flow docs (FH-017 to FH-020).

## tooltrust (ToolTrust)

**Problem.** Agents install MCP servers and skills with broad powers (shell, files, network, credentials), and tool-poisoning attacks are real. There are one-off scanners, but no always-on public scorecard of the kind OpenSSF Scorecard or Socket.dev give packages (PLAN.md, Why). ToolTrust grades every version A–F from a published rubric, with badges, an API and a CLI for CI allowlists.

**Who uses it.** Developers deciding whether to install an MCP server or skill, maintainers who want a badge, and security teams who keep allowlists.

**Individual scenario** (today, as a library). Before installing a server, a developer runs:
- `scanTools` on its tool descriptions, which finds hidden Unicode, model-directed instructions and cross-tool references;
- `scanJsCapabilities` or `scanPyCapabilities` on its source, for shell, file writes, network and credential reads;
- `analyseSkill` on a SKILL.md, for the commands and scripts it runs, network calls and writes outside its folder.

`gradeFindings` turns the findings into a grade, and `renderBadge` draws it.

**Enterprise scenario.** A security team keeps an allowlist of approved servers. On each new version, `diffVersions` reports silent risk increases, such as a new capability, a new credential variable or riskier description text without a breaking version bump (`diff.silent-*` findings). The CI gate (`tooltrust check`, TT-020) is planned.

**Works today** (614 tests pass):
- The Unicode trickery detector, instruction-pattern rules, and capability detection for JS/TS and Python (with scope-aware Python bindings).
- The SKILL.md analyser (frontmatter, shell, scripts, file writes), the OWASP MCP Top 10 mapping for every rule, and the `v0` grader.
- Version diffs for rug pulls, the badge SVG renderer, and the npm crawler with an injected fetcher (TT-011, M1).
- None of these runs the code it reads.

**Not yet:**
- The PyPI and official MCP registry crawlers, package fetch and safe unpack, the static pipeline and scan store, and site v0 (TT-012 to TT-016).
- Dynamic sandbox runs, the LLM classifier, the JSON API and the CLI (TT-017 to TT-020). Nothing is graded publicly yet.

## harnessci (HarnessCI)

**Problem.** Teams edit SKILL.md, AGENTS.md/CLAUDE.md and MCP configs every week with no evidence of whether their agents got better or worse (PLAN.md, Why). HarnessCI runs tasks mined from the repository's own merged PRs with the base config and the PR's config, N times each. It then reports pass rate, cost, tokens and behaviour changes with confidence intervals, and fails only on a statistically significant regression.

**Who uses it.** Developers who keep a CLAUDE.md or skills, and teams with a shared skills or plugin library.

**Individual scenario** (today, as building blocks). A developer edits a skill:
- `lintSkills` flags a vague description, trigger overlap and missing files.
- `loadTasks` checks their hand-written tasks in `harness/tasks/`.
- `withWorktree` and `createClaudeCodeAdapter` run a task in a throwaway worktree with a scrubbed environment and a per-run budget.
- `renderReport` compares runs with bootstrap intervals and a two-proportion test.

Today they wire these together in their own script, since the CLI is planned.

**Enterprise scenario** (planned). A team gates PRs to its shared skills library in CI: the Action (HC-016) runs mined tasks, which a person reviewed after `minePullRequests` wrote them to `harness/candidates/`. Results are cached outside the PR checkout, and the check fails only on a significant regression.

**Works today** (361 tests pass):
- Config change detection, SKILL.md parsing and lint rules, and the task model and YAML loader.
- Diff splitting and the PR task miner (given PR numbers), and the Claude Code transcript parser, behaviour metrics, bootstrap intervals and significance test.
- The PR report renderer, cache keys and cache store, the worktree manager, and the Claude Code headless adapter.

**Not yet:**
- The `harnessci run` CLI (HC-015), and listing merged PRs and linked issues for the miner (HC-013b, which waits on forge-core FC-035).
- The GitHub Action, the Codex and OpenCode adapters, the mine and lint commands, the leaderboard and the quick-start docs (HC-016 to HC-021).
- The adapter has not been smoke-tested against a real `claude` binary.

**Security notes** (from PLAN.md and the review logs):
- The local runner is not an isolation boundary.
- A project `.claude/settings.json` under test could point the model endpoint elsewhere. This must be settled before HC-015 runs PR-controlled configs with a real key.
- The cache root must be outside the PR checkout.

## The pipeline itself (oss-autopilot)

Not a product, but a story people can check: scheduled Claude sessions build, review and merge every PR under the rules in [PIPELINE.md](../PIPELINE.md), with AI involvement disclosed on every commit. By 25 Dec 2026 the six product repos had 136 merged PRs and none closed unmerged (GitHub API). Every run is logged in [logs/](../logs/).
