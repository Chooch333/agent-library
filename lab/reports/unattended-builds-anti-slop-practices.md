---
title: "Unattended Builds Without Slop - 12 Factor Factories"
type: rd-report
brief: anti-slop-software-factory
reviewed: 2026-12-08
test_date: 2026-12-08
test_completed: 2026-12-08
status: draft
tools: [anti-slop-factory-practices]
report_url: ""
clips: []
clips_home: "Private lab outputs folder, lab-outputs/unattended-builds-anti-slop-practices/ (repo-checks.txt, the script-and-workflow inventory of 13 local repos); not in this repo"
draft: true
---
# Unattended Builds Without Slop

## Anti-slop factory practices (12 Factor Factories) · talk of late Nov 2026, checked against agent-library and 13 code repos as of 2026-12-08

**Test problem:** Check which of the talk's twelve rules the harness's build machine already follows, by reading its own skill files, and measure the one rule that can be counted for free: how many of the code repos carry the typecheck, test and lint checks that push agent output toward good before anyone looks.

**Rev history:** 0 · 2026-12-08 · First report, unattended catch-up

**Report status:** Draft

Evidence key: Tested (we ran it and measured it), Published (from the maker's own documentation), Assumed (our judgment, not yet checked).

## 01 Tech description

A practice, not a product: twelve rules from Dex Horthy (HumanLayer, now Factory) for a "software factory", where coding agents build from a queue with little human time. The core is two pressures: forward pressure starts work by itself, back pressure (agent review, tests, linters, typed checks) pushes the output toward good before a human sees it. The rest: know that unattended models let a codebase decay; plan as much as the "expected pain" of a later change calls for; show plans visually; let agents test their own work; fight slop with rule sets; allow rough work where it is meant to be rough; give agents feature flags; learn from past sessions; keep decisions next to the code; and own what ships, reviewing a share of it by stakes (Published, talk transcript via the brief). It is a late-2026 practice, said once here.

**Slop**, in his words: when "we put less effort into producing something than we ask their consumer on the other end to spend understanding it" (Published).

### How it runs

- **Where:** inside the build machine that already exists: night builds, build chats, the checker, and the repos they change (Tested, skill files read today).
- **Subscription cost:** none (Published, brief).
- **Cost to run:** $0 (Assumed).
- **How Claude controls it:** by editing skill files and adding scripts and rule files to repos, through Build Briefs (Assumed).
- **What it needs:** each code repo's own typecheck, test and lint scripts, which the build skills already say to run (Tested, `skills/build` and the coding expert read today).

## 02 Findings

The harness already follows most of the talk. Read today, it follows seven of the twelve rules fully, three in part and misses two. Forward pressure (night builds take queued briefs; the night run's first look takes shared posts) and the learning loop (corrections folded into experts every night, step-ins counted weekly, the Inspector's weekly walk) are stronger than what the talk describes. The gap is back pressure in the code itself: the coding expert's own rule says every TypeScript repo has a typecheck script, and only 2 of 10 package repos do; 2 repos have no test, typecheck or lint script at all; no repo has a rule set aimed at agent habits (type escapes, silently swallowed errors), because the harness decided against adding style checkers. That decision was about style; the talk's rule sets target agent mistakes, which is a different question. A second, deliberate difference: the build skill removed the after-build review gate, and Charles checks by using, where the talk argues for reviewing a share by stakes. Verdict: **Shelf**, unchanged; come back with one repo given the missing scripts and one agent-habit rule set as warnings.

**2 of 10** package repos have a typecheck script, against the coding expert's rule of every TypeScript repo (Tested)

**0 of 13** repos carry an agent-habit rule set (Anti Slop, Cloudflare's oxlint config or similar); 1 has an ESLint config (Tested)

**7 / 3 / 2** of the twelve rules followed / partly / missed, read from the skill files (Tested)

### Rule by rule, checked today

| Rule | Followed? | What the files show |
|---|---|---|
| 1 Forward and back pressure | Yes | Night builds pick queued Overnight briefs in order; the night's first look takes waiting shared posts (`skills/night-run` steps 2 and 6d). Back pressure: a fresh-context checker grades each feature against a rubric and three failures stop it (`skills/checker`); experts seat on each night build and their objections become revision builds (night-run step 5a). |
| 2 Know your enemy | Partly | The coding expert names slow decay as risks: clean-up never scheduled (Lens 14), each repo keeping code its own way (Lens 17) (`experts/coding/BRIEF.md`). Nothing measures code health over time. |
| 3 Plan by expected pain | Partly | Every build starts from a Design Assist brief where scope is set (`skills/build`, the design/build line). No rule sizes planning to the cost of a later change (search for it: none). |
| 4 Align visually | Yes | Briefs go to Charles as styled HTML pages (`skills/design-assist/references/brief-artifact-style.md`; the build-brief-artifact skill). |
| 5 Agents test their own work | Partly | The checker may drive a headless browser in project folders; the arcade runs a robot live check after Launch (`family-arcade` `live-check.yml`); Explore runs `check-explainer.yml`. Browser tests for the cbrain site were retired (coding expert Our way 5). |
| 6 Fight slop with rules | No | Decided: no style checker added in cloud sessions or Actions; lint only where a repo already has one (coding expert Our way 15–18). Measured: see the table below. |
| 7 Slop is a tool | Yes | One-shot games and explainers are built rough on purpose and judged by use (`skills/game-maker`, `skills/explainer-maker`). |
| 8 Feature flags for models | No | No flag library in any of the six app repos searched (Tested). For family apps this may never matter (Assumed). |
| 9 Compound | Yes | Corrections folded into experts nightly (night-run step 6b); step-ins counted weekly (`skills/step-in-scorer`); the Inspector's weekly walk turns repeated lessons into fixes (`skills/inspector`). |
| 10 Unify the forge | Yes | Plans hold the full brief text with a git home; decisions and lessons live in Project State (`skills/build`, shelving). |
| 11 Verification is yours | Yes | Rubric per domain and the checker's rubric rows (`skills/checker`; harness block b17). |
| 12 Own it; say when an agent wrote it | Yes, with one difference | Claude-made data is labelled Inferred (`references/charter.md` item 20). The after-build review gate was removed and Charles checks by use (`skills/build`, "Succeeded means done"; charter item 3), where the talk keeps a review share by stakes. |

### Repo checks, measured today

| Repo | typecheck | test | lint | Workflows that run checks |
|---|---|---|---|---|
| cbrain (services) | yes | yes | no | services-test, advisor-tests |
| cbrain-ui | no (build) | yes | yes (ESLint config) | unit-tests and smoke workflows |
| family-arcade | no | yes, plus check:games | no | live-check |
| kids-ed | no | yes | no | check-explainer |
| email-watcher | no | yes | no | test |
| personal-gmail-mcp | yes | yes | no | none |
| family-trip-app | no | no | yes | none |
| chooch-property-analyzer | no | no | yes | none |
| project-state-mcp | no | no | no | none |
| yt-relay | no | no | no | receiver-smoke |

(Tested. world-graph is Python with a unit-tests workflow and no style checker; kids-games and pm-app have no package file.)

### Inputs the workflow must supply

- Each repo's own typecheck, test and lint scripts, named the same way.
- One agreed rule set aimed at agent habits, kept in one home and copied out.

### Harness the Total Harness project needs to build

- The missing typecheck scripts (the coding expert's own rule), starting with project-state-mcp, which has broken twice with nothing to rerun.
- If adopted: one agent-habit rule set as warnings in one TypeScript repo the night builds change most.

## 03 Experiment parameters

We read the build machine's skills against the twelve rules and counted the checks each code repo carries.

**Test input:** agent-library as of 2026-12-08 (`AGENT.md`, `references/charter.md`, `skills/build`, `skills/night-run`, `skills/checker`, `skills/step-in-scorer`, `skills/inspector`, `skills/game-maker`, `experts/coding/BRIEF.md`); local copies of 13 code repos.

**The test:** for each rule, find the file that follows or departs from it; for each repo, list its package scripts, check workflows and lint config, and search the app repos for a feature-flag library and an agent-habit rule set.

**Capabilities tested:** rules 1–12 against the skill files; rule 6 and rule 8 against the repos.

**Not tested:** whether an agent-habit rule set finds real problems in our code (not run, because adding a rule set to a repo is a build, not a lab test); code health over time (no history measure exists to read); whether the local repo copies match their latest remote state (Assumed close).

**Output:** `repo-checks.txt`, the inventory.

**Settings:** a match is a script name containing typecheck, test or lint; a lint config is an ESLint, Oxlint, Biome or Ruff file at the repo root.

**Machines:** the chat workspace (Ubuntu, Node).

**What we measured:** count of repos with each check; count of rules followed, partly followed and missed.

**Side checks:** the speaker's essay and the Anti Slop rules' README read at the source today.

**Saved test files:** lab-outputs/unattended-builds-anti-slop-practices/repo-checks.txt (private, not in this repo).

## 04 Results by test environment

### The harness as it is (skill files and 13 repos)

agent-library 2026-12-08 · 13 local repos · **Verdict: Shelf**

- **Time:** about 10 minutes of reading and one inventory script (Tested)
- **Cost:** $0
- **Quality:** 7 of 12 rules followed, 3 partly, 2 missed (Tested). The learning loop is stronger than the talk's; code-level back pressure is thinner than the coding expert's own rule asks.
- **Verdict:** Shelf
- **Verdict note:** Nothing here needs a new tool. Come back when one TypeScript repo gets the missing typecheck script and one agent-habit rule set as warnings, and a month of night builds shows what it catches.

## 05 Use cases

### Now

- Use the rule-by-rule table as a checklist when the build skills next change (Assumed).
- Add typecheck scripts where the coding expert's rule already says they belong (Tested, gap measured).

### Later

- A code-health number tracked over time for the repos the night builds change most (Assumed).
- A review share by stakes: Charles sees a sample of night-build diffs that touch shared code, if decay shows (Assumed).

### Cannot

- Buy verification: it stays ours to define (Published).
- Use Slop Code Bench on our repos: it benchmarks models, not one codebase (Published / Assumed).

## 06 Requirements check (family-arcade speed run)

| Requirement | Answer | Path |
|---|---|---|
| One-shot game, Launch | **Yes, already** | The robot live check and `check-game` are the back pressure before Launch (Tested, files read). |
| Kids' feedback rounds | **Not this tool's job** | Feedback is by use. |
| Phones, saves | **Not this tool's job** | |

arch-renders and game-dev: not this tool's job.

## 07 Risks and cover

- **Rules that block too much slow the night builds.** Cover: warnings first, one repo (Assumed).
- **A copied rule set goes stale.** Cover: one home, synced out (Published, Cogley's setup via the brief).
- **The talk sells Factory's platform.** Cover: take the rules, not the product (Assumed).

## 08 If adopted

- **What gets built:** typecheck scripts in the TypeScript repos missing them; one agent-habit rule set as warnings in one repo; the rule table kept beside the build skills.
- **Dollars:** $0.
- **Your hours:** none (Assumed).
- **Proof of done:** every TypeScript repo runs typecheck and tests; one month of night builds with the rule set's findings fixed rather than switched off.

------------------------------------------------------------------------

## 09 Sources

- Discovery Brief: Unattended Builds Without Slop - 12 Factor Factories (anti-slop-software-factory), 2026-12-08.
- Talk: "12 Rules for a Software Factory That Doesn't Ship Slop — Dex Horthy, Factory", https://www.youtube.com/watch?v=-NFMsM2y0Vk (transcript).
- [Why Software Factories Fail](https://github.com/humanlayer/advanced-context-engineering-for-coding-agents/blob/main/wsff.md), Dex Horthy.
- [Anti Slop rules README](https://raw.githubusercontent.com/dmmulroy/anti-slop/main/README.md), MIT, read today.
- agent-library files named in section 03; local repo copies listed in section 04.
