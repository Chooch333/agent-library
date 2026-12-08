---
title: "Hands-Free Electronics Repair Bench (long-range) - LumenPnP"
type: rd-report
brief: lumenpnp
reviewed: 2026-12-08
test_date: 2026-12-08
test_completed: 2026-12-08
status: draft
tools: [lumenpnp]
report_url: ""
clips: []
clips_home: "No test outputs"
draft: true
---
# Hands-Free Electronics Repair Bench (long-range)

## LumenPnP v4.2.0 · OpenPnP

**Test problem:** Study what the LumenPnP desktop pick-and-place machine gives as the first rung of a bench where Claude places, and one day replaces, parts on circuit boards, and what it costs today.

**Test date:** 2026-12-08

**Test completion date:** 2026-12-08

**Rev history:**

0.  **2026-12-08** First report, unattended catch-up

**Report status:** Draft

Evidence key: Tested (we ran it and measured it), Published (from the maker's own documentation), Assumed (our judgment, not yet checked).

## 01 Tech description

The LumenPnP, made by Opulo, is an open-source desktop pick-and-place machine: it picks tiny electronic parts (down to 0402, about 1 by 0.5 mm) off tape reels with two vacuum nozzles, checks each with a camera, and sets it on a circuit board already spread with solder paste (Published, brief 2026-12-02). It only places parts on new boards; it cannot remove one from a finished board (Published). It runs on **OpenPnP**, free desktop software whose scripts (JavaScript, Python through Jython, or Beanshell) can move the machine and run on events such as `Job.Starting`, `Job.Placement.Complete`, `Camera.AfterSettle` and `Feeder.Fault` (Published, OpenPnP scripting page read 2026-12-08). Shipping since 2022, now in version 4 (Published). The hands-free repair bench it starts toward is a long-range goal: fully automatic rework exists only in factory machines and research rigs today (Published, brief).

### How it runs

- **Where:** a physical machine on a bench, run by OpenPnP on a desktop PC beside it (Published).
- **Price today:** LumenPnP v4 $1,995; packages $2,450 (Basic), $4,990 (Standard), $7,990 (Fully Loaded); feeders in five-packs at $495 (about $99 each, $94 each at seven packs or more); feeder loading station $95; reel holder $179; "ships in under 3 weeks"; "currently shipping v4.2.0" (Published, Opulo store read 2026-12-08). The brief's "feeders from $95 each" does not match today's store, where $95 is the loading station and a feeder is about $99, sold five to a pack.
- **Licence:** hardware now under CERN-OHL-W, a weakly reciprocal open-hardware licence (changes to the design are shared back; using it in a bigger product is allowed); it was GPL v3 before (Published, Opulo licensing post). OpenPnP is free and open source (Published).
- **How Claude controls it:** only through OpenPnP's scripts, inside the desktop app; the scripting page names no outside interface (API, command line or remote control) (Published for what it says; Assumed that none exists).
- **Needs:** a PC Claude can reach (block 1), paste and a stencil, a small reflow oven, parts on reels, and a person to load boards (Published, brief).

## 02 Findings

A desk review: a physical machine can't be tested from a cloud workspace and nothing is bought (Assumed). Today's re-check moves the first-rung price up. The machine is still $1,995, but feeders are about $99 each and sold five to a pack ($495), not $95 each, so a working bench with one pack of feeders, a stencil and a small oven is about $2,600 to $2,800 before parts (Published for machine and feeders; Assumed for the rest). The cheapest bundle is $2,450. Claude's reach is unchanged: scripts inside the desktop app, no outside interface named. Nothing in the tech stops Claude; the verdict stays **Shelf**, long-range, with the rework-head trigger, and the first rung waits on block 10, block 1 and a yes to the higher figure.

**$1,995** the machine alone (Published)

**$495** per five-pack of feeders, about $99 a feeder (Published)

**0402** smallest part size it places (Published)

### Inputs the workflow must supply

- Factory files with a placement list (from a board designer such as heypcb or BuildPCB).
- Pasted boards, parts on reels loaded into feeders.
- A PC beside the machine that Claude can reach.

### Harness the Total Harness project needs to build

- OpenPnP event scripts that save each part's camera picture and report job events where Claude can read them (block 3).
- A route from a Claude chat to the PC running OpenPnP (block 1).

## 03 Experiment parameters

No hands-on test fits: the machine is physical, OpenPnP is a desktop app that needs it, and nothing is bought. Price, version and licence were re-checked at the maker's pages today.

**Test input:** none.

**The test:** none run.

**Capabilities tested:** none.

**Not tested, because:** placing parts needs the $1,995 machine and a PC beside it; the brief's test (a small board placed from an AI-made placement file) runs only on a PC with the machine connected.

**Output:** none.

**Settings:** none.

**Machines and versions:** LumenPnP v4.2.0 as sold on 2026-12-08 (Published).

**What we measured:** today's prices, version and licence.

**Side checks:** the OpenPnP scripting page, for any outside control interface (none named).

**Saved test files:** none.

## 04 Results by test environment

### Desk review (no hands-on test)

LumenPnP v4.2.0 · OpenPnP · **Verdict: Shelf**

- **Time:** not measured.
- **Cost:** $1,995 machine; about $2,600 to $2,800 for a first working bench with one feeder pack, stencil and oven (Published for machine and feeders; Assumed for the rest); $0 spent.
- **Quality:** the maker cites "millions of parts placed" (Published, brief); not checked.
- **Verdict:** Shelf.
- **Verdict note:** a physical machine with nothing bought, so a desk review only. Long-range: come back when a desktop-class rework head that removes and replaces one part with no hand steps ships for an open machine and others show it working. First rung sooner: block 10 scoped with a board worth batch assembly, block 1 beside the machine, and a yes to about $2,600 or more, not the $1,995 the brief named.

## 05 Use cases

### Now

- Nothing; no electronics bench exists (Assumed).

### Later

- Small batches of new boards placed at home, with a picture of every part as Claude's check (Assumed, from the brief).
- The far goal: a failing board goes in and a working one comes out, once a rework head exists (Assumed).

### Cannot

- Remove or replace a part on a finished board (Published).
- Spread or melt solder paste: those are a stencil step and an oven (Published).
- Be driven from a cloud session: OpenPnP runs on a desktop PC (Assumed).

## 06 Requirements check

| Requirement | Answer | Path |
|---|---|---|
| arch-renders, family-arcade, game-dev | **Not this tool's job** | None of the listed speed runs has a physical electronics step (Assumed). Shelf with a when, not Never. |

## 07 Risks and cover

- **The rework rung may never reach desktop prices.** Cover: the trigger is that event; each lower rung is useful alone (Assumed).
- **The first rung costs more than the brief said.** Cover: the yes is to the full bench figure, feeders and oven included (Published for feeders).
- **Heat and fumes at the oven and any rework head.** Cover: extraction and a person nearby (Assumed).
- **Reached only through a desktop app.** Cover: wait for block 1 (Assumed).

## 08 If adopted

- **What gets built:** the machine on a bench, OpenPnP on a reachable PC, event scripts that save each part's picture and report the job.
- **Dollars:** about $2,600 to $2,800 for a first working bench (Assumed from published prices).
- **Your hours:** about eight to assemble a kit per the maker's guide, plus calibration (Published, brief).
- **Proof of done:** one small board comes out with every part placed and a saved picture of each.

------------------------------------------------------------------------

## 09 Sources

- Discovery Brief: Hands-Free Electronics Repair Bench (long-range) - LumenPnP (lumenpnp), 2026-12-02.
- opulo.io/products/lumenpnp and opulo.io/products/feeders — prices, version, lead time, read 2026-12-08.
- Opulo, "Fewer Restrictions: Updating LumenPnP Licensing" — CERN-OHL-W, read 2026-12-08.
- github.com/openpnp/openpnp/wiki/Scripting — languages and events, read 2026-12-08.
