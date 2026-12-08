---
tool: Web Serial (board-to-browser bridge)
does: "Open web standard that lets a browser page read and write a USB-connected board such as an ESP32, so lights or sensors on a desk and a picture on screen act as one"
verdict: shelf
verdict_note: "no electronics kit in the stack yet; the page side is ready"
come_back_when: "Block 10 (Electronics bench) is scoped with a board and light strip on the desk, or a kids-ed or arcade page wants a real sensor; then a test run"
blocks: [10]
brief: web-serial
report: board-to-browser-web-serial
reviewed: 2026-12-08
draft: false
gives: [live data from a board into a web page, commands from a web page to a board, board firmware installed from a browser]
needs_beside: [a USB board such as an ESP32, desktop Chrome Edge or Firefox, one click to allow the port, a program on the board]
waits_on: [electronics-bench]
stack_parts: [family-arcade, kids-ed, family-players, s08, s09, b10]
reusable_idea: "Hand a moving thing from a physical light strip to a web page at the same speed with one message over USB, so the two read as one scene"
could_unlock: "Afterward you could plug a cheap USB board into a laptop and have a kids-ed explainer or a family-arcade game react live to a real sensor, button or light strip (family-players, s09), and with buildpcb or heypcb load and read back a board designed from a sentence straight from a page (s08, s09), once b10 puts a board on the desk and someone, or a PC run on b01, makes the one port click; phones and iPads need the Wi-Fi route instead (Inferred)"
inferred: [verdict, verdict_note, come_back_when, blocks, gives, needs_beside, waits_on, stack_parts, reusable_idea, could_unlock]
---
## Verdict history
- 2026-12-08 · Shelf (no board on a desk yet) · Desk review, no hands-on test: starter page written and syntax-checked, no headless browser here; Chrome for Android now supports it (board-to-browser-web-serial report)
- 2026-12-01 · Shelf · Discovery, unattended (web-serial)
