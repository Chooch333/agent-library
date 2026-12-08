---
tool: Files-to-database pipeline (practice; Splink for matching)
does: "Soal Labs' method for turning years of files, mail and transcripts into one Postgres record agents query through MCP: cheapest method first at each of eight stages, every fact tied to its source, merges decided by match-probability bands with a person in the middle, thin typed MCP tools"
verdict: shelf
verdict_note: "Splink found duplicates with no wrong merges on test data; today's exact-key matching is nearly as complete and nothing needs more yet"
come_back_when: "the knowledge pages' exact alias matching starts missing or wrongly merging names faster than the review gate can handle, or a large backlog of files or mail is to be loaded at once; then a Splink pass on the real names in the chat workspace, outputs kept private"
blocks: [4, 15]
brief: files-to-database-pipeline
report: knowledge-record-files-to-database
reviewed: 2026-12-08
draft: false
gives: [a match probability for each pair of name records, an ask-a-person band between merge and keep apart, a rule that every stored fact names its source]
needs_beside: [records with more than a name (domain, city, role), a person to answer the middle band, the existing review gate]
waits_on: [duplicate or wrongly merged names appearing at a rate the gate cannot keep up with]
stack_parts: [cbrain-pages, cbrain-index, cbrain-mcp, email-watcher, archivist, world-graph, s02, s11, b04, b15]
reusable_idea: "Try the cheapest method first and send only the uncertain middle to a person: merge above 0.95, ask between 0.5 and 0.95, keep apart below, and log every merge so it can be undone"
could_unlock: ""
inferred: [verdict, verdict_note, come_back_when, blocks, gives, needs_beside, waits_on, stack_parts, reusable_idea]
---
## Verdict history
- 2026-12-08 · Shelf (no wrong merges on test data; nothing needs more than exact keys yet) · Tested: Splink matching on 268 made-up company records against exact and cleaned-name matching, 0.8 s; plus a read of the knowledge layer's code against the talk's rules (knowledge-record-files-to-database report)
- 2026-12-08 · Shelf · Discovery, unattended (files-to-database-pipeline)
