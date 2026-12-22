---
tool: Claude Code power-user features (Gui Ferreira's NDC Oslo 2026 tour)
does: "Technique tour, not a new product: about 40 lesser-used Claude Code features, among them /goal (loop until a stated check passes), hooks that run tests as fixed commands, permissions.deny, a lean CLAUDE.md with rules and imports, /context, /btw, /rewind, /loop, /batch and headless claude -p"
verdict: shelf
verdict_note: "technique; only /goal, hooks and permissions.deny bear on unattended runs, and none is in use"
come_back_when: "test run: one queued night build in a cloud session under /goal with a written stop condition and a Stop hook running the checker's commands, beside the usual night-run loop"
blocks: [2, 5, 6, 19]
brief: claude-code-power-user-tour
report: night-build-loops-claude-code-power-user-tour
reviewed: 2026-12-22
draft: false
gives: [a build loop that stops on a stated check, checks run as fixed commands after edits, a deny list for secret files and commands, a measure of what loads at session start]
needs_beside: [a stop condition written into each build brief, the checker's commands as a script a hook can run, a turn or time cap on loops]
waits_on: ["the checker's commands as a script", "test run"]
stack_parts: [overnight-runner, night-builds, checker, build-chats, stack-repairer, stack-inspector, chat-protocol, agent-library, collector, post-reader, video-reader, stack-advisor, s02, s04, s07, s10, b02, b05, b06, b19]
reusable_idea: "Turn a rule Claude may skip into a command that always runs: a hook for the checks, a deny list for the secrets, a stop condition for the loop"
could_unlock: "Afterward you could have each night session check and record its own writes as it makes them: a hook before each Project State or GitHub write runs ontology-guardrails' shape check as a script and refuses a bad record before it lands, and a hook after each tool call appends one event with the night's run key, giving agent-event-ledger, ontology-guardrails and context-as-code the run point each still waits on, joining Claude Code hooks with overnight-runner, night-builds, project-state, project-state-mcp, github-mcp, rd-lab, inspector (reads the refusals and events weekly), b15, b17, s07 and s11; first the test run must show hooks fire in a Claude Code cloud session and on connector tool calls, the shape check must be packaged as a script a hook can call, and an events table must exist; hooks record tool calls, not model answers, so replay still needs those kept. Inferred."
inferred: [verdict, verdict_note, come_back_when, blocks, gives, needs_beside, waits_on, stack_parts, reusable_idea, could_unlock]
---
## Verdict history
- 2026-12-22 · Shelf (technique; only /goal, hooks and permissions.deny bear on unattended runs, and none is in use) · Tested: Claude Code 2.1.354 in the night's cloud session carries /goal, Stop/PreToolUse/PostToolUse hooks and a Stop-hook block cap; the session's own settings already run a Stop hook and a deny list; a stand-in Stop hook refused a failing check and passed a good one; night repos are not on disk, so repo-level hooks cannot load (night-build-loops-claude-code-power-user-tour report)
- 2026-12-22 · Shelf · Discovery, unattended (claude-code-power-user-tour)
