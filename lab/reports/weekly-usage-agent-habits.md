---
title: "Making the Weekly Usage Last - Eight Agent Usage Habits"
type: rd-report
brief: agent-usage-habits
reviewed: 2026-12-08
test_date: 2026-12-08
test_completed: 2026-12-08
status: draft
tools: [agent-usage-habits]
report_url: ""
clips: []
clips_home: "Private lab outputs folder, lab-outputs/weekly-usage-agent-habits/ (shelf-index.md, brief-later-cannot.md and the two scripts that built them); not in this repo"
draft: true
---
# Making the Weekly Usage Last

## Eight agent usage habits · technique, checked against agent-library as of 2026-12-08

**Test problem:** Check which of the eight habits the Claude-run parts of the harness already follow, by reading their own skill files, and measure the one saving that can be measured without spending usage: a one-file shelf index in place of reading every shelf row and brief.

**Rev history:** 0 · 2026-12-08 · First report, unattended catch-up

**Report status:** Draft

Evidence key: Tested (we ran it and measured it), Published (from the maker's own documentation), Assumed (our judgment, not yet checked).

## 01 Tech description

A technique, not a product: eight habits that make an agent plan's weekly usage pool last longer. Wake only when something changed; research once and share the file; load only the skills a job needs; start a fresh agent instead of carrying a long thread; use built-in search instead of clicking through a browser; use a lighter model for routine work; read pages as text, not pictures; put several asks in one message (Published, the shared post's list, via the brief). The reason they work: every reply re-reads everything the agent carries, and usage is counted in tokens (a word or part of a word) read and written (Published, Claude Code cost page, read today).

The post that lists them is a promoter's summary of a guide nobody has seen; its "lasts the whole week" claim is shown nowhere (Published, via the brief).

### How it runs

- **Where:** inside the runs the harness already has: the night session, its helpers and the daily Claude Code routines (Published, agent-library skills read today).
- **Subscription cost:** none beyond the existing Claude plan (Published, brief).
- **Cost to run:** $0; it changes how runs are set up, and should spend less of the plan (Assumed).
- **How Claude controls it:** by editing skill files (night-run, post-reader, video-reader, stack-repairer, tech-scout's reading list), each through a Build Brief (Assumed).
- **What it needs:** a way to see usage per run. Claude Code's `/usage` now shows a plan breakdown by skill, helper (subagent), connector and scheduled loop, with suggested fixes, and a prompt-cache line; it reads only this machine's local history (Published, cost page, read today).

## 02 Findings

Read against the skill files today, the harness follows five of the eight habits fully (shared files, skills per job, built-in search, text not pictures, whole job in one prompt) and part of habit 1. Three gaps are real and confirmed by reading: no skill in agent-library names a lighter model for any helper (0 of 54 skills); the night session re-checks up to 15 Next steps cards in its own growing session rather than in a fresh helper; and the daily routines read the 8.9 KB charter (plus, for the Video Reader, an orientation read) before they look whether anything waits, and still write a run note when nothing does. One saving could be measured for free: Tech Scout's reading list takes every shelf row (67 files, 87.7 KB) and every brief (30 files, 330.9 KB); a one-file index of the shelf fields it uses plus every brief's Later and Cannot lines comes to 50.5 KB, 12% of the 418.6 KB it reads now. What each gap costs in the weekly pool is still unmeasured, because `/usage` reads local history on the machine that ran the sessions and this workspace has none of the night runs. Verdict: **Shelf**, unchanged; the come-back is one measured week, now narrowed to three named changes.

**418.6 KB → 50.5 KB** for Tech Scout's shelf and brief reading with a one-file index, about 105,000 → 13,000 tokens at 4 characters a token (Tested for bytes; Assumed for tokens)

**0 of 54** skills name a model for any helper; every helper runs on the session's default (Tested)

**Up to 15** cards re-checked each night inside the night session itself, not in a helper (Tested, night-run step 7 read today)

### Habit by habit, checked today

| Habit | Followed? | What the files show |
|---|---|---|
| 1 Wake only on change | Partly | The hourly dispatcher was retired after starting 24 times a day with nothing due (Tested, wake skill read). Post Reader and Video Reader treat an empty queue as a legal run, but both read the charter first, the Video Reader also reads its orientation files and runs a summary backfill whatever the queue holds, and both write a Project State note every run. The Stack Repairer starts with a cheap already-ran check, then reads the charter and the red dots, and always writes a run marker (Tested). |
| 2 Shared cache | Mostly | The stack briefing and the lab shelf are shared files (Published, brief). Tech Scout reads the whole shelf and every brief each seat (Tested, its `reads:` list); a one-file index cuts that to 12% (Tested). |
| 3 Skills per agent | Yes | Skills load per job with their own `requires:` (Published, brief). AGENT.md, the routing index, is 24.3 KB (Tested). |
| 4 Fresh copy | Partly | Each build and each revision goes to a fresh helper (Tested, night-run steps 4 and 5a). Step 7's card re-check runs in the night session itself (Tested). |
| 5 Built-in search | Yes | First looks read pages as text with built-in search (Published, brief). |
| 6 Lighter model | No | No model named anywhere a helper is started (Tested, grep of skills, experts and AGENT.md). Anthropic's page says to name a small model for simple helper work (Published, read today). |
| 7 Text, not pictures | Yes | Readers read text (Published, brief). |
| 8 One message, several asks | Yes | Each helper gets the whole job in one prompt (Tested, night-run step 4). |

### Inputs the workflow must supply

- One week of `/usage` readings from the machine or cloud environment that runs the night session and routines, taken before and after the changes.
- The list of routine steps that have a check after them, so a lighter model is only used where a check would catch a worse answer.

### Harness the Total Harness project needs to build

- A shelf index file, rebuilt whenever a shelf row or brief changes, that Tech Scout reads instead of the whole shelf and briefs folder (the test script shows it takes 0.06 s).
- Night-run step 7 handed to one helper that returns only the verdicts.
- A cheap "anything waiting?" check as the very first step of Post Reader and Video Reader, before the charter is read, ending the run with no note when nothing waits.
- A named lighter model on the listed routine helper steps.

## 03 Experiment parameters

We read the harness's own skill files against the eight habits and measured one change with a script of our own; we did not run any night session or routine.

| Item | Detail |
|---|---|
| Test input | agent-library at the working tree of 2026-12-08: `skills/night-run`, `post-reader`, `video-reader`, `stack-repairer`, `wake`, `experts/tech-scout/BRIEF.md`, `lab/shelf/`, `lab/briefs/`, `references/charter.md`, `AGENT.md` |
| The test | Read and grep each file for each habit; build a one-file shelf index and a Later/Cannot extract from the briefs and compare sizes with what Tech Scout reads today |
| Capabilities tested | Habits 1, 2, 4, 6 and 8 against the files; the size saving of habit 2 for Tech Scout |
| Capabilities not tested | Usage per run and the weekly pool: not tested, because `/usage` reads only the running machine's own session history and the night runs do not run in this workspace, and a measured week needs those runs. A lighter model's output quality on routine steps: not tested, because it needs the night session itself to switch models. Habits on another provider's always-on bot: not tested, because that needs an account and a paid plan. |
| Output | `shelf-index.md` (67 rows, 27,753 bytes), `brief-later-cannot.md` (51 lines, 22,782 bytes) |
| Settings | Index fields: file, verdict, tool, come_back_when, could_unlock, stack_parts |
| Machines and versions | Cloud workspace, Python 3, Linux |
| What was measured | Bytes read by Tech Scout today against bytes with the index; count of skills naming a helper model; order of the first steps in each daily routine |
| Side checks | Re-read Anthropic's Claude Code cost page today: `/usage` breakdown by skill, helper, connector and scheduled loop; scheduled tasks and idle check-ins resend the whole conversation each time (Published) |
| Saved test files | lab-outputs/weekly-usage-agent-habits/: shelf-index.md, brief-later-cannot.md, build_index.py, brief_lines.py |

## 04 Results by test environment

### Cloud workspace, file audit and index build

- **Time:** about 20 minutes of reading; the index builds in 0.06 s (Tested)
- **Cost:** $0 (Tested)
- **Quality:** Five habits followed, three gaps found and pinned to named steps; the index keeps every field Tech Scout's rules name except each brief's full prose (Tested). Whether the index alone is enough for Tech Scout's judgments is not shown (Assumed).
- **Verdict:** Shelf
- **Verdict note:** Come back when one measured week of the night session and daily routines, with the index, the step 7 helper, the early "anything waiting?" check and a lighter model on routine steps, shows the pool lasting longer with the same work done.

## 05 Use cases

### Now

- The shelf index for Tech Scout, which needs no measurement to justify (Tested size saving).
- The three named changes, each as a small Build Brief (Assumed).

### Later

- Night-run brake and first-look cap set from measured usage instead of starting values (Assumed, from the brief).
- A setup checklist for an always-on bot on another provider, if one joins the stack (Published for that product's facts, via the brief).

### Cannot

- Prove the post's "lasts the whole week" claim; nothing shows it (Published, via the brief).
- Measure usage from this workspace for runs that happen elsewhere (Published, cost page).

## 06 Requirements check

| Speed run | Answer | Path |
|---|---|---|
| arch-renders | Not this tool's job | Leaves more of the weekly pool for its runs (Assumed). |
| family-arcade | Not this tool's job | Same (Assumed). |
| game-dev | Not this tool's job | Same (Assumed). |

## 07 Risks and cover

- **A lighter model does a routine step worse.** Cover: only steps with a check after them (Assumed).
- **The index drifts from the shelf.** Cover: rebuild it in the same commit as any shelf or brief change, and have the Stack Inspector compare dates (Assumed).
- **A fresh helper for step 7 loses what the night session knew.** Cover: the cards carry their own sources; the helper reads only what each card names (Published, night-run step 7).

## 08 If adopted

- **What gets built:** the shelf index and its rebuild step; step 7 in a helper; an early empty-queue exit for Post Reader and Video Reader; a named lighter model on listed routine steps; a weekly `/usage` reading noted on total-harness.
- **Dollars:** $0 (Assumed).
- **Charles's hours:** none (Assumed).
- **Proof of done:** two weekly `/usage` readings, before and after, with the same night runs completed and a lower share of the pool used.

## 09 Sources

- Discovery Brief: Making the Weekly Usage Last - Eight Agent Usage Habits (agent-usage-habits), 2026-12-02.
- code.claude.com/docs/en/costs, "Manage costs effectively", read 2026-12-08.
- agent-library skills/night-run/SKILL.md, skills/post-reader/SKILL.md, skills/video-reader/SKILL.md, skills/stack-repairer/SKILL.md, skills/wake/SKILL.md, experts/tech-scout/BRIEF.md, read 2026-12-08.
