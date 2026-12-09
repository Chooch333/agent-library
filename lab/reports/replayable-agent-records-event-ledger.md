---
title: "Replayable Agent Records - Event Ledger for Agents"
type: rd-report
brief: agent-event-ledger
reviewed: 2026-12-09
test_date: 2026-12-09
test_completed: 2026-12-09
status: draft
tools: [agent-event-ledger]
report_url: ""
clips: []
clips_home: "Not kept: the test files (two Python scripts, the rebuilt night as JSONL, three SQLite logs, three result files) stayed in the night session's throwaway workspace; section 03 gives enough to re-run them. None are in this repo."
draft: true
---
# Replayable Agent Records

## Event ledger for agents · ActiveGraph 1.13.0 (pydantic 2.14.4, click 8.5.1) · checked against the stack's own records for the night of 2026-12-07

**Test problem:** Check whether one night run can be rebuilt as a single ordered action list from what the stack already records, and whether a recorded agent run can be forked and replayed with one change without asking the model again.

**Rev history:** 0 · 2026-12-09 · First report, unattended night review

**Report status:** Draft

Evidence key: Tested (we ran it and measured it), Published (from the maker's own documentation), Assumed (our judgment, not yet checked).

## 01 Tech description

A technique from a talk by Christopher Lovejoy and Saul Howard (Anterior): run agents on four foundations. An **append-only ledger** (a log you only ever add to, also called event sourcing) of every action, as the one source of truth; **stored inputs** kept as unchangeable files the log points to; **human and agent equivalency**, so a person can take any step a model can; and **evals** (scored test runs) as a by-product, by replaying a past moment with one change (Published, talk transcript via the brief). ActiveGraph is the open runtime the brief names as the closest working build of the idea: an event-sourced graph where every change is an event, a run can be **forked** (branched at any event into a new run) and **diffed** (compared structure by structure) against its parent, and recorded model answers are served from a **replay cache** keyed by a hash of the whole prompt (Published, maker's README and docs). Agent event sourcing is a 2026 idea with a few public runtimes; ActiveGraph is marked Alpha by its maker, said once here (Published, package metadata).

### How it runs

- **Where:** a Python library and command line with a SQLite file as its store; here, the night session's cloud workspace (Tested). A Postgres store is an optional extra (Published).
- **Subscription cost:** none; Apache-2.0, from PyPI (Published, package metadata read today).
- **Cost to run:** $0 for the tests below; a real run pays for its own model calls (Tested for the $0; Published for model costs).
- **How Claude controls it:** Python calls and the `activegraph` command (inspect, replay, fork, diff, export-trace); no screen, no account (Tested).
- **What it needs:** Python 3.11 or newer and two packages (click, pydantic); model keys only for live model calls (Tested: installed and ran with none).

## 02 Findings

The idea fits the night run, and the stack is about two thirds of the way there without changing anything. From the records it already keeps, the night of 2026-12-07 rebuilt into one ordered list of **95 actions** (42 Project State rows and 53 commits across four repos) in about an hour of runtime, and 9 of the 14 night-run steps that apply that night left a trace. What is missing is exactly what a ledger would add: helper start and end, a step that found nothing to do, the wallet reads, the finish decision, and above all every model answer and every page or file the night read. Nothing in today's tables or repos keeps those, so no past first look can be replayed. Pieces do not share one key: commits carry the session link, Project State rows do not, and the card re-check times were written rounded to the minute, so 12 of them tie. ActiveGraph itself ran its bundled demo offline in 0.86 s (671 events, 103 model calls and 48 tool calls from recorded answers), byte-identical on a second run. But in our fork test, 0 of 34 model calls after the fork point were served from the recorded answers: reloading the pack in the fork added one event, which shifted the "recent events" list inside every later prompt, so every prompt hash changed. A replay that reuses answers needs prompts that do not carry run history verbatim. The rebuilt night also loaded into ActiveGraph as 191 events in 0.04 s and reloaded intact. Verdict: **Shelf**, unchanged; the come-back-when is sharpened to what the test showed is missing.

**95** actions rebuilt in order for one night from today's records (Tested)

**9 of 14** night-run steps leave a trace; no model answers kept anywhere (Tested)

**0 of 34** post-fork model calls reused from the recorded answers in the fork test (Tested)

### Inputs the workflow must supply

- One append-only events table (who, which step, which plan, when, references to stored inputs and outputs), written by the night run and its helpers.
- The model answer and the fetched pages for each first look, stored privately and referenced from the event.

### Harness the Total Harness project needs to build

- A run point: the night run writes one event at each step's start and end, including steps that find nothing to do.
- A shared run key on every record (the session link the commits already carry), and server-side timestamps.
- Prompts built so they do not quote raw run history, if replay is to reuse recorded answers.

## 03 Experiment parameters

We rebuilt one real night from the stack's records, loaded it into ActiveGraph, and ran ActiveGraph's own recorded demo through a replay, a fork with no change and a fork with one changed setting.

**Test input:** the night of 2026-12-07 (run 2026-12-08 06:09 to 07:10 UTC): Project State tables `night_runs`, `notes`, `decisions`, `plan_revisions`, `plans`, `open_threads` (read-only SQL), and commits on agent-library, arch-renders, yt-relay and world-graph (connector reads); ActiveGraph's bundled Diligence demo with its recorded answers (Tested).

**The test:** (1) merge every record stamped inside the night's window into one list ordered by time; mark which night-run steps (`skills/night-run` steps 0b to 7 and Finish) left a trace; (2) write the list as objects and links into an ActiveGraph SQLite log and reload it from disk; (3) run the demo twice and compare output; fork it at the third company's start with the replay cache on, once with the same setting and once with `confidence_threshold_for_review` raised from 0.7 to 0.95; count model calls that reached the provider and cache hits; diff fork against parent; (4) a fork without reloading the pack, to see whether behaviors survive the fork.

**Capabilities tested:** ordered rebuild from separate stores; append-only storage and reload; deterministic replay; fork at an event; replay cache; structural diff; setting change in a fork.

**Not tested:** a live model call or a replay of a real first look (no recorded answers exist, and model keys are not used in an unattended review); the Postgres store; promote (applying a fork back to its parent); a person taking a step in place of the model; the talk's token-gated stored inputs.

**Output:** the rebuilt night as JSONL, three SQLite logs, three result files.

**Settings:** Python 3.13 in a fresh virtual environment; activegraph 1.13.0, pydantic 2.14.4, click 8.5.1 from PyPI; demo with FrozenClock, seed 0.

**Machines:** the night session's cloud workspace (Linux).

**What we measured:** actions rebuilt, steps visible, events written, seconds per run, model calls reaching the provider, cache hits, prompt-hash overlap, diff size, store size.

**Side checks:** the first differing text between a parent prompt and its fork prompt; the maker's forking and replay pages read to confirm the cache is keyed on the full prompt hash.

**Saved test files:** none kept (see `clips_home`).

## 04 Results by test environment

### The stack's own records, one night

95 actions · 7 record kinds · 5 stores · **Verdict: Shelf**

- **Time:** the night spanned 61 minutes; the merge and the ActiveGraph write took 0.04 s, reload 0.006 s, store 172 KB (Tested)
- **Cost:** \$0
- **Quality:** 42 Project State rows (2 night_runs, 16 notes, 4 decisions, 3 plan rows, 2 revisions, 15 card checks) and 53 commits (42 agent-library, 8 arch-renders, 2 yt-relay, 1 world-graph) put the night back in order: start marker, pre-build seat, build, four build forks, revision rounds one and two, after-build seat, leftovers, built row, night fold, first look, report, card re-check. Missing: helper start and end (only the plan's start and finish times), the wake-line step (it found nothing and wrote nothing), the wallet reads (kept only in the first-look marker, which is overwritten each night), the finish decision, the Tech Scout seat as its own record (only a tag on the field note), and every model answer and read. One plan was created by the builder mid-build, visible only by joining plan rows. 12 card checks share the stamp 07:06:00 and 3 share 07:10:00 (Tested).
- **Verdict:** Shelf
- **Verdict note:** A night rebuilds from today's records with gaps; a replay is impossible without stored answers.

### ActiveGraph 1.13.0, recorded demo

671 events · 103 model calls · 48 tool calls · **Verdict: Shelf**

- **Time:** 0.86 s for the parent run; 0.5 to 0.7 s per fork (Tested)
- **Cost:** \$0 (recorded answers, no network) (Tested)
- **Quality:** Two runs gave byte-identical output. Forks with the pack reloaded made 34 fresh model calls each, 0 cache hits, 0 of 34 prompt hashes in common with the parent; the first difference was one line in the prompt's "Recent events" list, shifted by the pack-loaded event. Raising the threshold to 0.95 changed no object (the recorded answers are fixed). A fork without reloading the pack ran no behaviors at all (pack behaviors do not carry into the fork), so its diff showed 30 objects missing rather than a replay (Tested). The maker documents that a changed prompt falls through to the model and that strict replay stops at the first divergence (Published).
- **Verdict:** Shelf
- **Verdict note:** The log, replay and diff work; reusing recorded answers after a fork broke on prompt drift in this test.

### Comparison

| | Stack records (today) | ActiveGraph |
|---|---|---|
| One ordered log | Rebuilt by hand from 5 stores | Native |
| Shared run key | Commits only | Every event |
| Model answers kept | No | Yes |
| Replay with a change, answers reused | Not possible | 0 of 34 in our test |

## 05 Use cases

### Now

- A read-only "what did night N do" view: the merge above as a saved query over Project State plus commit listings (Tested as a script; Assumed as a view).

### Later

- One append-only events table written at every step, with stored model answers for first looks, so a changed night-run skill or expert brief can be tried against last week's nights before it ships (Assumed).
- The same table as the run point that ontology-guardrails and context-as-code wait on (Assumed).

### Cannot

- Make a model's answer repeat without a stored copy (Published, maker's replay page; Tested, no stored answers exist today).
- Undo a side effect (an email, a commit) by replaying (Published via the brief).

## 06 Requirements check

No listed speed run needs it: arch-renders, family-arcade and game-dev make things rather than record agent runs. **Not this tool's job** for each.

## 07 Risks and cover

- **Prompt drift breaks reuse of recorded answers.** One extra event changed every later prompt in the test. Cover: build prompts from fixed fields, not from raw recent history, or replay without re-firing (Tested).
- **ActiveGraph is Alpha and moves fast** (1.0 to 1.13 in the version list). Cover: borrow the pattern into Project State rather than adopt the runtime (Published, PyPI version list; Assumed cover).
- **Storage grows with stored answers and pages.** The demo's log was 1.6 MB for three short runs. Cover: store references and a retention rule (Tested size; Assumed cover).
- **Records written by the agent can be wrong or rounded.** Cover: database-stamped times and a run key on every row (Tested: rounded card-check times).

## 08 If adopted

- **What gets built:** one append-only `events` table in Project State (run key, step, plan, started and ended, references to stored inputs and outputs), written by the night run and its helpers; first-look model answers stored privately and referenced; a saved query that lists one night in order.
- **Dollars:** \$0 (existing Supabase).
- **Your hours:** none (Assumed).
- **Proof of done:** one night read back in order from the table alone, every step present including those that did nothing; one first look re-run from its stored answers with a changed prompt and the difference shown.

------------------------------------------------------------------------

## 09 Sources

- Discovery Brief: Replayable Agent Records - Event Ledger for Agents (agent-event-ledger), 2026-12-09.
- Talk: "Why Your Enterprise Tech Stack Isn't Ready for AI Agents — Christopher Lovejoy & Saul Howard", https://www.youtube.com/watch?v=mav15aW9lLM (via the brief).
- [activegraph](https://pypi.org/project/activegraph/) 1.13.0 (PyPI, installed today); https://docs.activegraph.ai/concepts/forking/ and https://docs.activegraph.ai/concepts/replay/ (read 2026-12-09); arXiv 2605.21997 (via the brief).
- Project State tables named in section 03 (read-only, 2026-12-09); commit listings of agent-library, arch-renders, yt-relay and world-graph (2026-12-09); agent-library `skills/night-run/SKILL.md` 0.13.0.
- Not tested: a live model call, a real first-look replay, Postgres, promote, a person taking a model's step.
