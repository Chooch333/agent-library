---
title: "Self-Repairing Modular Robot Kit - Truss Links"
type: discovery-brief
mode: unattended
discovered: 2026-12-01
tools: [truss-links]
brief_url: ""
draft: false
---
# Self-Repairing Modular Robot Kit - Truss Links

Discovery Brief · 2026-12-01 · written unattended by the first look (no chat, no questions)

From a shared X post (an image post) about Columbia University's Truss Links. Tags: Published = from the maker's own pages or another source checked today. Assumed = our judgment. Inferred = Claude's own answer to a question it would normally ask Charles. Nothing here is tested.

**Verdict · Shelf.** Come back when: **a test run in the free simulation (no parts bought) is wanted; a physical build waits on b09 (Printer kit), b10 (Electronics bench), b01 (a PC Claude can reach on the home Wi-Fi, since the controller must run on the same network as the links) and Charles's yes to roughly $1,200 for six links.** Nothing in the tech itself stops Claude using it: the code, printable parts and build guide are open under the MIT licence, and the controller and simulation are plain Python.

## What it is

- **A Truss Link** is a stick-shaped robot module, 28 cm long, that can stretch to 43 cm (two small linear motors inside), with a magnetic connector at each end. Each end can pull its magnet back in to let go. It weighs 280 g and runs on its own batteries and a small Wi-Fi board (a Particle Photon). (Published: paper)
- **Robot metabolism** is the lab's name for the idea: robots built from a few simple modules can take in loose modules (or modules from another robot), shed broken ones, and grow into more capable shapes. Single links joined into flat shapes, flat shapes folded into a 3D tetrahedron, and a tetrahedron that added a seventh link as a "walking stick" went 66.5% faster downhill. (Published: Columbia news, paper)
- **Who drives it:** in every physical experiment a person steered the links from a keyboard program, or triggered pre-written movement scripts. The post's wording ("the robot identifies a spare module") goes further than the paper does: the published robots do not yet find spare parts on their own. (Published: paper's methods)
- **What is released:** three repositories under the MIT licence: hardware (3D-printable parts, a build guide, firmware, AprilTag tracking-marker tools), a Python controller that talks to the links over Wi-Fi, and a PyBullet physics simulation of the links and their magnets. (Published: project page, repositories)

## Verdict by tool

| Tool | Verdict | Come back when |
|---|---|---|
| Truss Links (hardware, controller, simulation) | Shelf | A simulation-only test run; a physical build waits on b09, b10, b01 and Charles's yes to about $1,200 for six links |

## Where it fits

- Harness steps: s08 Make physical (printed parts plus off-the-shelf motors), s09 Check for real (overhead camera reads AprilTag markers on each link), s10 Iterate alone (the simulation lets Claude try shapes and moves with no hardware). (Assumed)
- Blocks: b09 Printer kit (the bodies and connectors are 3D printed), b10 Electronics bench (motors, boards, batteries, firmware), b13 Simulation set (the PyBullet model is a ready simulation). (Assumed)
- Stack parts: `kids-ed` (an explainer on robots that grow and heal, fed by clips Claude renders from the simulation). (Assumed)
- It would replace: nothing that runs today. (Assumed)

## What we could use it for

- **Now (Inferred):** nothing running. The simulation could be run in a chat workspace today.
- **Later (Tech Scout, Inferred):** (1) an Explore page in the sael explainer format built from the simulation's recorded link moves, where a child joins links and watches the robot fold into a tetrahedron and swap a dead link, with nothing bought (kids-ed, family-players); (2) a Claude-written controller that picks which link to move next, tried in the simulation (b13, s10) before any part is printed; (3) a printed set of six links checked against the simulation by the overhead-camera markers (s08, s09), once b09, b10 and b01 exist and Charles says yes to the cost. Left out: pairings with the other robot and sensor rows on the shelf, which share no part with it today.
- **Cannot:** behave as the post describes without a person or a new controller: the published robots are operator-steered. A cloud session cannot reach links on a home Wi-Fi network (Assumed). Each link needs a PC on the same Wi-Fi running the controller (Published).

**Use-case answers, Inferred** (unattended mode asks no one): (1) Who would use it: Claude writes and runs controller and simulation scripts; a person prints, assembles and charges the links. (2) Which job: first a simulation study of self-assembly and self-repair, later a physical family robotics build once the printer and bench blocks exist. (3) Worth buying parts now: no; the simulation answers the first questions for free.

## What we checked

The saved post text (an image post; its text was read in full). Read today: Columbia Engineering's news release (2025-07-16), the arXiv paper and its full text with supplementary material (v2, 2025-07-16; published in Science Advances the same day), the project page, the lab's older truss reconfiguration page (2009–2011 work), the three repositories' READMEs and the hardware repository's details (created 2025-05-20, last code push 2025-07-17, 7 stars, no forks), and a follow-on paper (arXiv 2025-08-03). One built-in web search for outside builds. The work is a research platform from a university lab with a single release and little outside use so far. Tech Scout was seated on this brief on 2026-12-01 (full mode, run in the filing session itself rather than a separate helper) and wrote the "Later" line and the shelf row's `could_unlock`.

## What else does this job

- **Variable Topology Truss**, another self-reconfiguring truss robot that the follow-on paper names beside Truss Links; not checked further today. (Published that it exists)
- **The lab's own earlier truss work** (2009–2011): a robot arm that rebuilt passive truss structures, rather than modules that move themselves. (Published)
- **Magnetic building toys** (the Geomag toy the lab names as its inspiration) for the shape-building part, with no motors. (Published)
- What Claude does today without it: nothing; no robot work runs.

## What others are building with it

1. **No outside build found.** One web search found press coverage and the papers only, and the hardware repository has no forks. (Published for the counts)
2. **Environment exploitation study** (arXiv, 2025-08-03): Truss Link and a second truss robot using ledges, gaps and slopes to move faster and fold from 2D into 3D. This is the same lead researcher with a new set of co-authors, so it is close to a maker source, not outside use. Shown working: described in the paper; not seen. https://arxiv.org/abs/2508.01829 (Published)

## Requirements check

- arch-renders: not this tool's job. (Assumed)
- family-arcade and game-dev: not this tool's job; both are browser games with no physical piece. (Assumed)

Serving no listed speed run is a reason for Shelf with a when, never Never.

## Risks and cover

- **Cost per link:** the paper says more than $200 in materials per link, and it was not designed for mass production. A tetrahedron uses six links. Cover: run the simulation first and buy nothing until Charles says yes to a figure. (Published for the cost; Assumed for the count)
- **Board choice:** the firmware targets the first-generation Particle Photon. If that board is no longer sold, the firmware has to be moved to another Wi-Fi board. Cover: check availability before any parts list. (Assumed; not checked today)
- **Home network:** the firmware expects a fixed Wi-Fi network name and password and a fixed controller address, set in the code. Cover: change them before flashing; use a separate guest network. (Published)
- **Old setup notes:** the controller and simulation were tested on Ubuntu 18.04; one controller package conflicts on a Mac. Cover: run them on Linux or in a container. (Published)
- **Strong magnets and small parts** around children. Cover: adult handling and storage. (Assumed)

## If adopted

What gets built: a simulation runner that loads the published experiments and renders short clips of links joining, folding and swapping a dead link; later, a printed and wired set of links driven by the published controller. Dollars: $0 for the simulation; more than $200 per physical link, so roughly $1,200 or more for six, plus printing material (Assumed from the paper's figure). His hours: none for the simulation; several days of printing and assembly for a physical set (Assumed). Proof of done: the published "dangling diamond to tetrahedron" simulation runs and renders a clip; later, six printed links form a tetrahedron on the floor.

## Test run, if we do one

- The one test problem: reproduce the published fold from a 2D "diamond with a tail" into a 3D tetrahedron in simulation, then the dead-link swap.
- Input: the published simulation repository and its experiment files.
- Variants worth comparing: the published open-loop scripts against a Claude-written controller that picks which link to move next.
- Questions only a test can settle: does the simulation run headless (no screen) in a cloud workspace; how long one experiment takes; can Claude find a working fold sequence on its own; how far the simulated speeds sit from the paper's physical ones.
- Run place: the chat workspace (Python and PyBullet, no hardware).

## Sources

- The shared X post's text, saved by the Post Reader
- engineering.columbia.edu/about/news/robots-grow-consuming-other-robots — read 2026-12-01
- arxiv.org/abs/2411.11192 and its full text (v2) — read 2026-12-01
- robotmetabolism.github.io — read 2026-12-01
- github.com/RobotMetabolism/TrussLink, /TrussLinkServer, /TrussLinkSimulation — read 2026-12-01
- creativemachineslab.com/truss-reconfiguration.html — read 2026-12-01
- arxiv.org/abs/2508.01829 — read 2026-12-01
