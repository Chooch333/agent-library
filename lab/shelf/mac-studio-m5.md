---
tool: Mac Studio (M5 Max / M5 Ultra)
does: "Apple's 2026 desktop with up to 512 GB of memory shared by CPU and GPU and 1.2 TB/s bandwidth, sold as a home machine for running open AI models; more room for big models, long context and several agents than a 32 GB graphics card, somewhat slower per word"
verdict: shelf
verdict_note: "no local model server yet; the machine is a purchase"
come_back_when: "a test run of oMLX on a rented or borrowed M5 Mac shows which memory size block 11 needs; then Charles says yes to the price of that size ($5,499 base M5 Ultra with 96 GB, or $2,499 and up for an M5 Max)"
blocks: [11, 6]
brief: mac-studio-m5
report: local-model-machine-mac-studio-m5
reviewed: 2026-12-18
draft: false
gives: [a home machine that serves open models to agent clients, room for several agents or long context at once, a GPU for render jobs through Metal]
needs_beside: [a model server such as omlx, an agent client such as a Claude Code session on the Mac, a tunnel with a key if cloud runs must reach it]
waits_on: ["price: $5,499 one-time (base M5 Ultra, 96 GB)", local-model-server]
stack_parts: [b11, b06, s06, s10, build-chats, video-reader, post-reader, collector]
reusable_idea: "For agent work on a local model, buy memory before speed: room for several agents and long context matters more than words per second, and memory cannot be added later"
could_unlock: "Afterward you could run two or three open-model workers at once through the night on one home machine: a Claude Code session on the Mac plans and hands routine first-pass reading and builder edits to local agents (pi-coding-agent) served by omlx, the checker grades them, and you start and steer the session from the phone through claude-code-remote-control's outbound relay, so no model server is opened to the internet (b11, b06, s10, s01, build-chats, checker, omlx, pi-coding-agent, claude-code-remote-control), once Charles says yes to the price of a machine with 96 GB or more and a test shows three agents at 64K context keep a usable speed and pass the checker (Inferred)"
inferred: [verdict, verdict_note, come_back_when, blocks, gives, needs_beside, waits_on, stack_parts, reusable_idea, could_unlock]
---
## Verdict history
- 2026-12-18 · Shelf (no local model server yet; the machine is a purchase) · Tested: memory-fit calculation from three open models' published layouts across five Mac Studio sizes, plus a desk re-check of Apple's prices (local-model-machine-mac-studio-m5 report)
- 2026-12-18 · Shelf · Discovery, unattended (mac-studio-m5)
