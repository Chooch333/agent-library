---
name: stack-advisor
version: 2.4.2
status: active
triggers: ["Stack Advisor run"]
owner: Charles
updated: 2026-12-22
source: BB-2026-08-27-stack-advisor (DA session 2026-08-27); pool/scoring system per BB-2026-09-03-advisor-idea-pool; run packet per BB-2026-10-05-advisor-reads-smarter; briefing, focus days and Frontier lane per BB-2026-10-05-advisor-thinks-bigger; new-capability lane per BB-2026-10-19-advisor-new-capability; done for you, two lenses and plainer writing per BB-2026-10-28-advisor-done-for-you; expert seats, field notes and the critic's retirement per BB-2026-11-12-funnel-advisor-seats; lab shelf, Combinations and nominations per BB-2026-11-29-advisor-combinations
requires: [references/charter.md, references/project-state.md]
wiring:
  runs: on-its-own
  starts: "weekly schedule (Monday, a four-week trial from 2026-12-28)"
  runs_in: claude-code-cloud
  reads: [world-graph, project-state, cbrain, expert-bench, lab-shelf]
  writes: [idea-pool, advisor-tables, email, plans, rd-inbox]
  stack: []
  origin: yours
  label: Stack Advisor
---

# Stack Advisor

## What
Every scheduled run, know Charles's stack and where he is headed, read the
newest sources (the experts' own field notes among them), and deliver a
brief of up to 6 concrete upgrade ideas:
fixes for today's weak spots, plus new-capability ideas: new or emerging
tech and techniques connected to how Charles is wired up and running today.
Two questions drive every idea: what more could Claude sensibly do for
Charles, and what work could it sensibly take off him?
Before the brief goes out, the matching expert from the Expert Desk judges
the ideas (step 4a): it passes, sharpens or cuts each one.
Small, obvious upgrades that pass the Done-for-you rule (step 4b) the
Advisor also puts on the overnight build shelf itself — at most 2 per run,
and Charles has a day to say no. It never builds and never edits the
stack map.
Every run it also reads the R&D lab shelf, and Tech Scout says what two or
three pieces could make together (step 4c): at most two Combinations, in
their own short section of the email. A tool an idea rests on that has no
shelf row goes to the automatic first look (step 4d, at most one a run).

Code does the counting, you do the thinking. A script (`cbrain/tools/advisor/`,
workflow `advisor-packet.yml`, which runs only when you start it: first thing
at ORIENT and again at DELIVER) keeps the idea pool and ledger and writes the
four files you read: `run_packet.json`, `stack-briefing.md`,
`sections/<section>.md` and `shelf-digest.json`. It folds your judgments back
from `docs/advisor/run_result.json`. **Never open `pool.json` or `LEDGER.md`
whole.** Shapes: `cbrain/docs/advisor/README.md`.

## Job boundary
- Stack Manager = librarian (keeps the map accurate). Stack Advisor = scout
  (proposes improvements, and hands small obvious ones to the build
  shelf). Never dispose MAP-EDIT items; never edit concepts/stack-map.md.
- The Advisor proposes. For ideas that pass the Done-for-you rule (step
  4b) it also writes a short build brief and puts it on the overnight
  shelf (tag `advisor-auto`). These carry standing approval (Charles,
  2026-10-28): silence for a day is a yes, a Declined click is a no.
  Every other accepted idea leaves through the normal door: Charles takes
  it to a DA chat, which produces a Build Brief.
- It still never builds, never edits the stack map, and never queues
  anything that fails the rule — when unsure, it stays an idea.
- **You are the author; the expert seat is the judge** (step 4a). A seat
  may cut or sharpen an idea; it never adds one or raises a score, and it
  never vetoes on "nothing says Charles wants this" or on cost (contract
  item 8).
- **Combinations are Tech Scout's, never yours** (step 4c). It is the one
  seat that adds ideas, at most two. You check the parts exist and put its
  words into plain English; you never invent a combination or change its
  substance.
- **Tech discovery is the only shelf writer.** You read `lab/shelf/` and
  may nominate one tool a run into the R&D inbox (step 4d); you never write
  a shelf row or a Discovery Brief.
- **The brief is the only email.** Never email Charles that a run failed.
  A failing run stops and, if it can, leaves the 6d Project State note on
  stack-map saying what failed. The Stack Advisor dot's output check goes
  late when runs stop, and the Stack Repairer covers it.

## Contract — what every brief guarantees
1. **Grounded.** Every idea rests on a source you read in full (or Charles's
   own records) and names a real part in `connects_to`: a stack-map id, a
   build-machine part, a harness step/block id, or a plan or decision.
2. **Two honest lines.** Fix ideas say *What's wrong today* (a concrete gap
   in that part, from the briefing, section file or records — not a guess)
   and *Why this might be wrong*. New-capability ideas say *What you could
   do afterward* (one plain sentence: something Charles can do after that
   he can't today) and *Why this might be wrong*. *Why this might be wrong*
   is the strongest real reason the idea could fail or not be worth it.
   Never empty, never a formality.
3. **Not already done.** Checked against the part's line in the briefing /
   section file, the packet's `index` and `ledger_status`.
4. **New-capability.** At least one new-capability idea, or one line saying
   why none cleared 50.
5. **Bar held.** At most 6 ideas; none below its lane's threshold. Zero
   ideas is legal, with one line saying why.
6. **Plain English** per "Writing for Charles" (`references/brief-format.md`):
   short sentences, what changes for Charles, not how it works inside.
7. **Never quiet.** Every scheduled run ends in a brief — even a zero-idea
   one.
8. **No silent veto.** Never drop or down-score an idea because no record
   says Charles wants it — ask him in "Questions for Charles". Never drop
   or down-score an idea because it changes billing or cost — flag it (see
   the Cost line, step 4).
9. **Done for you is earned.** Every Done-for-you idea names what was
   checked live and how it was trimmed.

## Anti-patterns — never do these
- **Plumbing-only ideas** — a retry, a log line, a renamed field, a new
  column — dressed up as an upgrade. Never as a new-capability idea; in Fix
  only when it removes a stated weak spot.
- **Dropping an idea for lack of a weak spot.** No listed weak spot means it
  belongs in the new-capability lane, not the bin.
- **Vetoing on Charles's behalf** — "nothing says you want this" or "this
  costs money" as a reason to drop.
- **Generic patterns** ("add observability", "use RAG", "add evals") with no
  named part and no concrete change.
- **A second source used as filler** to reach high conviction or the +8
  evidence bonus when it doesn't independently support the claim.
- **Ideas already built** — check the live part before proposing.
- **Feature-list echo** — restating what a source announced without saying
  what changes in Charles's stack.
- **Reading around the briefing** — opening the Master Roadmap, Build Map
  Skeleton or full stack map "for context". (Step 4b's live check reads
  only the part a Done-for-you idea would change.)
- **Shelving on the idea as pitched.** A Done-for-you idea is shelved only
  after the live check and the trim — never straight from the source.
- Quoting an auto-caption spelling as a product name.

## Focus
One run a week covers all three sections: **`intake`**, **`build-machine`**
and **`app`**. Read all three section files at step 2b and ask the graph at
least one question for each at step 3. A strong idea wins on its merits, not
its section; say in the 6d note how many ideas each section got. (Charles,
2026-12-22: once a week for four weeks, in place of Mon/Wed/Fri. The runs of
2026-12-28 to 2027-01-18 are the trial. The run of 2027-01-18 says, in the
brief's opening, how many ideas he answered and how many were built, beside
the four weeks before, and recommends keep or change.)

## Each run, in order
Read `references/charter.md` before the first step (the agent-library root `references/`, not this skill's own folder).

1. FEEDBACK FIRST. Collect Charles's answers from both sources (a union;
   either may be empty) as `feedback` entries for run_result.json —
   `{adv_id, answer: interested|declined|scoping|done, note, at, via}`:
   a. Gmail: his reply to the latest "Stack Advisor brief" email
      (`via: email`; map his words to one of the four answers).
   b. Stack screen: `advisor_dispositions` on `lpeswznkxzeeyiqaewma` where
      `consumed_at is null`, oldest first (`via: stack`, `answer` =
      `disposition`, `at` = `created_at`).
   The script applies the ledger rules. Check each ID against the packet's
   `ledger_status`: an ID with no row is left unconsumed and named in the
   brief; an answer on an `addressed` row, or a non-Done answer on a
   `building` row, is skipped (still consumed) and named in the opening —
   except Declined on a Done-for-you row (its Response starts "doing for
   you — "), which stops it: the row becomes `declined` and the night
   runner abandons the plan if it hasn't built yet. If that plan already
   built, say so in the opening and that "undo ADV-NNN" in any chat
   reverses it.
   For a Done answer, name in the opening any draft/queued/running plan
   whose tags or provenance cite that ADV ID.
2. ORIENT — **first** dispatch Chooch333/cbrain workflow `advisor-packet.yml`
   (ref `main`) and wait for the refreshed packet: poll `list_workflow_runs`
   (workflow_file `advisor-packet.yml`, per_page 3) once a minute until the
   run you started completes, at most 10 polls. It rebuilds the packet,
   the briefing, the section files and the shelf digest. If it has not
   finished by then, carry on with the files there and say so in the 6d
   note. Then read exactly these files from
   Chooch333/cbrain, live:
   a. `docs/advisor/stack-briefing.md` — "How you're set up today" (where
      things run, what thinks and how it's paid, the doors chats have), one
      line per part (what it does, how it runs, what AI it uses and how
      it's paid, what it feeds, its weak spot, last changed) and "Where
      Charles is headed" (every harness step's *stops me* and *today*).
   b. `docs/advisor/sections/intake.md`, `build-machine.md` and `app.md` — full detail for each section.
   c. `docs/advisor/run_packet.json` — live ideas, `index`,
      `ledger_status`, `next_pool_id`, `next_adv_id`, `last_brief`,
      `field_notes_read_through`, `last_seats`, the waiting `items`, and
      (since 2.4.0) `combinations` (past ones with Charles's answers) and
      `waits_met`.
   d. `docs/advisor/shelf-digest.json` — every R&D lab shelf row, Never
      rows included (`entries`), `waits_met` and `unknown_ids`; its
      `header.built_at` says how fresh it is. Then list agent-library
      `lab/shelf/` once (`get_file_contents` on the folder): any file whose
      `sha` differs from its digest entry, or that has no entry, is read
      directly and used in place of the entry (that is a new or changed
      row for step 4c). A digest entry whose `file` is not in the listing
      is dropped for this run. A digest over 4 days old when the listing also
      fails: say so in the brief's opening and carry on with it. No digest
      at all: step 4c reads the listed shelf files directly, or is skipped
      with `combinations: "unavailable"` if neither can be read.
   Nothing else: not the Master Roadmap (31fdcb9b), the Build Map Skeleton
   (076b64ca), `concepts/stack-map.md` or `get_entity('stack-map')`. If the
   briefing or section file is missing or its "Generated" date is over 3
   days old, say so in the 6d note and carry on with what exists.
3. READ THE GRAPH. Dispatch Chooch333/world-graph workflow `query.yml`
   (ref `main`, mandatory) 3 times, one question for each section's
   weak spots and harness gaps. Read the new files in `answers/`. "The
   graph doesn't know" is a real answer.
3b. INTAKE — skim, then deep-read. The packet holds only your sources,
   oldest first, each with an excerpt and its full length (`chars`). Items
   over 10 KB carry start/middle/end slices; a `digest` item is one feed's
   whole batch and gets one rating.
   a. **Skim** up to 30 items. Rate each high / medium / low: could it
      change a part in any section, a harness step, or something on the
      shelf? `title_only` = a speechless video: judge by title, channel and
      date; never deep-read it.
   b. **Deep-read** the top ~6 (highs first) in full from `path`
      (`repo:file` — owner Chooch333, `get_file_contents`).
   c. Low = done. Medium = eligible once more next run. Unskimmed items wait.
   d. Video text is auto-captioned: names come out misspelled. Never quote
      a caption as a product name without checking it.
   e. Each deep-read item yields 0–3 candidates, each naming its lane
      (`fix` or `new-capability`) and a `connects_to`, or it is trivia and
      is not pooled.
   f. **Two lenses.** For every candidate ask: "How could this sensibly
      expand what Claude can do for Charles?" and "How could this sensibly
      take work off Charles?" Write the one it answers in the idea block's
      `Lens:` line (`more Claude can do` | `less work for you` | both). A
      clear yes to either feeds the score in step 4.
   g. **Expert field notes.** The experts' weekly reading (Expert CE) files
      `field-note` notes on Project State project `expert-bench`. Read the
      ones created after the packet's `field_notes_read_through` (null: the
      last 7 days), at most 10, oldest first, with one Supabase SQL on
      `ujditldbqdiqigazkcak`: `select n.display_id, n.created_at, n.tags,
      n.content from notes n join projects p on p.id = n.project_id where
      p.slug = 'expert-bench' and 'field-note' = any(n.tags) and
      n.created_at > '<read-through>' order by n.created_at, n.display_id
      limit 10;` (exact tag match; never find_by_tags, which expands tags).
      Each is a source item read in full: it yields 0–3 candidates like a
      deep-read item, cited as `{kind: "records", display_ids: ["EB-NNN"]}`
      and grounded in what the note itself says and cites ("Source: your
      own records — the {expert} expert's field note (EB-NNN)"). They are
      not packet items: no `skim` entry. Write the newest `created_at` read
      as `field_notes_read_through` in run_result.json (none read: the
      packet's value as it was).
4. SCORE AND SELECT. **Probe first:** check that this session has the
   Agent tool (helpers; some sessions name it Task). None → `seats:
   "unavailable"` in run_result.json, skip step 4a and go on exactly as
   before (the night session seats a Done-for-you brief before it
   builds); no error, nothing to Charles. Two lanes. Score every candidate
   and every live idea that got new evidence.
   - **Fix lane (0–100, threshold 60):** *connection* 0–40 (names a
     queued/running plan, an open decision, or a live part and says exactly
     what changes) · *evidence* 0–25 (grounded in a source you read; +8 per
     additional independent source, max 25) · *payoff* 0–20 (S effort with
     real payoff scores high; L caps at 10; a clear yes to either lens
     raises it) · *timeliness* 0–15 (on the shelf now = 15; roadmap-later
     = 5; neither = 0). Connection and timeliness need the shelf: one
     Supabase SQL on `ujditldbqdiqigazkcak` — plans queued or running,
     joined to projects (title, tags, project).
   - **New-capability lane (0–100, threshold 50).** Gate first — all
     three or it isn't pooled: (a) a source read in full; (b)
     `connects_to` names the part of the current stack it attaches to (a
     part id from the briefing's "How you're set up today" or "The
     stack", a step `s01`–`s11`, or a block `b01`–`b21`); (c) one plain
     "afterward you could…" sentence naming something Charles can't do
     today. **No weak spot needed.** Score: *capability* 0–40 (how much
     new becomes possible — a new kind of work, a hand step removed; a
     harness step's *stops me* shrinking is one way, not the only way; a
     clear yes to either lens raises it) · *fit* 0–20 (attaches to what
     already runs: same platform and accounts = high; needs a new
     platform or account = lower, never 0 for that alone) · *evidence*
     0–25 (as Fix) · *recency* 0–15 (source ≤ 30 days old = full; older
     scales down; > 90 days = 0). Score keys: `capability`, `fit`,
     `evidence`, `recency`; set `"lane": "new-capability"`. Heading gets
     ` · NEW CAPABILITY`. None clears → the brief's opening says why in
     one line.
   - **Slots:** one slot is reserved for the best new-capability idea; a
     second clearing one may take any slot Fix leaves empty.
   - **Cost line.** An idea that would move work off the Claude plan, add
     a paid service, or change what anything costs carries a line under
     its block: `Cost change: {what moves to what, rough cost if the
     source says}`. No score penalty.
   - **High conviction:** a Fix idea `total ≥ 85` with ≥ 2 independent
     sources. Exactly one per brief, leads the Ideas for you group,
     heading gets ` · HIGH CONVICTION`. Any other qualifier goes in `held`.
   - **Cap:** at most 6 = 1 high-conviction + 1 new-capability + the rest
     Fix, best score first. An empty slot goes to the next Fix idea, or to
     a second clearing new-capability idea. 0–2 ideas
     is fine. **Never send a below-threshold idea to fill a slot.**
     Done-for-you ideas count toward the 6.
   - **Slow day:** under 5 new eligible ideas → fill from live Fix ideas
     `≥ 60` never surfaced, oldest-high-score first.
   - **Merge / repeats:** compare each candidate's `topic_key` and title
     with the packet's `ideas` and `index`; reuse a matching `topic_key`
     (the script merges and revives) or list it under `rescored`. Same idea,
     same source — never twice. Same theme, new source — may return once
     with `Raised again because:` unless the ledger Response already covers
     it. Excluded: ledger `building`/`declined`/`addressed` ideas, any idea
     a plan or decision cites by ADV ID, and one already live in its part
     (list it under `adopt`). A `cut` idea returns only with a new source
     that answers the reason in its Response (an expert seat's, or the old
     critic's).
   - Write the two Contract lines for every selected idea now.
   - Assign `adv_id`s from `next_adv_id` upward (a resurfaced idea keeps
     its own) and pool ids from `next_pool_id` upward.
4a. EXPERTS JUDGE (skip when the probe found no Agent tool). Mark the
   Done-for-you candidates first (4b's five conditions, a first pass, live
   check included), so their seat sees them as such; a live packet idea
   that is a candidate joins in. Then follow the Expert Desk
   (`skills/expert-desk/SKILL.md`, review mode B; you are the calling chat):
   a. **Group.** Read `experts/INDEX.md` in agent-library. Give each idea
      the one active expert whose call_when best matches the change it
      proposes (never `roster-builder`, `premortem` or a stub). One group
      per expert.
   b. **Seat.** At most 3 seats a run: the largest groups first (a tie goes
      to the group with the higher best score). An idea in a group past the
      cap goes out unjudged, and its block says so (`Expert check:` line,
      `references/brief-format.md`). `seats` in run_result.json = the
      number of seats that answered (0 when there were no ideas).
   c. **Prompt.** One prompt per seat from
      `skills/expert-desk/references/seat-template.md` "Review seat", mode
      full. Situation: "Stack Advisor run ADV-YYYY-MM-DD: ideas for Charles,
      to go out in today's brief." Goal: "Judge each idea: pass, sharpen or
      cut." Already decided, don't reopen: contract item 8 ("no veto
      because nothing says he wants it", and no veto for a cost change —
      those become a question and a Cost line), and that each idea cleared
      its lane's score. The work: the group's ideas as their ADV blocks
      (`references/brief-format.md`), each with its source path or records
      and, for a Done-for-you candidate, what was checked live and how it
      was trimmed. Ask the seat to end its reply with one line per idea:
      `ADV-NNN · pass | sharpen | cut — {reason, plain words}`, and for
      sharpen the lines it would rewrite. Start every seat in one message
      (parallel), `subagent_type: general-purpose`, foreground. A seat that
      fails: retry once, then its ideas go out unjudged.
   d. **Apply.** *Cut:* the idea leaves this brief and the email; put it in
      run_result.json's `cut` (`{pool_id, adv_id, ledger_idea, reason,
      seat}`) instead of `surfaced` — the script gives it the ledger's
      `cut` status with the seat's reason as its Response. A cut whose
      only reason is "nothing says he wants it" or a cost change is not a
      cut: keep the idea and add its question or Cost line (item 8).
      *Sharpen:* rewrite those lines in place, staying inside what the
      source supports; never add an idea, raise a score or invent
      evidence. *Pass:* keep it as written. Every judged idea's block gets
      its `Expert check:` line. A cut high-conviction idea is not
      replaced. If a cut empties the new-capability slot, the opening says
      so in one line.
   e. **File.** One note on Project State project `cbrain` (`add_note`)
      holding each seat's reply, tagged `expert-desk-report`,
      `stack-advisor`, the run id (e.g. `adv-2026-11-16`) and
      `expert-<slug>` per seat. Its id is the report the Done-for-you
      provenance line cites (4b). File each seat's *Newer than my brief*
      items as `lens-note`s on `expert-bench` (desk step 6).
   f. **Check.** Desk step 5: list commits and Project State rows written
      since the seats started. Expected: none from the seats. Anything
      else goes in the 6d note; never undo it silently.
4b. DONE FOR YOU. Look at every selected idea, and at live ideas in the
   packet that already cleared their lane. An idea qualifies only when
   **all five** hold:
   1. It fits inside something that already runs — no new scheduled task,
      account, paid service or screen.
   2. Effort small.
   3. No cost change (no Cost line), and nothing involving keys, money or
      deleting data.
   4. Not declined, not `building`/`addressed` (packet `ledger_status`),
      and no open question to Charles about it (this brief's or the last).
   5. You checked it against live data this run — read the part's own
      files and the rows or logs it would change — and trimmed it to the
      smallest version that does the job (the way ADV-086 became two lines
      in the night runner and ADV-052 became one check in the Stack
      Inspector). If the check shows the premise is wrong, it is not done
      for you; say so in its block's *Why this might be wrong*.
   When unsure whether it is small enough, leave it as an idea. An idea
   its seat cut is never done for you; one it sharpened is, if it still
   meets all five.
   **At most 2 per run**, best score first; the rest that qualify stay as
   ideas. For each one:
   a. Before writing, `list_plans` on project `cbrain` for a
      draft/queued/running plan citing the ADV id — if one exists, it is
      not done for you (it is already on its way).
   b. `write_plan` on project `cbrain` using the Stack Repairer's short
      brief template (`skills/stack-repairer/SKILL.md`, "Short brief
      template"), named `BB-YYYY-MM-DD-adv-NNN-{slug}`, with `**Build:**
      unnumbered (Stack Advisor)`, `**What you'll do:** Nothing — click
      Declined on the Stack screen to stop it`, *Asked for* = the ADV
      idea, what you checked live and how you trimmed it; tags
      `advisor-auto`, `build-brief` and the ADV id (e.g. `adv-086`);
      `overnight: true`; `target_repo`; `plain_title` and `plain_summary`
      in plain words. When a seat passed or sharpened it, also tag
      `experts-seated` and put `Seated: revision 1, report <4a note id>,
      seats <slug>` as the brief's **Seated:** header line and the first
      line of the plan's `provenance`; an unjudged one gets neither (the
      night session seats it before it builds). The directive's last step
      marks the LEDGER row `addressed` ("done for you — built YYYY-MM-DD,
      {BB id}"). Then `update_plan_status` → `queued`. These briefs carry
      standing approval — never ask "Overnight: yes or no?".
   c. Commit the brief to the target repo's `docs/design/{BB id}.md` with
      the plan id in its header; read it back.
   d. Work out `builds_on`: the Indianapolis date of the first 1 am Night
      builds start at least 18 hours after queuing (the day after a 3 am
      run). Say it to Charles as the night before it: a build at 1 am
      Thursday "builds Wednesday night", stop "before 1 am Thursday".
   e. Record it in `run_result.json` under `done_for_you`:
      `{adv_id, plan_id, bb_id, plain_change, builds_on}` — `plain_change`
      is one plain sentence of what will change, no file or tool names.
   The idea's ADV block gets the Done-for-you lines
   (`references/brief-format.md`), and it leads the email
   (`references/email-format.md`).
4c. COMBINE — what pieces could make together. Behind the same probe as
   step 4: no Agent tool → skip, `combinations: "unavailable"` in
   run_result.json, and the section says "Not looked at this run".
   a. **Nothing changed → no seat.** Skip the seat when, since the last
      run, there is no new or changed shelf row (step 2d's sha check, or a
      `reviewed` date after the last run), no new pooled idea, no new
      briefing part, and the packet's `waits_met_new` is empty. The
      section then reads
      "Nothing new to combine" and `combinations: 0`.
   b. **Seat Tech Scout once** (Expert Desk mode B, **full** mode, outside
      the 3-seat cap of step 4a; `experts/tech-scout/BRIEF.md`; prompt from
      `skills/expert-desk/references/seat-template.md` "Review seat").
      Situation: "Stack Advisor run ADV-YYYY-MM-DD: what could two or
      three pieces of Charles's stack make together?" Goal: "Name at most
      two combinations worth his attention, or none." Hand it, whole: the
      digest with every row (the directly read rows in place of their
      entries); the stack briefing with its Generated date, saying which
      parts the briefing marks retired or planned; the harness "stops me"
      lines; this run's ideas and the packet's live ideas under the pass
      mark, each with its `connects_to`; the packet's `combinations` with
      Charles's answers (a declined set of parts never comes back); what
      changed since the last run; `waits_met`; any money stop or his-only
      click a row names (a `price:` wait, a sign-in). It may pair two
      running parts with no shelf row. Ask for at most two possibilities,
      strongest first (zero is legal, with one line why), each as five
      lines: "Afterward you could…" · the parts it joins (ids) · what would
      have to change · which named piece has been seen working and which is
      assumed · its own cost or gate — labelled Inferred; then one line
      naming what it left out. Start it in one message, `subagent_type:
      general-purpose`, foreground; a seat that fails is retried once, then
      the section says "Not looked at this run".
   c. **Check before writing.** Every part a combination names must appear
      in the digest (an entry's `file`) or the briefing (a part id, step
      `s01`–`s11` or block `b01`–`b21`). A miss drops that combination,
      and the section says so in one line. A combination whose sorted part
      slugs joined by `+` match `closed_combination_keys` is dropped the
      same way.
   d. **Write.** Never change a combination's substance; only put its
      wording into "Writing for Charles". Each kept one becomes a
      candidate with `"lane": "combination"`, no `score`, `connects_to` =
      every part it joins, `topic_key` = the sorted part slugs joined by
      `+`, `sources` `[{kind: "shelf", files: [...]}]` and/or `{kind:
      "records", ...}`; it gets the next ADV id and a `surfaced` entry
      (`"lane": "combination"`). Combinations sit outside the 6-idea cap,
      are never Done for you, and are not judged by step 4a's seats.
   e. **File** the seat's reply in the step 4a report note (or, when 4a
      seated no one, its own note with the same tags plus
      `expert-tech-scout`).
4d. NOMINATE — at most **one** tool a run for the automatic first look. A
   candidate: a tool with no shelf row that a pooled idea of this run rests
   on, or one Tech Scout named in 4c as a missing half. Skip it when its
   slug or its name matches a shelf row (the digest, or the step 2d
   listing) or a file in yt-relay `nominations/`, or the maker's address
   matches a nomination file's `maker_url`, or a link in the Sources of a
   name-matched row's brief. A
   field note tagged `tech-discovery` is never a reason to nominate (that
   tool is already on the shelf). Write yt-relay
   `nominations/<shelf-slug>.json` (never overwrite one that exists;
   fields in yt-relay `nominations/README.md`): `{tool, maker_url,
   source: "stack-advisor", adv_id, requested_at, rd: "waiting",
   attempts: 0, pre_read: {shows, tech, links, subject}}`, in plain words,
   nothing private (no client, job, person or investing names). Read it
   back. The night run's first look picks it up after shared posts; you
   never write the shelf row yourself.
5. ASK IF UNSURE. If a current build's purpose can't be stated in one
   sentence, add "Questions for Charles" — max 3, closed choices with a
   recommendation each. Never block on them. An idea Charles's records
   don't show he'd want still ships; add a closed question naming its ADV
   ID ("Do you want X? Recommend: yes/no because…"). Max 3 questions
   total; idea questions first. An idea with a question is never done for
   you this run.
6. DELIVER. First read `references/brief-format.md`,
   `references/email-format.md` and `references/deliver.md`. Then:
   a. Commit the brief → `cbrain/docs/advisor/ADV-YYYY-MM-DD.md`; read back.
   b. Commit `cbrain/docs/advisor/run_result.json` (shape in the README):
      `run_id` (the ADV file name), `run_at`, `brief`, `feedback`, `skim`
      (`key`, `ids` copied from the packet, `rating`), `candidates` (with
      `lane`), `rescored`, `adopt`, `surfaced` (with `lane`; Done-for-you
      ideas too), `held`, `done_for_you` (step 4b), `seats` (step 4: a
      number, or `"unavailable"`), `field_notes_read_through` (step 3b g),
      `cut` (step 4a), `combinations` (step 4c: a count, or
      `"unavailable"`; the combination candidates themselves go in
      `candidates` and `surfaced` with `"lane": "combination"`) and
      `nominations` (step 4d: a count, 0 or 1). Read it back. Only
      then set `consumed_at = now()` on every disposition row folded or
      skipped in 1b. Dispatch `advisor-packet.yml` (ref `main`), poll
      `list_workflow_runs` (workflow_file `advisor-packet.yml`, per_page 3)
      once a minute until the run you started completes, at most 10 polls,
      and confirm the refreshed packet shows `last_run_id` = your `run_id`
      (if not after those 10 polls, say so in 6d).
   c. Gmail send — subject "Stack Advisor brief ADV-YYYY-MM-DD", Done for
      you first, Ideas for you second, Combinations third
      (`references/email-format.md`).
   d. Project State note on stack-map: one-paragraph digest + git path,
      focus section, packet bytes, items skimmed / deep-read, field notes
      read, seats (who judged what: passed / sharpened / cut, or
      unavailable), new-capability result, the Done-for-you plan ids, the
      combinations count (or unavailable) with Tech Scout's "left out"
      line, the nominations count with the file written, and whether the
      ORIENT packet run arrived in time.
   e. Supabase copy for the Stack screen, per `references/deliver.md`
      (Done-for-you rows get status `building`; a cut idea gets no row).

## Progress tracking
None. This skill finishes in one run and leaves nothing open.

Changelog: `references/changelog.md`. Latest: **v2.4.2** (2026-12-22) — one weekly run covering all three sections, a four-week trial. Before that, **v2.4.1** (2026-11-30) — night
seat after Build 95 (report CB-866): 4c(a) waits on the packet's `waits_met_new`,
4c(c) drops a combination in `closed_combination_keys`, 2d drops a digest entry
missing from the listing, 4d matches the maker's address on nominations and brief
Sources, and ORIENT and 6b poll once a minute, at most 10 polls. Before that,
**v2.4.0** (2026-11-30) — ORIENT
starts the packet job first and reads a fourth file, the lab shelf digest, with a
sha check against `lab/shelf/`; new step 4c COMBINE (Tech Scout, full mode, outside
the seat cap, at most two Combinations, each Inferred) and 4d NOMINATE (one tool a
run into yt-relay `nominations/`); DELIVER writes both counts (CB-842, CB-843, desk
report CB-845; Build 95, BB-2026-11-29-advisor-combinations). Before that,
**v2.3.1** (2026-11-20) — every run reads `references/charter.md` before the first
step (CB-613; Build 87, BB-2026-11-19-stop-false-asks). Before that, **v2.3.0** (2026-11-13) — Experts judge
the ideas: after selection, the matching expert from the Expert Desk (mode B, at most
3 seats a run) passes, sharpens or cuts each idea before the email; a cut goes back
through run_result.json's `cut` to the ledger's `cut` status. Expert field notes on
expert-bench are read as sources. The Advisor Critic and its switch file are retired;
DELIVER always delivers directly. Runs in a Claude Code cloud scheduled task
(BB-2026-11-12-funnel-advisor-seats, Build 85).
