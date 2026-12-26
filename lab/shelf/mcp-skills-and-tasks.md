---
tool: MCP 2026-07-28 with Skills over MCP and Tasks
does: "The current version of the open standard behind Claude's connectors: each request stands alone, and two extensions let a server deliver skills (instructions plus files) beside its tools and run long jobs that report back when done"
verdict: shelf
verdict_note: "live in Claude; the stack's own servers need a version upgrade first, and served skills do not load in scheduled runs"
come_back_when: "test run: a separate deployed copy of one stack server on the 2026-07-28 version, added as a connector, has one skill load unprompted in a new chat and one three-minute job report back unprompted, while an older client still lists every tool"
blocks: [3, 4, 16]
brief: mcp-skills-and-tasks
report: ""
reviewed: 2026-12-26
draft: false
gives: [working rules delivered by the connection itself, long jobs that report back when done, a question asked in the middle of a job]
needs_beside: [an MCP server on the 2026-07-28 version, skills in the standard format with a name and description, a chat or a person-started Claude Code session to load them]
waits_on: ["test run"]
stack_parts: [project-state-mcp, cbrain-mcp, github-mcp, supabase, chats, build-chats, agent-library, overnight-runner, night-builds, s02, s03, s10, b03, b04, b16]
reusable_idea: "Ship the instructions for a tool with the tool, so whoever connects gets the current rules without fetching them, and answer a long job with a job number instead of making the caller wait"
could_unlock: "Afterward you could start a long scripted job from a chat, close it, and come back to the finished result or the one question it is waiting on, with your answer resuming the job at that step: a task from project-state-mcp carries the job number and the question, and the dbos row holds the parked step in supabase (chats, s03, s10, b03, b04), once one scripted job is split into code steps, the server is on the 2026-07-28 version, and a real chat is shown to pass the answer back; scheduled runs cannot answer, so their stops need another route (Inferred)"
inferred: [verdict, verdict_note, come_back_when, blocks, gives, needs_beside, waits_on, stack_parts, reusable_idea, could_unlock]
---
## Verdict history
- 2026-12-26 · Shelf · Discovery, unattended (mcp-skills-and-tasks)
