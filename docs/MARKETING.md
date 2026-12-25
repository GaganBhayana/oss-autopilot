# Marketing plan

A plan to earn real users, and the GitHub stars that follow, for the six repos. Everything here is a **draft for the owner**. No autopilot session posts, sends, submits or messages anything. The owner reads, edits and publishes.

The facts were checked on 25 Dec 2026. What each product can and cannot do today is in [USE_CASES.md](USE_CASES.md). Re-check every number in a draft post before publishing it.

## Ground rules

- **Launch only what someone can use.** A product is announced only when a stranger can install it from the README and get a result on their own repository. Dates below are the earliest dates; the gate decides. If a gate slips, the launch slips with it.
- **Earn attention honestly.** No bought, traded or "star-for-star" stars. No fake or sock-puppet accounts, no fake reviews or testimonials, and no asking people to upvote a post (Hacker News treats that as a voting ring). No bulk unsolicited DMs or emails: reach out one to one, only to people with a clear reason to care, and accept a no.
- **Say what is true today.** Label planned features as planned. Quote numbers only from commands that print them, and say how they were measured (for example PRoof's eval runs on 40 synthetic PRs, not real ones).
- **Disclose the AI.** Every commit says `Co-Authored-By: Claude`. Say in every post that the code is built by a supervised autonomous Claude pipeline. People will ask, and the honest answer is part of the story.
- **Employer policy first.** Before any public post, the owner checks their employer's side-project, outside-activity and IP rules (see the owner checklist).

## Where we stand (25 Dec 2026)

| Signal | Value |
| --- | --- |
| Stars, forks, watchers | 0 on all seven repos (GitHub API) |
| Topics, homepage | none set on any repo |
| Releases | forge-core v0.1.0 and proof v0.0.0. Five more (forge-core v0.2.0 and v0.3.0; flakehound, tooltrust and harnessci v0.0.0) wait on the owner |
| Packages | none on npm. The products are `"private": true` |
| Installable products | none. forge-core can be used as a library from Git |
| Repo descriptions | set on all six products. forge-core's has a typo ("GitHb App kit") |
| Build history | 136 merged PRs across the six product repos, each reviewed and logged |
| Tests | 3,711 across the six repos, none failing (forge-core skips 3) |

So, for now, the only thing ready to talk about is **how the work is built**. The products come later, one at a time.

## Audience and positioning

### forge-core
- **Audience:** TypeScript developers who build GitHub Apps, CI bots or AI review tools.
- **Positioning:** "The safe defaults a GitHub App needs, and nothing else: zero runtime dependencies." That covers verified webhooks, installation tokens, check runs, a locked-down Docker runner, budgeted model calls with an injection guard, and SARIF output.
- **Why it's different:** no runtime dependencies (PLAN.md, Goals), so the supply chain stays small, which matters for security tools. Every network boundary also has an in-memory fake for offline tests.
- **Don't claim:** that it's a general GitHub SDK (a non-goal), production use, or npm availability.

### proof (PRoof)
- **Audience:** maintainers of busy open-source repos, and team leads reviewing agent-written PRs.
- **Positioning:** "Don't guess whether a PR is slop. Check." One evidence card per PR, with a priority from a published score. It never auto-closes by default and never scores "AI-written".
- **Why it's different:** it is evidence-based and transparent, and fairness to newcomers is measured (first-time false positives are part of the launch bar). It honours CONTRIBUTING exemptions such as "typo fixes need no issue".
- **Don't claim:** that it detects AI-written code, real-world accuracy (the eval is synthetic until real PRs are added), or reproduction and AI summaries before PR-018 and PR-019 ship.

### bumpfix (BumpFix)
- **Audience:** developers with red Renovate or Dependabot PRs, and platform teams with dependency debt.
- **Positioning:** "Renovate opens the PR. BumpFix makes it green." Known recipes first, then codemods, then a budgeted agent, all checked by your own CI and anti-cheat rules.
- **Why it's different:** the anti-cheat verifier refuses "fixes" that delete or skip tests or add `any`. It also builds a public recipe library from fixes that worked.
- **Don't claim:** any fixing at all before M1, or Python recipes before M2.

### flakehound (FlakeHound)
- **Audience:** teams on GitHub Actions who are tired of rerunning red builds.
- **Positioning:** "Find it, explain it, fix it or quarantine it." It is free and works across languages: Jest, Vitest, pytest, Go, JUnit/Surefire and RSpec JUnit output.
- **Why it's different:** statistics first (Wilson intervals, no model needed), with AI explanations optional and always showing confidence. The paid alternatives named in PLAN.md are closed source.
- **Don't claim:** the hosted service, PR comments or AI explanations before M1 and M2.

### tooltrust (ToolTrust)
- **Audience:** developers installing MCP servers and skills, maintainers who want a badge, and security teams keeping allowlists.
- **Positioning:** "Check the grade before you give an agent your keys." A public A–F grade per version from an open, versioned rubric, mapped to the OWASP MCP Top 10, with rug-pull diffs between versions.
- **Why it's different:** always-on and public, with reproducible scan records, rather than a one-off scanner.
- **Don't claim:** any public grades before launch. Publish nothing critical about someone's package without the 7-day private notice in PLAN.md.

### harnessci (HarnessCI)
- **Audience:** developers and teams who maintain CLAUDE.md, AGENTS.md, skills and MCP configs.
- **Positioning:** "You test your code. Now test your agent setup." Tasks are mined from your own merged PRs, and the check fails only on a statistically significant regression.
- **Why it's different:** it works across harnesses (Claude Code first) and never claims a win from one run.
- **Don't claim:** any harness but Claude Code before HC-017 and HC-018, or that the local runner isolates the agent (it does not).

### oss-autopilot
- **Audience:** developers curious about agentic coding in practice.
- **Positioning:** "An autonomous build, review and merge pipeline that has shipped 136 reviewed PRs, with every run logged." It is the honest build-in-public story behind the products.

## Repo presentation

The owner does this, since autopilot sessions don't change repo settings.

**README structure** for each product, once it is usable:
1. The tagline, then one sentence on what it does.
2. A 20–30 second GIF, or one screenshot of the result (the evidence card, the green upgrade PR, the flaky report, the grade page, the PR report).
3. A quick start of three steps or fewer that works on a fresh repository (the D1 docs tasks write these).
4. "What works today" and "Planned" lists that match [USE_CASES.md](USE_CASES.md).
5. Measured results with the command that produced them.
6. "How this is built": the autopilot, with AI disclosed.
7. The license.

Until a product is usable, keep the "pre-alpha" banner at the top.

**Descriptions.** Fix forge-core's typo: "Shared engine for trustworthy AI-era dev tools: GitHub App kit, sandbox runner, LLM layer, evidence core."

**Topics** to set (up to 20 are allowed; these are suggestions):

| Repo | Topics |
| --- | --- |
| forge-core | `github-app`, `webhooks`, `sandbox`, `llm`, `sarif`, `zero-dependency`, `typescript`, `nodejs` |
| proof | `github-app`, `pull-requests`, `code-review`, `triage`, `maintainers`, `open-source`, `ai-slop`, `typescript` |
| bumpfix | `dependency-management`, `renovate`, `dependabot`, `upgrades`, `codemods`, `ci`, `typescript` |
| flakehound | `flaky-tests`, `junit`, `github-actions`, `ci`, `testing`, `test-quarantine`, `typescript` |
| tooltrust | `mcp`, `model-context-protocol`, `security`, `supply-chain-security`, `agent-skills`, `owasp`, `typescript` |
| harnessci | `ai-agents`, `claude-code`, `evals`, `agents-md`, `skills`, `ci`, `github-actions`, `typescript` |
| oss-autopilot | `autonomous-agents`, `claude-code`, `build-in-public`, `ai-coding` |

**Social preview** (Settings → Social preview, 1280×640 px): the product name, tagline and one real result on a plain background. Use the same layout for all six so they read as a family. Make it from a real screenshot, not a mock-up of features that don't exist.

**Homepage field.** Point it at the docs site or demo repo once one exists. Until then, leave it empty.

### Demo GIF scripts

Record each one only once its steps work. Use a terminal recorder (such as asciinema or VHS) or a screen recorder, at 1280 px wide or less, under 30 s, with no sound.

- **proof:**
  1. Open a demo repo with three PRs: a newcomer's typo fix with no issue, a PR that deletes a failing test, and a fix that closes an issue and adds a test.
  2. Show each PR's evidence card and its priority label appearing: `review-now`, low, `review-now`.
  3. Expand one card's details to show the quoted evidence.
  4. End on `.proof.yml`, three lines long.
  Before the App exists, a terminal GIF of `npm run eval` ending on "Launch bar: **pass**" is honest. Caption it "synthetic eval set".
- **bumpfix:** a red `@types/react` 18 → 19 Renovate PR, then the BumpFix commit with its summary (what broke, which recipe fixed it, checks passed), then the PR turning green. Only after M1.
- **flakehound:** a PR with a red test, then the "known flaky, safe to rerun" comment, then the quarantine PR with its expiry date and tracking issue. Only after M1 and M2.
- **tooltrust:** a package page showing the grade, the findings linked to the exact text and a version diff flagging a silent new capability, then the badge in a README, then `tooltrust check <pkg> --min-grade B` failing in CI. Only after M2.
- **harnessci:** a PR that edits a skill, then the HarnessCI PR comment with its pass-rate table, intervals and verdict. Only after the Action exists.
- **oss-autopilot:** a scroll through one day's log rows, then a PR with its review comments and `review:` commit, then the merge. Usable now.

## Channels

| Channel | Use it for | Rules to respect | When |
| --- | --- | --- | --- |
| **Show HN** (news.ycombinator.com) | One launch per product, once it can be tried | Something people can try now, with no sign-up wall. Post as the maker, be in the comments for the first hours, and never ask for upvotes. Re-read the Show HN guidelines before posting | Product launch days only |
| **Reddit** | r/opensource and r/github (proof); r/devops (bumpfix, flakehound); r/node, r/typescript, r/javascript (forge-core, proof, bumpfix); r/Python (flakehound's pytest support, bumpfix's Python support once it ships); r/ClaudeAI and MCP-focused subs (tooltrust, harnessci) | Read each subreddit's self-promotion rules first. Many allow it only from accounts that also take part in other threads. Post once per sub, as a discussion, and answer questions | A day or two after HN, spread out |
| **dev.to** (and a personal blog if there is one) | Long-form technical write-ups: how a design works, what the measurements show | Use the canonical URL if the post is also elsewhere. Disclose AI use. Use tags such as `opensource`, `github`, `typescript`, `testing` and `security` | One article per launch, plus build-in-public pieces |
| **LinkedIn** | The owner's professional network, especially for the enterprise angle of each tool | Personal voice, no engagement bait, the link in the post. Clear the employer policy first | Launch day, and monthly progress notes |
| **X / Twitter** | Short threads with the GIF | One thread per launch, then reply to replies. No mass tagging | Launch day |
| **Awesome lists** | Durable discovery. Candidates to check: lists on GitHub Actions, Claude Code, MCP servers and MCP security, flaky tests and testing, Node.js | Submit only where the list's own rules fit the tool and its maturity bar is met (some want stars or age). One PR per list, following its format | 2–4 weeks after a launch, once the tool is stable |
| **GitHub Marketplace** | Actions (bumpfix, flakehound, harnessci, proof's Action) and the proof App | For Actions, GitHub's rules have required the `action.yml` at the repo root and one action per repo, and at the last check no workflow files in the repo. Check the current rules. If they still hold, publish each Action from a small separate repo (for example `proof-action`). List the App only after it has run on real repos | After the launch gate, once it has run stably for two weeks |
| **Maintainer communities** | proof: forums and chats where maintainers already discuss AI-generated PRs | Join and take part before posting. Ask moderators where tools may be shared | Around the proof launch |
| **Conference CFPs and meetups** | Talks on evidence-based PR triage, flaky-test statistics and MCP supply-chain risk | Submit real data and lessons, not a sales pitch | Harden phase (Sep–Nov 2027) |

## Draft posts

Placeholders are in `<angle brackets>`. Replace every number with a fresh measurement on the day.

### 1. Build in public: the autopilot (LinkedIn or dev.to; usable now)

> **I let a supervised Claude pipeline build my open-source tools for a month. Here's what 136 reviewed PRs look like.**
>
> Since 23 Nov I've been building six open-source developer tools (PR triage, dependency-upgrade fixes, flaky tests, MCP server trust grades and CI for agent configs, plus a shared engine) with an autonomous pipeline. Each day one scheduled Claude session picks tasks from each repo's backlog and opens PRs. A second session reviews them, pushes fixes and merges when CI is green. A weekly session refills the backlogs and writes a log.
>
> What it has produced so far: <136> merged PRs, <3,711> tests and a public log of every run. What it can't do yet: publish releases (the owner does that), or tell you whether the products are any good. That's what launches are for, starting with PRoof in <February>.
>
> Everything is disclosed: every commit is co-authored by Claude, and the rules it follows are in PIPELINE.md.
>
> Repo: https://github.com/GaganBhayana/oss-autopilot
>
> What I'd like to hear from you: <one specific question, e.g. "what would you need to see before trusting an AI-reviewed merge?">

### 2. forge-core technical post (dev.to; after the v0.3.0 tag exists)

> **A GitHub App kit with zero runtime dependencies**
>
> I needed the same pieces in five tools: verified webhooks, installation tokens, check runs, a sandbox for untrusted code and model calls under a hard budget. So I built them once, using only the Node 22 standard library.
>
> - Webhooks: HMAC check over the raw bytes, typed events, delivery dedup, and a `node:http` handler that answers 202 before your handler runs.
> - Sandbox: `docker run` with no network, a read-only root, all capabilities dropped, a non-root user and an image pinned by digest. Env values never appear in arguments.
> - Models: Anthropic and OpenAI-compatible adapters, JSON answers validated with a schema, a cache, and a budget ledger that refuses a call before it is sent.
>
> Install: `npm install github:GaganBhayana/forge-core#v0.3.0` (not on npm yet). The README examples are files that a test runs. <link>
>
> Built with a supervised Claude pipeline; every commit says so.

### 3. PRoof launch (when the gate passes)

**Show HN title:** `Show HN: PRoof – evidence cards for pull requests instead of guessing at "AI slop"`

**Show HN text:**

> Hi HN, I maintain <context>. Like many maintainers, I get PRs where I can't tell at a glance whether they're careful work or low-effort generated changes. Existing bots guess from surface signals and some auto-close, which also turns away real first-time contributors.
>
> PRoof is a GitHub App (and an Action) that gathers evidence instead and posts one card per PR:
> - does it close the linked issue, and does the diff match what the issue asks;
> - did tests change, or were tests deleted, skipped or weakened;
> - does it follow your CONTRIBUTING rules, including exemptions like "typo fixes need no issue";
> - is CI green.
>
> Then it gives a priority (`review-now`, `needs-info`, `low-evidence`) from a published score that you can override in `.proof.yml`. It never closes PRs unless you turn that on and confirm it, and it never scores a PR for being AI-assisted.
>
> On our labelled eval set (<40> synthetic PRs, <24> from first-time contributors) it ranks <0> newcomers below their label, and <19 of 20> `review-now` picks are right. It's weaker at spotting the worst PRs (<2 of 12> get `low-evidence`; most get `needs-info`). The eval is in the repo, so you can run it: `npm run eval`.
>
> Install: <link>. Demo repo: <link>. It's built in public by a supervised Claude pipeline, and every commit says so.
>
> I'd especially like feedback from maintainers on what evidence you look at first.

**r/opensource:** title "I built a PR triage bot that shows evidence instead of auto-closing 'AI slop' PRs: looking for maintainer feedback". The body is the four bullets above, the eval numbers with "synthetic" said plainly, and the install link.

**X thread (4 posts):**
1. "Maintainers: PRoof posts one evidence card per PR (linked issue, scope, tests, your CONTRIBUTING rules, CI) and a priority. No auto-close, and no 'is this AI?' score. <GIF>"
2. "Fair to newcomers by design: a typo fix with no issue still gets review-now. On our synthetic eval, 0 of 24 first-timers are ranked below their label."
3. "Every point in the score is documented and can be overridden in .proof.yml. <link to scoring model>"
4. "Free and open source (Apache-2.0), built in public with a supervised AI pipeline. Install: <link>"

**LinkedIn:** the enterprise angle. "Agent-written PRs are arriving faster than review capacity. PRoof sorts them by evidence: tests, scope, rules and CI. Each card shows why, and nothing is closed automatically." Then the install link and one question.

### 4. BumpFix launch (when the gate passes)

**Show HN:** `Show HN: BumpFix – makes failing Renovate/Dependabot upgrade PRs pass`

> Major upgrades fail CI and sit open. BumpFix reads the failing log, finds the changelog section between the two versions, applies a known recipe or codemod, and only then lets a budgeted agent try. It works only inside the files the errors name. A fix counts only when your own checks pass, and it is refused if it deletes or skips tests, adds `any` or grows past a diff budget. It never merges. <N> real upgrade PRs fixed so far: <links to case studies>. Recipes: <link>.

### 5. FlakeHound launch (when the gate passes)

**Show HN:** `Show HN: FlakeHound – open-source flaky-test detection for GitHub Actions`

> Upload JUnit XML from any of <Jest, Vitest, pytest, Go, Surefire, RSpec>. FlakeHound flags tests that both pass and fail on the same commit, or flip more than chance allows (Wilson intervals, a minimum sample), groups failures by signature and opens a quarantine PR with an expiry date and a tracking issue. AI explanations are optional and show their confidence. Running on <10> repos: <what we found, measured>.

### 6. ToolTrust launch (when the gate passes, after disclosure notices)

**Show HN:** `Show HN: ToolTrust – public A–F grades for MCP servers and agent skills`

> <N> packages graded so far from npm, PyPI and the MCP registry, against an open rubric (v<x>) mapped to the OWASP MCP Top 10. Each finding links to the exact text: hidden Unicode in tool descriptions, instructions aimed at the model, shell and credential access, and silent new capabilities between versions. Maintainers got <7> days' private notice before any critical finding went public. CLI for CI allowlists: `tooltrust check <pkg> --min-grade B`.

### 7. HarnessCI launch (when the gate passes)

**Show HN:** `Show HN: HarnessCI – CI for CLAUDE.md, skills and MCP configs`

> Change a skill or AGENTS.md and HarnessCI runs tasks mined from your own merged PRs with the old and new config, <N> times each. It reports pass rate, cost and tool use with confidence intervals, and fails the check only on a significant regression. Claude Code first; <Codex and OpenCode> adapters. Leaderboard: <link>.

### 8. Awesome-list PR (template)

> Add <Product>: <one line from the README, no superlatives>.
>
> <Product> is <free/open source, Apache-2.0>, has been used on <N> repositories since <date> and has docs at <link>. I'm its author. I've read the contribution guidelines, and this entry follows the list's format and order.

## Calendar

All dates are the earliest; the gate must pass first. Post Tuesday to Thursday, in the morning US Eastern time for HN and Reddit (evening in India).

| Date (earliest) | Product | What | Gate that must pass first |
| --- | --- | --- | --- |
| 28 Dec 2026 – 3 Jan 2027 | all | Owner checklist items 1–5: employer policy, the five pending releases, descriptions, topics, social previews. **No posts** | none |
| Tue 5 Jan 2027 | oss-autopilot | Draft 1 on LinkedIn and dev.to, then a short X post | Employer policy cleared. The numbers re-measured |
| Tue 12 Jan 2027 | forge-core | Draft 2 on dev.to. No Show HN for the engine alone | Tags v0.2.0 and v0.3.0 published, so the install line works |
| 19–29 Jan 2027 | proof | Private beta: the owner's repos plus up to two maintainers who said yes in a one-to-one conversation | PR-015 (App entry) merged. App registered and hosted. Privacy note written |
| Tue 2 Feb 2027 | proof | **Launch:** Show HN, X thread and LinkedIn the same day, r/opensource on Wed 3 Feb, dev.to write-up within the week | ROADMAP gate (App live on 3 real repos for at least a week), quick start works on a fresh repo, demo repo, eval in the README |
| from 16 Feb 2027 | proof | Awesome lists. Marketplace listing for the App and Action | Two weeks stable after launch |
| Tue 13 Apr 2027 | bumpfix | **Launch:** Show HN, r/devops and r/node, dev.to case studies | 20 real upgrade PRs fixed, recipe site live, Action usable (ROADMAP) |
| Tue 25 May 2027 | flakehound | **Launch:** Show HN, r/devops, r/Python, dev.to | Running on 10 repos, Action and quick start work (ROADMAP) |
| Tue 20 Jul 2027 | tooltrust | **Launch:** Show HN, MCP communities, dev.to on the rubric | 2,000 packages graded publicly (ROADMAP), site and API live, 7-day notices done |
| Tue 21 Sep 2027 | harnessci | **Launch:** Show HN, r/ClaudeAI, dev.to | Action published, leaderboard v1 (ROADMAP) |
| Oct – Nov 2027 | all | v1.0 posts, conference CFPs, a recap of the year with measured results | All five at v1.0 (ROADMAP Harden phase) |
| Monthly | all | One build-in-public note: what shipped, what was measured, what broke | Something real shipped that month |

At most one Show HN per product per major release. Keep launches at least six weeks apart, which the dates above already do.

## Measures of success

Stars are a lagging signal. Track the leading ones too, and record them weekly in the weekly log.

| Measure | How to read it | First goal (a target, not a forecast) |
| --- | --- | --- |
| Stars, forks, watchers | `gh api repos/GaganBhayana/<repo>` (`stargazers_count`, `forks_count`, `subscribers_count`) | proof: 100 stars within 30 days of launch; each later product: 50 |
| Visitors and referrers | Insights → Traffic (the owner; GitHub keeps 14 days, so note it weekly) | Know which channel sent people |
| Real installs and use | App installations (App settings); Action users ("Used by" and code search for `uses: GaganBhayana/...`); npm downloads after publishing | proof: 10 installs outside the owner's repos within 30 days |
| Retained use | Installs still active after 30 days; repos where cards are still posted | Half of the first 10 |
| Outside contributions | Issues and PRs from people other than the owner and the autopilot | 1 outside issue in the first month; 1 outside PR in the first quarter |
| Quality in the wild | proof: real PRs added to the eval and the launch-bar numbers on them; bumpfix: fixes accepted vs reverted; flakehound: quarantines confirmed flaky; tooltrust: disputed grades | Publish these with the method |
| Launch posts | HN points and comments; Reddit comments; dev.to reads | Read the comments for product feedback, not the score |

A good launch is one where strangers install the tool and come back, not one with a big spike.

## Owner checklist

1. **Employer policy.** Read your employer's rules on side projects, outside activities, open-source contributions and IP assignment. If needed, get written approval before posting, and before naming the employer anywhere. Also check whether public commits during work hours matter.
2. **Publish the pending releases** with your own `gh` login (the commands are in [logs/weekly/2026-W52.md](../logs/weekly/2026-W52.md)): forge-core v0.2.0 and v0.3.0, and flakehound, tooltrust and harnessci v0.0.0. forge-core v0.2.0 also unblocks proof PR-013b and PR-015 and bumpfix BF-012.
3. **Repo About boxes:** fix forge-core's "GitHb" typo, add the topics above, and set a homepage once docs exist.
4. **Social previews** for all seven repos (1280×640).
5. **Pin repos** on your GitHub profile (proof first), and add a profile README that links to oss-autopilot.
6. **npm:** create the account or organisation with 2FA and check that the names are free. Short names such as `proof` may be taken, so a scope such as `@<scope>/proof` may be needed. Set up trusted publishing when FC-042 lands, and publish forge-core first.
7. **Deploy proof:** register the public GitHub App with the least permissions its calls need, host the webhook server, store the private key and webhook secret in a secret manager (never in a repo), and publish the privacy note PLAN.md requires (metadata and card text only).
8. **Demo repo** for proof, with the three example PRs from the GIF script.
9. **Marketplace:** check the current rules for Actions and Apps before packaging. Separate action repos may be needed.
10. **Post the drafts yourself**, on the calendar dates and only after their gates. Stay in the comments for the first few hours, answer criticism plainly and log the feedback as issues.
11. **ToolTrust disclosure:** before launch, send the 7-day private notices for any critical findings.
12. **Measure weekly** and add the numbers to the weekly log.
