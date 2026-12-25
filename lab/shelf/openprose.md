---
tool: OpenProse
does: "Free open-source skill and text format for writing an agent's repeated job as a contract (goal, needs, what must be true at the end, allowed skills and tools), which Claude Code or another coding agent then runs, leaving a folder of evidence"
verdict: shelf
verdict_note: "the idea of a result a separate checker can confirm is worth testing; build briefs and the checker already cover part of it, and the skill is a large set of instructions to load"
come_back_when: "test run: one repeated job written as today's step list, a one-page plain contract and an OpenProse contract, same inputs, each result scored by a fresh checker"
blocks: [2, 6, 16, 17]
brief: openprose
report: checkable-agent-contracts-openprose
reviewed: 2026-12-25
draft: false
gives: [a job written as a checkable result, a list of the skills and tools a job needs, contracts that depend on each other, a folder of evidence per run]
needs_beside: [a coding agent with sub-agents and a file system, a separate checker, a timer for repeated jobs, scripts for steps that must be exact]
waits_on: ["test run"]
stack_parts: [shelf, da-chats, build-chats, night-builds, checker, overnight-runner, agent-library, video-reader, stack-inspector, s04, s07, s10, s11, b02, b06, b16, b17]
reusable_idea: "Write a repeated job as the result you will accept and the rules it must not break, fix steps only where order or safety needs them, and have a fresh session check the work against that page"
could_unlock: "Afterward you could ask for a repeated night job by its result instead of its steps: a strong model works out the steps once, a cheaper model repeats them, and a failed check sends the job back to the strong model for new steps, while the page saying what must be true never changes. It joins the contract idea from openprose with video-reader (a first job to try), checker (reads the same page), harness-prompt-audit (finds steps a newer model no longer needs), b06, b16, b17, s07 and s10. First the three-way test run must show a result page works as well as a step list with no safety rule lost, the cheaper model must pass on saved inputs with a planted fault, the run must be able to choose its model, and the checks must not cost more than the cheaper model saves. Inferred."
inferred: [verdict, verdict_note, come_back_when, blocks, gives, needs_beside, waits_on, stack_parts, reusable_idea, could_unlock]
---
## Verdict history
- 2026-12-25 · Shelf (the written result needs an outside check; no real agent tried) · Tested: Reactor 0.3.3 with a scripted stand-in and no AI model, 3 of 3 bad results accepted on the agent's word, while its own check called directly refused both bad files; three-way test not run (checkable-agent-contracts-openprose report)
- 2026-12-25 · Shelf · Discovery, unattended (openprose)
