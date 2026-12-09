---
title: "Replayable Agent Records - Event Ledger for Agents"
type: discovery-brief
discovered: 2026-12-09
tools: [agent-event-ledger]
brief_url: ""
draft: false
mode: unattended
---

# Replayable Agent Records - Event Ledger for Agents

Discovery Brief · 2026-12-09 · unattended first look

Judged for the harness's own unattended agents (night builds, the first look, the email watcher, the world-graph reader): whether keeping every agent action as one append-only record, with the data it used kept apart, would make their runs auditable, replayable and testable. Read from the talk's transcript (AI Engineer channel, about 20 minutes); speakers are quoted briefly and by name.

Evidence marks: **Published** = from the talk's transcript or the maker's own pages, checked today. **Assumed** = our judgment. **Inferred** = Claude's own answer to a use-case question, given unattended. Nothing here is Tested.

## What it is

A technique, not a product: four architecture "primitives" for running AI agents where every step must be accounted for. Christopher Lovejoy (forward deployed engineer) and Saul Howard (VP of engineering at Anterior, which sells agent software to US health insurers) argue that bolting compliance onto a working proof of concept "ends up with something very brittle"; the constraints have to be the foundation. *Published.*

1. **Immutable ledger of actions.** An append-only, timestamped log of every event in the system (also called event sourcing): one source of truth across all agents running in parallel. Every other view of the data is a computed projection of the log, so an audit trail "falls out" of the storage choice, and the state at any past moment can be rebuilt. Trade-off: writes are easy, reads need replay (helped by caching and snapshots). *Published.*
2. **Object storage beside the orchestration.** The data an agent uses is kept as immutable, schema-described blobs; the events only hold references to them. Developers can retrace what an agent did and see the shape of the data without seeing the data itself. Agents fetch a blob with a token at the moment of use ("zero trust": nothing is trusted by default), which also limits what a prompt-injected agent can reach. *Published.*
3. **Human–agent equivalency.** "Agent" covers both a model and a person: any action a model can take, a person can take through the same interface, so a run can hand a step to a human at any point and nothing downstream cares who did it. Shared context is rendered as a prompt for a model or as a screen for a person. *Published.*
4. **Evals as a by-product.** With the three above, evaluations (scored test runs) come for free: replay a past moment with one change (prompt, model, code) and see its exact effect; have a person and the model do the same step and score the difference; and run evals on live data inside the customer's environment without the data leaving it. *Published.*

## Verdict by tool

| Tool | Verdict | Come back when |
|---|---|---|
| Event ledger for agents (technique) | Shelf | test run: rebuild one night run's actions as an append-only event list from the records the stack already keeps, and replay one recorded first look with a changed prompt |

Not Never: a design pattern with free open tools, nothing Claude cannot run, nothing unsafe. *Published / Assumed.*

## Where it fits

**Harness:** s03 (you react: a step handed to a person is the same kind of step), s07 (check: replayed evals instead of self-grading), s10 (iterate alone: a recorded run can be resumed or forked), s11 (deliver and record: "lessons vanish with the session"); blocks b04 (stop inbox), b06 (planner, builder, checker), b15 (health check), b17 (rubric per domain). *Assumed.*

**Stack parts, by id:** project-state (already holds plan revisions, decisions and `night_runs` rows), night-builds and overnight-runner (the handoff block already records commits and blob SHAs), checker, auditor, world-graph, email-watcher, video-reader, rd-lab. *Assumed.*

## What we could use it for

**Now** (Inferred):
- Treat the night run's existing records (plan revisions, decisions, `night_runs`, commits) as one ordered action list per night, so "what did the runner do and why" is one read, not a search across four places.
- Keep a first look's fetched pages and model answers with the brief, so the brief can be re-checked later against exactly what it read.

**Later** (Inferred, Tech Scout): replay a changed night-run skill or expert brief over last week's recorded nights before it ships, reading recorded model answers instead of asking again, to see which picks, seats and first-look verdicts it would have changed (overnight-runner, night-builds, project-state, rd-lab, checker, inspector; s07, s10, b06, b17), once one night's actions can be rebuilt in order from the records alone; the same event table is the run point ontology-guardrails and context-as-code wait on, so their cross-record checks could run over the log and show the night a rule first broke. And a stop that waits on Charles could be one more step in the same record (b04), picked up by a person or an agent alike.

**Cannot:**
- Make model calls repeatable: replay works only if the model's answers were recorded; re-asking the model gives a different answer. *Published* (Nagare, ActiveGraph) / *Assumed.*
- Make a wrong action right: the ledger makes it traceable, not impossible. *Published* (ActiveGraph write-up).

## What we checked

| Fact | Finding | Mark |
|---|---|---|
| Speakers | Christopher Lovejoy (forward deployed engineer, earlier at Anterior) and Saul Howard (VP of engineering, Anterior, New York) | Published |
| Talk | "Why Your Enterprise Tech Stack Isn't Ready for AI Agents", AI Engineer channel; on the channel by 2026-08-27 | Published |
| Maker's own use | Anterior's product page describes an "immutable decision ledger" of every action "from record access through final outcome", and escalation "to a qualified human with a sourced evidence packet" | Published |
| Licence and price | A pattern: no licence. Open implementations exist (ActiveGraph, Apache-2.0, Python; Nagare, .NET) | Published |
| Runs with no screen | Yes: a database table or library | Assumed |
| Newness | Event sourcing is decades old in finance; its use as an agent's system of record is a 2026 idea with a few public runtimes | Published |
| Reading | Transcript, maker's site, 6 other pages (2 blocked); built-in web search used | — |
| Tech Scout | Seated by the night session (full mode); filled `could_unlock` and the Later line, Inferred | — |

## What else does this job

- **What Claude does today:** git is already an immutable ledger for every build (the night run checks each commit and blob SHA); Project State keeps plan revisions, decisions and `night_runs` rows; world-graph keeps each fact with its source. They are separate stores, not one ordered log, and model answers are not kept. *Published* (our files) / *Assumed.*
- **Tracing** (OpenTelemetry-style spans): answers "where did the time go" in a live run, not "what would last week's runs do under today's rule". *Published* (Nagare).
- **Durable workflow engines** (Temporal and the like): keep one run alive across crashes and human pauses; not a cross-run record. *Published* (Nagare).

## What others are building with it

1. **ActiveGraph** (Yohei Nakajima, BabyAGI author, arXiv 2605.21997, May 2026): an agent runtime where the append-only log is the source of truth and the working graph is a projection; recorded model and tool answers make replay exact, and a run can be forked at any event and the result diffed. A diligence demo shows 671 events, 103 model calls and 48 tool calls replayed offline; working code, Apache-2.0. Independent write-up: Vincent Tran, dev.to, 2026-07-06. https://arxiv.org/abs/2605.21997 *Published.*
2. **Nagare** (Ceracare, .NET event-sourcing framework): a guide for modelling each agent run as an event stream with plain-English "explainers" per event, replay to any step, and a search for the first event that breaks a new rule (re-grading old runs when an eval rubric changes). Code shown as a sketch, not a running case. https://ceracare.github.io/nagare/guide/ai-agents.html *Published.*

## Requirements check

No listed speed run needs it: arch-renders, family-arcade and game-dev are about making things, not recording agent runs. **Not this tool's job** for each. Serving none is a Shelf with a "maybe, when". *Assumed.*

## Risks and cover

- **Heavier reads and schema upkeep:** every view is a replay, and event shapes need migrating as they change ("a well-done CRUD is much better than a poorly done event sourcing", quoted by Nagare). Cover: start with one append-only table for one runner, views as plain queries. *Published / Assumed.*
- **Storage grows with every recorded model answer and fetched page.** Cover: keep references to stored files in the event, as the talk does, and a retention rule. *Assumed.*
- **Replay with side effects:** an email sent or a commit pushed during the first run is not undone by a replay. Cover: replays read recorded results and never call write tools. *Published* (ActiveGraph write-up) / *Assumed.*

## If adopted

- **What gets built:** one append-only events table in Project State (who, what step, which plan, references to stored inputs and outputs), written by the night run and its helpers; a view per question (what did night N do; what did this brief read); recorded model answers for first looks.
- **Dollars:** $0 (existing Supabase).
- **Your hours:** none.
- **Proof of done:** one night's every action read back in order from the table alone; one first look replayed from its recorded inputs with a changed prompt, and the difference shown.

All *Assumed.*

## Test run, if we do one

- **Test problem:** can one night run be rebuilt as a single ordered action list from what the stack already records, and can one recorded first look be replayed with a changed prompt?
- **Input:** one recent night's `night_runs` rows, plan revisions, decisions and commits; one filed first look with its fetched pages.
- **Variants:** list rebuilt from today's records only; the same with model answers recorded; ActiveGraph's replay and fork on the same first look.
- **Questions only a test can settle:** how much of a night is missing from today's records; how large recorded answers get; whether a replayed first look with one prompt change shows a clear, readable difference.
- **Run place:** the chat workspace.

## Sources

- Talk transcript: "Why Your Enterprise Tech Stack Isn't Ready for AI Agents — Christopher Lovejoy & Saul Howard", https://www.youtube.com/watch?v=mav15aW9lLM (read 2026-12-09)
- https://www.anterior.com/ (read 2026-12-09)
- https://arxiv.org/abs/2605.21997 · https://dev.to/0xgosu/the-log-is-the-agent-activegraph-and-replayable-ai-systems-37bn
- https://ceracare.github.io/nagare/guide/ai-agents.html
- cbrain `docs/advisor/stack-briefing.md` (generated 2026-12-07); agent-library `lab/README.md`, `lab/speed-run.md`, `skills/night-run/SKILL.md` (read 2026-12-09)
