---
title: "Circuit Board and Device Designer - BuildPCB"
type: rd-report
brief: buildpcb
reviewed: 2026-12-08
test_date: 2026-12-08
test_completed: 2026-12-08
status: draft
tools: [buildpcb]
report_url: ""
clips: []
clips_home: "No test outputs"
draft: true
---
# Circuit Board and Device Designer

## BuildPCB · Connect plans (web studio and Claude connector), checked 2026-12-08

**Test problem:** Study whether Claude, through BuildPCB's connector, can take one plain sentence to a small circuit board's factory files, firmware and printable case, and at what cost.

**Test date:** 2026-12-08

**Test completion date:** 2026-12-08

**Rev history:**

0.  **2026-12-08** First report, unattended catch-up

**Report status:** Draft

Evidence key: Tested (we ran it and measured it), Published (from the maker's own documentation), Assumed (our judgment, not yet checked).

## 01 Tech description

BuildPCB is a paid web studio where you describe a circuit board in plain words and an AI designs it: it picks real parts, draws the wiring diagram (schematic), places and routes the board, runs the electrical and layout checks, and exports the zip a board factory needs (Gerbers, drill files, parts list, pick-and-place) (Published). Higher plans also write the board's program (firmware) and design a 3D-printable case around it (Published). It can be added to Claude as a custom connector at `buildpcb.tech/mcp`, so a Claude chat does the design on BuildPCB's servers (Published, connect page read today). It is made by a small Spanish company, launched in 2026 and marked beta: new and unproven, with no outside user found showing work (Published in the brief, 2026-11-30).

### How it runs

- **Where:** on BuildPCB's servers; Claude reaches it as a custom connector (Published).
- **Subscription cost, today:** Connect Basic $19 a month (30 design hours, board and factory files), Connect Complete $43.29 a month (90 hours, adds firmware, printable case and printer layout), Connect Business $86.62 a month (180 hours, team access and priority) (Published, read 2026-12-08). Connect plans carry no BuildPCB credits; its own chat needs bought credits (Published).
- **Cost to run:** the design hours in the plan plus the Claude plan's own usage (Published).
- **How Claude controls it:** add the connector in Claude's settings, sign in to BuildPCB, press Allow; then Claude calls its tools in a chat (Published).
- **Needs:** a paid Connect plan and a BuildPCB account; a review of every design by someone with electronics experience before ordering, which the maker requires (Published).

## 02 Findings

Not run: every route needs a paid plan and an account, and this cloud workspace's network does not reach buildpcb.tech at all (the connector address was refused by the workspace's network rules before any sign-in) (Tested). Today's re-check matches the brief: the cheapest Claude route is still $19 a month, and the firmware and printable case need the $43.29 plan (Published). The maker still says AI-made designs must be reviewed before ordering (Published). Nothing found today changes the verdict: **Shelf**, waiting on block 10 (Electronics bench), block 9 (printer kit) and a yes to the monthly figure.

**$19 / month** cheapest Claude route, boards and factory files only (Published)

**$43.29 / month** the plan that adds firmware and a printable case (Published)

**0** hands-on runs possible here: paid plan, account, and the host is outside this workspace's network (Tested)

### Inputs the workflow must supply

- One plain sentence describing the board (microcontroller, connectors, lights, sensors).
- A person with electronics experience to review the design before any order.
- A board factory account (block 14) to turn the zip into boards.

### Harness the Total Harness project needs to build

- The custom connector added in Claude, and a short skill note on when a chat uses BuildPCB rather than heypcb or Claude with KiCad.
- A file check that runs the factory zip through a free Gerber viewer or a board house's file check before anything is ordered.

## 03 Experiment parameters

No hands-on test was possible, so this is a desk review: price and terms re-checked at the maker's page today, the rest carried from the brief.

**Test input:** the brief's test sentence (a small board with one microcontroller, USB-C and one LED).

**The test:** none run.

**Capabilities tested:** whether this workspace can reach the connector address (it cannot).

**Not tested, because:** designing a board, the factory zip, the firmware build and the printable case all need a paid Connect plan and a BuildPCB account, and nothing is bought or signed up for without a yes. The host is also refused by this workspace's network rules.

**Output:** none.

**Settings:** none.

**Machines and versions:** the cloud workspace (Ubuntu 24.04); BuildPCB as served on 2026-12-08.

**What we measured:** today's plan prices and what each includes.

**Side checks:** the connect page still asks for a review before ordering.

**Saved test files:** none.

## 04 Results by test environment

### Desk review (no hands-on test)

Connect plans · maker's page read 2026-12-08 · **Verdict: Shelf**

- **Time:** not measured; no run.
- **Cost:** $19 to $86.62 a month (Published); $0 spent.
- **Quality:** unknown; the maker's own claims only, and its own warning to review every design (Published).
- **Verdict:** Shelf.
- **Verdict note:** a desk review is all that fits: the only routes need a paid plan and an account, and the host is outside this workspace's network. Come back when block 10 is scoped, block 9 is in place, and the $19 (or $43.29) monthly figure gets a yes; then run the brief's one-sentence board and compare it with heypcb and Claude with KiCad.

## 05 Use cases

### Now

- Nothing; no board work runs (Assumed).

### Later

- One sentence in a chat gives a small gadget's first draft: factory files, firmware and a case to print, once blocks 9, 10 and 14 exist (Assumed, from the brief).

### Cannot

- Check a board for real, or certify anything with mains power, radio or batteries (Published).
- Run without the maker's servers: the design work happens only there (Published).

## 06 Requirements check

| Requirement | Answer | Path |
|---|---|---|
| arch-renders, family-arcade, game-dev | **Not this tool's job** | None of the listed speed runs has a circuit board (Assumed). Shelf with a when, not Never. |

## 07 Risks and cover

- **Monthly cost and Claude usage.** Cover: nothing is bought; the when is a yes to the figure (Published).
- **AI-made boards can be wrong or unsafe.** Cover: review before ordering, then one or two prototypes first (Published).
- **Design work only on their servers.** Cover: the outputs are standard factory files you own (Published).
- **Small new company.** Cover: keep the KiCad lane alive so nothing depends on one vendor (Assumed).

## 08 If adopted

- **What gets built:** the custom connector in Claude and a one-page skill note; a file check before any order.
- **Dollars:** $19 a month for boards, $43.29 a month with firmware and case (Published).
- **Your hours:** about 10 minutes to subscribe and add the connector (Assumed).
- **Proof of done:** a chat designs the brief's small board and its factory zip passes a board house's file check.

------------------------------------------------------------------------

## 09 Sources

- Discovery Brief: Circuit Board and Device Designer - BuildPCB (buildpcb), 2026-11-30.
- buildpcb.tech/connect-plan.html — plans, prices, connector steps and review warning, read 2026-12-08.
- lab/shelf/heypcb.md (the other board designer on the shelf).
