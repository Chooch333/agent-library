---
tool: LumenPnP
does: "Open-source desktop pick-and-place robot by Opulo that sets tiny electronic parts (down to 0402) onto a pasted circuit board, run by the free OpenPnP software, which takes JavaScript or Python scripts"
verdict: shelf
verdict_note: "price; no electronics bench yet"
come_back_when: "Block 10 (Electronics bench) is scoped with a board worth assembling in batches, b01 puts a PC Claude can reach beside the machine, and Charles says yes to $1,995"
blocks: [1, 8, 9, 10, 14]
brief: lumenpnp
report: ""
reviewed: 2026-12-01
draft: false
gives: [assembled circuit boards, a camera picture of every placed part]
needs_beside: [a PC running OpenPnP, solder paste and a stencil, a small reflow oven, parts on tape reels, a person to load boards]
waits_on: [b10, b01, buildpcb, "price: $1995 one-time"]
stack_parts: [s08, s09, b01, b08, b09, b10, b14]
reusable_idea: "Have the machine photograph every part it places and hand the pictures to Claude as the check"
could_unlock: "Afterward you could go from one sentence in chats to a small batch of assembled boards on the bench, with every placed part photographed for Claude to check and the firmware loaded and read back from a page (buildpcb, lumenpnp, web-serial; s08, s09), once b10 is scoped, b01 puts a PC Claude can reach beside the machine, and Charles says yes to $1,995 (Inferred)"
inferred: [verdict_note, come_back_when, blocks, gives, needs_beside, waits_on, stack_parts, reusable_idea, could_unlock]
---
## Verdict history
- 2026-12-01 · Shelf · Discovery, unattended (lumenpnp)
