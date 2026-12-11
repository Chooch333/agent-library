---
title: "Fixing the System That Builds - Agent Enablement"
type: rd-report
brief: agent-enablement
reviewed: 2026-12-11
test_date: 2026-12-11
test_completed: 2026-12-11
status: draft
tools: [agent-enablement]
report_url: ""
clips: []
clips_home: "None kept: the only output is the 22-row tally, written out in section 04 of this report"
draft: true
---
# Fixing the System That Builds

## Agent enablement (fix the system, not the code) · talk of 2026, checked against the harness's own records as of 2026-12-11

**Test problem:** Measure whether the harness fixes the system or the code: of the corrections and standing rules recorded in the last 30 days, how many landed as a change to a shared skill, reference or expert file.

**Rev history:** 0 · 2026-12-11 · First report, unattended night review

**Report status:** Draft

Evidence key: Tested (we ran it and measured it), Published (from the maker's own documentation), Assumed (our judgment, not yet checked).

## 01 Tech description

A practice, not a product. In a 15-minute conference talk, the speaker (at Tessl, known for starting DevOpsDays) argues that tuning one agent is becoming table stakes and the gain now comes from organising people and shared parts around agents, a function he calls Agent Enablement, at four levels: agent, team, platform, organisation. Its practices: fix the system (context, harness, loops) rather than the code an agent wrote; put the skeptics on the harness; plan by routing well-defined work to agents and run retros on the system; move through prompting, context, harness and loops; count human touches per change and how widely one fix is shared; run a shared, owned, tested registry of skills; choose per feature how much autonomy to allow; and treat captured knowledge as the lasting edge (Published, talk transcript and slide notes via the brief). The framing is new this year and, by the speaker's own account, unfinished; said once here.

### How it runs

- **Where:** in how the harness records corrections and where it writes the fix: Project State decisions and the shared skill, reference and expert files in agent-library (Tested, records read).
- **Subscription cost:** none for the practice. The speaker's company product, Tessl, is Free ($0, 1,000 credits a month), Team ($100 a month), Enterprise (custom), and is not needed here (Published, Tessl pricing page as read by the brief on 2026-12-11; not re-read).
- **Cost to run:** $0 (Tested: read-only queries).
- **How Claude controls it:** Project State read tools for the corrections, GitHub code search for where each one landed (Tested).
- **What it needs:** correction decisions that are told apart from ordinary build choices, and fixes that cite the decision they carry out (Tested: both partly true today).

## 02 Findings

The harness mostly fixes the system. Of 22 correction-shaped decisions on total-harness in the last 30 days (83 decisions in all), 16 are cited by a shared skill, reference, expert or operator file, so the correction became a rule every later chat and night run reads. Standing rules set by the owner in a chat fare best (14 of 15 landed). Corrections caught after the fact fare worst: of the 7 decisions whose source names a correction, the step-in scorer's backstop or a "Held" rule, only 2 are cited anywhere. Three of those 7 (TH-674, TH-676, both 2026-12-07) restate a rule already in `skills/tech-review` since 2026-11-13 (TH-195: "When something needs a test, run it, do not ask"), which is the talk's warning case: the system was fixed, the same mistake needed a human touch again, and nothing ties the new correction back to the rule that should have prevented it. Verdict: **Shelf**, unchanged (Inferred); the practice is free and mostly followed, and the missing pieces are a "landed as which change" field on correction decisions and a repeat-correction check, both harness work.

**16 of 22** correction-shaped decisions cited by a shared file (Tested)

**2 of 7** explicit corrections cited by a shared file (Tested)

**7** explicit correction records in 30 days, against 83 decisions in all (Tested)

### Inputs the workflow must supply

- Corrections recorded as decisions with their source naming them (done today for step-in scorer and owner-correction records).
- The rule or file each correction changed, named on the decision (missing today).

### Harness the Total Harness project needs to build

- A "landed as" field on each correction decision: the skill, reference or expert file and version it changed, or "one-off".
- A repeat check in the Inspector's weekly walk: a new correction that matches an existing rule is flagged as a rule that did not hold, not filed as a new rule.
- Later, the monthly human-touches-per-build count the brief proposed, read beside builds shipped.

## 03 Experiment parameters

We pulled every decision added on total-harness in 30 days, picked the ones that are corrections or standing rules, and searched the harness's repos for each decision's ID.

**Test input:** Project State `get_activity`, project total-harness, decisions added 2026-11-11 to 2026-12-11 (83 rows, read-only); GitHub code search `"<ID>" user:Chooch333` for each picked decision (Tested).

**The test:** sort the 83 decisions into build choices (left out) and correction-shaped decisions (22): 7 whose source names a correction, the step-in scorer's backstop or a "Held" rule, and 15 standing rules the owner set in a chat. For each of the 22, a hit in a skill, reference, expert or operator file counts as "landed in the system".

**Capabilities tested:** practice 1 (fix the system) against the harness's records; the repeat-correction case.

**Not tested:** human touches per finished build (the brief's main number), because tying punch items, reopened plans and corrections to individual builds needs more than one night's read and a rule for what counts as a touch; the with-and-without check (no replay exists yet); the team, platform and organisation levels (no counterpart in a one-person harness); Tessl itself (needs an account).

**Output:** the 22-row tally in section 04.

**Settings:** window ends 2026-12-11 06:25 UTC. A fix that changed a skill without citing the decision ID is missed, so "landed" is a floor, not an exact count. GitHub's code search index can lag a few days; decisions from 2026-12-08 were found, so lag does not explain the misses.

**Machines:** the night run's cloud workspace; Project State and GitHub through their connectors.

**What we measured:** share of correction-shaped decisions cited by a shared file; repeats of an existing rule.

**Side checks:** `skills/tech-review` changelog 0.6.0 read for TH-195.

**Saved test files:** none; the tally below is the whole output.

## 04 Results by test environment

### total-harness decisions, last 30 days

83 decisions · 22 correction-shaped · **Verdict: Shelf**

- **Time:** about 5 minutes of reads (Tested)
- **Cost:** \$0
- **Quality:** 16 of 22 landed in a shared file. Explicit corrections: 2 of 7 (TH-675 in `experts/services`, TH-236 in `experts/product-design`); not found: TH-674, TH-676, TH-717, TH-719, TH-268. Standing rules: 14 of 15 (TH-715, TH-711, TH-692, TH-653, TH-645, TH-624, TH-625, TH-295, TH-288, TH-256, TH-250, TH-230, TH-229, TH-198 found in skills such as `night-run`, `tech-review`, `tech-discovery`, `game-maker`, `workflow`, `references/harness-moves.md`, `operators/harness-pathfinder/MANDATE.md` and several expert briefs); not found: TH-691. TH-674 and TH-676 repeat TH-195, already in `skills/tech-review` 0.6.0 (Tested).
- **Verdict:** Shelf
- **Verdict note:** Practice; mostly followed for rules the owner sets, weakly for corrections caught after the fact. Come back when correction decisions name the file they changed and the Inspector flags repeats.

## 05 Use cases

### Now

- Name the changed file on each new correction decision, so "landed" is read, not searched (Assumed).
- Read the five uncited corrections once: land each, or mark it one-off (Tested list; Assumed use).

### Later

- A repeat-correction flag in the Inspector's walk (Assumed).
- Human touches per build, monthly, beside builds shipped (Assumed).
- A with-and-without replay of a changed skill against recorded nights, once the night run keeps one event per step (Assumed; see the agent-event-ledger row).

### Cannot

- The team, platform and organisation levels, with one person and his agents (Assumed).
- Exact metric formulas; the speaker says the measures are still vague (Published).

## 06 Requirements check

arch-renders, game-dev, family-arcade, maker-build, revit-model-states: not this tool's job. It is about how the build machine that serves every speed run improves (Assumed).

## 07 Risks and cover

- **Counting citations rewards citing, not fixing.** Cover: read whether the cited rule held (the repeat flag), not only that it exists (Assumed).
- **Every correction becomes a rule and the skills grow without end.** Cover: a correction becomes a rule only when the same mistake shows twice; a repeat of an existing rule tightens that rule instead of adding one (Tested: two such repeats found).
- **The sort into corrections and build choices is judgment.** Cover: a source field that says "correction" makes it mechanical (Assumed).

## 08 If adopted

- **What gets built:** a "landed as" field on correction decisions, a repeat flag in the Inspector's walk, then the monthly touches count.
- **Dollars:** \$0.
- **Your hours:** none to build; a minute a month to read the count (Assumed).
- **Proof of done:** next month's tally shows every correction with a named file or "one-off", and no repeat goes unflagged.

------------------------------------------------------------------------

## 09 Sources

- Discovery Brief: Fixing the System That Builds - Agent Enablement (agent-enablement), 2026-12-11.
- Talk: "Coding Agents Don't Scale Themselves. Neither Do Your Teams.", https://www.youtube.com/watch?v=zCJtYuqwm7E (transcript, via the brief).
- Slide notes: https://ai.engineer/talks/zCJtYuqwm7E-coding-agents-dont-scale-themselves-neither-do
- Tessl pricing: https://tessl.io/pricing (as read by the brief, 2026-12-11; not re-read).
- Project State, total-harness decisions added 2026-11-11 to 2026-12-11 (read 2026-12-11).
- GitHub code search across the harness's repos for the 22 decision IDs (read 2026-12-11).
- agent-library `skills/tech-review/SKILL.md` changelog 0.6.0 (TH-195).
- Not tested hands-on beyond the records: touches per build, replay, Tessl (reasons in section 03).
