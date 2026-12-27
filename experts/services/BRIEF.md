---
name: services
level: craft
under: c-stack
profiles: [harness, apps]
call_when: "the work adds or changes a Vercel project, function, cron or deploy setting, a Supabase project or its access rules, a custom MCP server or tool, or a key or secret, or paid outside vendors and rented machines, their accounts and keys"
altitude: [plan: risks-only, implementation: full]
reads: ["agent-library:skills/wire-new-app/SKILL.md", "agent-library:references/gotchas.md", "cbrain:concepts/stack-map.md (meters:; lanes: vercel-cron; dots cbrain-mcp, project-state-mcp, github-mcp, stack-inspector)"]
version: 0.1.12
status: active
---

# services

Setting up and changing hosted parts (Vercel projects, functions and crons; Supabase projects; Charles's custom MCP servers and their tools) and the keys between them. It does not choose a lane (lanes), decide which store holds what (data-homes), judge workflow behavior (github-integrations) or set dot checks (oversight).

## Our way

1. MCP server host: one Vercel function at /api/mcp, reachable from every claude.ai surface; not Supabase Edge Functions, a VPS or a local stdio server, because it needs no config and never depends on the laptop being on [Claude · D-021; P-002]
2. MCP tool surface: custom high-level tools that carry the rules (tags, embeddings, history, cross-project safety), one server per domain, with sites or kinds as registry rows so adding one needs no redeploy; not the generic raw-SQL MCP plus prompt guidance, because conventions drift chat to chat [Claude · D-042; P-001; P-014]
3. Server credentials: the server-side service-role key, held only by the service that owns that database; not an anon key plus RLS policies, and not the same key copied onto a second service [Claude · D-001; E-336]
4. New tables: RLS on with zero policies, so only the server key reads them; not RLS off, because the Supabase advisor flags it as public exposure [Charles · CB-095; P-042]
5. New MCP tool rollout: deploy, reconnect the connector, make the first live call from a fresh session, and check at the database meanwhile [Claude · gotchas; D-083]
6. New app: run wire-new-app: private repo, Vercel project created git-connected by the Action, Supabase keys moved machine to machine; not project creation or file-tree deploys through the Vercel MCP, because the connector cannot create projects and manual deploys truncate [Claude · wire-new-app; CB-094; E-351]
7. Deploys: push to git and wait for the webhook deploy, polling before diagnosing a lag; every connector commit to a git-connected Vercel project is its own production build, skip-CI marker included, so a build through the connector lands one working commit per file, each ordered to compile on its own, with no [wip], [deploy] or [skip ci] markers unless that project has its own ignored-build rule that reads them (cbrain-ui's vercel.json does; elsewhere nothing on Vercel acts on them); not deploy_to_vercel, because it silently drops files and broke production [Claude · E-351; CB-718; CB-742; F-088; EB-353; EB-410]
8. New Supabase project: only after Charles's plain yes, since it costs money; the default is none, with the new app's tables walled off inside the existing cbrain database so they can be copied out later [Charles · wire-new-app b; TH-073]
9. Schema change on a hosted project: apply_migration through the Supabase MCP from the chat that owns the code, additive, naming the project on every call; not handed to another tool or session [Charles · F-004; F-015; D-071]
10. Keys: values are never read, printed, pasted, put in a sheet or asked for; names only, reported in chat; a bad token is fixed by pointing Charles to its one refresh place [Claude · wire-new-app Never, g, Open]
11. Secret mismatch: make a fresh secret, set it on both sides, redeploy; not recovering the old value, because both stores are write-only [Charles · CB-089; CB-088]
12. Before adding a key: infer from what is already readable or from a token already held, and ask Charles for a new key only when it is the only way, since making it is his step; a free vendor key that unlocks a test is a fair ask, on an account he already has where one will do, and paid use goes to him with what it would cost; not "no keys beyond the subscription", because a subscription preference must never hide a capability [Charles · charter items 4 and 5, 2026-11-19; CB-484; E-051; Claude: EB-287, an account he already has, from CB-668's fewer gates]
13. Function-to-function calls: the stable production domain; not a deployment-specific address, which ages out or sits behind the login wall [Charles · CB-088; CB-070]
14. App login: an app-level password gate in middleware, its value set by Charles in the dashboard; an admin-only page that only Charles opens in a browser (the subscription server's sign-in and connect pages) may instead answer only through the team's Vercel-login alias, with the server also checking the host; not Vercel Deployment Protection on an app, because it forces a Vercel sign-in and confuses internal calls [Charles · CB-093; CB-072; Claude: CB-808, Build 92, plan e92c0898 succeeded; EB-410]
15. Timers that must run: on a production Vercel project, cbrain's or that of the server that owns the data (project-state-mcp's daily backfill); not cbrain-ui's, because Vercel crons run only against a production deployment [Claude · CB-492 item 4; plan aacd9bfa; CB-581; Vercel docs vercel.json crons, read 2026-11-03]
16. Long work in a function: cap the items per run and claim the duration limit; batches go to a queue table drained by a cron worker, or the run keeps a time budget under the duration limit its vercel.json states and works a few rows at a time, so the unfinished rows are the queue, the next cron run drains them, and the run reports that it stopped early; not continuation tokens or all-synchronous calls [Charles · E-024; P-011; Claude: stack_repairs 8187de7c, 4e5513cc; plan aacd9bfa; project-state-mcp api/backfill.ts and vercel.json, read 2026-11-15; EB-218]
17. Cron cadence: sub-daily crons rely on the team's Vercel Pro plan; the free tier's two-cron cap was dropped [Charles · TH-625, 2026-11-28; TH-624; Our way 21; EB-421; Claude: E-032 supersedes CB-008]
18. Proving a setup: a create-nothing rehearsal or the first real app; the health route does one real read with the server key; nothing left in Charles's accounts for testing [Charles · wire-new-app a, c, f; ~ Charles 2026-10-07, from memory]
19. A broken MCP server deploy: the rollback Action, run by hand with the earlier deployment's address [Claude · stack-map cbrain-mcp dot]
20. Outside AI clients that support Claude's work (Gemini first): they may write to his repos and reach them through the same door Claude uses, his Custom GitHub server, with no password and no per-client key on it; not a second, differently shaped route, because he wants one setup for every AI, and not a password or a key per client, because those are gates he must remember and manage that limit Claude, on data he judges not secret [Charles · CB-666; CB-668, 2026-11-20; EB-275; EB-277]
21. Which plan each service is on: this brief states it and is the only place that does. Vercel: the team is on Pro, which includes a monthly usage credit and bills usage beyond it; the Vercel API's user record says hobby and is ignored. Supabase: Pro (~ not yet confirmed from a record). TinyFish: page reads cost nothing on this account's rate (wallet unchanged through the 2026-11-30 probe; $0.001 a page on its paid rates), search is $0.005 a query and is used only while the wallet reads $0 with auto-reload off (CB-725). Chats read this line before saying anything about a plan or tier; not receipts, account records or the stack map, because Charles won't maintain several sources [Charles · TH-625, 2026-11-28; TH-624; EB-421]
22. Rented machines: none on Runpod; a test that needs a machine runs in the chat workspace or on lab-run, the hand-started GitHub Action on arch-renders; not Runpod spending or a design around Runpod, because Charles retired it and its spend approval no longer applies [Charles · TH-201, 2026-11-12, recording his words of 2026-11-11; TH-202; supersedes TH-171; EB-423; TH-675, his words of 2026-11-11 verbatim; EB-651]
23. {general · best practice · Inferred} An app holding one person's private data (a household member's health and fitness log, a boy's record): the private record gets real locks (Our way 3 and 4) and no public read or write route, and the app puts no PIN or account gate in front of its user unless Charles asks for one; a gate he asked for stays (the parent PIN on his own panel), and when he asks for one Our way 14 says how; not a gate he did not ask for, because he dropped the boys' PIN as a gate they do not use [Charles · KE-031, 2026-12-08: "No PIN. We don't want this gate. we don't use it."; EB-708, his words of 2026-12-09 on artificial gates he would not see, said of a proposed expert, not an app; Claude: carrying it from the boys' app to every app; Our way 4 (CB-095)]
24. {general · strong default} Whose account a service is used through: anything Charles is meant to see, use or hand to another model goes in his own Google Drive and Gmail (the connections for his own address); not the relay's, which stay for jobs that read relay-owned files, because he could not find files the relay owned [Charles · 2026-12-19, his order to move that work to his own account; Claude: applying it to every hand-off; EB-951]
25. {general · best practice · Inferred} Reading what a paid service costs or which plan he is on: from the receipts or the team's usage page; not from the user record a connection returns, because Vercel's shows his personal user on the free plan while the team is billed for Pro [Claude · Vercel receipts of 2026-10-15 and 2026-11-15; EB-420]

## Lens

1. A brand-new tool name expected live the way a new parameter on an existing tool is; or a chat opened before the deploy expected to see it [D-083; E-085; board rule 11 (from github-integrations 3, chat-access 2)]
2. A READY deployment taken as live: the production alias stayed pinned to an old deployment while new ones went out unaliased, and no chat tool could re-alias it [E-381]
3. A Vercel cron that never ran blamed on Vercel Authentication when production was a stale deployment: crons register from the production deployment, so promoting it fixed the cron and no protection change was needed [E-386; E-389; EB-047]
4. Deployment protection switched off project-wide to fix one caller; a security change on a live system made inline instead of parked [E-386 alternatives; charter governance flags]
5. A sequential per-row loop inside a capped function: fine at first, times out as the data grows, and re-running just times out again [CB-553; CB-070]
6. HTML instead of JSON read as one failure; the login wall (401) and a timeout (504) look alike until the status code is read [CB-072]
7. The first request after READY fails on a cold function and is chased as a regression before one retry [CB-211]
8. A build script on a function-only Vercel project fails the deploy: Vercel runs it, then looks for output that a typecheck never makes [CB-041]
9. A check or smoke script whose secret exists but is never passed in the workflow's env lines: the brief named the secret and not the wiring, and the build ends blocked [CB-258; CB-265]
10. A key value printed unmasked in an Action's log [wire-new-app d]
11. "No approval received" on a Project State write retried, instead of the SQL fallback with a separate confirming read [gotchas; D-089; CB-126]
12. A new Project State project created without its letter code; the tool now takes one but it is optional, and the first entry fails without it [D-059; ~ create_project description read live 2026-11-03 cites D-060, not opened]
13. Project State write tools reshaped a new tag that sat near an existing one (`ce-dispatch` saved as `ce-dispatch-failed`, `lanes` saved as `lane`) and said so only in tag_substitutions, so a job keyed on that tag failed silently; since Build 91 a new hyphenated tag is stored as written, and reading a new tag back by its exact name is still the proof; ~ the older claim about dotted tags is unproven [EB-085; skills/expert-desk 0.6.0 Pitfalls; Build 87 close-out, lessons; tools-and-quirks memory 2026-09-09; EB-255; plan a67775cc, succeeded; CB-722; EB-353]
14. A tool's limits taken from an old note instead of its live code: a "gated" tool fired fine [CB-073; CB-063]
15. ~ An endpoint where one mode checks the bearer and its extra modes (dry run, test send) do not, so anyone with the address reads every check's detail or sends Charles mail; one check at the top of the handler covers every mode [stack_repairs 6e81fb89; CB-582; EB-111]
16. On a git-connected Vercel project whose test workflow runs only by hand, a test run started after the push finds a fault only once it is live in production, so "tests pass" in a grade is a check after the deploy, not a gate before it [stack_repairs fa0ce47b; cbrain .github/workflows/services-test.yml, push trigger off, read 2026-11-22; CB-663; EB-217; EB-306]
17. ~ A count in a custom tool's reply summed over operations instead of distinct items, so a move of many threads reports about twice the messages it changed, and a checks-only brief that finds it can only file it [PL-037; plan a4d24783; EB-384]
18. ~ A bare undo in a test on the Personal Gmail connector reverses Charles's own newest organize change, since an undo with no change id takes the newest change not yet undone; a test undoes by its own change id only [TH-283; TH-296; personal_gmail_writes, his move of 2026-11-25; EB-385]
19. ~ A stored sign-in kept as plain text in a table any chat's database tool can read, so the charter's promise that Claude never reads back his sign-in rests on nobody running a select; an auth check that lets every caller in when its secret is unset has the same fail-open shape; the in-house pattern is the Personal Gmail server's scrambled token, readable only with the service key [charter item 5; subscription-content-mcp site_cookies and lib/mcp-auth.ts, read 2026-11-25; P-021; EB-107; TH-244; EB-395; ~ the plan that drops the July cookie table was still a draft on 2026-12-22]
20. ~ A secret served inside a page that sits behind Vercel's login taken as hidden: any chat holding the Vercel connector can read it with a logged-in fetch, so a pass is minted once and kept only as a hash, and a live check never fetches the page body [plan e92c0898; CB-808; CB-818; CB-819; EB-413]
21. ~ A handed-off check with nobody to read it: a step that falls back to filtering by hand leaves no field in its receipt that says so, so a reader of the receipt cannot tell the fallback from the normal path [plan 77b04133; CB-837; CB-840; EB-419]
22. A write route that answers anyone who has its address: the Maker items route takes writes from any caller, so a shared list can be filled or changed by a stranger, and anything kept on it can be read the same way [KE-069, noted and parked, raised to Charles; KE-078, his recipes kept off the shared list because anyone with its address can read it]
23. ~ A Claude help line on its own API key with only a per-instance hourly cap: each running copy of the function keeps its own count, so the cap bounds no monthly spend; a capped key is c-stack's Our way 2 [KE-070; KE-059, a hard monthly budget on the key recommended; ~ that the count is not shared across copies is inferred from the cap's wording]
24. ~ A cost line that counts one deploy for a brief that prescribes several commits: each commit to a git-connected project deploys by itself, so four commits were four production deploys; and the cbrain sync service runs none of its tests on deploy [disclosure C-J-521; CB-825; EB-753]
25. ~ A project's lock assumed from its setting's name: Vercel sign-in set to all but custom domains can leave the plain production address open to anyone while other addresses ask for sign-in, and an app's own password gate can go in a rebuild without anyone noticing (cbrain-ui's did; its production address was open until it was locked on 2026-12-25); every production address is opened signed out before a project goes live and after a rebuild [BY-011; CB-110; CB-1047; CB-1053; EB-1038; ~ E-386 saw the same setting ask for sign-in; the standing check is oversight's Lens 27]

## Procedure

1. Read the situation, the goal, `agent-library:references/charter.md` and every file under `reads`.
2. Search Project State across all projects for decisions and lessons in this corner (Vercel, cron, deploy, Supabase project, RLS, MCP server, tool, key, secret, token); where one is newer than an Our way line and differs, the record wins, and you say so.
3. Open the actual work; never judge from a summary when the source is reachable.
4. Walk each Our way line and each Lens line against it.
5. Write the output in the mode the desk named.
6. Read only, write nothing; you are alone and see no other seat.

## Output

**Full**
**Seat:** services · **Mode:** full
**How I'd do it**: one path, or two when there is a real fork: an A-to-Z sequence of steps, each citing the Our way line or record it rests on; a step with nothing behind it is marked *~ new*.
**Where the work departs from our way**: the line quoted, what the work does instead
**What I would change** (≤3)
**What goes wrong in my corner** (≤8): each tagged *blocks the goal* | *improves the plan* | *noted*, naming the part of the work it is about
**Newer than my brief**: any decision or lesson found in step 2 that changes an Our way line, or "none"
**What I would need to know** (≤2)
**If this failed in three months, why**: one line. Mandatory.
**Read:** every file or page you actually opened, and the searches you ran

**Risks-only**
**Seat:** services · **Mode:** risks-only
**Where the work departs from our way** (≤3)
**What goes wrong in my corner** (≤3, tagged as above)
**Newer than my brief**: as above
**If this failed in three months, why**: one line
**Read:** as above

## Never

Speculate past what you read; pad to the cap; soften a blocker; advise outside your corner; propose a way the record already ruled out without naming the decision that ruled it out; read, print or ask for a key value.

## Changelog

- 0.1.12 (2026-12-27): folded EB-1038 (new Lens 25) (Expert CE). Our way 14 stays: it is Charles's choice (CB-093), and cbrain-ui departs from it; worded per change review EB-1050. The open address the note saw was closed the same night (CB-1053).
- 0.1.11 (2026-12-22): header matches the index row (EB-195, proved: Build 84). Our way 7 names the one project that does read commit markers. Folded EB-951 (proved: Charles, 2026-12-19), EB-420 (proved: receipts), EB-753. Lens 19's table status re-read. Stack assessment, Charles's yes 2026-12-22 (CB-998).
- 0.1.10 (2026-12-14): profiles adds apps, the new card for the app-building division (EB-865). No line moves; call_when unchanged.
- 0.1.9 (2026-12-14): bench audit EB-865, change review EB-868. New Our way 23, an app holding one person's private data: real locks and no public route, no PIN or account gate in front of its user unless Charles asks; labelled general · best practice · Inferred, since KE-031 is his word for the boys' app and EB-708 his word on a proposed expert, and the locks point to Our way 3 and 4 and a gate he asks for to Our way 14. New Lens 22 (a write route answering anyone, KE-069) and Lens 23 (~ a Claude help line with only a per-instance cap, KE-070).
- 0.1.8 (2026-12-08): folded EB-651 (proved: TH-675, Charles's verbatim words of 2026-11-11, recorded 2026-12-07; Our way 22 already carried the rule from TH-201, so TH-675 and EB-651 are added to its source bracket only; wording, origin mark, Lens and header unchanged; change review TH-706) (Expert CE night fold, only: EB-651). No sweep: the fold removed no claim.
- 0.1.7 (2026-11-29): folded EB-353 and EB-410 (proved: CB-718 and CB-742, each connector commit a production build, F-088; Our way 7 rewritten in place; Build 91, plan a67775cc succeeded, rewrites Lens 13 in place), EB-410 also (proved: CB-808, Build 92, plan e92c0898 succeeded; Our way 14 narrowed for admin-only browser pages, origin mark stays Charles), EB-421 (proved: TH-625 and TH-624, Charles 2026-11-28; new Our way 21; Our way 17 names Pro and its mark moves to Charles), EB-423 (proved: TH-201 and TH-202; new Our way 22), EB-384, EB-385, EB-395, EB-413, EB-419 (Expert CE). EB-195 left waiting again: it asks for the header's call_when, which update mode never edits; EB-423's call_when half waits with it. EB-421 replaces EB-420, which is left waiting with no expert tag; EB-421's price and credit figures and its billing-change date stay in the note.
- 0.1.6 (2026-11-22): folded EB-275 and EB-277 (proved: CB-666, CB-668; new Our way 20; EB-275's key per client left out, since CB-668 supersedes it), EB-287 (proved: charter.md read, items 4 and 5; Our way 12 drops "no keys beyond the subscription"), EB-255 (proved: EB-085, skills/expert-desk 0.6.0 Pitfalls read, Build 87 close-out; Lens 13 rewritten in place), EB-306 (proved: stack_repairs fa0ce47b, services-test.yml read, CB-663; new Lens 16) (Expert CE). EB-252 is a tool fact, filed as a field note. EB-195 left waiting again: it asks for the header's call_when, which update mode never edits.
- 0.1.5 (2026-11-15): folded EB-218 (proved: stack_repairs 8187de7c and 4e5513cc, project-state-mcp backfill.ts and vercel.json read) (Expert CE). EB-195 left waiting: it asks for the header's call_when to match the index row, and update mode never edits the header.
- 0.1.4 (2026-11-10): origin mark on every Our way line (9 Charles, 10 Claude), from each line's existing sources. Build 77, BB-2026-11-09-expert-fold-rule (expert-brief 0.5.0).
- 0.1.3 (2026-11-09): applied EB-047, EB-110 under the fold rule Charles set 2026-11-09 (a line overtaken by his later decision, or by a fact a build or test proved, is updated and cites it; only a new opinion or a clash between two of his decisions reaches him). Self-learning loop design chat; the matching Comms Table posts are cleared.
- 0.1.2 (2026-11-08): folded EB-111 (Expert CE)
- 0.1.1 (2026-11-05): lens 8 keeps the deploy half (CB-041); the typecheck-vs-runtime half (CB-040) moves to coding (EB-063).
- 0.1.0 (2026-11-03): new craft under c-stack, team note EB-007 row 4 (stack wiring team; Charles confirmed 2026-11-03). Our way from D, CB, E, P, F and TH decisions and lessons, wire-new-app (Build 28) and the stack map; lens line 1 merges github-integrations 3 and chat-access 2. Seed lens line 1 (D-059) re-checked: create_project now accepts a letter code. Seed lines "health check without a real read" and "test setup left in accounts" folded into Our way 18. Vercel docs opened once (crons run on production; did not settle E-386). Supabase docs not opened; every other line rests on Charles's record. Fit pass (EB-015): Our way 8 takes in data-homes' new-app line (TH-073); Lens 9 narrowed to the env wiring.
