# Thread check-in — shared rule (0.7.4)

Every with-Charles chat that can be left mid-way, and every job that leaves
something open, reports where it stands, so the Next steps list on cbrain's
Dev tab is never missing it.

Every skill carries a **Progress tracking** section (see "The section every
skill carries" below). That section is how a skill opts in. A chat or job with
no skill does not check in on its own, except for a hand-on (Closing out, bin
4): that card uses kind `chat`.

## Closing out — no loose ends (every chat and every job)

Work reported as done leaves nothing hanging. Before a reply or a run says
done, sort every leftover (a step skipped, a rule bent, two lines that now
disagree, a check not run, anything that would read "your call") into one of
four:

1. **Do it.** Claude can do it here: do it now. A skipped check is run. A bent
   rule is followed, or the bend is kept because it is as good and logged as a
   judgment call (2).
2. **Decide it.** A call Claude can make: a newer decision or a proved fact
   beats an older line (Charles's fold rule, 2026-11-09), wording, cleanup,
   which of two equal ways, a question a record already answers (search Project
   State before handing anything on). Decide it and log it as a judgment call
   where the work already logs; with no log, a Project State decision tagged
   `judgment-call` on the work's project. Never raised in chat.
3. **Queue it.** Claude can do it, but not in this turn: put it in its home. A
   brief on the shelf tagged overnight (only a Design Assist or App Build chat shelves one,
   and it counts only once `overnight_line` shows it); a `reported` row with a
   recheck in the stack fix log (stack-repairer); a design question on the
   Comms Table; rule drift on the Punch List. Never a note to Charles.
4. **Hand it on.** Only what the charter keeps for him: "Gates Claude works
   within" (money; his passwords, keys, sign-ins and clicks) and "Talk with him
   first" (deleting data that has no copy or sending in his name; changing one
   of his rules, or two of his decisions that clash). Nothing else. One Next steps card waiting on him (if an open
   card already asks it, update that card; never a second: look with
   `list_open_threads`, `view: "short"`, and open the match with `thread_keys`
   before you change it), its next_step a closed choice with a recommendation. The reply shows the same words under
   **Needs from you**.

Never a hand-on: "glance at", "read and confirm", "click Done", "try the new
screen" (charter: don't ask him to test; he tests by using, unasked), an
overnight yes or no (automatic), or the status of something running on its own.

The closing reply says what changed, and **Needs from you** only when bin 4
has something. It never carries "left alone", "did differently", "your call",
"will come to you", "still waiting" or a list of skipped steps. (Charles,
2026-11-09: loose ends leave him feeling the thing he thinks is done "isn't
actually gonna work and has more to do".)

## Naming convention

- **build** — this chat's or job's own name for the work it is doing, inferred
  by you, 3-6 plain words ("Phone screens for cbrain", "Backyard compost
  subscription vetting", "Run Around the World game"). It identifies this one
  card; it is not a group, and other chats don't need to match it. It is the
  card's title: send it as `plain_name`. Never the skill's name alone and never
  an id or code.
- **project** — set by Charles on cbrain's Dev tab, and by the Chief (every
  Stack Work chat), which organizes cards into projects itself (CB-783) with
  Project State's `set_card_project` (how: `references/stack-work-moves.md`,
  move 5). No other chat or job sets it, and `checkin` never does.
- **campaign** — Charles's alone, on the Dev tab; no tool writes it.
- **thread_key** — this chat's tag if it has one (DA-MMDD-slug); otherwise
  "<kind>:<build>" (an Ed App chat with no skill: "ed-app:<build>"), lowercase, words joined by hyphens
  (e.g. "plan-review:backyard-compost-subscription-vetting"). Same key every
  turn. Jobs: "job:plan-<id>",
  "job:draft-<id>", "job:wake-<id>" or "job:<skill>-<slug>". Same key every
  turn.
- **kind** — named in the skill's section.

## When and how

Chats: at the end of every turn, one call: Project State `checkin`.
Jobs: when a run leaves something open (a hand-off, a stuck build, a needs-you
note), one `checkin` for it; `close_thread` when the job
itself clears it.

- next_step: one or two sentences Charles can act on cold. Say what is next and,
  if he owes something, exactly what. No ids, tags, build codes or file names —
  say what the thing is. Name where it lives in words ("the Working Doc").
- waiting_on: you | claude | a-build | nobody.
- links: the chat's artifacts or pages worth opening.
- chat_url: on your first turn, call `recent_chats` (n 3). Your chat is the one
  whose title or first message matches this conversation; pass its url. If none
  matches, try again next turn; never guess. Claude Code sessions use the
  `Claude-Session:` url from their own commit trailer.

- chats (Stack Work, Total Harness, Ed App and App Dev Project chats): pass one `chats` entry for your own link
  whose label is the first line of Charles's first message in the chat, word
  for word (up to 80 characters). In an Ed App chat, leave the label out when
  that line names a boy or reads as a boy's words; matching then falls to the
  day-and-name rule. A maker's card opened from an Ed App chat passes the label
  under the same rule. The past-chat tools list a chat under a
  different link than the one it checks in with, so this label is how the
  Chief Engineer and the Harness Pathfinder match a chat to its card.

If nothing changed, send the same next_step: the list keeps the old line and its
date. Never write "still waiting" or "no change".

Close: when your skill's stated finish happens, call `close_thread` with
closed_how in words ("report filed", "brief on the shelf"). Also close it when
nothing on the card waits on Charles and everything else is done or queued
(closed_how "nothing left for you"). An older finish that waits on a Done click
means the same: close it yourself once nothing waits on him. A card is never
left at "click Done".
Jobs: a card that has closed is not checked in against again; a new ask opens
a fresh card (thread_key + "-2", "-3"...).

Reopen: automatic. If Charles comes back to a chat whose card is closed and
keeps working, the chat's next check-in opens the card again (a chat only checks
in when Charles is talking to it). Nothing to remember or ask for. Jobs send
`source: "job"` and never reopen a card.
If the check-in fails, carry on; the night runner re-checks open cards.

## The section every skill carries

Every SKILL.md has a `## Progress tracking` section, after How. Fill it in;
never leave it out. Skills that leave work open:

```
## Progress tracking
Follows `references/thread-checkin.md` (naming convention and when to check in).
- kind: <kind from the table below>
- build: <how this skill names the work one chat or job does, e.g. "the idea's name + vetting">
- Opens when: <the first moment work can be left unfinished>
- Checks in: end of every turn   (jobs: when a run leaves something open)
- Closes when: <this skill's stated finish>
```

Skills that finish in one go and never leave work open:

```
## Progress tracking
None. This skill finishes in one run and leaves nothing open.
```

## Kinds and close rules

| Skill / chat | kind | Closes when |
|---|---|---|
| design-assist | design-assist | brief shelved, or Charles parks it |
| build (interactive) | build-chat | the plan has succeeded |
| tech-discovery | tech-discovery | Discovery Brief filed; never waits on Charles: the brief is filed labelled Inferred, not held for approval (TH-715) |
| tech-review | tech-review | R&D Report filed (plus handoff on Adopt now); never waits on Charles: the report is filed labelled Inferred, not held for approval (TH-715) |
| game-maker | game-maker | the game is built and playable; Launch is the boys' call in Gaming Lab, never a card waiting on Charles (TH-715) |
| office-hours, autoplan, ceo-reviewer and other plan reviewers | plan-review | doc or review approved |
| speed run (project instructions, until it has a skill) | speed-run | finish line met or Charles stops it; next_step names the current stage |
| block chat (project instructions, until it has a skill) | block-chat | block marked done |
| any chat in a personal folder (project instructions, until it has a skill) | folder-chat | the chat says it's finished, or nothing on it waits on Charles |
| any chat in the Stack Work Project with no skill, once work can be left open (project instructions) | chat | the chat says the work is finished, shelved or dropped, and nothing on it waits on Charles |
| any chat in the Total Harness Project with no skill, once work can be left open (project instructions) | chat | the chat says the work is finished, shelved or dropped, and nothing on it waits on Charles |
| any chat in the Ed App Project with no skill, once work can be left open (the Dean's mandate); thread_key `ed-app:<build>`. Work a maker opened with its own opener (Explainer Maker, Game Maker, Screen Maker) stays on that maker's card; a screen Screen Maker does as part of this chat's work stays on this card. No boy's name and nothing a boy said in plain_name, next_step or the chats label | chat | the chat says the work is finished, shelved or dropped, and nothing on it waits on Charles |
| any chat in the Make Space Project (Charles's name for the maker division's claude.ai Project, 2026-12-15) with no skill, once work can be left open (project instructions); thread_key `maker:<build>`. A build run with `New build:` stays on its own maker-build card. No boy's name and nothing a boy said in plain_name, next_step or the chats label | chat | the chat says the work is finished, shelved or dropped, and nothing on it waits on Charles |
| any chat in the App Dev Project with no skill, once work can be left open (the Studio Director's mandate); thread_key `app-dev:<build>`. A run started with `Build app:` stays on its own `app-build:` card; a screen started with `New screen:` stays on Screen Maker's. No end user's name, personal or health details in plain_name, next_step or the chats label | chat | the chat says the work is finished, shelved or dropped, and nothing on it waits on Charles |
| any chat with no skill that leaves a hand-on (Closing out, bin 4) | chat | the hand-on is answered, or nothing on it waits on Charles |
| jobs (night runs, builds, repairers, wake-ups, runners) | job | the job clears it, or nothing on it waits on Charles |

New kinds are added here and to the database's kind list together.

The database refuses a next_step or plain_name with ids or codes in it ("Write
this without ids like TH-004 — say what it is."). Rewrite it in words and call
again.

It also refuses a card waiting on Charles (`waiting_on` `you`) whose next_step
says "click Done", "nothing is left", "nothing left", "when you've seen this"
or "glance at" ("Nothing here waits on Charles — close the card, or say what he
must choose."). Close the card, or rewrite it as the closed choice he must make.

## Changelog

- 0.7.5 (2026-12-27) — The project line names `set_card_project`, the Chief's
  tool for sorting cards; campaign gets its own line (Charles's alone). Bin 4
  looks for an existing card on the short list and opens it by key. Build
  BB-2026-12-22-short-card-list (Charles, 2026-12-22: "Approve").
- 0.7.4 (2026-12-15) — A chat in the App Dev Project with no skill checks in
  as kind `chat` once work can be left open, thread_key `app-dev:<build>`, with
  its `chats` label, so the Studio Director's wake-up and runs can match its
  chats to cards. Charles, 2026-12-15: "each chat in that project knows to wake
  up with the Studio Director Persona" (AB-004).
- 0.7.3 (2026-12-14) — A chat in the new Maker Project with no skill checks in
  as kind `chat` once work can be left open, thread_key `maker:<build>`, by one
  line in that Project's instructions. Inferred, not Charles's own words: Maker
  has no Operator yet (his call, 2026-12-14), so the Next steps list is the only
  place a stalled build shows; he can drop the line from the Project's
  instructions and this row with it. Maker decision "Maker is its own division
  with its own Project and record book".
- 0.7.2 (2026-12-08) — Closing out bin 3: an App Build chat may shelve a brief too (skills/app-build step 13 writes its own build briefs from Design Assist's template; EB-692).
- 0.7.1 (2026-12-08) — Change review (operator-design): Ed App chat cards use
  thread_key `ed-app:<build>` so Keep house and the Dean tell them apart; a
  maker's own opener keeps its own card; no boy's name or words on a card or
  its chat label (the label is left out when the first line names a boy).
- 0.7.0 (2026-12-08) — A chat in the Ed App Project with no skill checks in
  as kind `chat` once work can be left open, with its `chats` label, the same
  as Stack Work and Total Harness, so the Dean's wake-up and runs can match
  its chats to cards. Charles, 2026-12-08: "yes" to Ed App chats keeping
  their own card (decision CB-919).
- 0.6.0 (2026-12-08) — Finished games and lab reviews are not what the list is
  for: a game-maker card closes once the game is built and playable (Launch is
  the boys' call), and tech-discovery and tech-review cards never wait on
  Charles (briefs and reports are filed labelled Inferred). The Harness
  Pathfinder's Keep house closes stragglers and merges one effort's cards into
  one. Charles, 2026-12-08: "Remove finished games from the list. That should
  be standard. That is not what that list is for. Lab reviews should also not
  be on that list." Decision TH-715.
- 0.5.2 (2026-11-27) — Built means done: a job no longer checks in for a
  follow-up draft (no build writes one for a check), and the interactive
  build-chat row closes when the plan has succeeded. Decision CB-784; Build 93
  (BB-2026-11-25-built-means-done).
- 0.5.1 (2026-11-25) — A chat in the Total Harness Project with no skill
  checks in as kind `chat` once work can be left open, the same as Stack Work,
  so the Harness Pathfinder can tell which chats left work open. Charles,
  2026-11-25: "Yes match Stack work" (decision TH-305).
- 0.5.0 (2026-11-24) — A chat in the Stack Work Project with no skill checks in
  as kind `chat` once work can be left open, by one line in that Project's
  instructions; every other Project is unchanged. Four of the five newest Stack
  Work chats were on no list. Charles, 2026-11-24: "Yes, Stack Work only"
  (decision CB-769); changes his 2026-10-22 rule for that Project only.
- 0.4.1 (2026-11-10) — Kind `chat` added (database and table) and replaces the
  `folder-chat` stand-in for a skill-less hand-on; the folder-chat row closes
  without a click; the checkin refusal of non-asks waiting on Charles is
  written down. Build 78 (BB-2026-11-09-closing-out).
- 0.4.0 (2026-11-09) — Closing out: every chat and job sorts each leftover
  into do it / decide it / queue it / hand it on before saying done; only bin 4
  reaches Charles, as one card and the reply's Needs from you. A card closes
  itself when nothing waits on Charles ("click Done" finishes mean the same);
  closed job cards are not re-used. Charles, 2026-11-09, Design Assist chat:
  "Either those sorts of things get decided by claude and just taken care or,
  if claude can't make the decision, it gets put onto a to-do list." Seats:
  ai-system-design, oversight. Edited inline at his direction.
- 0.3.1 (2026-10-22) — Correction (Charles): the build is an identifier, not
  a grouper. Each chat names its own build (it is the card's title); chats
  don't match or reuse names. Grouping is by project, which only Charles sets,
  on the Dev tab.
- 0.3.0 (2026-10-22) — **build** is the main grouping: the chat infers it, reuses
  an existing one first, and many chats share it. project and campaign are
  filled in by Charles on the Dev tab, never by a chat. plain_name now names
  what this chat does within the build. Replaces 0.2.0's "project_label = the
  Claude project's name", which grouped unrelated work together. Charles,
  2026-10-22.
- 0.2.0 (2026-10-22) — Naming convention (project_label defaults to the Claude
  project's name; plain_name names the specific thing; thread_key from kind +
  plain_name). The Progress tracking section every skill carries, with a "None"
  form. Chat link via `recent_chats` (searching past chats for yourself never
  worked). Jobs check in too. Charles, 2026-10-22.
- 0.1.0 (2026-10-21) — Made by Build 44 (Next steps list and the Dev tab).
