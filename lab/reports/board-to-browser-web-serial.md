---
title: "Physical Light to Screen Handoff - Web Serial"
type: rd-report
brief: web-serial
reviewed: 2026-12-08
test_date: 2026-12-08
test_completed: 2026-12-08
status: draft
tools: [web-serial]
report_url: ""
clips: []
clips_home: "/mnt/project-files/lab-outputs/board-to-browser-web-serial/ (starter page, written and syntax-checked, not run in a browser)"
draft: true
---
# Physical Light to Screen Handoff

## Web Serial (browser standard) · with an ESP32 board

**Test problem:** Study whether a browser page can pick up a moving light from a USB board through Web Serial, which browsers allow it today, and what Claude can prepare before any board is bought.

**Test date:** 2026-12-08

**Test completion date:** 2026-12-08

**Rev history:**

0.  **2026-12-08** First report, unattended catch-up

**Report status:** Draft

Evidence key: Tested (we ran it and measured it), Published (from the maker's own documentation), Assumed (our judgment, not yet checked).

## 01 Tech description

**Web Serial** is a browser standard that lets a web page send and receive data with a device plugged in by USB (or Bluetooth) that shows up as a serial port, a simple two-way line of bytes; ESP32 boards are a common example (Published, brief 2026-12-01). The page must be served over HTTPS, and a person must click once and pick the board the first time; after that the page can reconnect to a port it was already allowed (Published). It also works inside a page's background worker, and a site's `serial` permissions setting can switch it off (Published, MDN read 2026-12-08). Shipped in Chrome since 2021; Firefox added it in May 2026.

### How it runs

- **Where:** in the browser on the computer the board is plugged into (Published).
- **Browser support today:** Chrome and Edge 89 and later on desktop; Firefox 151 and later on desktop; **Chrome for Android now supports it**, over USB and Bluetooth, from version 148 (beta April 2026; caniuse also lists Android support, at a later version number); Safari and iPhone/iPad not supported, and Apple's browser team opposes it (Published, read 2026-12-08). The brief said Android needed an add-on library; that has changed.
- **Subscription cost:** none; a browser feature (Published).
- **Cost to run:** a one-off parts buy, roughly $20 to $30 for a board, a light strip and a sensor (Assumed, from the brief; not priced today).
- **How Claude controls it:** Claude writes both halves, the board's program and the page; a person plugs in the board and clicks Connect once (Published for the click).
- **Needs:** a board on a desk, HTTPS, a supporting browser. Firefox under company-managed settings has it off by default (Published).

## 02 Findings

A desk review with a starter page written. No headless browser is installed in this workspace, and its browser downloads are switched off, so the page could not be opened to confirm the feature in a running browser; its script was only checked to parse (Tested). Today's re-check widens reach: Android phones on Chrome now get Web Serial, so a board-joined game or explainer is no longer laptop-only, though iPhones and iPads still can't (Published). The page Claude would need is small: about 2,000 characters of script cover the feature check, the one-click connect, a silent reconnect to an allowed board, reading lines from the board and carrying a falling dot on at the board's speed (Tested for size and parsing). Verdict stays **Shelf**: nothing stops Claude using it; it waits on block 10 putting a board on a desk, or a page that wants a real sensor.

**4** browser families now support it, Android Chrome newly among them (Published)

**1** click per board, the first time only (Published)

**~2,000** characters of script for the starter handoff page (Tested)

### Inputs the workflow must supply

- An ESP32 board, a short light strip and a sensor, plugged into a laptop or Android phone.
- A board program that prints one line per event, such as "END 1.5" when the light leaves the strip.
- A person's one click to allow the board.

### Harness the Total Harness project needs to build

- The starter page kept as a block-10 template, with a no-board mode for iPhones and iPads.
- A command-line loader on the PC for unattended board updates, since the port click needs a person.

## 03 Experiment parameters

We wrote the handoff page the brief describes and checked it as far as this workspace allows; browser support was re-checked at the sources.

**Test input:** the brief's handoff pattern (the board sends one message when the light reaches the end; the page carries the motion on).

**The test:** write the page; check its script parses; try to open it in a headless browser.

**Capabilities tested:** that the page's script is valid; its size.

**Not tested, because:** no headless browser is installed here and browser downloads are switched off in this workspace, so `navigator.serial` could not be checked in a running browser; the board half needs a real ESP32 and a USB port, which a cloud session doesn't have; the handoff delay, reconnect without a second click, and Chrome against Firefox all need a person's computer with a board.

**Output:** `handoff_starter.html` (feature check, Connect button, reconnect, line reader, canvas, and a `?sim=1` switch that fakes one board message).

**Settings:** 115,200 baud; 100 pixels per metre on the canvas.

**Machines and versions:** the cloud workspace (Ubuntu 24.04, Node 22 for the parse check).

**What we measured:** script parses; script length 1,991 characters (Tested).

**Side checks:** browser support re-read at caniuse, MDN and Mozilla (Published).

**Saved test files:** `/mnt/project-files/lab-outputs/board-to-browser-web-serial/handoff_starter.html`.

## 04 Results by test environment

### Desk review (starter page written, not run in a browser)

Web Serial as shipped 2026-12-08 · **Verdict: Shelf**

- **Time:** not measured; no browser or board here.
- **Cost:** $0 spent.
- **Quality:** the page's script parses (Tested); behaviour unproven.
- **Verdict:** Shelf.
- **Verdict note:** no headless browser or USB port in this workspace, so the page was written but not run. Come back when block 10 puts a board on a desk, or a kids explainer or arcade page wants a real sensor; then open the starter page with `?sim=1`, then with the board, in Chrome on the PC and on an Android phone.

## 05 Use cases

### Now

- Nothing running; the starter page is ready to try (Tested for parsing).

### Later

- Explainer pages and arcade games that react to a real button, sensor or light strip, now on Android phones as well as laptops (Published for Android support; Assumed for the use).
- Loading and reading back a board from a page at the bench (Assumed, from the brief).

### Cannot

- Pick the board with no person present the first time (Published).
- Run on iPhone or iPad (Published).
- Reach a USB port from a cloud session (Assumed).

## 06 Requirements check

| Requirement | Answer | Path |
|---|---|---|
| arch-renders | **Not this tool's job** | (Assumed) |
| family-arcade, game-dev | **Not this tool's job today** | Neither speed run has a physical piece; a board-joined game would reach laptops and Android phones, not iPhones (Published for support). Shelf with a when, not Never. |

## 07 Risks and cover

- **No iPhone or iPad.** Cover: every page keeps a no-board mode (Published for support).
- **Light glitches when the ESP32's Wi-Fi interrupts the strip.** Cover: use DMA or the SPI route, or keep Wi-Fi off (Published, brief).
- **The port click is a person's step.** Cover: a command-line loader for unattended runs (Assumed).

## 08 If adopted

- **What gets built:** the starter page as a block-10 template and one small board program.
- **Dollars:** about $20 to $30 in parts (Assumed).
- **Your hours:** about 30 minutes to plug in, load the program and click Connect (Assumed, from the brief).
- **Proof of done:** the light leaves the strip and appears on the page at matching speed, and the page logs each handoff.

------------------------------------------------------------------------

## 09 Sources

- Discovery Brief: Physical Light to Screen Handoff - Web Serial with ESP32 (web-serial), 2026-12-01.
- caniuse.com/web-serial — browser versions, read 2026-12-08.
- developer.mozilla.org Web Serial API page (updated 2026-05-26) — HTTPS, workers, permissions, read 2026-12-08.
- hacks.mozilla.org, Web Serial support in Firefox (Firefox 151, enterprise default), read 2026-12-08.
- Notebookcheck, Chrome 148 beta for Android adds Web Serial (2026-04-09), read 2026-12-08.
