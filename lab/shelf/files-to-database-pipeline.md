---
tool: Files-to-database pipeline (practice; Splink for matching)
does: "Soal Labs' method for turning years of files, mail and transcripts into one Postgres record agents query through MCP: cheapest method first at each of eight stages, every fact tied to its source, merges decided by match-probability bands with a person in the middle, thin typed MCP tools"
verdict: shelf
verdict_note: "Splink found duplicates with no wrong merges on test data; today's exact-key matching is nearly as complete and nothing needs more yet"
come_back_when: "test run: Splink on a private copy of world-graph's names, using type, role and shared connections as well as the name, scored against a hand-checked sample and against the auditor's name-only scan; or when a large backlog of files or mail is to be loaded at once"
blocks: [4, 15]
brief: files-to-database-pipeline
report: knowledge-record-files-to-database
reviewed: 2026-12-08
draft: false
gives: [a match probability for each pair of name records, an ask-a-person band between merge and keep apart, a rule that every stored fact names its source]
needs_beside: [records with more than a name (domain, city, role), a hand-checked sample of name pairs, a list of open same-or-not questions that holds nothing up]
waits_on: ["test run"]
stack_parts: [cbrain-pages, cbrain-index, cbrain-mcp, email-watcher, archivist, world-graph, s02, s11, b04, b15]
reusable_idea: "Try the cheapest method first and send only the uncertain middle to a person: merge above 0.95, ask between 0.5 and 0.95, keep apart below, and log every merge so it can be undone"
could_unlock: "Afterward you could ask about one person, company or tool and get what the knowledge pages and the graph both hold as one answer with its sources, instead of two partial ones split by doubled names: files-to-database-pipeline's matching step scores the look-alikes that auditor already flags in world-graph, links each sure match to its page in cbrain-pages through one shared name list that cbrain-mcp reads, and leaves unsure pairs apart and labelled (s02, s11, b15), once a private test on the graph's real names shows no wrong merges and every merge can be undone. Inferred."
inferred: [verdict, verdict_note, come_back_when, blocks, gives, needs_beside, waits_on, stack_parts, reusable_idea, could_unlock]
---
## Verdict history
- 2026-12-08 · Shelf (no wrong merges on test data; nothing needs more than exact keys yet) · Tested: Splink matching on 268 made-up company records against exact and cleaned-name matching, 0.8 s; plus a read of the knowledge layer's code against the talk's rules (knowledge-record-files-to-database report)
- 2026-12-08 · Shelf · Discovery, unattended (files-to-database-pipeline)
