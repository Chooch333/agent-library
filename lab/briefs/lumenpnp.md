---
title: "Hands-Free Electronics Repair Bench (long-range) - LumenPnP"
type: discovery-brief
mode: unattended
discovered: 2026-12-02
tools: [lumenpnp]
brief_url: ""
draft: false
---
# Hands-Free Electronics Repair Bench (long-range) - LumenPnP

Discovery Brief · 2026-12-02 · written unattended by the first look (no chat, no questions). Redone a day after the first look of 2026-12-01, now judged as a long-range goal rather than a near-term tool: a home bench where Claude diagnoses a broken circuit board, removes the bad part, places a new one and checks the result, with no hands. It asks what it would take to get there, in what steps, and what event says the goal has come within reach.

From a shared X post that imagines a 2035 garage workbench where tiny robots repair and assemble circuit boards. The post's image is AI-generated concept art, not a real product or lab, and the post names no tool. (Published, the saved post) Tags: Published = checked at the source today. Assumed = our judgment. Inferred = Claude's own answer to a question it would normally ask Charles. Nothing here is tested.

**Verdict · Shelf.** Come back when: **the long-range trigger: a desktop-class rework head (one that removes and replaces a single part on a finished board with no hand steps) ships for an open machine of this kind, or at a desktop price, and people other than its maker show it working.** The first rung on the way, a LumenPnP placing parts on new boards, comes due sooner: when b10 (Electronics bench) is scoped with a board worth assembling in batches, b01 puts a PC Claude can reach beside the machine, and Charles says yes to $1,995. Being far off is not a reason to weaken this: Shelf is where a long-range goal lives, with its rungs named.

## What it is

**The goal.** A bench that does the whole repair loop: find the faulty part from measurements, heat and lift it off, clean the pads, put down fresh solder, place and solder a new part, then test the board, all driven by Claude. (Assumed, the use judged)

**Where that loop stands today, outside the home.**
- **Industry has it.** ZEVAC's ONYX 1000 (announced May 2025) claims fully automatic rework with one click: part removal, contactless site cleaning, paste dispensing, pick-up from tape feeders, placement and soldering to set temperature profiles, with closed-loop force control and camera inspection. It is a factory machine with an 800 W hot-gas head and up to 12 kW of bottom heating; price on request. (Published for the features; Assumed that the price is far above a home budget)
- **Research has the hard pieces.** A university group showed a robot that desolders and pulls parts off boards for e-waste recycling, near 100% success on the bigger parts (Santos, Marques and Neto, Robot 2023). A 2024 student capstone (GARI 2.0, UC Santa Barbara) built a gantry that aims a temperature-controlled laser at one part and lifts it off when the solder melts, without harming its neighbours. (Published)
- **At home, only placement exists.** The LumenPnP, made by Opulo, is an open-source desktop pick-and-place machine: it places parts as small as 0402 (about 1 mm by 0.5 mm) on boards up to 225 by 400 mm with two vacuum nozzles and cameras that check each part before placing it. Version 4 is $1,995; powered feeders from $95 each. It is run by OpenPnP, free desktop software with a scripting engine (JavaScript or Python) whose scripts move the machine, react to events such as "part placed" and save a camera picture of each part. It places parts on new, pasted boards only; it does not remove parts. (Published)

**Can Claude drive the first rung?** Partly. OpenPnP scripts run inside the desktop app; no screen-free mode was found, so Claude needs a PC beside the machine that it can reach (b01). (Published for scripting; Assumed for the rest)

## Verdict by tool

| Tool | Verdict | Come back when |
|---|---|---|
| LumenPnP (with OpenPnP), as the first rung of a hands-free repair bench | Shelf | Long-range: a desktop-class hands-free rework head ships for an open machine or at a desktop price and others show it working. First rung: b10 scoped with a board worth batch assembly, b01 beside it, and Charles's yes to $1,995 |

## Where it fits

- Harness steps: s08 Make physical (placing, later removing, parts), s09 Check for real (a picture of every part, then a powered test of the board), s10 Iterate alone (diagnose, fix, retest without a person). (Assumed)
- Blocks: b10 Electronics bench (board read-back and switchable power, the diagnosis half); b14 Fabrication and parts accounts (bare boards, stencils, parts reels, and assembled boards ordered in); b01 Phone drives PC (OpenPnP runs on a desktop); b08 Screen eyes (reading the camera pictures); b09 Printer kit (printed machine parts and add-ons); b03 Wake-up set (OpenPnP's events waking the stack). (Published for the printed parts; Assumed for the fit)
- Stack parts: none run electronics today. It sits after the shelf's board designers, `buildpcb` and `heypcb`, which produce the factory files it places from, and beside `web-serial` for loading firmware and reading a finished board back. (Published from the shelf for those rows; Assumed for the fit)
- It would replace: hand placement and hand rework with tweezers and a hot-air pencil, or sending boards out. (Assumed)

## What we could use it for

- **Now:** nothing; no electronics bench exists. (Assumed)
- **Later (Tech Scout, Inferred):** (1) The long-range loop: hand Claude a board that fails its test and get it back working, with the faulty part found from read-back and probe measurements (b10, `web-serial`), lifted and replaced by a rework head on an open gantry, and the board retested (s08, s09, s10). What would have to change: a desktop-class rework head proven by others, a bench that can measure a board without hands, and Charles's yes to each piece's price. Very wanted, unlikely before the head exists; the head is what makes it likelier, so it is the trigger. (2) The first rung, the board chain: `buildpcb` turns one sentence into factory files and a parts list, LumenPnP places the parts with a picture of each as Claude's check, and `web-serial` loads and reads back the firmware; waits on b10, b01 and $1,995. Left out: making the rework head ourselves as a first move, which is a research build, not a shelf pick.
- **Cannot (today, at home):** remove or replace a part on a finished board; spread paste (a hand or stencil step) or melt it (a separate oven); find a faulty part on its own. (Published for the machine's limits; Assumed for the rest)

**Use-case answers, Inferred** (unattended mode asks no one): (1) Who would use it: Claude runs the loop through a PC beside the bench; a person loads boards and reels until loading is automated too. (2) Which job: first, small batches of new boards; at the end, repairing finished boards. (3) Worth buying now: no; nothing waits on it, and the rungs below the machine cost far less.

## What we checked

From the first look (2026-12-01): the saved post; Opulo's home page and kit guide; a Hackster report on version 4; the Wikipedia article; OpenPnP's scripting page. New today: an arXiv paper on robotic desoldering, the GARI 2.0 capstone page, and a trade news report on ZEVAC's ONYX 1000. Built-in web search four times today (robotic rework, open rework add-ons, OpenPnP rework heads, ZEVAC pricing). The LumenPnP was started in 2020, sold since February 2022, version 4 from September 2024; the maker says "millions of parts placed". Tech Scout was seated on this review (full mode, in the filing session) and wrote `could_unlock` and "What we could use it for: later".

## What else does this job

- **Factory rework systems** such as the ZEVAC ONYX line (fully automatic) and semi-automatic lab stations such as Finetech's FINEPLACER pico rs; industrial tools, not checked further. (Published that they exist)
- **Paying a board house to assemble boards**, the usual route for new boards in small runs (b14). (Assumed)
- **A person with a hot-air station**, today's way to rework a board at home. (Published, common practice)
- What Claude does today without it: nothing; no board work runs. The shelf's `buildpcb` and `heypcb` design boards but stop at the factory files. (Published from the shelf)

## What others are building with it

Searched with built-in web search: people connect Claude to KiCad board design through connectors; no one was found joining a desktop pick-and-place machine to an AI agent, and no one was found fitting a rework head to an OpenPnP machine. The rework work found (the e-waste desoldering robot, the GARI laser gantry) is research, not built on this machine. None listed as outside builds with it.

## Requirements check

It serves no listed speed run (arch renders, family arcade, game dev): not this tool's job. Shelf with a when, never Never. (Assumed)

## Risks and cover

- **The last rung may never reach desktop prices.** Industry solved full rework with large, costly machines; a home version needs the price to fall or an open add-on to appear. Cover: the trigger is that event, and each lower rung is useful on its own. (Assumed)
- **Money at each rung:** $1,995 plus feeders, stencils and an oven for the first rung; diagnosis gear and a rework head later. Cover: nothing is bought; each rung waits on Charles's yes to its figure. (Published for the machine and feeder prices)
- **Heat and fumes:** rework uses hot gas or lasers near other parts. Cover: an enclosed head, extraction, and a person nearby until it is proven. (Assumed)
- **Hands still needed** for paste, board loading and the oven. Cover: plan for a person at the bench. (Published for the steps)
- **A desktop app, not a service:** reached only through a PC Claude can drive. Cover: wait for block 1. (Assumed)

## If adopted

**What it would take: the rungs, in order.** Each is useful alone, and each later rung needs the earlier ones.

| Rung | What it adds | Rough dollars | Proof of done |
|---|---|---|---|
| 1. Boards made for us | Claude designs a board (`buildpcb` or `heypcb`) and a board house builds and assembles it (b14) | About $20 to $100 a small batch, plus that row's plan (Assumed) | An assembled board arrives from a sentence |
| 2. A bench that can test a board | Firmware loading and read-back from a page (`web-serial`), switchable power, a camera over the bench (b10, b08) | A few hundred dollars (Assumed) | Claude powers a board, loads it, and reports pass or fail with no hands |
| 3. Placement at home | LumenPnP on the bench, OpenPnP on a PC Claude reaches (b01), scripts that save each part's picture and report job events (b03) | $1,995 plus feeders from $95, a stencil and a small oven (Published for machine and feeders; Assumed for the rest) | One small board comes out with every part placed and a picture of each |
| 4. Diagnosis | Measurements Claude can take without hands (probes on a fixture, a thermal camera) to point at the faulty part | About $500 to $1,500 (Assumed) | Claude names the faulty part on a board with a planted fault |
| 5. A rework head | Hot gas or laser on a gantry that lifts one part, clears the pads and solders a new one; bought if a desktop one ships, otherwise the research build the trigger waits for | Unknown until one ships (Assumed) | One part on a finished board replaced with no hand step |
| 6. The closed loop | Rungs 2 to 5 run in sequence on a wake-up, retest, and report (s10) | Little beyond rungs 2 to 5 (Assumed) | A failing board goes in and a passing board comes out, unattended |

**His hours:** about eight to assemble a kit LumenPnP per the maker's guide, less for a built one, plus calibration; the other rungs are mostly Claude's work once the gear is on the bench. (Published for the kit; Assumed for the rest)

## Test run, if we do one

The one test problem: place every part on one small board (a microcontroller, a USB-C port and a few small passives) from factory files a shelf board designer produces. Input: the board's parts list and placement file. Variants worth comparing: OpenPnP run by hand against the same job started and checked by Claude through scripts. Questions only a test can settle: does an AI-designed board's placement file load cleanly; can Claude catch a misplaced part from the saved pictures. Run place: Charles's PC, only with a folder already connected in that chat, since the machine is physical.

## Sources

- The shared X post, saved by the Post Reader
- opulo.io (home), docs.opulo.io/byop/ (kit assembly guide) — read 2026-12-01
- hackster.io news on LumenPnP v4, 2024-09-13 — read 2026-12-01
- en.wikipedia.org/wiki/LumenPnP — read 2026-12-01
- github.com/openpnp/openpnp/wiki/Scripting — read 2026-12-01
- arxiv.org/abs/2403.05309 (robotic desoldering of PCB components) — read 2026-12-02
- capstone.engineering.ucsb.edu/index.php/projects/gari-20 — read 2026-12-02
- electronicsforu.com/news/automated-rework-system-for-large-pcbs (ZEVAC ONYX 1000, 2025-05-29) — read 2026-12-02
- lab/shelf/buildpcb.md, lab/shelf/heypcb.md, lab/shelf/web-serial.md
