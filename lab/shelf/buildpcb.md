---
tool: BuildPCB
does: "Paid web studio where an AI designs a circuit board from plain words, plus its firmware and a 3D-printable case; reachable from Claude as a custom connector"
verdict: shelf
verdict_note: "price; no active speed run needs boards yet"
come_back_when: "Charles says yes to $19 a month for the Claude route, once Block 10 (Electronics bench) is being scoped and b09 is in place"
blocks: [7, 9, 10, 14]
brief: buildpcb
report: circuit-board-designer-buildpcb
reviewed: 2026-12-08
draft: false
gives: [circuit board factory files, board firmware, 3D-printable case files, parts list]
needs_beside: [a paid Connect plan, a custom connector in Claude, a review before ordering]
waits_on: [b10, b09, "price: $19/month"]
stack_parts: [chats, s06, s08, s09, b07, b09, b10, b14]
reusable_idea: "One description in, a board plus its program and its case out, driven from a Claude chat through a connector"
could_unlock: "Afterward you could go from one sentence in chats to a small gadget's factory board files (b14), its firmware (b10) and a case printed on b09, running s06 to s08 end to end, once b10 is scoped, b09 exists and the paid plan is approved (Inferred)"
inferred: [verdict, come_back_when, gives, needs_beside, waits_on, stack_parts, reusable_idea, blocks, could_unlock]
---
## Verdict history
- 2026-12-08 · Shelf (price; no active speed run needs boards yet) · Desk review, no hands-on test: needs a paid plan and an account; price re-checked, still $19 a month (circuit-board-designer-buildpcb report)
- 2026-11-30 · Shelf · Discovery, unattended (buildpcb)
