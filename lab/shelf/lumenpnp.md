---
tool: LumenPnP
does: "Open-source desktop pick-and-place robot by Opulo that sets tiny electronic parts (down to 0402) onto a pasted circuit board, run by the free OpenPnP software, which takes JavaScript or Python scripts; the first rung toward a hands-free home repair bench, since it places parts but cannot remove them"
verdict: shelf
verdict_note: "long-range goal; the first rung waits on price and an electronics bench"
come_back_when: "Long-range: a desktop-class rework head (removes and replaces one part on a finished board with no hand steps) ships for an open machine of this kind or at a desktop price, and people other than its maker show it working. First rung sooner: Block 10 (Electronics bench) is scoped with a board worth assembling in batches, b01 puts a PC Claude can reach beside the machine, and Charles says yes to about $2,600 (machine $1,995 plus feeders)"
blocks: [1, 3, 8, 9, 10, 14]
brief: lumenpnp
report: repair-bench-lumenpnp
reviewed: 2026-12-08
draft: false
gives: [assembled circuit boards, a camera picture of every placed part, job events a script can report]
needs_beside: [a PC running OpenPnP, solder paste and a stencil, a small reflow oven, parts on tape reels, a person to load boards, for repair later a rework head and a way to measure a board]
waits_on: [b10, b01, buildpcb, web-serial, "a desktop-class hands-free rework head", "price: about $2,600 one-time (machine $1,995 plus feeders)"]
stack_parts: [s08, s09, s10, b01, b03, b08, b09, b10, b14]
reusable_idea: "Climb toward a hands-free repair bench one useful rung at a time (boards made for us, a bench that tests a board, placement, diagnosis, a rework head), with the machine photographing every part it places as Claude's check"
could_unlock: "Afterward you could hand Claude a board that fails its test and get it back working, the faulty part found from read-back and measurements (b10, web-serial), lifted and replaced by a rework head on an open gantry and the board retested (lumenpnp, s08, s09, s10), once a desktop-class rework head is proven by others and each rung's price gets a yes; sooner, the first rung goes from one sentence to a small batch of assembled boards with every part photographed (buildpcb, lumenpnp, web-serial), once b10 is scoped, b01 sits beside the machine and Charles says yes to $1,995 (Inferred)"
inferred: [verdict_note, come_back_when, blocks, gives, needs_beside, waits_on, stack_parts, reusable_idea, could_unlock]
---
## Verdict history
- 2026-12-08 · Shelf (long-range goal; first rung waits on price and an electronics bench) · Desk review, no hands-on test: physical machine; price re-checked, feeders are about $99 each in five-packs, so a first working bench is about $2,600 or more (repair-bench-lumenpnp report)
- 2026-12-02 · Shelf · Discovery, unattended (lumenpnp)
- 2026-12-01 · Shelf · Discovery, unattended (lumenpnp)
