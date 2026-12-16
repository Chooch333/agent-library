# Build Brief — BB-2026-12-16-adv-137-newest-share-first

**Plan:** 9b16dbea-5e28-4db4-adee-45e4ac3ec2d2 (Project State, project cbrain)
**Build:** unnumbered (Stack Advisor)
**Overnight:** yes · **target_repo:** Chooch333/agent-library · **after:** none

**What this is:** Shares are reviewed oldest first behind a backlog, so something shared today waits about three weeks. This takes the newest share first, then the oldest.
**What I'll do:** Change the pick order in the night run's first-look step, add one field to its marker, and correct the wording where it says "oldest first".
**What you'll do:** Nothing — click Declined on the Stack screen to stop it.
**Seated:** revision 1, report c9ec1cb7-a638-495b-b639-0ab49305bd12 (CB-969), seats intake

## Current state going in
### Asked for
- ADV-137. Charles asked on Dec 8 that everything he shares gets a review (TH-692). He set no order; oldest-first was Claude's choice. Field notes EB-794, EB-800 and EB-825 and lesson CB-926 name the wait.
- Checked live 2026-12-16: 3 posts (Dec 4, 6, 8) and 27 videos (oldest Aug 27) wait. 13 first looks were filed in nine nights (Dec 8–16). Three of those nights filed one item and one filed none.
- Trimmed to: one order rule, one marker field, wording. A 7-day "fresh" window was dropped: all three waiting posts would already be outside it.

## Receiving chat
The night runner.

## Scope
In: `skills/night-run/SKILL.md` step 6d (Pick and Marker) and its changelog; one wording line in `Chooch333/yt-relay` `posts/README.md`; the same wording correction in the R&D lab and Shared posts text of `Chooch333/cbrain` `concepts/stack-map.md`; the ledger row.
Out: the lists, opt-outs, tie-break, the "up to 3" rule, the nominations rule, the report backlog, the night brake, the caps, and the R&D lab light's check.
**Stack Flow:** wording only in two parts' text; no new check, because the light already goes amber when nothing is filed.
**Cost:** none. Same number of first looks a night. $0 money.

## Directive
1. In step 6d, **Pick**, replace only the order with: "Order: the night's first pick is the newest waiting share (post or Charles video, by `requested_at`); every later pick that night is the oldest waiting. If the old marker says `old_item_taken: false`, the first pick is the oldest instead, so the old pile never misses two working nights in a row."
2. Same step, **Marker**, add: "`old_item_taken`: true when tonight took at least one item as the oldest waiting, false when it took only the newest; kept from the old marker when no item was taken."
3. Add one changelog line and bump the skill's version.
4. In yt-relay `posts/README.md`, change "one post a night, oldest first" to "newest share first, then the oldest waiting". Make the same correction wherever the stack map's R&D lab and Shared posts text says oldest first.
5. Proof: a read-only pick against the live files. Write nothing.
6. Last step: mark LEDGER row ADV-137 in `Chooch333/cbrain` `docs/advisor/LEDGER.md` `addressed`, "done for you — built YYYY-MM-DD, BB-2026-12-16-adv-137-newest-share-first".

## Acceptance
1. Step 6d carries both sentences, read back from main; everything listed under Out is unchanged in the diff.
2. The read-only pick gives the newest waiting share first and the oldest waiting one second (an August video on today's files).
3. With `old_item_taken: false`, the first pick is the oldest one instead.
4. The two wording corrections are read back.
5. The ledger row reads `addressed`.

## Pasteable prompt
> Execute Build Brief BB-2026-12-16-adv-137-newest-share-first. Pull the plan from Project State (plan_id 9b16dbea-5e28-4db4-adee-45e4ac3ec2d2, project cbrain). Answer forks yourself; stop only at hard gates. Standing rules CB-185, CB-121, CB-103 apply.
