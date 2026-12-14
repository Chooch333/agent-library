---
tool: oMLX
does: "Free, open-source model server for Apple Silicon Macs that keeps a model's memory of earlier conversation on RAM and SSD, so long coding-agent sessions do not reread their whole history every turn; speaks the OpenAI and Anthropic formats, so Claude Code and other agents can point at it"
verdict: shelf
verdict_note: "no Mac in the stack; no local model server yet"
come_back_when: "an Apple Silicon Mac (32 GB or more) is set aside for block 11, or a job needs an open model in long tool-calling sessions on a Mac; then a test run"
blocks: [11]
brief: omlx
report: local-agent-server-mac-omlx
reviewed: 2026-12-14
draft: false
gives: [a local model endpoint in OpenAI and Anthropic formats, a prefix cache that survives restarts, an admin dashboard with cache and speed readouts, a one-click benchmark]
needs_beside: [an Apple Silicon Mac on macOS 15 or later with memory sized to the model, an agent client such as a Claude Code session]
waits_on: [an Apple Silicon Mac for block 11, local-model-server]
stack_parts: [b11, b06, s06, s10, build-chats, checker]
reusable_idea: "An agent's prompt is nearly the same every turn, so keep the model's work on the shared start (on disk if RAM runs out) and keep system prompts and tool lists in a fixed order so that work can be reused"
could_unlock: "Afterward you could have a Claude Code session on an Apple Silicon Mac do the long, routine half of a build (file edits, test reruns, first-pass reading) on an open model through oMLX's Anthropic-format endpoint with no translation proxy, while Claude plans the work and the checker grades it, so a 30-turn loop uses none of the weekly Claude pool and the wait stays flat each turn: a local builder under the b06 planner-builder-checker split (b11, b06, s10, build-chats, checker), once block 11 has an Apple Silicon Mac with 32 GB or more, bought or rented as a cloud Mac (b20), and a test shows the wait stays flat over 30 turns and the open model's edits pass the checker (Inferred)"
inferred: [could_unlock, verdict, verdict_note, come_back_when, blocks, gives, needs_beside, waits_on, stack_parts, reusable_idea]
---
## Verdict history
- 2026-12-14 · Shelf (no Mac in the stack; no local model server yet) · Tested: simulated its published prefix cache over a 30-turn agent session (own script; fixed prompt start reads 97% less, a per-turn note near the top or a reordered tool list re-reads 82–88%); desk re-check of version, licence and install (local-agent-server-mac-omlx report)
- 2026-12-14 · Shelf · Discovery, unattended (omlx)
