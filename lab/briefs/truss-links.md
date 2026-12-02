---
title: "Self-Repairing Modular Robot Kit - Truss Links"
type: discovery-brief
mode: unattended
discovered: 2026-12-02
tools: [truss-links]
brief_url: ""
draft: false
---
# Self-Repairing Modular Robot Kit - Truss Links

Discovery Brief · 2026-12-02 · written unattended by the first look (no chat, no questions). Redone a day after the first look of 2026-12-01, now judged for building a working set of links: how each part is made, from which files, out of what, and at what cost per route.

From a shared X post (an image post) about Columbia University's Truss Links. Tags: Published = from the maker's own pages or another source checked today. Assumed = our judgment. Inferred = Claude's own answer to a question it would normally ask Charles. Nothing here is tested, and nothing was bought.

**Verdict · Shelf.** Come back when: **a one-link pilot build is wanted: about $230 in bought parts, the shells printed on a desktop printer (b09), soldering at a bench (b10), and the firmware first moved to a Wi-Fi board that is still sold.** A set of six links driven by the published controller then waits on b01 (a PC Claude can reach on the home Wi-Fi) and Charles's yes to about $1,300. The free simulation test run can happen any time. Nothing in the tech stops Claude using it: files, firmware and code are open under the MIT licence.

## What it is

- **A Truss Link** is a stick-shaped robot module, 28 cm long, that stretches to 43 cm (two small linear motors inside), with a magnetic ball connector at each end that can pull back to let go. 280 g, its own batteries and a small Wi-Fi board. (Published: paper)
- **Robot metabolism** is the lab's name for the idea: robots made of a few simple modules can take in loose modules, shed broken ones and grow into more capable shapes (a tetrahedron that added a "walking stick" link went 66.5% faster downhill). (Published: Columbia news, paper)
- **Who drives it:** in the published experiments a person steered the links from a keyboard program or ran pre-written move scripts; the robots do not yet find spare parts on their own. (Published: paper's methods)
- **What is released:** a hardware repository (print files, a 31-page build guide, firmware, tracking-marker tools), a Python controller and a PyBullet physics simulation, all MIT. (Published)

## Verdict by tool

| Tool | Verdict | Come back when |
|---|---|---|
| Truss Links (hardware, controller, simulation) | Shelf | A one-link pilot (about $230, b09 and b10, firmware moved to a board still sold); six links wait on b01 and Charles's yes to about $1,300 |

## Where it fits

- Harness steps: s08 Make physical (printed shells plus bought motors and boards), s09 Check for real (an overhead camera reads printed markers on each link), s10 Iterate alone (the simulation lets Claude try shapes and moves with no hardware). (Assumed)
- Blocks: b09 Printer kit (shells, covers and connector parts are printed), b10 Electronics bench (soldering, flashing, voltage setting), b14 Fabrication and parts accounts (a print service or a board house, if used), b13 Simulation set (the PyBullet model), b01 Phone drives PC (the controller runs on a PC on the links' Wi-Fi). (Assumed)
- Stack parts: `kids-ed` (an explainer built from the simulation). Shelf rows it would join: `buildpcb` for an optional wiring board. (Published from the shelf; Assumed for the fit)
- It would replace: nothing that runs today. (Assumed)

## What we could use it for

- **Now (Inferred):** Claude can do the paper work for a build today, with nothing bought: read the build guide into a current parts list, move the firmware to a board still on sale, and run the simulation in a chat workspace.
- **Later (Tech Scout, Inferred):** (1) A Claude-led build of one link, then six: Claude ports the firmware and writes the parts list and marker strips, a desktop printer makes the shells (b09), a person solders and assembles at the bench (b10), and the overhead camera checks the real link's moves against the simulation (s08, s09, b13). What would have to change: the firmware port done, b09 and b10 in place, b01 for the controller, and Charles's yes to the figure. (2) A small wiring board that replaces most of the hand soldering, designed through the shelf's board designer and ordered assembled from a board house (`buildpcb`, b14), so a link becomes print, plug and screw; it waits on the same blocks and on that row's own price. Left out: the kids-ed explainer from the first look, still possible but not what this review weighs.
- **Cannot:** behave as the post describes without a person or a new controller; reach links on a home Wi-Fi network from a cloud session (Assumed); hold or solder parts.

**Use-case answers, Inferred** (unattended mode asks no one): (1) Who would use it: Claude prepares files, parts list and firmware; a person prints, solders, assembles and charges the links. (2) Which job: making one working link, then a set of six that can form the published tetrahedron. (3) Worth buying parts now: no; the firmware port and the simulation come first and cost nothing.

## What we checked

The saved post text. From the first look (2026-12-01): Columbia's news release, the arXiv paper and supplement (Science Advances, 2025-07-16), the project page, the three repositories' READMEs, the lab's older truss work and a follow-on paper. New today: the hardware repository's file tree (body and connector print files), the build guide (version 2.5, 2025-05-21) with its parts list and print settings, Actuonix's L12-I pages for price and stock, Particle's product lifecycle page for the Wi-Fi board, and one 3D printing service's quote page. Built-in web search three times. The hardware repository was created 2025-05-20, has 7 stars and no forks, and comes from a university lab with a single release. Tech Scout was seated on this review (full mode, in the filing session) and wrote the "Later" line and the shelf row's `could_unlock`.

## What else does this job

- **Variable Topology Truss**, another self-reconfiguring truss robot named in the follow-on paper; not checked further. (Published that it exists)
- **Magnetic building toys** (Geomag, the lab's stated inspiration) for the shape-building part, with no motors. (Published)
- **Cheaper linear servos** in place of the Actuonix motors, which are most of the cost; this needs the shell edited from the published design files. (Assumed)
- What Claude does today without it: nothing; no robot work runs.

## What others are building with it

1. **No outside build found.** Searches found press coverage and the papers only; the hardware repository has no forks. (Published for the counts)
2. **Environment exploitation study** (arXiv, 2025-08-03): the same lead researcher's links using ledges, gaps and slopes; close to a maker source. https://arxiv.org/abs/2508.01829 (Published)

## Requirements check

- arch-renders, family-arcade, game-dev: not this tool's job; none has a physical piece. (Assumed)

Serving no listed speed run is a reason for Shelf with a when, never Never.

## Risks and cover

- **The Wi-Fi board is no longer sold new.** Particle lists the original Photon as Deprecated, end of support 2025-03-31. Cover: move the firmware to a current board before any parts list; if the new board is larger, edit the body shell from the published design files. (Published for the status; Assumed for the fix)
- **Cost sits in the motors:** two Actuonix L12-I per link at $90 each ($80 each at 10 or more). Cover: one pilot link before six; buy nothing until Charles says yes to a figure. (Published for the price)
- **The guide leaves gaps:** it names the L12-I family without stroke, gear ratio or voltage, and does not name the battery type (two packs wired in series for 7 to 9 volts). Cover: settle both from the paper and the shell dimensions before ordering. (Published for the gaps; Assumed for the cover)
- **Home network settings are written into the firmware** (network name, password, controller address). Cover: change them before flashing; use a guest network. (Published)
- **Soldering, a heat gun and strong magnets.** Cover: adult work at the bench; magnets stored away from children. (Assumed)

## If adopted

**What gets built:** first, the paper work (current parts list, firmware moved to a board still sold, marker strips generated); then one pilot link; then six links that form the published tetrahedron and are driven by the published controller.

**Fabrication routes** (per link unless noted):

| Route | What it makes | Files and materials | Rough cost | Fit |
|---|---|---|---|---|
| A. Print at home + buy the parts | Body shell (two halves), two covers, bushing, two connector shells, two magnet holders | The repository's mesh files (OBJ, STL, 3MF), with STEP and SolidWorks sources for edits. The guide prints in PLA (glow-in-the-dark, 0.6 mm nozzle, 0.2 mm layers, tree supports, brim); PETG would be tougher (Assumed) | Plastic about $3 a link (Assumed); bought parts below | **Best fit.** Files are ready for any desktop printer; quickest to iterate |
| B. Order the prints from a service | The same printed parts | Upload the same files to an online printing service; nylon powder printing or resin instead of PLA | Parts start at $0.30 each on one service's page; a link's set likely $15 to $40 plus shipping and 1 to 2 weeks (Assumed) | Good when no printer is free or tougher nylon is wanted (b14) |
| C. CNC machining | Shells and holders cut from solid plastic or aluminium | Needs drawings from the STEP files | Many times route B per link (Assumed) | Poor: the shells are thin, hollow and full of wire channels; at most the magnet holder |
| D. Laser cutting | Flat panels only | Would need the shell redesigned as flat-pack panels | Low material cost, high redesign effort (Assumed) | Does not fit the published design; useful only for the flat test-arena ramps and ledges |
| E. A small wiring board from a board house (add-on) | Replaces most hand wiring (regulator, voltage divider, motor and battery plugs) | New board design (KiCad, or the shelf's board designer row), ordered assembled | About $5 to $20 a board in small runs (Assumed) | Optional second pass; cuts soldering per link |

**Bought parts, every route:** two Actuonix L12-I linear servos ($180, or $160 at 10 or more; Published), a current Wi-Fi board in place of the Photon (about $10 to $20, Assumed), a 2.4 GHz antenna, a small adjustable voltage regulator, two resistors, two battery plugs, two half-inch neodymium ball magnets, two conical springs, M2 screws and heat-set inserts, wire and heat shrink (together about $25, Assumed), two small battery packs (about $15, Assumed). Tools: soldering iron, heat-set insert tip, heat gun, multimeter (Published from the guide).

**Dollars:** about $230 for one pilot link; about $1,300 for six (twelve servos at the 10-or-more price), plus about $20 in printing on route A or $100 to $250 on route B. (Assumed from the published motor price and the guide's parts list)

**His hours:** about 4 to 6 hours to solder and assemble the first link following the guide, then 2 to 3 per link; printing runs unattended. (Assumed)

**Proof of done:** the pilot link connects to Wi-Fi, both motors run the guide's test script, and its measured stretch matches the simulation's; later, six links fold into the published tetrahedron on the floor.

## Test run, if we do one

- The one test problem: reproduce the published fold from a 2D "diamond with a tail" into a 3D tetrahedron in simulation, then the dead-link swap; then build the firmware for a current Wi-Fi board without flashing it.
- Input: the published simulation repository, its experiment files and the firmware source.
- Variants worth comparing: the published scripts against a Claude-written controller; the original board's firmware against the port.
- Questions only a test can settle: does the simulation run headless in a cloud workspace; does the firmware port compile and keep the same message format the controller expects; how far simulated speeds sit from the paper's.
- Run place: the chat workspace (Python, PyBullet and the board's command-line build tools; no hardware).

## Sources

- The shared X post's text, saved by the Post Reader
- engineering.columbia.edu/about/news/robots-grow-consuming-other-robots — read 2026-12-01
- arxiv.org/abs/2411.11192 and full text (v2) — read 2026-12-01
- robotmetabolism.github.io — read 2026-12-01
- github.com/RobotMetabolism/TrussLink (README, 3D_files/BodyParts, 3D_files/ConnectorParts, Robot Link Build Guide.pdf v2.5) — read 2026-12-02
- github.com/RobotMetabolism/TrussLinkServer, /TrussLinkSimulation — read 2026-12-01
- docs.particle.io/reference/product-lifecycle/product-lifecycle-policy-status/ — read 2026-12-02
- actuonix.com/l12-i, /l12-50-100-6-i, /l12-100-100-6-i — read 2026-12-02
- jlc3dp.com/3d-printing-quote — read 2026-12-02
- arxiv.org/abs/2508.01829 — read 2026-12-01
