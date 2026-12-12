---
tool: eve (Vercel's agent framework)
does: "Vercel's open-source TypeScript framework (Apache-2.0, 1.0 since November 2026) where an agent is a folder of files (instructions, tools, skills, connections, subagents, channels, schedules) and the framework supplies durable sessions, a sandbox, approvals that wait without running, tracing and evals; deploys to Vercel or self-hosts"
verdict: shelf
verdict_note: "free framework; serves no speed run today, and deployed agents bill model use outside the Claude subscription"
come_back_when: "block 4 (stop inbox with phone alert) is being built, or a second always-on agent is planned beside today's Vercel functions; then a test run in the chat workspace with a mock model (an approval that waits, a restart, a trace), before any spend on model use"
blocks: [3, 4, 6, 15, 17]
brief: vercel-eve
report: ""
reviewed: 2026-12-12
draft: false
gives: [an always-on agent with durable sessions, approvals that wait for a person without running, one agent on many chat channels, scheduled agent runs, a trace of every model and tool call, scored evals as a deploy gate]
needs_beside: [a Vercel project or a self-hosted Postgres or Redis session store, model access by key or provider credits, Node.js 24, a channel sign-in per chat app]
waits_on: [b04, "model access for agents outside the Claude subscription"]
stack_parts: [vercel, email-watcher, email-approval-gate, archivist, stack-inspector, cbrain-mcp, project-state-mcp, github-mcp, night-builds, overnight-runner, s03, s10, b03, b04, b06, b15, b17]
reusable_idea: "An agent is a folder of one-job files (a tool, a skill, a channel, a schedule each), and many agents sit behind one front door that routes each ask, so the fleet reads like one agent"
could_unlock: "Afterward you could walk away from a night build that stops on a question and still have it finish: the stop reaches the phone as a message with Approve and Change, the answer wakes the parked job, and the next night picks it up at that step instead of the stop sitting unseen, joining eve's paused-until-approved sessions (no compute while waiting) with overnight-runner and night-builds (where stops are filed), project-state and project-state-mcp (where the stop and night-run step 6c's event-only wake lines live; eve's approval becomes the event nothing fires today), vercel (where the small eve agent would run), b04, b03, s03 and s10; first a mock-model test run, then a yes to its per-stop model cost (outside the subscription) and the clicks only the person can make (channel sign-in, model key). Inferred."
inferred: [verdict, verdict_note, come_back_when, blocks, gives, needs_beside, waits_on, stack_parts, reusable_idea, could_unlock]
---
## Verdict history
- 2026-12-12 · Shelf · Discovery, unattended (vercel-eve)
