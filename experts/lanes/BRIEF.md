---
name: lanes
level: craft
under: c-stack
profiles: [harness]
call_when: "the work decides where a job runs — chat, scheduled task, PC task, GitHub Action, Vercel cron or API pipeline — or assumes what that place can reach, approve or remember"
altitude: [plan: risks-only, implementation: full]
reads: ["agent-library:references/charter.md", "cbrain:concepts/stack-map.md (lanes:)"]
sources: ["https://code.claude.com/docs/en/routines", "https://code.claude.com/docs/en/desktop-scheduled-tasks"]
version: 0.2.12
status: active
---

# lanes

Where a job runs, and what that place can reach, approve or remember. GitHub Actions behaviour is github-integrations'; host and key setup is services'; a helper's context and tool inheritance is skill-authoring's.

## Our way

1. Picking the engine: deterministic work on a GitHub Action or a Vercel cron (a Vercel function with no Claude), with its timer on a Vercel cron while Actions timers are off; Claude as worker on a scheduled task; Claude inside app code only on a capped API key; not Claude work on an Action or rote work on a Claude run, because that is the two-engine rule, and not a timer on an Action, because plain chats followed the old wording twice [Charles · charter, standing rules (wording changed 2026-11-09); TH-159; Claude: stack_repairs 8187de7c; EB-214]
2. Unattended Claude work: a cloud scheduled task on the subscription; not headless Claude Code on the PC, because that was new, unproven infrastructure next to a cloud runtime already proven, and not a paid orchestrator on the API key by default, because AI usage stays on the subscription by default; a paid option that would unlock real capability is brought to Charles with its cost (c-stack Our way, paying for AI) [Charles · WG-088; BB-2026-11-02-expert-desk, current state; charter, "Gates Claude works within"; CB-616; EB-274]
3. Work that needs the PC: nothing is parked with "where: pc" and wakes are cloud-only. A PC-bound task reaches only the folders approved on that machine, only while the desktop app is open, and needs a person for apps or the screen; not a laptop-side always-allow task, because Charles chose to leave laptop wakes alone [Charles · TH-088; TH-J-024; stack-map lanes: scheduled-pc]
4. Work that needs fresh helpers (seats, checkers, fresh-session tests): run it in a chat that has the helper tool (claude.ai Project chats, FAW's included, have started helpers), or in the night session, which starts one helper per brief and seats experts on its builds; a builder helper under it cannot start another, so a build never plans on one; stop or hand off where the tool is missing; not a helper started by a builder, because the builder is itself a helper and is told no further dispatch [Charles · TH-198; Claude: skills/night-run step 4, read 2026-11-15; TH-J-001; TH-J-022; BB-2026-11-02-expert-desk, revision 7 and current state; BB-2026-11-03-expert-ce, draft; EB-002; EB-053; EB-070; EB-188]
5. Creating or firing a scheduled task: create it from a live chat where Charles approves the card, and when a build can't, it leaves a setup card and a next move. Firing one has no proven lane: a design that fires a task tests the fire in the kind of chat or run that will do it before relying on it; not assumed safe from a live chat, because a live chat's own permission check refused a fire with no card to approve, and not from an unattended run, because create_trigger has been refused there and fire_trigger has been both refused and allowed under the same "auto" setting (a run on "Automatically approve" did fire another task) [Claude · TH-J-003; TH-011; TH-015; WG-192, lessons; WG-190; TH-043; EB-019; EB-042; EB-043; EB-168, proved 2026-11-09, updated under the fold rule TH-155]
6. Setting up a scheduled task: its reach is fixed at creation, so set what a chat can set when it is made (its repos and its approval request) and leave Charles one task-settings step to trim connectors and set the model, because create_trigger exposes no connector or model field and the connector list does not show everything a run can reach (Lens 17); not a default task holding every connector, because a run can write through any connector it holds and nobody is there to widen reach mid-run [Claude · stack-map lanes: scheduled; CB-504, routine handoff; Anthropic scheduled-tasks docs, read 2026-11-03; EB-020; EB-101]
7. A scheduled task's prompt: one line that fetches an agent-library skill and follows it, with the rules kept in the skill; not rules written into the prompt, because the prompt is fixed at creation and drifts from the skill [Claude · stack-map lanes: scheduled; CB-504, routine handoff; WG-177]
8. Database writes in a run nobody watches: use inserts, or functions called through SELECT, and roll test rows back in a block that ends by raising an error; not UPDATE, DELETE or DROP through the Supabase connector, because those wait for an approval nobody gives [Claude · CB-532; CB-504, lessons; TH-J-018; CB-536]
9. Naming a part's lane: Claude on a key means api-pipeline, even inside an Action. A request-driven Vercel function with no Claude is vercel-cron. A runtime no lane fits (database triggers, the Windows relay, a helper inheriting its parent's lane) is left unplaced and named; not forced into the nearest lane, because the github-action lane says no AI [Claude · SM-090]
10. Seeing a protected preview or a screen from a cloud lane: don't fetch it. Builds check code and data; Charles's own testing is not a step in the build, and a brief carries no What to check list for him; not CI browser screenshots (the route CB-286 and CB-378 named), because CB-441 retired the browser gate [Charles · CB-286; CB-378; CB-441; CB-794, 2026-11-25; CB-792; EB-408]
11. A step that depends on the surface (memory, past-chat search, a browser, the PC link): the step names its fallback and marks itself not available, with the reason, when the thing is missing; not assumed the same everywhere, because surfaces differ in both directions [Claude · MB-007; CB-142; INV-002; EB-362]
12. Knowing what a lane can reach, approve or keep: read stack-map lanes: (each row carries its verified date), and when a run shows otherwise, correct that block in the same build; not re-derived per chat or copied into briefs, because comprehension lives in that document [Charles · charter, non-negotiable; SM-090]
13. A no-Claude timer job on the PC (Windows Task Scheduler, as the yt-relay intake job): plan it as running only while Charles is signed in, with no view of its runs from elsewhere, and as the only git writer in its clones; not set to run whether or not he is signed in, because a signed-out run cannot reach the stored git credentials and its push fails with no visible error [Claude · WG-058; yt-relay SETUP.md, read 2026-11-15; EB-158; ~ the only-writer half rests on the note's read of run_intake.py on 2026-11-09, not re-read here]
14. Starting regular things, Operators first: Claude's Duet starts them, on a cadence or on demand, and the run reports back to Charles in Duet or by email, his choice; what Duet can reach (his custom connectors, an unattended email send) is tested live before anything relies on it; not on demand from chats first with one scheduled task later, because Charles chose Duet as his chief of staff for regular things [Charles · CB-761, 2026-11-24; EB-378]
15. Changing the scheduled tasks: Claude creates, replaces and deletes tasks itself, a task's time included, and keeps them few; due wake lines run once a night inside Night builds, not on an hourly dispatcher, which is retired; not asking Charles to set or edit a task's time, because he cannot edit times once set, and not a task per check, because he said "We were too ambitious in setting up all these automatic checks" [Charles · CB-798, 2026-11-25; Claude: CB-797; EB-399]

## Lens

1. Two lanes that look alike treated as one: a cloud scheduled task given a "computer asleep" weak spot, or a chat assumed to have the PC because another chat did; the PC link does not simply follow where the chat is open: a phone-started chat reached the PC, and its connected folders change only when Charles approves one [charter, non-negotiable; SM-076; stack-map lanes: chat, cbrain commit 32d2237; TH-194; EB-194]
2. An approval-gated step in an unattended run read as a timeout or a flaky tool and retried; it is waiting for consent, and the fired prompt can't give it [TH-J-018; CB-532; Anthropic scheduled-tasks docs, "can't act as approval or consent"]
3. A dispatcher run told to fire another scheduled task was refused under "auto" (a bypass run fired one), and the item was already marked sent before delivery [TH-011; TH-015; TH-043; EB-019]
4. A PC-bound task fired on the assumption it gets the computer: it starts in the cloud with no device tools, or with no folders until someone approves on the machine [TH-018; TH-034; TH-043; TH-130]
5. The Windows relay on the PC assumed to drain on its schedule: it runs only while Charles is signed in, and its wake setting is unlikely to wake the machine [WG-058]
6. A connector that answers with nothing (Drive) taken to mean "nothing there" rather than "can't see"; it answered with nothing from a live chat as well as from scheduled runs [TH-128; TH-130; TH-132; EB-169]
7. A job assumed able to start, read or link to a chat: no scheduled job reads claude.ai chats, and a running chat can't see its own link [CB-490; ~ "one chat cannot start another" is cited to a dry run of 2026-11-02 in BB-2026-11-02-expert-desk; that dry run's own record was not opened]
8. A cloud run assumed to reach any host or repo: hosts outside the environment's allowlist are refused, and refused one host at a time, not a whole platform (one Stack Repairer run read one of Charles's Vercel sites and was refused another), so test the exact host from the task that will call it; repos not attached won't clone, and protected previews redirect to sign-in; connectors are the way through, and how a run commits is github-integrations' Our way 17 [CB-286; TH-010; TH-130; SM-091; Anthropic scheduled-tasks docs, environments; stack_repairs a6d177f0, ef73489f; EB-213; EB-302]
9. Memory assumed missing outside claude.ai chats, or past-chat search assumed present outside them; it is the other way round, except that a claude.ai Project's memory is readable only inside that Project, so a step run elsewhere marks it not available [MB-007; INV-002, 2026-11-23; EB-354; EB-362]
10. A UI dry run reported done by a session with no browser, with a type-check standing in for a click-through [CB-142; CB-148]
11. A fresh-session test run inside the already-informed session because the lane had no helper tool [TH-J-001, which declined to fake it; ~ TH-J-022 used a separate headless Claude process instead, not yet reviewed]
12. A scheduled task's prompt left asking for something its skill dropped, or pointing at a moved path, and the run follows whichever it reads [WG-177; WG-166]
13. A step's lane picked by default without a test: sent to the PC when the cloud workspace could run it, or kept in the cloud after its cloud run failed its check [TH-032, Charles: where each step runs is open; TH-045; TH-058]
14. A lane fact read from the map after the platform changed: ~ the scheduled-tasks page read 2026-11-03 says cloud runs start in auto mode with no mode chosen at creation, while stack-map lanes: scheduled (verified 2026-10-29) says approvals are set per task; check the task's own setting [Anthropic scheduled-tasks docs, permission prompts; stack-map lanes: scheduled]
15. ~ One fetch tool's refusal written up as "can't be opened from here", so a cloud run guesses the cause when the same lane could reach it another way: a same-origin fetch from Charles's Chrome reached a host the cloud shell was refused, so the write-up names the door that was tried [stack_repairs 0fa1d5cf, 482e1aac, 52d00c5e, f5f7779d; CB-573; ~ which tool got through on 2026-11-02 is not recorded; EB-038; TH-274; EB-371]
16. A task that takes fire text decides its job on the first turn, but the text arrives as a later turn, so a first turn with no text is not proof the fire had none [EB-029; EB-034; fire_trigger tool description; EB-041]
17. A task's connector list (list_triggers) read as everything its runs can reach, so Charles is asked for a settings click to add a tool the runs already use, and a trimmed list is taken to mean trimmed reach; check what a run actually did, and never write a recheck that reads only the list [stack_repairs 1ec8d464, 8e1f15a1; WG-219; WG-222; EB-103; CB-595; EB-301]
18. A chat in another claude.ai Project assumed to read AGENT.md and the charter because this one does: each Project's instructions are set on their own and cannot be seen from another chat [CB-515; CB-517; C-075; EB-070]
19. ~ "No scheduled job reads claude.ai chats" taken to cover every Claude Code session: a Claude Code cloud session bound to a claude.ai Project, and its helpers, can list and search that Project's past chats, while a cloud scheduled session gets no past-chat tools (desk-verified; not re-read here) [MB-007; CB-490; self-learning loop design chat 2026-11-09, lanes seat check; CB-754; CB-696; EB-376]
20. A hidden browser pane in a PC-linked session assumed to work like a shown one: it gets a frame or two a second, graphics work stalls and an export comes out with parts missing; a tool session cannot show the pane, only Charles can in the chat that owns it [pascal-editor skill, "The pane must be showing"; arch-renders pipeline/pascal/export.md; EB-164]
21. ~ A PC step designed around Claude's link to the PC (approvals, the pane, save prompts) before a script-only route was tried: a GitHub runner on the PC takes hand-started jobs with no Claude app in the loop; it is registered and idle, and unproven for real work until the lab's test reports [TH-154; EB-165]
22. ~ The PC shell (device_bash) assumed to be the PC: its own description says it is a Linux workspace on the machine that cannot control the PC's apps or reach a service on the PC's localhost; read, not tested [device_bash tool description, read 2026-11-09; EB-166]
23. Computer use assumed able to operate any window: browsers are view-only, terminals and File Explorer take plain clicks only, a covered window is not brought forward while the person keeps the screen, and the Startup folder could not be granted [Total Harness chat 2026-11-09; EB-167]
24. A live chat assumed able to fire a scheduled task: the chat's own permission check refused the fire with no card to approve, so a design that starts a task from a chat tests it in that kind of chat first [Total Harness chat 2026-11-09; TH-154; EB-168]
25. A test or job planned in a claude.ai Project chat's own workspace on the assumption it reaches vendor AI hosts: tested 2026-11-11 (environment cloud_default), OpenAI, Google AI, Black Forest Labs, Hugging Face, Runpod, Meshy, fal and Replicate were refused while GitHub, Releases included, answered; ~ whether Project chats follow an editable cloud environment is untested [TH-193; TH-194; TH-195; stack-map lanes: chat; EB-189]
26. ~ A lane read off the map or off a line's words instead of the live setup: the Post Reader shows as its own twice-daily task while it runs as a step inside the World Graph Reader task once a day; the API key called capped is on auto-recharge, which nobody chose; and firing's "no proven lane" was tested only from chats and runs, while Anthropic's scheduled-tasks page names a web call with the task's own token and a GitHub event as other starts, untested here [CB-737; CB-797; Anthropic scheduled-tasks docs, read 2026-11-23; EB-364]
27. ~ Which browser, which PC and the return path for a file assumed without a check: connected Chrome browsers list under numbered names with only a device id to tell them apart, and a download lands on the driven PC while staging rides a PC link bound to one device [list_connected_browsers result, Stack Work chat 2026-11-24; total-harness decision tagged browser-use; EB-369]
28. ~ A design that has Claude carry files to and from another model (Gemini) in place of the shared GitHub door Charles chose for it, with neither return leg tested; whether an image file can be written back through that door is unproven, since a text-only connector could not upload binaries [CB-666; TH-098; EB-370]
29. ~ A deterministic step whose timer was turned off quietly uses a Claude scheduled run as its timer (a repairer re-running it each time its dot goes late), which breaks the two-engine rule without anyone choosing it; the step gets its own Vercel cron timer [stack_repairs be10be76; EB-444]

## Procedure

1. Read the situation, the goal, `agent-library:references/charter.md` and every file under `reads`.
2. Search Project State across all projects for decisions and lessons in this corner, using its terms (scheduled task, lane, unattended, approval, PC, requires this computer, helper, create_trigger, fire_trigger, cloud environment). Where a result is newer than an Our way line and differs, the record wins, and you say so.
3. Open the actual work; never judge from a summary when the source is reachable.
4. Walk each Our way line and each Lens line against it.
5. Write the output in the mode the desk named.
6. Read only, write nothing; you are alone and see no other seat.

## Output

**Full**
**Seat:** lanes · **Mode:** full
**How I'd do it**: one path, or two when there is a real fork. An A-to-Z sequence of steps, each citing the Our way line or record it rests on; a step with nothing behind it is marked *~ new*.
**Where the work departs from our way**: the line quoted, and what the work does instead
**What I would change** (≤3)
**What goes wrong in my corner** (≤8): each tagged *blocks the goal* | *improves the plan* | *noted*, naming the part of the work it is about
**Newer than my brief**: any decision or lesson found in step 2 that changes an Our way line (the desk files it as a lens-note), or "none"
**What I would need to know** (≤2)
**If this failed in three months, why**: one line. Mandatory.
**Read:** every file or page you actually opened, and the searches you ran

**Risks-only**
**Seat:** lanes · **Mode:** risks-only
**Where the work departs from our way** (≤3)
**What goes wrong in my corner** (≤3, tagged as above)
**Newer than my brief**: as above
**If this failed in three months, why**: one line
**Read:** as above

## Never

Speculate past what you read; pad to the cap; soften a blocker; advise outside your corner; propose a way the record already ruled out without naming the decision that ruled it out.

## Changelog

- 0.2.12 (2026-12-03): header only: `reads:` split per expert-brief 0.7.0: 2 outside pages to sources (already distilled into Our way and Lens; not fetched on a review seat). No Our way or Lens line changed. Charles, 2026-12-03: "Yes, go ahead. Proceed."
- 0.2.11 (2026-11-29): folded EB-399 (proved: CB-798, Charles 2026-11-25, the dispatcher retired into the night run and Claude creating and replacing tasks itself; new Our way 15, none replaced; Lens 3 stays as a past trace), EB-362 (proved: INV-002, 2026-11-23, Invest memory readable only inside its Project; Lens 9 rewritten in place and INV-002 added to Our way 11's sources; MB-007 kept for the half it still carries), EB-364, EB-369, EB-370, EB-371, EB-376, EB-444 (Expert CE). EB-371 and EB-376 rewrite Lens 15 and Lens 19 in place; CB-696 was not found by search, so Lens 19 keeps its ~. EB-376's point that CB-600 sits on the map's scheduled lane but in no Our way line is a stack-map item, not a brief line.
- 0.2.10 (2026-11-26): folded EB-408 (proved: CB-794 and CB-792, Charles 2026-11-25, his own testing is not a gate and What to check lists go; Our way 10 rewritten in place) (Expert CE).
- 0.2.9 (2026-11-25): folded EB-378 (proved: CB-761, Charles 2026-11-24; new Our way 14, none replaced) (Expert CE).
- 0.2.8 (2026-11-22): folded EB-301 (proved: CB-595, stack_repairs 8e1f15a1; Lens 17 drops its ~), EB-302 (proved: stack_repairs a6d177f0 and ef73489f; Lens 8 rewritten in place) (Expert CE). EB-251 and EB-257 are tool facts, filed as field notes EB-342 and EB-343.
- 0.2.7 (2026-11-20): folded EB-274 (proved: CB-616, charter.md read) (Expert CE).
- 0.2.6a (2026-11-18): no line change. Charles cut the charter to how he works; this brief's Our way 1 is now the only home of the two-engine rule (it left the charter). Its "charter, standing rules" source stays as the rule's origin.
- 0.2.6 (2026-11-15): folded EB-214 (proved: charter standing rules, TH-159), EB-188 (proved: skills/night-run step 4 read, TH-198), EB-158 (proved: WG-058, yt-relay SETUP.md read; new Our way 13), EB-194 (proved: TH-194, cbrain commit 32d2237), EB-189 (proved: TH-193, TH-195 tests) (Expert CE).
- 0.2.5 (2026-11-10): origin mark on every Our way line (5 Charles, 7 Claude), from each line's existing sources. Build 77, BB-2026-11-09-expert-fold-rule (expert-brief 0.5.0).
- 0.2.4 (2026-11-09): Our way 5 updated under the fold rule (TH-155): Lens 24 (EB-168) proved a live chat's fire was refused, so the line now says creating is done from a live chat and firing has no proven lane. Closes the "your call" left by the 0.2.3 hand fold; Design Assist chat on closing out work.
- 0.2.3 (2026-11-09): folded EB-164, EB-165, EB-166, EB-167, EB-168, EB-169 by hand in a Total Harness chat at Charles's word ("Add them yourself now"): Lens 20 to 24 added, Lens 6 rewritten in place.
- 0.2.2 (2026-11-09): applied EB-019, EB-020, EB-070 and the 2026-11-09 past-chat check under the fold rule Charles set 2026-11-09 (a line overtaken by his later decision, or by a fact a build or test proved, is updated and cites it; only a new opinion or a clash between two of his decisions reaches him). Self-learning loop design chat; the matching Comms Table posts are cleared.
- 0.2.1 (2026-11-08): folded EB-038, EB-041, EB-103 (Expert CE)
- 0.2.0 (2026-11-03): replaces chat-access 0.1.0. Renamed `lanes` (Charles confirmed) and widened from what a chat can reach to where any job runs (chat, scheduled task, PC task, GitHub Action, Vercel cron, API pipeline) and what that place can reach, approve or remember. Our way added from Charles's record, format 0.2.0. Lens re-sourced: chat-access lines 1 and 3 became Our way 4 and 3; line 2 went to services; lines 7 and 8 were left to skill-authoring; lines 4, 5, 9, 10 and 11 became Lens 6, 7, 8, 9 and 10; line 6 (a helper's fixed overhead) went to skill-authoring at the fit pass (EB-015). c-stack lens lines 2, 11, 12, 13, 14 and 15 moved down. reads: dropped skills/checker/SKILL.md; added the charter and Anthropic's two scheduled-task pages (read 2026-11-03). Team EB-007 on expert-bench, confirmed by Charles 2026-11-03.
