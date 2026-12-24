---
tool: Destructive-change gate for agents
does: "Technique, not a product: agents apply most changes unattended, and a small fixed check just before the change lands stops only those that would delete or replace something on a protected list, until a person says yes"
verdict: shelf
verdict_note: "technique; today's stop is a written rule plus the database connector's own confirmation, which appears to hang unattended and can miss some deletions"
come_back_when: "test run: a script sorts past and planted database changes into pass and stop with no planted deletion missed; then one live night session shows a session-level hook refusing a planted deletion through the connector, an ordinary change passing, and what the connector's own confirmation does when nobody answers"
blocks: [4, 19]
brief: destructive-change-gate
report: unattended-changes-destructive-change-gate
reviewed: 2026-12-24
draft: false
gives: [a pass or stop answer on each change, a stop message naming what would be lost, a protected list of data stores]
needs_beside: [a session-level hook before database changes and file deletions, a protected list, a way to prove a copy exists, a way for a person to say yes and the exact step to resume]
waits_on: ["test run", claude-code-power-user-tour]
stack_parts: [supabase-mcp, github-mcp, project-state, cbrain-index, graph-mirror, subscriptions, family-arcade, kids-ed, night-builds, overnight-runner, build-chats, stack-repairer, s03, s10, b04, b19]
reusable_idea: "Let the agent run right up to the finish line, and let a script, not a sentence in the prompt, decide which few changes need a person to cross it"
could_unlock: "Afterward you could let a night build finish its own clean-up: a deletion whose copy is proven goes through, and one with no copy is refused at once and filed as a single yes-or-no naming exactly what would be lost, instead of the database call hanging until it times out and the leftover waiting for an attended chat. It joins destructive-change-gate with claude-code-power-user-tour (the hook that runs the check), supabase-mcp (the door it guards), overnight-runner and night-builds (what makes the change), project-state (where the held step and the answer live), b04, b19, s03 and s10. First: a session-level hook must be shown to refuse a connector call in a night session, the connector's own confirmation must be answerable by that same check without loosening attended chats, and a yes must be tied to the exact statement so a later night can run only that step. Inferred."
inferred: [verdict, verdict_note, come_back_when, blocks, gives, needs_beside, waits_on, stack_parts, reusable_idea, could_unlock]
---
## Verdict history
- 2026-12-24 · Shelf (the sorting script still misses two losses; the live half has not run) · Tested: on files only, a safe-list script stopped 35 of 37 planted losses, none of 19 harmless changes and 2 of 12 safe past files; Squawk's drop rules stopped 3 of 37, a word search 18; when the script itself failed it exited 1, which Claude Code lets through by default (unattended-changes-destructive-change-gate report)
- 2026-12-24 · Shelf · Discovery, unattended (destructive-change-gate)
