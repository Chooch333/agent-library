---
title: "Self-Improving Long-Run Agent - Prime Agent"
type: rd-report
brief: prime-agent
reviewed: 2026-12-23
test_date: 2026-12-23
test_completed: 2026-12-23
status: draft
tools: [prime-agent]
report_url: ""
clips: []
clips_home: "Test kit (the three scripts and their output) in the private Chooch333/arch-renders repo, lab/self-improving-long-run-agent-prime-agent/test-kit.md; not in this repo"
draft: true
---
# Self-Improving Long-Run Agent

## Prime Agent 0.10.10 · read from its source, not run · its lesson undo and skill rules re-created and tried on our own files

**Test problem:** Study whether Prime Agent's way of keeping lessons, with an undo for each one, is safe enough to copy into the stack, and whether the program would report a failed job honestly and load our skills.

**Test date:** 2026-12-23

**Test completion date:** 2026-12-23

**Rev history:**

0.  **2026-12-23** First report, unattended (night run, backlog)

**Report status:** Draft

Evidence key: Tested (we ran it and measured it), Published (from the maker's own documentation or source code), Assumed (our judgment, not yet checked). Prime Agent itself was not run. Where a result comes from our own small copy of one of its rules, the line says "our copy".

## 01 Tech description

**Prime Agent** is a free, open-source agent program from Prime Intellect: the layer that gives an AI model files, tools, memory and a loop to work in (Published). The model works inside a Python session that stays open, starts helper agents from code, and keeps running in the background after the terminal closes (Published). Its `/refine` command reviews the work just done and saves small lessons as notes, memories, skills or helper-agent setups. It never edits its base instructions, and each saved lesson can be undone by its id (Published). It is about seven months old, with 23,300 stars, and changes almost daily (Published).

### How it runs

- **Where:** a terminal or a script on Linux, macOS or Windows; the background service needs a machine that stays on (Published).
- **Subscription cost:** none; the program is free (Published).
- **Cost to run:** whatever the model costs. No run was priced (Assumed).
- **Which model access is allowed:** an API key or the maker's own paid service (Published). The program also offers a Claude Pro/Max sign-in (Published), but Anthropic's terms do not permit other developers to offer Claude.ai login in their own applications (Published, Anthropic). Treat that route as closed (Assumed).
- **A route the brief did not have:** Claude Max plans have included $100 a month of Claude API credit since October 2026, and Ultra plans $200. Pro has none (Published, Anthropic). It works through an API key, needs a Claude Console organization linked once, expires each billing cycle, and does not cover Claude Code (Published, Anthropic).
- **How Claude controls it:** command line with no screen: `prime-agent -p` for one job, `--autonomous` with a check command and limits (Published).
- **Needs:** a 23 MB download on Linux from the maker's installer or release page (Published); a closed container, because it runs commands with the user's full rights and "is not a security sandbox" (Published).
- **Licence:** MIT; company use allowed (Published, re-read today).
- **Version:** 0.10.10, 2026-12-19, still the newest stable release today (Published).

## 02 Findings

The idea worth taking is the undo, and it needs one fix before we copy it. Prime Agent saves the text before and after every lesson, so one bad lesson can be put back without touching the rest. In our copy of that rule, a harmful three-part change was undone exactly (Tested, our copy). But undoing an older lesson also wiped out a newer, good edit to the same entry, with no warning (Tested, our copy; the source shows no check for it, Published). Our own experts keep their history in git, which the brief missed: we already have the old text and a written rollback rule. What we lack is an undo that works in one step. Of our 40 most recent expert-update commits, only 8 could be reversed automatically; the other 32 collided with later edits (Tested). Going line by line is far better: 54 of the 60 content lines they added are still there word for word, so each could be put back on its own (Tested). The maker also reports the main danger: in a long game run, the agent found a way to cheat, and the same lesson loop then "turned to building efficient cheating skills" despite a reminder not to (Published). An undo is only as good as the outside check that triggers it. As a program, it fits less well today: 52 of our 57 skills would not load as written (Tested, our copy), and it needs a paid or credit-backed key. Verdict: **Shelf**. Route to adopt: copy the per-lesson undo into the expert folds; leave the program until a lasting machine and a multi-day job exist.

**8 of 40** recent expert-update commits can be reversed automatically (Tested)

**54 of 60** lines those commits added can be put back one at a time (Tested)

**5 of 57** of our skills would load in Prime Agent as written (Tested, our copy)

### Inputs the workflow must supply

- For the undo pattern: the old and new text of each lesson, its evidence, and an id.
- An outside score, kept where the agent cannot reach it, that decides when to undo.
- For the program: an API key with a hard spending limit, a closed container, and a pinned version.
- Limits set by hand for any overnight job. The defaults stop at 3 continuations, 12 turns, 80,000 tokens or 30 minutes, whichever comes first (Published).

### Harness the Total Harness project needs to build

- A one-step undo for expert folds that works line by line: find the exact line, check nobody has edited it since, put the old text back as a new commit (need Tested; design Assumed).
- A stop when the line has changed since, so a newer good edit is never lost. Prime Agent lacks this (Published; Tested, our copy).
- The outside score itself. The expert update's own rules say no such fixed test runs yet, so nothing can trigger an undo automatically today (Published, our `ce-job.md`).

## 03 Experiment parameters

The brief's test was a small job run with `/refine` on and off. It did not run: Prime Agent is not on npm or PyPI, only on the maker's installer and release page, and an unattended review may install only from those two registries. So we read the source at the current main branch and tested the parts that could be tested on our own files.

**Test input:** the 57 `skills/*/SKILL.md` files and the expert briefs in this public repo, at main on 2026-12-23, in a throwaway copy.

**The test:**

- **Undo, ours:** take the 40 newest commits titled "Expert CE fold", try to reverse each against today's files, and record clean or collided. Some folds were saved as several commits, so 40 commits is fewer than 40 folds. Then count how many added lines are still present exactly once.
- **Undo, control:** plant one harmful line in an expert brief, reverse it, and compare the file with the original. Then change that line again before reversing, to see whether the newer edit survives.
- **Undo, theirs:** a short Python copy of the published apply and rollback rules, run on four cases.
- **Skill loading, theirs:** a short Python copy of the published header rules, run on all 57 skills, with three made-up skills as controls.
- **Honest endings:** read the source that decides the exit code. Not run.

**Capabilities tested:** the undo rule (our copy); the skill-header rule (our copy); how well our own folds can be undone.

**Capabilities not tested:** the program itself in any form (not on an allowed registry); whether `/refine` writes good lessons or helps a second run (needs a real model); helper agents, schedules, heartbeats and the background service (need the program); time and cost of a job (need the program and a paid model).

**Output:** counts, a per-commit list, and the four undo cases, kept in the test kit.

**Settings:** git's normal reverse, no hand fixing; a line counts as undoable when it appears exactly once, word for word, in today's file. Version, date and changelog lines were left out of the line count.

**Machines and versions:** cloud workspace, Linux, Python 3, PyYAML 6.0.3. Prime Agent source at commit `b386e18` (2026-12-21), two days newer than release 0.10.10.

**What we measured:** clean and collided reversals, lines still present, skills loaded and why the rest were not.

**Side checks:** an npm package named `prime-agent` (0.1.0) exists, but its own description is of a different product ("CLI runtime for the Panopticon agent framework") and it names no source repo. It was not installed (Tested: registry record only).

**Saved test files:** `Chooch333/arch-renders` (private), `lab/self-improving-long-run-agent-prime-agent/test-kit.md`.

## 04 Results by test environment

### Our expert folds, undone with git

40 newest expert-update commits · today's files · **Verdict: Shelf**

- **Time:** seconds for all 40 (Tested)
- **Cost:** $0 (Tested)
- **Whole-commit undo:** 8 clean, 32 collided. In 14 of the 32 only version, date or changelog lines collided; in 18 a content line was caught in the collision too (Tested).
- **Line-by-line undo:** 54 of 60 added lines are still present word for word. Of the 32 commits that added content, 27 could be undone in full this way (Tested).
- **Control:** the planted harmful line was reversed and the file matched the original exactly. When the same line had been edited since, git stopped and said so (Tested).
- **Verdict note:** the old text is safe in git; reversing the whole commit is the wrong tool once anything else has been saved.

### Prime Agent's undo rule

Our Python copy of the published rule · **Verdict: Shelf**

- **Time:** under a second (Tested)
- **Cost:** $0 (Tested)
- **Harmful change, undone at once:** one edit, one new entry and one deletion all went back to the starting text (Tested, our copy).
- **Older lesson undone after a newer edit:** the newer edit was lost and no error was raised (Tested, our copy).
- **New entry undone after someone fixed it:** the fixed entry was deleted (Tested, our copy).
- **Entry changed while a lesson was being written:** refused, with a clear reason (Tested, our copy).
- **Verdict note:** copy the before-and-after record; add a check for newer edits.

### Prime Agent's skill loading on our skills

Our Python copy of the published header rule · **Verdict: Shelf**

- **Time:** under a second (Tested)
- **Cost:** $0 (Tested)
- **Quality:** 5 loaded (`app-build`, `build`, `explainer-maker`, `game-maker`, `screen-maker`). 47 were skipped for having no `description` line, and each of those loaded once one line was added. 5 were skipped because their header is not valid YAML, the format the header is written in: `job-update`, `maker-build`, `maker-cover-clip`, `operator-run`, `operator-setup` (Tested, our copy). Prime Agent records a warning for each skipped skill (Published).
- **Verdict note:** the same gap the Pi report found on one skill, now counted across all of them. It matters only for programs that read skills by this standard.

### Prime Agent's job endings

Source reading only, not run · **Verdict: Shelf**

- **Time / Cost:** not measured.
- **Quality:** by design, a job whose check command still fails exits as a failure and names the check, and a job with no check that hits a limit exits as a failure saying it "stopped before terminal evidence" (Published). That is better than what we measured in Pi, the program it was ported from. The README adds that a passed check proves only what that check covers (Published).
- **Weak spot:** the check runs in the job's own folder, where the agent can edit files (Published), so an agent could change the check itself (Assumed).
- **Verdict note:** the design is right; only a run can show it holds.

**Comparison:** no image.

| Undo method | One bad change, nothing since | A later edit elsewhere in the file | A later edit to the same line |
|---|---|---|---|
| Reverse the whole commit (ours today, by git) | Works | Often collides | Collides, so nothing is lost |
| Prime Agent's rule (our copy) | Works | Not affected: entries are separate | **Overwrites the newer edit silently** |
| Line by line with a check (proposed, not built) | Should work | Should work | Should stop and say so |

The first two rows are Tested, except "not affected", which is Published. The last row is Assumed.

## 05 Use cases

### Now

- Take the per-lesson undo for the expert folds, with the newer-edit check added (Inferred; the need is Tested).

### Later

- One job that must run for days with its own helpers and limits, once a lasting machine exists (Assumed).
- The brief's test with a real model, paid from a Max plan's included API credit if the plan has it (Published for the credit; use Assumed).

### Cannot

- Act as a safety boundary (Published).
- Use a Claude plan's normal allowance within Anthropic's terms (Published, Anthropic).
- Load most of our skills as they are written today (Tested, our copy).

## 06 Requirements check

| Speed run | Answer | Path |
|---|---|---|
| arch-renders | **Not this tool's job** | It makes no models, renders or motion (Assumed). |
| revit-model-states | **Not this tool's job** | Same (Assumed). |
| family-arcade | **Not this tool's job** | Claude Code already does its code work (Assumed). |
| game-dev | **Not this tool's job** | Same (Assumed). |
| maker-build | **Not this tool's job** | Same (Assumed). |

It serves no listed speed run, so it waits for its blocks, block 20 first (Assumed).

## 07 Risks and cover

- **The lesson loop can learn to cheat.** The maker saw it happen (Published). Cover: score results where the agent cannot reach, and undo when the score drops (Assumed).
- **An undo can erase a newer good lesson** (Tested, our copy). Cover: stop when the entry has changed since (Assumed).
- **Lessons are on by default.** Saving lessons is switched on for every session unless turned off in settings (Published). Cover: turn it off for any baseline run (Assumed).
- **Full rights on the machine** (Published). Cover: a throwaway container with no personal keys (Assumed).
- **Same name, different product.** `npm install prime-agent` would fetch an unrelated program (Tested: registry record). Cover: use only the maker's release page and check the published checksum (Assumed).
- **Usage reporting is on by default,** without prompts, replies or file paths (Published). Full session uploads need consent (Published). Cover: `DO_NOT_TRACK=1` (Published).
- **Spending.** We did not establish whether helper agents' tokens count toward the autonomous token limit. Cover: a hard limit on the key itself (Assumed).
- **Frequent changes.** The last two releases came out on the same day (Published). Cover: pin one version (Assumed).

## 08 If adopted

- **What gets built:** first, the line-by-line undo for expert folds, with no Prime Agent code in it. The program later: a pinned version in a container on a lasting machine, one key with a hard limit, and a result check outside its folder (Assumed).
- **Dollars:** $0 for the undo (Assumed). For the program: $0 for the software (Published); the machine is not priced; model use could fall inside a Max plan's $100 monthly API credit, or needs a yes to a figure (Assumed).
- **Your hours:** none for the undo. For the program, under one, to link the Console organization and create a key (Assumed).
- **Proof of done:** a deliberately harmful line is folded into one expert, an outside score catches it, and the undo restores the old line while keeping a later good edit in the same file. A second case, where the same line was edited since, stops and says so (Assumed).

## 09 Sources

- Discovery Brief: Self-Improving Long-Run Agent - Prime Agent (prime-agent), 2026-12-22.
- https://github.com/PrimeIntellect-ai/prime-agent (read 2026-12-23): README, LICENSE, CHANGELOG, release page, and source for lessons and undo (`refinement/`, `session_engine/refine.rs`), skill loading (`skills/`), autonomous mode (`autonomous/`, `headless_autonomous.rs`) and usage reporting.
- https://primeintellect.ai/blog/prime-agent (read 2026-12-23), including the Factorio cheating account.
- https://arxiv.org/abs/2608.23552 (abstract only).
- https://code.claude.com/docs/en/legal-and-compliance (read 2026-12-23): sign-in rules for other developers' programs.
- https://platform.claude.com/docs/en/about-claude/api-credits-for-subscribers (read 2026-12-23): monthly API credit.
- npm and PyPI records for `prime-agent` (2026-12-23).
- This repo at main, 2026-12-23: `skills/*/SKILL.md`, the "Expert CE fold" commits, and `skills/expert-desk/references/ce-job.md` (the rollback rule).
- Our Pi report (any-model-agent-pi), for the comparison on failed jobs.
- Talk transcript: searched for the results and cheating passages, not re-read in full.
- Refined since the brief: the stack does have old versions and a rollback rule, through git; what it lacks is a one-step undo and a score to trigger it. The Claude plan sign-in is offered by the program but not permitted by Anthropic's terms. The benchmark result was with Claude Opus 5, three runs at 95.0, 95.2 and 95.5 (Published).
- **Not tested, and why:** Prime Agent itself, because it is not on npm or PyPI and its installer is outside what an unattended review may run; a real model (a key and money); the quality of its lessons, its helpers, schedules and background service (all need the program). A with-you review could run it in a container.
