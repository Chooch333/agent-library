# Harness moves — the Harness Pathfinder's bench page (0.4.3)

Moves for the Operator at `operators/harness-pathfinder/MANDATE.md`, run by `skills/operator-run/SKILL.md`. A run fetches this page only when its Bench picks one of these moves, and reads only that section. No skill owns the Total Harness plans, the R&D handoffs and the lab files together, so this page sits beside `references/stack-work-moves.md`, whose Rules for every move (matching a chat to its card, paging the chats, five pieces per report, plain words, Inferred day marks) apply here too.

## Rules for every move
- Writes nothing but the run's own log rows, except §6 Keep house (as its steps say), §2's close on his yes (one decision, and the question resolved with it) and §3's Workflows card on his word. No brief or lab file is written here.
- A push is the mandate's (Scope). All the briefs and builds of one speed run are one push: name it once.
- Never run, check or restart a workflow, and never open a follow-up build for a check.

## 1 Needs the stack
**For:** an in-scope brief or build that is blocked.
1. Read the plan's blocker and its executor report.
2. Match what it is blocked on against the dots of cbrain `concepts/stack-map.md` (search for the part by name; never read the whole file).
3. A stack part: give Charles one line that opens a Design Assist chat in the Stack Work Project for that change, naming the push it unblocks, so the change lands in the Chief Engineer's scope. Log a `wait`: `why` = the stack change, `ref` = the blocked plan, `clears_when` = `plan <id>: status not blocked`.
4. Not a stack part: say in one line what it waits on. A click only he can make → name the card it sits on; anything else → run `references/stack-work-moves.md` §3 on it.
**Log:** one `move` row; `detail.evidence` = "blocked on a stack part" or "blocked on something else".

## 2 Handoff waiting
**For:** an open R&D handoff question older than 14 days with no plan.
1. Read the question, its thread and the lab report or card it points to (`lab/reports/`).
2. Say in one line what new reach it offers, and whether an open push or an active speed run (`lab/speed-run.md`) wants it now.
3. Recommend one: scope it (on his yes, in this chat: "next handoff" only when this is the oldest open handoff, otherwise Design Assist on the one named), or close it. When he says yes to a close, close it in this chat, then and there; never recommend the same close again: the chat logs a decision and resolves the question with that decision linked, as the kids' explainer handoff was closed on Total Harness.
**Log:** one `move` row; `detail.evidence` = the question's age in days and the recommendation.

## 3 Call it established
**For:** a push with a decision tagged `established` and that push's own tag (`speed-run-<slug>` or its build tag) that still has an open brief or card.
1. Read the decision (his words) and the push's open briefs and cards.
2. Recommend closing each open card and finishing or dropping each open brief, by title; if its Workflows card is not Live, canonize it here (`skills/workflow` §5): his word that it is established is the ask; and taking its line off `lab/speed-run.md` if it is there (the chat does that under AGENT.md's skills).
3. Name what sustains it, one of: an expert to grow (the Expert Desk's grow, in this chat on his yes), another Operator (`skills/operator-setup`, in this chat on his yes), or nothing (its own skill already runs it). An expert or Operator already on the bench that covers it is named instead.
4. Look one or two steps ahead: name the next one or two capabilities or projects this new reach opens. Start from the shelf rows whose `waits_on` or `needs_beside` name it or what it `gives`, and from their `could_unlock` lines; seat tech-scout (the mandate's Ask the expert row) only where none says. Every step is Inferred. Say what would start each (as §4 step 4).
5. Once reported, the push leaves the Pathfinder's work: a later run names it only while a brief or card of it is still open, once per report, as "established, loose ends left".
**Log:** one `move` row; `detail.evidence` = the decision's id, how many open items it has, and the shelf file names it named as next.

## 4 Adopt next
**For:** a lab shelf file reviewed on or after the day of the Operator's newest report and not named in it. Never a `never` row or a `draft: true` row. The Chief Engineer reads the same rows with no view of its own (`references/stack-work-moves.md` §6, §7); the lean toward adopting is this move's (Charles, 2026-12-03).
1. Read the rows `references/stack-work-moves.md` §6 step 1 reads, the same way.
2. Lean toward adopting. Weigh each candidate for what it adds to Claude's reach (multimodal, agentic, embodied) and what it joins with, not only for a job that needs it today. Take up to three: rows whose `waits_on` is empty, then rows with a `could_unlock`, newest review first.
3. For each, what it opens one or two steps out, joined with a part he runs or another shelf row: start from its `could_unlock` line, filed when Tech discovery seated tech-scout. Seat tech-scout once (mode B, the mandate's Ask the expert row) only for the rows whose `could_unlock` is empty. Every step is Inferred; nothing is called proven.
4. For each, say what would start it (`references/stack-work-moves.md`, Rules, Run it here). `Tech review: <tool>` when the row has had no hands-on test and its `come_back_when` does not start with `test run` (the Chief's move 7 names those); otherwise Design Assist on the push it would start; either one in this chat, on his yes. Do not start it unasked. A price in `waits_on` is not raised here: the Chief's Lab shelf report carries it once (`lab/README.md`, Verdict rule).
5. Count the rest read. A row named in the last report is counted, not named again, until its file changes.
**Log:** one `move` row; `detail.evidence` = how many files read, how many candidates, the file names named. The `report` row's `detail.named` carries those file names.

## 5 Where we go next
**For:** every full run, first (Charles, 2026-12-08: "You're my pathfinder. You need to be telling me where we go next in this journey"; decision TH-711).
1. Read the harness map (cbrain `concepts/harness-map.md`): its steps, phases and blocks are structure only. Read status from Project State: total-harness tasks and plans joined by `legacy_ref = harness-map#<block id>` and by `block-<n>` tags on plans. A block with no plan, task or tag on it is not started; say so as a fact you checked.
2. Pick the destination: the earliest phase in the map's order with a block not yet reached, weighed against his Goal's three reaches (multimodal, agentic, embodied): name which reach has the least. One destination, in plain words, with one line on why.
3. What stands in the way today: the live facts only. Count Next steps cards waiting on him that are in scope (Scope's matching rule), and say separately how many wait on him across the whole list when that is what slows the destination. Name the one or two biggest kinds.
4. One to three moves toward it, in order, each: what it does · dollars · his hours · what starts it (here on his yes, or the line, by the Run it here rule). Dollars and hours are Inferred unless read from a price page or a record; say which. A move that needs money is named as a money stop, never started.
5. Push back where the order matters (e.g. adding reach that only adds cards waiting on him).
**Log:** one `move` row (`detail.move` `where-next`); `detail.evidence` = the destination's block ids, the in-scope and total waiting counts, and what was checked to call a block not started.

## 6 Keep house
**For:** every full run, first; and any Total Harness chat turn where Charles asks about the list or where things stand (the wake-up's card read is not one) (Charles, 2026-12-08, TH-715). This is the one move that writes beyond the log.
1. Read the whole Next steps list with `list_open_threads`, `view: "short"` (a reply that does not say `view: "short"` is the full list: use it, don't call again). Before any merge or close, open the cards it touches in full with `thread_keys` (up to 50 at once): the short view leaves out chat links, checked lines and the end of a long next step. Act only on game-maker cards, lab cards, and cards of Total Harness chats and efforts; leave Stack Work chats' cards (the Chief Engineer's), the Dean's cards (thread_key `ed-app:`, or matched to an Ed App chat; never merged into an effort) and the Project Manager's cards and personal-folder cards alone. Fires on a full run or when Charles asks about the list, never on every turn.
2. Close, `status: done`: every `game-maker` card whose game is built and playable (closed_how "game built; launch is the boys' call in Gaming Lab"); every `tech-discovery` and `tech-review` card (closed_how "lab review off the list; brief or report filed by the lab" or, if its file is not on the lab shelf, "lab review off the list; report not yet filed", and name that one in the report's Lab line).
3. Close, `status: dropped`: every card a newer record answered, replaced or made moot. Check the newer record before closing (a plan's status, a decision, a later card, the stack map). closed_how names it in words.
4. Group what is left by effort: a speed run or workflow (its `speed-run-<slug>` or `workflow-<slug>` tag, or its title), else a campaign. Where an effort has two or more open cards, merge them into the effort's existing card if one exists, else open one card for it (thread_key `effort:<slug>`, kind `speed-run` for a speed run, else `chat`), next_step the one closed choice that moves the effort most, context listing the other open items as `left`, `chats` carrying every merged card's chat links; then close each merged card (closed_how "merged into <effort>"). One card already serving the effort: update it instead of opening another.
5. Order: efforts closest to a workflow first (a workflow is one starting prompt that ends in a fully resolved outcome).
6. Chat content: read the Project's chats since the newest report (past-chat tools). For each decision of Charles's not yet in Project State, log it (AGENT.md, Charles's corrections and decisions). Add a Project memory line for what will still matter in a month; fix or remove one a newer record contradicts (AGENT.md, Memory stays current). No report of what was pruned.
**Log:** one `move` row (`detail.move` `keep-house`); `detail.evidence` = counts closed (games, lab, obsolete), merged, effort cards opened or updated, decisions logged, memory files touched.

## Changelog
- 0.4.3 (2026-12-27): §6 step 1 reads the Next steps list with `view: "short"` and opens cards in full by key before any merge or close. Build BB-2026-12-22-short-card-list (Charles, 2026-12-22: "Approve").
- 0.4.2 (2026-12-22): §2 closes a handoff in the same chat on Charles's yes instead of recommending it again; §2, §4 and §5 follow the Run it here rule in `references/stack-work-moves.md` (AB-007). Stack assessment, Charles's yes 2026-12-22 (CB-998). Change review by operator-design the same day; its fixes applied.
- 0.4.1 (2026-12-08): §3 step 2 names an established push whose Workflows card is not Live (read-only). Change review EB-679, applied per Charles.
- 0.4.0 (2026-12-08): §6 Keep house (finished games and lab reviews off the list, obsolete cards dropped, one card per effort, efforts nearest a workflow first, chat content organized: decisions logged, memory added and pruned). Charles, 2026-12-08, TH-715.
- 0.3.0 (2026-12-08): §5 Where we go next (every full run, first): destination from the harness map with status through `legacy_ref` and `block-<n>` tags, in-scope card counts, one to three moves with Inferred dollars and hours. Charles, 2026-12-08, TH-711; change review TH-712 (operator-design).
- 0.2.0 (2026-12-03): §4 Adopt next (read-only: up to three new shelf rows to take on as new pushes, what each opens one or two steps out from its `could_unlock` line or with tech-scout seated where it is empty, the line that starts each; reads the rows §6 of stack-work-moves reads and leaves test runs and prices to the Chief's moves); §3 adds a look one or two steps ahead once a push is established. Charles, 2026-12-03: the Pathfinder "eager to adopt things", "thinking one or two steps ahead"; decision TH-653. Seat: operator-design (change review).
- 0.1.0 (2026-11-25): first version, written by Team Builder operator mode from draft note CB-800 (Charles confirmed in the chat, TH-305). Seat: operator-design, reports TH-302 and TH-304.
