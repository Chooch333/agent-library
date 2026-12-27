---
name: operator-run
version: 0.3.5
status: active
triggers:
  - "PM: <job>" or "PM: what needs me" (a message that starts with it, in any chat, mid-chat included)
  - "Check in" (a message that starts with it, in a chat inside the Stack Work Project, mid-chat included), or "Chief: check in", "Chief: finish <thing>" or "Chief: close <thing>" (a message that starts with it, in any chat or Duet)
  - "Check in" (a message that starts with it, in a chat inside the Total Harness Project, mid-chat included), or "Pathfinder: check in", "Pathfinder: finish <thing>" or "Pathfinder: close <thing>" (a message that starts with it, in any chat or Duet)
  - "Check in" (a message that starts with it, in a chat inside the Ed App Project, mid-chat included), or "Dean: check in", "Dean: how are the boys doing", "Dean: plan <goal>", "Dean: finish <thing>" or "Dean: close <thing>" (a message that starts with it, in any chat or Duet)
  - "Check in" (a message that starts with it, in a chat inside the App Dev Project, mid-chat included), or "Studio: check in", "Studio: finish <thing>", "Studio: close <thing>" or "Studio: start <idea>" (a message that starts with it, in any chat or Duet)
  - "stack status", "what's going on with my stack" or "Chief of Staff" (any chat, mid-chat included, or Duet): the Chief Engineer, one move alone
  - "run the <Operator title>" / "run my Operators" (Duet or any chat, on demand or on Duet's cadence)
dependencies: [job-update, expert-desk]
owner: Charles
updated: 2026-12-22
requires: [references/charter.md, references/operator-mandate.md]
wiring:
  runs: with-you
  starts: "Duet, on demand or on its cadence; or an Operator's start phrase in a chat (\"PM: <job>\", \"Check in\")"
  runs_in: claude-chat
  reads: [operator mandates, cbrain-supabase, operator-log, "project-state and this Project's past chats (Chief Engineer, Harness Pathfinder)", "agent-library lab files (Harness Pathfinder, Chief Engineer)", "yt-relay shared posts waiting for R&D (Chief Engineer)", "the status lights and the stack fix log (Chief Engineer)", "Ed App chats, learning projects and cbrain ed_explainers (Dean)", "App Dev chats, app-builds and each app's Project State project, PLAN.md and deployment (Studio Director)"]
  writes: [operator-log, stack-repairs]
  stack: [project-manager, chief-engineer, harness-pathfinder, dean, studio-director]
  origin: yours
  label: Operator run
---

# Operator run

**Rules first** (read these even if nothing else survives):
1. The mandate decides what this Operator may do. Re-read its Authority table before any write. Not under "May, alone", and not under "Only on Charles's ask" with his ask in this run → don't.
2. Live data every time. Never answer from the log, a past report or memory. The log holds what the Operator did and waits on, never the status of what it manages.
3. The log is insert-only: never UPDATE or DELETE a row.
4. Run as this session itself, never as a helper, so the one helper level stays free for an expert seat.
5. Say what you could not reach. Reading nothing is never "all clear".
6. What Charles reads: plain words, people by name, items by title, no ids or table names (charter, Communicate cleanly).

## What
The one routine every Operator follows each time it is started. An Operator is, in Charles's words, "a broader scale, long duration goal that is achieved by judging how to use varied skills to perform varied tasks over a longer time horizon" (CB-759). Its mandate (`operators/<slug>/MANDATE.md`) says who it is; this skill is how any of them runs once: check what this session can reach, read the live data, re-check what it was waiting on, pick the move that fits the ask, log, report. The log carries the long horizon, because every session starts fresh. A new Operator is a new mandate page and one more row below; never a new run skill.

| Operator | Start phrases | Mandate |
|---|---|---|
| Project Manager | `PM: <job>`, `PM: what needs me`, "run the Project Manager" | `operators/project-manager/MANDATE.md` |
| Chief Engineer | `Check in` (in a Stack Work chat), `Chief: check in`, `Chief: finish <thing>`, `Chief: close <thing>`, "run the Chief Engineer"; "stack status", "what's going on with my stack", "Chief of Staff" (one move alone) | `operators/chief-engineer/MANDATE.md` |
| Harness Pathfinder | `Check in` (in a Total Harness chat), `Pathfinder: check in`, `Pathfinder: finish <thing>`, `Pathfinder: close <thing>`, "run the Harness Pathfinder" | `operators/harness-pathfinder/MANDATE.md` |
| The Dean | `Check in` (in an Ed App chat), `Dean: check in`, `Dean: how are the boys doing`, `Dean: plan <goal>`, `Dean: finish <thing>`, `Dean: close <thing>`, "run the Dean" | `operators/dean/MANDATE.md` |
| The Studio Director | `Check in` (in an App Dev chat), `Studio: check in`, `Studio: finish <thing>`, `Studio: close <thing>`, `Studio: start <idea>`, "run the Studio Director" | `operators/studio-director/MANDATE.md` |

## When
**Fire when:** a message starts with an Operator's start phrase, in any chat; Duet is asked to run an Operator or its cadence comes due ("run my Operators" with no name = every Operator in the table, one after another).
**Don't fire when:** Charles only wants a job changed ("add this" with no Operator named → `skills/job-update`); the ask is how something should be done (seat the expert).

## How
Read `references/charter.md` first when GitHub is reachable.

**One move alone.** An ask that names one move ("stack status" and its like → the Chief's What's off and who's on it, `references/stack-work-moves.md` §10) does steps 0 and 1, that move, and step 6's log rows, then answers in that move's own shape. No full read of the Scope, no re-check of waits, no other move.

0. **Where am I running.** Note: is Charles here (a chat or a Duet ask) or is this a cadence run with nobody present; is the helper tool here; and one cheap call per door. Two kinds of door. The log's door, for every Operator: Supabase (cbrain `lpeswznkxzeeyiqaewma`), `select count(*) from operator_log`. The data's doors: whatever the mandate's Scope reads from (for jobs, the same Supabase; for the Chief Engineer and the Harness Pathfinder, Project State's tools and the past-chat tools of the Project the session is in; for the Harness Pathfinder and the Chief Engineer also Custom GitHub on agent-library `lab/`; for the Chief Engineer also Custom GitHub on yt-relay `posts/` and cbrain `docs/advisor/`, and the same Supabase for `stack_status` and `stack_repairs`; for the Dean, Project State's tools, the Ed App Project's past-chat tools and the same Supabase for `ed_explainers`; for the Studio Director, Project State's tools, the App Dev Project's past-chat tools, Custom GitHub on each app's repo for PLAN.md, and Vercel for deployments). Custom GitHub: the mandate fetch itself. A door that fails: retry once, then name it under "could not see" and carry on with what is left. A data door missing → give no read of what sits behind it and say so; when the mandate's Starts section says what a run outside its home may still do, do only that. No log door → the run may still read and report, but says first that it could not re-check its waits or record this run.
1. **Load the mandate** for the Operator named (table above). Take Authority, Scope and Bench from it.
2. **Read the live data in scope**, by the mandate's Scope. Next steps cards, here and in step 3's waits, are read short and opened by key (`references/operator-wake-up.md`, step 2). First line of every report: how fresh the record is, read as the mandate's Report section says (for jobs: the newest `applied_at` in `pm_package_status` for that job, by anyone). One line, never an alarm or a question.
3. **Re-check open waits.** `select id, scope_ref, why, ref, clears_when from operator_log w where operator = '<slug>' and action = 'wait' and not exists (select 1 from operator_log o where o.action = 'outcome' and o.outcome = 'cleared' and o.detail->>'for' = w.id::text) order by run_at`. A real run adds `and coalesce(w.detail->>'test','false') <> 'true'` so it never re-checks a wait a build-day test left behind; a test run reads only its own test waits and closes them with a `cleared` outcome when the test ends. A `clears_when` is one read-only check through the door the mandate's Log section names, true once the wait is over: one SELECT on the live cbrain tables, or one named Project State read written in words (`plan <id>: status succeeded`). Run nothing else from it, and never a write. For each: insert an `outcome` row (`detail.for` = the wait's id, `outcome` `cleared` or `still-open`, `why` in plain words). A wait that cleared, and one still open after 14 days, both go in the report.
4. **Answer the ask.** Choose from the Bench's "Use when" lines only, by what step 2 showed. Fetch only the one file that move names; never open a bench file to decide. Evidence: one line naming the live fact behind the choice. Nothing fits → say "nothing useful to do right now" and log that; never invent a move. A cadence run with no ask: for each thing in scope (the mandate's Scope says what that is), the first Bench row whose "Use when" is true, at most one each; so a mandate's row order is its priority.
5. **At most one unasked move** when Charles is present: only a Bench row whose "Use when" is plainly true and that he did not ask for. Offer it in one line; do it only if it writes nothing.
6. **Log.** Re-read the Authority table. Insert, in this order: one `move` row per move (`why`, `detail.move`, `detail.ask`, `detail.evidence`); a `wait` row for each new thing the Operator is waiting on (`why`, `ref` = the item's id, `clears_when`); one `report` row (`detail.channel` chat | duet | email, `detail.named` = ids named this time, so the next run knows what he last heard); last, one `run` row saying what it read and did, with `detail.lane`, `detail.doors`, `detail.asked`. A test or build run puts `"test": true` in every row's detail, and such rows never count as what he last heard.
7. **Report**, in the mandate's Report shape, where the run was started. Email only when Charles asked for email: Gmail `send_message` from the relay inbox to his own address, subject `<Operator title> — <Mon D>`. If the send is held for his approval, give the report where the run is and put `"email": "held"` in the report row. Never email anyone else.

**Needs from Charles.** Anything only he can do is said under "needs you" in the report. No card, no second message.

**Something broken.** A table or list that will not read, or a copy plainly out of step with the screen Charles uses: one `reported` row in the stack fix log (`skills/stack-repairer/SKILL.md`, Reported problems), then carry on.

## Progress tracking
None. A run leaves nothing open on the Next steps list: what it waits on lives in its log and is re-checked next run; what waits on Charles is in the report.

## Examples
**Build-day test, 2026-11-24 (hidden test job, every row flagged test).** Run 1, ask "what has no owner?": freshness line (record last changed Oct 8); Bench → gap check (evidence: one open item with no accountable person); logged one move, one wait whose check is "that item has an accountable person", one report, one run row. Run 2, ask "who do I need to chase?": step 3 found the one open wait, re-ran its check (still no owner), logged `still-open`; Bench → follow-up drafts (evidence: one item past its date with an owner). Two asks, two different moves, one wait carried between runs with no reminder. No package written to the job.

**First Duet run.** None yet. It proves, from Duet itself: the starter skill loads, the mandate fetch works, the Supabase read and one log insert land, the report comes back, and (when asked) the email sends or holds.

## Pitfalls
- No change had landed on any construction job for a month when this was designed; a read given without its age reads as current. Step 2's freshness line is always first. [pm_package_status, newest row 2026-10-23, read 2026-11-24]
- A job change no longer lands in minutes: the writer's on-push run has been off since 2026-10-12 and Charles chose to leave it (CB-763). Never tell him a change failed because it is not on the screen yet; it lands at the nightly run. [world-graph write_protocol.yml; CB-763]
- Duet's reach to the Custom GitHub, Supabase and Project State connectors had no record when this shipped, and its help page says it asks before sending a message. Step 0 tries each door instead of assuming; step 7 handles a held email. [Expert Desk report CB-762]
- A scheduled task's "succeeded" marks that it woke, not that the work ran. The `run` row, written last, is the proof a run happened. [CB-762, lanes]
- An Operator that adds its own items ends up reporting gaps it created; job writes stay on Charles's ask. [CB-754, ai-system-design; CB-758]
- The first version was written around one Operator: its doors, its freshness line and its wait check all assumed job tables in one database. The second Operator's data sits behind other doors, so each of those is now read from the mandate. [Expert Desk report CB-767, operator-design Lens 4]

## Changelog
- **0.3.5** (2026-12-22): "stack status" and its like start the Chief on one move alone; the pointer to the retired Stack Chief of Staff is gone (CB-924; reviews EB-728, EB-729). Status active. Stack assessment, Charles's yes 2026-12-22 (CB-998). Change review by operator-design the same day; its fixes applied.
- **0.3.4** (2026-12-15): fifth Operator registered, the Studio Director (table row, `Studio:` triggers, `Check in` in an App Dev chat, step 0 doors, `reads`, `stack`). Charles, 2026-12-15: "Alright Studio Director, SD ... each chat in that project knows to wake up with the Studio Director Persona" (AB-004). Seat operator-design, okay if; fixes taken in the mandate.
- **0.3.3** (2026-12-08): `Check in` at the start of a message in an Ed App chat starts the Dean, as it starts the Chief in Stack Work and the Pathfinder in Total Harness. The per-chat wake-up (not a run) lives in `references/operator-wake-up.md`, read from each mandate's Starts. Charles, 2026-12-08 (decisions CB-914, CB-918).
- **0.3.2** (2026-12-01): fourth Operator registered, the Dean (table row, `Dean:` triggers, step 0 doors, `reads`, `stack`). From the walk-through (`skills/operator-setup`), draft notes CB-872 and CB-880; Charles: "Build the Dean" (2026-12-01).
- **0.3.1** (2026-11-29): the Chief Engineer's data doors now include agent-library `lab/` and yt-relay `posts/` (step 0 and the `reads` line), matching its mandate 0.3.0, which adds the R&D lab shelf and the shared posts waiting for R&D to its Scope. Wording only; step 0 already read doors from the mandate. Charles, 2026-11-29 (decision CB-843); seat operator-design (report CB-844).
- **0.3.0** (2026-11-27): the Proof section is deleted: no six-run proof count and no "count the proof" fix-log row. A mandate lands active; the build-day test (operator-setup step 6) stays. Charles: "draft until proven" on new skills and Operators, "drop" (decision CB-784; Build 93, BB-2026-11-25-built-means-done).
- **0.2.2** (2026-11-25): third Operator registered, the Harness Pathfinder (table row, start phrases, reads, stack). `Check in` starts the Operator of the Project the chat is in. From the walk-through (`skills/operator-setup`), draft note CB-800; Charles confirmed in the chat (TH-305); seat operator-design (TH-302, TH-304).
- **0.2.1** (2026-11-25): the Stack Superintendent is renamed the Chief Engineer (slug `chief-engineer`) at Charles's word. `Check in` in a Stack Work chat, or `Chief:` in any chat or Duet, starts a full run; every Stack Work chat is the Chief between runs (its mandate's Starts section). Older lines below keep the first name. Decision CB-783.
- **0.2.0** (2026-11-24): second Operator registered (Stack Superintendent: table row, start phrases). Step 0 separates the log's door from the data's doors and reads the data's doors from the mandate's Scope; step 2's freshness line is read as the mandate's Report section says; step 3's wait check runs through the door the mandate's Log section names (a cbrain SELECT or one named Project State read); "Something broken" no longer speaks only of the job screen; Proof brings Charles a mandate's keep-or-loosen choice with the verdict. From the first walk-through (`skills/operator-setup`), draft note CB-768; Charles confirmed in the chat (CB-769); seat operator-design (CB-767).
- **0.1.0** (2026-11-24): first version, built inline in the Operator design chat at Charles's direction ("lets build this operator now"). Decisions CB-753, CB-758, CB-759, CB-761, CB-763; Expert Desk reports CB-754, CB-762.
