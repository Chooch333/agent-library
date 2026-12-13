---
tool: Zapier MCP + Next Gen Zaps
does: "Hosted MCP door to 30,000+ actions across 10,000+ apps, plus workflows an agent builds from chat that run on Zapier on a schedule or app event as mostly fixed code, with a model only at judgment steps and an agent that retries and proposes fixes when a step breaks"
verdict: shelf
verdict_note: "the stack's own timers and MCP doors already do the job"
come_back_when: "a chat or night job needs an app the stack has no door for, or keeping the stack's own timed jobs and their repairs becomes the bottleneck; then a free-plan test run built from a chat, and Charles's yes to $19.99/month only if adopted"
blocks: [5, 15, 19]
brief: zapier-next-gen-zaps
report: scheduled-jobs-zapier-next-gen-zaps
reviewed: 2026-12-13
draft: false
gives: [hosted scheduled and event-driven jobs, one MCP door to 10000+ apps, step-level run history with retries, proposed fixes when a step fails]
needs_beside: [a Zapier account signed in once by Charles, app logins connected once in Zapier, a chat or Claude Code session to build from]
waits_on: ["an app the stack has no door for", "price: $19.99/month"]
stack_parts: [chats, github-mcp, personal-gmail-mcp, email-watcher, stack-inspector, stack-repairer, overnight-runner, night-builds, gmail-out, s05, s10, b05, b15, b19]
reusable_idea: "Have the agent write a repeating job once as fixed code with a model call only at the one step that needs judgment, then retry and propose a fix on failure, asking before touching logins or data"
could_unlock: "Afterward you could have an event in an outside app (a reply, a new file, a calendar change) wake a parked night job at the step it waits on, with a one-action hosted Zap as the event source that the event-only wake lines lack today, joining overnight-runner, night-builds, project-state, project-state-mcp, the workshop-before-factory and agent-event-ledger rows, b03 and s10; first a free-plan test that the Zap can write the event into project-state without holding a broad key, and a yes to $19.99/month only if the job needs more steps. Inferred."
inferred: [verdict, verdict_note, come_back_when, blocks, gives, needs_beside, waits_on, stack_parts, reusable_idea, could_unlock]
---
## Verdict history
- 2026-12-13 · Shelf (the stack's own timers and MCP doors already do the job) · Tested: the Next Gen Zap code shape run locally with Zapier's MIT durable library (steps once, retry, approval stop, mid-run fix) and the SDK CLI installed with no sign-in; hosted Zap not run, needs a sign-in (scheduled-jobs-zapier-next-gen-zaps report)
- 2026-12-13 · Shelf · Discovery, unattended (zapier-next-gen-zaps)
