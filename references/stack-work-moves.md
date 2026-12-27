# Stack work moves — bench page for the Chief Engineer and the Harness Pathfinder (0.9.1)

Moves for the Operators at `operators/chief-engineer/MANDATE.md` and `operators/harness-pathfinder/MANDATE.md` (the Dean, `operators/dean/MANDATE.md`, also runs moves 1 and 4 on its Ed App chats; the Studio Director, `operators/studio-director/MANDATE.md`, runs moves 1 and 4 on its App Dev chats, and its own moves are in `skills/app-build/references/studio-moves.md`), run by `skills/operator-run/SKILL.md`. A run fetches this page only when its Bench picks one of these moves, and reads only that section. No skill owns the Next steps list, the shelf and the board together, so this page sits beside `references/thread-checkin.md` (operator-design seat, 2026-11-24).

## Rules for every move
- Writes nothing but the run's own log rows, except §5 (a card's project) and §10 step 4 (one `reported` row in the stack fix log). No card is opened, reworded, closed or reopened here; no brief is shelved.
- In scope means what the running Operator's mandate says under Scope. For the Chief Engineer: a chat of the Stack Work Project, and the card, design-board topic, brief or build that carries that chat's link or board tag. For the Harness Pathfinder: its pushes, including Total Harness records with no chat on them. Anything the mandate does not place is not placed; say how many, once per report, never item by item.
- Matching a chat to its card. The link alone is not enough: a chat in this Project checks in with its session link, and the past-chat tools list the same chat under a different link (build-day test, 2026-11-24: the one chat that had a card matched nothing by link). Read the list with `view: "short"` (`references/operator-wake-up.md`, step 2, has the read rule) and try in this order, stopping at the first hit: the card's board tag (DA-MMDD-slug, its `thread_key`) found in the chat; the card's chat label equal to the first line of the chat's first message (labels are cut at 80 characters); a card opened within a day of the chat's start whose name plainly names the same work; the same link, which the short view leaves out, so open by `thread_keys` only the cards still unmatched that moved since the chat began. The list holds open cards only. If all four miss, read once more with `view: "short"`, `include_closed: true` and `moved_since` set to the day the oldest chat being matched began, and try the same four; a card that shows a `status` is closed. Never send `include_closed` without `moved_since`. Say "no card" only after that. Before acting on, quoting or closing a card, open it in full with `thread_keys`.
- Listing the chats. One past-chats call returns only a few chats (five on 2026-11-24, whatever number is asked for). Page back with `before` until twenty chats or fourteen days are covered, five calls at most; say how far back the run saw.
- What a chat was for is re-read from the chat every time (past-chat tools: find the spot, read one page). Never from the log, a past report or memory.
- A card's night-run status (stand, done, left, verdict) is read as written. Do not re-derive it.
- **Run it here** (charter 3b; Charles, 2026-12-17: "Why new chat can't you just run it here?", decision AB-007). Wherever this page, another moves page or a mandate starts something, the chat he is in does it there: it opens that skill and carries on. His yes is needed only for something he did not ask for; "finish", "scope", "start", "plan" or "close" with a thing named is already the yes. He gets a line to send only when the work belongs in another Project, or when the run was started in Duet.
- At most five pieces of work per report, oldest first; the rest is a count. Never read a list back to Charles.
- Plain words to Charles: things by their titles, no ids, tags, table or tool names.
- The day marks below (14 and 7) are Inferred; nobody chose them. Change them in the mandate, not here.
- Two shelves, never mixed up. "The shelf" in moves 1 to 5 is Project State's shelf of briefs. Moves 6 to 8 are about the R&D lab shelf (agent-library `lab/shelf/`, fields in `lab/README.md`) and the shared posts waiting for R&D (yt-relay `posts/`, fields in its `posts/README.md`); to Charles, "the lab shelf" and "the R&D inbox". Only an Operator whose Bench names moves 6 to 8 runs them.
- A lab shelf row is not unfinished work. Only four things there are ever raised: a row whose own trigger starts with "test run" and has had no test run yet (the desk report every row now gets doesn't count as one), a row still marked draft, a waiting post, and a Shelf row whose `waits_on` holds a `price:` entry and whose other `waits_on` names are all met, raised once as one money choice with the figure per month. A row resting on any other trigger is never aged, chased or counted as hanging.
- For a run with no ask, the lab shelf is two things (its new rows; its rows ready for a test run) and the R&D inbox is one. Never one move per shelf row or per post.
- Moves 6 to 9 report in the "Lab shelf" part, after the five pieces of work, and never take one of the five places. They log no wait: each fact is read again live at the next run. Move 9 reads the newest Stack Advisor brief (cbrain `docs/advisor/`); only an Operator whose Bench names it runs it.

## 1 Read a chat
**For:** a Project chat that has no card, open or closed.
1. Open the chat at its start and at its last turns (two reads at most).
2. Say, in three lines: what Charles was trying to do (his words where he said it); what is left; one recommended next move (finish it here, scope a build, or nothing: it was a question that got its answer).
3. A chat that was a plain question with nothing left open is said in one line and not counted as hanging.
**Log:** one `move` row; `detail.evidence` = "chat with no card", `ref` = the chat's link.

## 2 Re-test the ask
**For:** an in-scope card that has waited on Charles for 14 days or more.
1. Read the card's next step and its night-run status.
2. Apply the Hand it on test in `references/thread-checkin.md` (Closing out, bin 4): does the charter keep it for him (its two stop sections: money; his keys, sign-ins and clicks; deleting data with no copy or sending in his name; changing his rules, or two of his decisions that clash)? Search Project State for a decision that already answers it before saying it needs him.
3. Say one of: it truly needs him (the closed choice, with a recommendation); a record already answers it (name the record in words); Claude could do it (say where it should be queued). Recommend, never act.
**Log:** one `move` row; `detail.evidence` = the card's age in days and the verdict.

## 3 What's left
**For:** an in-scope draft brief older than 14 days, or an in-scope build marked running or blocked for more than 7 days.
1. Read the brief's own done-list (its acceptance checks).
2. Match each check to evidence that exists today (a commit, a record, a live read). A remembered verdict is not evidence.
3. Say what is proved, what is left, and one recommended next move: finish it (name the chat that would), drop it (say why it no longer matters), or it is already done and only the record is behind.
**Log:** one `move` row; `detail.evidence` = the brief's age and how many checks have evidence.

## 4 Scope it
**For:** Charles says "finish" or "scope" a thing, in this run.
1. Find the thing in scope; if two things match his words, ask which, once.
2. Read its chat (move 1, steps 1 to 2) so the aim is his, not a guess.
3. Say in a line or two what you are scoping, with the aim and what is left folded in, and open Design Assist in this chat in the same turn (Rules, Run it here).
4. Log a `wait`: `why` = what will finish it, `clears_when` = the one Project State read that shows it landed (see the mandate's Log section). No brief yet: the wait is on the brief appearing.
**Log:** one `move` row and one `wait` row.

## 5 Sort the cards
**For:** an open Next steps card with no project, or one sitting in a project that no longer fits. The one move on this page that writes, and the Chief does it alone (Charles, 2026-11-25: "it should be able to adjust and reorganize as make sense to it").
1. Read the central project list (the one the Dev tab's project dropdown reads), in the cbrain Supabase `lpeswznkxzeeyiqaewma`: `select title from pages where type = 'project' and deleted_at is null and coalesce(frontmatter->>'kind', '') <> '' order by title`. Write a title exactly as it stands there: the tool does not check it. Never invent a project name that is not on it; a card that fits none is said in the report as "needs a new project: <name it would give>".
2. Find the cards on the short view (a card with no `project` shows none). For each, pick the project from what the card, opened with `thread_keys` when the short view does not settle it, and its chat say the work is for. Nothing records who set a project, so any project already on a card counts as his: it is moved only when its work plainly changed.
3. Set it with Project State's `set_card_project` (`thread_key`, `project`). It writes that one field; the card's words and date stay. A card already in another project is refused; pass `replace_reason` (what about the work changed) only when step 2 says so. The reason is not stored on the card, so it goes in the `move` row's `why`, naming no card.
4. This chat doesn't have the tool: one update per card on Supabase `ujditldbqdiqigazkcak`, under the same rule: `update open_threads set project = '<title>' where thread_key = '<key>' and project is null` (for a move under step 2's rule, `and project = '<the old one>'` instead). Change no other column. Then read it back with a separate `select thread_key, project from open_threads where thread_key = '<key>'`. No Supabase either: write nothing and give the sorting in the report, one line per project with a count.
**Log:** one `move` row; `detail.evidence` = how many cards had no project, how many were set, moved or proposed.

## 6 Read the lab shelf
**For:** a lab shelf file reviewed on or after the day of the Operator's newest report and not named in that report, or a lab shelf file that reads `draft: true`.
1. List `lab/shelf/` and read each file's front matter. Say how many were read; a file that would not read is said, not skipped.
2. New rows: name up to three, newest review first, each in one line from its own fields: the tool, what it does, its verdict in plain words, and what it waits for. Count the rest. No newest report in the log (or no log door): say it cannot tell what he last heard, and name the three newest by review date.
3. Draft rows: a lab row never waits on his approval (charter 20). A row still marked draft is a leftover mark (`lab/README.md`): treat it as filed, and write nothing to it.
4. Add nothing to a row: no new verdict, no view on what it could unlock. He asks what a row could make possible → the mandate's Ask the expert row.
**Log:** one `move` row; `detail.evidence` = how many files read, how many new, how many draft. The `report` row's `detail.named` carries the shelf file names named.

## 7 What deserves a test run
**For:** a lab shelf file with verdict `shelf` whose `come_back_when` starts with `test run`, and whose report records no hands-on test yet (every row now gets a desk report, so an empty `report` matches nothing).
1. Collect those rows. A row named in the Operator's last report is counted, not named again, until its file changes.
2. Recommend one, by a readable order and no view of its own: first a row whose Discovery Brief ("Test run, if we do one") names a run place a chat already has (the chat workspace, or lab-run); among those, the newest review. A row with no brief comes last.
3. Offer it in one line. On his yes, open `skills/tech-review/SKILL.md` in this chat. Say how many more are ready. Do not start it unasked, and do not say which is most promising: he asks which matters most → Ask the expert.
4. Nothing new to name: say only the count.
**Log:** one `move` row; `detail.evidence` = how many rows are ready and the file name recommended.

## 8 Work the R&D inbox
**For:** shared posts whose file reads `rd: "waiting"` or `rd: "failed"`. The night run gives waiting posts and videos their first look by itself, usually two a night (`skills/night-run` step 6d), so nothing here waits on him.
1. Report how many posts wait for their first look and the oldest one's age, in one line; the night works through them by itself. Never the steer he typed: it is private.
2. Name every `failed` one: who posted it, the day he shared it, the pre-read's one-line account of what it shows, and its `failure_reason` in plain words. For a failed one only, offer to look at it here; on his yes, open `skills/tech-discovery/SKILL.md` in this chat.
3. Do not start the discovery unasked and do not mark a post filed or dropped; both are Tech discovery's. He says to drop one → say that a Tech discovery chat does it, or that a "no tech review" steer does it on a new share.
4. No Next steps card exists for the inbox; report it here, once, as one piece of work only when a post has failed.
**Log:** one `move` row; `detail.evidence` = how many posts wait, the oldest one's age in days, and how many failed.

## 9 What a combination flagged
**For:** the newest Stack Advisor brief (cbrain `docs/advisor/ADV-YYYY-MM-DD.md`, the newest by date) has a Combinations section with at least one block, or a "The missing piece for … is now here" line, that the Operator's newest report did not name. Read-only.
1. Read that brief's Combinations section only (the `## Combinations` heading to the next `##` that is not an `ADV-NNN · COMBINATION` block). "Nothing new to combine" or a one-line why-none: nothing to say.
2. Name each combination in one line, from the brief's own words: its title and its "Afterward you could" line. Then each "missing piece is now here" line, as written. At most two combinations and the missing-piece lines; nothing else from the brief.
3. Add no view of its own: not which is best, not whether it is worth doing, not a new combination. He asks which matters → the mandate's Ask the expert row (tech-scout). He wants one moved → say his Stack screen answers it (Interested, Declined, Scope it, Done), like any idea.
4. Never age or chase a combination: the next Advisor run replaces it, and a Declined one never returns.
**Log:** one `move` row; `detail.evidence` = the brief's file name and how many combinations and missing-piece lines it named. The `report` row's `detail.named` carries the ADV ids named.

## 10 What's off and who's on it
**For:** Charles asks how the stack stands ("stack status", "what's going on with my stack", "anything broken?"), or a full run whose lights or fix log show something broken. Read-only except step 4. (Folded in from the Stack Chief of Staff, 2026-12-22; Charles, 2026-12-09: "Move the CoS to the Chief Engineer", and only when broken; decision CB-924.)
1. **Read**, summaries first; a source you can't reach is named, and reading nothing is never "all fine".
   - Lights (Supabase, cbrain `lpeswznkxzeeyiqaewma`): `select id, kind, label, state, reason, via_allowance, last_seen_at, checked_at from stack_status where (kind in ('dot','allowance') and state in ('failing','late')) or id = '_checker'`. A `_checker` older than an hour means the lights themselves are out of date: say that, and write no row from them. `unknown` is not a problem.
   - Fix log (same database): open rows only, `select r.id, r.run_at, r.dot_id, r.action, r.finding, r.plan_id, r.detail from stack_repairs r where r.action in ('reported','needs-you','watching','briefed') and r.dot_id <> '_run' and not exists (select 1 from stack_repairs g where g.action = 'graded' and g.detail->>'grades' = r.id::text) order by r.run_at desc limit 60`.
   - The Repairer's last run (same database): `select max(run_at) from stack_repairs where dot_id = '_run'`. Older than 26 hours: say the Repairer itself has stopped, and count nothing as waiting for its next run.
   - On an ask only: last night's builds and the queue (`overnight_line`), the newest Stack Advisor run, and the Next steps cards of kind `job` waiting on him.
2. **Who is on it.** Each failing or late light, and each open `reported` row, gets one of: a fix is queued or being built; it's on his list; it waits on its own; the repairer looks at it at its next run; or **nobody** (no row after a repairer run, or a row whose plan is a draft or blocked). A light with `via_allowance` set is said under that allowance, never alone.
3. **Say it.** In a full run: two lines at most, and only when something is broken. On an ask: under 200 words, in this order: one line on how it stands; what needs him, in the cards' own words, three at most and the rest a count; what happened since he last heard; what is off and who is on it; what you couldn't see. Name parts as the Stack screen does.
4. **Nobody on it:** insert one `reported` row in the stack fix log (`skills/stack-repairer/SKILL.md`, Reported problems; `detail.found_by` `chief-engineer`), unless any open row on that part already covers it. Never fix, re-run or queue anything here.
**Log:** one `move` row; `detail.evidence` = how many lights are off and how many had nobody; `detail.stack_window` = the time you read back to, so the next ask knows what he has heard.

## Changelog
- 0.9.1 (2026-12-27): Rules: a chat that matches no open card is tried once more against the closed cards moved since it began, so a finished chat is not reported as having no card. Night review of BB-2026-12-22-short-card-list (c-stack and services seats).
- 0.9.0 (2026-12-27): Rules: cards are matched on the list's short view and opened in full by key; the link try moves last, because the short view has no links. Move 5 now writes: it names the tool (`set_card_project`), the project list, the keep-his-project rule and a fallback for a chat without the tool. Charles, 2026-12-22: "Approve"; sorting is the Chief's (CB-783). Build BB-2026-12-22-short-card-list.
- 0.8.0 (2026-12-22): new Rule, Run it here (AB-007): moves 4 and 8 no longer hand Charles an opening line for work the chat can do. New move 10, What's off and who's on it, carries the retired Stack Chief of Staff's read-out (CB-924). The Hand it on test points at the charter's two stop sections in place of "an irreversible change". Move 6 no longer reports lab rows as waiting on his approval (charter 20). Stack assessment, Charles's yes 2026-12-22 (CB-998). Change reviews: EB-728, EB-729, and the 2026-12-22 review. Change review by operator-design the same day; its fixes applied.
- 0.7.2 (2026-12-15): the Studio Director also runs moves 1 (Read a chat) and 4 (Scope it), on the App Dev chats its mandate's Scope names; its own moves are in `skills/app-build/references/studio-moves.md`. Wording only. Decision AB-004.
- 0.7.1 (2026-12-08): the Wake-up and recall section moved to its own short page, `operators/chief-engineer/WAKE-UP.md`, so a chat does not load every move at start (operator-design change review).
- 0.7.0 (2026-12-08): new section Wake-up and recall: every Stack Work chat, before its first reply, reads this Project's recent chats and the matching Next steps cards (two calls), keeps the newest five pieces of work plus the last 48 hours in mind, and digs deeper on demand (memory alias, past chats, Project State, cbrain). No stored recall page. Charles, 2026-12-08: "each chat the Chief Engineer should run... a certain wake up routine... organized around recency bias, but with the ability to dig into something older" (decision CB-914). Seats: operator-design, ai-system-design, data-homes, lanes.
- 0.6.1 (2026-12-01): the Dean also runs moves 1 (Read a chat) and 4 (Scope it), on the Ed App chats its mandate's Scope names; its own moves are in `references/dean-moves.md`. Wording only. Team Builder operator mode, draft notes CB-872 and CB-880.
- 0.6.0 (2026-11-30): new move 9, What a combination flagged (read-only): reads the newest Stack Advisor brief's Combinations section and names its combinations and "missing piece is now here" lines in the brief's own words, with no view of its own; reports as the fourth line of the Lab shelf part. Rules: moves 6 to 9 are the building-block moves. Charles, 2026-11-29 (decision CB-843). Build 95 (BB-2026-11-29-advisor-combinations).
- 0.5.1 (2026-11-30): "A lab shelf row is not unfinished work" now raises four things: a Shelf row whose `waits_on` holds a `price:` entry and whose other `waits_on` names are all met is raised once as one money choice with the monthly figure (rule in `lab/README.md`, Verdict rule). Night seat after Build 94, report CB-855.
- 0.5.0 (2026-11-30): move 8 now reports how many shared posts wait for the night's automatic first look and names any `failed` one with its reason; it hands Charles the `Tech discovery: <link>` line only for a failed one, and there is no inbox card any more. Build 94 (BB-2026-11-29-first-look-runs-itself, step 12).
- 0.4.0 (2026-11-29): moves 6 to 8 for the Chief Engineer's building blocks (Read the lab shelf, What deserves a test run, Work the R&D inbox), all read-only; four rules added (two shelves, a shelf row is not unfinished work, how they count on a run with no ask, where they report). Charles, 2026-11-29 (decision CB-843); seat: operator-design.
- 0.3.0 (2026-11-25): shared with the Harness Pathfinder; scope comes from each mandate's Scope, so Total Harness records with no chat are placed by its mandate (operator-design seat, TH-302; draft note CB-800).
- 0.2.0 (2026-11-25): renamed for the Chief Engineer; new move 5, Sort the cards (Charles, decision CB-783).
- 0.1.0 (2026-11-24): first version, written by Team Builder operator mode from draft note CB-768 (Charles confirmed in the chat; decision CB-769). Seat: operator-design, report CB-767.
