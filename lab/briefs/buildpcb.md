---
title: "Circuit Board and Device Designer - BuildPCB"
type: discovery-brief
mode: unattended
discovered: 2026-11-30
tools: [buildpcb]
brief_url: ""
draft: false
---
# Circuit Board and Device Designer - BuildPCB

Discovery Brief · 2026-11-30 · written unattended by the night's first look (no chat, no questions)

From a shared Instagram post by @buildpcb, a video post read from its caption only: this brief never describes what the video shows. Sources: the maker's own pages at buildpcb.tech, read today. Tags: Published = checked at the maker's site today. Assumed = our judgment. Inferred = Claude's own answer to a question it would normally ask Charles. Nothing here is tested.

**Verdict · Shelf.** Come back when: **Charles says yes to the figure** (the Claude route starts at $19 a month), **once block 10, the Electronics bench, is being scoped** and b09 is in place. Price is not a Never fact; nothing in the tech itself stops Claude from using it.

## What it is

A paid web studio where you describe a circuit board in plain words and an AI designs all of it: picks real in-stock parts, draws the wiring diagram (schematic), places and routes the board, runs the electrical and layout checks, and exports the zip a board factory needs (Gerbers, drill files, parts list, pick-and-place). (Published) It also writes the board's program (firmware for its real pins) and designs a 3D-printable case around the parts. (Published) Its top plan claims whole devices from one description: every board, the printed parts, motors and screws, and the shopping list. (Published; the maker's claim)

Made by SMART GLOBAL PROJECTION, S.L., Spain; launched 2026; marked beta. (Published) The maker says every design must be reviewed by someone with electronics experience before it is ordered. (Published)

**The part that matters for us:** it can be added to Claude as a custom connector (`buildpcb.tech/mcp`), so Claude in a chat designs the board on BuildPCB's servers, on the Claude plan, with no BuildPCB credits. (Published) That needs a paid "Connect" plan: $19, $43.29 or $86.62 a month, with 30, 90 or 180 design hours a month on their servers. (Published)

## Verdict by tool

| Tool | Verdict | Come back when |
|---|---|---|
| BuildPCB (Connect, through a Claude connector) | Shelf | Charles's yes to $19 a month, once block 10 is scoped and b09 is in place |

## Where it fits

- Harness steps: s06 Make on screen (the board, firmware and case are made in its studio) and s08 Make physical (the factory zip and the printed case); s09, the real check, once b10 can load a board and read it back. (Assumed)
- Blocks: b10 Electronics bench; b14 Fabrication and parts accounts (orders go to a board factory); b09 Printer kit (the case comes as 3MF, STL or STEP); b07 Geometry stack, a later step that fits the case into a bigger printed body. (Assumed)
- Stack parts: `chats` — it would be one more door a chat has, beside the doors listed today. (Assumed)
- It would replace: the blank-page part of designing a board, its firmware and its case. It would not replace the review before ordering, which the maker itself requires. (Published for the review)

## What we could use it for

- **Now:** nothing in the active work; no active speed run involves circuit boards. (Assumed)
- **Later:** one sentence in a chat gives a small gadget's whole first draft: factory files for a board maker (b14), firmware for the board (b10) and a case to print (b09). That would cover s06 to s08 for gadgets, which nothing does today. Two steps on: the case comes out as STEP, so the Geometry stack (b07) could fit the board into a bigger printed body, which is the start of a drone or robot. Neither step can be checked for real until b10's board loading and read-back exist (s09); the maker itself requires an electronics review before ordering. What would have to change first: b10 is scoped, b09 is in place, and the price gets a yes. The whole-device top plan is the maker's claim, and no user has shown it working. (Inferred; Tech Scout, seated after the first look)
- **Cannot:** check a board for real (no hands, no meter); certify anything with mains, radio or batteries, which the maker says still needs an engineer. (Published)

**Use-case answers, Inferred** (unattended mode asks no one): (1) Who would use it: Claude in a chat, through the connector, not a person in the studio. (2) Which job: the first draft of a board plus firmware and case for block 10. (3) Worth paying for now: no, nothing waits on it today.

## What we checked

The saved post (caption only); the maker's home page, Connect page, about page, terms and manual, read today with the free page reader; two other addresses for the name answered nothing (one invalid, one 404). One built-in web search for the maker and one for users' work. Tech Scout was seated afterward by the night session (full mode) and wrote `could_unlock` and "Later" above, both Inferred.

## What else does this job

- **heypcb** (on the lab shelf, Shelf): plain English to KiCad files, plus an open-board library. (Published in its own brief, 2026-10-15)
- **Claude with KiCad**, the free board program, through a KiCad connector: the lead lane for block 10 in the heypcb brief. (Assumed; several such connectors turned up in today's search, none opened)
- What Claude does today without it: nothing; no board work is running.

BuildPCB differs from both by adding firmware and a printed case in the same run, and by being reachable from Claude as a connector. (Published for the features; Assumed for the comparison)

## What others are building with it

Searched once with built-in web search; found no one outside the maker showing work with it. Every example on its pages is the maker's own, so none is listed here.

## Requirements check

It serves no listed speed run (arch renders, family arcade, game dev): not this tool's job. That is a reason for Shelf with a when, never Never. (Assumed)

## Risks and cover

- Money: every route is a paid plan, and the Claude route also uses the Claude plan's limits ("Max is the comfortable choice if you design every day"). Cover: nothing is bought; the when is Charles's yes. (Published)
- Beta, AI-made boards: the maker says designs can contain errors or unsafe choices and must be reviewed. Cover: order one or two prototypes first, as its manual says. (Published)
- Lock-in: the output is standard factory files and you own your designs, but the design work runs only on its servers. (Published)
- One small company, launched this year. (Published; risk Assumed)

## If adopted

What gets built: one custom connector in Claude (Charles's click, after his yes to the plan) and one short skill note on when a chat uses it. Dollars: $19 a month and up. His hours: about ten minutes to subscribe and add the connector. Proof of done: a chat designs one small board and the factory zip appears in the studio.

## Test run, if we do one

The one test problem: a small board with one microcontroller, USB-C and one LED, designed by Claude through the connector. Input: that one sentence. Variants worth comparing: BuildPCB's Claude route against Claude with KiCad. Questions only a test can settle: does the factory zip pass a board factory's file check; how many design hours a small board takes; does the firmware build. Run place: the chat workspace (it is a connector; nothing to install).

## Sources

- buildpcb.tech (home), buildpcb.tech/connect-plan.html, buildpcb.tech/about.html, buildpcb.tech/terms.html, buildpcb.tech/manual.html — read 2026-11-30
- The shared Instagram post's caption, saved by the Post Reader
- lab/briefs/heypcb.md
