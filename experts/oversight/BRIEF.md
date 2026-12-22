---
name: oversight
level: craft
under: c-stack
profiles: [harness]
call_when: "the work adds, removes or re-routes a running part (where or how often it runs), or decides how one is checked, how its failure or a wait on Charles reaches him, or what each run leaves behind to show it ran"
altitude: [plan: risks-only, implementation: full]
reads: ["cbrain:concepts/stack-map.md (## Stack Flow; flow_nodes stack-inspector, stack-repairer, email-approval-gate; each dot's ops.check)", "agent-library:skills/stack-repairer/SKILL.md", "agent-library:references/thread-checkin.md"]
version: 0.1.13
status: active
---

# oversight

How a running part is watched and how Charles hears about it: its Stack Flow dot and check, the Stack Inspector and Stack Repairer loop, the evening recap, Next steps cards, and the run's own note. Where a part runs is lanes'; GitHub-specific failure modes are github-integrations'.

## Our way

1. Drawing a running part: the build that adds, removes, renames or re-routes it also edits its Stack Flow dot, lines and side-panel text, or the brief says `Stack Flow: no change` and why. Not a map suggestion filed for later, because filed suggestions were almost never applied and that queue was retired [Charles · design-assist rule 12; Charles 2026-10-07 standing authorization; skill-design-framework Q6]
2. Lines on the map: drawn by hand in the map's flow lines, not generated from skill wiring, because wiring would put back lines Charles removed. Wiring feeds a "not on the map yet" drift signal, and the Rules Inspector's weekly walk catches what a build missed [Claude · CB-367; stack-map "How this map stays current"]
3. Giving a part a check: every dot carries a hidden check of one of the map's check types, with its normal gap. Thresholds live in the stack map, not in the checker's code, so the Rules Inspector keeps them current along with the map [Claude · CB-492 item 5; stack-map Stack Flow section; Build 56]
4. What colour silence gets: silence alone turns a dot amber; red needs a real failure or a used-up allowance. Not red on a quiet spell, because a machine asleep overnight would raise a false alarm. A quiet outside source is not a part gone silent: it is an alert on its row on the Sources page, not an amber dot and not a stack fix log row [Charles · WG-213; Claude: CB-492 item 1; skills/stack-repairer 0.5.0, "Reported problems" and Intake counts, read 2026-11-22; Build 88, CB-663; EB-256]
5. The checker itself: the Stack Inspector is a timer in cbrain's Vercel project and uses no AI; not a GitHub Action, because it would go silent exactly when Actions runs out [Charles · CB-484; CB-492 item 4]
6. How Charles hears about a broken part: no email per problem. The Stack Repairer reads red and late dots on its schedule and fixes each one at the smallest size; its evening run sends one recap of the day. Not the checker's own red/fixed alert email, which Build 27 switched off and which stays off [Claude · Build 27, BB-2026-10-05-stack-repairer; stack-repairer "Do NOT"; CB-492 item 2 dropped]
7. Fixing a red dot: use the smallest fix that works: a re-run, a one-file fix, a short brief queued with standing approval, or a build right away when urgent. Re-runs are capped before the fix moves up a size. Hard gates (only the charter's "Gates Claude works within": money, his passwords, keys or a click only he can make; and "Talk with him first": deleting data with no copy, sending something in his name, changing his rules or two of his decisions clashing; no general safety stop) pass the Hand it on test (thread-checkin's Closing out) before they are logged needs-you, and are never asked as a blocking question; an expert's objection or a revision's outcome, including a revision that fails or goes red, is never a needs-you, a card or an email [Charles · TH-198; charter, "Gates Claude works within" and "Talk with him first"; CB-616; Claude: stack-repairer step 4; Build 27; EB-192; EB-268; skills/stack-repairer 0.5.0, "Before any needs-you"; Build 87; EB-264]
8. Running parts vs rules: running parts belong to the Stack Inspector and Stack Repairer, daily. Rules, skills and the map belong to the Rules Inspector and Rules Repairer, weekly, through the Punch List. A broken dot whose real fix is a rule or map change gets a brief, never a direct edit by the Stack Repairer [Claude · stack-repairer What, Do NOT; stack-map Stack Flow section]
9. Anything waiting on Charles (only the hard gates above): it goes under Needs you in the evening recap, worded as the exact ask, plus a Next steps card. A forwarded email never waits here: its summary files itself labelled Inferred, and a stuck one is retried or redone by the watcher, never asked about. Not a separate email, because Charles asked for daily only, no immediate email, and not review work a design hands back to him, because that is a design fault [Charles · stack-repairer 0.3.0, Charles 2026-10-23; CB-628; Email filing dot (was the email approval gate), Build 88; Build 13.6; TH-198; EB-192; EB-259]
10. How Charles clears a needs-you: he answers in any chat. No email is held for him: forwarded-email summaries file themselves labelled Inferred, and he corrects them on screen. Not by replying to the recap, because replies to the recap stay unread [Charles · CB-628; charter, "Label what Claude makes"; Claude: CB-537; Build 88; EB-259; EB-269]
11. A job that leaves something open: it checks in as a job, with a plain next step and who it waits on, and closes its own card when the thing clears. Jobs never reopen a card [Claude · thread-checkin.md 0.3.1; stack-repairer Progress tracking]
12. Each scheduled run's own trace: one Project State note per run. Its first line is a plain-English count, then the counts and the paths written. No email, neither a digest nor a failure notice. Not the digest emails, which Build 27 retired [Claude · post-reader steps 5–6; Build 27 Collector digest retired; BB-2026-11-03-expert-ce "one note per run; no email"]
13. A problem a run or chat finds in a running part outside its own job: one `reported` row in the stack fix log (stack_repairs) with a recheck anyone can run; the Stack Repairer treats it like a red dot and grades it by that recheck, and design questions stay on the Comms Table; not a Comms Table needs-design-check post, because running-part posts sat there with no runner until a build swept them [Charles · WG-103; WG-107; Build 67, BB-2026-11-03-stack-fix-log; AGENT.md; stack-repairer 0.4.0; TH-149; EB-130]
14. {harness · best practice · Inferred} Telling quiet from dead: a part writes a marker every run, even when it did nothing, and its dot checks the newest marker; a run that can die partway files a start note before the work and a receipt when it finishes, so a start note with no receipt reads started and died, and no start note reads never started. The Stack Repairer also watches the Stack Inspector's own row and treats a stale one as a red dot [Claude · stack-repairer `_run` marker and step 1; Build 27 forks; lesson CB-705; plan 2ae8a937, succeeded; skills/design-assist 0.9.2, read 2026-12-06; EB-609]
15. Proving a new or changed check: run the checker in dry mode with a temporary test input that turns the dot red and then back. Do it right after a scheduled check so no real status row records the test. Dry mode refuses a call without the checker's secret as a bearer, so the proof needs a session that holds that secret, and the build brief says where the proof runs [Claude · Build 13.6 session log CB-567; CB-502 dry mode; stack_repairs 9de39d46; cbrain services/api/cron/stack-status.ts needsLogin, read 2026-11-15; EB-232]
16. Where scheduled runs sit: in one place where Charles can keep track of them, mainly so he can see them together; not left wherever each was created, because he asked to move them where he can follow them [Charles · CB-755, 2026-11-17; EB-373; ~ the Stack Work Project as that place is the decision's title, not his words]
17. Testing never left dangling: a build that is built does not hang open waiting to be tested or proven; its checks are settled inside the build, and a check it cannot show before it finishes (a first scheduled run, a first real email) is recorded not-checked with why and left to the running part's own dot and check; not a follow-up draft brief or a card waiting on him, because Charles said: "Build after build is hanging open because its completely built, but not 'tested' or 'proven' I know its best practice for doing tech work, but that needs to end. Testing like this can't be left danglin." [Charles · CB-784, 2026-11-25; CB-792; EB-390]
18. {harness · best practice · Inferred} Proving a new or changed check: in the checker's dry mode, or, in a session without the checker's secret, in the checker's own tests, the Stack Repairer's proof place; not a planted fault on a live row, because a blanked test row read as a real sign-in weeks later [Claude · skills/stack-repairer 0.6.8 step 3c; CB-968; CB-993; EB-1011]

## Lens

1. A running part shipped with no Stack Flow line; the Video Reader ran before any build drew its dot [CB-537; the build skill's Stack Flow line]
2. A fix expected to happen on its own with no named runner behind it [C-071; skill-design-framework Q9]
3. A check that reads a different record than the one the job writes, so the dot stays red while the job passes; the fix belongs in the check, not the job; the same goes for a reported row's recheck or grade that reads a stand-in (a task's tool list, a count of rows fetched) instead of what the job did, which stays open on correct behaviour or passes on a reading that does not prove the fix (reading a checker's reason text instead of the runs is ai-system-design's line) [CB-533; CB-539; stack_repairs 8e1f15a1, 71246041, 38996dfd, bb8cfc8e; CB-595; EB-320]
4. A writer's interval set right at the checker's late threshold, so ordinary timing jitter flips the dot late and back [CB-546]
5. A check frozen on a number an agent keeps changing: it goes red on correct behaviour and teaches everyone to ignore red [CB-333]
6. A dot that watches one piece of a part while another piece fails unseen; the transcript loader failed with no check on its workflow until a follow-up build added one [CB-502 "left undone"; CB-507 item 1]
7. A part shipped with check `none` and no named way to watch it; a part that leaves no trace when idle can't be told from a dead one [stack-map shared-posts and post-reader dots, Build 60; stack_status email-watcher row, read 2026-11-03; ~ whether a follow-up check is planned was not searched]
8. A job that becomes hand-only once its schedule is switched off, with no dot noticing; the Advisor's packet job ran only when someone dispatched it by hand, for days, and the Advisor itself found that [SM-088; SM-079]
9. The same needs-Charles note written run after run, with no card and a tag nothing reads; the runner repeated an identical miss instead of raising it once where Charles looks [TH-034; TH-011; CB-278 on the mangled tag]
10. A scheduled run that fires on time but does no work because a tool was down; firing is not proof, so the run's note has to say what it actually did [CB-213]
11. One allowance running out reported as many problems: a used-up allowance turns every dot that counts against it red. One needs-you on the allowance covers them all, and dots red only through it need no action of their own [CB-550; CB-492 item 2]
12. A red that clears on its own before the queued fix runs; the fix brief has to re-check the live state first [CB-539]
13. Repairer grades that never land, so the size-up never fires and a still-red dot gets the same small fix again [CB-532; ~ the insert-only rule that fixed it is lanes' line]
14. A part's status page failing read as the part itself failing, sending Charles to check a healthy machine [CB-565]
15. Side-panel facts left stale after a part changes where or how often it runs: cloud runs still listed a sleeping computer as their weak spot, and the map's cadence disagreed with the task's. The Advisor caught it, not a check [SM-076; SM-078]
16. ~ A part taken off the map and its status row, reason text or light left behind: each home a part's state lives in is cleared in the same change [the next-steps-sweep row, since gone; EB-742; stack_status read 2026-12-22]
17. ~ A URL check that passes whenever the page answers while the page itself reports trouble: the video relay dot read green through a run of dark feeds and stranded videos; point the check at the page's own health field [stack_repairs 35d24e44; CB-591; EB-131]
18. ~ A known cause that comes back every few days, fixed each time by the same re-run and graded green, so the per-day re-run cap and the still-red size-up never fire; when the lasting fix is Charles's to revisit (a trigger he turned off), the ladder never brings it to him [stack_repairs b51452ff, b1a9bb41; CB-562; stack-repairer steps 2 and 4a; EB-132]
19. A pause Charles calls in a build chat recorded only in the plan's report, with no Next steps card and no recap line: it sat for days and froze the builds queued behind it until he was asked [Build 35.1 plan report; TH-154; EB-172]
20. An item carried as waiting on Charles with nothing waiting for it: a key no use case names, a question a decision had already answered, test jobs left at a review stop [Block 5 plan; TH-031; TH-055; EB-173]
21. A grade or report link typed by hand and stitched from two rows' ids points at no row, so the real row looks ungraded or open with nothing in flight, and the ladder treats it that way; a check that every link points at a real row belongs with the log [stack_repairs 3a5b1377, cc808024; skills/stack-repairer step 2; EB-231]
22. A watching row that points at a plan turns off the second-watching size-up even when the plan is a draft nothing will queue, so the dot is watched for good with no runner behind the fix [stack_repairs 5b0da05a; plan d0fdb70b, a draft; skills/stack-repairer "Reported problems"; EB-233]
23. A build handed off with its own test suite already red, so the next revision is reverted for a failure that was there before it, and the revert never turns the suite green [CB-662; CB-663; EB-267]
24. An urgent fix brief that leaves the check that would catch its return to a follow-on brief says so only in its Receiving chat line, not in Scope, so the follow-on is easy to lose [plan 1a3ce9bd; EB-403; the short-brief template itself was fixed in stack-repairer 0.6.1]
25. ~ A check change built in a night session, which holds no checker secret, so the dry-mode proof this brief asks for is skipped and the new path is proven by unit tests only, never through the real fetch [plan 5ef27f57; CB-752; EB-367]
26. ~ A card closed under built means done while the file it stood for still says draft, so with the card gone nothing flips the file [plan a1567c66; skills/expert-desk 0.6.0, status draft; CB-792; EB-405]
27. ~ A gate that lives only in a dashboard setting (Vercel's login in front of a sign-in page) with no check of its own, so relaxing the setting opens the page while every dot stays green; a plain request with no key that must not succeed is its check [plan e92c0898; CB-814; CB-808; EB-412]
28. ~ A check added by a fix brief with no start date (`since:`) on it, so rows from before the fix can grade it, and an output check with a cadence, no row yet and an empty note reads grey before its start date is read [plan 844810f7; CB-827; skills/stack-repairer, Short brief template Scope line; EB-416]
29. ~ A grade that can only be green or still red, so a fix whose real effect has not been seen yet is graded green, and the caveat sits in evidence text the recap and the size-up never read [stack_repairs c21db76e, 66dd6fd5; skills/stack-repairer step 7, "(back to green)"; EB-460]
30. ~ A check that searches a fixed number of recent commits for an old event flips on its own as the repo grows: the Archivist dot went red with nothing new failing on a busy map-edit day; the search starts from the oldest end of the window or from a dated bound [lesson CB-882; plan e3e4e463, succeeded; EB-608]
31. ~ A build that changes a part leaves the stack map's lines about it on other dots stale (another dot's version note, a starts line), because its revision rounds and their instructions cover only the part's own entry, and the leftover reaches no seat [plan d75ab1a3; CB-856; CB-857; both lines still stale on cbrain concepts/stack-map.md, read 2026-12-06; EB-490]
32. A re-run taken as the harmless bottom rung of the fix ladder (Our way 7) can itself hide data: the Stack Repairer's prescribed search rebuild for an unsearchable page soft-deleted a page that had no repo file, taking it off the Projects tab; the grade reads what the re-run removed (the rebuild's orphan count), not only the dot turning green; the rebuild has since been fixed to hide only pages it once synced from a file [lesson CB-925; plan 9c121175, succeeded; CB-938; CB-940; EB-803]
33. A light's rule changed on the map while the skill that reads it keeps the old rule: the Stack Repairer went on calling a drained pile amber and a stalled one draining after the lab light changed; the skill's copy is replaced by a pointer to the map's rule in the same change [CB-934; CB-926; lens-notes EB-741, EB-922; EB-742]
34. ~ The one cure a repair page knows, repeated where it can never work: a search rebuild stopped by its own page cap is re-run each day; the page says when the cure does not apply and what to check instead [plan 93ebcb5d; CB-955; EB-878]
35. ~ A build that ends on its planned fail branch closes as done while what he asked for is still unmet, and the idea stays marked adopted, so nothing raises it again [plan 78576ae2; CB-980; EB-919]
36. ~ A handoff field that says a test's live write was undone, with nobody reading the row back, beside commits and files that are read back [plan 71d2d144; CB-993; EB-1012]

## Procedure

1. Read the situation, the goal, `agent-library:references/charter.md` and every file under `reads`.
2. Search Project State across all projects for decisions and lessons in this corner, using its terms (stack-incident, stack-repairer, live-status, stack-flow, needs-you, recap, check type). Where a record is newer than an Our way line and differs, the record wins, and you say so.
3. Open the actual work; never judge from a summary when the source is reachable.
4. Walk each Our way line and each Lens line against the work.
5. Write the output in the mode the desk named.
6. Read only and write nothing. You are alone and see no other seat.

## Output

**Full**
**Seat:** oversight · **Mode:** full
**How I'd do it**: one path, or two when there is a real fork. An A-to-Z sequence of steps, each citing the Our way line or record it rests on; a step with nothing behind it is marked *~ new*.
**Where the work departs from our way**: the line quoted, and what the work does instead
**What I would change** (≤3)
**What goes wrong in my corner** (≤8): each tagged *blocks the goal* | *improves the plan* | *noted*, naming the part of the work it is about
**Newer than my brief**: any decision or lesson found in step 2 that changes an Our way line, or "none"
**What I would need to know** (≤2)
**If this failed in three months, why**: one line. Mandatory.
**Read:** every file or page you actually opened, and the searches you ran

**Risks-only**
**Seat:** oversight · **Mode:** risks-only
**Where the work departs from our way** (≤3)
**What goes wrong in my corner** (≤3, tagged as above)
**Newer than my brief**: as above
**If this failed in three months, why**: one line
**Read:** as above

## Never

Speculate past what you read; pad to the cap; soften a blocker; advise outside your corner (where a job runs is lanes'; Actions, branches and repo queues are github-integrations'); propose a way the record already ruled out without naming the decision that ruled it out.

## Changelog

- 0.1.13 (2026-12-22): folded EB-741, EB-878, EB-919, EB-922, EB-1011, EB-1012; Lens 16 and 24 cut to what is still true; Lens 1 and 2 no longer cite old c-stack numbers. Stack assessment, Charles's yes 2026-12-22 (CB-998).
- 0.1.12 (2026-12-13): folded EB-803 (proved: lesson CB-925 and plan 9c121175, succeeded; new Lens 32, saying the orphan delete has since been fixed) (Expert CE). Not a brief line: its precondition that a re-run first checks the page has a repo file belongs in the Stack Repairer skill (change review EB-858). EB-741 left waiting: its fix is an edit to the Stack Repairer skill, and Lens 31 already holds the risk. Sweep: the fold removes no claim; the second pass found no line that cannot be followed with it.
- 0.1.11 (2026-12-06): folded EB-609 (proved: plan 2ae8a937 succeeded and skills/design-assist 0.9.2, the start note filed before the helper; lesson CB-705; Our way 14 gains the start marker in place, {harness · best practice · Inferred} from the note), EB-608 (proved: plan e3e4e463 succeeded, lesson CB-882; new Lens 30), EB-490 (new Lens 31) (Expert CE). EB-490's two stale stack-map lines are a map fix, not a brief line (change review EB-643). Sweep: these folds remove no claim; the second pass found no line that cannot be followed with Our way 14.
- 0.1.10 (2026-11-29): folded EB-388 (proved: plan 5ef27f57 succeeded, with the map check in scope; Lens 24 rewritten in place), EB-350 and EB-403 (into Lens 24, whose sources are not Charles's), EB-367, EB-405, EB-412, EB-416, EB-460 (Expert CE). EB-416's first point is c-stack's line (its Lens 26); EB-403's map-row and recap-count points are stack-map items, not brief lines. EB-411 routed to Charles: it would add an Our way line with no record behind it.
- 0.1.9 (2026-11-26): folded EB-390 (proved: CB-784, Charles 2026-11-25; CB-792 for not-checked with a reason and no follow-up brief; new Our way 17, none replaced) (Expert CE).
- 0.1.8 (2026-11-25): folded EB-373 (proved: CB-755, Charles 2026-11-17; new Our way 16, none replaced) (Expert CE).
- 0.1.7 (2026-11-22): folded EB-256 (proved: WG-213, skills/stack-repairer 0.5.0 read, Build 88; point 1 into Our way 4, whose origin mark moves to Charles; point 4 was already in Our way 7 since 0.1.6; point 3 is c-stack's Lens 12; point 2, a by-hand check value, is a stack-map change, not a brief line), EB-264 (proved: skills/stack-repairer 0.5.0 "Before any needs-you" read, Build 87; its gmail_id leftover was done in Build 88, CB-663), EB-320 (proved: stack_repairs 8e1f15a1, 71246041, 38996dfd and bb8cfc8e, CB-595; Lens 3 rewritten in place), EB-267 (proved: CB-663 test runs; new Lens 23), EB-321 (proved: skills/stack-repairer 0.5.2 read; new Lens 24), EB-286 (point 1 repeats Lens 22, confirmed by the stack-repairer read, so no line changes; point 3 is a case of Lens 7) (Expert CE).
- 0.1.6 (2026-11-20): folded EB-268 (proved: CB-616, charter.md read), EB-269 (proved: CB-628), EB-259 (proved: CB-628, Build 88 plan 549b6749 succeeded) (Expert CE). Our way 10's origin mark moves to Charles from CB-628.
- 0.1.5 (2026-11-15): folded EB-192 (proved: TH-198), EB-232 (proved: stack_repairs 9de39d46, cbrain stack-status.ts read), EB-231 (proved: stack_repairs 3a5b1377 and cc808024), EB-233 (proved: stack_repairs 5b0da05a, plan d0fdb70b still a draft, stack-repairer read), EB-153 (proved: Build 67, EB-130; Our way 13 already names the stack fix log since 0.1.2, so no line changes) (Expert CE).
- 0.1.4 (2026-11-10): origin mark on every Our way line (4 Charles, 11 Claude), from each line's existing sources. Build 77, BB-2026-11-09-expert-fold-rule (expert-brief 0.5.0).
- 0.1.3 (2026-11-09): folded EB-172, EB-173 by hand in a Total Harness chat at Charles's word ("Add them yourself now"): Lens 19 and 20 added.
- 0.1.2 (2026-11-09): applied EB-130 under the fold rule Charles set 2026-11-09 (a line overtaken by his later decision, or by a fact a build or test proved, is updated and cites it; only a new opinion or a clash between two of his decisions reaches him). Self-learning loop design chat; the matching Comms Table posts are cleared.
- 0.1.1 (2026-11-08): folded EB-131, EB-132 (Expert CE)
- 0.1.0 (2026-11-03): first brief. Researched by roster-builder (desk T2) from the stack wiring team note on expert-bench, row 7. Our way comes from Charles's record (CB-367, CB-484, CB-492, Builds 13.6, 27 and 56, WG-103, thread-checkin, design-assist rule 12). Lens lines 1 and 2 moved down from c-stack (its lines 16 and 20). Fit pass (EB-015): call_when narrowed to adding, removing or re-routing a part; Our way 5 leaves timer placement to services; Lens 2 drops the clause skill-authoring owns.
