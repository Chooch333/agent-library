---
title: "Settling a How-Should-Claude-Work Question with a Scored Test - Braintrust"
type: rd-report
brief: braintrust
reviewed: 2026-12-31
test_date: 2026-12-31
test_completed: 2026-12-31
status: draft
tools: [braintrust]
report_url: ""
clips: []
clips_home: "Scripts and results in the project files folder, lab-outputs/braintrust/test-files.md; not in this repo"
draft: true
---
# Settling a How-Should-Claude-Work Question with a Scored Test

## Braintrust command-line tool 0.39.0 · toolkits 4.4.0 (JavaScript) and 0.59.0 (Python)

**Test problem:** Study whether Braintrust's free tools can score two ways of working on the same tasks with no account and nothing sent out, and what that leaves you to do yourself.

**Test date:** 2026-12-31

**Test completion date:** 2026-12-31

**Rev history:**

0.  **2026-12-31** First report, unattended (night run)

**Report status:** Draft

Evidence key: Tested (we ran it and measured it), Published (from the maker's own pages, the talk or our own files), Assumed (our judgment, not yet checked). The use case and the verdict are Claude's own, so both are Inferred. No AI was run on any task, so nothing here says which way of searching is better.

## 01 Tech description

**Braintrust** is a paid service with a free plan for scoring AI systems. A scored test (an "eval") has a set of tasks, a setup being tried and a scoring rule; change one, run again, compare (Published). The service stores the runs, compares them row by row, and can record each step of a Claude Code session (Published). Its **toolkits** (code for writing the tests) and its command-line tool, `bt`, are free, open downloads (Published).

### How it runs

- **Where:** the tests run on your own machine; results go to Braintrust's servers unless you turn that off (Tested for the local half; Published for the servers).
- **Version:** `bt` 0.39.0, released 2026-12-21; JavaScript toolkit 4.4.0; Python toolkit 0.59.0 (Tested: installed today).
- **Subscription cost:** Starter, $0, 1 GB of data, 10,000 scores and 10 credits a month, 14 days kept. Pro, $249 a month, 30 days kept. Enterprise, custom (Published, re-read today; unchanged from the brief).
- **Cost to run:** $0 for a local run with a scoring rule written in code (Tested). A run that calls an AI, or uses one as the judge, costs that AI's usage (Assumed).
- **How Claude controls it:** commands and scripts with no screen (Tested, local). It also offers a Claude connector (Published).
- **Needs:** nothing for local scoring. An account and key for stored runs, the comparison page and session recording (Published).
- **Licence:** the code pages say Apache-2.0 and the two toolkit packages say MIT; both allow company use (Published). The hosted service has its own terms, last updated 2026-07-07: internal business use for a company, or personal non-commercial use for an individual (Published).

## 02 Findings

**The scoring half works with no account and sends nothing out. The comparing half does not come with it.** With the "don't send" setting on, all three tools scored 36 made-up answers correctly and made no internet connection (Tested). With the setting off and no key, each stopped with a login error and sent nothing (Tested). In the two toolkits, local mode also stayed local when a dummy key was present (Tested).

**A local tie hides what changed.** Our two made-up setups each got four of six tasks right, but not the same four. The local summary showed 66.67% for both, with no improvements and no regressions (Tested). Finding the two tasks that differed took one short line of our own code (Tested). In the service, that row-by-row view is built in (Published).

**A tie in a small test is weak evidence.** The talk reported equal accuracy from about 20 tasks run once each (Published). In a simulation, a setup truly 15 points better still landed within one task of the other 24% of the time, and looked worse 11% of the time (Tested, simulation). Three runs per task cut those to 13% and 3%. The four-times cost gap may still be real; it was not re-tested.

Route: copy the method, and keep results in our own files. The free toolkit is a convenience, not a need. Verdict: **Shelf** (Inferred).

**0** internet connections during local scoring, in all three tools (Tested)

**24% → 13%** chance that a real 15-point gap looks like a tie, going from one run to three on 20 tasks (Tested, simulation)

**$0** for local scoring, against **$249 a month** for the first paid plan, which nothing here needs (Tested / Published)

### Inputs the workflow must supply

- Tasks with known right answers.
- A scoring rule a script can check, or a separate grader.
- The cost of each run, recorded beside its score.

### Harness the Total Harness project needs to build

- A results table in our own files: task, setup, run, score, cost.
- A few lines that list the tasks where two setups differ.
- A rule that a tie from one run per task is reported as "can't tell" (Assumed).

## 03 Experiment parameters

We ran the same made-up test through three free Braintrust tools with no account, watched every network connection, and simulated how often a small test shows a false tie.

**Test input:** six made-up sums and two made-up setups. Setup A gets tasks 1, 2, 3 and 4 right; setup B gets 1, 2, 3 and 5 right.

**The test:** (A) score both setups three times per task with sending off; (B) repeat in the two toolkits with a dummy key and a listener on this machine standing in for Braintrust; (C) run with sending on and no key; (D) simulate 20,000 comparisons at each test size.

**Capabilities tested:** local scoring, repeat runs, the local summary, the "don't send" setting, behaviour with no key.

**Capabilities not tested:**
- Which way of searching is better for Claude: every run needs an AI, which this night review may not use.
- Stored runs, the comparison page, session recording and the Claude connector: they need an account.
- Scoring with an AI as judge: it needs an AI.
- Blocking a tool during a run: Claude Code's setting for it is present here (Tested), but no session was run with it.

**Output:** text results.

**Settings (simulation):** pass or fail per task, average pass rate 60%, some tasks harder than others. These are Assumed; real tasks may vary more or less.

**Machines and versions:** cloud workspace, Node 22.24.0, Python 3.13.18, Claude Code 2.1.358, and the tool versions above.

**What we measured:** scores against the known answers, internet connections opened, data reaching the listener, and how often a real gap looked like a tie.

**Side checks:** a deliberate connection showed up in the network trace, so an empty trace means none was made (Tested). A second simulation from a different starting number agreed within one point (Tested).

**Saved test files:** project files folder, `lab-outputs/braintrust/test-files.md`.

## 04 Results by test environment

### Command-line tool

`bt` 0.39.0, no account · **Verdict: Shelf**

- **Time:** finished within seconds; not timed exactly (Tested)
- **Result:** both setups scored 66.67%, which is right (Tested). This settles the brief's open question: local scoring needs no account.
- **Cost:** $0 (Tested)
- **Quality:** a tidy table for each setup, but no side-by-side comparison (Tested).
- **Verdict note:** it needs the toolkit for your language installed beside it (Tested with Python).

### Python and JavaScript toolkits

0.59.0 and 4.4.0, no account · **Verdict: Shelf**

- **Time:** 1.2 seconds in Python for both setups (Tested); JavaScript not timed
- **Result:** 18 answers scored for each setup, all correctly (Tested)
- **Cost:** $0 (Tested)
- **Quality:** every row comes back to the script, so differences can be listed with a line of code. The printed summary alone does not show them (Tested).
- **Verdict note:** sending is the default. The setting must be on in every script that should stay local.

### The hosted service

Desk check only · **Verdict: Shelf**

- **Time:** not run; it needs an account
- **Result:** on paper it adds stored runs, row-by-row comparison and session records (Published). It can also take in results from the free scoring command in Claude Code and from Skill Creator (Published), the route tried first in the report "Proving a Skill Change Helps".
- **Cost:** $0 on Starter, within its limits (Published)
- **Quality:** not measured
- **Verdict note:** worth opening only if scored tests become regular.

### Test size

Simulation, a setup truly 15 points better

| Tasks × runs | Looks tied (within 5 points) | Looks worse |
|---|---|---|
| 20 × 1 (the talk's size) | 24% | 11% |
| 20 × 3 | 13% | 3% |
| 20 × 5 | 7% | 1% |
| 60 × 3 | 2% | 0% |

All Tested (simulation). The two columns overlap, so do not add them. For a true 30-point gap, the talk's size looked tied 5% of the time. The Tessl report covers the opposite mistake, a gain that is not there.

No comparison image: the outputs are text.

## 05 Use cases

### Now

- Give any comparison the same four parts, and write cost beside score (Inferred).
- Before calling a tie, list the tasks where the two setups differ (Inferred, from the test above).
- Switch off the tool being ruled out; the talk found that a written instruction was not enough (Published).

### Later

- Score plain file search, meaning search and both on one set of questions, at least three runs each (Inferred).
- Use the hosted service to hold results from Claude Code's own scoring command, if there are ever too many to compare by hand (Inferred).

### Cannot

- Say which search is better without running an AI on real tasks.
- Compare two setups row by row in its local summary (Tested).
- Keep results longer than 14 days on the free plan (Published).

## 06 Requirements check

| Speed run | Answer | Path |
|---|---|---|
| arch-renders | **Not this tool's job** | It compares ways of working; it makes no renders (Assumed). |
| family-arcade | **Not this tool's job** | No requirement depends on it (Assumed). |
| game-dev | **Not this tool's job** | Same (Assumed). |
| maker-build | **Not this tool's job** | Same (Assumed). |
| revit-model-states | **Not this tool's job** | Same (Assumed). |

## 07 Risks and cover

- **Sending is on by default.** With a key present, a script without the setting is meant to send its tasks and answers (Published). Cover: keep no Braintrust key in the workspace, and turn sending off in each script.
- **Session recording takes a lot.** It sends prompts, replies, tool inputs and outputs, and machine and user names (Published). Cover: never switch it on for normal sessions.
- **The terms bar benchmarking or evaluating the service, or sharing the results** (Published). Scoring your own work with it is its purpose, but a hands-on review of the hosted service may cross that line (Assumed). This report ran only the open downloads, with no account. Cover: read that clause before any hosted test.
- **A false tie leads to the wrong pick.** Cover: three runs or more per task, and look at which tasks changed.

## 08 If adopted

- **What gets built:** a short test sheet and a results table in our own files. For the service, one account and one project holding public material only.
- **Dollars:** $0 added for the method and for Starter; $249 a month for Pro (Published).
- **Your hours:** none for the method. For the service, one sign-up and one key (Assumed).
- **Proof of done:** the same comparison run twice picks the same winner, with score, cost and the tasks that differed all shown.

## 09 Sources

- Discovery Brief: Settling a How-Should-Claude-Work Question with a Scored Test - Braintrust (braintrust), 2026-12-31.
- Talk: "Agentic Search vs Vector Search for Coding Agents: We Ran the Eval — Braintrust", https://www.youtube.com/watch?v=T3SS931wU0I (transcript re-read; the slides were not seen).
- https://www.braintrust.dev/pricing · https://www.braintrust.dev/legal/terms-of-service (read in part) · https://docs.braintrust.dev/evaluate/run-in-code (read in part)
- https://docs.braintrust.dev/reference/cli/eval · https://docs.braintrust.dev/integrations/developer-tools/claude-code (both read in part)
- https://github.com/braintrustdata/bt/releases · https://github.com/braintrustdata/braintrust-sdk-javascript · https://github.com/braintrustdata/braintrust-sdk-python
- Packages installed: `braintrust` 4.4.0 and `@braintrust/bt` 0.39.0 (npm), `braintrust` 0.59.0 (PyPI)
- Lab report: Proving a Skill Change Helps - Tessl (skill-change-proof-tessl), 2026-12-31.
- Not tested, and why: the search comparison itself, because no AI runs were allowed; the hosted service, because it needs an account. See section 03.
- Test files: project files folder, `lab-outputs/braintrust/test-files.md`.

All read 2026-12-31.
