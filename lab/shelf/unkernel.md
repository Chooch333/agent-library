---
tool: unkernel
does: "The real Linux kernel compiled to WebAssembly: boots Alpine or Debian in a browser tab or in Node in under a second, runs unmodified arm64 Linux programs, and has an SDK to run commands, read the screen and save a running machine"
verdict: shelf
verdict_note: "nothing running needs a Linux machine inside a page yet"
come_back_when: "A kids-ed explainer or an artifact page wants a live Linux shell and family-players run a JSPI browser (iOS/iPadOS 27, Chrome or Edge 137+), or b10 has a board on the desk (web-serial's when); then a test run booting Alpine from the npm package in Node and in a page"
blocks: [10, 20]
brief: unkernel
report: linux-in-page-unkernel
reviewed: 2026-12-08
draft: false
gives: [a Linux machine inside a web page, a scripted throwaway Linux machine in Node, command output and screen frames to a script, Linux board tools over Web Serial and WebUSB from a page]
needs_beside: [a browser with JSPI (Chrome or Edge 137+, Firefox 153+, Safari 27+) or Node 24+, a Wisp proxy for network in a page, a static host for the kernel and distro images]
waits_on: ["a kids-ed or artifact page that wants a live shell", "family-players on a JSPI browser", b10]
stack_parts: [kids-ed, family-arcade, family-players, chats, s06, s07, b10, b20]
reusable_idea: "Run the real kernel as compiled code and emulate only the programs, so you keep exact Linux behaviour while staying close to native speed"
could_unlock: "A live Linux shell in a kids-ed explainer whose steps night-builds re-runs headless in Node through the same SDK as its check (sael-explainer-format, b17); with web-serial and buildpcb, flash and test a b10 board from a page with nothing installed, once b10 has a board and family-players run a JSPI browser (Inferred)"
inferred: [verdict, verdict_note, come_back_when, blocks, gives, needs_beside, waits_on, stack_parts, reusable_idea, could_unlock]
---
## Verdict history
- 2026-12-08 · Shelf (Node half proven; nothing running needs it yet) · Tested: npm package booted Alpine in 1.4 s from the command line and ran scripted commands through the SDK in Node 24; browser page not tried (linux-in-page-unkernel report)
- 2026-12-02 · Shelf · Discovery, unattended (unkernel)
- 2026-12-02 · Shelf · Discovery, unattended (unkernel)
