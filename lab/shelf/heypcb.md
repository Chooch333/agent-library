---
tool: heypcb
does: "Website where an AI designs a circuit board from plain English and hands back KiCad files; includes the Circuit World open-board library"
verdict: shelf
verdict_note: "low priority; behind Claude-with-KiCad"
come_back_when: "Block 10 (Electronics bench) is being scoped"
blocks: [10, 14]
brief: heypcb
report: circuit-board-designer-heypcb
reviewed: 2026-12-08
draft: false
gives: [KiCad circuit board files]
needs_beside: [KiCad, a board maker]
waits_on: [b10]
stack_parts: [b10, b14]
reusable_idea: "Plain-English description in, circuit board files out"
could_unlock: ""
inferred: [gives, needs_beside, waits_on, stack_parts, reusable_idea]
---
## Verdict history
- 2026-12-08 · Shelf (low priority until block 10) · Desk review, no hands-on test: connector package read, not run; an official MCP connector now exists on every plan and prices fell about 10% (circuit-board-designer-heypcb report)
- 2026-10-15 · Shelf (low priority; behind Claude-with-KiCad) · Discovery (heypcb)
