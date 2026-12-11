---
tool: Agent enablement (fix the system, not the code)
does: "Practice, not a product: when an agent's output is wrong, fix the shared context, harness and loops that wrote it rather than the code; route well-scoped work to agents and run retros on the system; count human touches per change and share each fix so it helps every user"
verdict: shelf
verdict_note: "practice; only the agent-level parts apply to a one-person harness, and much of it is already done by the Inspector, correction decisions and the night run"
come_back_when: "maybe, when the harness has a with-and-without check for a skill change (b17), or a second person or team starts sharing the harness's skills so the team and platform levels apply"
blocks: [6, 16, 17]
brief: agent-enablement
report: fixing-the-system-agent-enablement
reviewed: 2026-12-11
draft: false
gives: [a human-touches-per-build count, a fix-the-system habit for corrections, a retro on the system after each cycle, a rule for routing well-scoped work to agents]
needs_beside: [correction and lesson records per build, commit history of the shared skills, a weekly review step]
waits_on: [a with-and-without check for skill changes, a second person sharing the harness]
stack_parts: [agent-library, chat-protocol, build-chats, da-chats, night-builds, checker, inspector, inspector-repairer, project-state, expert-ce, s02, s04, s10, s11, b06, b16, b17]
reusable_idea: "Don't patch what the agent wrote; change the shared skill or rule that made it, and watch the count of human touches per change fall"
could_unlock: "Afterward you could ship each skill or rule fix with evidence that it helped: when a correction lands as a change in agent-library or chat-protocol, replay the recorded nights where that mistake needed a human touch against the changed skill and see whether the touch would still have been needed, joining the fix-the-system habit with agent-event-ledger (replay from recorded nights), inspector-repairer (writes the weekly fixes into agent-library), overnight-runner and night-builds (the runs replayed), project-state (correction decisions as the touch count) and inspector (reads the monthly touches-per-build trend); first the night run must write one event per step and keep model answers (agent-event-ledger's when), and each correction decision must name the skill or rule it changed. Inferred."
inferred: [verdict, verdict_note, come_back_when, blocks, gives, needs_beside, waits_on, stack_parts, reusable_idea, could_unlock]
---
## Verdict history
- 2026-12-11 · Shelf (practice; 16 of 22 corrections and rules landed in a shared file) · Tested: 30 days of total-harness decisions read and each correction-shaped one searched for in the shared skills (14 of 15 standing rules landed, 2 of 7 after-the-fact corrections, two repeats of an existing rule) (fixing-the-system-agent-enablement report)
- 2026-12-11 · Shelf · Discovery, unattended (agent-enablement)
