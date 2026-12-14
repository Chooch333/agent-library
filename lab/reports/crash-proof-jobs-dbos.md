---
title: "Crash-Proof Multi-Step Jobs - DBOS Durable Workflows"
type: rd-report
brief: dbos
reviewed: 2026-12-14
test_date: 2026-12-14
test_completed: 2026-12-14
status: draft
tools: [dbos]
report_url: ""
clips: []
clips_home: "Test kit (scripts, run commands and result tables) in the private Chooch333/arch-renders repo, lab/crash-proof-jobs-dbos/test-kit.md; not in this repo"
draft: true
---
# Crash-Proof Multi-Step Jobs

## DBOS Transact · Python `dbos` 3.7.0 (PyPI) on a scratch Postgres 16.15, run locally

**Test problem:** Study whether a DBOS workflow on Postgres resumes a killed multi-step job at the right step, without repeating its database writes or its outside call, under a timer-style start and stop like the stack's own jobs.

**Test date:** 2026-12-14

**Test completion date:** 2026-12-14

**Rev history:**

0.  **2026-12-14** First report, unattended (night run)

**Report status:** Draft

Evidence key: Tested (we ran it and measured it), Published (from the maker's own documentation), Assumed (our judgment, not yet checked).

## 01 Tech description

**DBOS Transact** is an open-source library (Python, TypeScript, Go, Java, Rust) from DBOS, Inc. You mark ordinary functions as a **workflow** and its **steps**; the library saves ("checkpoints") each finished step's result in a Postgres database, and after a crash every unfinished workflow resumes from its last finished step (Published; Tested here). On the same database it also gives durable queues, cron schedules, durable sleep, send/receive messages that let a workflow wait for an answer, and **fork**, which reruns a past workflow from a chosen step (Published; send/receive and fork Tested here). There is no separate orchestration server: the library plus Postgres is the whole system (Published; Tested: nothing else ran). The company is about three years old and the Python repo has about 1.7k stars (Published, from the brief).

### How it runs

- **Where:** inside your own program, on any machine that reaches a Postgres database. It creates its own `dbos` schema (16 tables) at launch (Tested).
- **Subscription cost:** the library is MIT and $0 with no usage limits. Optional DBOS Pro $99/month (Conductor console, MCP server, automatic version upgrade, 1M checkpoints, then $50 per million), Teams $499/month, Enterprise custom (Published, re-read today; unchanged from the brief).
- **Cost to run:** $0 beyond the Postgres it writes to (Tested on a local scratch database). About 3.4 KB of database space per five-step run (Tested).
- **How Claude controls it:** `pip install dbos` (2.1 s, 53 MB with its dependencies), a Python script, and a Postgres connection string; no screen, no sign-in (Tested). A separate process can send a waiting workflow its message through `DBOSClient` with no worker running (Tested). The MCP server needs a paid Conductor login (Published).
- **Needs:** a Postgres database (the stack's Supabase, through the direct or session-pooler connection) and a process or timer that starts the worker (Published).
- **Licence:** MIT; company use allowed (Tested: package metadata).

## 02 Findings

DBOS does what the brief hoped, on a plain local Postgres with no account. A five-step job shaped like a stack loader (fetch, parse, write three rows, one outside call with a key, finish) was hard-killed at six different points and resumed by a fresh "timer tick" process. Every run finished, no finished step ran again, and resume from a cold process start took about 1.2 s (Tested). Where the kill landed inside a step, the result depended on how the step writes, exactly as the maker's FAQ warns: rows written inside DBOS's own checkpoint transaction never doubled (the half-done transaction rolled back); rows written on a separate connection doubled (3 became 6) unless the table had a key that ignores repeats; an outside call repeated, and the stand-in service ignored the repeat only because it carried an idempotency key (a unique id the other side uses to ignore repeats) (Tested). A workflow parked on a message survived its worker being killed, received the message from a separate process while no worker was up, and finished on the next tick (Tested). The step it needs from the stack: write each job's database changes as transactional steps or keyed upserts, give each outside call a key built from the job's own data, and keep the tick from waiting on parked runs. Verdict: **Shelf** (free and works; nothing needs it yet).

**6 of 6** killed runs resumed at the right step on the next tick; 0 duplicate rows where the write was transactional or keyed (Tested)

**1.2 s** cold process start to all six killed runs finished; 100 clean five-step runs in 2.6 s (Tested)

**$0 and 3.4 KB** per five-step run on Postgres (Tested)

### Inputs the workflow must supply

- The job written as code split into steps (fetch, parse, write, outside call), not one long function.
- Writes to the stack's own tables done inside the step's transaction (`SQLAlchemyDatasource.transaction`) or as keyed upserts.
- An idempotency key per outside call built from the job's own data (date, item id), not from the workflow id, so a fork does not repeat it.
- A Postgres connection string to the existing Supabase (direct or session pooler) and the timer that already starts the job.

### Harness the Total Harness project needs to build

- One timed stack job rewritten as a DBOS workflow, its timer tick launching the worker and leaving once ordinary runs finish, not waiting on parked ones (Assumed).
- A saved SQL view of failed runs and the step they failed at, from `dbos.workflow_status` joined to `dbos.operation_outputs`, for stack-inspector (Tested: the query works; the error text itself is stored encoded and needs the library to read).
- A small sender that turns an answer recorded in project-state into a DBOS message for the parked run (Assumed; the send itself Tested).
- A retention rule for old workflow history (Assumed).

## 03 Experiment parameters

We ran the brief's "Test run, if we do one" in the night run's cloud workspace: one five-step loader-shaped job on a local scratch Postgres, hard-killed at chosen points and resumed by a separate process, plus a parked workflow woken by a message from another process.

**Test input:** a made-up three-line "page" (three name and number pairs). No real accounts or data.

**The test:** a 145-line script written for this test, and a 24-line stand-in outside service that logs every call and ignores a repeated idempotency key. Each step body also writes a row to a log table kept outside DBOS, so every real run of a step is counted. Kills are SIGKILL (no clean shutdown). Kill points: after step 2; after step 4; inside the write step before its transaction commits; inside a write step that commits on its own connection, with and without a key; inside the outside-call step after the call is made. Then one "tick" process (launch, recover, wait, exit). Then a workflow parked on `recv`, its worker killed, a tick with no message yet, a `DBOSClient.send` from a separate process with no worker up, and a second tick. Then 100 clean runs, one run that fails at step 2, and a fork of a finished run from step 4.

**Capabilities tested:** resume at the last finished step after a hard kill; a write inside the checkpoint's transaction against one outside it; keyed and unkeyed writes; an outside call with an idempotency key; a parked workflow and a message from a separate process; fork from a step; a failed-runs SQL query; database growth; install and control with no screen.

**Capabilities not tested:** the TypeScript worker (time; one environment was enough to settle the brief's questions); Supabase and the Vercel cron worker (each needs a key or account, not allowed unattended); queues with concurrency limits, cron schedules and durable sleep (not needed to answer the brief's questions); workflow version changes while runs wait (needs two code versions; left for a with-you review); the paid Conductor and MCP server (paid sign-in).

**Output:** step-run counts, row counts, outside-call log and timings, kept in the test kit.

**Settings:** default DBOS config (`name`, `system_database_url`, log level WARNING); executor id `local`; transactional step isolation SERIALIZABLE (the default).

**Machines and versions:** cloud workspace, Linux, Python 3.13.18, Postgres 16.15 (local scratch cluster), `dbos` 3.7.0 (latest release; 3.8.0a21 pre-release on PyPI), SQLAlchemy 2.1.10, psycopg 3.3.10. npm `@dbos-inc/dbos-sdk` 5.7.0 checked, not run.

**What we measured:** times each step body ran, rows in each table, calls the outside service acted on, time from a cold process start to all resumed runs finished, schema size before and after 100 runs.

**Side checks:** pricing page re-read today (unchanged). Recovered runs pass through an internal queue (status ENQUEUED) before running (Tested).

**Saved test files:** `Chooch333/arch-renders` (private), `lab/crash-proof-jobs-dbos/test-kit.md`: both scripts, the run commands and the result tables.

## 04 Results by test environment

### Python library on a local scratch Postgres (kill and resume)

`dbos` 3.7.0 · Postgres 16.15 · no account · **Verdict: Shelf**

- **Time:** 1.22 s from a cold process start to all six killed runs finished; a clean five-step run 0.39 s in its own process; 100 runs in 2.6 s in one process (Tested)
- **Cost:** $0; about 3.4 KB per run in the `dbos` schema (344 KB over 101 runs, indexes included) (Tested)
- **Quality:** six of six killed runs finished on the next tick, each finished step ran once. Killed after step 2 or step 4: nothing repeated. Killed inside a transactional write: the half-done rows rolled back and the step ran again, 3 rows in the end. Killed inside a write on its own connection: **6 rows** with no key, 3 with a keyed upsert. Killed inside the outside call after the call: the call was made twice and the stand-in ignored the second by its key. Fork from step 4 reran only steps 4 and 5, under a new workflow id, so a key built from the workflow id let the outside call act again (Tested).
- **Verdict note:** resume works as published; whether writes repeat is decided by how each step writes, not by DBOS alone. Nothing in the stack needs it today.

### Parked workflow woken by a message from a separate process

`DBOS.recv` and `DBOSClient.send` · **Verdict: Shelf**

- **Time:** 1.15 s from a cold tick to the parked run finished, once the message was in (Tested)
- **Cost:** $0 (Tested)
- **Quality:** the run stayed PENDING after its worker was killed; a tick with no message yet sat waiting (stopped after 8 s, run still PENDING); the message sent with no worker up was kept and delivered on the next tick, and the run finished with it. The step before the wait did not rerun, but plain workflow code between steps reran on each resume (three times), so that code must not change anything outside (Tested).
- **Verdict note:** the "park a night job at its step" piece works locally; it still needs a sender from project-state and a tick that does not wait on parked runs.

### TypeScript worker

`@dbos-inc/dbos-sdk` 5.7.0 · Not run · **Verdict: Shelf**

- **Time / Cost / Quality:** untested. Version and licence (MIT) checked on npm today (Published).
- **Verdict note:** run it only if the first job rewritten is a Node job (the Vercel side of yt-relay).

**Comparison:** no image; the result tables live in the test kit.

## 05 Use cases

### Now

- None needed today. The pattern is ready for the first timed stack job that gets split into code steps (Tested shape; use Assumed).

### Later

- A timed loader or filer that resumes at the failed step on its next tick, with transactional or keyed writes so nothing doubles (Tested locally; Supabase Assumed).
- A night job parked at a question, woken when the answer is recorded (Tested locally; the sender from project-state Assumed).
- A failed-runs view for stack-inspector and stack-repairer, and "fork from step N" to rerun a past job from the broken step (Tested).

### Cannot

- Checkpoint inside a model's own reasoning: only code that calls steps can be wrapped (Assumed).
- Stop a write on a separate connection, or an outside call, from repeating when the kill falls after the write and before its checkpoint; keys do that, DBOS does not (Tested).
- Read failure messages in plain SQL: they are stored encoded (Tested).

## 06 Requirements check

| Speed run | Answer | Path |
|---|---|---|
| arch-renders | **Not this tool's job** | It keeps background jobs alive; it makes no renders (Assumed). |
| revit-model-states | **Not this tool's job** | Same (Assumed). |
| family-arcade | **Not this tool's job** | Same (Assumed). |
| game-dev | **Not this tool's job** | Same (Assumed). |
| maker-build | **Not this tool's job** | Same (Assumed). |

It serves no listed speed run, so it waits for its blocks (3, 4, 6, 15) and for a scripted stack job split into code steps (Assumed).

## 07 Risks and cover

- **Writes outside the checkpoint repeat after a badly timed crash.** Shown: 3 rows became 6 (Tested). Cover: transactional steps or keyed upserts for every stack table write (Tested).
- **Forks repeat outside calls keyed by workflow id.** Shown (Tested). Cover: build keys from the job's own data (Assumed).
- **Workflow code between steps reruns on every resume.** Shown: three times (Tested). Cover: keep anything with an effect inside a step (Assumed).
- **Changing a workflow's code while runs wait** can break their resume; automatic upgrades are a paid Conductor feature (Published). Cover: version each workflow and let old runs finish first (Assumed). Not tested.
- **Fast release cadence:** 3.8.0 pre-releases at a21 (Tested: PyPI). Cover: pin 3.7.0 (Assumed).
- **Supabase connection type:** the transaction pooler is not the documented path (Published). Cover: direct or session-pooler connection (Published). Not tested.
- **Database growth:** about 3.4 KB per five-step run (Tested). Cover: a retention rule; the library can delete old workflows (Published).

## 08 If adopted

- **What gets built:** one timed stack job rewritten as a DBOS workflow (fetch, parse, transactional write, keyed outside call), checkpointing to the existing Supabase in its own `dbos` schema, started by its existing timer; a failed-runs SQL view for stack-inspector; later, a sender from project-state for parked runs.
- **Dollars:** $0 (MIT library, existing Supabase) (Tested locally; Supabase Assumed). Conductor is not needed.
- **Your hours:** none (Assumed).
- **Proof of done:** that job, killed mid-run on purpose against Supabase, finishes on its next tick with no duplicate rows and no repeated outside call, and the failed-runs view shows the step it died at (Assumed).

## 09 Sources

- Discovery Brief: Crash-Proof Multi-Step Jobs - DBOS Durable Workflows (dbos), 2026-12-14.
- https://www.dbos.dev/dbos-pricing (re-read 2026-12-14: plans, checkpoint billing, Conductor features)
- PyPI `dbos` 3.7.0 (installed and run 2026-12-14; 3.8.0a21 listed); npm `@dbos-inc/dbos-sdk` 5.7.0 (version and licence checked 2026-12-14)
- The library's own source, read for the 3.7.0 transactional-step and client APIs (2026-12-14)
- The talk, the maker's docs pages and the outside write-ups: carried from the brief, not re-read.
- Not tested: the TypeScript worker, Supabase, the Vercel cron worker, queues, schedules, durable sleep, version changes while runs wait, and the paid Conductor and MCP server; see section 03.
- Test kit: `Chooch333/arch-renders` (private), `lab/crash-proof-jobs-dbos/test-kit.md`.
