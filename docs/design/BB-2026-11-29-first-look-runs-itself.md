# Build Brief — BB-2026-11-29-first-look-runs-itself

**Git home:** Chooch333/agent-library · `docs/design/BB-2026-11-29-first-look-runs-itself.md`
**Project State plan:** `d75ab1a3-f746-442a-a67c-66e86b7271f8` on `cbrain`

**Build:** 94
**Skills:** none beyond the build skill (no new skill is created; existing skills are edited)
**Seated:** revision 2, report CB-845, seats c-stack, tech-scout, lanes, intake, oversight, data-homes

**What this is:** A tech Charles shares from his phone gets a real first look the same night with no chat from him, lands on the R&D lab shelf as a building block, and is never written off because nothing needs it today.

**Stack Flow:** new dot `rd-lab` (the lab folder: shelf, Discovery Briefs) with the status light for the automatic first look; lines post-reader ↔ rd-lab, night-builds → rd-lab, chats ↔ rd-lab, rd-lab → chief-engineer, shared-posts → chief-engineer; line post-reader → chats removed; stale text on the post-reader and chief-engineer dots corrected.
**Step map:** no change — no workflow on the Workflows screen is added or changed.

**What I'll do:** Edit four skills and two reference pages in agent-library, add the lab shelf's building-block fields and fill them on the 31 existing rows, add a first-look step to the night run, give it a marker file and a status light, and prove it by running the first look once on a post that has waited since 2026-10-29.

**What you'll do:** Nothing.

---

## Current state going in

**Asked for — in Charles's words** *(frozen at intake; never reworded)*
> "My goal in this chat is to improve the way that new tech is evaluated and made available to be integrated into my stack rather, or the total harness... the Stack Advisor only responds to the automated channels, and I'm seeing a number of one-off things that I want to send to it, primarily through x.com... R&D in the lab does a pretty in-depth review, but I think it will write off tech because it doesn't connect to a stated need... I want it to be teed up in such a way that it's not written off and that it's a maybe to be used under certain circumstances or as these capabilities and it could unlock... seeing how if 2 or 3 other things could be connected, then another outcome, the future outcome, is what that could be used for as a building block, thinking 2 and 3 steps ahead." — Charles, 2026-11-29

Changes are appended, never edited in:
- 2026-11-29 Charles: "go ahead and take your recommendations from the 3 earlier questions" (a shared post gets its first look automatically; combination ideas ride the Stack Advisor email; the shelf also takes tools the Advisor finds). Decision CB-842.
- 2026-11-29 Charles: "do you think there would be some sort of value of doing a tech discovery that researches what the industry is doing with this tech as a way to become a learning for the expert or a learning that's housed in the report of the tech discovery?" (answered yes; he did not dispute it).
- 2026-11-29 Charles: "Can we use Tech Scout? Yes, to your recommendation for the 2 needs from me." Decision CB-843.
- 2026-11-29 Charles: "Do I need to have a trigger phrase when I share, or can I use a phrase to have a post not have a tech review? Maybe there's a post for something else that I want that's not a tech related exercise... If it's an easy thing, do it." (answered: no phrase is needed; a phrase can switch the first look off for one post; added to step 5).

What this chat knows:
- **[verified]** No "Post Reader" scheduled task exists. The Post Reader is step 1 of the once-daily 9 am "World Graph Reader" task, on Sonnet, about 3 minutes a run (four seats each read the live task list, 2026-11-29). The post-reader skill's header and Setup, and the stack map's post-reader dot, still say twice daily.
- **[verified]** All three posts in yt-relay `posts/` carry `rd: "waiting"` since 2026-10-29; all are video posts read from the caption only. Post Reader step 4 opens a Next steps card telling Charles to type "Tech discovery: inbox".
- **[verified]** skills/tech-discovery 0.5.0 runs only in a chat, asks up to three questions, reads the harness map and lab/speed-run.md but not cbrain `docs/advisor/stack-briefing.md`, lists "duplicates what we have" and "nothing needs it" as Never facts, and files nothing until Charles approves.
- **[verified]** The night run (Night builds session) runs on Opus, with approvals never stalling and helpers proven; the Stack Advisor's own run has seated 2 to 3 experts every run since 2026-11-18 (lanes seat, run notes).
- **[verified]** The TinyFish wallet holds $9.74; fetch_content has drawn nothing across 9 fetches since 2026-11-23 (balance unchanged), search costs $0.005 a query. **[assumed]** fetch stays free on this account's rate.
- **[assumed]** The Night builds session can reach TinyFish fetch_content and has built-in web search. Unproven; step 1 probes both and every later step has a no-reach path.
- **[verified]** experts/tech-scout/BRIEF.md 0.1.0 is active; operators/chief-engineer/MANDATE.md 0.3.0 and references/stack-work-moves.md 0.4.0 carry three read-only lab-shelf moves.
- **[verified]** The file form of the status checker's heartbeat ignores `late_if` and `late_reason` today (oversight seat read cbrain `services/lib/stack-status.ts`).

## Receiving chat

The night builder (Night builds session). Overnight.

## Scope

**In scope**
- The automatic first look as a capped step of the night run (M).
- skills/tech-discovery: unattended mode, two lenses, "What others are building with it", the new Never rule (M).
- lab/README.md: building-block fields; backfill of the 31 rows; re-read of the Never rows (M).
- skills/post-reader: `subject` on every pre-read, the R&D card removed, stale schedule text fixed (S).
- Marker file, status light, checker support for `late_if` on a file heartbeat with unit tests (M).
- Stack map dot, lines and text; Stack Repairer bullet; Chief Engineer's R&D inbox move reworded (S).
- Cost: $0 money. Plan usage: one discovery helper and one Tech Scout seat a night at most.

**Out of scope**
- The Stack Advisor reading the shelf, the Combinations section, Advisor nominations: Build 95.
- A new scheduled task or any change to a task's prompt, model or connectors (a night build's task edit is refused; none is needed).
- Putting shared posts on the Advisor's reading list (they reach it through the shelf).
- The hands-on test run (Tech review) and its verdicts.
- The R&D tab's layout in cbrain-ui (only checked for tolerance of the new fields, step 9).
- Whether unattended briefs in a public repo need a privacy review beyond step 4's rule: parked for its own session (c-stack seat).

## Directive

Do the steps in order. Every write is read back. Forks are yours to answer and log as judgment calls; the only stops are the charter's gates (money: never call a paid TinyFish tool, never TinyFish search while the wallet is above $0).

1. **Probe, from this night session** (Custom GitHub, TinyFish, session tools). (a) `fetch_content` on one public page; (b) is built-in web search present, here and inside a helper; (c) read yt-relay `posts/` through Custom GitHub; (d) TinyFish `get_wallet` before and after (a). Record the four answers in the stack map's lanes row for the night session (step 10) and use them below. Balance dropped after one fetch → treat fetch as paid: no TinyFish at all in the first look.
2. **lab/README.md** (agent-library, `replace_in_file`). Add to the shelf row's field list, each optional: `gives` (plain nouns it puts out, a short list), `needs_beside` (what it needs next to it), `waits_on` (a list of exact names: a shelf file name, a stack-briefing part id, or a plain name for a piece not seen yet), `stack_parts` (the same ids the Stack Advisor's `connects_to` accepts: briefing part ids, s01–s11, b01–b21), `reusable_idea` (any row, not only Never), `could_unlock` (one "afterward you could…" line; written only by a discovery or a later combination, never by a backfill), `inferred` (a list of field names Claude filled without Charles). `draft` keeps one meaning: a with-you discovery Charles has not approved yet; an unattended row is `draft: false` with `inferred` filled. `come_back_when` may name a second piece arriving or something else changing, not only one event. State that the field list lives only in this file.
3. **Verdict rule** (lab/README.md and skills/tech-discovery Verdicts). Never is only a hard fact about the tech itself: Claude cannot run it, its licence forbids the use, or it is unsafe; it still names the one fact that would have to change. Price is not a Never fact: it makes a Shelf row whose when is Charles's yes to the figure. "Nothing needs it" and "duplicates what we have" make a Shelf row with a "maybe, when…". A shortfall a test showed makes a Shelf row whose when is the maturity it needs.
4. **skills/tech-discovery** → 0.6.0 (whole-file `create_or_update_file`, status stays as it is, changelog line citing CB-842, CB-843 and the desk report). Keep the with-you mode as written, plus:
   - *Two lenses.* At the start it also reads cbrain `docs/advisor/stack-briefing.md` and places the tech against the parts that run today (step 3 "Place it") as well as harness blocks and speed runs. The brief's "Where it fits" names stack parts by id.
   - *What others are building with it.* New brief section after "What else does this job": at most three findings, only where people used the tech joined to something else, each with who, link, date, and whether they showed it working; from people who used it, never the maker's claims. No search available that run → the section says "not searched", nothing else. One field note per discovery (not per finding) on Project State `expert-bench`: two lines plus the brief's path, tags `field-note`, `expert-tech-scout`, `tech-discovery` (never `expert-ce`). The brief is the record.
   - *Tech Scout.* Each discovery is judged once by Tech Scout in full mode (Expert Desk mode B) for `could_unlock` and the brief's "What we could use it for: later". No helper tool → leave `could_unlock` empty, no error.
   - *Unattended mode.* Started by the night run's first-look step, never by a phrase. No questions to Charles: the three use-case answers are Claude's, marked Inferred. A helper does the discovery and returns the brief and row as text and writes nothing; the night session then seats Tech Scout, and files. Reading: the saved post text and linked pages in world-graph `data/articles/<article_id>.md` first; then `fetch_content` only, at most 12 pages (the post's links, the maker's site and repo, the repo's issues); built-in web search only if step 1 found it; never TinyFish search, Agent, Browser or Research. A video post was read from its caption only: the brief says so and never describes what the video shows. Public-repo rule: every public field is built from the tech's own sources and the post's public text; nothing from the steer or about why Charles wants it; `stack_parts` and `could_unlock` name parts by map id only, no client, job, person or investing names; before commit, check no public field contains the steer's wording. Filing order: brief, shelf row (`draft: false`, `inferred` listing the guessed fields, verdict history line `- YYYY-MM-DD · <Verdict> · Discovery, unattended (<brief>)`), read both back, the field note, then the post's `rd: "filed"` and `rd_brief` last. An item with a brief but still waiting is finished, not redone. Unreadable or thin sources: bump the post's `attempts`; after the third, `rd: "failed"` with `failure_reason`; never guess.
5. **skills/post-reader** → 0.3.0. `pre_read` is written for every shared post and gains `subject`: the one tool, product or technique the post shows off or sells, or null (hashtag-only names, passing ingredients and things already in the stack stay in `tech`). `rd: "waiting"` when the steer asks for R&D or `subject` is not null. A steer that says he wants no tech review ("no tech review", "not tech", "skip R&D", or words to that effect) sets no `rd` whatever the subject: the post is still saved as an article as today and never gets a first look. Say so in yt-relay `posts/README.md`. Delete step 4 (the R&D inbox card). Fix the header, wiring and Setup: it is step 1 of the "World Graph Reader" task, once a day. Update yt-relay `posts/README.md` for `subject`, `attempts` on the R&D side and `rd: "failed"`. Then `close_thread` on `job:post-reader-rd-inbox`, closed_how "nothing left for you".
6. **Night run** (skills/night-run, version bump, changelog). New step "First look", after the builds and wake lines and inside the 05:00 cutoff; it counts against the night brake. List yt-relay `posts/*.json` with `rd: "waiting"`, oldest `requested_at` first; take **one** a night (a value the seats chose; raise it in the skill, not here). Start one helper running skills/tech-discovery in unattended mode; seat Tech Scout on its return; file per that skill. Always overwrite the marker (step 7), whether it ran, skipped or failed. One line in the night's run note: "First look: <tech> filed as <verdict>" / "nothing waiting" / "failed: <reason>". Never a card or an email to Charles.
7. **Marker.** world-graph `docs/status/first_look.json`, overwritten every night: `{checked_at, ran, skipped_reason, done, failed, waiting_posts, oldest_post_waiting_at, last_finished_at}`. Seed it in this build with `checked_at: null`.
8. **Checker** (cbrain `services/lib/stack-status.ts` and its tests). The file form of `heartbeat` honours `late_reason` and `late_if` (`{field, older_than, reason}`), with unit tests: grey on a null `checked_at`, amber on an old `oldest_post_waiting_at`, ok when cleared. Run them on `services-test.yml`, started by this build.
9. **Backfill** (agent-library `lab/shelf/*.md`, one commit per row or one batched commit). For each of the 31 rows fill `gives`, `needs_beside`, `waits_on`, `stack_parts` and `reusable_idea` from the row and its brief, list them under `inferred`, and leave `could_unlock` empty. Re-read every Never row under step 3's rule and add a dated history line where the verdict changes ("re-read under the 2026-11-29 Never rule, Inferred"); the Tech Scout seat's read: Crayon and SINNON stay Never and gain `reusable_idea`; PdfCraft and LightCraft become Shelf; rvt-rs and fable-own-library become Shelf with a maturity when. Then find the reader the cbrain R&D tab uses for shelf front matter (cbrain-ui, ref `review`, and cbrain services) and confirm it tolerates the new fields and list values; if it does not, write the lists as it can read them and log the judgment call.
10. **Stack map** (cbrain `concepts/stack-map.md`). Add:
    ```
    - id: rd-lab
      label: "R&D lab"
      sub: "AGENT-LIBRARY · LAB FOLDER"
      role: know
      ring: middle
      ops:
        made_of: Lab shelf · Discovery Briefs
        check:
          type: heartbeat
          repo: world-graph
          path: docs/status/first_look.json
          seen: checked_at
          every: 1d
          since: "<build date>"
          late_reason: "The automatic first look has not reported for 2 days"
          late_if:
            - {field: oldest_post_waiting_at, older_than: 3d, reason: "A post you shared has waited over 3 days for its first look."}
    ```
    Lines: remove `{from: post-reader, to: chats, kind: flow}`; add `{from: post-reader, to: rd-lab, kind: flow}`, `{from: night-builds, to: rd-lab, kind: flow}`, `{from: chats, to: rd-lab, kind: two-way}`, `{from: rd-lab, to: chief-engineer, kind: flow}`, `{from: shared-posts, to: chief-engineer, kind: flow}`. Angle: a free gap in the middle ring, logged as a judgment call. Correct the post-reader dot ("twice daily" → once a day inside the World Graph Reader), the chief-engineer dot (mandate 0.3.0, operator-run 0.3.1), the dot and line counts in the body, the lanes row from step 1, and add one dated paragraph. Re-parse: no line points at a missing dot.
11. **Stack Repairer** (skills/stack-repairer Diagnose): one bullet for the R&D lab light (read the marker and the night note; a failed first look is retried the next night by itself; three failures leave the post `failed` with its reason).
12. **Chief Engineer's move** (references/stack-work-moves.md §8, version bump): the R&D inbox move now reports how many posts wait and names any `failed` one with its reason; it hands Charles the `Tech discovery: <link>` line only for a failed one.
13. **Prove it.** Run step 6's First look once now on the oldest waiting post. Show the brief, the shelf row, the field note, the post's `rd: "filed"` and the marker.

## Inputs

- agent-library: `skills/tech-discovery/SKILL.md` 0.5.0, `skills/post-reader/SKILL.md` 0.2.2, `skills/night-run/SKILL.md`, `skills/stack-repairer/SKILL.md`, `skills/expert-desk/SKILL.md` and `references/seat-template.md`, `experts/tech-scout/BRIEF.md` 0.1.0, `lab/README.md`, `lab/shelf/` (31 rows), `lab/briefs/`, `references/stack-work-moves.md` 0.4.0 **[verified]**
- yt-relay: `posts/README.md`, three post files **[verified]**
- cbrain: `concepts/stack-map.md` (post-reader, shared-posts, chief-engineer, night-builds, lanes, lines), `services/lib/stack-status.ts`, `docs/advisor/stack-briefing.md` **[verified]**
- world-graph: `docs/status/` (the checker already reads this folder), `data/articles/` **[verified]**
- Decisions CB-842, CB-843; Expert Desk report CB-845 (six seats); Tech Scout proposal and draft EB-483, EB-484, EB-485 **[verified]**
- TinyFish fetch_content and built-in web search from the night session **[gated: step 1 probes; no-reach paths written]**

## Acceptance criteria

1. Step 1's four probe answers are written in the stack map's lanes row and read back.
2. `lab/README.md` lists the seven new fields and the verdict rule; skills/tech-discovery reads back at 0.6.0 with unattended mode, two lenses, the "What others are building with it" section and no "nothing needs it" or "duplicates what we have" under Never.
3. All 31 shelf rows parse, carry `inferred`, and none has a guessed `could_unlock`; no row is Never for "nothing needs it", "duplicates what we have" or price.
4. skills/post-reader reads back at 0.3.0 with `subject`, no step that opens a card, and "once a day"; the card `job:post-reader-rd-inbox` is closed.
5. The checker's unit tests for a file heartbeat with `late_if` pass on `services-test.yml`.
6. The stack map re-parses with the `rd-lab` dot and its check (`since:` the build date), every line pointing at an existing dot; after the next 15-minute check `stack_status` holds a heartbeat row for `rd-lab`.
7. One real first look ran in this build: a Discovery Brief and a shelf row exist for the oldest waiting post's tech, the post reads `rd: "filed"`, and `docs/status/first_look.json` shows `done: 1`. If the session could not read pages: not-checked, with the probe's answer as the reason.

## Completeness — the eleven domains

| Domain | State | Where |
|---|---|---|
| 1 Purpose & users | Answered | personal daily-use tooling for Charles; What this is |
| 2 Acceptance | Answered | Acceptance criteria |
| 3 Runtime | Answered | night run step, Opus, cloud; no new task |
| 4 Data — schema | Answered | steps 2, 5, 7 |
| 5 Storage & recall | Answered | repo files; exact lookup by file name; lab/README is the one field list |
| 6 Interconnectivity | Answered | steps 4, 6, 7, 10; failures retry next night, then `failed` |
| 7 Access & gates | Answered | Directive opening; money gate on TinyFish |
| 8 Skills & tools | Answered | header; tools named per step |
| 9 Sequence | Answered | steps in order; no upstream build |
| 10 Assumptions & risks | Answered | reach of fetch and search from the night session, probed in step 1 |
| 11 Design intent | Answered | below |

**Design intent.** Charles wants to stop being the trigger and the memory. Protect three things when trading off: nothing waits on him; nothing is written off on today's needs; nothing Claude guessed is passed off as known (label it Inferred, leave `could_unlock` empty before a seat or a discovery has earned it). Prefer a thin honest brief ("not searched") over a full guessed one. Prefer no new running part over a tidier one. The lab shelf is a place where things may rest: never treat a resting row as unfinished.

## Pasteable prompt

> Build 94 — execute Build Brief BB-2026-11-29-first-look-runs-itself. Pull the plan from Project State (plan_id d75ab1a3-f746-442a-a67c-66e86b7271f8, project cbrain, status queued — set it to running when you claim it). Git copy at Chooch333/agent-library/docs/design/BB-2026-11-29-first-look-runs-itself.md. Follow the brief's fork-handling rules: answer forks autonomously with judgment-call tags; escalate only at hard gates (money: no paid TinyFish tool, no TinyFish search while the wallet is above $0). Do the steps in the brief's order: the probe first.
