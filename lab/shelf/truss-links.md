---
tool: Truss Links
does: "Open-source stick-shaped robot modules (28 to 43 cm, magnetic ends that can let go) from Columbia's Creative Machines Lab that join into shapes, shed dead modules and take in spare ones; printable parts, a build guide, firmware, a Wi-Fi controller in Python and a PyBullet simulation, all MIT"
verdict: shelf
verdict_note: "build route known: print at home, buy the motors and boards; about $230 a link"
come_back_when: "A one-link pilot build is wanted: about $230 in bought parts, shells printed on b09, soldering at b10, and the firmware first moved to a Wi-Fi board still sold (the original Photon is deprecated); six links with the published controller wait on b01 (a PC Claude can reach on the home Wi-Fi) and Charles's yes to about $1,300. The free simulation test run can happen any time"
blocks: [1, 9, 10, 13, 14]
brief: truss-links
report: robot-modules-truss-links
reviewed: 2026-12-08
draft: false
gives: [a physics simulation of self-assembling robot modules, printable robot module parts, a build guide and parts list, robot module firmware, a keyboard and script controller over Wi-Fi]
needs_beside: [a desktop 3D printer or a print service, two Actuonix L12-I linear servos per link, a current Wi-Fi board, batteries, a soldering bench, a Linux PC on the same Wi-Fi, an overhead camera for marker tracking]
waits_on: [b09, b10, b01, "a firmware port to a Wi-Fi board still sold", "price: $1300 one-time"]
stack_parts: [kids-ed, s08, s09, s10, b01, b09, b10, b13, b14]
reusable_idea: "Build robots from one simple module type so a robot can shed a broken part and take in a spare, try every shape in simulation before printing any, and keep the expensive parts (the motors) bought while everything else is printed"
could_unlock: "Afterward you could have a working link built mostly from files: Claude ports the firmware and writes the parts list and marker strips, a desktop printer makes the shells (b09), a person solders at the bench (b10), and the overhead camera checks the real link's moves against the simulation (b13, s08, s09), once the port is done, b01 runs the controller and Charles says yes to about $230 for one link or $1,300 for six; a small wiring board from the shelf's board designer could later cut the hand soldering (buildpcb, b14) (Inferred)"
inferred: [verdict, verdict_note, come_back_when, blocks, gives, needs_beside, waits_on, stack_parts, reusable_idea, could_unlock]
---
## Verdict history
- 2026-12-08 · Shelf (build route known; about $230 a link) · Tested: PyBullet installed and ran headless, six stand-in links about 30 times faster than real time; the lab's own scripts read, not run (robot-modules-truss-links report)
- 2026-12-02 · Shelf · Discovery, unattended (truss-links)
- 2026-12-01 · Shelf · Discovery, unattended (truss-links)
