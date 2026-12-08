---
title: "Attention-Paced Building - Workshop Before the Software Factory"
type: rd-report
brief: workshop-before-factory
reviewed: 2026-12-08
test_date: 2026-12-08
test_completed: 2026-12-08
status: draft
tools: [workshop-before-factory]
report_url: ""
clips: []
clips_home: "Private lab outputs folder, lab-outputs/attention-paced-building-workshop-first/ (skill-activity.csv: commit days per skill from the GitHub API); not in this repo"
draft: true
---
# Attention-Paced Building

## Workshop before the software factory (Armin Ronacher's practice) · talk of Nov 2026, checked against agent-library as of 2026-12-08

**Test problem:** Measure the harness's own version of the talk's key number, parts started against parts kept up, and check which of the talk's six conclusions agent-library's skills already follow.

**Rev history:** 0 · 2026-12-08 · First report, unattended catch-up

**Report status:** Draft

Evidence key: Tested (we ran it and measured it), Published (from the maker's own documentation), Assumed (our judgment, not yet checked).

## 01 Tech description

A practice from Armin Ronacher (Earendil, which works on the Pi coding agent). From a year of his own agent sessions: the agent harness did not change but did far more as models improved; his corrections fell; the 90th-percentile task ran 14 minutes or more instead of 2.5; his prompts a day stayed flat while agent time grew many-fold; and of 141 repositories started in a year he kept up 10–15. His conclusions: human attention is the limit; know when to push back on an agent that is rewarded only for finishing; stay within your understanding (at about 70% of a task, have the agent write a short summary and an HTML page before it verifies); use few dependencies but keep to shared standards and work with others; aim for excellent software; and build harnesses for durable agents that suspend and resume, "code mode" scripts that call many tools at once, and cheap classifier models at branch points (Published, talk transcript via the brief). It is a talk from November 2026, said once here.

### How it runs

- **Where:** in how the harness is set up and paced: skills, the night run, the Inspector (Tested, files read).
- **Subscription cost:** none (Published, brief).
- **Cost to run:** $0 (Assumed).
- **How Claude controls it:** skill edits through Build Briefs, and a count read from GitHub (Tested for the count).
- **What it needs:** commit history per part, which GitHub keeps (Tested).

## 02 Findings

The harness shows the same shape the talk describes. Of agent-library's 54 skills, 15 were changed on more than five separate days in the last 60 days, and only 4 in the last 30 (expert-desk, night-run, stack-repairer, team-builder); 21 have not been changed in 30 days, all last touched on the same day in October, most of them plan-review, design and release skills reshaped from an imported set. That is close to his 10–15 kept up, though an untouched skill may simply work and need nothing. Read against the six conclusions, the harness already follows three (attention as the limit, few dependencies, shared plain formats), partly follows two (staying within understanding, durable runs) and misses one (code mode and cheap classifiers at branch points). Its answer to "know when to push back" differs on purpose: Charles judges by use, not by reading code, and the step-in scorer counts each time he had to correct a chat, which is the talk's corrections graph, already kept. Verdict: **Shelf**, unchanged; come back by adding the started-vs-kept-up count to the Inspector's walk and reading the 21 untouched skills once.

**4 of 54** skills changed on more than five days in the last 30 days; 15 of 54 in the last 60 (Tested)

**21 of 54** skills untouched for 30 days or more (Tested)

**3 / 2 / 1** of the six conclusions followed / partly / missed (Tested, files read)

### The six conclusions, checked today

| Conclusion | Followed? | What the files show |
|---|---|---|
| 1 Attention is the limit | Yes | Agent and cloud sessions run as autonomously as possible and he reviews results by use (`references/charter.md` items 1–3); every leftover ends as one clear choice or is closed (charter item 19; `references/thread-checkin.md`); the step-in scorer counts his corrections weekly (`skills/step-in-scorer`). |
| 2 Know when to push back | Different by design | Charles judges by using the result, not the code (charter item 3), and the after-build review gate was removed (`skills/build`, "Succeeded means done"). Pushback comes from experts seated on each night build (`skills/night-run` step 5a), not from him. |
| 3 Stay within your understanding | Partly | Briefs and R&D reports are written as plain pages before and after (`skills/design-assist/references/brief-artifact-style.md`; `skills/tech-review`); builds close with a done receipt (`skills/build`). No summary page is made mid-build, before verifying, as the talk does. |
| 4 Few dependencies, shared formats | Yes | Games use only the arcade kit's Three.js, no other libraries (`experts/coding/BRIEF.md` Our way 11); libraries must be maintained and typed (Our way 3); the lab and knowledge pages are plain Markdown with YAML (`lab/README.md`). |
| 5 Durable agents | Partly | The night run resumes an interrupted build and an unfinished seat step on a later night (`skills/night-run` steps 1 and 1b); nothing suspends and resumes mid-task. |
| 6 Code mode, cheap classifiers | No | No skill has an agent write a script that calls many tools at once, and no small model is used at branch points (search of skills; see the agent-usage habits row for model choice). |

### Inputs the workflow must supply

- Commit history per part (GitHub keeps it).
- A rule for "kept up": changed on more than five days in a window, as the talk counts it.

### Harness the Total Harness project needs to build

- A monthly started-vs-kept-up count in the Inspector's walk, with each untouched part kept, merged or retired.
- If adopted: a short summary page written by long builds before they verify.

## 03 Experiment parameters

We counted, for each agent-library skill, the separate days its folder was changed, and read the skills against the talk's conclusions.

**Test input:** the 54 folders under `skills/` in Chooch333/agent-library; their commit dates from the GitHub API (1,215 commits in all, read-only); the skill and reference files named in section 02 (Tested).

**The test:** for each skill, the first and last commit date on its path and the number of distinct days changed in the last 30 and 60 days; "kept up" means more than five days, the talk's own test.

**Capabilities tested:** the started-vs-kept-up count; conclusions 1–6 against the files.

**Not tested:** the same count for Charles's other repos (one repo was enough to see the shape); the talk's session numbers (corrections, task length) for the harness, because claude.ai chat history is not reachable from this workspace; code mode and durable agents (nothing to run them on here).

**Output:** `skill-activity.csv`, one row per skill.

**Settings:** windows end 2026-12-08. The API lists commits by path and does not follow folder moves, so first dates for skills moved in mid-October start then; a change made to every skill at once counts as a day for each.

**Machines:** the chat workspace (Python 3, GitHub CLI).

**What we measured:** skills kept up in 30 and 60 days; skills untouched for 30 days.

**Side checks:** Pi's own description read on the speaker's blog.

**Saved test files:** lab-outputs/attention-paced-building-workshop-first/skill-activity.csv, private, not in this repo.

## 04 Results by test environment

### agent-library skills and their history

54 skills · 1,215 commits · **Verdict: Shelf**

- **Time:** about 2 minutes of API reads and a 10-line count (Tested)
- **Cost:** \$0
- **Quality:** Kept up (more than five days changed): 4 in 30 days, 15 in 60. Untouched for 30 days: 21, all last changed the same October day. Three of six conclusions followed, two partly, one missed (Tested).
- **Verdict:** Shelf
- **Verdict note:** The harness already measures his corrections and limits its dependencies. Come back when the count runs monthly in the Inspector's walk and the 21 untouched skills have each been kept, merged or retired once.

## 05 Use cases

### Now

- Read the 21 untouched skills once: keep, merge or retire (Tested list; Assumed use).

### Later

- A monthly started-vs-kept-up count for skills and repos (Assumed).
- A short summary page before verifying in long night builds (Assumed).
- Code-mode steps for batch jobs, such as sorting many shared posts in one script (Assumed).

### Cannot

- Pace the models themselves (Assumed).
- Run Pi's own extensions inside claude.ai (Published / Assumed).

## 06 Requirements check (family-arcade speed run)

| Requirement | Answer | Path |
|---|---|---|
| One-shot games, Launch | **Yes in concept** | The arcade starts many small games; the count says which are played and kept up (Assumed). |
| Kids' feedback rounds | **Yes, already** | The kids' feedback is the "push back" step (Assumed). |

arch-renders and game-dev: not this tool's job.

## 07 Risks and cover

- **A quiet part is mistaken for an abandoned one.** Cover: read before retiring (Assumed).
- **The count is skewed by bulk edits and folder moves** (Tested: one October day touched 21 skills). Cover: count days, not commits, and note bulk days.
- **Summaries cost attention too.** Cover: one page per long build (Assumed).

## 08 If adopted

- **What gets built:** the monthly count in the Inspector's walk; one summary page per long build before it verifies.
- **Dollars:** \$0.
- **Your hours:** a few minutes a month (Assumed).
- **Proof of done:** every untouched part has a keep, merge or retire decision within a month of the first count.

------------------------------------------------------------------------

## 09 Sources

- Discovery Brief: Attention-Paced Building - Workshop Before the Software Factory (workshop-before-factory), 2026-12-08.
- Talk: "Build the Workshop Before the Software Factory — Armin Ronacher, Earendil", https://www.youtube.com/watch?v=JNexz3Tbiu8 (transcript).
- [Ronacher's Pi audit, AI Weekly](https://aiweekly.co/alerts/ronachers-pi-audit-human-attention-caps-ai-code-gains), 2026-11-26; [Pi, Armin Ronacher's blog](https://lucumr.pocoo.org/2026/1/31/pi/).
- GitHub API commit lists for agent-library `skills/*`, read 2026-12-08.
- agent-library files named in section 02 (read 2026-12-08).
