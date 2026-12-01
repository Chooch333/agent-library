---
tool: Truss Links
does: "Open-source stick-shaped robot modules (28 to 43 cm, magnetic ends that can let go) from Columbia's Creative Machines Lab that join into shapes, shed dead modules and take in spare ones; printable parts, firmware, a Wi-Fi controller in Python and a PyBullet simulation, all MIT"
verdict: shelf
verdict_note: "simulation first; physical links cost over $200 each"
come_back_when: "A simulation-only test run is wanted; a physical build waits on b09 (Printer kit), b10 (Electronics bench), b01 (a PC Claude can reach on the home Wi-Fi) and Charles's yes to about $1,200 for six links"
blocks: [1, 9, 10, 13]
brief: truss-links
report: ""
reviewed: 2026-12-01
draft: false
gives: [a physics simulation of self-assembling robot modules, printable robot module parts, robot module firmware, a keyboard and script controller over Wi-Fi]
needs_beside: [a 3D printer, linear servos and Wi-Fi boards, batteries, a Linux PC on the same Wi-Fi, an overhead camera for marker tracking]
waits_on: [b09, b10, b01, "price: $1200 one-time"]
stack_parts: [kids-ed, s08, s09, s10, b01, b09, b10, b13]
reusable_idea: "Build robots from one simple module type so a robot can shed a broken part and take in a spare, and try every shape in simulation before printing any"
could_unlock: "Afterward you could have Claude try self-assembly and self-repair moves in the published simulation (b13) and turn the recorded link moves into an interactive kids-ed explainer in the sael explainer format, where a child joins links and watches a robot fold and swap a dead link (kids-ed, family-players, sael-explainer-format, s10), once the simulation runs headless in a chat workspace; checking the same moves on printed links by overhead camera (s08, s09) waits on b09, b10, b01 and Charles's yes to about $1,200 (Inferred)"
inferred: [verdict, verdict_note, come_back_when, blocks, gives, needs_beside, waits_on, stack_parts, reusable_idea, could_unlock]
---
## Verdict history
- 2026-12-01 · Shelf · Discovery, unattended (truss-links)
