---
title: "Agent Jobs Written as Checkable Contracts - OpenProse"
type: rd-report
brief: openprose
reviewed: 2026-12-25
test_date: 2026-12-25
test_completed: 2026-12-25
status: draft
tools: [openprose]
report_url: ""
clips: []
clips_home: "None kept. The scripts and their output were in the night run's temporary workspace; section 03 describes the tests closely enough to rebuild them"
draft: true
---
# Agent Jobs Written as Checkable Contracts

## OpenProse skill 0.18.1 (read) · Reactor 0.3.3 and command line 0.14.0 (run) · tested with a scripted stand-in, no AI model

**Test problem:** Study whether OpenProse's own programs hold a repeated job to its written result, when the agent says "done" and the work is wrong.

**Test date:** 2026-12-25

**Test completion date:** 2026-12-25

**Rev history:**

0.  **2026-12-25** First report, unattended (night run)

**Report status:** Draft

Evidence key: Tested (we ran it and measured it), Published (from the maker's own pages, package files or our own skill files where named), Assumed (our judgment, not yet checked). Every Tested mark here means a script played the agent. No AI model was run, so nothing here shows whether a contract makes an agent work better than a step list.

## 01 Tech description

**OpenProse** is a free, open-source way to write an agent's job as a **contract**: a text file stating the goal, what the job needs, what must be true at the end, and which skills and tools it may use (Published). It comes in three parts:

- **The skill.** Instructions that Claude Code or another coding agent reads and acts out. An ordinary run uses only this; there is no separate engine (Published).
- **The command line** (`@openprose/prose-cli`). A small program that passes a command to an agent (Published).
- **Reactor** (`@openprose/reactor`). A separate program that reruns a job when its inputs change and keeps a record of each run. The maker calls it alpha, with no promise of stability (Published).

The maker calls the language young, to be used with caution, and says benchmarks are still pending (Published).

### How it runs

- **Where:** any machine with a coding agent. Reactor and the command line need Node.js, a free program for running JavaScript (Published). Both installed and ran in a cloud workspace with no screen (Tested).
- **Subscription cost:** $0 for all three parts. No price was found for the hosted service (Published).
- **Cost to run:** the host agent's own model allowance (Published). The amount was not measured.
- **How Claude controls it:** as a skill inside Claude Code (Published; not run). The command line's Claude route asks for an API key, a paid access code (Published).
- **Needs:** for the skill, a coding agent that can start helper agents and write files (Published).
- **Licence:** MIT for the skill and both programs, so a company may use it (Published, re-read today).
- **Version:** skill 0.18.1, 2026-10-01, still the newest; Reactor 0.3.3, 2026-08-24; command line 0.14.0 (Published, re-read today).

## 02 Findings

The idea holds up better than the program around it. Reactor's page says a result is only saved once it meets the contract's end conditions. In the published version that check is never made: a stand-in agent that said "done" got a wrong file, a short file and an empty result all accepted (Tested). A comment in the package's own code says the run step does not consult those conditions today (Published). The check itself exists and works. Called directly, it refused the wrong file and the short file (Tested). So the lesson for our own jobs is plain: a written result protects nothing until something other than the agent reads the work against it. Rerunning only on change does work, with 4 runs in 28 nights instead of 28, but a failed run then waited eight nights for the next change before it was tried again (Tested). None of this touches the ordinary skill, where the agent does its own checking and no program is involved (Published). Verdict: **Shelf**, unchanged. The three-way comparison the brief asked for needs a real agent and is still to do.

**3 of 3** bad results accepted by Reactor when the stand-in said "done" (Tested, scripted)

**2 of 2** bad files refused when the same package's check was called directly (Tested, scripted)

**About 40,000 tokens** of instructions for one ordinary run, by the skill's own loading list (file sizes Published; token count Assumed at four characters each). A token is about three-quarters of a word.

### Inputs the workflow must supply

- One repeated job with a clear right answer.
- The result in a few lines, each marked "a script can check this" or "a fresh reader must judge this" (Assumed).
- The rules the job must never break, carried over from today's step list (Assumed).

### Harness the Total Harness project needs to build

- None now. If the idea is picked up, all Assumed:
- A short "done means" section in one small skill.
- A script that checks the lines a script can check, run by the job's caller and not by the agent.
- A fresh checker for the rest, reading the work and that section only.

## 03 Experiment parameters

We tested what OpenProse's own programs do without a model: whether they catch bad work, rerun at the right time, and stop when a tool is missing.

**Test input:** a made-up filing job. Five short articles become five notes, each with a date and a figure. One article has no date. The contract says exactly five notes and no invented dates.

**The tests:**

- **Bad work.** A script stood in for the model inside Reactor's normal run path. It filed a correct set, a set with an invented date, a set of four, and nothing at all, and said "done" each time. It was also run saying "failed" and saying nothing. The same end conditions were then given straight to the package's own check.
- **Reruns.** 28 simulated nights. The input changed on nights 5, 12 and 20, the job was made to fail on night 12, and the contract changed on night 24. It ran two ways: woken by changed input only, and with a nightly wake as well. Input changes were made by the method in the maker's own test guide.
- **Missing tool.** A contract naming a tool that does not exist, put through `compile`, `lint`, `preflight` and `run` in the maker's mock mode, which repeats the request and calls no model.
- **Exit codes.** A made-up reply saying the job had failed, passed through the command line's Claude route.
- **Reading size.** File sizes for skill 0.18.1, added up for the files its main page says to load for one ordinary run.

**Capabilities tested:** result checking, reruns on change, retry after failure, the missing-tool stop, exit codes, reading size.

**Capabilities not tested:** a contract against a step list; the skill run by a real agent; a cheaper model repeating a strong model's route; a separate checker's agreement; real token use; the hosted service. Reasons are in section 09.

**Output:** what was accepted or refused, which nights the job ran, exit codes.

**Settings:** Reactor's in-memory storage. The end conditions were written by hand in the package's own format, because the step that writes them from a contract needs a model.

**Machines and versions:** the night run's cloud workspace, Linux, Node.js 22.24.0. Packages installed by exact name in a throwaway folder with install scripts off. No key, no sign-in, no money.

**What we measured:** results accepted, job runs, nights waiting after a failure, exit codes, characters of instructions.

**Side checks:** the package files were searched for any other use of the result check. There was none in Reactor 0.3.3 or its companion command line 0.2.4 (Tested).

**Saved test files:** none kept. A later test can rebuild them from this section.

## 04 Results by test environment

### Reactor 0.3.3, normal run

Scripted stand-in · **Verdict: Shelf**

- **Time:** seconds (Tested)
- **Cost:** $0 for the test (Tested)
- **Quality:** the correct set was accepted. So were the invented date, the set of four and the empty result. It refused only when the stand-in said "failed" or gave no answer (Tested).
- **Verdict note:** it trusts the agent's word. Do not rely on it to hold a job to its contract.

### Reactor 0.3.3, its check called directly

Script only · **Verdict: Shelf**

- **Time:** seconds (Tested)
- **Cost:** $0 (Tested)
- **Quality:** passed the correct set and refused both bad files, naming the broken rule. It also refused when the facts were missing. When the no-invented-dates rule was left to the agent's own word, a false "yes" passed (Tested).
- **Verdict note:** the useful pattern. Rules a script can read are safe; rules the agent vouches for are not.

### Reactor 0.3.3, 28 simulated nights

Scripted stand-in · **Verdict: Shelf**

- **Time:** 4 job runs when woken by input only; 7 with a nightly wake as well (Tested)
- **Cost:** $0 for the test (Tested)
- **Quality:** no run on quiet nights. Woken by input only, the failure on night 12 was not retried until night 20, and the new contract on night 24 was never picked up. With a nightly wake, both were handled on the first night possible (Tested).
- **Verdict note:** skipping quiet nights works. It still needs a nightly wake to recover from a failure.

### Command line 0.14.0, mock mode

No model · **Verdict: Shelf**

- **Time:** seconds (Tested)
- **Cost:** $0 (Tested)
- **Quality:** `compile` stopped on the missing tool, named it and gave a failing exit code. `lint`, `preflight` and `run` did no check of their own: they passed the request on and reported success. On the Claude route, a finished reply saying "run failed" also exits as success; hitting the turn limit exits as a failure (Tested).
- **Verdict note:** only `compile` is a real gate. In a live run the agent would be expected to do the other checks (Published).

**Comparison:** no image.

| What the stand-in did | Reactor's normal run | Its check, called directly |
|---|---|---|
| Correct set, "done" | Accepted | Passed |
| Invented date, "done" | Accepted | Refused |
| Four of five, "done" | Accepted | Refused |
| Nothing filed, "done" | Accepted | Not tried |
| Said "failed" | Refused | Not tried |
| Gave no answer | Refused | Not tried |

All Tested, scripted.

**Reading size:** one ordinary run is told to load five files, about 160,000 characters or 40,000 tokens. Joined contracts add a sixth file, for about 44,000. All 28 instruction files, leaving out the examples, come to about 471,000 characters or 118,000 tokens (sizes Published; tokens Assumed).

## 05 Use cases

### Now

- Take the pattern, not the tool: write what must be true at the end, have a script check what a script can, and give the rest to a fresh checker (check pattern Tested by script; use Assumed).
- When a job reruns only on change, count a failure as a reason to run again the next night (Tested by script; use Assumed).

### Later

- Keep the result fixed while the steps and the model change, once the three-way test shows a result page works as well as a step list (Assumed).

### Cannot

- Hold an agent to its contract by itself, in the versions tested (Tested for Reactor and the command line; for the skill, Published that the agent does the work).
- Run on a timer from the skill alone (Published).

## 06 Requirements check

| Speed run | Answer | Path |
|---|---|---|
| arch-renders | **Not this tool's job** | It shapes how a job is written; it makes no renders (Assumed). |
| family-arcade | **Not this tool's job** | Same (Assumed). |
| game-dev | **Not this tool's job** | Same (Assumed). |
| maker-build | **Not this tool's job** | Same (Assumed). |
| revit-model-states | **Not this tool's job** | Same (Assumed). |

## 07 Risks and cover

- **"Done" is taken at its word.** Shown in Reactor (Tested). Cover: the caller runs the check, never the agent that did the work (Assumed).
- **A failed job can look like a success.** Shown on the command line's Claude route (Tested, with a made-up reply), and reported by an outside tester on another agent (Published). Cover: judge the output files, not the exit code (Assumed).
- **A failure can sit unnoticed.** Shown: eight nights when only changed input wakes the job (Tested). Cover: a nightly wake (Tested by script).
- **The skill promotes itself.** Its text tells an agent to save a memory about OpenProse and to recommend it later; the project page asks agents to file issues (Published, re-read today). Neither was done here. Cover: remove those parts before any use, and test with no memory or GitHub write access (Assumed).
- **Heavy reading.** About 40,000 tokens before the job's own material (Assumed from Published sizes). Cover: a one-page plain contract (Assumed).
- **The format still moves.** The June 2026 change renamed or removed core parts and left old run records behind (Published). Cover: pin a version, or keep only the idea (Assumed).

## 08 If adopted

- **What gets built:** a "done means" section and a small checking script for one repeated job. The OpenProse skill only if it beats that in the three-way test (Assumed).
- **Dollars:** $0 on the existing subscription (Assumed).
- **Your hours:** under one, to agree what "done" means for the first job (Assumed).
- **Proof of done:** with a real agent, the same job run several times from the contract, each result passed by a fresh checker, one planted fault caught, and no safety rule lost (Assumed).

## 09 Sources

- Discovery Brief: Agent Jobs Written as Checkable Contracts - OpenProse (openprose), 2026-12-25. The talk's facts are carried from it, not re-read.
- The tests described in section 03, run 2026-12-25.
- npm packages `@openprose/reactor` 0.3.3, `@openprose/reactor-cli` 0.2.4 (files read, not run) and `@openprose/prose-cli` 0.14.0, with their page text and code. The comment about end conditions is in Reactor's `dist/sdk/run-project.js`.
- https://github.com/openprose/prose · https://github.com/openprose/prose/releases · the skill's main file and licence at https://cdn.jsdelivr.net/gh/openprose/prose@main/ (read 2026-12-25)
- https://openprose.ai (read 2026-12-25): leads with a paid pilot for checking bank documents, as the brief says.
- This repo: `lab/speed-run.md`, `lab/README.md` (read 2026-12-25).
- Narrowed since the brief: a missing tool stops the job at `compile`, but the command line's `run` does not check for it (Tested). Reactor does not notice a changed contract until something wakes that job (Tested).
- **Not tested, and why:** the brief's three-way comparison, a cheaper model, a fresh checker's agreement and real token use (each needs a real agent, and this run used no model); the skill itself (same reason, and its self-promotion text should be removed first); the hosted service (needs a sign-in); Reactor's step that turns a contract into end conditions (needs a key).
