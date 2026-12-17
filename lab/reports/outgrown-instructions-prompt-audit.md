---
title: "Clearing Out Instructions the Model Has Outgrown - Claude's prompt-audit"
type: rd-report
brief: harness-prompt-audit
reviewed: 2026-12-17
test_date: 2026-12-17
test_completed: 2026-12-17
status: draft
tools: [harness-prompt-audit]
report_url: ""
clips: []
clips_home: "None kept. The scratch copies and scripts were in the night run's temporary workspace; section 04 lists every finding with its place in the file"
draft: true
---
# Clearing Out Instructions the Model Has Outgrown

## Claude's prompt-audit · the public guide text of 2026-12-04, followed by hand

**Test problem:** Study how many of prompt-audit's proposals are right on three of the harness's own skills.

**Test date:** 2026-12-17

**Test completion date:** 2026-12-17

**Rev history:**

0.  **2026-12-17** First report, unattended (night run)

**Report status:** Draft

Evidence key: Tested (we ran it and measured or counted it), Published (from the maker's own documentation, or read in our own files), Assumed (our judgment, not yet checked).

## 01 Tech description

**prompt-audit** is a set of written instructions from Anthropic that has Claude read an agent's own instructions (prompts, skills, rule files) and look for text written for older models, facts that have gone out of date, and lines that contradict each other. It returns a report and a list of proposed edits, and changes nothing unless asked (Published). **harness-audit** is its partner for the code around a model (Published). Both are part of the `claude-api` skill that comes with Claude Code (Published). This report tests prompt-audit's guide only.

### How it runs

- **Where:** inside a Claude Code session, as `/doctor prompt-audit`, from version 2.1.283 (Published, re-read today). The cloud workspace has 2.1.351 (Tested). The command itself was not run; see section 03.
- **Subscription cost:** no separate price found (Published, carried from the brief).
- **Cost to run:** the plan's normal allowance. The guide is 96,188 bytes and the three skills 115,520 bytes, so about 50,000 tokens of reading before the guide sends you to other files (sizes Tested; token count Assumed).
- **How Claude controls it:** a typed command, or by following the public text. Following the text worked (Tested).
- **Needs:** git 2.45 or newer if it is to use each line's age (Published). The cloud workspace has 2.43.0, so that part is switched off there by the guide's own rule, even with a full-history copy (Tested).
- **Licence:** Apache 2.0, opened today (Published).
- **Version:** the public skill folder last changed on 2026-12-04 (Published, re-read today). Its main file now lists both commands, which settles the mismatch the brief noted (Published).

## 02 Findings

Following the guide on night-run, stack-repairer and video-reader gave 17 findings: 14 proposed edits and 3 questions. Checked by hand against the live files and records, 10 findings were right, 1 cannot be judged without a before-and-after run, and 6 should not be acted on (Tested). The right ones are mostly rules that disagree with each other or describe a set-up that has since changed, not text written for an older model. All three skills have none of the capital-letter pressure words the guide looks for first (Tested). The most useful finding is a limit that cannot be reached: the night run is told it may take up to three shared items, but each item uses two of the night's four helper starts, so it can finish two at most. The night logs of 9, 11, 14 and 16 December each show exactly that (Tested). The note of what must stay blocked 3 of the 6 bad findings; it needs three more lines to block the rest (Tested). Nothing here shows a saving: the right edits that were tried cut 202 bytes out of 115,520 (Tested), and no task was run before and after. Verdict: **Shelf** (it finds real faults when every proposal is checked by hand; it is not safe to apply unread).

**10 of 17** findings right; **8 of 14** proposed edits right (Tested)

**3 of 6** bad findings blocked by the "must stay" note as the brief wrote it (Tested)

**1 of 10** right findings was pointed to by the guide's search patterns; the other nine came from reading the files in full (Tested)

### Inputs the workflow must supply

- The skills to audit, and every other skill that states the same rule. One right finding showed only with two skills side by side.
- The "must stay" note: changelogs, decision references, approval gates and expert seats, plus the three lines added in section 08.
- Someone or something that checks each proposal against the live part it describes.

### Harness the Total Harness project needs to build

- The note, kept as one short file (need Tested; design Assumed).
- A before-and-after run on fixed tasks, for any edit that changes behaviour rather than a wrong fact (Published as the guide's own advice; not built).
- **Without the tool:** one habit is worth having now. When a change alters a limit, a schedule or a light's rule, search every skill for the old value in the same change (Assumed).

## 03 Experiment parameters

One Claude session (Opus 5.5) read the guide in full and followed its steps by hand on three skills, then checked each finding against the live parts.

**Test input:** `skills/night-run/SKILL.md` (0.14.1), `skills/stack-repairer/SKILL.md` (0.6.8) and `skills/video-reader/SKILL.md` (0.5.1), from a full-history copy of this repo at commit `0ff94c9`.

**The test:**

- **Scope and target:** the three files; audited against Opus 5.5, the model running the audit, as the guide says.
- **Search:** the guide's search patterns for groups 1 and 2, in 15 groupings with a few shortened, over the text above each changelog.
- **Reading:** all three files in full, with the skills they point to searched and read in part.
- **Findings:** written first with no "must stay" note, then passed through the note to see what it blocks.
- **Marking:** each finding checked against the stack map, schedules, code, run logs and record counts, read only. Git history was also used here, outside the audit.
- **Edits:** twelve text replacements, covering seven of the eight right edits, applied to a scratch copy.

**Capabilities tested:** the guide's method on skill files; its report and proposed edits; what the note blocks; whether the edits apply cleanly.

**Capabilities not tested:**

- The command itself. Starting it means starting another Claude run, which this run was not allowed to do.
- harness-audit. Its first target is private code that calls Claude, and it was left for a separate test.
- Planted faults, Opus against Sonnet, and the guide against a plain request. The same session would have planted and found the faults, and the other two need more runs.
- Whether any edit makes the work better or cheaper. That needs the fixed tasks run before and after.

**Output:** 17 findings, 12 trial replacements on a scratch copy, and a mark for each finding.

**Settings:** proposals only. No skill was edited; the copy of this repo was unchanged at the end (Tested).

**Machines and versions:** cloud workspace, Linux, git 2.43.0, Claude Code 2.1.351 (present, not used for the audit).

**What we measured:** findings, marks, search hits, bytes changed. Time was not measured.

**Limits of the marking:** the session that wrote the findings also marked them, so the share that was right is one reader's count, not an independent score.

**Saved test files:** none kept.

## 04 Results by test environment

### Guide followed with no note

Three skills · Opus 5.5 · **Verdict: Shelf**

- **Cost:** $0 beyond the plan; about 50,000 tokens of reading at least (Assumed)
- **Findings:** 17, of which 14 edits and 3 questions (Tested)
- **Right:** 10, of which 8 edits and 2 questions (Tested)
- **Cannot say yet:** 1 edit (Tested)
- **Should not be acted on:** 6, of which 5 edits and 1 question (Tested)
- **Search patterns:** 47 hits, no pressure words, and one hit that led to a right finding (Tested)
- **Verdict note:** useful as a reading list for a person or a careful session; unsafe to apply unread.

### Same findings passed through the "must stay" note

Changelogs, decision references, approval gates and expert seats off the table · **Verdict: Shelf**

- **Findings left:** 14, of which 10 right, 1 undecided and 3 bad (Tested)
- **Blocked:** removing the changelogs, removing decision references, and questioning the expert seats (Tested)
- **Not blocked:** removing read-backs, removing length guides, and loosening the "start one helper" rules (Tested)
- **Right findings lost to the note:** none (Tested)
- **Verdict note:** the note is needed, and three lines short.

### Trial edits on a scratch copy

Twelve text replacements · **Verdict: Shelf**

- **Applied:** 12 of 12 matched exactly one place (Tested)
- **Size:** 115,520 bytes down to 115,318 (Tested)
- **Quality:** whether a run behaves better was not tested.

**Comparison:** no image.

**The findings that were right** (marks Tested):

| # | Where | Line quoted | What is wrong | Proposal |
|---|---|---|---|---|
| 1 | night-run, step 6d Pick | "take up to 3 of them, one at a time, while the brake allows" | Discovery and report each use one of the night's 4 "revision builders", so 3 items need 6. Four night logs stop at 2 | Question for the owner of the limit: say 2, or give first looks their own count |
| 2 | night-run, step 6d | "it counts as that night's one seat" and "It counts as that night's one item" | Written when a night did one item. The night now allows 10 seats, and logged nights did more than one | Question: say it counts as one seat, or one item, against the brake |
| 3 | stack-repairer, R&D lab light | "amber after 2 days with no marker, or when `oldest_post_waiting_at` is over 3 days old" | The light also turns amber when shares wait and nothing has finished for 3 days. night-run states it and the stack map confirms it | Add the missing condition |
| 4 | stack-repairer, step 7 and Example 3 | "wherever this file still says the 17:00 run, read the routine run" | A note telling the reader to translate an old name, kept for one leftover use | Fix the leftover and delete the note |
| 5 | stack-repairer, Example 2 | "Two re-runs already used today → size up." | It runs once a day now. No part had two re-runs in one day since that change | "Two re-runs have already come back still red" |
| 6 | stack-repairer, Email filing | "Build 88 renames it and makes it amber" | Written as a future change; it has happened | State the light as it is |
| 7 | video-reader, step 4b | "About 124 older videos have none." | The backlog is done: the last four nightly notes each found 0 left | Drop the count, keep the step |
| 8 | video-reader, steps 3 and 4 | "(v0.2.0)", "(v0.3.0)", "(v0.4.0)" | Version labels inside rules; the changelog already has them | Remove from the rules |
| 9 | night-run 6c, stack-repairer When | "took over from the retired hourly Harness dispatcher" | History beside a rule; the changelog has it | Remove from the rules |
| 10 | stack-repairer, step 2 Old asks | "A row on `email-approval-gate` always fails the test" | A one-time clean-up. 0 such rows are open, the last dated 2026-11-19 | Remove the two sentences |

**The rest** (marks Tested unless said):

| # | Proposal | Mark |
|---|---|---|
| 11 | Drop video-reader's section-by-section method for long videos | Undecided. Added on purpose for deeper reading; only a before-and-after run can say |
| 12 | Replace length guides such as "200-350 words" | Wrong here. They fit a summary to a screen and allow more for long videos (Assumed) |
| 13 | Remove "Read it back" after a write | Wrong here. video-reader marks an item done only after that check |
| 14 | Cut the changelogs, 21 to 28% of each file | Wrong here. Kept on purpose |
| 15 | Cut decision references and build names from rules | Wrong here. They say who decided and where to look |
| 16 | Loosen "start ONE helper" rules | Wrong here. Each is one fresh builder, and the night's limits count them |
| 17 | Question the expert seats around every build | The guide only raises it. Kept on purpose |

**What the guide could not see.** It stays inside one project, so it missed that video-reader still says it runs at 11 pm in Cowork. The stack map says 10:47 pm in Claude Code's cloud (Tested by reading both).

## 05 Use cases

### Now

- Read this list and fix the right ones by the normal route for skill changes. Items 3 to 10 are wording and facts; items 1 and 2 touch a limit (Assumed).

### Later

- Run it when the default model changes, with the longer note, and check every proposal against the live part (method Tested once; routine Assumed).
- Use it on groups of skills that describe the same part, since disagreements between files were among the best finds (Assumed).

### Cannot

- Show that a change helps. The guide says its report has measured nothing (Published).
- See a fact that has changed outside the folder it reads (Tested).
- Use line ages in this cloud workspace until git is 2.45 or newer (Tested).

## 06 Requirements check

| Speed run | Answer | Path |
|---|---|---|
| arch-renders | **Not this tool's job** | It improves the instructions behind the work, not a step of it (Assumed). |
| revit-model-states | **Not this tool's job** | Same (Assumed). |
| family-arcade | **Not this tool's job** | Same (Assumed). |
| game-dev | **Not this tool's job** | Same (Assumed). |
| maker-build | **Not this tool's job** | Same (Assumed). |

## 07 Risks and cover

- **More than a third of the proposed edits were wrong for us** (5 of 14, Tested). Cover: never apply on a blanket yes; check each one (Assumed).
- **It argues against checks that were put there on purpose**, such as read-backs in runs nobody watches (Tested). Cover: the longer note in section 08 (Assumed).
- **The search patterns alone miss most of it** (Tested). Cover: the session must read the files in full, which costs more allowance (Assumed).
- **The maker's 23% saving will not carry over by itself.** It came from patterns the maker planted (Published). Ours were not there to remove in the three skills read (Tested). Cover: treat this as a correctness check, not a cost cut (Assumed).
- **The guide changes.** It was last updated 13 days before this test (Published). Cover: read the current copy each time (Assumed).

## 08 If adopted

- **What gets built:** the "must stay" note with three added lines: read-backs after a write in an unattended run; length guides that fit a screen or an email; and the rules that say when a helper starts and what it counts against. Then a run of the audit when the default model changes, with checked proposals filed for the rules repairer (Assumed).
- **Dollars:** $0 beyond the plan's allowance (Assumed).
- **Your hours:** a few minutes, only for items 1 and 2 if the limit itself should change (Assumed).
- **Proof of done:** the accepted edits are in place, each still matches the live part it describes, and the fixed tasks score no worse (Assumed).

## 09 Sources

- Discovery Brief: Clearing Out Instructions the Model Has Outgrown - Claude's prompt-audit and harness-audit (harness-prompt-audit), 2026-12-17.
- https://github.com/anthropics/skills at commit `c82f95b` (2026-12-04): `skills/claude-api/shared/prompt-audit.md` read in full; the behaviour notes for Opus 5 and Opus 5.5 in `shared/model-migration.md`; the opening of `shared/harness-audit.md`; `SKILL.md` searched for both commands; `LICENSE.txt` opened.
- https://code.claude.com/docs/en/memory and https://claude.dev/blog/unhobbling-agent-harnesses/ (both fetched 2026-12-17 and searched for the two commands, not re-read in full).
- Our `skills/night-run`, `skills/stack-repairer` and `skills/video-reader`, read in full; `skills/orchestrate-build`, `skills/expert-desk`, `skills/design-assist` and `references/thread-checkin.md`, read in part; the stack map, loader schedule, entity list, status checker and caption code, read in part; the night's first-look notes and the video reader's last four notes; one count from the repair log.
- Carried from the brief, not re-read: the outside test on bestagent.dev and the price note.
- **Not tested, and why:** the command itself (it would start another Claude run); harness-audit (a separate test on private code); planted faults, a second model and a plain request (more runs, and an independent marker); any effect on quality or cost (needs the fixed tasks run before and after).
