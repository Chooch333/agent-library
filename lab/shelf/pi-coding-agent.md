---
tool: Pi (minimal coding agent)
does: "Free, open-source agent program (MIT) that gives any AI model four tools (read, write, edit, run commands) and a system prompt of roughly 1,000 tokens; everything else is added as an extension, and it runs from a script with no screen or inside another program"
verdict: shelf
verdict_note: "free and runs with no screen; serves no speed run today, and use on a Claude plan is billed per token as extra usage"
come_back_when: "block 11 has a machine serving an open model that needs an agent to drive it, or a second check must open the real files or run with the PC off; then a test run"
blocks: [6, 11, 16, 17, 19]
brief: pi-coding-agent
report: any-model-agent-pi
reviewed: 2026-12-16
draft: false
gives: [an agent that works with open or hosted models, scripted one-shot runs, a live stream of each step a program can read, saved sessions that can be branched, a code library for building other agents]
needs_beside: ["a model (a key, a supported plan or a local model address)", a container or virtual machine to hold it in, "Node.js 22.19 or newer"]
waits_on: [b11, "a job that needs an agent on a model other than Claude"]
stack_parts: [build-chats, night-builds, checker, collector, post-reader, video-reader, github-mcp, cbrain-mcp, project-state-mcp, s05, s06, s07, s10, b06, b11, b16, b17, b19]
reusable_idea: "Start an agent with the fewest tools and the shortest instructions that do the job, add a piece only when a job proves it is needed, and put the safety boundary around the whole agent instead of in prompts that ask first"
could_unlock: "Afterward you could find out, on your own finished work, which routine checks another maker's model or a free open one gets right as often as Claude does: the same files, rules and tools each time, with only the model changed. It joins Pi with checker and its rubric, agent-plugins-standard (the checker skill in the open format) and the models the ods, omlx and inkling-2-small rows would supply (s07, b06, b11, b17). First it needs one non-Claude model it may use, a small set of finished builds with known faults, and a closed container to run in. Inferred."
inferred: [verdict, verdict_note, come_back_when, blocks, gives, needs_beside, waits_on, stack_parts, reusable_idea, could_unlock]
---
## Verdict history
- 2026-12-16 · Shelf (works from a script and its tool list holds; a failed job can still look finished, and nothing stops a loop) · Tested: about 60 scripted runs of Pi 1.10.0 with a stand-in model (tool limits, print and JSON modes on forced failures, instruction files, one of our skills, an outside tool); no real model (any-model-agent-pi report)
- 2026-12-16 · Shelf · Discovery, unattended (pi-coding-agent)
