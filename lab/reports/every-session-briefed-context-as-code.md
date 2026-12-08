---
title: "Every Session Starts Briefed - Context as Code (10X)"
type: rd-report
brief: context-as-code
reviewed: 2026-12-08
test_date: 2026-12-08
test_completed: 2026-12-08
status: draft
tools: [context-as-code]
report_url: ""
clips: []
clips_home: "No files kept: the test was read-only SQL over Project State plans and file listings of agent-library and chat-protocol; the queries are described in section 03"
draft: true
---
# Every Session Starts Briefed

## Context as code (10X's method: plans repo, start hook, validator) · desk review plus a read-only rule test on Project State as of 2026-12-08

**Test problem:** Check whether 10X-style cross-record rules catch plans that are "done but not really done" in the harness's own Project State, and size what an automatic start packet would hand a session against what a session is told to read today.

**Rev history:** 0 · 2026-12-08 · First report, unattended

**Report status:** Draft

Evidence key: Tested (we ran it and measured it), Published (from the maker's own documentation or the talk), Assumed (our judgment, not yet checked).

## 01 Tech description

**Context as code** is a working method shown by 10X (an AI adoption firm) on a podcast, not a product. Plans live as typed markdown files (epics, specs, conventions docs, a running work log) in a repo apart from the code. A command-line tool prints them as a short "context packet"; a **start hook** (a script the agent tool runs automatically when a session opens) hands that packet to every agent session; and `10x validate` checks every plan file against a long rule set that follows the team's steps from requirement to merged code. The demo catches a project marked complete while tasks under it were still in review (Published, talk transcript via the brief). It is one team's internal setup, shown in one demo, with no public tool, said once here.

### How it runs

- **Where:** wherever plans are kept; here, Project State's database and the agent-library files, read from the cloud workspace (Tested).
- **Subscription cost:** none; 10X's own tool is not for sale or published. A search today found no public 10X CLI; 10x.co was unreachable (Tested, fetch and search 2026-12-08).
- **Cost to run:** $0; each rule is one read-only database query (Tested).
- **How Claude controls it:** SQL through the Supabase connector, files through the GitHub connector; a start hook would be a Claude Code setting (Assumed, not set up).
- **What it needs:** read access to Project State and the repos, which the night run already has; no account or key (Tested).
- **A lookalike:** z3z1ma/10x on GitHub (MIT, 23 stars, no tie to the firm) packages the same idea as one 5,400-word instruction file and a `.10x/` records folder; it was read, not installed (Published, its README read today).

## 02 Findings

The validator half works on our own records and found something today's reads miss. Twelve cross-record rules over the 335 Project State plans returned clean on seven and flagged five. The sharpest: of 8 follow-up plans that a succeeded build's report names by id, **7 never ran** (5 abandoned, 2 still draft), so those builds read "succeeded" while a check they handed on was never done. Also: 2 plans still "running" since August with no start time, 2 abandoned plans still marked Overnight, 1 abandoned plan with no finish date, and 17 drafts older than 14 days. A first, word-based rule ("follow-up" or "not verified" in a succeeded build's report) flagged 23, but many were false ("no follow-up plan written"); the cross-record version that follows the named id is the one worth keeping. The start-packet half overlaps what the harness has: a build session is told to read about 64 KB of rules at start (AGENT.md, the charter, the Project State and check-in references, the protocol), while a packet of every open plan's status, title and repo is 2.4 KB; no repo in the account uses a session-start hook today. Verdict: **Shelf**, unchanged: the rules are proven on read, and nothing yet runs them where plans are written or picked.

**7 of 8** follow-up plans named by succeeded builds never ran (Tested)

**12 rules, 5 flagging** over 335 plans, read-only (Tested)

**2.4 KB vs ~64 KB** an open-plans packet against today's start reading (Tested, byte counts)

### Rules run, and what they found

| Rule | Flagged | Read |
|---|---|---|
| Succeeded with no done receipt, after receipts began (2026-09-23) | 0 | clean |
| Draft or queued with a finish date | 0 | clean |
| Replaced by another plan but still open | 0 | clean |
| Waiting on a plan that was abandoned or failed | 0 | clean |
| Running more than 2 days (by start time) | 0 | clean |
| Finished before it started | 0 | clean |
| Queued with no queued time | 0 | clean |
| Succeeded, and the follow-up plan its report names never ran | 7 of 8 | real: a handed-on check nobody ran |
| Running with no start time | 2 | real: stale since August |
| Abandoned but still marked Overnight | 2 | tidy-up; the line skips them |
| Abandoned with no finish date | 1 | tidy-up |
| Draft older than 14 days | 17 | the brief's "drafts never shelved" pattern, still there |
| Queued Overnight, not seated at its current revision | 2 | not an error: the night run seats these itself (step 3a) |

### Inputs the workflow must supply

- The rule set, written from the charter and the night-run and protocol rules it enforces, not a new copy.
- A consistent way for a build report to name its follow-up plan (today the id appears in several phrasings, so the rule caught 8 references; more may exist).

### Harness the Total Harness project needs to build

- A run point: the rules run where the night run picks a plan or a card is re-checked, and their hits go to the existing Next steps re-check, not to Charles directly.
- Optional, later: a start hook for one build lane that prints the open-plans packet.

## 03 Experiment parameters

We ran 12 cross-record rules over every Project State plan as one-off read-only queries, and counted the bytes a session is told to read at start against a generated open-plans packet.

**Test input:** Project State `plans` (335 rows on the test date); agent-library `AGENT.md`, `references/charter.md`, `references/project-state.md`, `references/thread-checkin.md`; chat-protocol `PROTOCOL.md` (Tested).

**The test:** SQL `select` queries only, one per rule (table above), joining plans to plans through `replaced_by`, `after_plan_ids` and the follow-up ids found in `executor_report` (regular expression `follow-up[^.]{0,40}?\m([0-9a-f]{8})`). Packet size: `status · title · target_repo` per open plan (queued, running, blocked, draft).

**Capabilities tested:** a cross-record validator over plans; the "done but not really done" rule from the brief; start-packet size.

**Not tested:** a real start hook (changing Claude Code settings is outside a lab test); whether a packet changes how well a session works (needs paired build sessions, not a ten-minute test); 10X's own CLI and rule set (not published).

**Output:** counts per rule; no files kept.

**Settings:** read-only SQL through the Supabase connector; file sizes from GitHub listings.

**Machines:** the night run's cloud workspace.

**What we measured:** rows flagged per rule; false hits on a sample of 8; bytes.

**Side checks:** search of every repo in the account for `SessionStart` (none outside saved articles); fetch of 10x.co (unreachable) and z3z1ma/10x (read).

**Saved test files:** none.

## 04 Results by test environment

### Rules over Project State plans

335 plans · 12 rules · **Verdict: Shelf**

- **Time:** one query per rule, returned in seconds; not timed exactly (Tested)
- **Cost:** \$0
- **Quality:** Seven rules clean. The follow-up rule found 7 succeeded builds whose named follow-up never ran. The word-only rule was noisy (of 8 hits read, at least 3 were "no follow-up" lines), so follow the id, not the words (Tested).
- **Verdict:** Shelf
- **Verdict note:** Works on read; not yet run where plans are written or picked.

### Start packet against today's start reading

34 open plans · **Verdict: Shelf**

- **Size:** 2,389 bytes for the packet; about 64 KB of rule files a build session is told to read (Tested)
- **Cost:** \$0
- **Quality:** The packet says what is open; it does not replace the rules a session reads, so it adds to the start rather than shrinking it (Assumed).
- **Verdict:** Shelf
- **Verdict note:** Overlaps today's read-at-start; a hook is the new part and was not tried.

## 05 Use cases

### Now

- Run the follow-up rule in the night run's card re-check, so a succeeded build whose handed-on check never ran gets a card (Tested on read; Assumed for the run point).

### Later

- The other flagging rules as tidy-ups the night run or the Inspector clears (Assumed).
- A short open-plans packet printed at the start of build sessions (Assumed).

### Cannot

- Use 10X's own CLI or rule set: not published (Tested, search).
- Catch a plan that is wrong but consistent with itself (Assumed).

## 06 Requirements check

No listed speed run needs it directly: arch-renders, family-arcade and game-dev make things; this checks the record of builds behind them. **Not this tool's job** for each.

## 07 Risks and cover

- **Noisy rules teach people to ignore them.** Cover: follow ids across records, not words; the word rule was the noisy one (Tested).
- **A second rules book.** Cover: write each rule from a line of the charter or a skill and cite it (Assumed).
- **Packet bloat on every start.** Cover: list paths and counts only, as 10X's agent mode does (Published / Assumed).

## 08 If adopted

- **What gets built:** the follow-up rule and the tidy-up rules as one read-only check in the night run's card re-check; later, a start hook for one lane.
- **Dollars:** \$0.
- **Your hours:** none (Assumed).
- **Proof of done:** a month in which every succeeded build with an unrun follow-up gets a card, and no card is raised on a "no follow-up" report.

------------------------------------------------------------------------

## 09 Sources

- Discovery Brief: Every Session Starts Briefed - Context as Code (10X) (context-as-code), 2026-12-08.
- Talk: "$75M founder reveals his Agentic Engineering setup", https://www.youtube.com/watch?v=QBfXiWvM0qc (transcript).
- [z3z1ma/10x](https://github.com/z3z1ma/10x) (read 2026-12-08); 10x.co (unreachable 2026-12-08).
- Project State `plans` (read-only queries, 2026-12-08); agent-library `AGENT.md`, `references/charter.md`, `references/project-state.md`, `references/thread-checkin.md`, `skills/night-run/SKILL.md`; chat-protocol `PROTOCOL.md` (sizes read 2026-12-08).
- Not tested: a live start hook and its effect on build sessions (would change Claude Code settings and needs paired sessions), and 10X's own tool (not published).
