---
tool: Abacus AI SuperComputer (Abacus AI Cloud)
does: "An always-on Ubuntu cloud machine (2 vCPU, 8 GB, lasting disk, root, SSH, Docker) with one-click databases, storage, a public address, scheduled jobs and a few hours a month of a 24 GB NVIDIA GPU; Claude Code and other agents are signed in once and work on it with the PC off"
verdict: shelf
verdict_note: "fills block 20; the machine is a monthly subscription"
come_back_when: "Charles says yes to $10 a month ($7 the first month); then a test run: one long Claude Code build and one GPU render on the machine with the PC off"
blocks: [20, 3]
brief: abacus-ai-supercomputer
report: always-on-cloud-machine-abacus-ai-supercomputer
reviewed: 2026-12-19
draft: false
gives: [an always-on Linux machine with a lasting disk, scheduled jobs that run for hours, a public HTTPS address, one-click Postgres and Redis, 5 or 10 GPU hours a month on a 24 GB NVIDIA card]
needs_beside: [an agent signed in on it such as a Claude Code session, a dedicated account and scoped tokens, a GitHub repo to keep the work in]
waits_on: ["price: $10/month"]
stack_parts: [b20, b03, b21, s06, s10, build-chats, night-builds, overnight-runner, checker]
reusable_idea: "Give the agent a whole machine that stays on, not a function that times out: a lasting disk, a real shell and a schedule turn one-off agent runs into work that carries on overnight"
could_unlock: "Afterward you could let a night build that outgrows one cloud task carry on to the end with the PC off: a Claude Code session on the always-on machine takes the queued brief, keeps its half-done files, log and test server on the lasting disk between nights, parks at the exact step where it stops on a question (a dbos workflow in the Supabase the stack already runs) and picks up there on the same machine once the answer is recorded, while rex shows from the phone which session is blocked, and the checker grades the result as today; the machine is the worker dbos assumes and no Vercel function or fresh cloud task can be (b20, b03, b04, s03, s10, night-builds, overnight-runner, build-chats, checker, project-state, supabase, dbos, rex), once Charles says yes to $10 a month and a test shows a subscription Claude Code login holds for days on the machine and the machine can pull its work from project-state without a door opened in (Inferred)"
inferred: [verdict, verdict_note, come_back_when, blocks, gives, needs_beside, waits_on, stack_parts, reusable_idea, could_unlock]
---
## Verdict history
- 2026-12-19 · Shelf (fills block 20; the machine is a monthly subscription) · Tested: SSH reach from the night run's cloud workspace (fails for every host, so the machine must pull its own work); desk re-check of price, billing and terms; the machine itself not tested because it is a paid subscription (always-on-cloud-machine-abacus-ai-supercomputer report)
- 2026-12-19 · Shelf · Discovery, unattended (abacus-ai-supercomputer)
