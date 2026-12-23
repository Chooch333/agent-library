---
tool: Prime Agent (Prime Intellect)
does: "Free, open-source (MIT) agent program, a Rust port of Pi, that works through a Python session that stays open, starts child agents from code, keeps running in the background with goals, heartbeats, schedules and budgeted autonomous runs, and refines its own extra instructions, memories and skills with /refine (never its base instructions, with roll-back)"
verdict: shelf
verdict_note: "runs with no screen and is free; today's Claude Code cloud tasks cover most of it, it serves no speed run, and it is not a sandbox"
come_back_when: "a night job must keep working across several wake-ups with its own helper agents and budgets beyond what a Claude Code cloud task holds, and a lasting machine exists to host its background service (b20); then a test run on one fixed task with /refine on and off, with a stand-in model unless a model figure gets a yes"
blocks: [3, 6, 11, 16, 17, 20]
brief: prime-agent
report: self-improving-long-run-agent-prime-agent
reviewed: 2026-12-23
draft: false
gives: [an unattended agent that survives a closed terminal, child agents started from code, scheduled and heartbeat wake-ups, goals that persist across turns, budgeted autonomous runs with quality gates, kept lessons from /refine with roll-back snapshots, scripted one-shot runs]
needs_beside: ["a model (Prime Inference, an API key, or a Copilot or xAI login; it also offers a Claude Pro/Max login, but Anthropic's terms do not permit that in other developers' programs)", a disposable machine or container to hold it in, a lasting run place for its background service, an outside check of results]
waits_on: [b20, "a job that needs multi-day unattended runs beyond Claude Code cloud tasks", "model access outside the Claude subscription"]
stack_parts: [overnight-runner, night-builds, build-chats, checker, agent-library, inspector-repairer, project-state, project-state-mcp, github-mcp, s04, s10, s11, b03, b06, b11, b16, b17, b20]
reusable_idea: "Let an agent keep its own lessons only as small, evidence-backed edits to extra instructions and memories, never to its base instructions, with a snapshot before each edit so any lesson can be rolled back"
could_unlock: "Afterward you could let the weekly expert and skill folds change Claude-written lines without a person checking each one: each fold edits only the extra layer (Lens lines, lens-notes, skill notes), never Charles's Our way lines, takes a snapshot first, and rolls itself back when that expert's private fixed set scores worse after the fold, joining Prime Agent's /refine pattern with expert-ce and inspector-repairer (the folds), agent-library, claude-dreaming (finds the recurring lesson), standard-agents (a private set per expert), harness-prompt-audit (the before-and-after run), b16, b17 and s11; first each skill needs the base and extra split the expert briefs already have, the fixed sets must grow past six and live outside the public repo, graded where the seat cannot reach, and one hand-run fold, deliberately harmful, must be caught and rolled back. Inferred."
inferred: [verdict, verdict_note, come_back_when, blocks, gives, needs_beside, waits_on, stack_parts, reusable_idea, could_unlock]
---
## Verdict history
- 2026-12-23 · Shelf (the per-lesson undo is worth copying, with a check for newer edits; the program waits) · Tested: undoing our 40 newest expert-update commits (8 reversed cleanly, 54 of 60 added lines can go back one at a time), and small copies of Prime Agent's undo and skill-loading rules (an older undo erases a newer edit; 5 of our 57 skills load as written); the program itself was not run, as it is not on npm or PyPI (self-improving-long-run-agent-prime-agent report)
- 2026-12-22 · Shelf · Discovery, unattended (prime-agent)
