---
title: "Standing Agents That Own One Goal - One Agent per Goal (Kavak)"
type: rd-report
brief: one-agent-per-goal
reviewed: 2026-12-16
test_date: 2026-12-16
test_completed: 2026-12-16
status: draft
tools: [one-agent-per-goal]
report_url: ""
clips: []
clips_home: "None kept. The script and its log were in the night run's temporary workspace; section 03 describes the test closely enough to rebuild it"
draft: true
---
# Standing Agents That Own One Goal

## One Agent per Goal (Kavak) · a technique, no version · tested with a scripted stand-in, no AI model

**Test problem:** Study whether a small goal record that is woken many times finishes a job, and keeps it finished, better than today's project folder with a wake line or a timed job that starts fresh.

**Test date:** 2026-12-16

**Test completion date:** 2026-12-16

**Rev history:**

0.  **2026-12-16** First report, unattended (night run)

**Report status:** Draft

Evidence key: Tested (we ran it and measured it), Published (from the maker's own account, or from our own skill files where named), Assumed (our judgment, not yet checked). Every Tested mark here means a scripted simulation. No AI agent was tested.

## 01 Tech description

**One agent per goal** is a way of working described by Kavak, a used-car company. One agent owns one customer and one long goal. It keeps its own memory, picks its own steps, sets its own next alarm, asks a person when stuck and then carries on, and is scored on the real result (Published). Kavak gives each agent its own small walled-off computer (Published). It is a technique: no code, tool or design document came with the talk (Published). Kavak's results are its own account, with no method given (Published).

Two terms used below. A **wake line** is a dated note saying "do this next"; the night run picks it up once the date passes (Published, our wake skill). A **goal record** is a small file holding the goal, what was tried, what was learned, the next wake-up and a stop date.

### How it runs

- **Where:** anywhere an agent, a file and a timer exist. Here that would be the night run, so at most one wake a night (Published, our night-run skill; fit Assumed).
- **Subscription cost:** none for the idea (Assumed).
- **Cost to run:** each wake uses the weekly model allowance. The amount was not measured (Assumed).
- **How Claude controls it:** plain files and wake lines, no screen (Assumed for a real agent; the files and dates Tested by script).
- **Needs:** a place for the record, a timer, a result a script can read, and a stop date (Assumed).
- **Licence:** none applies to the idea (Assumed).
- **Version:** none. The nearest ready-made piece, Cloudflare's `agents` package, is still 0.37.0, MIT licence, last changed 2026-12-15 (Published, re-read today).

## 02 Findings

The part worth having is keeping the goal open after the work looks done. In a scripted 28-night run, the project folder finished early, closed, and never woke again. Two pages then went out of date and stayed that way, while the folder's own check still said OK (Tested). A goal record caught both, then stopped on its stop date (Tested). The timed job with no memory kept applying a fix that never held, 19 to 26 times, and in 4 of 6 runs left a page out of date at the end (Tested). Letting the goal pick its own wake dates cut wakes from 22 to 13 or 14, at the price of noticing one change two nights late (Tested). Less new is needed than the brief thought: today's folder check already accepts a goal left open, although three failed checks stop it (Tested). One thing needs fixing before any standing goal runs: the order in which a wake closes its old line and writes the next one. In the wrong order, a crash can end the goal with no warning (Tested). None of this shows whether a real agent would pick good steps or good dates. Verdict: **Shelf** (the mechanics hold; a real agent has not been tried, and nothing needs it yet).

**2 of 2** later changes caught by the goal record; **0 of 2** by the project folder once it had closed (Tested, scripted)

**13 to 14 wakes** on self-chosen dates, against 22 nightly, for the same six fixes (Tested, scripted)

**14 of 21** crashes left pages out of date for good when the old wake line was closed before the next was written; **0 of 21** the other way round (Tested, scripted)

### Inputs the workflow must supply

- One goal in a sentence, and a result a script can read.
- A stop date, and a limit on wakes.
- What it must not do, and what needs a yes first.
- A list of fixes tried and whether each one held.

### Harness the Total Harness project needs to build

- None now. If it is picked up, all Assumed:
- A goal section in the standard project folder: result to watch, stop date, wake limit, fixes that did not hold.
- A wake rule: write the next line first, then close the old one; each wake first removes any other line for the same goal.
- A cheap script that reads the result before an agent is started.
- A rule for "not due yet" and "slipped again", so ordinary slips do not use up the folder's three strikes.

## 03 Experiment parameters

We ran the brief's "Test run, if we do one" as a simulation: a made-up goal, real files on disk, and a simulated clock of 28 nights. A short script stood in for the agent. It followed the same fixed rule in every variant; only what it could read from earlier wakes differed. So the test measures the record, the wake dates and the stopping, not judgment.

**Test input:** three made-up pages to bring up to date and keep up to date.

- **Page A** needs one fix, then goes out of date again on night 9.
- **Page B** has a quick fix that is undone overnight and a slower fix that holds. It goes out of date again on night 14.
- **Page C** is blocked until a question is answered, four nights after it is asked.

**The test:** one step per wake. The goal's stop date was night 21. Every variant ran with the pages in all six possible orders, because the order changes what a forgetful job gets stuck on.

**Project folder variant:** one feature per page, a progress log and a separate grade, parked with a nightly wake line, ending when all features pass. It ran two ways: graded the same night, and graded the next night. The folder's real checking script, `templates/project-folder/check_folder.py`, was copied unchanged (same fingerprint as the repo's file) and run after every wake. The folder's other files were short stand-ins.

**Side checks:**

- Can today's folder hold a goal that stays open? Seven sets of grades were tried against the real checking script.
- A hard stop at each of the 21 working wakes, at three points: before the record is saved, and between closing the old wake line and writing the next, in both orders.
- The night run's limit of five wake lines a night, oldest first, with 3 to 20 goals all asking for every night.
- How much a wake must read after a year of daily entries.

**Capabilities tested:** memory between wakes, self-chosen against nightly dates, waiting for an answer and carrying on, stopping on a date, noticing later change, recovery after a crash, growth of the record.

**Capabilities not tested:** a real agent's choices (no separate model was available to the run); an answer returned to the same goal against one handed to a new job (a script would only show what we wrote into it); a separate computer per goal (costs money); waking on outside events (nothing in the stack fires them); the real night run and the real project-state service (outside the unattended limits).

**Output:** steps taken each night, pages out of date each night, wake lines, the checking script's answer.

**Settings:** self-chosen dates followed a fixed rule: next night after a fix, two nights while waiting, then 1, 2 and 4 nights apart while nothing changes.

**Machines and versions:** the night run's cloud workspace, Linux, Python 3.13.18. No packages, no sign-in, no network.

**What we measured:** wakes, repeated fixes, repeated questions, page-nights out of date (one page out of date for one night counts as one), nights to notice a change, characters read.

**Saved test files:** none kept. A later test can rebuild them from this section.

## 04 Results by test environment

Ranges cover the six page orders. Wake counts include the closing wake.

### Goal record, own wake dates

Scripted stand-in · **Verdict: Shelf**

- **Time:** 13 to 14 wakes, stopped on night 21 (Tested)
- **Cost:** $0 for the test; 3,700 to 4,300 characters of record read in all (Tested)
- **Quality:** six fixes, none repeated, one question asked once. Both later changes were fixed, one the same night and the other two nights late. 9 to 12 page-nights out of date (Tested).
- **Verdict note:** the best trade in the simulation. Whether a real agent picks dates this sensibly is open.

### Goal record, every night

Scripted stand-in · **Verdict: Shelf**

- **Time:** 22 wakes, stopped on night 21 (Tested)
- **Cost:** $0 for the test; about 9,700 characters of record read in all (Tested)
- **Quality:** the same six fixes and one question. Both later changes fixed the same night. 7 to 9 page-nights out of date. 14 of the 22 wakes found nothing to do (Tested).
- **Verdict note:** slightly fresher pages for about 60% more wakes.

### Project folder plus a wake line (today's way)

Scripted stand-in, real checking script · **Verdict: Shelf** (the baseline, not a new tool)

- **Time:** 5 to 8 wakes graded the same night, 6 to 9 graded the next night; closed between nights 4 and 8 (Tested)
- **Cost:** $0 for the test; 2,200 to 4,800 characters of folder files read in all (Tested)
- **Quality:** four fixes, none repeated, one question asked once. It remembers as well as the goal record does. But it closed, missed both later changes, and left two pages out of date to the end: 40 to 42 page-nights. The checking script still said OK (Tested).
- **Verdict note:** right for work that ends. It was never meant to watch a result afterward.

### Fresh start, every night

Scripted stand-in, no memory · **Verdict: Shelf** (the baseline, not a new tool)

- **Time:** 28 wakes; it has no way to stop (Tested)
- **Cost:** $0 for the test; no record to read (Tested)
- **Quality:** 19 to 26 repeated fixes. In three orders it asked the same question four times; in the other three it never reached the question. 12 to 56 page-nights out of date, and 4 of 6 orders ended with a page out of date (Tested).
- **Verdict note:** this result follows from page B's fix that does not hold. A job whose every step holds would not suffer this way (Assumed).

**Comparison:** no image.

| Check | Goal, own dates | Goal, nightly | Project folder | Fresh start |
|---|---|---|---|---|
| Wakes | 13 to 14 | 22 | 5 to 9 | 28 |
| Repeated fixes | 0 | 0 | 0 | 19 to 26 |
| Later changes caught | 2 of 2 | 2 of 2 | 0 of 2 | 1 or 2 of 2, but page B's fix never held |
| Page-nights out of date | 9 to 12 | 7 to 9 | 40 to 42 | 12 to 56 |
| Stopped by itself | On its stop date | On its stop date | When all features passed | Never |

All Tested, scripted.

**Side-check results** (all Tested):

- **An open goal in today's folder:** the checking script said OK to a feature graded "can't check" 20 times over, with an extra goal file beside it. Three failed grades with no pass after them were refused, even with "can't check" or passes in between. Once the newest grade was a pass it said OK again.
- **Crash before the record was saved:** 21 tries, one repeated fix and one repeated question; every goal still finished.
- **Crash with the old line closed first:** 14 of 21 left pages out of date for good, because nothing was left to wake the goal.
- **Crash with the next line written first:** the goal always finished, but two lines then ran side by side, up to 41 wakes instead of 21. Having each wake drop the other lines for its goal brought it back to 21 with no night missed.
- **Five lines a night:** up to 5 nightly goals each ran every night. With 6 to 10, the longest wait was 2 nights; with 20, it was 4.
- **Growth:** a log keeping every line reached about 38,000 characters after 365 entries. Keeping the last ten held it near 1,000.

## 05 Use cases

### Now

- Nothing needs a standing goal today (Assumed).
- Two habits can be borrowed: write the next wake line before closing the old one, and record which fixes did not hold (value Tested by script; use Assumed).

### Later

- "This stays fixed": a goal stays open after a fix ships, reads the real result on its dates, and drafts the next small fix if it slips (Assumed; the mechanics Tested by script).
- A long wait on a reply, where the same record carries on once the answer arrives (Tested by script for one question; a real agent Assumed).

### Cannot

- Be installed: there is no code (Published).
- Wake more than once a night, or on an outside event, in today's setup (Published, our wake and night-run skills).
- Learn as fast as Kavak's agents, which have far more repeats to learn from (Assumed).

## 06 Requirements check

| Speed run | Answer | Path |
|---|---|---|
| arch-renders | **Not this tool's job** | It minds a goal over weeks; it makes no renders (Assumed). |
| family-arcade | **Not this tool's job** | Same (Assumed). |
| game-dev | **Not this tool's job** | Same (Assumed). |
| maker-build | **Not this tool's job** | Same (Assumed). |
| revit-model-states | **Not this tool's job** | Same (Assumed). |

It serves no listed speed run, so it waits for a first real goal (Assumed).

## 07 Risks and cover

- **A goal can end with no warning.** Shown: a crash after the old wake line is closed and before the next is written (Tested). Our wake and night-run skills do not say how a repeating job should order these (Published). Cover: next line first, then close; a nightly check that every open goal has exactly one line (Assumed).
- **Doubled wake lines.** Shown: the safe order leaves two lines after a crash, and both keep going (Tested). Cover: each wake drops the others for its goal (Tested by script).
- **Two failed wakes end the retries.** The night run stops retrying a line after two failures and puts the reason on a card (Published, our night-run skill). A standing goal would then sit still until someone looks (Assumed). Cover: show open goals with no working wake line (Assumed).
- **Normal slips look like failure.** Three failed checks stop the folder, even when fixes in between passed (Tested). Cover: add a new feature for each slip, as the folder's "add new ones at the end" rule allows (Published), or give goals their own rule (Assumed).
- **"Can't check" is borrowed.** It is meant for a missing input, not for "not due yet" (Published, our checker skill). Cover: name a separate state if this is built (Assumed).
- **Standing goals crowd the night.** Above five nightly goals, each waits longer (Tested by script), and they share the limit with every other parked job (Published, our night-run skill). Cover: at most a few open goals, each with a stop date (Assumed).
- **An agent told to raise a number may push too hard** (Assumed). Cover: name what it must not do, and keep money, deletions and outside messages behind a yes (Assumed).
- **The agent marks its own work** (Assumed). Cover: a separate checker reads the result (Assumed).

## 08 If adopted

- **What gets built:** a goal section in the project folder, the wake-line order rule, a small script that reads the result first, and one first goal (Assumed).
- **Dollars:** $0 with the existing subscription and night run (Assumed). Separate computers would be their own money question (Assumed).
- **Your hours:** under one, to name the first goal and what counts as success (Assumed).
- **Proof of done:** with a real agent, one goal runs across several wakes with no chat open, repeats no fix that failed, asks its question once, catches one planted change, survives one forced stop, and ends on its stop date (Assumed).

## 09 Sources

- Discovery Brief: Standing Agents That Own One Goal and Wake Themselves - One Agent per Goal (Kavak) (one-agent-per-goal), 2026-12-16. The talk's facts are carried from it, not re-read.
- The simulation described in section 03, run 2026-12-16.
- This repo: `skills/project-folder/SKILL.md` 0.3.1, `skills/wake/SKILL.md` 0.2.0, `skills/night-run/SKILL.md` 0.13.0 (step 6c), `skills/checker/SKILL.md` 0.1.0, `templates/project-folder/check_folder.py` and `features.json`, `lab/speed-run.md` (read 2026-12-16).
- https://a16z.com/podcast/the-self-improving-company-kavaks-ai-playbook/ (read 2026-12-16): guest, date and the 96% and 95% figures match the brief; no code is mentioned.
- npm registry entry for `agents` (read 2026-12-16). https://developers.cloudflare.com/agents/concepts/agentic-patterns/long-running-agents/ (a copy saved 2026-12-10): it also saves its place before costly work and guards against doing a step twice.
- Corrected since the brief: it says the project folder must first learn to accept a goal with no last step. The folder's checking script already accepts one; what is missing is the stop date, the wake limit, the wake-line order and a rule for repeated slips (Tested).
- **Not tested, and why:** a real agent's judgment, including whether it picks sensible dates, sticks to its record or stops when it should (no separate model in an unattended run); same goal against a new job for an answer (not meaningful with a script); a separate computer per goal (money); the live night run and project-state (outside the unattended limits); Kavak's own results (no method published).
