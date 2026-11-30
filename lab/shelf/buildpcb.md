---
tool: BuildPCB
does: "Paid web studio where an AI designs a circuit board from plain words, plus its firmware and a 3D-printable case; reachable from Claude as a custom connector"
verdict: shelf
verdict_note: "price; no active speed run needs boards yet"
come_back_when: "Charles says yes to $19 a month for the Claude route, once Block 10 (Electronics bench) is being scoped"
blocks: [9, 10, 14]
brief: buildpcb
report: ""
reviewed: 2026-11-30
draft: false
gives: [circuit board factory files, board firmware, 3D-printable case files, parts list]
needs_beside: [a paid Connect plan, a custom connector in Claude, a review before ordering]
waits_on: [b10, Charles's yes to the price]
stack_parts: [chats, s06, s08, b09, b10, b14]
reusable_idea: "One description in, a board plus its program and its case out, driven from a Claude chat through a connector"
could_unlock: ""
inferred: [verdict, come_back_when, gives, needs_beside, waits_on, stack_parts, reusable_idea, blocks]
---
## Verdict history
- 2026-11-30 · Shelf · Discovery, unattended (buildpcb)
