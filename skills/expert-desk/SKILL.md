---
name: expert-desk
version: 0.14.1
status: active
triggers: ["Expert desk: <situation or plan link> — goal: <one line> — mode: A | A.1 | B (start of a message, in any chat that can start helpers); any chat also seats experts on its own, mode B, when Charles asks for judgment that matches a call_when on the index (AGENT.md, Every chat, every message — experts)", "I need an expert in <x> / for <x> (a message that starts with it, in any chat that can start helpers)", "I need a team of experts for <x> / I need a group of experts for <x> (a message that starts with it, mid-chat included, in any chat that can start helpers)", "CE <expert>: <link or topic> (a message that starts with it, in any chat that can start helpers)", "the scheduled task \"Expert CE\" (Sunday 00:00 and 01:00 Indianapolis; its prompt fetches this file, whose CE job section opens references/ce-job.md)"]
dependencies: [team-builder]
owner: Charles
updated: 2026-12-29
requires: [skills/expert-desk/references/seat-template.md, skills/expert-desk/references/report-shape.md, skills/expert-desk/references/ce-job.md]
wiring:
  runs: with-you
  starts: "\"Expert desk:\", \"I need an expert in\" or \"I need a team of experts for\"; \"CE <expert>: <link or topic>\"; the scheduled task \"Expert CE\" (Sunday 00:00 and 01:00 Indianapolis)"
  runs_in: claude-chat
  runs_in_note: "the CE job runs in the scheduled task \"Expert CE\" (Claude Code, Sunday 00:00 and 01:00 Indianapolis), not in a chat"
  reads: [agent-library experts, charter, stack-map, "cbrain intake_items and sources_state (CE job)", "cbrain stack_repairs (CE job)", "project-state lens-notes, field-notes, stack-incident lessons", "project-state outside-review notes (CE job, E4a)"]
  writes: ["project-state notes (change-review, expert-desk-report)", "project-state notes (expert-proposal, expert-team-proposal, expert-draft, expert-team-fit)", "project-state CE notes (lens-note, field-note, ce-start, ce-receipt; also ce-run, ce-fold-start, ce-fold, ce-finish, ce-catchup and the CE chat receipt expert-ce-chat)", "project-state notes (outside-review-response, CE job, E4a)"]
  stack: []
  origin: yours
  label: Expert Desk
---

# Expert Desk

## What
The one skill every expert interaction goes through. It seats experts and it grows
the bench. Experts are thought leadership at Charles's side for planning and design;
they judge, they never execute (TH-135). The desk gives no opinion of its own, never
runs a seat in its own context (one exception: the CE job, on its own page, which runs each
expert in a desk helper of its own and falls back to its own context only when the
scheduled session cannot start helpers), never uses the
paid orchestrator, and never has a helper write anything: experts answer the problem in front of them, the desk files
their answers as Project State notes, and `skills/team-builder` writes files. The desk
never calls Team Builder for a captain whose reframe Charles has not confirmed; a craft is
grown on the spot and he is told after (How — grow).

## When
**Fire when:** a message starts `Expert desk:` in any chat that can start helpers; any
chat seats experts on its own, mode B, when Charles asks for judgment that matches a
call_when on the index (AGENT.md, "Every chat, every message — experts"); a Design
Assist chat also does at its steps 5–6 (design space and traps); or `I need an expert in <x>` in any chat
that can start helpers, since the need for an expert shows up where the work is;
or Charles calls work in a field weak, wrong or missing and no expert covers it, or a
seat names a missing craft (How — grow, on the spot);
or `I need a team of experts for <x>` (or `a group of experts`) in any chat that can
start helpers, usually a few turns in, after Charles has talked through which experts
the work needs. Names are optional: with them, the roster-builder starts from his list;
without, it finds the team from the situation. Also `CE <expert>: <link or topic>` in
any chat that can start helpers (one expert studies one link or topic: How — CE chat),
and the scheduled task "Expert CE", whose prompt fetches this file (CE job).
Also whenever a change to an existing expert or an existing Operator's mandate is
about to land outside grow (How — change review).
Grow-run notes always go on the Project State project `expert-bench`, whatever chat
the ask came from; experts span every domain Charles works in, not only the harness.

**Words.** With Charles, use only the bench's own terms: expert, domain captain (or
captain), craft expert (or craft), brief, bench, index, seat, lens, notebook (an expert's waiting notes; the tag underneath stays `lens-note`, plumbing he doesn't use), roster-builder,
Team Builder. Never translate them: no "role", "lead", "parent", "persona" or
"reviewer". He reads these files; a synonym costs him the thread.
**Don't fire when:** grading finished work against a rubric (the checker); a build
chat executing decided work.

## Modes
| Mode | Seated | Output |
|---|---|---|
| A — evaluate and plan | profile's default captains + up to 2 by call_when | full |
| A.1 — pull in the technical people (`carry: <captains>`) | carried captains (default: those whose A findings were not all noted) + every craft on the whole index whose call_when matches the work, within max_seats; over max_seats, crafts under a carried captain go first | captains full; craft risks-only unless `craft: full` |
| B — one expert, one issue (`seat: <expert>` or plain language) | the named seat or the call_when match; no match → Grow | that seat's output; no merge |
A.1 gets the distilled A report as context, never the A papers. The roster-builder
(`altitude: [grow, change-review]`) is never seated in modes A, A.1 or B; it sits in
grow runs and in change review.

## How — review
| Step | Precondition | Action | Evidence | Recovery |
|---|---|---|---|---|
| 1 Read | situation or plan, goal, mode | Open the plan if it's a link. Load the profile card for the work's domain from `profiles/` (`harness` for Charles's stack, `construction` for a construction project or pursuit; one card per domain, named in each captain's `profiles:`). A.1: load the distilled A report if there is one; a Design Assist chat starts stack work at A.1 with no A run (design-assist step 6a). | Goal in one line | No goal: ask one question and stop. Never invent one. |
| 2 Seat | profile loaded | Read `experts/INDEX.md`. Seat per the mode table, at or under max_seats. Skip `red-team`: only `skills/red-team` calls it, and Claude never plays it (CB-974). | Seat list with mode per seat, plus one expert left out (A) or dropped (A.1) and why | No expert matches, or a craft is named with no brief: grow on the spot (How — grow), then seat what it grew. Never guess a seat. |
| 3 Brief | seats chosen; the Agent tool is in this session | One prompt per seat from `references/seat-template.md`. Same context block for every seat, naming the work's domain (the profile card's name), so each seat applies its lines by home (`references/expert-brief.md`, Home and strength). Note the time. | Prompts written; start time | No Agent tool: say "The Expert Desk needs a chat that can start helpers," and stop. Never run seats here; never use the Brainstorm Orchestrator. |
| 4 Run | prompts written | Start every seat in one message (parallel), `subagent_type: general-purpose`, foreground. Seats are read-only by instruction: the helper tool takes no tool list, so each seat has every tool this chat has. Record tokens per helper. | One reply per seat | A seat fails: say which, retry once, then report without it. |
| 5 Check | replies in; start time | List what changed since the start time: commits on agent-library and on any repo the work names, and new Project State rows on the calling project. A review run expects none. | Writes found, or "none" | Anything found goes under *Writes during the run* in the report, with what and where (it may be another session's). Never undo it silently. |
| 6 Merge | replies in | Merge duplicates and count the seats behind each. Rank *blocks* before *improves*. *noted* is a count only. Name disagreements; don't settle them. Drop any finding about a source its seat didn't read. Join the seats' *How I'd do it* paths into one A-to-Z path (two only where a real fork remains), each step keeping the seat and Our way line behind it; where seats' paths conflict, say so. File each *Newer than my brief* item as a `lens-note` on `expert-bench` for that expert. B: no merge (the one seat's path is the path; its newer items are still filed). Then file the report itself (the merged report, or B's one reply) as one note on the calling chat's Project State project, tagged `expert-desk-report` plus `expert-<slug>` for each seat, so a later chat can see what each seat said and what the chat did with it. | Report per `references/report-shape.md`; report note id | A seat returned nothing or broke the shape: say which. Don't fill in for it. |
| 6b Hand-offs | merged; any reply carries a `Hand to:` line | Collect the `Hand to:` lines (never hand-offs read from prose or from call_when wording). Drop a target already seated in this run or not on the index. A stub target is filled on the spot (How — grow) and then seated here; so is the craft named by a seat's `Grow: <craft> — <know-how missing>` line; both count toward the one grow per run (a second is filed as How — grow says, never grown). Seat the rest, at most 2 new seats, in one message, mode B: the same context block, plus the question handed and the name of the seat that asked, never that seat's reply. Round-two seats give no `Hand to:` line. One follow-up round per run. Merge again as step 6 and file one report. | The route in the report: round-one seats; each `Hand to:` (who asked, whom, the question); which ran; which were dropped and why; prose hand-offs seen with no `Hand to:` line, listed and not acted on | A round-two seat fails: retry once, then report it missing. More than 2 targets: seat the 2 asked by most seats (ties: first asked), list the rest as dropped (cap). |
| 7 Report | drafted | Give the report to the calling chat, raw replies collapsed under it. | One page | — |

## How — grow (a craft on the spot; one gate for a captain)
Charles, 2026-12-08 ("agreed, change rule"; decision EB-673): a missing craft is grown in
the middle of the work with no stop, and he is told after; a new captain still gets his
one yes, asked in the chat on the spot.

**Starts when**, in any chat that can start helpers: Charles says "I need an expert in
<x>"; Charles calls work in a field weak, wrong or missing and no active expert's
call_when covers it (AGENT.md, "Charles's corrections and decisions"; the surest sign,
since a seat cannot see a gap its brief never mentions); review step 2 finds no match; a
seat's reply ends with a `Grow:` line (step 6b); or a `Hand to:` target is a stub (step 6b).

**Guards.**
- At most one grow per run. A second need is filed as below and named to Charles.
- A seat grown in this run writes no `Grow:` or `Hand to:` line.
- The roster-builder's three tests are the gate: its Proposal may answer *extend <expert>* or *not needed*, and the desk follows it.
- A stub is filled on the spot even with no captain: the roster-builder places it.
- **Where it can't run.** Unattended runs (the night run, Expert CE, any scheduled task) and chats that cannot start helpers never grow. They file one `grow-ask` note on `expert-bench` (the field, the work, Charles's words) and open a Next steps card: `checkin`, kind job, source job, thread_key `job:grow-<slug>`, waiting_on `you`, next step the closed choice "Grow a <field> expert: yes or no". The next chat he answers it in runs G1 (a "yes" there counts as a captain's confirmation).
- **The doing.** Experts judge; a skill does the work. When the Research output says the craft's work needs a skill that does not exist (or only one that cannot do it), seat skill-authoring, mode B, for a full spec and SKILL.md as text, file it on `expert-bench` (`skill-spec`, `expert-<slug>`), and at G3 load Team Builder in skill mode pointed at that note as well as expert mode; the note stands in for a Build Brief. The new skill seats the craft on its output before anything reaches Charles.
- **Keep or cut.** A craft marked `grown on the spot` that has no `expert-desk-report` note naming it after its first job, 30 days on, gets one Next steps card at the end of the CE job (F3): "keep or cut <expert>". Cutting is his; the desk never removes an expert.

| Step | Precondition | Action | Evidence | Recovery |
|---|---|---|---|---|
| G1 Propose | a start in "Starts when" above, and no expert on the index matches <x> by slug, name or call_when | Read `experts/INDEX.md` before starting any helper. If <x> matches an expert on the bench: tell Charles in one line it is already on the bench, and run review mode B with that seat on the chat's question (no question in the chat yet: say how it gets seated, and stop). Grow only when nothing matches. Note the time. Start a roster-builder helper for its Proposal output, given the ask in Charles's words and the work it came from. It returns name, level, under, call_when, documents, seed lens and deep-dive scope as text, or *extend <expert>* or *not needed* (its three tests). The desk files that as a Project State note on `expert-bench` (`expert-proposal`, `expert-<slug>`) and shows Charles three lines: name, level + under, call_when. **A craft: no stop; go straight to G2 in the same turn.** **A captain: stop until he confirms**, asked in this chat now, never left in a note. *Extend <expert>*: draft the lines as a change to that brief, run change review, and Team Builder writes it; G2 and G3 are skipped. *Not needed*: tell him in one line why and go back to the work. | Note id; for a captain, his one-line confirmation | He changes the level or the line: update the note and continue. He cuts (at any step before G3 commits): stop; nothing is written. |
| G2 Research | a craft proposed, or a captain confirmed | Start a second roster-builder helper for its Research output, pointed at the proposal note and `references/expert-deep-dive.md`. It returns the whole new BRIEF.md and the captain's revisions as text. The desk files that as a note on `expert-bench` (`expert-draft`, `expert-<slug>`). The level (captain or craft) is the roster-builder's call in G1; the desk never asks Charles to pick it. | Note id | "Bigger than a craft" or "smaller than a captain": back to G1 at the new level. A craft that turns out to be a captain stops there for Charles's yes, asked now (the one gate the rule keeps); a captain that turns out to be a craft goes on with no new confirmation unless the name changes. |
| G3 Build | draft note filed | Load `skills/team-builder/SKILL.md`, expert mode, pointed at the draft note. It writes the brief, applies the captain's revisions, runs the mechanical checks, adds the index row, commits, reads back and returns a receipt. | Team Builder's receipt: SHAs, index row, check results | A mechanical FAIL: show Charles the failing lines and stop. Nothing is committed. Never fix it here. |
| G4 Done | receipt | Run step 5's check from G1's start time. Expected writes: the two notes and Team Builder's commits; show Charles anything else. Then tell him in two lines: the expert is on the bench and the index, active and seated from now on, and the captain's brief changed (what moved); a craft grown with no stop adds "say cut and it comes off". No check gate: it is refined as it is used (Charles, 2026-11-04). A craft grown with no stop carries `grown on the spot` in its first changelog line. Then, when the grow started from work in hand, seat the new expert at once, mode B, on the question that started it, and carry on with that work. | — | — |

## How — grow a team (one gate)
Same rules as single grow; the difference is that every expert is laid out against its
teammates before any is researched. Helpers never see this chat, so step T0's team ask
is all they get of it.

| Step | Precondition | Action | Evidence | Recovery |
|---|---|---|---|---|
| T0 Ask | Charles said "I need a team (or group) of experts for <x>" | Note the time. Write the team ask from this chat: the situation in one paragraph, quoting Charles; every expert he named or the chat surfaced, each with his own words for it; this chat's link. Read every file or plan the chat named. | Ask text | No situation can be stated from the chat: ask one question and stop. Never invent one. |
| T1 Team proposal | ask written | Start one roster-builder helper for its Team proposal output, given the ask. It returns one row per expert (new, on the bench, fills a stub, merged, cut, or added), the build order and the profile card. The desk files ask and answer as one note on `expert-bench` (`expert-team-proposal`, `expert-team-<slug>`) and shows Charles one table: name · level + under · call_when · new / on the bench / refresh / fills a stub / merged / cut / added, with the count of experts to research. **Stop only for a new captain, for his one yes; crafts go straight to T2 with no stop** (Charles, 2026-12-08: crafts grow on the spot). | Note id; his yes for each new captain | He changes a row: update the note and continue. He cuts a row: drop it. He cuts all: stop. |
| T2 Research | table shown; any new captain confirmed | Start one roster-builder helper per row marked new, refresh, fills a stub or added, all in one message (parallel), each for its Research output, pointed at the team note, its own row and `references/expert-deep-dive.md`. File each answer as a note (`expert-draft`, `expert-<slug>`, `expert-team-<slug>`). | One note id per row | A helper fails: retry once, then that row stops and the rest go on; a captain's stop also stops its crafts in this team. "Bigger than a craft" or "smaller than a captain": that row alone goes back through T1 at the new level; no new confirmation unless its name changes. |
| T3 Fit | every running row has a draft note | Start one fresh roster-builder helper for its Fit output, given the team note, every draft note and the bench. It returns the lines to cut or reword where teammates overlap, one merged set of revisions per captain (each moved line keeps the craft it moves to), and any two call_when lines that would fire on the same work. File it (`expert-team-fit`, `expert-team-<slug>`). | Note id | — |
| T4 Build | fit note filed | Load `skills/team-builder/SKILL.md`, team mode, pointed at the team note, the draft notes and the fit note. | Team Builder's team receipt | A mechanical FAIL stops that expert and any craft under it in this team; the rest land. Show Charles the failing lines; never fix them here. |
| T5 Done | receipt | Run step 5's check from T0's start time. Expected writes: this run's notes and Team Builder's commits; show Charles anything else. Then tell him in a few lines: who is on the bench (active), who stopped and why, which captain briefs changed, and which profile card now seats the team. | — | — |

**Landing.** The calling chat puts a review report into its living artifact as a drafted
block. A finding Charles tags *wrong*, or a miss that reaches him later, becomes a
`lens-note` (`references/expert-brief.md`, "Growing a lens").

## How — change review (advisory)
Charles, 2026-12-03 (EB-553): a change to an existing expert or an existing Operator is
drafted by the chat or run making it, then reviewed by its designer. Advisory: the
review never blocks and the change lands either way. Every review gives a verdict,
why, what the change is after, and another way to get there, whatever the verdict
(the shape lives in `references/seat-template.md`, "Change review seat").

| The change | Reviewer |
|---|---|
| An existing expert's `BRIEF.md`, its index row, or a captain's revisions | roster-builder |
| An existing Operator's `operators/<slug>/MANDATE.md` | operator-design |
| roster-builder's or operator-design's own brief or index row | ai-system-design |

A change that touches an expert and a mandate seats both reviewers, in one message. The
designer reviews even when it helped shape the change (Charles: "an assessment on a
change isn't an assessment on the designer's work").

**Runs on** every path that changes one of these outside grow: an edit in a chat
(Charles asks for one, or AGENT.md's corrections rule applies one), the CE fold (F2),
the night fold (`skills/night-run` step 6b) and a sweep. **Not** grow or team grow
(roster-builder already wrote the draft and the captain's revisions), and not a new
Operator (`skills/operator-setup` seats operator-design at its step 3).

| Step | Precondition | Action | Evidence | Recovery |
|---|---|---|---|---|
| CR1 Draft | a change to one of the above is about to be written | Write the change as text: the target file, before and after (or the lens-notes a fold is about to fold), what it is for, and the records it rests on. Note the time. | The draft | — |
| CR2 Seat | draft written; the Agent tool is in this session | One seat per reviewer from the table, mode B, prompt `references/seat-template.md` "Change review seat", foreground. A fold sends all its changes to one seat per reviewer, not one seat per change. | One reply per reviewer | No Agent tool, or a seat fails after one retry: the change still lands; say "no review ran" and why, in the chat or the run's receipt. |
| CR3 File | reply in | File the reply, with the draft, as one note on `expert-bench`, tags `change-review`, `expert-desk-report`, `expert-<reviewer>`, plus `expert-<target>` or `operator-<target>`. | Note id | — |
| CR4 Land | filed | The change is written by whoever writes it (Team Builder for a brief or index row; the edit Charles directed for a mandate), whatever the verdict. Then apply the review's fixes that carry out what the change is for (placement, wording, conflicts, missing backstops) without asking, and name them in one line. Bring Charles only a real fork: a fix that would change what he decided, cost money, or that he must do himself. In a scheduled run, its receipt names the review note and the fixes applied. | Commit and review note named together | — |

## How — CE chat
`CE <expert>: <link or topic>`, a message that starts with it, in any chat that can start
helpers. One expert studies one link or topic now instead of waiting for the weekly run.

| Step | Precondition | Action | Evidence | Recovery |
|---|---|---|---|---|
| C1 Find | message starts `CE <expert>:` | Note the time. Find the expert on `experts/INDEX.md` by slug or name. | Slug; start time | Not on the index, or a stub: say so and stop. Never guess an expert. |
| C2 Seat | expert found; the Agent tool is in this session | One desk seat (helper) for that expert, prompt from `references/seat-template.md` "CE seat (CE chat)", given the link or topic. `subagent_type: general-purpose`, foreground. | One reply | No Agent tool: say "The Expert Desk needs a chat that can start helpers," and stop. The seat fails: retry once, then say so. |
| C3 File | reply in | File what the seat returned as at most 3 notes on `expert-bench`: a field note (tags `field-note`, `expert-ce`, `expert-<slug>`) or a lens-note (tags `lens-note`, `expert-<slug>`; one line, marked "Inferred", page cited), one finding each, as the seat marked it. Then one receipt note tagged `expert-ce-chat` and `expert-<slug>` only: first line `CE chat — <slug> — kept K`, then the link or topic and the note ids. Never tag it `expert-ce` or `ce-receipt`, so it does not move the weekly read-through point. | Note ids | A finding with no page cited: drop it and say so. More than 3: file the first 3 and say so. Nothing for its corner: file only the receipt (kept 0). |
| C4 Check | notes filed | Run step 5's check from C1's start time. Expected writes: this run's notes. Then tell Charles in two lines what was kept and as what. | Writes found, or "none" beyond the notes | Anything else found: list it, as step 5. |

## CE job (scheduled task "Expert CE", Sunday 00:00 and 01:00 Indianapolis)
CE job: open `skills/expert-desk/references/ce-job.md` and follow it. It holds the whole weekly job: who reads each Sunday, the fold, the catch-up, the outside reviews, the caps and the notes it files. Only a run of the scheduled task "Expert CE" opens it; every other use of this skill skips it, though `requires:` lists it. `CE <expert>:` in a chat is How — CE chat, above.

## Progress tracking
None. The desk finishes in one run inside the calling chat; that chat's thread covers it. A CE job run leaves nothing open: its receipt (or `ce-finish` note) is the record.

## Examples
Filled from Build 61.1 run 1 before `status: active`. Grow: the roster-builder run of 2026-11-02 (TH-137 → TH-138 → TH-139) was the old four-step flow; the first run under this version fills this in. CE chat: none yet.

**Grow a team (first run, 2026-11-03).** "I need a team of experts for stack wiring — the roles are in EB-006 on expert-bench", asked in a Brainstorm & Design Assist chat after the team was talked through. T0 ask + T1 proposal: EB-007 (seven rows: c-stack refresh; chat-access refreshed and renamed lanes; github-integrations refresh; services, data-homes, intake, oversight new). Charles confirmed the one table. T2: seven research helpers in parallel, drafts on a branch, notes EB-008 to EB-014. T3 fit: EB-015 (thirteen line changes, two bench briefs touched, oversight's call_when narrowed). T4: all seven landed on main as draft.

## Pitfalls
- A proposal or a result carried as chat text or an attachment is lost between chats. Every helper answer lands in a Project State note before the next step. [dry run 1, 2026-11-02]
- The helper tool takes no tool list per call, so every seat has every tool the chat has; read-only rests on the instruction, and step 5 checks what was written. [TH-134 line 17; TH-J-045]
- A check run on a note has no receipt; Team Builder checks the file it wrote and reads it back from main. [TH-139]
- Two experts seeded by one chat on one day share lines; Team Builder's overlap check runs against every brief on the bench. [TH-139]
- A grown expert written to the bench but not the index is never seated, and the desk tries to grow it again; Team Builder writes the index row in the same run. [TH-J-044]
- A captain seated to pass judgment on a craft in a field it does not hold; the captain's brief is revised when a craft joins, it is not asked to approve it. [Charles 2026-11-03, Build 64]
- A team asked for a few turns into a chat: the experts were named earlier, in Charles's words, and a helper never sees the chat. The team ask quotes them and is filed in the proposal note. [Charles 2026-11-03, Build 65]
- Teammates researched in parallel are blind to each other; two crafts joining one captain would each rewrite its brief. The fit pass reads them together and merges each captain's revisions once. [Build 65; TH-139]
- Figures in lens lines went stale within a day; a lens-note keeps the claim and the pointer, never the number. [TH-139]
- A craft seated in A.1 only when listed under a carried captain: coding (under c-stack only) was never seated in a kids-learning run, and a seat that found it needed another craft could only mention it, so the question died in the report. A.1 matches the whole index and step 6b routes `Hand to:` lines. [Charles 2026-12-03; seats ai-system-design, graph-engineering]
- An expert seated only on a typed phrase, while its call_when sits in a file no chat opens until then: a plain question in a FAW chat went unseated, and "I need an expert in <x>" for an expert on the bench started a grow. [EB-069; Charles 2026-11-05]

## Changelog
In `skills/expert-desk/references/changelog.md`; new entries go there.
