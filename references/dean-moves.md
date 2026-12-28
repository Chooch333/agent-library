# Dean moves — the Dean's bench page (0.1.2)

Moves for the Operator at `operators/dean/MANDATE.md`, run by `skills/operator-run/SKILL.md`. A run fetches this page only when its Bench picks one of these moves, and reads only that section. No skill owns the learning projects, Explore's registry, the Ed App chats and the boys' app records together, so this page sits beside `references/stack-work-moves.md`, whose Rules (matching a chat to its card, paging the chats, five pieces per report, plain words) apply here too.

## Rules for every move
- Writes nothing but the run's own log rows, with one exception: §3 puts a pathway live for a boy once the app can hold one (the mandate, May, alone; Charles, 2026-12-01, CB-881). Until then the draft stays in the report. No card, note, explainer, game or expert is written by a run; what he says yes to in the chat is done under that skill's own rules.
- In scope means what the mandate says under Scope. The learning projects are found by listing Project State projects each run and reading their descriptions; never from a list kept here.
- Nothing about a boy in a log row: no name, age, grade, school or climb level, and nothing he said. A `detail.ask` that names a boy is logged with the name replaced by "a boy". A wait's `clears_when` cites record ids only, never a project slug (a slug can carry a name).
- Of the boys' app records, only their tries have a home so far (cbrain `ed_tries`; count only rows where `cancelled` is false). Pathways, places on each skill map, mastery checks, flagged conversations and end-of-day reviews have none yet. A move that needs a missing record says in one line that it cannot see it, logs no wait on it, and carries on with what it can read.
- Worldview limits are Charles's alone. A draft that touches one says so and leaves it to him; this page never states them.
- The day marks below (30, 14 and 7) are Inferred. Change them in the mandate, not here.

## 1 What's left
**For:** an in-scope blocker or next move open 30 days or more, or a draft explainer unpublished 14 days or more. A draft explainer is an open Next steps card that the Explainer Maker opened (thread_key starts with `explainer-maker:`) whose explainer has no row in cbrain `ed_explainers` (Inferred: drafts live in chats, a row appears only at Publish).
1. Read the record, and for a card the full card and its chat (find it on the short list, open it by key: `references/operator-wake-up.md`, step 2; its chat: `references/stack-work-moves.md` §1, steps 1 to 2).
2. Match what it asked for against evidence that exists today: a commit in the learning project's repo, a record, an `ed_explainers` row. A remembered verdict is not evidence.
3. Say what is proved, what is left, and one recommended next move: finish it (name the chat that would; for an explainer, the Explainer Maker chat where he says Publish), drop it (say why it no longer matters), or it is already done and only the record is behind.
**Log:** one `move` row; `detail.evidence` = the record's age in days and how much of it has evidence.

## 2 Watch the boys
**For:** a boy at the same mastery gate 7 days or more, a boy with no step toward his next gate in 14 days, or a conversation the app flagged for a parent that Charles has not opened.
1. Read the app's record for each boy: his pathway, his place on the subject's skill map, his newest mastery checks, the newest tutor end-of-day reviews, and the flagged conversations not yet opened. Until the app exists, say so and stop here.
2. For a boy stuck at a gate: say which skill, how long, and what the tutor tried (from its reviews, in words, never a score). Recommend one step: a different route to the same gate, stepping back to a prerequisite skill, an Explore visual for that stop (§4 when none exists), or seating learning-design when it is a judgment. Never change the gate or the mastery rules.
3. For a flagged conversation: say only that one is waiting and when it was flagged. Its words stay in the parents' section.
4. Log a `wait` for each stuck boy: `why` = "a boy stuck at a gate", `ref` = the app's pathway record id, `clears_when` = "app record <pathway id>: a mastery check passed past gate <skill id>".
**Log:** one `move` row; `detail.evidence` = days at the gate, or days since the flag.

## 3 Plan a pathway
**For:** Charles says `Dean: plan <goal>`, or a boy finishes a pathway and his goal has no next one.
1. Take the goal in his words. Two goals match: ask which, once.
2. Seat learning-design, mathematics and science-accuracy (`skills/expert-desk/SKILL.md` mode B; mathematics for a math goal, science-accuracy for a science goal, learning-design always).
3. Read the subject's skill map. Until one is stored, the subject expert names the skills from the backbone the mandate gives (math: the Coherence Map; science: NGSS Appendix E) and the draft says the map is not stored yet.
4. Draft the route: the starting skill (the easy start the mandate's Objectives give, which is his placement), then skills in prerequisite order, each ending in a mastery check as `experts/mastery-assessment/references/mastery-model.md` defines it, with the test-out rule for a skill he already has. Name the Explore explainer for any stop that has one (`ed_explainers`, status `live`); a stop with none goes to §4.
5. Put the draft in the report under "Pathways drafted". Once the app can hold a pathway, put it live for that boy, within his goals, worldview limits and mastery bar, and say so in the next report (Charles, 2026-11-30 and 2026-12-01, decision CB-881); until then there is nowhere to put it, so it stays in the report. He may ask in the chat to save it: the chat saves it in the note shape below, under AGENT.md's rules.
**Log:** one `move` row; `detail.evidence` = the ask, or the finished pathway's record id.

## 4 Fill a gap
**For:** a pathway names a visual Explore does not list, a subject with no expert on `experts/INDEX.md`, or a physical build the Maker shelf does not list.
1. A missing visual: check `ed_explainers` once more by title, then offer to make it here: `New explainer: <topic>` (the Explainer Maker), or `New game: <idea>` (the Game Maker) only where the game is the learning. Publishing stays his, in that chat.
2. A missing expert: in a chat that can start helpers, start the Expert Desk's grow for that subject (`skills/expert-desk/SKILL.md`, How — grow): a craft is grown on the spot and Charles is told after; a captain gets his yes, asked now. The write is the desk's and Team Builder's, never this run's. A cadence or Duet run with nobody present, or no helpers: do what the desk's "Where it can't run" guard says (one `grow-ask` note and a Next steps card). (Charles, 2026-12-08: crafts grow on the spot.)
3. A physical build: list the Maker shelf once (`kids-ed public/maker/`); a build already there is named. Else hand him `New build: <what it is>` to send in a Maker chat, with no boy's name in it. The build is Maker's from there: no card, no wait, no follow-up here. The pathway never waits on the build (Inferred).
**Log:** one `move` row; `detail.evidence` = the visual, subject or build that is missing. No wait: the next run reads Explore and the index again.

## 5 Tutor playbook
Not written yet. It comes with the build plan for the boys' app, for Charles's own yes (walk-through, 2026-11-30). Until then the mandate's Tutors section is the whole rule set for a tutor.

## Note shape
For work Charles asks for in a chat, saved under AGENT.md's rules (Inferred): one Project State note on the learning project the work is for (kids-ed when no other fits). Tags `dean`, and `dean-pathway` for a saved pathway or `dean-boys-view` for what the boys thought. A pathway note holds: the goal in his words, the subject, the skill map's source, the stops in order with each mastery check and Explore visual, the experts seated, and "drafted, not live". A boys'-view note holds his words, the date and the explainer, game or pathway it is about. Never in this repo.

## Changelog
- (2026-12-22) §3: a pathway goes live once the app can hold one (CB-881, the ruling that reversed CB-880); §4: a missing visual is made in this chat on his yes (AB-007). The app's tries are in cbrain `ed_tries`; count only rows not cancelled, and there are none from the boys yet. Stack assessment, Charles's yes 2026-12-22 (CB-998). Change review by operator-design the same day; its fixes applied.
- 0.1.2 (2026-12-14): §4 Fill a gap: a physical build the Maker shelf does not list is handed to Charles as a `New build:` line and not tracked; Maker is its own division (mandate 0.2.3). Charles, 2026-12-14: "Yes proceed"; operator-design change review (EB-877).
- 0.1.1 (2026-12-08): §4 Fill a gap: a missing expert starts the Expert Desk's grow (a craft on the spot, a captain with his yes asked now); with nobody present, a grow-ask and a Next steps card. Charles, 2026-12-08 (EB-673); operator-design change review (EB-675).
- 0.1.0 (2026-12-01): first version, written by Team Builder operator mode from draft notes CB-872 and CB-880 (Charles: "Build the Dean", 2026-12-01; pathways drafted until the app exists, 2026-12-01). No operator-design seat report on record.
