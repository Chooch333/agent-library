---
title: "Self-Tuning Tool Use - Adaptive MCP"
type: rd-report
brief: adaptive-tool-metadata
reviewed: 2026-12-08
test_date: 2026-12-08
test_completed: 2026-12-08
status: draft
tools: [adaptive-mcp]
report_url: ""
clips: []
clips_home: "Private lab outputs folder, lab-outputs/self-tuning-tool-use-adaptive-mcp/ (derive.py, our own version of the metadata loop, and metadata.json, its output over 407 workflow runs); not in this repo"
draft: true
---
# Self-Tuning Tool Use

## Adaptive MCP (learned tool metadata) · repo main as of 2026-12-08, pre-1.0 · idea tested with our own script

**Test problem:** Check whether the talk's loop (record every tool run, derive failure rate and time, flag flaky tools) says anything useful when fed the harness's own run history, and read which parts of the loop the harness already has.

**Rev history:** 0 · 2026-12-08 · First report, unattended catch-up

**Report status:** Draft

Evidence key: Tested (we ran it and measured it), Published (from the maker's own documentation), Assumed (our judgment, not yet checked).

## 01 Tech description

Kemal Elmizan's idea: an agent's tools stay simple, and a layer around them learns. Every tool call is recorded (which model, success, time, cost, whether a person overrode it); an evaluator scores real outcomes, not only technical success; repeating patterns are kept as memory; and the layer recommends a model, a retry policy, a temperature or a stop for approval. Approval can sit at the level people think in, the goal or the plan, rather than each call (Published, talk transcript via the brief). **Adaptive MCP** is his MIT-licensed TypeScript implementation: `@adaptivemcp/*` packages that keep events in a local SQLite store and serve a derived `tools-metadata.yaml` to MCP clients; a tool failing 10% of the time or more is flagged flaky and given a retry policy (Published, project site and repo page, read today). It is pre-1.0 with 6 stars and 180 commits, said once here.

### How it runs

- **Where:** locally, as Node libraries beside an MCP client or server (Published).
- **Subscription cost:** none; MIT (Published).
- **Cost to run:** $0 (Published / Assumed).
- **How Claude controls it:** code; built from source with Node 22+ and pnpm 11+ (Published). Not installed here: a young package with few users is read, not run, under the lab's rules; the idea was rebuilt in a 36-line script of our own (Tested).
- **What it needs:** a stream of tool-run events and, to be useful, an evaluator that knows which outcomes are good (Published / Tested).

## 02 Findings

The idea runs on the harness's own history, and shows its own weak spot. Our script folded 407 GitHub Actions runs from six repos (the latest 100 per repo; 40 workflows, 55 failures) into the talk's metadata in under a tenth of a second. Nine workflows crossed the 10% "flaky" line. Three of the nine are unit-test runs, where a failure usually means the test caught something, so "flaky" is the wrong lesson; one is the arcade's robot check after Launch; five are the 3D-asset jobs that call outside model services (failure rates 12–60%), which is the one cluster where a retry policy is plausibly right. So raw telemetry needs the evaluator the talk asks for before it can steer anything. Read today, the harness already has most of the loop in words, not numbers: night builds log an outcome per build, the step-in scorer counts each time Charles had to correct a chat (the "human override" signal), the Inspector turns repeating lessons into fixes, and approval already sits at the plan, not at each tool call. What it lacks is per-step numbers and any routing that uses them: every helper runs on one model. Verdict: **Shelf**, unchanged.

**9 of 40** workflows flagged flaky at the talk's 10% line; at most 5 of them plausibly so (Tested)

**407** runs folded into metadata in under 0.1 s, $0 (Tested)

**0** places in agent-library where a run's history changes which model, retry or approval a step gets (Tested, files read)

### The loop, checked against the harness today

| Talk's piece | Followed? | What the files show |
|---|---|---|
| Tools as named boundaries | Yes | The harness reaches its data through its own MCP servers (cbrain, Project State, GitHub, personal mail) (cbrain stack briefing). |
| Record every run | Partly | Night builds log one outcome per build (`skills/night-run`: built, stuck, deploy failed, skipped, interrupted); GitHub keeps every workflow run (Tested: 407 read). No per-tool-call record. |
| Evaluator: technical vs real success | Partly | Done receipts prove technical success (`skills/build`); the step-in scorer counts Charles's corrections per chat (`skills/step-in-scorer`). The two are not joined per step. |
| Memory of repeating patterns | Yes, in words | Step-in lessons tagged by pattern and skill; the Inspector's weekly walk files fixes for what keeps happening (`skills/inspector`). |
| Recommend a model per task | No | Builders and the checker are pinned to one model (`skills/checker`, `skills/execute-build-task`); no skill names a lighter model (see the agent-usage habits row). |
| Approve the intent or plan, not each call | Yes | Charles shapes scope in Design Assist; once a brief is queued the build runs without him (`skills/build`); the charter's gates are about kinds of act (money, keys, sending in his name), not single calls (`references/charter.md`). |
| Approvals that adapt to the record | No | Gates are fixed by his rules; block 19 (pre-approved command lists) is planned (harness map). |

### Inputs the workflow must supply

- Run events per step with a name, result and time (Actions has them; night runs have them per build).
- A list of which steps are checks, so a check's failure counts as the check working.

### Harness the Total Harness project needs to build

- If adopted: a small weekly fold of run history into a "what keeps failing" note for the Inspector, with checks marked.

## 03 Experiment parameters

We fed recent workflow runs into our own version of the talk's loop and compared what it flagged with what each workflow is.

**Test input:** the latest 100 GitHub Actions runs (fewer where a repo has fewer) of world-graph, cbrain, cbrain-ui, family-arcade, arch-renders and kids-games, read through the GitHub API, read-only. Windows differ by repo, from early October to 2026-12-08 (Tested).

**The test:** fold each run into per-workflow counts (runs, failures, average seconds, what started it); apply the project's flaky rule (failure rate 10% or more, here with at least 5 runs) and its suggestion (retry, then flag for repair); then sort the flagged workflows by what they are.

**Capabilities tested:** telemetry fold, derived failure rate and time, the flaky rule.

**Not tested:** the `@adaptivemcp` packages themselves (young, few users: read, not run); model routing and temperature advice (no per-call model data in our history, and claude.ai sets these itself); adaptive approval (gates are Charles's).

**Output:** `metadata.json`, one entry per workflow, and the script.

**Settings:** flaky threshold 0.10, minimum 5 runs; cancelled and skipped runs left out of rates.

**Machines:** the chat workspace (Ubuntu, Python 3).

**What we measured:** workflows, runs, failures, flagged workflows, run time of the fold.

**Side checks:** the night-run, step-in scorer, Inspector, checker and build skills read for the loop table.

**Saved test files:** lab-outputs/self-tuning-tool-use-adaptive-mcp/ (derive.py, metadata.json), private, not in this repo.

## 04 Results by test environment

### Our script on the harness's workflow history

407 runs · 40 workflows · 6 repos · **Verdict: Shelf**

- **Time:** under 0.1 s for the fold (Tested)
- **Cost:** \$0
- **Quality:** 9 flagged. Unit tests: cbrain-ui (96 runs, 20%), cbrain services (7 runs, 29%), world-graph (9 runs, 11%). Robot check: family-arcade live check (20 runs, 35%). Asset jobs calling outside services: kids-games meshy (42%), meshy-animate (40%), build-assets (60%), triposr (20%), build-character (12%) (Tested).
- **Verdict:** Shelf
- **Verdict note:** The numbers come for free, but without an evaluator they would tell the night run to retry tests that are right to fail. Come back when the check workflows are marked as checks and the fold names a failing step the Inspector had not filed.

### Adaptive MCP packages

pre-1.0 · not run · **Verdict: Shelf**

- **Result:** Not installed: under the lab's rules a young, little-used package is read, not run. Its design matches what our script did, plus a store, routing and approval packages (Published).
- **Cost:** \$0
- **Verdict note:** Come back if the project reaches 1.0 and the harness ever runs its own MCP client loop.

## 05 Use cases

### Now

- A weekly "what keeps failing" fold of Actions runs for the Inspector, checks marked (Tested on the data; Assumed for the use).

### Later

- The night run choosing a retry or a stop per step from its own history (Assumed).
- A lighter model for steps with a long clean record (Assumed; see the agent-usage habits row).

### Cannot

- Set model or temperature per call inside claude.ai (Assumed).
- Learn without an evaluator (Tested: 4 of 9 flags were checks doing their job or a robot check).

## 06 Requirements check

No listed speed run needs it: arch-renders, family-arcade and game-dev make things. **Not this tool's job** for each.

## 07 Risks and cover

- **Young package, API may shift before 1.0** (Published). Cover: our own small script.
- **Wrong lessons from raw counts** (Tested). Cover: mark checks; recommendations only.
- **Auto-loosened approvals.** Cover: gates stay Charles's; the fold only advises (Assumed).

## 08 If adopted

- **What gets built:** the weekly fold and note above, plus a list of which workflows are checks.
- **Dollars:** \$0.
- **Your hours:** none (Assumed).
- **Proof of done:** in a month, the note names at least one failing step the Inspector had not already filed.

------------------------------------------------------------------------

## 09 Sources

- Discovery Brief: Self-Tuning Tool Use - Adaptive MCP (adaptive-tool-metadata), 2026-12-08.
- Talk: "Self-Improving Agents - Kemal Elmizan", https://www.youtube.com/watch?v=8quUT1Yn4eg (transcript).
- [Adaptive MCP site](https://adaptivemcp.dev) and [repo](https://github.com/kemalelmizan/adaptive-mcp), MIT, read today.
- GitHub Actions run lists of six harness repos, read today through the GitHub API.
- agent-library files named in section 02 (read 2026-12-08).
