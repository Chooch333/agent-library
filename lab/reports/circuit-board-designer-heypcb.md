---
title: "Circuit Board Designer - heypcb"
type: rd-report
brief: heypcb
reviewed: 2026-12-08
test_date: 2026-12-08
test_completed: 2026-12-08
status: draft
tools: [heypcb]
report_url: ""
clips: []
clips_home: "/mnt/project-files/lab-outputs/circuit-board-designer-heypcb/ (the connector package's README, read not run)"
draft: true
---
# Circuit Board Designer

## heypcb · web editor with Inky, plus its MCP connector @heypcb/mcp 0.1.9

**Test problem:** Study whether Claude can drive heypcb from a chat to take one plain sentence to KiCad board files, and at what cost.

**Test date:** 2026-12-08

**Test completion date:** 2026-12-08

**Rev history:**

0.  **2026-12-08** First report, unattended catch-up

**Report status:** Draft

Evidence key: Tested (we ran it and measured it), Published (from the maker's own documentation), Assumed (our judgment, not yet checked).

## 01 Tech description

heypcb is a website where you describe a circuit board in plain English and its AI helper, Inky, draws the wiring diagram (schematic), lays out the board and makes the files a factory needs. The files are KiCad files, the free industry-standard board program, so you keep them (Published). It includes Circuit World, a library of 11,000+ open boards you can copy and change, and it can order boards made (Published, brief 2026-10-15). It is new and unproven: the company and its library launched in autumn 2026.

**What changed since the brief:** the brief found no way for Claude to drive it. Today heypcb publishes an MCP connector (a plug-in that gives Claude tools): a hosted server at `api.heypcb.ai/mcp` that claude.ai takes as a custom connector, and a local package, `@heypcb/mcp` 0.1.9 on npm, MIT licence, first published 2026-10-12 and updated 2026-12-04 (Published). Its README lists about 80 tools in two styles: "let heypcb design it" (`build_board`, `ask_inky`, `check_board`, `export`) and "let your agent design it" (`search_parts`, `add_parts`, `connect`, `move_part`, `check_board` until fab-ready) (Published; read from the downloaded package, not run).

### How it runs

- **Where:** on heypcb's servers; the local package adds work on a KiCad folder on your own computer, KiCad's own checks, and saving factory files to disk (Published).
- **Subscription cost, today:** Free $0 (a free Inky credit to try), Starter $18 a month, Pro $54, Max $180; yearly billing 10% off. "API and MCP access" is listed under every plan (Published, read 2026-12-08). The brief had Starter $20, Pro $60, Max $200 (Published then).
- **Cost to run:** seven connector tools run paid engine work at the same price as on the website (`build_board`, `ask_inky`, `answer_decision`, `check_board`, `route_board`, `place_parts`, `preview_placement`), and an `estimate` tool prices them first; the rest say they are free and are rate-limited (Published).
- **How Claude controls it:** add `https://api.heypcb.ai/mcp` as a custom connector and sign in in the browser, or run `npx -y @heypcb/mcp` with a sign-in code or a personal key (Published).
- **Needs:** a heypcb account; KiCad on a computer only for the local extras (Published).

## 02 Findings

The brief's main "cannot" no longer holds: Claude can now drive heypcb through an official connector, on every plan including Free (Published). The connector package was downloaded and read here, but not run: every tool needs a heypcb sign-in, and no account is opened without a yes (Tested for the download and reading). Prices dropped about 10% since October. The maker's own README shows Claude Code building a small USB-C board with four lights from one brief, "all 15 fab checks passed; 4 DRC warnings left" (Published; the maker's claim, not checked). Verdict stays **Shelf**: block 10 (Electronics bench) is not scoped and no speed run needs boards. When it is, heypcb is now a direct rival to Claude with KiCad rather than a website Claude can't reach, and the free plan makes a first test cost nothing.

**~80** connector tools listed, including a full board-from-a-sentence call (Published)

**$0** to try: the free plan includes the connector and one free Inky credit (Published)

**$18 / month** Starter, down from $20 in October (Published)

### Inputs the workflow must supply

- One plain sentence for the board, or a KiCad project to edit.
- A heypcb account and the connector added in Claude.
- A review of the board before ordering; the maker's terms say output is not production-ready without an engineer (Published, brief).

### Harness the Total Harness project needs to build

- A skill note: when a chat uses heypcb's `build_board`, when it designs the board itself with heypcb's parts tools, and when it uses Claude with KiCad.
- A spending guard: call `estimate` before any paid tool and stop on money.

## 03 Experiment parameters

Today's test was limited to what needs no account: re-checking price and licence, and downloading and reading the connector package to see what Claude would get.

**Test input:** `@heypcb/mcp` 0.1.9 from npm (exact published name).

**The test:** download the package into an empty folder, read its README and tool list, do not run it.

**Capabilities tested:** that the connector exists, its licence, its tool list, and which tools cost money.

**Not tested, because:** designing a board, the factory files and the KiCad round-trip all need a heypcb sign-in, and no account is opened without a yes. The package was not run, because it is under two months old and only talks to the signed-in service.

**Output:** the package README, saved.

**Settings:** none.

**Machines and versions:** the cloud workspace (Ubuntu 24.04, Node 22); `@heypcb/mcp` 0.1.9, MIT.

**What we measured:** today's prices; tool count (82 tool rows in the README tables, including local-only tools) (Tested).

**Side checks:** the package's single built file is 894 KB; it names local tools `open_kicad_project`, `upload_project`, `save_export`, `check_local` and `export_local` (Tested).

**Saved test files:** `/mnt/project-files/lab-outputs/circuit-board-designer-heypcb/heypcb-mcp-0.1.9-README.md`.

## 04 Results by test environment

### Desk review (connector package read, not run)

heypcb as served 2026-12-08 · @heypcb/mcp 0.1.9 · **Verdict: Shelf**

- **Time:** not measured; no board designed.
- **Cost:** $0 spent; plans $0 to $180 a month, paid tools priced per job (Published).
- **Quality:** unknown here; the maker's example claims a board that passed all 15 of its fab checks (Published).
- **Verdict:** Shelf.
- **Verdict note:** a desk review with the package read: designing needs a heypcb account. Come back when block 10 is scoped; then a free-plan run of the brief's soil-moisture board through the connector, beside Claude with KiCad, settles which lane leads.

## 05 Use cases

### Now

- Nothing; no board work runs (Assumed).

### Later

- A chat designs a gadget board from a sentence and saves the KiCad files and factory zip, starting from a Circuit World board where one fits (Assumed).
- Claude edits an existing KiCad project in its own folder through the local package, with KiCad's own checks (Published for the tools).

### Cannot

- Make a board without heypcb's servers and an account (Published).
- Guarantee a board is ready to order without an engineer's review (Published).

## 06 Requirements check

| Requirement | Answer | Path |
|---|---|---|
| arch-renders, family-arcade, game-dev | **Not this tool's job** | None of the listed speed runs has a circuit board (Assumed). Shelf with a when, not Never. |

## 07 Risks and cover

- **Paid engine work inside a chat.** Cover: `estimate` first; money stops (Published for the tool).
- **New company and a two-month-old connector.** Cover: the files are KiCad, so nothing is locked in (Published).
- **Circuit World boards carry each author's own licence, some non-commercial.** Cover: check before copying (Published, brief).

## 08 If adopted

- **What gets built:** the connector added in Claude and a skill note with the spending guard.
- **Dollars:** $0 to try; $18 a month Starter after that, plus board orders (Published).
- **Your hours:** about 15 minutes to open the account and add the connector (Assumed).
- **Proof of done:** one board designed from a sentence through the connector, opened in KiCad, passing its rule checks.

------------------------------------------------------------------------

## 09 Sources

- Discovery Brief: Circuit Board Designer - heypcb (heypcb), 2026-10-15.
- heypcb.ai (plans and prices, "API and MCP access"), read 2026-12-08.
- npm `@heypcb/mcp` 0.1.9 (package metadata and README), read 2026-12-08.
- heypcb-mcp listing on context7.com (connector set-up and sign-in), read 2026-12-08.
