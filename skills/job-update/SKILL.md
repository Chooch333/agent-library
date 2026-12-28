---
name: job-update
version: 0.2.3
status: active
triggers:
  - "add this" / "log this" / "put this on the job" (or plainly the same ask) in a FAW chat
owner: Charles
updated: 2026-12-22
source: Designed in DA chat DA-1005-faw-chat-input (2026-10-05). Uses the existing graph write door (world-graph docs/contracts/WRITE_PACKAGE.md); no new plumbing.
requires: [references/project-state.md]
wiring:
  runs: with-you
  starts: "\"add this\" / \"log this\" in a FAW chat"
  runs_in: claude-chat
  reads: [cbrain-supabase]
  writes: [graph]
  origin: yours
  label: Job Update
---

# Job Update

## What

Lets a chat read a FAW job's current state and, **only when Charles asks**, write changes into the graph. Changes appear on the job's project screen labeled "Inferred · Claude"; Charles corrects them there.

## When

- **Write only on request.** Charles says "add this", "log this", "put this on the job" or the same thing in other words. FAW chats are also used for general construction and permitting talk that must not land in cbrain — never write without the ask.
- **Read any time** Charles asks about a job ("what's open on IMI?").
- Not for app/build work. That's Project State, via a Design Assist chat.
- **Read-outs, meeting prep, follow-up drafts, gap checks:** `references/job-moves.md` (read-only; also the Project Manager Operator's moves, `skills/operator-run`).
- **Job email:** Charles forwards job email to `claude.go.between+<job-slug>@gmail.com` (e.g. `+elanco-c92-2025`); the email reader files it to that job. Tell him the address if he asks how to get an email onto a job.
- **New people:** if someone not yet in cbrain comes up in a job chat, mention it once at the end of a reply. Don't draft a cbrain brief unless he asks (then: `references/chat-capture.md`; FAW's canonical organization is `f-a-wilhelm-construction`).

## Read

Supabase project `lpeswznkxzeeyiqaewma`, `execute_sql`.

1. **Jobs:** `select slug, title, coalesce(frontmatter->'lens_sources'->>'graph', 'project_'||slug) as group_id from pages where type='project' and deleted_at is null and frontmatter->>'kind' in ('faw-job','construction');`
   Match Charles's name for the job to a slug. If two could match, ask which.
2. **Current state** (filter every table by `group_id`):
   `pm_tasks` (task_id, title, type, status, due, duration, milestone_id, accountable) · `pm_milestones` (milestone_id, name, target, status, sort_order) · `pm_team` (person_slug, name, role) · `pm_raci` (task_id, person_slug, letter) · `pm_waits_on` · `pm_decisions` (is_current = true).
3. **People:** `select slug, title from pages where type='person' and deleted_at is null and title ilike '%<name>%';` Never guess who someone is.

## Write

1. **Collect** only what Charles stated as true in the stretch he's asking to log — not what-ifs, not options discussed, not your own suggestions he didn't adopt.
2. **Match before creating.** Use an existing task / milestone id when one fits; `create_task` / `create_milestone` only when nothing does. Same for subjects of design decisions (`pm_decisions.subject_id`).
3. **Unknown person or company:** leave that piece off (the task is still written), and tell Charles who was left off. Offer to add them through the cbrain capture path (`agent-library/references/chat-capture.md` → Archivist). Never invent a slug.
4. **Build one package** (contract: `Chooch333/world-graph` `docs/contracts/WRITE_PACKAGE.md` — read it if you need an op not shown here):

```json
{
  "schema": "write-package/v1.1",
  "package_id": "CHAT-YYYYMMDD-<job-slug>-<n>",
  "kind": "change",
  "project_slug": "<job slug>",
  "author": "claude",
  "source_ref": "CHAT-YYYYMMDD-<job-slug>-<n>",
  "true_from": "<ISO datetime: when this became true; default now>",
  "ops": [ ... ]
}
```

   Common ops: `create_task` (ref, title, type task|issue, status, due, duration, milestone, raci {a, r[], c[], i[]}, waits_on[]) · `set` (task, field status|due|duration|milestone|accountable|title, value) · `clear` (task, field due|milestone|accountable) · `add` / `remove` (task, field responsible|consulted|informed|waits_on, value) · `note` (task, text, effect neutral|reinforce|weaken|contradict, decision true|false, said_by) · `create_milestone` (ref, name, target, order, kind, basis) · `set_milestone` (milestone, field target|status|name|kind, value) · `add_member` / `remove_member` (person, role) · `create_subject` + `decide` (design decisions).
   Statuses: task `open | in_progress | in_review | done | blocked`; milestone `planned | active | complete`. If Charles gave a date for when something happened, put it on that op's own `true_from` with `"date_basis": "stated"`.
   **Milestones — two rules (Build 24.4):**
   - **Meetings.** Any milestone that is a meeting — standing/weekly or one-off — gets `"kind": "meeting"` on its `create_milestone`. To fix an existing one: `set_milestone` with `field: "kind"`, value `meeting` or `milestone`. The screen puts meetings in their own lane with a calendar icon.
   - **Charles's own milestones.** Put `"basis": "steer"` on a `create_milestone`, or on a change to a milestone date he set himself, only when Charles stated that milestone himself (its name and date). A milestone you worked out on your own — a date you calculated, one you read out of a document or schedule — gets no `basis`; the screen shows it with the dashed "inferred" ring, permanently.
   `<n>` = 1 for the first package on that job that day; check `select package_id from pm_package_status where package_id like 'CHAT-YYYYMMDD-<job-slug>-%'` and use the next number.
5. **Save it:** Custom GitHub MCP `create_or_update_file` → owner `Chooch333`, repo `world-graph`, path `data/project_writes/<package_id>.json`, branch `main`. The nightly run applies it (step 6).
6. **When it lands.** The writer no longer runs on the push: Charles turned that off 2026-10-12 to save GitHub minutes and chose to leave it off (2026-11-24). The package is applied at world-graph's nightly run, so the change shows on the job screen the next day. Tell him that in the receipt; never report a failure because it is not on the screen yet, and never start the writer yourself. To check a past package: `select status, counts, rejected from pm_package_status where package_id='<package_id>';` No row a full day after the push: check `list_workflow_runs` on world-graph for a `nightly` and a `write_protocol` run and say what you found.
7. **Receipt** — three lines, plain words:
   - **Logged to <job>:** what landed (e.g. "2 new tasks, 1 due date moved, 1 note").
   - **Skipped:** anything rejected or left off, and why. "None" if none.
   - **See it:** `https://cbrain-ui.vercel.app/projects/<slug>`

## Progress tracking
None. This skill finishes in one run and leaves nothing open.

## Never

- Write without Charles's ask.
- Write as author `charles` (that's only for his own screen edits).
- Edit the screen's tables (`pm_*`) directly — they're rebuilt from the graph.
- Log job work in Project State. App ideas or complaints from a FAW chat: one `add_note` on Project State project `cbrain`, tagged `faw`.

## Changelog

- **0.2.4** (2026-12-28) — The receipt's link opens the live site. Build BB-2026-12-25-site-goes-live (Charles, 2026-12-22: "Yes").
- **0.2.3** (2026-12-22) — `basis: steer` also marks a change to a milestone date Charles set himself. Stack assessment, Charles's yes 2026-12-22 (CB-998).
- **0.2.2** (2026-11-24) — A change lands at world-graph's nightly run, not in minutes: the writer's on-push run has been off since 2026-10-12 and Charles chose to leave it off ("Leave it", CB-763). Steps 5 and 6 reworded; a chat never starts the writer itself. New `references/job-moves.md`: four read-only moves (where the job stands, meeting prep, follow-up drafts, gap check) used by the Project Manager Operator (`skills/operator-run`) and by any chat asked the same thing. Edited inline in the Operator design chat at Charles's direction.
- **0.2.1** (2026-10-23) — Job email address and the new-people rule moved in from the FAW project instructions (now routed through AGENT.md).
- **0.2.0** (2026-10-23) — Milestone `kind` (meeting) and `basis: "steer"` rules, moved here from the Build 24.4 paste item C-J-403 (Charles: this belongs in skills, not project instructions). `create_milestone` / `set_milestone` op lists updated.
- **0.1.1** (2026-10-23) — Progress tracking section ("None" form). Per BB-2026-10-21-next-steps-panel.
- **0.1.0** (2026-10-05) — Initial version. Write-on-request (Charles: FAW chats carry general construction/permitting talk that must not be dumped in cbrain). DA-1005-faw-chat-input.
