---
tool: One agent per goal (Kavak's standing-agent pattern)
does: "Technique, not a product: one standing agent owns one customer or goal for the long run, keeps its own memory and walled-off computer, picks its own steps, sets its own next wake-up, asks a person for help and then carries on, and is scored on the real result"
verdict: shelf
verdict_note: "technique; the project folder and the night run's dated wake lines cover part of it, and no speed run needs it today"
come_back_when: "test run: one made-up goal kept as a small record and woken several times, scored against today's project folder plus a wake line, and a plain timed job that starts fresh; the separate-computer half only once a goal must run untrusted code or hold its own files"
blocks: [2, 3, 4, 6, 17, 20]
brief: one-agent-per-goal
report: ""
reviewed: 2026-12-16
draft: false
gives: [a standing owner for each long-running goal, a wake-up the agent sets itself, memory kept per goal, a help request that returns to the same agent, a score tied to the real result]
needs_beside: [a place to keep each goal's record, a timer that reads the next wake-up, a result that can be scored, a cap on open goals with a stop date for each]
waits_on: ["test run"]
stack_parts: [overnight-runner, night-builds, project-state, project-manager, stack-chief-of-staff, chief-engineer, dean, checker, inspector, stack-inspector, shelf, agent-library, s03, s04, s07, s10, b02, b03, b04, b06, b17, b20]
reusable_idea: "Give each long goal one owner with a written record: the goal, the result that counts, what was tried, the next wake-up and a stop date; when it gets stuck, send the answer back to that same owner so the lesson is kept"
could_unlock: "Afterward you could hand over a result to keep true ('this stays fixed') instead of a build to finish: the goal stays open after the fix ships, wakes on dates it picks, reads the real result, and either closes as held or drafts the next small fix with what was already tried. It joins one-agent-per-goal with the standard project folder (b02) and its wake lines (b03), overnight-runner and night-builds, project-state, stack-inspector (the light it reads as its result), shelf, checker, b17 and s10. First it needs the folder to accept a goal with no last feature (a result to watch, a wake cap, a stop date), a rule for when a goal may queue its own small brief, and the made-up-goal test. Inferred."
inferred: [verdict, verdict_note, come_back_when, blocks, gives, needs_beside, waits_on, stack_parts, reusable_idea, could_unlock]
---
## Verdict history
- 2026-12-16 · Shelf · Discovery, unattended (one-agent-per-goal)
