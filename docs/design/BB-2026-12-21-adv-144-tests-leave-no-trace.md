# BB-2026-12-21-adv-144-tests-leave-no-trace

**Plan id:** 71d2d144-3691-4577-ab2a-e777471c7577 (Project State, project cbrain)
**Build:** unnumbered (Stack Advisor)
**Seated:** revision 1, report CB-990, seats oversight
**What you'll do:** Nothing — click Declined on the Stack screen to stop it
**Target repo:** Chooch333/agent-library
**Stack Flow:** no change (a skill text edit adds or moves no running part)

## Asked for
Stack Advisor idea ADV-144, "Keep night-build tests off your live screens and records". Two builds tested on live state: one blanked a live sign-in value that later caused a false hold on Charles (lesson CB-968); one ran a planted-fault test on kids-ed main, turning the live dot red and leaving test commits (stack fix log 9288da54). Checked live 2026-12-21: orchestrate-build v1.12.1 and night-run v0.14.1 say nothing about where a test may write or cleaning up test writes. Trimmed to three text edits; no new check, job, dot or Stack Repairer change. The oversight expert sharpened the wording (report CB-990).

## Changes (all in Chooch333/agent-library)
1. `skills/orchestrate-build/SKILL.md`, Standing rules — add this bullet:
   "**Tests leave no trace on live state.** A test runs on a copy, a branch or a preview; a new or changed check is proven in the checker's dry mode. When something can only be proven live, every value the test writes carries the build's name as a test marker; before the build calls itself done, a row it added is deleted and a value it changed is put back exactly as it was, never blanked. A test commit on a live branch never carries a check's cleared-by text."
2. `skills/orchestrate-build/SKILL.md`, step 7(a) handoff block — add after the "every value, version or default…" bullet:
   "**Every write a test made to live state** (a row, a value, a commit, a dot it turned red): what, where, and how it was undone (deleted, or put back to its old value), read back."
3. `skills/night-run/SKILL.md`, step 4 builder prompt — after "…every value, version or default you set that the brief didn't name (a value nobody chose is not a decision)" add:
   "; then every write a test made to live state and how you undid it (tests run on a copy, a branch or a preview; a live test value carries the build's name and is deleted or put back, never blanked)"
4. Bump each skill's patch version and add one changelog line citing ADV-144 and CB-968.

## Out
No change to the Stack Repairer, checker, Stack Inspector or any dot. No change to c-stack's brief (EB-957 waits for its own fold).

## Acceptance checks
1. Both files read back on main with the three texts present verbatim.
2. Versions bumped and changelog lines present in both skills.
3. The night-run step 4 prompt still lists every handoff field it listed before (nothing dropped).

## Last step
Mark the LEDGER row ADV-144 `addressed` ("done for you — built YYYY-MM-DD, BB-2026-12-21-adv-144-tests-leave-no-trace").
