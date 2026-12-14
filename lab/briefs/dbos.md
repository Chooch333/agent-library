---
title: "Crash-Proof Multi-Step Jobs - DBOS Durable Workflows"
type: discovery-brief
discovered: 2026-12-14
tools: [dbos]
brief_url: ""
draft: false
mode: unattended
---

# Crash-Proof Multi-Step Jobs - DBOS Durable Workflows

Discovery Brief · 2026-12-14 · unattended first look

Judged for the harness's own scripted, timed jobs: the code-run parts that pull, file and copy data on a schedule, and the night run's scripted steps. The question is whether saving each finished step in the Postgres database the stack already runs would let a job that crashes or times out pick up at the step where it stopped, instead of starting again from the top or leaving half a job behind. Read from the talk's transcript ("Do Databases Have a Future? | Conversations in Action", Imagination in Action channel). Speakers are quoted briefly and by name.

Evidence marks: **Published** = from the talk's transcript or the maker's own pages, checked today. **Assumed** = our judgment. **Inferred** = Claude's own answer to a use-case question, given unattended. Nothing here is Tested.

## What it is

The talk is a long conversation with Michael Stonebraker (2014 Turing Award, creator of Ingres and Postgres, co-founder of DBOS). Most of it is history and opinion. The one tool it teaches is **DBOS**, his company's product. *Published.*

The idea, in his words: DBOS began as a research project to put "all important state" of an operating system into a database. Investors judged replacing Linux "a fool's errand". The part they backed was the programming model: put a program's important state in the database too, "and you'll be much better off". He describes an AI agent as "a bunch of stuff in a workflow" that is long-running and expensive. So what agent builders want is durability: when something fails, "you want to back up to the last completed set of steps", not to the beginning. He also points to an older database idea, **sagas** (Garcia-Molina and Salem, 1985). A saga logically undoes the committed steps of a longer job, so a job that has to stop partway can unwind cleanly. He says DBOS's team wrote on making workflows all-or-nothing in a CIDR 2025 paper. *Published* (transcript; the paper itself was not read).

The product today, **DBOS Transact**, is an open-source library (Python, TypeScript, Go, Java, Rust). You mark ordinary functions as a *workflow* and its *steps*. A step is one unit of work whose result gets saved. The library saves ("checkpoints") each finished step's result in a Postgres database. After a crash or restart, every unfinished workflow resumes from its last finished step without redoing earlier ones. *Published.*

On the same database it also gives:

- durable queues with concurrency and rate limits
- cron schedules that run once per interval
- durable sleep
- send/receive messages, so a workflow can wait days for an approval or event while using no resources
- "fork", which restarts a past workflow from a chosen step

All of this runs with no separate orchestration server: the library plus Postgres is the whole system. *Published.*

## Verdict by tool

| Tool | Verdict | Come back when |
|---|---|---|
| DBOS Transact (open-source library) | Shelf | test run: one scripted multi-step stack job rewritten as a DBOS workflow on a scratch Postgres, killed mid-run, and shown to resume at the right step without repeating its writes |

It is not Never. It is an MIT-licensed library Claude can install and run with no screen, and nothing about it is unsafe. The paid parts (Conductor console, MCP server) are optional. *Published / Assumed.*

## Where it fits

**Harness:** s10 (iterate alone: a job that outlives one run and resumes where it stopped), s03 (you react: a workflow can wait for a reply and continue on it), s11 (deliver and record: every run and step is a queryable row). Blocks: b03 (wake-up set: schedules, event wake-ups, a dispatcher queue), b04 (stop inbox: a waiting step that a message wakes), b06 (planner, builder, checker: a builder whose steps survive a crash), b15 (health check: list failed runs and resume them from the failed step). *Assumed.*

**Stack parts, by id:**
- **Would hold its checkpoints:** supabase, project-state (the Supabase Postgres the stack already pays for). *Assumed.*
- **Code-run jobs it would sit inside:** nightly-loader, email-watcher, project-writes, graph-mirror, subscriptions, yt-relay (its Vercel side). collector and video-reader only for their fetch and file steps; their reading is model turns. *Assumed.*
- **Hosting:** vercel. The maker documents a Vercel pattern: a cron-started function drains a DBOS queue, and unfinished work resumes on its next start. *Published.*
- **Beside:** overnight-runner and night-builds, for their scripted steps (not the model's own reasoning). stack-repairer, whose fixes could become "resume from step N" instead of a rerun. *Assumed.*

## What we could use it for

**Now** (Inferred):
- A timed loader or filer that today reruns from the top after a timeout or crash could become a workflow. Each fetch, parse and write would be a step. The next timer run would resume where the last one died, and a write that already landed would not be done twice.
- "Which runs failed last night and at which step" becomes one SQL query over the `dbos` tables in Supabase. That would give stack-inspector and stack-repairer a precise target.

**Later** (Inferred; Tech Scout): a night job that stops on a question could park as a DBOS workflow waiting on a message, stored in the Supabase the stack already has. When the answer is recorded in project-state, a small sender turns it into that message. The next worker start resumes the workflow at the waiting step, with no rebuild from the top. That worker can be the night session or a cron-started Vercel function, which also resumes waits between nights. This is the piece three shelf rows assume but none supplies. workshop-before-factory names the pattern. vercel-eve (phone approval, tested with a mock model, model use billed outside the subscription) and zapier-next-gen-zaps (an event from an outside app) are each a way to send the wake. DBOS is where the job waits, at $0. So the routes stack together rather than compete, and DBOS is the one that still needs R&D. It joins overnight-runner and night-builds (their scripted steps), project-state and project-state-mcp (where night-run step 6c's event-only wake lines wait because nothing fires them yet), supabase, vercel, b03, b04, s03 and s10. The same per-step rows give agent-event-ledger a start-and-end record for code steps. They do not cover model turns or keep model answers, so that row's when is only partly met. "Fork from step N" could replay a past scripted run with one change. Before any of this:
- a test run shows a killed workflow and a parked one both resume on a scratch Postgres;
- the night's scripted steps are split out as plain code, apart from the model's turns;
- something sends the message when an answer lands (project-state-mcp does not today).

Bad outcomes to keep in view:
- Night skills change often, and a parked workflow whose code changed may not resume. Each workflow needs a version, and old runs must finish first.
- Supabase connection limits matter, because the Vercel worker needs the session-pooler or a direct connection, not the transaction pooler.

**Cannot:**
- Checkpoint inside a model's own reasoning. A Claude chat or Claude Code session is not a DBOS workflow. Only code that calls it step by step can be wrapped. *Assumed.*
- Guarantee once-only effects outside Postgres. An email sent, a commit pushed or an outside API called needs an idempotency key (a unique id the other side uses to ignore repeats) to avoid repeats after a crash. *Published* (maker's FAQ).
- Undo a finished step by itself. Sagas (undo steps) are a pattern you write, not a switch. *Published* (transcript) / *Assumed.*

## What we checked

| Fact | Finding | Mark |
|---|---|---|
| Maker | DBOS, Inc. (co-founded by Michael Stonebraker; grew out of an MIT/Stanford research project). The talk's host says it launched about 36 months before the talk and raised $8.5M | Published |
| Version | Python `dbos` 3.7.0 (2026-11-24; 3.8.0 pre-releases through 2026-12-01); TypeScript `@dbos-inc/dbos-sdk` 5.7.0 (about 20 days old). Python repo has about 1.7k stars and 6 open issues | Published |
| Licence | DBOS Transact is MIT, free, with no usage limits. Company use is allowed | Published |
| Price | Library $0. Optional paid tiers: DBOS Pro $99/month (Conductor console, MCP server, 1M checkpoints), Teams $499/month, Enterprise custom | Published |
| Runs with no screen | Yes: a pip/npm library plus a Postgres connection string. It creates its own `dbos` tables at launch | Published |
| Works with today's parts | Maker documents Supabase (direct or session-pooler connection) and Vercel (cron-started worker function) | Published |
| MCP server | `uvx dbos-mcp` lists, resumes and forks workflows. It needs a DBOS Conductor account login | Published |
| Reading | Transcript, then 12 fetched pages (maker site, docs ×4, pricing, GitHub repo and issues, PyPI, npm, Nov 2026 release notes, one outside write-up); built-in web search used twice | — |
| Tech Scout | Seated by the night session's first look (Expert Desk, mode B); `could_unlock` filled; Later rewritten | Inferred |

## What else does this job

- **What Claude does today:** timed parts rerun from the top on their next tick, and some write markers or status rows to skip done work. GitHub Actions and Vercel retry whole runs, not steps. The night run resumes an interrupted build by re-reading live state. These work, but each part does its own bookkeeping and a crash mid-write can leave half a job behind. *Assumed.*
- **Temporal:** the best-known durable-execution engine, but it needs its own server cluster and datastore. *Published* (maker's comparison).
- **eve (Vercel's agent framework, shelf row `vercel-eve`):** durable sessions and approval waits for agents written in its own format. **Zapier Next Gen Zaps** (shelf row `zapier-next-gen-zaps`): hosted, with Zapier's own durable library. DBOS is the plain-library option on the Postgres the stack already has. For parking a night job at a step, they are routes to the same step that can be stacked: eve brings the phone approval (known, plug in: tested with a mock model), a Zap brings an outside-app event (known, plug in: code shape tested locally), and DBOS holds the parked step (needs R&D: no test yet). *Published* (our shelf) / *Assumed.*
- **Celery/BullMQ, Airflow:** queues or batch DAGs without per-step durable resume. *Published* (maker's comparison).

## What others are building with it

1. **Pydantic AI** (the Pydantic team) ships DBOS as a durable-execution backend inside its agent framework. Model and tool calls become checkpointed steps. Working library code; date not checked. https://ai.pydantic.dev/durable_execution/dbos *Published.*
2. **Neon** (a Postgres host) published a guide that joins Pydantic AI, DBOS and a Neon database into a durable agent, with code. Shown as a walkthrough, not a running product; date not checked. https://neon.com/guides/pydantic-ai-dbos-neon *Published.*
3. **Manu Shukla (eCorpIT), dev.to, 2026-08-02:** a guide to making Vercel AI SDK agents durable with `@dbos-inc/vercel-ai` on Postgres. Code shapes only, mostly restating release notes. Not shown working. https://dev.to/mr_manushukla/durable-ai-agents-without-temporal-exactly-once-workflows-on-postgres-with-dbos-2026-5a6n *Published.*

## Requirements check

No listed speed run needs it. arch-renders, family-arcade, game-dev, maker-build and revit-model-states are about making things, not keeping background jobs alive. **Not this tool's job** for each. Serving none is a Shelf with a "maybe, when". *Assumed.*

## Risks and cover

- **Changing a workflow's code while old runs are still waiting** can break their resume. Cover: version each workflow and let old runs finish first. The maker documents workflow patching; automatic upgrades are a paid Conductor feature. *Published / Assumed.*
- **Fast release cadence:** 3.7.0 and eleven 3.8 pre-releases in about a week. Cover: pin one version. *Published / Assumed.*
- **Connection type:** Supabase's transaction pooler is not the documented path. Use the direct or session-pooler connection. *Published.*
- **Serverless time limits:** a Vercel function stops mid-workflow. Cover: the documented cron-started worker resumes the workflow on its next start. *Published.*
- **Side effects outside Postgres** (mail, commits, outside APIs) can repeat after a crash. Cover: an idempotency key per step. *Published.*
- **Database growth:** every step result is stored. Cover: a retention rule. The library supports deleting old workflow history. *Published / Assumed.*

## If adopted

- **What gets built:** one code-run stack job rewritten as a DBOS workflow (steps = fetch, parse, write), checkpointing to the existing Supabase in its own `dbos` schema, started by its existing timer. Then a saved SQL view of failed runs and their step for stack-inspector to read.
- **Dollars:** $0 (MIT library, existing Supabase). Conductor ($99/month) is not needed.
- **Your hours:** none.
- **Proof of done:** that job, killed mid-run on purpose, resumes at the failed step on its next tick, with no duplicate rows and no repeated outside call. The failed-runs view shows it.

All *Assumed.*

## Test run, if we do one

- **Test problem:** does a DBOS workflow on Postgres resume a killed multi-step job at the right step, without repeating its database writes, under a cron-style start-and-stop like the stack's timers?
- **Input:** a five-step job shaped like a stack loader (fetch a page, parse, write three rows to a table, send one outside call with a key), with a local Postgres in the chat workspace.
- **Variants:** a kill after step 2 vs after step 4; a step that writes inside the checkpoint's transaction vs outside it; a workflow waiting on `recv` that a message from a second process wakes; Python vs the TypeScript worker pattern.
- **Questions only a test can settle:** whether a write repeats when the crash falls between write and checkpoint; how long a resume takes from a cold start; how much the tables grow per run; whether a waiting workflow resumes cleanly after the worker was fully stopped.
- **Run place:** the chat workspace (local Postgres; no sign-in, no money).

## Sources

- Talk transcript: "Do Databases Have a Future? | Conversations in Action", Imagination in Action, https://www.youtube.com/watch?v=kgtZKAVWVEs (read 2026-12-14)
- https://www.dbos.dev/ · https://www.dbos.dev/dbos-pricing · https://www.dbos.dev/blog/whats-new-in-dbos-november-2026
- https://docs.dbos.dev/why-dbos · https://docs.dbos.dev/integrations/supabase · https://docs.dbos.dev/integrations/vercel · https://docs.dbos.dev/integrations/mcp
- https://github.com/dbos-inc/dbos-transact-py (and its issues) · https://pypi.org/project/dbos/ · https://www.npmjs.com/package/@dbos-inc/dbos-sdk
- https://ai.pydantic.dev/durable_execution/dbos · https://neon.com/guides/pydantic-ai-dbos-neon · https://dev.to/mr_manushukla/durable-ai-agents-without-temporal-exactly-once-workflows-on-postgres-with-dbos-2026-5a6n
- cbrain `docs/advisor/stack-briefing.md` (generated 2026-12-11), `concepts/harness-map.md`; agent-library `lab/README.md`, `lab/speed-run.md`, shelf rows `agent-event-ledger`, `workshop-before-factory`, `vercel-eve`, `zapier-next-gen-zaps` (read 2026-12-14)
