---
name: team-builder
version: 0.11.3
status: draft
triggers: ["Loaded by the Expert Desk at grow step G3 (expert mode)", "Loaded by skills/operator-setup at its Build step, pointed at an operator-draft note (operator mode)", "Loaded by the Expert Desk at team grow step T4 (team mode)", "Loaded by a build chat when its Build Brief names a new skill under Skills: (skill mode)", "Loaded by the Expert Desk's CE job at its Fold step (after the Sunday 00:00 Run all or the 01:00 catch-up of the scheduled task \"Expert CE\"), pointed at the waiting lens-notes on expert-bench (update mode)", "Loaded by a helper of the night run at its fold step 6b, with only: the day's lens-notes that cite a charles-correction decision (update mode with only:)"]
dependencies: []
owner: Charles
updated: 2026-12-08
requires: [references/expert-brief.md, CONVENTIONS.md, references/chat-capture.md, references/thread-checkin.md]
wiring:
  runs: with-you
  starts: "called by the Expert Desk (grow, team grow, or its Expert CE job) or by a build chat; never by a trigger phrase"
  runs_in: claude-chat
  reads: [the approved spec, agent-library experts, CONVENTIONS, SKILL_TEMPLATE, "waiting lens-notes on expert-bench (update mode)"]
  writes: ["experts/<slug>/BRIEF.md (new, active)", "the captain's BRIEF.md (revisions the spec names)", "experts/INDEX.md (one row)", "skills/expert-desk/profiles/<domain>.md (a new captain's row, or a new card marked ~; for a team, a reused captain's row)", "a reused captain's profiles: line (team mode)", "skills/<slug>/SKILL.md (new, active)", "AGENT.md (one routing row)", "an existing experts/<slug>/BRIEF.md (the noted brief, and any brief the sweep hits): Lens lines, Our way lines a proved record changes, origin marks, version, changelog (update mode)", "lens-note tags: folded, folded-<sha7>, routed (update mode)", "Comms Table posts on expert-bench (update mode)", "Next steps cards, kind job (update mode)", "field notes on expert-bench for tool facts: tags field-note, expert-ce, expert-<slug> (update mode)"]
  stack: []
  origin: yours
  label: Team Builder
---

# Team Builder

## What
The one skill that puts a new member on the team: an expert's brief or a skill's SKILL.md.
It takes an approved spec, writes the file to its format, runs the mechanical checks,
registers it, commits it (an expert or a skill, both as active) and reads it back. It judges nothing: whether the
expert or skill should exist was settled before it is called (the Roster Builder, plus
Charles's confirmation for a captain, for an expert; a Build Brief, or a skill-authoring
spec note filed by the Expert Desk when a grow needs a new skill, for a skill). Experts judge, skills
execute (TH-135); this is the execution half of growing the team. In update mode it
also keeps the team current: it folds waiting lens-notes into existing briefs by
mechanical rules, in a scheduled run with nobody present: a change a newer record
proves is folded without Charles, a tool fact becomes the expert's own field note,
and only what it may not write goes to him.

## When
**Fire when:** the Expert Desk reaches grow step G3 with an `expert-draft` note
(expert mode); the Expert Desk reaches team grow step T4 with a team note, its draft
notes and a fit note (team mode); a build chat is executing a Build Brief whose `Skills:` header or
scope names a new skill, or the Expert Desk's grow step G3 hands it a `skill-spec` note
from a skill-authoring seat (skill mode); or the Expert Desk's CE job reaches its Catch-up
and fold step (the Sunday 01:00 firing of the scheduled task "Expert CE") with lens-notes
waiting on `expert-bench` (update mode); or a helper of the night run reaches its fold
step 6b with `only:` the day's correction lens-notes (update mode with `only:`).
**Don't fire when:** deciding whether an expert is needed (the Roster Builder); editing
an existing skill's rules (an ordinary build under the Execute row); the content is a
Project State note, a cbrain entity or anything that is not a brief or a SKILL.md
(update mode never writes a cbrain brief; a tool fact is filed as the expert's field note).

## How
| Step | Precondition | Action | Evidence | Recovery |
|---|---|---|---|---|
| 1 Read | the spec: expert mode, the `expert-draft` note (brief text + the captain's revisions); skill mode, the Build Brief section | Read the spec whole, `references/expert-brief.md` or `SKILL_TEMPLATE.md` + CONVENTIONS, and the captain's brief (expert mode). | Spec id; files read | No spec, or a spec with no name or no body: stop and say what is missing. Never invent content. |
| 2 Write | spec read | Expert: write `experts/<slug>/BRIEF.md` from the spec in the brief format, `status: active`, changelog line; apply the captain's revisions to the captain's brief (version bump, changelog line). Skill: write `skills/<slug>/SKILL.md` from the template, `status: active`. Draft locally first; nothing committed yet. | Draft files | A field the spec does not supply: leave it blank and list it in the receipt; never fill it from memory. |
| 3 Check | drafts written | Run the mechanical checks for the mode (below). | Check list with pass/fail per line | Any FAIL: stop, report the failing lines to the caller, commit nothing. Never fix a FAIL silently; the Roster Builder or the Build Brief supplies the fix. |
| 4 Register | checks pass | Expert: add the row to `experts/INDEX.md` (level, under, call_when copied word for word, status active; replace a stub row if one exists). A captain: add it to `captains_default` of the profile card its brief names under `profiles:`; if no card of that name exists, write `skills/expert-desk/profiles/<name>.md` from `profiles/harness.md`'s shape, with the "Done means" and severity lines drawn from the spec and marked ~ for Charles to refine on first use. A craft never touches a card. Skill: add the AGENT.md routing row the Build Brief gives, and a CHANGELOG.md line. | Row text | Name collides with an existing row: stop and report. |
| 5 Commit | registered | One commit per file, each message naming the build or desk run. | Commit SHAs | A commit fails: retry once, then stop and report what landed. |
| 6 Read back | committed | Fetch every written file from main and compare to the drafts. | "read back: identical" per file | A mismatch: report it; do not re-commit without saying so. |
| 7 Receipt | read back | Return to the caller: files written, SHAs, index or routing row, any blank fields, check results. | Receipt | — |

### Update mode
Loaded by the Expert Desk's CE job at its Fold step (after the Sunday 00:00 Run all,
or the 01:00 catch-up, of "Expert CE"), pointed at the waiting lens-notes on `expert-bench`. Nobody is
present: nothing here asks a question or waits on an approval, and every outcome is a
commit, a tag, a post, a card, a field note or a receipt line. Team Builder still judges
nothing about whether an expert should exist; it sorts each note by the rules below and
writes only what the sort allows. Steps 1 to 7 above do not apply; these rules do.

**`only:`** The caller may pass `only: <note ids or a tag>` (the night run's fold step
6b does, with the day's lens-notes that cite a `charles-correction` decision). With it,
the run sorts and folds only those notes: ids (display ids such as EB-xxx, or row ids)
name the notes; a tag keeps only the waiting notes whose own tags hold that tag exactly.
Every other waiting note is left as it is: not sorted, not tagged, not written into any
brief, and not listed in the receipt (it waits for the next full run). A named note that
is not waiting (already `folded` or `routed`, or not a `lens-note` on `expert-bench`) is
listed in the receipt and not touched. Rules 1 to 6 apply as written to the notes in
scope; rule 4 builds each brief from main with only the in-scope notes' lines. The sweep after an (e) fold (rule 3) still reads every brief: a hit is a line, not a note. Without
`only:`, unchanged: every waiting note is sorted.

**Rules**
1. **Waiting** = a note on `expert-bench` whose tags hold `lens-note` and one `expert-<slug>`, and neither `folded` nor `routed`. `find_by_tags` expands tags fuzzily: keep only rows whose own tags match exactly. A note with no `expert-` tag, with two, or whose slug has no `experts/<slug>/BRIEF.md` (or only a stub row) is left waiting and listed in the receipt.
2. **Never** edit an Our way line, or a line whose source is Charles's own record, except by sort (e) Proved or its sweep. Never edit the header (except `version`) or any section but Our way, Lens and Changelog. Never write a figure into a brief. Never write an Our way line without its origin mark (`references/expert-brief.md`). Never change a note's text or delete it; tags are the only write to a note. Never seal or file a cbrain brief.
3. **Sort each note.** Check in this order, (a), (e), (c), (b), (d); the first that fits wins, so a proved change folds even when it touches an Our way line or carries a tool fact, and an unproved Our way change reaches Charles (its tool fact, if any, is still filed as a field note in the same run).
   - **(a) Already folded:** the note's display id (EB-xxx) is in that brief's Changelog. Find the commit that folded it: `list_commits` on main (up to the last hundred), the newest message with "Expert CE fold" and that id. Add tags `folded` and `folded-<first seven characters of its SHA>`; no such commit → `folded` alone, listed in the receipt. Write nothing else.
   - **(e) Proved:** (a note tagged `sweep-candidate` is (e) only when this run's own can-both-be-followed question again answers yes; see Second pass) the note's change rests on a record newer than the line it changes: a Charles decision or dated statement, a shipped build (plan succeeded), a test, a stack fix log row (`stack_repairs`), or a file read cited in the note. Confirm the record in this run: `search_state` or a Project State read for a decision, lesson, note or plan (plans: status succeeded); a cbrain read for a `stack_repairs` row; `get_file_contents` for a cited file. Confirmed → fold it in place (rule 4): rewrite the Our way or Lens line the note names, or add the line it proposes, cite the record in its bracket, and set an Our way line's origin mark from the record (a Charles decision or dated statement → `Charles ·`; a build, test, stack fix log row, judgment call or file read → `Claude ·`; an outside default → `field ·`; the line keeps a higher mark it already had from sources that still stand). An Our way line folded or added here gets its `{<home> · <strength>}` label from the note (`references/expert-brief.md`, Home and strength): a line already labeled with another home adds the note's home when the note shows it reused well there; a strength the note does not take from Charles's words ends `· Inferred` and is no stronger than `best practice`; a note with no home gives `general`. Changelog `folded EB-… (proved: <record>)`. A record that cannot be found, is older than the line, or says something else → not (e); sort on.
   - **Sweep, after each (e) fold.** The sweep's key is the claim the fold removed (the words the old line had and the new one drops, quoted from the text read from main) plus the sources the record replaced. Read every active brief on `experts/INDEX.md` from main, the folded brief included. A line is a hit when it states that claim (the same words, or the same claim cited to a replaced source) and its newest source is older than the record. A line that only shares a word with the claim is not a hit. A hit whose own newest source is a Charles record that says otherwise is a clash and goes to (c), not the sweep. Each hit is folded under (e) in this run, in its own brief's rule 4 write: a line that restates what the folded line owns loses that clause and, where it still needs the point, says "<expert>'s <Our way|Lens> N holds this"; a line that rests on the claim is rewritten to what the record says; a line whose only claim the record removes is cut. Each swept line cites the record and the note in its bracket (`…; <record>; swept from EB-…`), with its origin mark set as in (e). A waiting lens-note on the same line that rests on the same record folds with it. The sweep adds no line, touches no header, and does not sweep again from a swept line.
     **Second pass, can both be followed.** A reworded copy shares no words with the claim, so after the word sweep, take each Our way and Lens line on the bench that cites a source in the same corner as the record or shares the record's key terms (individual lines, never whole briefs), and ask of each pair (the record's rule, the line) one yes or no question: "Does this line require, allow or assume something that directly conflicts with the rule, so that following both at once is impossible? Answer yes only then; if they merely cover the same topic, answer no." A yes is never edited in this run: file one `lens-note` on `expert-bench` for that line's expert, tags `lens-note`, `expert-<slug>`, `sweep-candidate`, Inferred, quoting the line and the rule and citing the record and the note that proved the fold. A later run sorts it under (e) only when that run asks the same question afresh and again gets yes; a second no tags it `routed` with the reason in the receipt. It never reaches Charles unless (c) applies. The receipt lists each candidate filed.
   - **(c) For Charles:** only two cases. Two of Charles's decisions clash (the note's record and the line's source are both his and say different things); or a new opinion with no record behind it would change or add an Our way line. Never edited here. A new opinion that reads as a risk (how work in the corner goes wrong), not a practice, is not (c): it lands as a ~ Lens line under (d), and reaches Charles only when a design wants to adopt it as Our way (as EB-059 did). First `list_judgment_calls` on `expert-bench`; a post already naming this display id → only tag. Otherwise `post_judgment_call` on `expert-bench` (plan_id: the plan the CE job passes, else the Build 68 brief `0e08817e-5ff9-4e63-a3cf-72d96c572ed7`), title "Expert CE: <expert> — <the line, by what it covers>", `action_needed: needs-charles`, `plain_summary` one plain sentence naming the expert, the line and what the note says should change, context with the display id, the note's text, the line quoted and the brief's path (and, if the note also carries a tool fact, that it does: the tool fact is filed as a field note per (b) in this run, and the post names its id). Then the Next steps card (rule 5). Then tag `routed`.
   - **(b) A tool fact:** the note says how a tool, service or connector behaves (what it exposes, accepts, refuses or returns), not how work in the corner goes wrong. Tool facts live in the expert's field notes, never in a brief (expert-brief.md) and never in a cbrain draft. File one `field-note` on `expert-bench` for the expert the note came from: tags `field-note`, `expert-ce`, `expert-<slug>`; one finding, the note's tool fact in its own words, starting "Inferred." and ending with its source cited (the note's display id and the sources it gives). First `find_by_tags` for a field note on that expert, matched exactly, that already cites this display id: one exists → no second note. No draft, no gate, no question to Charles. Tag the lens-note `routed`; the receipt names the field note's id.
   - **(d) A Lens line:** everything else. One Lens line in that expert's brief: the claim in one line, no digits outside a date or an ID, starting `~ ` when the note says Inferred, ending with the note's display id in brackets (the note's own sources may precede it inside them). A note that corrects a named Lens line whose source is not Charles's record rewrites that line in place, keeping its number and sources and adding the display id.
4. **Writing a brief** (all (e) and (d) notes and sweep hits for one expert together):
   - Read `experts/<slug>/BRIEF.md` from main and keep its blob sha. Build the new file from that text: the Our way and Lens lines folded, added or rewritten, `version` patch-bumped, one Changelog line `- <version> (<date>): folded EB-… (proved: <record>), EB-… (Expert CE)`, plus `swept <Our way|Lens> N (proved: <record>, via EB-…)` for each sweep hit; nothing else changes.
   - Run the expert-mode Our way and Lens checks on the result. Our way: every line ends with a source in brackets that starts with its origin mark (`Charles ·`, `Claude ·` or `field ·`), and no `~ field default` remains; a line without a mark is a FAIL, even one this run did not touch. Lens: at least ten lines (no upper limit), each ending with a source in brackets, no digits outside dates or IDs, no more than three lines shared with any other brief on the bench. A FAIL → commit nothing for that brief, leave its notes waiting, list the failing lines in the receipt.
   - Commit with one whole-file `create_or_update_file` on main through the GitHub connector, keyed on the blob sha just read; message "Expert CE fold: <slug> — EB-…, EB-…". One commit per brief.
   - A conflict (409, sha mismatch): re-read the file, layer this run's changes on top of what is there now (bump from the version now there; a note now named in its Changelog becomes (a)), rerun the checks, retry once more. Still failing → stop that brief, leave its notes waiting, list it in the receipt.
   - Fetch the brief from main and compare it to what was sent. Identical → tag each folded note `folded` and `folded-<sha7>`. A mismatch → no tags, its notes stay waiting, the receipt says so; never re-commit without saying so.
5. **Next steps card** (every (c)): one `checkin` per expert per run, kind `job`, `source: job`, thread_key `job:team-builder-ce-<slug>`, plain_name "<expert> brief changes to decide", waiting_on `you`, next_step in plain words with no ids: what the expert's brief would change and that the ask is on the Comms Table. Two notes for one expert in a run share one next_step naming both.
6. **Receipt** to the caller, per expert: notes folded as proved (display ids, the record each rests on, commit SHA), notes folded as Lens lines (display ids and commit SHA), tool facts filed as field notes (display ids and field-note ids), routed to Charles (display ids and post ids), left waiting and why (no brief, a check FAIL with its lines, a conflict, a read-back mismatch), lines swept (brief, line, record, the note that proved it, commit SHA). Plus any note with no expert or two.

### Operator mode
Loaded by `skills/operator-setup` at its Build step, pointed at an `operator-draft` note on Project State project `cbrain` (the confirmed walk-through answers, the operator-design seat's verdicts and the mandate text). It writes a new Operator's tech items and judges nothing: whether it should exist and what it may do were settled by the operator-design expert and Charles's confirmation. The tech-item list is the brief's, never this skill's memory: read `experts/operator-design/BRIEF.md` and complete every Our way line marked *category*; copy nothing it marks *first Operator's own*.

Steps 1 to 7 above apply, with these writes at step 2 and these registrations at step 4:
- **Mandate:** `operators/<slug>/MANDATE.md` from the note's mandate text, in `references/operator-mandate.md`'s shape, `status: active`.
- **Run registration:** one row in the Operator table in `skills/operator-run/SKILL.md` (title, start phrases, mandate path), a patch version bump and one changelog line there.
- **Start phrases:** added to the AGENT.md Operators row; one Disambiguation line when the note says a phrase could fire another row.
- **Bench pages:** each new move the note names becomes a section of a read-only reference page under the skill that owns the data's door, with that skill's pointer line, patch bump and changelog line. A move that needs a new skill, or one that writes, is not written here: stop and say it needs a Build Brief.
- **Stack Flow:** one dot for the Operator on cbrain `concepts/stack-map.md`, shaped like the newest Operator dot there, with its lines, the two counts in the note text corrected, and one dated paragraph. Pull or re-read the file afterwards and confirm it still parses and no line points at a missing dot.
- **Expert:** when the note names an expert that is not on `experts/INDEX.md`, the Bench row names the fallback seat the note gives, and the receipt names the missing expert so the calling chat grows it on the spot (`skills/expert-desk/SKILL.md`, How — grow); a calling session that cannot start helpers files one `grow-ask` note on `expert-bench` and opens the Next steps card How — grow names.
- Nothing is written for the starter skill, the Agent Team view or the log table: they cover every Operator already.

**Mechanical checks, operator mode**
- Mandate: the header line (slug, version, status, owner, updated); every section of the template, in order, under its exact heading; under sixty lines; tables where the template has tables.
- No names of jobs, clients, people or companies in the mandate or a bench page (the repo is public).
- Authority: "Never" includes sending to anyone but Charles and judging its own goal.
- Standing check names a checker that is not the Operator.
- Bench: at least two rows that are different kinds of move; every "Use when" names a fact a run can read; every File path exists (fetch each); every "Yes" under Writes matches an Authority entry ("May, alone" or "Only on Charles's ask").
- Each start phrase appears in no other AGENT.md row, or a Disambiguation line is written.
- The slug is not an existing Operator's, skill's or expert's name; the title is not a locked word.
- Run by is `skills/operator-run/SKILL.md`.
A FAIL: stop, report the failing lines, commit nothing.

**Receipt, operator mode:** files written and SHAs, the operator-run row, the AGENT.md phrases, the dot and counts, any grow-ask, check results, and anything the note asked for that was not written and why. The hidden-data test is `skills/operator-setup`'s next step, not this mode's.

### Team mode
Expert mode, once per expert, in the team note's build order: captains before their crafts.
- **Read** the team note, every draft note and the fit note. Apply the fit's cuts and rewordings to each draft before step 2.
- **Captain revisions** come from the fit note's merged set, not the drafts. Apply to a captain only the lines tagged with crafts that passed their checks; lines for a craft that stopped are left out and listed in the receipt.
- **Refresh rows** (an expert on the bench rewritten whole to the current brief format): overwrite its BRIEF.md, keep its name, bump its version, add a changelog line; update its index row only if call_when changed; skip the overlap check against its own old brief.
- **Overlap check** runs as each expert lands, so later teammates are checked against earlier ones as well as the bench.
- **A FAIL** stops that expert and every craft under it in this team; commit nothing for them; carry on with the rest. Never fix a FAIL silently.
- **Profile card.** New captains: step 4 as usual. A captain marked *on the bench* that the team note places on a card: add the card to its `profiles:` line (version bump, changelog line) and to the card's `captains_default`, unless that would put the defaults past the card's `max_seats`; then leave both and list it in the receipt.
- **Receipt:** one table for the team: expert, landed or stopped (with the failing lines), SHAs, index row, captain lines left out, card changes.

### Mechanical checks, expert mode
- Header: all nine fields; `under` empty only for a captain; `status: active`.
- Our way: a craft has at least 5 lines, a captain 0 or more, with no upper limit (never merge or cut a sourced line for length); most important first; each line names a job, how we do it, and ends with a source in brackets that starts with its origin mark, `Charles ·`, `Claude ·` or `field ·` (`references/expert-brief.md`; several sources take the highest, Charles then Claude then field; unclear is Claude, never Charles by guess); a line without a mark, or still marked `~ field default`, is a FAIL; a `{<home> · <strength>}` label, when a line has one, names `general` or existing profile card names and one of `hard rule`, `strong default`, `best practice`, `suggestion`, and an `· Inferred` label is no stronger than `best practice` (else a FAIL; a line with no label passes); no digits outside a date or an ID; no client, job or employer names (the repo is public).
- Lens: at least 10 lines, no upper limit; every line ends with a source in brackets; no digits outside a date or an ID (the claim and the pointer, never the figure); an uncertain line marked ~.
- Every path under `reads` and `references` exists (fetch each one); no outside URL under `reads` or `references`; a `sources` entry is checked for form only (an http or https URL).
- No more than three lens lines shared with any brief on the bench (word-overlap, then eyeball the hits).
- `call_when` present and one line; the index row matches it word for word.
- The name is not a locked word in CONVENTIONS and not an existing expert's name.
- The captain's revisions (lines moved, call_when changes) are applied, with its version bumped and a changelog line.

### Mechanical checks, skill mode
- Seven contract fields; seven body sections in order; a `wiring:` block.
- Every pitfall carries a trace in brackets.
- Under 500 lines; rules at the top (a skill is read once and only its first 5,000 tokens return after compaction [TH-134 line 15]).
- The name is not a locked word and not an existing skill's name.
- The AGENT.md row the Build Brief gives is present; `description` is present if the surface routes on it [TH-134 line 13].

## Progress tracking
Expert, team and skill mode: none; they finish in one run inside the calling chat and the receipt goes back to the caller.
Update mode follows `references/thread-checkin.md` (naming convention and when to check in).
- kind: job
- build: the expert's name + "brief changes to decide", e.g. "lanes brief changes to decide" (thread_key "job:team-builder-ce-<slug>", `source` "job")
- Opens when: a run routes a note to Charles (rule 3 (c), or a full Lens)
- Checks in: when a run leaves something open (rule 5; waiting_on `you`)
- Closes when: every note routed to Charles is decided, so nothing on it waits on Charles (`close_thread`, closed_how "nothing left for you"; Closing out in `references/thread-checkin.md`); the chat where he decides them closes it. A CE run never closes or reopens the card.

## Examples
Expert mode: the Expert Desk's first grow run under this skill (none yet; the dry runs of 2026-11-02 were written by hand). Skill mode: the next Build Brief that names a new skill.

Update mode, a dry sort of the four notes waiting on 2026-11-04 (no run has happened yet): EB-017 (intake: a second half of an Our way line superseded by Charles's "Yes sources"), EB-018 (c-stack: a candidate Our way line from Charles's own words), EB-019 (lanes: an Our way line and a Lens line said wrong, with a suggested line) and EB-020 (lanes: an Our way line that cannot be done from a chat, plus how the scheduled-task tools behave) all sort to (c): four Comms Table posts, needs-charles; three Next steps cards (intake, c-stack, and one for lanes naming both its notes); each note tagged `routed`; no brief is committed. EB-020's tool fact is named in its post, not drafted, because (c) is checked before (b). (That was 0.3.x; under 0.4.0 all four sort to (e), below.)

Update mode 0.4.0, a dry sort of the seventeen notes behind Comms Table posts EB-J-009 to EB-J-025, as a run would have met them before the design chat folded them by hand (commit 979d646), records confirmed on 2026-11-10: sixteen sort to (e) Proved: EB-017 and EB-018 (Charles's EB-016 and his dated words), EB-019 (TH-088; run notes TH-043, TH-011, TH-015), EB-020 (the create_trigger schema has no connector, repo or model field), EB-070 (CB-515, C-075, CB-517), EB-031 (stack fix log row; the dispatch script read), EB-098 (stack fix log row; E-353), EB-047 (E-386, E-389), EB-110 (CB-492; a succeeded plan; CB-581), EB-123 (WG-213; CB-573), EB-124 and EB-125 (Build 66 and two succeeded fix plans), EB-130 (Build 67, TH-149), EB-139 and EB-140 (CB-588 and stack fix log rows), EB-146 (stack fix log row; the tsconfig read). EB-059 (an outside talk, no record either way, about drift going unseen) is risk-shaped: a ~ Lens line under (d). None reaches Charles; the design chat's handling matches line for line.

## Pitfalls
- A check run on a Project State note instead of the committed file has no receipt; "every reads path exists" was never really fetched. Check the file you wrote, then read it back from main. [TH-139]
- Two briefs seeded by one chat on one day shared six lens lines; the overlap check is against every brief on the bench, not the ones that come to mind. [TH-139]
- Figures in lens lines went stale within a day; keep the pointer, drop the number. [TH-139]
- A proposal carried as chat text or an attachment was lost between chats; the spec is a Project State note or a Build Brief, never a message. [dry run 1, 2026-11-02]
- Teammates researched in parallel each wrote revisions for the same captain; the fit note merges them once, and only lines for crafts that landed are applied. [Build 65]
- The check job once lived in an expert's brief and the expert seated to run it had never seen it; mechanical checks live here, in the skill that writes. [TH-J-045 follow-up, Build 64]
- A scheduled run cannot answer an approval prompt: the first live Stack Repairer run's edits hung and saved nothing, most likely waiting on a confirmation nobody could give. Nothing in update mode waits on a question; every outcome is a write or a receipt line. [stack-repairer 0.2.0 changelog, 2026-10-07]
- Two runs can write one brief (a rerun of the 01:00 job, or a chat folding by hand the same night). The write is whole-file and keyed on the blob sha just read; a 409 means re-read and layer this run's change on top, never overwrite what the other run wrote. [BB-2026-11-03-expert-ce, directive 3]
- Sending every note that touched an Our way line to Charles put seventeen posts on his desk, sixteen of them already settled by a newer record; a change a confirmed newer record proves is folded and cited (e), and only a clash between his decisions or an unbacked new opinion on Our way reaches him (c). [EB-017 to EB-020, 2026-11-03; EB-J-009 to EB-J-025; TH-155, Charles 2026-11-09]
- Tool facts drafted as cbrain briefs for Charles to approve sat in `_briefs/` for up to twelve days, and the email approval gate counted them as waiting emails; a tool fact is the expert's own field note, filed with no gate. [BR-REJECTED-2026-11-08-c39d, -e447, BR-REJECTED-2026-11-15-9026; Build 87]
- A line whose author was not recorded reads as settled when it may be an inference; every Our way line carries its origin mark, and a run that cannot tell marks it Claude, never Charles. [BB-2026-11-09-expert-fold-rule]

## Changelog
- **0.11.3** (2026-12-08): grow on the spot (expert-desk 0.10.0). An expert is written after the Roster Builder's reframe plus Charles's confirmation for a captain only; skill mode also takes a `skill-spec` note from a skill-authoring seat at the desk's grow step G3 in place of a Build Brief; operator mode no longer files a grow-ask itself but names the missing expert for the calling chat to grow (a session without helpers files the grow-ask and a Next steps card). Charles, 2026-12-08: "agreed, change rule" (EB-673).
- **0.11.2** (2026-12-03): operator-mode checks drop the rule Charles removed on 2026-12-01 (CB-881, "drop the rule altogether. I don't think I like the rule."): a "May, alone" entry may change data the Standing check reads, and a "Yes" under Writes may match a "May, alone" entry. CB-881 recorded this as done library-wide; main still carried it. Same fold as operator-design 0.2.0 (EB-551, EB-553).
- **0.11.1** (2026-12-03): the expert-mode reads check covers `references` and `sources` (expert-brief 0.7.0).
- **0.11.0** (2026-12-03): the sweep gets a second pass for reworded copies. Candidate lines (same corner or the record's key terms, line by line) are each asked one yes or no question, can the line and the overturned rule both be followed; a yes is filed as a `sweep-candidate` lens-note, never edited in the same run, and is folded only when a later run asks again and gets yes again. From an outside review (agent-library docs/reviews/2026-12-02-expert-desk-and-bench-review-gemini.md, follow-up answer 2026-12-03); Charles, 2026-12-03: "Yes, go ahead. Proceed."
- **0.10.0** (2026-12-03): Our way lines carry an optional `{<home> · <strength>}` label (expert-brief 0.6.0). Update mode (e) sets it from the note (a reused-well note adds a home; Claude-chosen strength is Inferred and no stronger than best practice; no home given → general); the expert-mode check refuses a label with an unknown home or strength, or an Inferred one above best practice. Existing unlabeled lines pass and are not relabeled wholesale. Charles, 2026-12-03, Stack Work chat on cross-domain crafts: "Build all three." Seat: ai-system-design.
- **0.9.0** (2026-12-03): update mode sort (e) sweeps. After each proved fold, the claim it removed is searched in every active brief on main, the folded brief included; each line still stating it is folded in the same run under (e), cited to the same record: a restated copy of another expert's line becomes a pointer to it, and a line whose only claim is gone is cut. Waiting notes on a swept line fold with it; the receipt lists swept lines; `only:` runs still sweep the whole bench. Fixes the two stale lines folds left behind: coding Our way 5 after lanes folded EB-408, and operator-design Lens 1, 8 and 9, which its own 0.1.1 fold saw and could not write (EB-534, EB-535). Fold rule TH-155; one owner per line (expert-brief.md); no new scheduled task (CB-798). Seat: ai-system-design (Stack Work chat 2026-12-03); Charles, "proceed with all three".
- **0.8.0** (2026-11-27): a new skill is committed `status: active`, same as experts (step 2, What, wiring), and operator mode writes a new mandate `status: active`; no "draft until proven". Existing skills marked draft are not flipped. Charles: "draft until proven" on new skills and Operators, "drop" (decision CB-784; Build 93, BB-2026-11-25-built-means-done).
- **0.7.0** (2026-11-24): operator mode, loaded by `skills/operator-setup` at its Build step with an `operator-draft` note: writes the mandate (draft), the Operator's row in operator-run's table, its AGENT.md start phrases, read-only bench pages under the owning skill and its Stack Flow dot; the tech-item list is read from the operator-design brief's lines marked *category*; its own mechanical checks; a move that needs a new skill or a write stops for a Build Brief. Written from one Operator (the Project Manager), so expect a rewrite after the second. Charles, 2026-11-24: "I want to walk through some steps to create the operator and I want the structure of the operator's tech items." Built inline in the Operator design chat.
- **0.6.0** (2026-11-20): update mode sort (b) files a tool fact as one `field-note` on `expert-bench` for the expert it came from (tags `field-note`, `expert-ce`, `expert-<slug>`; one finding, Inferred, its source cited) and tags the lens-note `routed`. No cbrain draft and no approval gate: the three drafts it had written sat waiting on Charles for up to twelve days and lit the email approval gate red as if they were emails. A note that sorts to (c) and carries a tool fact files that field note in the same run. Rule 2 unchanged. Build 87 (BB-2026-11-19-stop-false-asks); Charles 2026-11-17, experts learn "the same way that you automatically update the project memory".
- **0.5.0** (2026-11-13): update mode accepts `only: <note ids or a tag>`: with it, only those notes are sorted and folded and every other waiting note is left untouched; without it, unchanged. Called by the night run's fold step 6b so Charles's corrections reach the expert briefs the same night (Build 82, BB-2026-11-12-funnel-facts-capture).
- **0.4.1** (2026-11-10): update-mode card closes once every routed note is decided and nothing on it waits on Charles, not on a click (Build 78, BB-2026-11-09-closing-out; references/thread-checkin.md 0.4.0, Closing out).
- **0.4.0** (2026-11-10): update mode sort (e) Proved, checked before (c): a note whose change rests on a newer record (a Charles decision or dated statement, a shipped build, a test, a stack fix log row, a cited file read), confirmed by the run, is folded in place in Our way or Lens, cited, its origin mark set from the record, version bump, changelog `folded EB-… (proved: <record>)`. (c) narrows to two of Charles's decisions clashing, or a new opinion with no record that would change Our way; a risk-shaped new opinion lands as a ~ Lens line. Expert mode and update mode refuse an Our way line without an origin mark (`Charles ·`, `Claude ·`, `field ·`; expert-brief 0.5.0). Dry sort of EB-J-009 to EB-J-025 in Examples: sixteen proved, EB-059 to the Lens, none to Charles. Build 77 (BB-2026-11-09-expert-fold-rule); the fold rule is Charles's, 2026-11-09 (TH-155).
- **0.3.1** (2026-11-04): no upper limit in the expert-mode checks (Our way at least 5 for a craft, Lens at least 10) or in update mode's Lens check; the full-Lens route to Charles (needs-design-check) and its Next steps card are gone. Lines most important first; never merge or cut a sourced line for length. Charles 2026-11-04, bench-wide (expert-brief 0.4.0).
- **0.3.0** (2026-11-04): update mode, loaded by the Expert Desk's CE job at Catch-up and fold (Sunday 01:00, scheduled task "Expert CE"), safe with nobody present: each waiting lens-note is sorted (already folded → tags only; touches Our way or a Charles-sourced line → Comms Table needs-charles plus a Next steps card; a tool fact → a draft cbrain capture brief for the Archivist in `_briefs/`; else one Lens line, or needs-design-check when the Lens is full); whole-file sha-keyed writes with re-read-and-layer on a 409, Lens checks before commit, read-back, then `folded` + `folded-<sha7>` tags; one receipt per expert (Build 68, BB-2026-11-03-expert-ce).
- **0.2.1** (2026-11-03): Our way check (expert-brief 0.2.0); team mode writes *refresh* rows, so an expert already on the bench can be rewritten to the new format inside a team grow. Charles: craft experts must know how things ought to go in their corner.
- **0.2.0** (2026-11-03): team mode, loaded at the Expert Desk's team grow step T4: captains first, the fit note's cuts and merged captain revisions applied, a failed expert stops only itself and its crafts, a reused captain joins the team's profile card within max seats, one team receipt (Build 65, BB-2026-11-03-team-grow).
- **0.1.0** (2026-11-03): first version (Build 64, BB-2026-11-03-team-builder).
