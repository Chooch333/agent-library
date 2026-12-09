---
tool: ODS (Osmantic Deployment System)
does: "Free, open-source installer that turns one Linux, Windows or Apple Silicon machine into a private AI server in one command: it picks an open model for the hardware and starts a model server, dashboard and chat page, with add-ons for local web search, document search, voice, workflows, agents and image generation"
verdict: shelf
verdict_note: "no local model server yet"
come_back_when: "block 11 gets a machine to run on, or a job needs an open model with web search and tools around it; then a test run (a CPU-only install in lab-run can check the unattended install first)"
blocks: [11]
brief: ods
report: one-install-local-ai-server-ods
reviewed: 2026-12-09
draft: false
gives: [a local model endpoint in the common OpenAI-style format, a chat page, local web search, document search, a dashboard and command line to manage the stack]
needs_beside: [a machine with Docker and sudo (a supported graphics card or Apple Silicon for agent work; CPU-only Linux runs only a small model), a client such as a Claude Code session]
waits_on: [local-model-server]
stack_parts: [b11, s05, s06, chats]
reusable_idea: "A local model is only as useful as the services around it: install the model with its search, retrieval and tools as one stack, picked for the machine, with a health check and automatic rollback on every model change"
could_unlock: "Afterward you could have a Claude Code session stand up block 11 in one unattended step on a machine set aside for it, with the open model, its own web search and document search behind one OpenAI-style endpoint, the model pick checked against the local-ai-registry recipe for that card and the server tuned by the inference-optimisation-skill, so routine first-pass reading in the night's runs (post-reader, video-reader, collector) and search-backed jobs can move off the weekly Claude pool (b11, s05, s06, s10, local-ai-registry, inference-optimisation-skill), once block 11 has a machine with Docker and a card that holds a model the registry passes, and a test shows the installer finishes with no screen and the endpoint handles a tool call (Inferred)"
inferred: [verdict, verdict_note, come_back_when, blocks, gives, needs_beside, waits_on, stack_parts, reusable_idea, could_unlock]
---
## Verdict history
- 2026-12-09 · Shelf (no local model server yet) · Desk review, no hands-on test: installer and model catalog read, not run (sudo, system installs, no signed release); unattended switches confirmed, small models marked unfit for agent work by the maker (one-install-local-ai-server-ods report)
- 2026-12-09 · Shelf · Discovery, unattended (ods)
