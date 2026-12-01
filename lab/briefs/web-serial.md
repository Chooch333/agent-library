---
title: "Physical Light to Screen Handoff - Web Serial with ESP32"
type: discovery-brief
mode: unattended
discovered: 2026-12-01
tools: [web-serial]
brief_url: ""
draft: false
---
# Physical Light to Screen Handoff - Web Serial with ESP32

Discovery Brief · 2026-12-01 · written unattended by the night's first look (no chat, no questions)

From a shared Instagram post, a video post read from its caption only: this brief never describes what the video shows. The caption names the parts (an ESP32 board, a 49-light WS2812 strip, an IR sensor, ESP-IDF, an HTML canvas page joined over Web Serial) but shares no code or repo. So "the tech" here is the joining piece with its own maker sources: **Web Serial**, the browser standard that lets a web page talk to a board plugged in by USB. Tags: Published = from the maker's own documentation or another source checked today. Assumed = our judgment. Inferred = Claude's own answer to a question it would normally ask Charles. Nothing here is tested.

**Verdict · Shelf.** Come back when: **block 10, the Electronics bench, is scoped with a board and light strip on the desk, or a kids-ed or arcade page wants a real sensor**; the next step then is a test run. Nothing in the tech itself stops Claude using it: Claude writes both halves (the board's program and the page), and a person clicks once to let the page reach the board.

## What it is

- **Web Serial** lets a web page send and receive data with a device plugged in by USB (or Bluetooth) that shows up as a "serial port", a simple two-way, byte-by-byte line. ESP32 boards, micro:bits, 3D printers and USB power meters are named examples. (Published: Chrome docs, MDN, Mozilla)
- **The pattern in the post:** the board runs the light's motion itself (gravity and bounce worked out on the board, no pre-made animation). When the light reaches the last LED, the board sends one message up the USB cable, and the page picks up the moving thing at the same speed and carries it on screen. The caption calls that "the whole trick". (Published: post caption)
- **ESP-IDF** is the ESP32 maker's own programming kit. Its `led_strip` add-on drives WS2812-type lights (one data wire, each light set separately): version 3.1.1. (Published: Espressif component page)

## Verdict by tool

| Tool | Verdict | Come back when |
|---|---|---|
| Web Serial (board-to-browser bridge) | Shelf | Block 10 (Electronics bench) is scoped with a board and light strip on the desk, or a kids-ed or arcade page wants a real sensor; then a test run |

## Where it fits

- Harness steps: s08 Make physical (the board and lights do the physical part) and s09 Check for real (a board can report sensor readings back into a page). (Assumed)
- Blocks: b10 Electronics bench. Web Serial is also how some browser tools install a board's program with no installer, which b10 could use. (Assumed for the fit)
- Stack parts: `family-arcade` and `kids-ed` (browser pages that could pick up a moving thing from a physical strip, or react to a sensor), `family-players` (the devices; laptops only, see Cannot). (Assumed)
- It would replace: nothing that runs today. No part of the stack talks to a board. (Assumed)

## What we could use it for

- **Now (Inferred):** nothing running. The page side is ready (the kids-ed and arcade sites are served over HTTPS, which Web Serial needs); only a board is missing.
- **Later (Inferred, Tech Scout):** Explore pages and arcade games that read a real sensor or button through a board plugged into a laptop, and loading and reading back b10 boards from a page as the person-at-the-desk route, beside a command-line loader for unattended runs.
- **Cannot:** run with no person present the first time, because a page can only open the port list after a click, and the person picks the board; after that, the page can reconnect to a port it was already allowed (Published: spec, Chrome docs). A cloud session cannot reach USB at all (Assumed). It also cannot run on iPhone or iPad: support is desktop Chrome and Edge since Chrome 89, and desktop Firefox since version 151 (May 2026); Android needs an add-on library (Published). Pages must be served over HTTPS (Published: MDN).

**Use-case answers, Inferred** (unattended mode asks no one): (1) Who would use it: Claude writes the board program and the page; a person plugs the board in and clicks Connect once. (2) Which job: joining a physical light or sensor to a browser page, first as a b10 bench check, later as a physical piece for a browser game or explainer. (3) Worth buying parts for now: no, nothing waits on it today.

## What we checked

The saved post (caption only; no maker page, repo or code for the post's build). Read today: Chrome's Web Serial guide (launched in Chrome 89, 2021), the Web Serial spec (page dated 2026-10-19), MDN's Web Serial page (updated 2026-05-26), Mozilla's Firefox 151 announcement (2026-05-21), Espressif's `led_strip` component page, and three outside examples (below). Two built-in web searches: one for the post's maker (no site or repo found), one for user work. Web Serial has shipped in Chrome since 2021; Firefox added it this year. Tech Scout was seated on this brief the same night and filled "Later" and `could_unlock`.

## What else does this job

- **Wi-Fi instead of USB:** the ESP32 hosts its own small web page, or talks to one over a live web link (a WebSocket). This also reaches phones and tablets, which Web Serial does not. (Assumed)
- **WebUSB and WebHID**, sibling browser standards for raw USB devices and for keyboard- or gamepad-type devices. (Published: MDN)
- **A desktop helper app** between the page and the board, the older route Chrome's guide describes. (Published)
- What Claude does today without it: nothing; no board work runs.

## What others are building with it

1. **Fab Academy 2026 (INPHB lab):** an ESP32 driving LEDs from a browser dashboard over Web Serial, with each light's on/off state sent back and shown live on the page. Shown working: yes, results, code and fixed problems on the page. https://fabacademy.org/2026/labs/inphb/students/prisca-brou/assignments/week14/ (Published)
2. **web-serial-led-matrix on GitHub:** a browser drawing canvas mirrored live onto an 8×8 LED grid on an Arduino over Web Serial (MIT licence). Date not shown; likely 2020–21 (Assumed). Shown working: described in the README; not seen. https://github.com/UnJavaScripter/web-serial-led-matrix (Published)
3. **NYU ITP physical computing lab:** a p5.js sketch sends data to a microcontroller through the p5.webserial library, taught as a class lab. Shown working: step-by-step lab with wiring figures. https://itp.nyu.edu/physcomp/?p=9586 (Published)

## Requirements check

- arch-renders: not this tool's job. (Assumed)
- family-arcade and game-dev: not this tool's job today. The games are played on phones, tablets and laptops, and neither speed run has a physical piece. A board-joined game would only reach laptops. (Assumed)

Serving no listed speed run is a reason for Shelf with a when, never Never.

## Risks and cover

- **Browser reach:** desktop only; no iPhone or iPad. Cover: any game or page that uses it keeps a no-board mode, or the Wi-Fi route is tested beside it. (Published for support; Assumed for cover)
- **Light glitches:** Espressif warns that the RMT way of driving the strip can show wrong colours when Wi-Fi interrupts it, unless DMA is on. Cover: use DMA, or the SPI route, or keep Wi-Fi off in the USB version. (Published)
- **Work computers:** Firefox's enterprise settings turn Web Serial off by default. (Published)
- **The port click is a person's step:** an unattended Claude run cannot pick the port. Cover: keep a command-line loader on the PC as the unattended route. (Assumed)
- **Money:** a board, a strip and a sensor have to be bought. Nothing is bought until Charles says yes. (Assumed)

## If adopted

What gets built: one small board program (light motion plus a "reached the end" message) and one browser page that listens and carries the motion on, kept as a b10 starter. Dollars: a one-off parts buy, roughly $20–30 for an ESP32 board, a short WS2812 strip and an IR sensor (Assumed; not priced today). His hours: about 30 minutes to plug in, install the program and click Connect (Assumed). Proof of done: the light leaves the strip and appears on the page at matching speed, and the page logs each handoff.

## Test run, if we do one

- The one test problem: the post's handoff. A light falls down a short strip and continues on a browser page.
- Input: the caption's parts list (ESP32, WS2812 strip, IR sensor, ESP-IDF, canvas page).
- Variants worth comparing: Web Serial over USB, against the ESP32 talking to the page over Wi-Fi with a WebSocket.
- Questions only a test can settle: the handoff delay in milliseconds; whether a page served from the arcade's site reconnects without a second click; Chrome against Firefox; whether a three.js page can pick up the motion as smoothly as a plain canvas.
- Run place: Charles's PC, only with a folder already connected in that chat and the board plugged into it. The chat workspace cannot reach a USB port.

## Sources

- The shared Instagram post's caption, saved by the Post Reader
- developer.chrome.com/docs/capabilities/serial — read 2026-12-01
- wicg.github.io/serial — read 2026-12-01
- developer.mozilla.org/en-US/docs/Web/API/Web_Serial_API — read 2026-12-01
- hacks.mozilla.org/2026/05/web-serial-support-in-firefox — read 2026-12-01
- components.espressif.com/components/espressif/led_strip — read 2026-12-01
- fabacademy.org/2026/labs/inphb/students/prisca-brou/assignments/week14 — read 2026-12-01
- github.com/UnJavaScripter/web-serial-led-matrix — read 2026-12-01
- itp.nyu.edu/physcomp/?p=9586 — read 2026-12-01
