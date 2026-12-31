---
title: "Proving a Skill Change Helps - Tessl"
type: rd-report
brief: tessl-software-factory
reviewed: 2026-12-31
test_date: 2026-12-31
test_completed: 2026-12-31
status: draft
tools: [tessl-software-factory]
report_url: ""
clips: []
clips_home: "Scripts and results in the project files folder, lab-outputs/tessl-software-factory/test-files.md; not in this repo"
draft: true
---
# Proving a Skill Change Helps

## Tessl 0.131.0 · compared with the free scoring already in Claude Code 2.1.358

**Test problem:** Study whether a small with-and-without test can tell a helpful skill change from a useless one, how many runs that takes, and whether it needs Tessl.

**Test date:** 2026-12-31

**Test completion date:** 2026-12-31

**Rev history:**

0.  **2026-12-31** First report, unattended (night run)

**Report status:** Draft

Evidence key: Tested (we ran it and measured it), Published (from the maker's own documentation or our own files), Assumed (our judgment, not yet checked). The use case and the verdict are Claude's own, so both are Inferred. No AI was run on any task, so nothing here shows that a real skill helped.

## 01 Tech description

A **skill** is a file of written instructions an agent follows. **Tessl** is a paid service with a free plan that scores a skill by having an agent do the same tasks with and without it, stores versioned skills, runs them unattended, and reads past work for repeated mistakes (Published). Its **loops** are jobs started by a schedule or an event (Published). The talk behind this review teaches the method first and says it works with any tools (Published). The event-started loops are recent (Published, carried from the brief).

### How it runs

- **Where:** a command-line tool on your machine; the scoring runs on Tessl's servers (Published).
- **Version:** 0.131.0, npm record last changed 2026-12-22 (Tested: npm registry). The brief saw 0.126.0.
- **Subscription cost:** Free, $0, 1,000 credits a month. Team, $100 a month, 5,000 credits, choice of agent and model. Enterprise, custom (Published, re-read today).
- **Cost to run:** credits per test are still not found. The pricing page says "per scenario & run", and stronger models use credits faster (Published).
- **How Claude controls it:** commands with no screen, after a sign-in or with an account key (Published). Not reached here: the installer could not download the program (Tested).
- **Needs:** an account, a workspace, a Tessl project, and the skill packaged as a Tessl plugin (Published).
- **Licence:** closed software. The terms allow "internal business purposes" but bar using it for "any benchmarking or other form of competitive evaluation" (Published, terms dated 2025-09-16).

## 02 Findings

**The core of what we wanted from Tessl is already in Claude Code.** The command `claude plugin eval` runs each task three times with a plugin and three times without it, scores both, and reports the difference. It uses the Claude models and the plan already in place (Published). The command is present in this workspace and wrote a blank test case (Tested). It was not run on a real skill, because every run is a real AI call. Anthropic's Skill Creator covers the other half: it compares new text with old text and averages the scores (Published); its averaging was right for two, three and four versions, though its summary page shows only the first two (Tested, made-up scores).

**Small tests mislead.** In a simulation with made-up scores, two identical skill texts still showed a "gain" of 10 points or more 20% of the time with four tasks and three runs each. A real 15-point gain stood clear of chance only 32% of the time; a real 30-point gain, 85% (Tested, simulation). So the test size in the brief can catch a big change but not a modest one. Route: score one real skill change with the free tools, and leave Tessl alone unless they fall short. Verdict: **Shelf** (Inferred).

**20%** of no-change comparisons looked at least 10 points better, at 4 tasks × 3 runs (Tested, simulation)

**32% → 84%** chance of confirming a real 15-point gain, going from 24 answers to 100 (Tested, simulation)

**$0 added** for the free route, against **$100 a month** for Tessl with a choice of model (Published)

### Inputs the workflow must supply

- One skill with a real past fix, in its old and new text.
- At least four tasks drawn from real mistakes, each with several yes-or-no checks.
- A decision, made before the run, on how big a gain counts.

### Harness the Total Harness project needs to build

- The skill wrapped as a small Claude Code plugin, with its tasks saved beside it.
- A results line filed with each skill change: tasks, runs, model, scores and spread.
- A rule that a small gain on a small test is reported as "can't tell" (Assumed).

## 03 Experiment parameters

We tried to install Tessl, ran the free scoring parts that need no AI, and simulated how often a test of each size gives the right answer.

**Test input:** made-up scores with known answers. No real skill was scored.

**The test:** (A) install Tessl's tool with an empty home folder and no account; (B) make a blank case with `claude plugin eval`, and feed made-up results through Skill Creator's averaging; (C) simulate 1,000 comparisons at each test size, for no change, a 15-point gain, a 30-point gain and a 15-point loss.

**Capabilities tested:** installer, blank test case, averaging across two to four versions, and how test size affects the answer.

**Capabilities not tested:**
- Scoring a real skill, on either route: each run starts an AI helper, which this night review may not do.
- Tessl's tests, registry, loops and learning from past work: they need an account.
- Tessl's offline skill check: the program could not be downloaded.
- How much plan allowance one real test uses.

**Output:** text results.

**Settings (simulation):** five yes-or-no checks per task; starting score 60%; tasks and runs vary; the grader misreads 5% of checks. "Clear of chance" means a gain this large would turn up by luck at most 1 time in 20. These settings are Assumed; real skills may vary more or less.

**Machines and versions:** cloud workspace, Claude Code 2.1.358, Node 22.24.0, Tessl installer 0.131.0.

**What we measured:** whether each step worked, whether averages matched the known answers, and how often each test size was right.

**Side checks:** the simulation gave the same figures when repeated from the same starting number (Tested).

**Saved test files:** project files folder, `lab-outputs/tessl-software-factory/test-files.md`.

## 04 Results by test environment

### Tessl's command-line tool

Installer 0.131.0, no account · **Verdict: Shelf**

- **Time:** failed in under a second (Tested)
- **Result:** the npm package is a 19 KB installer that fetches the real program from Tessl's site and checks its signature (Tested: code read). This workspace's network settings refused that site (Tested).
- **Cost:** $0 (Tested)
- **Quality:** not measurable; no skill was scored.
- **What it offers on paper:** several versions scored in one run, 1 to 10 repeats, and a check of whether the agent picks up the skill unprompted (Published).
- **Verdict note:** the network block is this workspace's, not a fault in Tessl.

### Free scoring already in Claude

`claude plugin eval` and Skill Creator · **Verdict: try first (Inferred; not a shelf row of its own)**

- **Time:** blank case and averaging finished at once; a real test was not timed (Tested)
- **Result:** the blank case was written as documented. Averages were right for two, three and four versions; the summary page left out the third and fourth, which are still in the data file (Tested, made-up scores).
- **Cost:** $0 here (Tested). A real test counts against the plan's allowance (Published).
- **Quality:** the built-in command isolates each run from personal settings and uses a separate judge model (Published). It compares a plugin with no plugin; old text against new text would take two runs or Skill Creator (Assumed).
- **Verdict note:** it covers the with-and-without score. It does not cover Tessl's store or its learning loops.

### Test size

Simulation, two versions of one skill · **Verdict: use more than the minimum**

| Tasks × runs | Answers to grade | No change, looks 10+ points better | Real 15-point gain confirmed | Real 30-point gain confirmed |
|---|---|---|---|---|
| 3 × 1 | 6 | 28% | can't be checked | can't be checked |
| 4 × 3 | 24 | 20% | 32% | 85% |
| 5 × 3 | 30 | 14% | 37% | 93% |
| 5 × 5 | 50 | 8% | 52% | 99% |
| 5 × 10 | 100 | 3% | 84% | 100% |
| 10 × 5 | 100 | 2% | 84% | 100% |

All Tested (simulation). Three tasks once each is Tessl's starting size as its docs read (Published); the docs also advise repeats when a difference is small (Published).

- **Verdict note:** a change that made a skill 15 points worse still looked better 7% of the time at 4 × 3 (Tested, simulation).

No comparison image: the outputs are text.

## 05 Use cases

### Now

- Nothing running. First candidate: one public skill with a known past fix, scored with the free tools (Inferred).
- Use the talk's three loops as a checklist: should a cheap check during the work, a slower check at the end, or a changed skill have caught this mistake? (Inferred)

### Later

- Re-score often-used skills when a new Claude model arrives, and propose retiring those that no longer change the result (Inferred).
- Hold a weekly skill fix that scores clearly worse than the old text (Inferred).

### Cannot

- Prove a small improvement cheaply (Tested, simulation).
- Choose the model on Tessl's free plan. In the US the default is a DeepSeek model; in Tessl's EU region it is Claude Sonnet 5.5 (Published). Whether a US account may use that region was not checked.
- Keep run transcripts away from Tessl, even on your own machines (Published, re-read today).

## 06 Requirements check

| Speed run | Answer | Path |
|---|---|---|
| arch-renders | **Not this tool's job** | It tests instructions; it makes no renders (Assumed). |
| family-arcade | **Not this tool's job** | It could test the game-making skill, but no requirement depends on it (Assumed). |
| game-dev | **Not this tool's job** | Same (Assumed). |
| maker-build | **Not this tool's job** | Same (Assumed). |
| revit-model-states | **Not this tool's job** | Same (Assumed). |

## 07 Risks and cover

- **A lucky score passes for proof.** Cover: at least five tasks, five runs or more, and the spread shown beside the average.
- **Tessl's terms bar benchmarking or competitive evaluation** (Published). Scoring your own skill is what the product is for, but a side-by-side of Tessl against other tools may cross that line (Assumed). Cover: read the terms again before any such comparison.
- **Public work on Tessl's free plan may be used for training** unless you opt out (Published). Cover: opt out before the first upload, and send no secrets.
- **The built-in command may publish its report to claude.ai** (Published). Cover: add `--no-publish`.
- **A real test uses plan allowance.** Five tasks × five runs, with and without, is about 50 AI runs plus judging. Cover: start with one skill and set a cost ceiling, which the command supports (Published).
- **A judge can favour wording over results.** Cover: use yes-or-no checks a script can settle where possible (Assumed).

## 08 If adopted

- **What gets built:** for the free route, one skill packaged with its tasks and a results line filed with each change. For Tessl, an account and one public repository connected.
- **Dollars:** $0 added for the free route; $100 a month for Tessl with a choice of model (Published).
- **Your hours:** none for the free route (Assumed). For Tessl, the sign-up, the connection and a yes to the price.
- **Proof of done:** a known good change scores clearly above its old text, a deliberate fault scores clearly below, and a second run agrees.

## 09 Sources

- Discovery Brief: Proving a Skill Change Helps - Tessl (tessl-software-factory), 2026-12-30.
- Talk: "Harness Engineering: How to Build a Software Factory — Dru Knox, Tessl", https://www.youtube.com/watch?v=X6l4lpA0_NY (transcript re-read; the on-screen demo was not seen).
- https://tessl.io/pricing · https://tessl.io/policies/terms (read 2026-12-31)
- https://docs.tessl.io/improving-your-skills/evaluate-skill-quality-using-scenarios · https://docs.tessl.io/introduction-to-tessl/improve-your-first-skill · https://docs.tessl.io/administrators/what-data-reaches-tessl · https://docs.tessl.io/legal/sharing-usage-data (read 2026-12-31)
- https://docs.tessl.io/automations/overview · https://docs.tessl.io/reference/cli-commands · https://docs.tessl.io/changelog-cli (read in part, 2026-12-31)
- https://code.claude.com/docs/en/plugin-evals (read in part, 2026-12-31)
- npm registry: `tessl` 0.131.0; Anthropic's Skill Creator, as loaded in this session (2026-12-31)
- Not tested, and why: any real skill score, because no AI runs were allowed; Tessl's hosted features, because they need an account; its offline check, because the download was refused here. See section 03.
- Test files: project files folder, `lab-outputs/tessl-software-factory/test-files.md`.
