---
tool: DBOS Transact (durable workflows on Postgres)
does: "Open-source library (MIT; Python, TypeScript, Go, Java, Rust) that saves each finished step of a marked workflow in Postgres, so a crashed or timed-out job resumes at its last finished step; also durable queues, cron schedules, durable sleep, send/receive waits and fork-from-step, with no separate orchestration server"
verdict: shelf
verdict_note: "free and fits the Postgres the stack already runs; serves no speed run today"
come_back_when: "a scripted stack job is split into code steps; then that job rewritten as a DBOS workflow against Supabase (session pooler), killed mid-run, and shown to finish on its next tick with no duplicate rows (the scratch-Postgres kill test passed 2026-12-14)"
blocks: [3, 4, 6, 15]
brief: dbos
report: crash-proof-jobs-dbos
reviewed: 2026-12-14
draft: false
gives: [resume-at-the-failed-step for multi-step jobs, durable queues with concurrency limits, once-per-interval schedules, waits for a message or approval, a queryable row per run and step, fork a past run from a chosen step]
needs_beside: [a Postgres database (the existing Supabase), a process or timer-started function that launches the worker, jobs written as code split into steps]
waits_on: [a scripted stack job split into code steps]
stack_parts: [supabase, project-state, nightly-loader, email-watcher, project-writes, graph-mirror, subscriptions, yt-relay, collector, video-reader, vercel, overnight-runner, night-builds, stack-inspector, stack-repairer, s03, s10, s11, b03, b04, b06, b15]
reusable_idea: "Save each finished step's result in the database the job already writes to, so any crash resumes at the last finished step, and give every step that changes the outside world a written undo (a saga) so a stopped job can unwind cleanly"
could_unlock: "Afterward you could let a night job that stops on a question or a slow wait park at that exact step in the Supabase the stack already pays for, and resume there on the next worker start once the answer is recorded, instead of a later night rebuilding it from the top. DBOS supplies the parked step and its resume at $0. That is the middle piece the workshop-before-factory, vercel-eve and zapier-next-gen-zaps rows each assume and none supplies: eve or a Zap can ring the bell, DBOS is where the job waits. It joins overnight-runner and night-builds (their scripted steps only), project-state and project-state-mcp (where night-run step 6c's event-only wake lines live), supabase (its own dbos schema), vercel (a cron-started worker that resumes waits between nights), b03, b04, s03 and s10. The same per-step rows give agent-event-ledger a start-and-end record for code steps, not model turns. First it needs two more things (the scratch-Postgres test where a killed workflow and a parked one both resume passed 2026-12-14): the night's scripted steps split out as plain code, and a sender that turns a recorded answer into a DBOS message. Inferred."
inferred: [could_unlock, verdict, verdict_note, come_back_when, blocks, gives, needs_beside, waits_on, stack_parts, reusable_idea]
---
## Verdict history
- 2026-12-14 · Shelf (free and fits the Postgres the stack already runs; serves no speed run today) · Tested: five-step loader-shaped job on a local scratch Postgres, hard-killed at six points, all resumed at the right step in about 1.2 s with no repeated rows where writes were transactional or keyed (an unkeyed write on its own connection doubled); a parked workflow woken by a message from a separate process; TypeScript, Supabase and Vercel not run (crash-proof-jobs-dbos report)
- 2026-12-14 · Shelf · Discovery, unattended (dbos)
