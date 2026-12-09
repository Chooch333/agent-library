---
tool: Event ledger for agents
does: "Technique, not a product: every agent action goes to one append-only event log, the data it used sits in immutable stored files the log points to, a person and a model can take the same step, and replaying the log gives audits and evals for free"
verdict: shelf
verdict_note: "a night rebuilds from today's records with gaps; replay needs stored model answers"
come_back_when: "the night run writes one append-only event per step (start and end, including steps that find nothing, with a shared run key) and keeps each first look's model answers, so a night rebuilds with no gaps and one first look can be replayed from stored answers with a changed prompt"
blocks: [4, 6, 15, 17]
brief: agent-event-ledger
report: replayable-agent-records-event-ledger
reviewed: 2026-12-09
draft: false
gives: [an ordered record of every agent action, replay of a past run, the state at any past moment, scored comparisons of person and model on the same step]
needs_beside: [one append-only events table, stored copies of what each step read, recorded model answers]
waits_on: [a run point in the night run where events are written]
stack_parts: [project-state, night-builds, overnight-runner, checker, auditor, world-graph, email-watcher, video-reader, rd-lab, s03, s07, s10, s11, b04, b06, b15, b17]
reusable_idea: "Make the log the source of truth and every other view a replay of it, so the audit trail and the eval set are by-products, not add-ons"
could_unlock: "Afterward you could try a change to a night-run skill or an expert brief against last week's recorded nights before it ships, and see which picks, seats and first-look verdicts it would have changed, joining an append-only event table with overnight-runner and night-builds (which already write night_runs, plan revisions and commit SHAs), project-state (where the rows live), rd-lab (first looks) and inspector (reads the differences weekly); the same table is the run point ontology-guardrails and context-as-code wait on. First it needs one run point where the night run writes events, and model answers kept with each first look. Inferred."
inferred: [verdict, verdict_note, come_back_when, blocks, gives, needs_beside, waits_on, stack_parts, reusable_idea, could_unlock]
---
## Verdict history
- 2026-12-09 · Shelf (a night rebuilds with gaps; replay needs stored answers) · Tested: one night rebuilt in order from 42 Project State rows and 53 commits, 9 of 14 steps visible, no model answers kept; ActiveGraph 1.13.0 demo replayed byte-identical, 0 of 34 post-fork model calls reused (replayable-agent-records-event-ledger report)
- 2026-12-09 · Shelf · Discovery, unattended (agent-event-ledger)
