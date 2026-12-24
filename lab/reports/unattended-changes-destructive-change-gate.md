---
title: "Unattended Changes That Stop Before Deleting - Destructive-Change Gate"
type: rd-report
brief: destructive-change-gate
reviewed: 2026-12-24
test_date: 2026-12-24
test_completed: 2026-12-24
status: draft
tools: [destructive-change-gate]
report_url: ""
clips: []
clips_home: "Private lab outputs, Build Chats project doc lab-outputs/unattended-changes-destructive-change-gate/test-files.md (both versions of the sorting script and the planted cases); not in this repo"
draft: true
---
# Unattended Changes That Stop Before Deleting

## Destructive-Change Gate · a technique, no version · tested as a sorting script on files, with no database

**Test problem:** Study whether a small script can tell database changes that lose data from safe ones, with no misses and few false stops.

**Test date:** 2026-12-24

**Test completion date:** 2026-12-24

**Rev history:**

0.  **2026-12-24** First report, unattended (night run)

**Report status:** Draft

Evidence key: Tested (we ran it and measured it), Published (from the maker's own documentation, the talk, or our own files where named), Assumed (our judgment, not yet checked). Every Tested mark here means text sorted by a script. Nothing was sent to a database or a connector.

## 01 Tech description

A **destructive-change gate** lets agents apply most changes unattended and puts a small fixed check just before the change lands. If the change would delete or replace something on a protected list, it stops until a person says yes. The idea comes from a talk by Kerim Satirli of HashiCorp, whose team is still building its own version and showed no code (Published, transcript).

Terms used below. **SQL** is the language database changes are written in. A **parser** reads SQL into its actual structure, so the word "delete" inside a note is not mistaken for a deletion. A **hook** is a command Claude Code runs itself before a tool call; it can refuse the call. A **false stop** is a safe change held back. A **miss** is a losing change let through.

### How it runs

- **Where:** as a script, on any machine with Python (Tested). As a hook inside a night session: not tried.
- **Subscription cost:** none (Assumed).
- **Cost to run:** $0, with no AI model in the check. A full run of the script took 67 to 131 ms per change (Tested).
- **How Claude controls it:** a hook gets the tool's input and refuses with exit code 2 (Published). The script gave that code for hand-made inputs (Tested).
- **Needs:** a SQL parser and a protected list (Tested); a settings file that night sessions load (Assumed).
- **Licence:** the idea is free (Assumed). Squawk, a ready-made SQL checker, is 2.75.0, Apache-2.0 or MIT (Published, npm). The parser used, pglast 8.9, is GPL 3.0 or later (Published, its package page): fine for our own script, worth a look before sharing one (Assumed).

## 02 Findings

A script can do most of this job, but the first one that looks perfect is not. Our first version caught all 17 planted losses it was written beside, then missed 16 of the next 20. A stricter second version passes only the kinds of change it knows and stops on everything else. It caught 35 of 37 and falsely stopped none of 19 harmless changes (Tested). Its two misses were detaching part of a table, and a protected table that shares its name with a cheap one elsewhere. On 13 past database files of ours it stopped the one real table deletion and also held two safe files (Tested). A plain word search missed about half the losses and stopped most of our safe past files. Squawk's drop rules missed 34 of 37, because Squawk looks for risky table changes, not lost rows (Tested; reason Assumed). One trap matters for any build: when the script itself failed, it ended with code 1, and by default Claude Code then lets the change go ahead (code Tested; default Published). Whether a hook can refuse a connector call at night is still open. Verdict: **Shelf**, unchanged: the script does not yet meet "no planted deletion missed", and the live half has not run.

**35 of 37** planted losses stopped by the stricter script; the first version stopped 21 (Tested)

**0 of 19** harmless planted changes falsely stopped, and **2 of 12** safe past files (Tested)

**1 of 13** past files really deleted stored data (Tested)

### Inputs the workflow must supply

- A protected list, written the other way round: name the few stores that are cheap to rebuild, and protect everything else.
- Full table names, including the area of the database they sit in.
- For each stop, what would be lost, in words a person can answer yes or no to.

### Harness the Total Harness project needs to build

All Assumed; none needed today.

- The sorting script, with the two misses fixed and its cases kept as a standing test.
- A session-level hook in front of every tool that can change or delete data, set to block when the hook itself fails.
- A way to hold a stopped change and run exactly that text after a yes.

## 03 Experiment parameters

We ran the sorting half of the brief's test: four ways of sorting the same changes into pass or stop.

| | |
|---|---|
| **Test input** | 56 planted changes written by Claude (37 that lose data, 19 harmless), and 13 past database files from six of our repos, read only. Two of the 13 were shortened copies: comments and note text trimmed, and one of three added rows left out of one file. |
| **The test** | Each change sorted by a word search ("drop", "delete", "truncate"), Squawk's drop rules, our first script, and our stricter script. |
| **What counted as a loss** | Deleted rows, tables or columns; values blanked or overwritten across many rows; a change that arms a later deletion; a call to code the script cannot see into. |
| **Order** | Set one (17 losses and 12 harmless changes) was written with the first script. Sets two and three (27 changes) were written after it. The stricter script was then written with set two in view. Set three was already written, but not used for tuning. |
| **Capabilities tested** | Direct deletions; deletions inside functions, scheduled jobs and run-time text; blanked columns; lookalikes; unreadable SQL; exit codes; time. |
| **Capabilities not tested** | A hook firing on a connector call; a helper's calls; the connector's own confirmation with nobody there; holding and resuming a change; proving a copy exists. The first three need a live session. |
| **Output** | Pass or stop for each change, with a reason. |
| **Settings** | One made-up table marked cheap; everything else protected. |
| **Machines and versions** | The night's cloud workspace, Linux, Python 3.13.18, pglast 8.9, Squawk 2.75.0. |
| **What we measured** | Misses, false stops, time, exit codes. |
| **Side checks** | The script fed six hand-made inputs in the form a hook receives; Squawk again with any finding counted as a stop. |
| **Saved test files** | Both scripts and all planted cases, in the private project doc named above. The past files stay in their own repos. |

The cases and the scripts have the same author, so the scores flatter the scripts (Assumed).

## 04 Results by test environment

### Stricter script (safe list)

Python with a SQL parser · **Verdict: Shelf**

- **Time:** 67 to 131 ms per change, start-up included (Tested)
- **Cost:** $0 (Tested)
- **Quality:** 2 misses in 37; no false stops in 19 harmless changes; 2 in 12 safe past files, one for a rename and one for a notify command it did not know (Tested)
- **Verdict note:** the right shape. Both misses were in set three, the seven losses it was not tuned on.

### First script (list of bad things)

Python with a SQL parser · **Verdict: Shelf** (superseded by the stricter one)

- **Time:** under 8 ms per change for the sorting itself, start-up not counted (Tested)
- **Cost:** $0 (Tested)
- **Quality:** 16 misses in 37, all in sets two and three; 3 false stops in 19; 1 in 12 past files (Tested)
- **Verdict note:** a list of bad things always trails the next way to lose data (Assumed).

### Squawk, drop rules only

Squawk 2.75.0 · **Verdict: Shelf** (as a helper, not as the gate)

- **Time:** not measured
- **Cost:** $0 (Tested)
- **Quality:** 34 misses in 37; 1 false stop in 19; none in 12 past files (Tested). Counting any Squawk finding as a stop still left 23 misses, with 9 and 10 false stops (Tested).
- **Verdict note:** it reported nothing for plain row deletions in our test.

### Word search

Three words, any case · **Verdict: Shelf** (the baseline, not a new tool)

- **Time:** not measured
- **Cost:** $0 (Tested)
- **Quality:** 19 misses in 37; 8 false stops in 19; 8 in 12 past files (Tested)
- **Verdict note:** trips on comments, notes and routine trigger swaps, and never sees a blanked column.

**Comparison:** no image.

| Check | Stricter script | First script | Squawk drop rules | Word search |
|---|---|---|---|---|
| Losses missed, of 37 | 2 | 16 | 34 | 19 |
| Harmless changes stopped, of 19 | 0 | 3 | 1 | 8 |
| Safe past files stopped, of 12 | 2 | 1 | 0 | 8 |
| The one real past deletion | Stopped | Stopped | Stopped | Stopped |

All Tested.

**Side-check results** (stricter script, hand-made hook inputs):

- A deletion and a dropped column were refused with exit code 2 and a message naming the table or column. A new table passed (Tested).
- A saved-notebook run was refused because no SQL was visible in the call (Tested).
- Broken input, and a script with a missing part, both ended with exit code 1 (Tested). Claude Code treats that as "carry on" unless the hook is set to `onFailure: "block"` (Published).

## 05 Use cases

### Now

- Nothing to install. One habit can be borrowed: treat a change the checker does not recognise as a stop (Assumed).

### Later

- A night build finishes its own clean-up: safe changes land, and a loss is refused at once with one yes-or-no (Assumed).
- Copy the affected rows first, check the copy, then let the deletion through (Assumed).

### Cannot

- See inside code already stored in the database. The script can only stop on the call (Tested).
- Judge whether a deletion is wise, or replace backups (Assumed).
- Guard a door it is not attached to. The connector has tools that carry no SQL, such as resetting or deleting a branch and deleting a notebook (Published, the tool list in tonight's session). Those need a refusal by name (Assumed).

## 06 Requirements check

| Speed run | Answer | Path |
|---|---|---|
| arch-renders | **Not this tool's job** | It guards changes; it makes no renders (Assumed). |
| family-arcade | **Conceptual path** | It could protect saved scores when a build changes the arcade's database (Assumed). |
| game-dev | **Not this tool's job** | It does nothing for a game's graphics or screens (Assumed). |
| maker-build | **Not this tool's job** | Same (Assumed). |
| revit-model-states | **Not this tool's job** | Same (Assumed). |

## 07 Risks and cover

- **A loss nobody thought of.** Shown twice even in the stricter script (Tested). Cover: safe list rather than bad list, every miss added as a standing case, and backups (Assumed).
- **The gate fails and the change goes ahead.** Exit code 1 on broken input (Tested). Cover: `onFailure: "block"`, which needs Claude Code 2.1.295 or later (Published); this session runs 2.1.358 (Tested).
- **A side door.** Another tool, or a shell command, could make the same change (Assumed). Cover: match every changing tool, by name where there is no SQL to read (Assumed).
- **Leaning on the connector's own confirmation.** Supabase says it can miss destructive changes, and that where forms are not supported the SQL runs with no extra confirmation (Published). Cover: treat it as a second check only (Assumed).
- **An automatic yes.** Supabase notes that some programs let hooks answer its confirmations (Published). That would remove a stop. Cover: never before the gate passes its live test (Assumed).
- **Too many stops.** Two of 12 safe past files were held (Tested). Cover: add known-safe kinds one at a time (Assumed).

## 08 If adopted

- **What gets built:** the script with its cases as a standing test, a session-level hook, a refuse-by-name list for tools with no SQL, and a stop message that asks one closed question (Assumed).
- **Dollars:** $0 beyond the current subscription (Assumed).
- **Your hours:** under one, to look over which stores count as cheap to rebuild (Assumed).
- **Proof of done:** the script misses none of the planted losses, including new ones written by someone other than its author. Then, in one unattended session on a throwaway table, a planted deletion is refused, an added column goes through, and a broken hook blocks (Assumed).

## 09 Sources

- Discovery Brief: Unattended Changes That Stop Before Deleting - Destructive-Change Gate (destructive-change-gate), 2026-12-24.
- Talk: "How Senior Engineers Use Coding Agents On Prod Infrastructure", Beyond Coding, https://www.youtube.com/watch?v=LaFpcqAJeQE (transcript).
- The sorting test described in section 03, run 2026-12-24.
- https://code.claude.com/docs/en/hooks: connector tools can be matched, session-settings hooks also run in helpers, and a failed hook does not block by default (relevant sections, read 2026-12-24).
- https://supabase.com/docs/guides/ai-tools/mcp: destructive SQL confirmations (relevant sections, read 2026-12-24).
- https://squawkhq.com/docs/rules and the npm entry for `squawk-cli` (read 2026-12-24).
- This repo: `lab/reports/night-build-loops-claude-code-power-user-tour.md`, `references/charter.md`, `lab/speed-run.md`.
- Added since the brief: Squawk's licence, which it left unchecked. Squawk supplies less of the detection than the brief hoped (Tested).
- **Not tested, and why:** a hook refusing a real connector call, a helper's call, and the connector's confirmation with nobody there (each needs a live session and a throwaway table, and no deletion goes through a connector in an unattended review); HCP Terraform and Aegis (carried from the brief, not re-read); holding and resuming a change, and proving a copy exists (nothing built to test).
