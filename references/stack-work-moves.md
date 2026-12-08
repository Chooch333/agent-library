# Stack work moves — bench page for the Chief Engineer and the Harness Pathfinder (0.7.0)

Moves for the Operators at `operators/chief-engineer/MANDATE.md` and `operators/harness-pathfinder/MANDATE.md` (the Dean, `operators/dean/MANDATE.md`, also runs moves 1 and 4 on its Ed App chats), run by `skills/operator-run/SKILL.md`. A run fetches this page only when its Bench picks one of these moves, and reads only that section. No skill owns the Next steps list, the shelf and the board together, so this page sits beside `references/thread-checkin.md` (operator-design seat, 2026-11-24).

## Rules for every move
- Writes nothing but the run's own log rows. No card is opened, reworded, closed or reopened here; no brief is shelved.
- In scope means what the running Operator's mandate says under Scope. For the Chief Engineer: a chat of the Stack Work Project, and the card, design-board topic, brief or build that carries that chat's link or board tag. For the Harness Pathfinder: its pushes, including Total Harness records with no chat on them. Anything the mandate does not place is not placed; say how many, once per report, never item by item.
- Matching a chat to its card. The link alone is not enough: a chat in this Project checks in with its session link, and the past-chat tools list the same chat under a different link (build-day test, 2026-11-24: the one chat that had a card matched nothing by link). Try in this order and stop at the first hit: the same link; the card's board tag (DA-MMDD-slug) found in the chat; the card's chat label equal to the first line of the chat's first message; a card opened within a day of the chat's start whose name plainly names the same work. Say "no card" only after all four miss.
- Listing the chats. One past-chats call returns only a few chats (five on 2026-11-24, whatever number is asked for). Page back with `before` until twenty chats or fourteen days are covered, five calls at most; say how far back the run saw.
- What a chat was for is re-read from the chat every time (past-chat tools: find the spot, read one page). Never from the log, a past report or memory.
- A card's night-run status (stand, done, left, verdict) is read as written. Do not re-derive it.
- At most five pieces of work per report, oldest first; the rest is a count. Never read a list back to Charles.
- Plain words to Charles: things by their titles, no ids, tags, table or tool names.
- The day marks below (14 and 7) are Inferred; nobody chose them. Change them in the mandate, not here.
- Two shelves, never mixed up. "The shelf" in moves 1 to 5 is Project State's shelf of briefs. Moves 6 to 8 are about the R&D lab shelf (agent-library `lab/shelf/`, fields in `lab/README.md`) and the shared posts waiting for R&D (yt-relay `posts/`, fields in its `posts/README.md`); to Charles, "the lab shelf" and "the R&D inbox". Only an Operator whose Bench names moves 6 to 8 runs them.
- A lab shelf row is not unfinished work. Only four things there are ever raised: a row whose own trigger reads "test run" with no report, a row still marked draft, a waiting post, and a Shelf row whose `waits_on` holds a `price:` entry and whose other `waits_on` names are all met, raised once as one money choice with the figure per month. A row resting on any other trigger is never aged, chased or counted as hanging.
- For a run with no ask, the lab shelf is two things (its new rows; its rows ready for a test run) and the R&D inbox is one. Never one move per shelf row or per post.
- Moves 6 to 9 report in the "Lab shelf" part, after the five pieces of work, and never take one of the five places. They log no wait: each fact is read again live at the next run. Move 9 reads the newest Stack Advisor brief (cbrain `docs/advisor/`); only an Operator whose Bench names it runs it.

## Wake-up and recall (the Chief, every Stack Work chat)
**For:** every chat in the Stack Work Project, right after the mandate and before its first reply, so Charles picks up where he left off (Charles, 2026-12-08, decision CB-914). Not a run and not a move: it logs nothing and writes nothing. Skipped when the first message starts `Check in` or `Chief:` (the full run reads everything live) and in scheduled runs. Only the Chief does it; other Operators do not, unless Charles asks.

No stored recall page. The recall is worked out at read time from the records each chat already keeps: its own Next steps card, written every turn, and this Project's past chats. (A night-built page was weighed and dropped: the night run cannot read this Project's chats, and a nightly copy is up to a day stale on the days Charles runs chats in parallel. Seats: operator-design, ai-system-design, data-homes, lanes, 2026-12-08.)

1. **Recent chats.** One past-chats call in this Project, n 6, no paging. This gives the last pieces of work touched however long ago (so a weekend gap does not empty it), with titles and what Charles asked.
2. **Cards.** One Next steps read (open cards). Keep the cards that match those chats (the matching rule above), plus any card moved in the last 48 hours that is plainly Stack Work work. Cards from other Projects are left out.
3. **Tiers, kept in mind, never read back to him.** Where he left off: the newest five pieces of work plus anything moved in the last 48 hours, each as what he was after, where it stands, what is next. The rest of the last 14 days: title only. Older: nothing; the Project memory listing, already in context with its aliases and dates, is the index to it at no cost.
4. **Budget.** Two calls; aim under about 10K tokens. Nothing else before the first reply.

**Using it.**
- No "picking up from…" opening line. When a reply leans on a recall item, say its age in words ("as of this morning's chat").
- One line only when a read failed or a door is missing ("I couldn't see your recent chats, so I'm working from the cards"). Never "nothing recent" from a read that did not happen.
- Recall shapes a first reply only. It never backs a move, a close, a "done", or a run's Scope: before acting on a recall item, re-read its source (the chat or the card). Labelled Inferred where it is shown.
- A chat started minutes ago can be missing from the past-chat list (lanes, 2026-12-08); its card is fresher. When Charles mentions other work from today, re-read the cards (one call).

**Dig deeper.** When Charles names something (a part, a build, a chat, "the thing from yesterday") that matches no recall title and no memory alias, dig before answering, stopping at the first source that answers: (1) the memory file whose alias matches, (2) this Project's past chats by topic search, (3) Project State search, (4) cbrain search. Missing from the recall means "not recent", never "doesn't exist". Not found anywhere: say what was checked. Work done in a Total Harness or FAW chat is not in this Project's chats; Project State is where it shows.

## 1 Read a chat
**For:** a Project chat that has no card, open or closed.
1. Open the chat at its start and at its last turns (two reads at most).
2. Say, in three lines: what Charles was trying to do (his words where he said it); what is left; one recommended next move (finish it here, scope a build, or nothing: it was a question that got its answer).
3. A chat that was a plain question with nothing left open is said in one line and not counted as hanging.
**Log:** one `move` row; `detail.evidence` = "chat with no card", `ref` = the chat's link.

## 2 Re-test the ask
**For:** an in-scope card that has waited on Charles for 14 days or more.
1. Read the card's next step and its night-run status.
2. Apply the Hand it on test in `references/thread-checkin.md` (Closing out, bin 4): is it a key, sign-in or setting only he has, money, an irreversible change, a change to his rules, a clash between two of his decisions, or a direction no record backs? Search Project State for a decision that already answers it before saying it needs him.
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
3. Give him one line to say that opens the Design Assist chat for it, with the aim and what is left folded in. The run does not load Design Assist itself.
4. Log a `wait`: `why` = what will finish it, `clears_when` = the one Project State read that shows it landed (see the mandate's Log section). No brief yet: the wait is on the card for that Design Assist chat appearing.
**Log:** one `move` row and one `wait` row.

## 5 Sort the cards
**For:** an open Next steps card with no project, or one sitting in a project that no longer fits. The one move on this page that writes, and the Chief does it alone (Charles, 2026-11-25: "it should be able to adjust and reorganize as make sense to it").
1. Read the central project list (the one the Dev tab's project dropdown reads). Never invent a project name that is not on it; a card that fits none is said in the report as "needs a new project: <name it would give>".
2. For each such card, pick the project from what the card and its chat say the work is for. A card he sorted himself is moved only when its work plainly changed.
3. Set it through Project State's tool for a card's project. No such tool exists yet (2026-11-25: the field is written only from the Dev tab): until it does, write nothing and give the sorting in the report, one line per project with a count.
**Log:** one `move` row; `detail.evidence` = how many cards had no project, how many were set or proposed.

## 6 Read the lab shelf
**For:** a lab shelf file reviewed on or after the day of the Operator's newest report and not named in that report, or a lab shelf file that reads `draft: true`.
1. List `lab/shelf/` and read each file's front matter. Say how many were read; a file that would not read is said, not skipped.
2. New rows: name up to three, newest review first, each in one line from its own fields: the tool, what it does, its verdict in plain words, and what it waits for. Count the rest. No newest report in the log (or no log door): say it cannot tell what he last heard, and name the three newest by review date.
3. Draft rows: say how many wait on his approval and name the oldest. Approving is done in the Tech discovery or Tech review chat that wrote the row.
4. Add nothing to a row: no new verdict, no view on what it could unlock. He asks what a row could make possible → the mandate's Ask the expert row.
**Log:** one `move` row; `detail.evidence` = how many files read, how many new, how many draft. The `report` row's `detail.named` carries the shelf file names named.

## 7 What deserves a test run
**For:** a lab shelf file with verdict `shelf`, come_back_when `test run`, an empty `report` and no draft mark.
1. Collect those rows. A row named in the Operator's last report is counted, not named again, until its file changes.
2. Recommend one, by a readable order and no view of its own: first a row whose Discovery Brief ("Test run, if we do one") names a run place a chat already has (the chat workspace, or lab-run); among those, the newest review. A row with no brief comes last.
3. Give him the one line that starts it: `Tech review: <tool>`, as a new chat's first message. Say how many more are ready. Do not start the test, and do not say which is most promising: he asks which matters most → Ask the expert.
4. Nothing new to name: say only the count.
**Log:** one `move` row; `detail.evidence` = how many rows are ready and the file name recommended.

## 8 Work the R&D inbox
**For:** shared posts whose file reads `rd: "waiting"` or `rd: "failed"`. Since Build 94 the night run gives one waiting post a night its first look by itself (`skills/night-run` step 6d), so nothing here waits on him.
1. Report how many posts wait for their first look and the oldest one's age, in one line; the night takes them one a night. Never the steer he typed: it is private.
2. Name every `failed` one: who posted it, the day he shared it, the pre-read's one-line account of what it shows, and its `failure_reason` in plain words. For a failed one only, give him the line that starts a chat on it: `Tech discovery: <the post's link>`, as a new chat's first message.
3. Do not start the discovery and do not mark a post filed or dropped; both are Tech discovery's. He says to drop one → say that a Tech discovery chat does it, or that a "no tech review" steer does it on a new share.
4. No Next steps card exists for the inbox; report it here, once, as one piece of work only when a post has failed.
**Log:** one `move` row; `detail.evidence` = how many posts wait, the oldest one's age in days, and how many failed.

## 9 What a combination flagged
**For:** the newest Stack Advisor brief (cbrain `docs/advisor/ADV-YYYY-MM-DD.md`, the newest by date) has a Combinations section with at least one block, or a "The missing piece for … is now here" line, that the Operator's newest report did not name. Read-only.
1. Read that brief's Combinations section only (the `## Combinations` heading to the next `##` that is not an `ADV-NNN · COMBINATION` block). "Nothing new to combine" or a one-line why-none: nothing to say.
2. Name each combination in one line, from the brief's own words: its title and its "Afterward you could" line. Then each "missing piece is now here" line, as written. At most two combinations and the missing-piece lines; nothing else from the brief.
3. Add no view of its own: not which is best, not whether it is worth doing, not a new combination. He asks which matters → the mandate's Ask the expert row (tech-scout). He wants one moved → say his Stack screen answers it (Interested, Declined, Scope it, Done), like any idea.
4. Never age or chase a combination: the next Advisor run replaces it, and a Declined one never returns.
**Log:** one `move` row; `detail.evidence` = the brief's file name and how many combinations and missing-piece lines it named. The `report` row's `detail.named` carries the ADV ids named.

## Changelog
- 0.7.0 (2026-12-08): new section Wake-up and recall: every Stack Work chat, before its first reply, reads this Project's recent chats and the matching Next steps cards (two calls), keeps the newest five pieces of work plus the last 48 hours in mind, and digs deeper on demand (memory alias, past chats, Project State, cbrain). No stored recall page. Charles, 2026-12-08: "each chat the Chief Engineer should run... a certain wake up routine... organized around recency bias, but with the ability to dig into something older" (decision CB-914). Seats: operator-design, ai-system-design, data-homes, lanes.
- 0.6.1 (2026-12-01): the Dean also runs moves 1 (Read a chat) and 4 (Scope it), on the Ed App chats its mandate's Scope names; its own moves are in `references/dean-moves.md`. Wording only. Team Builder operator mode, draft notes CB-872 and CB-880.
- 0.6.0 (2026-11-30): new move 9, What a combination flagged (read-only): reads the newest Stack Advisor brief's Combinations section and names its combinations and "missing piece is now here" lines in the brief's own words, with no view of its own; reports as the fourth line of the Lab shelf part. Rules: moves 6 to 9 are the building-block moves. Charles, 2026-11-29 (decision CB-843). Build 95 (BB-2026-11-29-advisor-combinations).
- 0.5.1 (2026-11-30): "A lab shelf row is not unfinished work" now raises four things: a Shelf row whose `waits_on` holds a `price:` entry and whose other `waits_on` names are all met is raised once as one money choice with the monthly figure (rule in `lab/README.md`, Verdict rule). Night seat after Build 94, report CB-855.
- 0.5.0 (2026-11-30): move 8 now reports how many shared posts wait for the night's automatic first look and names any `failed` one with its reason; it hands Charles the `Tech discovery: <link>` line only for a failed one, and there is no inbox card any more. Build 94 (BB-2026-11-29-first-look-runs-itself, step 12).
- 0.4.0 (2026-11-29): moves 6 to 8 for the Chief Engineer's building blocks (Read the lab shelf, What deserves a test run, Work the R&D inbox), all read-only; four rules added (two shelves, a shelf row is not unfinished work, how they count on a run with no ask, where they report). Charles, 2026-11-29 (decision CB-843); seat: operator-design.
- 0.3.0 (2026-11-25): shared with the Harness Pathfinder; scope comes from each mandate's Scope, so Total Harness records with no chat are placed by its mandate (operator-design seat, TH-302; draft note CB-800).
- 0.2.0 (2026-11-25): renamed for the Chief Engineer; new move 5, Sort the cards (Charles, decision CB-783).
- 0.1.0 (2026-11-24): first version, written by Team Builder operator mode from draft note CB-768 (Charles confirmed in the chat; decision CB-769). Seat: operator-design, report CB-767.
