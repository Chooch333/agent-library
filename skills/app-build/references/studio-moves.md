# Studio moves — the Studio Director's bench
version: 0.1.0 · updated: 2026-12-15 · read-only reference, run by `skills/operator-run` for `operators/studio-director/MANDATE.md`

The moves below write nothing but the Studio Director's own `operator_log` rows. Each one ends in a line for Charles: the state in plain words, and one recommended next move, which this chat makes itself on his yes (`references/stack-work-moves.md`, Rules, Run it here).

## §1 Where the app stands
Use when: Charles asks how an app is doing, or a tab on his App Dev list has a PLAN.md stop waiting on his word 7 days or more.
1. Read the app's Project State project: open blockers, open next moves, the three newest notes and decisions.
2. Read the app's PLAN.md in its repo: the current release, the stop it is at, and what that stop waits on.
3. Read the newest deployment of its live site (state and date).
4. Say in one line: the release it is on · the stop · what waits on Charles, if anything · one next move. A stop that waits on his word names the word ("ship", a pick, a yes). Name no end user's health or personal facts, even when a note holds them.
5. If the app has no PLAN.md, say so and point to §3.

## §2 Is it working
Use when: an app's newest deployment is not ready, or shows runtime errors in the last 7 days.
1. Read the deployment's state and, for a failed build, the last lines of its build log; for a live site, the runtime errors of the last 7 days.
2. Say in one line what is broken, in words he would use ("the Travel App's last update didn't go live"), and since when.
3. Offer to look into it here; on his yes, run `investigate` in this chat. Change nothing on the site.
4. Log a wait whose `clears_when` is "the app's newest deployment is ready and shows no runtime errors since <date>".

## §3 Start an app
Use when: Charles says "Studio: start <idea>", or a tab on his list other than Miscellaneous has no repo or PLAN.md behind it.
1. Look for an existing Project State project, repo or plan page for the idea; say plainly whether it is new or existing.
2. An idea not yet shaped gets `office hours`; one shaped enough to plan gets `Build app: <app>` (App Build writes PLAN.md and owns the stops). Run it in this chat.
3. Log a wait whose `clears_when` is "the app's repo holds a PLAN.md".
4. The Studio Director never creates the project, repo or Operator itself.

## §4 What's left
Use when: an app-build card or in-scope next move is open 30 days or more.
1. Read the card (find it on the short list, open it by key: `references/operator-wake-up.md`, step 2) or next move, and the newest record on its app since it was opened.
2. If newer work already did it, say so and offer to close it (a close is his word).
3. Otherwise say in one line what was wanted · what is left · one next move. Oldest first, five at most.

## Changelog
- 0.1.0 (2026-12-15): first version, with the Studio Director (AB-004).
