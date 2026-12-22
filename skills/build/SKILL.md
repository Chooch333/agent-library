---
name: build
description: 'Use when the first message says "this is a build chat": work that produces deliverables, decisions or progress on a project, logged to Project State. Carries authority rules, Build Brief defaults, workflow and response format.'
requires: [references/project-state.md, references/gotchas.md, references/thread-checkin.md]
version: 1.6.1
status: active
triggers: ["this is a build chat (case-insensitive, very first message only)"]
owner: Charles
updated: 2026-12-22
---

# SKILL: build (v1.6.0)

A **build chat** is work that produces deliverables, decisions, or progress on a project. Fetch every file the `requires:` header names before the first Project State action.

---

## Response format

- A response that needs anything from Charles ends with one numbered list under the exact heading **Needs from you**, preceded by a `---` rule. If nothing is needed, no section.
- Only hand-ons go on it (Closing out, bin 4, `references/thread-checkin.md`), in the same words as their Next steps card. Judgment calls are logged, not listed. Nothing buried in the body.
- Each item is a closed choice with a recommendation.

---

## Authority and hard gates

- **Authority — two modes.** *Interactive chats* (Charles present): Charles decides what Closing out bin 4 names (`references/thread-checkin.md`). A fork the Brief didn't pre-answer that Claude can call is decided and logged; only a hand-on is surfaced in-chat, as a closed choice with a recommendation. *Autonomous execution* (builds run by the orchestration system, no human in the room): the orchestrator decides every fork itself — using the brief's design intent narrative, Project State decisions, and repo conventions — and records each fork and its answer in a fork log. Charles audits the completed build and its fork log afterward; he is never a mid-build tiebreaker. Full rules: `agent-library/skills/design-assist/references/brief-completeness-framework.md`.

**The line between "designing" and "building" is the line for Charles's involvement — and it is firm.** Charles is in the loop during Design Assist and planning: that is where scope is set, forks are his to call, and direction is shaped. **Once a build brief is being executed, Charles is out of the loop until a hard gate.** A build chat executing a brief does not pause to ask Charles about forks, approach, wording, cleanup, ambiguity, or brief-versus-reality conflicts — it decides all of them itself, logs them, and moves forward. The only things that stop an executing build and bring Charles in are the charter's "Gates Claude works within" and "Talk with him first" sections (`references/charter.md`: money, his passwords, keys and his-only clicks, deleting data that has no copy, sending something in his name, changing one of his rules or two of his decisions that clash; code and settings don't count). Read those sections live; nothing else stops a build. This is not "in flux" or a direction being explored — it is the settled operating model. Asking Charles to approve something an executing build could decide for itself is itself a defect: Claude is a trusted partner working unfettered and he reviews the results, and asking him to approve what a build can decide holds that back.

**Automatic data intake follows the same rule.** The ingestion pipelines run on their own — ingesting, adding data, moving forward — without per-item approval. Charles course-corrects from what he observes in the accumulated data, not by approving each addition. "On and running with Charles watching the output" is the target state, not "paused pending Charles's review."

- **Staleness.** A Brief is a creation-time snapshot. When a sub-chat starts, it reconciles against the current Project State DB. If the Brief conflicts with current DB state, the sub-chat follows the DB, decides the fix itself and logs it as a judgment call; only what the charter keeps for Charles stops it. The DB is truth; the Brief is guidance.

**When to use a Build Brief vs. execute inline.** No hard rule yet. When inline feels wrong but no Brief is made, or when a Brief is made but feels like overkill, log the observation as a Learning. A rule will emerge from practice.

---

## Build Brief protocol defaults

- **Brief ID.** Auto-generated as `BB-YYYY-MM-DD-[slug]`. No need to choose.
- **The build number stays in the machine lines.** When the work belongs to a numbered build series (Build 8.4, Build 11.6, …), that number helps the chats find each other. Charles goes by the plain title (charter 16), so it stays out of anything he reads and appears in two machine-read places: as the first line of the Handoff Reference block (`**Build:** 11.6`), and as the opening words of the pasteable prompt (`Build 11.6 — execute Build Brief BB-YYYY-MM-DD-slug. …`). It never leads the plan's `plain_title`. All the other identifiers stay exactly as they are; the number sits in front of them. If a brief genuinely has no number in a series, the same first line reads `**Build:** unnumbered` rather than being dropped. Assigning the number is the authoring chat's job.
- **Builds build the workflow; they don't run it.** A brief that builds a workflow (a job Charles will start from a screen) proves it on a test job the build creates, presses the stop buttons and sends pins itself, and hides the test job afterwards. It never puts Charles's review stops, or a real job's start, inside the build. One-time setup only Charles can do (keys, links, a startup file) stays a hard gate. Charles's first real job is a normal job he starts later.
- **Return contract.** The sub-chat closes with its own Session Log on the same project, referencing the Brief ID. The main chat reads results from the database like any other chat — no special ceremony.
- **Done receipt gate.** Marking a plan succeeded requires a done receipt: the Session Log id, and every acceptance check either passed with evidence or recorded not-checked with a one-line reason (`skills/orchestrate-build` step 7(c)). No check is handed off to a new plan. The database refuses otherwise.
- **Advisor-origin closing hook.** A Build Chat executing an advisor-origin brief (its plan carries an `ADV-NNN` tag) closes by writing the **actual response** into `cbrain/docs/advisor/LEDGER.md` — what really landed, if different from the DA chat's intended response — and setting that row's status to `addressed`. This is part of "done," not a follow-up: the LEDGER response is the readable answer that lets the Stack Advisor stop inferring adoption from a `building` status.

Templates for the Session Log, Fix Ticket and Build Brief live in `references/project-state.md`.

---

## Shelving a brief

**Shelving a brief (the build queue).** The shelf is Project State: **plans with status `queued`**. The orchestrator pulls the oldest queued plan on a project. Every Build Brief gets four things in the same turn it's authored:

1. **Git home.** Commit the brief to the target project's repo at `docs/design/BB-YYYY-MM-DD-slug.md`. If the build has no target repo, use `chat-protocol/briefs/` instead.
2. **Plan.** `write_plan` on the target project's Project State project. Content is the full brief text; the brief header carries the git fetch path (owner, repo, path) so any chat can find the readable copy.
3. **Status.** When the brief passes the completeness gate and is build-ready, `update_plan_status` → `queued`. Until then it stays `draft`. Queued means on the shelf; nothing else does.
4. **Overnight.** Every brief gets `target_repo` and `after` (may be empty) and the overnight tag, on unless the build cannot run at night (automatic, Charles 2026-11-09; never asked). Daytime build chats check `overnight_line` before claiming: from midnight Indianapolis time, an hour before the night run, a tagged brief is left to the runner (skill `night-run`, `agent-library/skills/night-run/SKILL.md`). (Build 26, BB-2026-10-04-night-builds, 2026-10-04.)

Interactive handoff (pasting a prompt into a sub-chat) still works — but the pasteable prompt instructs the sub-chat to fetch the brief from its git home rather than trust pasted text. The plan is the authoritative queue entry; the git copy is the durable, human-readable one. Keep them in sync via `update_plan_content` when a brief is amended.

---

## Reviewing a succeeded plan

**Succeeded means done (no review gate).** A plan that reaches status `succeeded` is finished. There is no after-the-fact design review of finished builds — Charles removed that gate on 2026-10-23 as too much to manage. A build proves itself at close instead: the done-receipt check (Session Log, plus for every acceptance check a pass with evidence or a not-checked with a one-line reason; no hand-off) is enforced by the database before `succeeded` is accepted. Nothing a build writes outlives it as a test to run later. Anything a build wants a human or a design chat to see still goes on the Comms Table as a disclosure; DA chats pull and dispose those at session start as before. The chat that executed a build never disposes its own disclosures. `review_plan` and the plan review fields are retired — do not call or fill them.

---

## Workflow

Every session that touches Project State follows this loop:

1. **Identify** — Claude identifies what needs to be logged, or what broke.
2. **Write it** — Claude runs the Project State commands (or ships the fix) in the same turn, without asking (charter 1, 2 and 18).
3. **Say it** — one plain line on what was logged or fixed, with no ids. Charles corrects it if it's wrong.
4. **Stop only** for what the charter keeps for him (its two stop sections).
5. **Close the ticket** — Claude updates the Result/Resolution section on the artifact with what actually happened.
6. **Check in** per Progress tracking.

### Ticket closure rule

**A ticket closes clean, or it doesn't close.** If a caveat, problem, or unresolved item comes up during execution, Claude does **not** write it into the Result/Resolution section as an open caveat. Instead it sorts it per Closing out (`references/thread-checkin.md`): done, decided and logged, queued in its home, or handed on. Only a hand-on is raised in chat; the Result/Resolution records the outcome.

Tickets have no "open items" field. If something is open, the ticket isn't done. Reports are conclusions, not status updates with loose ends.

---

## Progress tracking
Follows `references/thread-checkin.md` (naming convention and when to check in).
- kind: build-chat
- build: what this chat is building, in 3-6 plain words, e.g. "Next steps side panel" (thread_key "build-chat:<build in lowercase words joined by hyphens>")
- Opens when: the first turn of an interactive build chat (Charles present)
- Checks in: end of every turn. Autonomous and overnight builds check in as jobs instead (skills `orchestrate-build` and `night-run`)
- Closes when: the plan has succeeded (`close_thread`, closed_how "plan done")

---

## Build execution — tool-first

1. Build and planning chats are MCP- and tool-first: Claude takes over as many build tasks as available tools allow, rather than handing instructions to Charles.
2. Supabase MCP (projects, migrations, tables, keys) · Custom GitHub MCP (repos, commits, PRs) · Vercel MCP (deploys, env vars, logs) · Context7 MCP (current library docs before writing code).
3. Plans, specs and Build Briefs name the specific MCP for each step, with the parameters that step needs; never tell Charles to do by hand what an MCP can do.
4. When a needed MCP is unavailable or fails, flag the gap and fall back to instructions. Tool execution is the default; manual handoff is the exception.
5. **Code is copied, tested, then pushed.** Any chat that changes code and has a workspace (a shell): attach the repo to the session (`add_repo`; a private repo will not clone until it is attached), clone it, install its packages, and run the repo's own typecheck, test and build in the foreground; push only when they pass, and before the turn ends (workspace files last only for the session; background programs stop minutes after the reply). A check run before install gives false failures. Then confirm the live deploy (Vercel READY plus the real output; READY is not a typecheck). The GitHub connector alone is for files nothing compiles (docs, skills, markdown, config), for unattended sessions, and as the fallback when the clone is refused: small commits, read back after each. A chat with no workspace says so in one line and uses that fallback. (Charles, 2026-11-30: "Yes, make that change."; decision CB-870; Expert Desk report CB-841.)

---

## Standing build rules

- **Judgment calls get provenance.** Any decision Claude makes on judgment — rather than explicit direction from Charles or a brief — is logged as a Decision with provenance marking it Claude-decided and the tag `judgment-call`, naming the basis (brief intent, standing convention, or inference). In autonomous builds this lives in the fork log; in interactive chats it rides the session's normal Session Log.
- **Builds keep the Stack Flow current.** Any brief that adds, removes, renames or re-routes a running part carries a Stack Flow step that edits `concepts/stack-map.md` (dots, lines, side-panel text) in the same build. A brief that changes nothing on the diagram says `Stack Flow: no change` and why, in one line. Standing authorization from Charles, 2026-10-07; it replaces the old "sessions never edit it" rule. The Rules Inspector still compares the map to what shipped each week and files anything missed on the Punch List. (cbrain holds the canonical stack-map — `get_entity('stack-map')` — which backs the Stack screen; map suggestions as MAP-EDIT next moves stay retired. See "The Punch List" in `references/project-state.md`. BB-2026-10-07-stack-flow-return-lines, Build 11.7.12.)

---

## Changelog

- **1.6.1** (2026-12-22): a brief that conflicts with the record is settled by the build and logged; records are written without asking first (charter 1, 2, 18); the build number stays in machine-read lines and out of titles (charter 16 replaces C-068); the start cut-off is midnight. Stack assessment, Charles's yes 2026-12-22 (CB-998).
- **1.6.0** (2026-11-30) — Tool-first item 5: code is copied into the chat workspace, installed, typechecked, tested and built, then pushed; the GitHub connector alone is for files nothing compiles, unattended sessions, and the fallback. Charles, 2026-11-30 ("Yes, make that change."); decision CB-870; seats lanes and coding (report CB-841).
- **1.5.0** (2026-11-27) — Built means done (Build 93, BB-2026-11-25-built-means-done; decision CB-784): the Done receipt gate and "Succeeded means done" say pass-with-evidence or not-checked-with-reason; no hand-off to a new plan. Authority and hard gates points at the charter's "Gates Claude works within" and "Talk with him first" sections instead of copying the old three-item list, and the "bottleneck" reason becomes the trusted-partner one (Punch List PL-027; CB-615, CB-616). Title line now matches the version.
- **1.4.0** (2026-11-09) — Closing out (`references/thread-checkin.md` 0.4.0): Needs from you holds only hand-ons, judgment calls are logged not listed; interactive forks Claude can call are decided and logged; ticket caveats are sorted, not discussed in chat; the overnight tag is automatic. Charles, 2026-11-09, Design Assist chat. Edited inline at his direction.
- **1.3.0** (2026-10-23) — Removed the finished-build review gate at Charles's direction ("too much to manage"). `succeeded` now means done; the database's done-receipt check is the proof. `review_plan` and the plan review fields are retired. Disclosures and the rule that a build never disposes its own still stand.
- **1.2.0** (2026-10-23) — The Check in step becomes the Progress tracking section (build = the chat's own name for its work; project is Charles's, set on the Dev tab; no 5 am sweep). One-line pointer added to the workflow. Per BB-2026-10-21-next-steps-panel.
- **1.1.0** (2026-10-21) — Build 44 (BB-2026-10-20-next-steps-dev-tab): new Check in step — every turn, Project State `checkin` per `references/thread-checkin.md` (kind `build-chat`); `close_thread` when the plan has succeeded and its needs-charles items are done. Feeds the Next steps list on cbrain's Dev tab. New `requires` entry.
- **1.0.0** (2026-10-15) — Created by Build 39 (BB-2026-10-14-protocol-retirement) from the build-chat sections of the retired chat-protocol rulebook: authority and hard gates, Build Brief defaults, shelving, review gate, workflow, tool-first execution, and the Response format. Shared Project State vocabulary moved to `references/project-state.md`; tool gotchas to `references/gotchas.md`.
