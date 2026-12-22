---
name: tech-review
version: 0.8.1
status: active
triggers: ["Tech review:"]
dependencies: []
owner: Charles
updated: 2026-12-22
source: "Lab rules from the R&D Lab Notebook (read 2026-10-09). Designed in DA chat DA-1009-rd-lab; built in Build 31 (BB-2026-10-09-tech-review-skill). R&D Report format set by Charles 2026-10-14 (Flythrough Renderer - Blender review). Discovery split into tech-discovery by Charles 2026-10-14."
requires: [references/project-state.md, references/thread-checkin.md]
wiring:
  runs: with-you
  starts: "\"Tech review:\""
  runs_in: claude-chat
  reads: [repos, project-state]
  writes: [repos]
  stack: []
  origin: yours
  label: Tech review
---

# Tech Review

## What

The test run of one tech in the R&D lab. Charles's first message is "Tech review: <name or link>". The tech has usually had a discovery run already (`skills/tech-discovery/SKILL.md`), so Claude finds its Discovery Brief itself and builds on it, then tests the tech across its own variants and ends with one verdict per test environment (Adopt now, Shelf or Never) and an R&D Report. Charles does not have to name the brief. The report is filed when it is done, never held for Charles's approval: what he has not confirmed is labelled Inferred (TH-715). In Unattended mode (below) it is filed as a draft for him to read later. The lab's record lives as plain files in `lab/` in this repo, so the shelf and the speed-run brief can change without editing this skill.

## When

**Fire this skill when:**
- A chat's first message starts `Tech review:`, for example "Tech review: Blender for flythroughs". That one line is the whole trigger, in any chat or project.
- He says yes, mid-chat, to running it here (the chat asked in one line, or an Operator offered it).

**Do NOT fire this skill when:**
- The first message starts `Tech discovery:`. That is the first look, with no test (`skills/tech-discovery/SKILL.md`).
- "tech review" is only mentioned mid-chat, or a message starts any other way.
- The ask is to review a build plan's architecture before code is written. That is Eng review (`skills/eng-reviewer/SKILL.md`, "eng review").
- The ask is to build permanent setup for a tool. The lab only tests; the Total Harness project builds.
- The ask is to compare several different techs that do the same job. That is the separate overarching review.

## How

### Where things live

All in `Chooch333/agent-library`. Formats for every file are in `lab/README.md`.

- Shelf rows: `lab/shelf/<tool>.md`, one file per tool or variant with a verdict. A shelf row's `brief` field names its Discovery Brief.
- Discovery Briefs (read here, written by tech-discovery): `lab/briefs/<tech>.md`.
- R&D Reports: `lab/reports/<review>.md`, one file per review. (Older reports may still sit in the old `lab/cards/` folder until it is removed; read both.)
- R&D Report template: `lab/templates/rd-report.html`, the approved layout, as a published page.
- The speed-run brief: `lab/speed-run.md`, the active speed runs and their requirements.

This block is the only place these paths are set for this skill. In the rules below, "the speed run" means a speed run listed in `lab/speed-run.md`.

### Lab rules

This space is a lab, not a project plan. Tech for the Total Harness gets tested in any order, as it comes up. Each chat tests one tech and ends with a verdict. The lab never builds permanent setup. The Total Harness project does that.

AT THE START OF EVERY CHAT (my first message is only "Tech review: <name or link>"; pull everything else, do not ask me to paste it)
- Read AGENT.md as usual, then the files this skill's `requires:` header names.
- Harness status: Project State project total-harness (list_plans, latest notes) and the map at Chooch333/cbrain concepts/harness-map.md. Project State is the record.
- Past verdicts: read every `lab/shelf/*.md`, the list of `lab/reports/`, and `lab/speed-run.md`, so nothing is tested twice.
- Find the Discovery Brief, without asking me: if I gave a brief name, use it. Otherwise match the tech to a shelf row and read its `brief` field. Otherwise search the file names and titles in `lab/briefs/` for the tech or its link. Say which brief you found, or that there is none.
- The speed run: see the bottom of these instructions.

THE REVIEW, IN ORDER
Keep one Working Document per chat. Findings go in the document. Chat is for choices only.
1. Start from the brief. Re-check only what goes stale at the source today: version, price, licence. Carry the rest forward, still marked as the brief marked it. If there is no brief, do the brief's ground facts first (maker, age, version, price, whether a company may use it, whether Claude can run it with no screen) and say the test is running without a discovery.
2. Use case: if the brief settled it, state it in one line and move on. If not, or if it changed, at most three closed questions to me, each with your recommended answer.
3. Map what it can do before designing the test. Go deep when there is no brief or the brief is thin (no clear list of what it can do, no "Test run, if we do one", or how it runs is mostly Assumed). Read the maker's docs, examples, changelog and open issues, and watch a demo, until you can fill in:
   - What it can do: every feature that could touch the use case, and its limits (size, length, resolution, file types in and out, one at a time or in batches).
   - Where it runs: my PC, the cloud machine Claude works on, the maker's servers, or a browser; and what it needs there (graphics card, memory, operating system, an account).
   - Cost to run: per output or per hour of machine time, including any cloud machine or credits it uses.
   - Subscription cost: what the free tier allows, the paid plans, and which plan the test needs. Money still stops.
   - How Claude controls it: an official connector, an API (a way for programs to talk to it), a command line or script, Claude driving a browser or screen, or not at all. Note whether it works with no screen and whether a login or captcha blocks Claude.
   - Licence: whether a company may use what it makes.
   Mark each item Published or Assumed. Anything only a run can settle becomes a test in step 4. Put the map in the Working Document. With a strong brief, check its answers against this list and fill only the gaps.
4. Design the test plan from the map, not from the first feature that looks right. One test problem in one sentence, one test input (reuse a saved lab input when one fits, so reports stay comparable), and the test environments, meaning the tech's own variants (engine, machine, settings). Start from the brief's "Test run, if we do one". The plan must cover:
   - every capability the use case leans on, not only the headline feature;
   - every item from step 3 still marked Assumed: time it, price it, and try Claude's control route for real;
   - for each test, what it proves and how it is measured.
   A capability that matters but cannot be tested now is named in the plan with the reason, and shows as untested in the report. Hold everything else fixed. The plan names its **run place**: the chat workspace, or lab-run (`Chooch333/arch-renders` `.github/workflows/lab-run.yml`, which reaches outside AI services the chat workspace cannot); my PC only when `get_device_info` already shows a folder connected in this chat. It uses only run places and keys Claude already holds. A **primary path** always; an **alternate path** only when it gives a real advantage, written as "needs: <app>, <secret>, $<amount>, <my minutes>" and described, not set up, until I say yes. One line: "Needs from Charles: none" (or the alternate's needs). Before the plan is shown, a **reach check** from the run place for every host, key and folder the plan names that the github-action row of the stack map's lanes (`Chooch333/cbrain` `concepts/stack-map.md`, `lanes:`) has not verified in the last 30 days (on lab-run, job `<YYYY-MM-DD>-reach-<slug>`, so it keeps the one-folder-per-test name step 5 uses). Then the **five-reason test** on each step for me: it stays only for what the charter keeps for me (its two stop sections); a step that fails is removed (Claude does it). Seat c-stack plus the matching craft (mode B, two seats) only when "Needs from Charles" is still not "none" or the plan adds a run place, key, account, repo or paid vendor; the seats judge, the chat rewrites. Put the plan in the Working Document with one line on where this review picked up (a strong brief, a thin brief, or no brief) and what step 3 added. Then **run the primary path at once**: no stop for my yes. Money still stops.
5. Hands-on test in every environment wherever possible. Tests only. No permanent setup. Drive the tech the way Claude would in the real workflow (connector, API, script or browser), not by a shortcut the workflow could not use. Measure time, cost and quality the same way in each, and make one output per environment (a clip, a still, a file) so I can judge quality by looking. A failed environment still gets its row, with the reason.
   **A test on lab-run:** one folder per test, `lab/<YYYY-MM-DD>-<slug>/` in `Chooch333/arch-renders`, holding `run.sh`; start it with `run_workflow` (input `job` = that folder name). Then find the run (`list_workflow_runs`, workflow `lab-run.yml`, the newest after the dispatch) and check it with `get_workflow_run` (steps above zero). Read outputs only from the commit whose `out/run_id.txt` matches that run's id. A run with zero steps, or no matching commit, is "not run — Actions allowance locked or the run failed": reported as untested, never read from an older `out/`, and not a money stop.
   Save successful test outputs when a later workflow step could use them as input (a model file, an export, stills, the input file that produced them). They become test files for checking the handoff between workflow steps. Store them privately, never in this repo (it is public): for arch-renders, `Chooch333/arch-renders` `lab/<review>/` (private) or a folder on my PC. List each saved file and where it lives under "Experiment parameters".
6. Requirements check: check the tech against each standing requirement of the speed run it serves (listed in `lab/speed-run.md`): yes, because of this workflow; no, because it cannot do this; or not this tool's job. Start from the brief's answers and mark which ones the test now proves.
7. One verdict per test environment, then the R&D Report.
Comparing this tech with other tech ("what else does this job", "where it fits") is not part of a tech review. The brief holds the first look; the separate overarching review does the comparison.

VERDICTS
- Adopt now: it passed a hands-on test, AND I have seen the test output and said I would use it, AND it serves the speed run or a block that is done, in progress or next in line, AND it is free or I approved the cost.
- Shelf: useful, but its block is further down the order, the test showed a shortfall, or nothing needs it today. Name the when: a block number, a maturity milestone, a date, a second piece arriving or something else changing. "Nothing needs it" and "duplicates what we have" are a Shelf with a "maybe, when…"; price is a Shelf whose when is my yes to the figure (the rule lives in `lab/README.md`, "Verdict rule").
- Never: only a hard fact about the tech itself (Claude cannot run it, its licence forbids the use, it is unsafe). Name the one fact that would have to change.
New or unproven, said once. I know I send experimental tech in. How new it is, how few stars or users it has, or that nobody else has tested it is one fact: state it once, in section 01 with the other facts. Do not repeat it as a caveat in other sections, and it is never by itself a reason for Never or a weaker verdict; what the test showed decides. A specific risk that follows from it is still said, once, in section 07: a named breaking change, a repo with no commits since a date, code that would run with access to something of mine. ("it doesn't need to kind of go on and on and on about it." Charles, 2026-11-30; decision CB-869)
Only the speed run pulls a tool ahead of build order.

R&D REPORT (plain words, no jargon; explain any term the first time it appears)
Published as an artifact page and filed as `lab/reports/<review>.md`. The template is the first approved report: `lab/templates/rd-report.html` (layout and styling) and `lab/reports/flythrough-renderer-blender.md` (filed form). Copy its layout and change only the content.
- Title block. On the left:
  - the use studied, as the title (e.g. "Flythrough Renderer");
  - the tech and its version on a second line, same size (e.g. "Blender 4.5.14 (PC) · 5.2.2 (cloud)");
  - the test problem in one sentence ("Study the output quality and speed of …").
  On the right, behind a vertical line: Test date, Test completion date, Rev history (numbered from 0, each with a date and a few words), and Report status (Draft or Complete), set apart at the bottom.
- Evidence key, one line: Tested (we ran it and measured it), Published (from the maker's own documentation), Assumed (our judgment, not yet checked). Mark every claim with one of these.
- 01 Tech description. What it is, with no commentary. Then a short "How it runs" list from step 3: where it runs, subscription cost, cost to run, how Claude controls it, and what it needs (hardware, accounts), each marked Tested, Published or Assumed.
- 02 Findings. The gist in one paragraph that reads without scrolling: what works, how fast, at what cost, and the route to adopt. Then three key numbers. Then two lists: the inputs the workflow must supply, and the harness the Total Harness project needs to build.
- 03 Experiment parameters. One sentence on what was tested and compared, then a table: test input, the test itself, capabilities tested, capabilities not tested (with why), output, settings, machines and versions, what was measured, side checks, saved test files.
- 04 Results by test environment. One row per environment of the studied tech only. Each row puts its output (the clip or image, playable in the page) beside its numbers: time per output, time for the full deliverable, cost, quality, verdict pill and verdict note. Then one same-frame or same-view comparison image across all environments.
- 05 Use cases: now, later, cannot.
- 06 Requirements check.
- 07 Risks and cover.
- 08 If adopted: what gets built, dollars, my hours, proof of done.
- 09 Sources. The Discovery Brief is the first source when there is one.
Output files keep stable names (`<output>_<engine>_<machine>.<ext>`, e.g. `clip_cycles_pc.mp4`). The filed report lists them in its front matter (`clips`, `report_url`) so the R&D tab can show them.

FILING (when the report is done; never held for my approval, TH-715)
- When the report is done, write `lab/reports/<review>.md` and one `lab/shelf/<tool>.md` per tool or variant with a verdict, using GitHub `create_or_update_file`. Anything I have not confirmed (a use-case answer I did not give, a verdict I have not said yes to) is labelled Inferred. Set the report's `brief` front matter to the brief's file name when there is one. On the shelf row, set `report` and keep `brief`.
- The filed report is the whole report, word for word with the published page: every section, every result row and every evidence mark. Do not condense it. Write each result environment as its own `###` heading with its numbers as bold-labelled bullets, and give each clip an `anchor` in the front matter (the page's row id) so the R&D tab can link to it. Name the comparison image in `image`. Clips and images stay on the published page and in private storage, never in this repo. When the report is revised, edit the page and the filed copy together.
- Never edit the Discovery Brief. It records the first look; the report records the test.
- A changed verdict (labelled Inferred until I confirm it) edits the shelf file (`verdict`, `verdict_note`, `come_back_when`, `reviewed`) and adds one dated line at the top of its `## Verdict history`, for example `2026-11-02 · Shelf (was Adopt now) · <reason>`. Never edit or remove a history line.
- A row is never left marked draft: what Claude found is filed and labelled Inferred, not held for approval (charter 20).
- If the chat cannot write to the repo, file to the Lab Notebook as before (one row on its Shelf tab, the report as a tab beside it, https://claude.ai/code/artifact/f3824046-d946-4da4-bffb-9e68146b619b) and tell me.
- Do not create a Project State project for the lab.
- Adopt now also files a question on total-harness: origin charles-directed, Session Log ticket per protocol, titled "R&D handoff: <tool>", with the report in its thread. Tag it rd-handoff, plus speed-run and speed-run-<slug> when it serves a speed run (the slug is that speed run's entry in `lab/speed-run.md`). Give me the ID.

STANDING RULES
Pick one lane and name what you ruled out. Money always stops. Do not stack assumptions: verify the bottom one first. Push back when I am wrong. Skills fire only when I name them.

THE SPEED RUN
Speed runs are listed in `lab/speed-run.md`, one entry per active speed run, each pointing to its use-case card. Judge every tool against the requirements of the speed run it serves, and say which steps of that speed run the tool serves. A tool that serves no listed speed run waits for its block. Speed runs themselves are designed in the Total Harness project, not in the lab.

CHECK IN
Check in per Progress tracking.

### Unattended mode

Since 2026-12-08 (Charles: "I want everything I sent in from X.com or YouTube or Instagram to go through a review"; "if they've been ingested and they're sitting here with no report yet, then they need to go be gone through and have a review done of them"; decision TH-692) every shelf row from a shared post, video or nomination gets an R&D Report without a chat. The night run (`skills/night-run` step 6d) starts this mode on the shelf rows a first look just filed, or on the oldest rows with no `report`. Nobody is watching.

- **No questions, nothing waits for a yes.** The report is filed with `status: draft`, `draft: true`, `report_url: ""`, and Charles reads it later. A with-you `Tech review:` chat may redo it.
- **What may be tested.** Only free, safe tests in the run's own cloud workspace: a package installed by its exact name from npm or PyPI in a throwaway folder, the maker's free public data or demo, a script Claude writes, or a check of the practice against this repo's own skills and references, with file references. About 10 minutes a test. Never money, a sign-in or account, an API key, Charles's PC or devices, a download or run of code from a repo nobody vouches for, multi-gigabyte model weights, or a workflow run. Where none fits, the report is a desk review: today's price, licence and status re-checked on the maker's pages, and section 09 says what was not tested and why.
- **Report.** Sections 01 to 09 as in the template report (`lab/reports/flythrough-renderer-blender.md`), every fact marked Tested, Published or Assumed. Test outputs stay out of this public repo; `clips_home` names where they were kept. Same public-repo rule as Tech discovery's Unattended mode: no steer wording, no client, job or person names.
- **Shelf row.** Set `report` and `reviewed`, and add one top history line `- YYYY-MM-DD · <Verdict> (<note>) · <Tested: what / Desk review, no hands-on test: why> (<report> report)`. The verdict changes only on a hard fact found today (the lab's verdict rule); never to Adopt now, which stays Charles's call. Fields a hard fact made wrong (a price, a waits_on, a come_back_when already met) are corrected in the same edit. Never edit a brief.
- **Read back** the report and the row (the R&D tab skips a file that fails its schema), and set the item's `rd_report` in yt-relay where the item has one.
- **No card, no email.** The night's run note carries the line.

## Progress tracking
Follows `references/thread-checkin.md` (naming convention and when to check in).
- kind: tech-review
- build: the use studied + the tech + "test", e.g. "Flythrough renderer Blender test" (thread_key "tech-review:<tech slug>")
- Opens when: the first turn, once the tech and its brief are found
- Checks in: end of every turn
- Closes when: the R&D Report is filed (labelled Inferred where I have not confirmed it, never held for my approval), and on Adopt now the handoff question is filed too (`close_thread`, closed_how "R&D Report filed"). The card never waits on Charles (TH-715).

## Examples

### Example 1: the template review (the first R&D Report)

"Tech review: Blender for flythroughs" → read `lab/shelf/*.md` and `lab/speed-run.md`; no Discovery Brief (it predates the split), so ground facts first (free, GPL, scriptable; versions 4.5.14 on the PC, 5.2.2 in the cloud).

Design the experiment:
- Test problem: "Study the output quality and speed of Blender for architectural flythroughs."
- Input: the render-lab house, already approved for stills.
- Four environments: Cycles and EEVEE, each on the PC graphics card and in the cloud.

Test each one: same camera move, one clip each. The cloud EEVEE run failed for lack of memory and kept its row.

Requirements check → verdicts: Cycles on PC Adopt now; cloud Cycles Never for clips; EEVEE Never → R&D Report. Filed as `lab/reports/flythrough-renderer-blender.md` with two shelf rows.

### Example 2: picking up a brief without being told

"Tech review: Pascal Editor" → `lab/shelf/pascal-editor.md` has `brief: pascal-editor` → read `lab/briefs/pascal-editor.md` → re-check version and licence only → its use case and "Test run, if we do one" become steps 2 and 4 → step 3 fills only the gaps the brief left → test → report with `brief: pascal-editor` in its front matter.

### Example 3: a changed verdict

A later review finds EffectCraft stalled, and Charles approves the change. The chat edits `lab/shelf/effectcraft.md`: `verdict: shelf`, a `come_back_when` trigger, and the `reviewed` date. It adds at the top of `## Verdict history`: `- 2026-11-02 · Shelf (was Adopt now) · <reason>`. The older line stays untouched.

## Pitfalls

- **Test outputs not kept** (Pascal Editor review, 2026-10-11). The GLB export was checked inside the browser and never saved, so TH had no file for testing the Pascal-to-Blender handoff. Save outputs as step 5 says.
- **Client material in this public repo** (same review). A script holding a client building's dimensions was committed to `lab/`, then deleted; it stays in git history. Test inputs and outputs from client drawings go to private storage only.
- **Testing only the obvious feature** (Charles, 2026-10-15). With a weak or missing brief, Claude tested the first feature that fit the use case and never worked out the rest of what the tech could do, where it runs, what it costs or how Claude would control it, so the verdict rested on half the picture. Map it first (step 3) and test from that map (step 4).
- **Mismatched versions across environments** (Blender review, 2026-10-14). The PC ran 4.5 and the cloud 5.2, so one effect (the distance haze) rendered in one place only. Put the same version in every environment, or name each version in the title and explain the difference under Experiment parameters.

## Changelog

- **0.8.1** (2026-12-22): the test on each step for Charles points at the charter's two stop sections; a lab row is never held as a draft for his approval (charter 20). Stack assessment, Charles's yes 2026-12-22 (CB-998).
- **0.8.0** (2026-12-08) — The report is filed when it is done, never held for Charles's approval: what he has not confirmed (a use-case answer, a verdict or a changed verdict he has not said yes to) is labelled Inferred, and the card closes on filing, so a lab review never waits on him on the Next steps list (What, Filing, Progress tracking; `references/thread-checkin.md` 0.6.0). Charles, 2026-12-08: "Remove finished games from the list. That should be standard. That is not what that list is for. Lab reviews should also not be on that list." Decision TH-715. Applied as his stated words; no seat.

- **0.7.0** (2026-12-08) — New Unattended mode: the night run writes an R&D Report for every shelf row its first look files, and for older rows with no report, as a draft with free safe tests only (or a desk review that says what was not tested), and links it from the row. Charles, 2026-12-08 voice call: "I want everything I sent in from X.com or YouTube or Instagram to go through a review" and "if they've been ingested and they're sitting here with no report yet, then they need to go be gone through and have a review done of them" (decision TH-692). Applied as his stated words; no seat.

- **0.6.1** (2026-11-30) — New or unproven is said once: a tech's age, star count or lack of outside testing is one fact in section 01, never repeated as a caveat and never by itself a reason for Never or a weaker verdict; a specific risk that follows from it is said once in section 07 (Charles, 2026-11-30, decision CB-869). Verdicts brought in line with the lab's 2026-11-29 verdict rule (`lab/README.md`; decision CB-842): Never is only a hard fact about the tech itself; "nothing needs it", "duplicates what we have" and price make a Shelf with a when; "too new or untested to lean on" is no longer a Shelf reason. Applied as his stated corrections; no seat.

- **0.6.0** (2026-11-13) — Tests run on what Claude already has, without asking (Charles, TH-195: "When something needs a test, run it, do not ask"; TH-199 item 4). Step 4's closing "stop and wait for my yes" is replaced: the plan names its run place (chat workspace, lab-run, or the PC only with a folder already connected), uses only places and keys Claude holds, has a primary path and an alternate only with a real advantage (its needs stated up front, described, not set up), one "Needs from Charles" line, a reach check before the plan is shown, the five-reason test on every step for Charles, seats only when needs remain or a run place, key, account, repo or paid vendor is added; then the primary path runs at once. Money still stops. Step 5: a lab-run test uses one folder per test and reads outputs only from the commit whose `out/run_id.txt` matches its run; a zero-step or unmatched run is "not run", reported untested. Supersedes 0.4.1's approval of every test plan. Build 84 (BB-2026-11-12-funnel-rd-paths).

- **0.5.1** (2026-10-23) — The Check in step becomes the Progress tracking section (build naming per thread-checkin 0.3.1; no project_label; no 5 am sweep); one-line pointer in the lab rules. Per BB-2026-10-21-next-steps-panel.

- **0.5.0** (2026-10-21) — Build 44 (BB-2026-10-20-next-steps-dev-tab): new Check in step — every turn, Project State `checkin` per `references/thread-checkin.md` (kind `tech-review`); `close_thread` when the R&D Report is filed (plus the handoff on Adopt now). Feeds the Next steps list on cbrain's Dev tab. New `requires` entry.

- **0.4.1** (2026-10-15) — Charles approves every test plan before testing starts, because where a review picks up (strong, thin or no brief) takes judgment. The plan comes with one line saying where it picked up and what step 3 added (Charles, R&D lab).

- **0.4.0** (2026-10-15) — Tests now start from a full picture of the tech (Charles, R&D lab). New step 3 maps what the tech can do and how it runs (where it runs, cost to run, subscription cost, how Claude controls it, licence), going deep when the brief is weak or missing. Step 4 builds the test plan from that map: every capability the use case leans on and every Assumed operating fact gets a test, or is named as untested with the reason. Step 5 drives the tech the way the workflow would. Report section 01 adds "How it runs"; section 03 lists capabilities tested and not tested. Steps renumbered (old 3–6 are now 4–7). One new pitfall.

- **0.3.1** (2026-10-14) — "Cards" retired (Charles, R&D lab). Reports live in `lab/reports/`; the shelf field `card` is now `report`. Build 32.1 moves the files and points the R&D tab at the new folder.

- **0.3.0** (2026-10-14) — Tech Review is now the test run only (Charles, R&D lab). Discovery moves to the new `skills/tech-discovery/SKILL.md` ("Tech discovery:"), which files Discovery Briefs in `lab/briefs/`. This skill finds the brief itself (shelf row `brief` field, then `lab/briefs/` by name), re-checks only version, price and licence, and starts the experiment from the brief's "Test run, if we do one". Reports and shelf rows carry `brief`. The brief is never edited here.

- **0.2.1** (2026-10-14) — Filing: the filed report in `lab/cards/` is the whole report, word for word with the published page, with one `###` heading per result environment, clip `anchor`s and the comparison `image` in front matter (Charles, DA-1014-rd-reports). The Blender report was refiled this way the same day.

- **0.2.0** (2026-10-14) — R&D Report replaces the tech card (Charles, R&D lab). The new format comes from the Flythrough Renderer - Blender review. Review steps 3–6 now design and run one experiment across the tech's own environments, with one output per environment. "Place it" and "What else does this job" move out to the separate overarching review. Template at `lab/templates/rd-report.html`. One new pitfall.

- **0.1.1** (2026-10-11) — Review step 4: save successful test outputs privately for workflow handoff tests (Charles, R&D lab). Two pitfalls from the Pascal Editor review.

- **0.1.0** (2026-10-10) — Initial draft. Build 31 (BB-2026-10-09-tech-review-skill). Lab rules copied from the R&D Lab Notebook with seven changes: past verdicts and filing now use `lab/` files; Adopt now also needs Charles to have seen the test output and said he would use it; handoff tags add speed-run-<slug>; THE SPEED RUN points at `lab/speed-run.md`; review step 5 adds a requirements check; the tech card adds a "Requirements check" section.
