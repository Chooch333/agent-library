---
title: "Robot Board Assembly at a Home Bench - LumenPnP"
type: discovery-brief
mode: unattended
discovered: 2026-12-01
tools: [lumenpnp]
brief_url: ""
draft: false
---
# Robot Board Assembly at a Home Bench - LumenPnP

Discovery Brief · 2026-12-01 · written unattended by the first look (no chat, no questions)

From a shared X post that imagines a 2035 garage workbench where tiny robots repair and assemble circuit boards. The post's image is AI-generated concept art, not a real product or lab, and the post names no tool. (Published, the saved post) This brief looks at the real thing nearest to it today: an open-source desktop "pick and place" machine, a robot that takes tiny electronic parts off reels and sets them on a circuit board. Tags: Published = checked at the source today. Assumed = our judgment. Inferred = Claude's own answer to a question it would normally ask Charles. Nothing here is tested.

**Verdict · Shelf.** Come back when: **Block 10, the Electronics bench, is scoped with a board worth assembling in batches**, a PC sits beside the machine (b01), and **Charles says yes to the figure** ($1,995 for the machine, powered feeders from $95 each). Price is not a Never fact; nothing in the machine stops Claude from driving it.

## What it is

The LumenPnP, made by Opulo (Stephen Hawes), an open-source desktop pick-and-place machine: it places surface parts as small as 0402 (about 1 mm by 0.5 mm) and fine-pitch chips with 0.5 mm ball spacing, on boards up to 225 by 400 mm, with two vacuum nozzles and cameras that check each part's angle before placing it. (Published) Version 4 sells for $1,995; powered tape feeders start at $95 each, and up to 50 fit. (Published) The design files are open (FreeCAD for the frame, KiCad for its electronics), and it is run by OpenPnP, free desktop software. (Published) The maker's three-step flow is: spread solder paste through a stencil, let the machine place the parts, then melt the paste in a small oven. (Published)

**What it is not:** the post's other half, a robot that removes and replaces parts on a finished board (rework). No desktop machine that does that on its own turned up in this look. (Assumed from one search; not researched further)

**Can Claude drive it?** Partly. OpenPnP has a built-in scripting engine (JavaScript or Python) whose scripts can move the machine, run on events such as "job finished" or "part placed", and save a camera picture of each placed part. (Published) Scripts start from OpenPnP's menu or from those events, inside the desktop app; no headless (screen-free) mode was found. (Published for the scripting; Assumed for headless) So Claude would need a PC beside the machine that it can reach, which is block 1.

## Verdict by tool

| Tool | Verdict | Come back when |
|---|---|---|
| LumenPnP (with OpenPnP) | Shelf | b10 is scoped with a board worth batch assembly, b01 puts a reachable PC beside it, and Charles's yes to $1,995 |

## Where it fits

- Harness steps: s08 Make physical (parts onto the board) and s09 Check for real (its cameras photograph every placed part, which a script can save for Claude to look at). (Assumed)
- Blocks: b10 Electronics bench; b14 Fabrication and parts accounts (bare boards, stencils and parts reels are ordered in); b01 Phone drives PC (OpenPnP runs on a desktop); b08 Screen eyes (reading the camera pictures); b09 Printer kit (its frame uses 3D-printed parts, and owners share printed add-ons). (Published for the printed parts; Assumed for the fit)
- Stack parts: none run electronics today. It would sit after the shelf's board designers, `buildpcb` and `heypcb`, which produce the factory files and parts list it places from, and beside `web-serial` for reading a finished board back. (Published from the shelf for those rows; Assumed for the fit)
- It would replace: hand placement, or paying a factory to assemble small batches. (Assumed)

## What we could use it for

- **Now:** nothing; no electronics bench exists and no active speed run involves boards. (Assumed)
- **Later:** (Tech Scout, both Inferred) (1) The board chain: `buildpcb` turns one sentence into factory files and a parts list, LumenPnP places the parts with a picture of every one as Claude's check (s09), and `web-serial` loads the firmware and reads the finished board back from a page (s08). What would have to change: b10 scoped, b01 beside the machine, paste and oven done by hand, and Charles's yes to both prices. (2) A first outside event source: OpenPnP's own events (job finished, part placed) could fire the stack's event-only wake lines (b03, s10), once an event runner exists. Left out: rework of finished boards, which this machine cannot do.
- **Cannot:** repair or rework finished boards; it only places parts on a pasted bare board. Spreading paste and melting it in the oven are separate steps, the first by hand. (Published for the three steps)

**Use-case answers, Inferred** (unattended mode asks no one): (1) Who would use it: a person loads paste, board and reels; Claude runs the job and reads the pictures through a PC beside it. (2) Which job: small batches of boards from the shelf's board designers. (3) Worth buying now: no; nothing waits on it.

## What we checked

The saved post (text; the image is marked AI-generated by the page); Opulo's home page; its kit assembly guide; a Hackster news report on version 4; the Wikipedia article; OpenPnP's scripting page. Built-in web search twice. Tech Scout was seated after the first look (Expert Desk mode B, full) and wrote `could_unlock` and "What we could use it for: later".

Ground facts: started by Stephen Hawes in 2020, sold by Opulo since February 2022, version 4 announced in September 2024; the maker says "millions of parts placed" across users. (Published)

## What else does this job

- Paying the board factory to assemble the boards, the usual route for small runs. (Assumed)
- Placing parts by hand with tweezers. (Assumed)
- What Claude does today without it: nothing; no board work is running. The shelf's `buildpcb` and `heypcb` rows design boards but stop at the factory files. (Published from the shelf)

## What others are building with it

Searched once with built-in web search; found people connecting Claude to KiCad, the board design program, through connectors, but no one joining a desktop pick-and-place machine to an AI agent. None listed.

## Requirements check

It serves no listed speed run (arch renders, family arcade, game dev): not this tool's job. Shelf with a when, never Never. (Assumed)

## Risks and cover

- Money: $1,995 plus feeders, stencils and an oven. Cover: nothing is bought; the when is Charles's yes. (Published for the machine and feeder prices)
- Hands still needed: paste, board loading and the oven are physical steps. Cover: plan for a person at the bench for those. (Published for the steps)
- A desktop app, not a service: Claude reaches it only through a PC it can drive. Cover: wait for block 1. (Assumed)

## If adopted

What gets built: the machine on the bench, OpenPnP on a PC Claude can reach, a few event scripts that save each placed part's picture and report job finish or errors to the stack. Dollars: $1,995 and up. His hours: about eight hours to assemble a kit version per the maker's guide, less for a built one, plus setup and calibration. Proof of done: one small board from the shelf's designers comes out with every part placed and a picture of each.

## Test run, if we do one

The one test problem: place every part on one small board (a microcontroller, a USB-C port and a few small passives) from the factory files a shelf board designer produces. Input: the board's parts list and placement file. Variants worth comparing: OpenPnP run by hand against the same job started and checked by Claude through scripts. Questions only a test can settle: does the placement file from an AI-designed board load cleanly; can Claude judge the saved pictures well enough to catch a misplaced part. Run place: Charles's PC, only with a folder already connected in that chat, since the machine is physical.

## Sources

- The shared X post, saved by the Post Reader
- opulo.io (home), docs.opulo.io/byop/ (kit assembly guide), read 2026-12-01
- hackster.io news on LumenPnP v4, 2024-09-13, read 2026-12-01
- en.wikipedia.org/wiki/LumenPnP, read 2026-12-01
- github.com/openpnp/openpnp/wiki/Scripting, read 2026-12-01
- lab/shelf/buildpcb.md, lab/shelf/heypcb.md, lab/shelf/web-serial.md
