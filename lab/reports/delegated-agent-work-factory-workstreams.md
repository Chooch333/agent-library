---
title: "Delegated Agent Work - Factory Workstreams"
type: rd-report
brief: factory-workstreams
reviewed: 2026-12-08
test_date: 2026-12-08
test_completed: 2026-12-08
status: draft
tools: [factory-workstreams]
report_url: ""
clips: []
clips_home: "Harness check table in the project files folder, lab-outputs/delegated-agent-work-factory-workstreams/harness_check.md; not in this repo"
draft: true
---
# Delegated Agent Work

## Factory Workstreams · late-2026 release

**Test problem:** Study which of Workstreams' ideas (an orchestrator that only delegates, parallel workers, a shared folder, automations, PR review at volume) the harness's own build skills already follow, and which they miss.

**Test date:** 2026-12-08

**Test completion date:** 2026-12-08

**Rev history:**

0.  **2026-12-08** First report, unattended catch-up

**Report status:** Draft

Evidence key: Tested (we ran it and measured it), Published (from the maker's own documentation), Assumed (our judgment, not yet checked).

## 01 Tech description

Workstreams is Factory's new product for long agent work: you chat with an orchestrator that never does the work itself and only delegates to agents, each usually on its own machine, all sharing one folder of plans, notes and learned preferences; automations start work on a schedule or an event, and the output is pull requests reviewed with walkthroughs (Published). It is new/unproven outside Factory's own use and early customers (Assumed).

### How it runs

- **Where:** Factory's cloud sandboxes, your own machines, or both (Published).
- **Subscription cost:** a Free plan with your own model access; Pro, Plus and Max on Factory's model access; figures not on the docs page read today (Published).
- **How Claude controls it:** a command-line agent (Droid) and an app; not tried here (Published).
- **Needs:** a Factory account (Published).

## 02 Findings

Factory itself was not run, because it needs an account. A read of agent-library against the talk's ideas found that the harness already follows four of them: a build lead that manages and never edits, a shared project folder as the record, a trap file quoted to workers, and corrections applied to the skill at once (Tested, read today). It partly follows two: waits wake on time only, once a night, with outside events "not set up"; and operator chats answer on demand rather than one standing chat over running work (Tested). It misses five: parallel fan-out (night builds run "one at a time"), a model cascade (workers are pinned to the top model), corrections turned into lint rules, PR walkthroughs, and a cap on open PRs with auto-merge (Tested). Verdict: **Shelf**; the product duplicates what the harness has, and the missing pieces can be borrowed without it.

**4** ideas the harness follows (Tested)

**2** followed in part (Tested)

**5** missed (Tested)

### Inputs the workflow must supply

- A goal and guard rails, not step-by-step prompts; the talk finds less prescription gives better long runs (Published).
- Someone to approve automations and merges.

### Harness the Total Harness project needs to build

- Worth borrowing without Factory: a cap on open PRs per build, and a cheaper worker model for simple tasks (Assumed).

## 03 Experiment parameters

We listed the talk's ideas and checked each against agent-library's skills, `AGENT.md` and `references/`, naming the file that follows or misses it.

**Test input:** agent-library as of 2026-12-08, read only.

**The test:** for each idea, find the skill or rule that covers it; mark follows, partial or misses with a file reference.

**Capabilities tested:** none of Factory's own; the check is of the harness.

**Capabilities not tested:** Factory Workstreams itself, its orchestrator, sandboxes, automations and PR walkthroughs, because they need an account and a plan. Parallel fan-out on the harness (would need a build change).

**Output:** one table.

**Settings:** none.

**Machines and versions:** cloud workspace; agent-library skills at their versions today (orchestrate-build 1.12.1).

**What we measured:** ideas followed, partly followed and missed.

**Side checks:** Factory's docs on plans and automations: schedules (UTC cron), Slack, GitHub events and webhooks; up to 10 automations per managed computer; runs pause after 5 failures in a row (Published).

**Saved test files:** project files folder, `lab-outputs/delegated-agent-work-factory-workstreams/harness_check.md`.

## 04 Results by test environment

### Harness check against agent-library (no Factory account)

Desk read of files · **Verdict: Shelf**

- **Time:** under an hour of reading (Assumed)
- **Cost:** $0 (Tested)
- **Quality:**
  - Follows: lead manages, never performs (`skills/orchestrate-build/SKILL.md`); shared project folder with a separate checker (`skills/project-folder`); trap file quoted to workers (`references/gotchas.md`); corrections applied at their source the same turn (`AGENT.md`).
  - Partial: wake lines on time only, checked once a night, outside events not set up (`skills/wake/SKILL.md`); operator chats on demand (`skills/operator-run`).
  - Misses: briefs built one at a time (`skills/night-run/SKILL.md`); workers on `model: opus` (`skills/execute-build-task/SKILL.md`); no lint loop (lint appears only in `skills/pr-reviewer`); no PR walkthroughs (`skills/checker` reviews screenshots and renders); merge after approval with no open-PR cap or auto-merge (`skills/land-and-deploy`).

  (Tested)
- **Verdict note:** the harness has Workstreams' shape already; what it lacks is scale (parallel workers, event triggers), not structure.

## 05 Use cases

### Now

- A cap on open PRs in the build skills, as the demo used, before parallel builds arrive (Assumed).

### Later

- Factory for one large migration-sized job, if night builds can't fan out (Assumed).
- Event-started work once the first outside event source exists, the step `skills/wake` already names (Tested, read).

### Cannot

- Try Workstreams without an account (Published).
- Run Claude Code's own skills inside it unchanged; it is Factory's harness (Assumed).

## 06 Requirements check

| Speed run | Answer | Path |
|---|---|---|
| family-arcade | **Can do; adds nothing yet** | Any coding agent can build it; the harness already does (Assumed). |
| game-dev | **Can do; adds nothing yet** | Same (Assumed). |
| arch-renders | **Not this tool's job** | Renders, not code (Assumed). |

## 07 Risks and cover

- **Second harness to keep up.** Cover: borrow ideas, not the product (Assumed).
- **More PRs than one person reviews.** Cover: open-PR cap and walkthroughs (Published).
- **Model bills on managed plans.** Cover: Charles's yes to a figure first (Assumed).

## 08 If adopted

- **What gets built:** one workstream on a trial for one large job, side by side with a night build of the same job.
- **Dollars:** unknown until a plan is chosen.
- **Your hours:** sign-up and PR review (Assumed).
- **Proof of done:** the job done faster or with less review time than the night build.

## 09 Sources

- Discovery Brief: Hand Over a Goal, Not a Prompt - Factory Workstreams (factory-workstreams), 2026-12-08.
- Talk transcript: Ross Cefalu and Dex Horthy (Factory), https://www.youtube.com/watch?v=OU0iA4Xo3Xw
- https://docs.factory.ai (pricing and automations, read 2026-12-08)
- agent-library skills and references named above (read 2026-12-08)
- Related: anti-slop-factory-practices shelf row and the unattended-builds-anti-slop-practices report (same day).
- Test files: project files folder, `lab-outputs/delegated-agent-work-factory-workstreams/`.
