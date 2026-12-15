---
tool: Zeta (event-driven agent runtime)
does: "Open-source runtime (Apache-2.0) where each agent is one Markdown file that wakes on events or a schedule, hands work on through shape-checked events, and leaves a log linking every event to its cause plus an exact, replayable record of each prompt"
verdict: shelf
verdict_note: "free and runs with no screen; serves no speed run today, and has no built-in route to the Claude subscription"
come_back_when: "block 11 has an always-on machine with an open model, or a background job must keep its files off outside services; then a two-agent test run on scratch storage, where an event wakes the first agent, a malformed handoff is refused, a hard kill mid-run loses and repeats nothing, and a stored prompt replays as verified"
blocks: [3, 4, 6, 11, 15]
brief: zeta
report: ""
reviewed: 2026-12-15
draft: false
gives: [agents that wake on an event or schedule, shape-checked handoffs between agents, a log linking each event to its cause, piece-by-piece prompt comparison, replay of a stored prompt on another model, phone alerts through Pushover or Telegram]
needs_beside: [an always-on host or a timer with lasting storage, a Codex login or an OpenAI-style model address, a written shape per event type]
waits_on: [b11, "a test run with a stand-in model"]
stack_parts: [overnight-runner, night-builds, collector, video-reader, post-reader, email-watcher, yt-relay, shared-posts, stack-inspector, project-state, checker, inspector, rd-lab, s03, s07, s10, s11, b03, b04, b06, b11, b15]
reusable_idea: "Have each agent declare the events it accepts and returns, refuse any handoff of the wrong shape, and store every prompt as a list of fingerprinted pieces so a bad run traces to the one piece that changed"
could_unlock: ""
inferred: [verdict, verdict_note, come_back_when, blocks, gives, needs_beside, waits_on, stack_parts, reusable_idea]
---
## Verdict history
- 2026-12-15 · Shelf · Discovery, unattended (zeta)
