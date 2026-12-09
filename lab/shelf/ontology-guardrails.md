---
tool: Ontology guardrails for agents
does: "Technique, not a product: agreed words, link rules and a knowledge graph around an agent's loop, with Pydantic, SHACL and SPARQL checks run between steps (before and after each tool call) so a bad write is caught before it lands"
verdict: shelf
verdict_note: "method proven on the shelf rows; not yet wired where records are written"
come_back_when: "the check is wired into one place where agent records are written (the lab's filing step or cbrain sync) and a month shows what it refused"
blocks: [6, 15, 17]
brief: ontology-guardrails-agents
report: checked-agent-records-ontology-guardrails
reviewed: 2026-12-08
draft: false
gives: [shape checks for agent-written records, a checked word list, link rules with domain and range, provenance links]
needs_beside: [an agreed word list per record kind, a script run where records are written]
waits_on: [a run point in the lab's filing step or cbrain sync]
stack_parts: [cbrain-pages, cbrain-index, world-graph, auditor, rd-lab, project-state, archivist, email-watcher, night-builds, checker, s07, s11, b06, b15, b17]
reusable_idea: "Agree the words first, then let a cheap script, not the model, refuse any record that breaks the shape before it is written"
could_unlock: "Afterward you could let the night's unattended writes land with no morning proofreading: one cheap script refuses any record with an unknown word, a wrong kind of link target or a missing source before it is written, joining ontology-guardrails with email-watcher and archivist (filings into cbrain-pages), overnight-runner (first-look rows into rd-lab) and project-state (plan writes, where context-as-code's rules would ride along), with inspector reading the refusals weekly; first it needs a run point in one write path and domain and range for cbrain's link words. Inferred."
inferred: [verdict, verdict_note, come_back_when, blocks, gives, needs_beside, waits_on, stack_parts, reusable_idea, could_unlock]
---
## Verdict history
- 2026-12-08 · Shelf (method proven; not yet wired in) · Tested: Pydantic, a word list and SHACL rules run over all 67 shelf rows in 0.17 s, 6 of 6 planted errors caught, 2 real off-format lines found (checked-agent-records-ontology-guardrails report)
- 2026-12-08 · Shelf · Discovery, unattended (ontology-guardrails-agents)
