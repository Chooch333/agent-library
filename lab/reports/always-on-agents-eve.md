---
title: "Always-on Agents That Wait for a Yes - eve (Vercel)"
type: rd-report
brief: vercel-eve
reviewed: 2026-12-12
test_date: 2026-12-12
test_completed: 2026-12-12
status: draft
tools: [vercel-eve]
report_url: ""
clips: []
clips_home: "Test kit (agent, tool, eval, trace and results) in the private Chooch333/arch-renders repo, lab/always-on-agents-eve/test-kit.md; not in this repo"
draft: true
---
# Always-on Agents That Wait for a Yes

## eve 1.11.0 (npm `eve`) · Node.js 24.24.0 · cloud workspace, mock model

**Test problem:** Study whether an eve agent, run by Claude with no screen, holds a stop open until a yes comes, survives a hard restart in between, never runs the action on a no, and leaves a trace and an eval result, using only a stand-in model at no cost.

**Test date:** 2026-12-12

**Test completion date:** 2026-12-12

**Rev history:**

0.  **2026-12-12** First report, unattended (night run, after the same night's first look)

**Report status:** Draft

Evidence key: Tested (we ran it and measured it), Published (from the maker's own documentation), Assumed (our judgment, not yet checked).

## 01 Tech description

**eve** is Vercel's open-source framework for agents (a program where an AI model picks tools in a loop until a job is done). An agent is a folder: `instructions.md`, one file per tool in `tools/`, skills, connections to MCP servers (the standard plug for giving a model tools), subagents, channels (Slack, Teams, Telegram, iMessage, web chat, plain HTTP and more) and schedules. The framework supplies durable sessions (saved step by step, so they resume after a crash), approvals that pause a tool call until a person answers, a sandbox for code the agent writes, traces of every model and tool call, and evals (scored test files) (Published). Version 1.11.0 on npm, published 2026-12-10; 1.0 was 2026-11-15; Apache-2.0 (Tested: npm registry). It is young: about a month past 1.0, with eleven minor releases since.

### How it runs

- **Where:** a Node.js server, on Vercel by default or self-hosted with `eve build` and `eve start`; the self-hosted default stores sessions in a local SQLite file under `.eve/.workflow-data` (Tested). Postgres and other stores for self-hosting (Published).
- **Subscription cost:** none for the framework (Published).
- **Cost to run:** $0 with a stand-in model on our own machine (Tested). Real use bills model calls by key or AI Gateway credits, outside the Claude subscription, plus Vercel usage when hosted there (Published).
- **How Claude controls it:** command line with no screen (`eve init --non-interactive`, `eve dev --no-ui`, `eve build`, `eve start`, `eve eval`, `eve traces`) and an HTTP session API (Tested).
- **Needs:** Node.js 24 or newer; it refuses Node 22 outright (Tested). A model key or AI Gateway for real use, and one sign-in per chat app channel (Published).

## 02 Findings

The core promise holds with a stand-in model. A tool marked "always needs approval" paused the turn and did not run; the yes, sent over HTTP, ran it 118 ms later (Tested). On the self-hosted server, the paused call survived a hard kill of every server process: after a restart (0.8 s) the session still showed paused, and the yes ran the tool 152 ms later (Tested). A no never ran the tool, and one eval file proved that in 230 ms (Tested). While paused the server used no processor time over 10 seconds (Tested). The local trace showed each step, with the approval wait as its own span (Tested). Everything cost $0 and ran from the command line with no screen. Not tested: a real model, a phone chat channel, Postgres storage and a Vercel deploy, which need money, a sign-in or an account. Route to adopt: a stop desk for block 4, once a phone alert is being built and the per-stop model cost has a yes. Verdict: **Shelf**.

**152 ms** from the yes to the action running, after a hard kill and restart (Tested)

**0** processor ticks used in 10 seconds while waiting for a yes (Tested)

**$0** for all three tests, about 15 seconds of install (Tested)

### Inputs the workflow must supply

- A stop record from a night build or first look (what is waiting, the question, the job to resume).
- The approver's channel: one phone chat app, signed in once.
- A model key or AI Gateway credits, with a monthly cap.
- A way back to the parked job: a write to Project State that the night run reads.

### Harness the Total Harness project needs to build

- One small eve agent in its own repo: a stop desk with one approval-gated "resume" tool and one phone channel.
- A tool that writes the answer back through the Project State door, so the night run picks the job up.
- A health check that pings the channel, since a wrong trigger path fails silently (Published, user report in the brief).
- An eval set (approve, deny, restart) run on each change.

## 03 Experiment parameters

We scaffolded one agent, gave it a stand-in model that always asks for one approval-gated tool, then drove it the way a night run would: over HTTP with no screen, through a hard restart, and through the eval runner.

**Test input:** a made-up stop record ("Stop stop-001 is waiting") and a tool, `resume_job`, set to `always()` need approval, whose only action is writing one line to a log file. No personal or client data.

**The test:** (1) `eve dev --no-ui`: open a session, wait for `turn.paused`, approve over HTTP, read the trace; (2) `eve build` then `eve start`: open a session, wait for the pause, kill every server process, restart, confirm still paused, approve; (3) `eve eval`: one eval file that denies the call and checks it never ran.

**Capabilities tested:** no-screen scaffold and server; HTTP session API and event stream; approval that pauses a call; approve and deny answers; durable session through a hard restart (self-hosted, local file store); idle use while paused; local trace; eval runner with a stand-in model; production auth refusing unsigned callers.

**Capabilities not tested:** a real model and cost per turn (money); a phone or Slack channel and its Approve button (needs a sign-in); ChatGPT-subscription login with no screen (needs an account); Postgres storage (needs a database; the stack's Supabase would be an account step); a Vercel deploy and its no-compute-while-waiting billing (needs the account); schedules (not needed to answer the question; daily-only on Hobby per the brief); the sandbox and subagents (not on the stop-desk path).

**Output:** stream logs, a trace, an eval result and tool logs, gathered in one test-kit file.

**Settings:** CLI telemetry turned off (`eve telemetry disable`; on by default, Published). Test 2 used `none()` auth bound to 127.0.0.1, because `eve start` returned 401 to unsigned callers with the scaffold's auth (Tested).

**Machines and versions:** cloud workspace, Linux; Node.js 24.24.0 from the npm `node` package (the workspace's own Node 22.23.5 is refused); eve 1.11.0; scaffold dependencies ai 7, zod 4.6.7.

**What we measured:** time from the yes to the tool running, restart time, build time, install time, processor use while paused, whether the tool ran.

**Side checks:** `eve dev` keeps sessions in memory, so a restart test needs `eve build` and `eve start` (Published, confirmed). Killing only the `eve start` launcher leaves its child server running; a real restart needs both killed (Tested). The build tries to read the AI Gateway model list online and warns, harmlessly here, when it cannot (Tested). The scaffold's default model is an OpenAI model through AI Gateway, so a first run with no change would bill (Tested).

**Saved test files:** `Chooch333/arch-renders` (private), `lab/always-on-agents-eve/test-kit.md`: the agent, tool, eval, commands, trace and results.

## 04 Results by test environment

### Cloud workspace, eve dev over HTTP (sessions in memory)

Node 24 · stand-in model · **Verdict: Shelf**

- **Time:** server ready in 1.5 s; yes to tool run 118 ms; whole turn 11.4 s, of which 11.3 s was the approval wait (Tested)
- **Cost:** $0 (Tested)
- **Quality:** the stream showed `interaction.opened` and `turn.paused` with no `call.started`; after the yes, `interaction.settled`, `call.started` with `clearedBy` naming the approval, and the reply "Resumed: stop-001". The trace listed 7 spans: model call, tool call, and the approval as its own span (Tested).
- **Verdict note:** approval pause and resume work as published.

### Cloud workspace, eve build and eve start, hard restart (local file store)

Node 24 · stand-in model · **Verdict: Shelf**

- **Time:** build 2.8 s (9.7 MB server); restart 0.8 s; yes to tool run 152 ms after the restart (Tested)
- **Cost:** $0 (Tested)
- **Quality:** with every server process killed while paused, the tool had not run; after the restart the stream still showed paused and not settled; the yes ran the tool once and the turn completed. 0 processor ticks over 10 s while a session sat paused (Tested).
- **Verdict note:** a stop survives a crash. Kill the child server too when testing restarts.

### Cloud workspace, eve eval, deny path

Node 24 · stand-in model · **Verdict: Shelf**

- **Time:** 230 ms for the eval, 1.5 s wall including server start (Tested)
- **Cost:** $0 (Tested)
- **Quality:** 3 of 3 checks passed: one approval opened, the call ended `rejected`, the session succeeded; the tool's log was never written (Tested). A first draft of the check failed because a denied call does not count as "called"; the matcher needs `status: "rejected"` (Tested).
- **Verdict note:** evals can guard the approve, deny and restart behaviour on every change.

## 05 Use cases

### Now

- Nothing runs on it. A stop desk (one agent that holds a night build's stop open until a yes, then resumes the job) is now shown to work with a stand-in model (Tested).

### Later

- Block 4's phone alert: the stop reaches the phone with Approve and Change, waits with no compute, and the answer is written back for the next night run (Assumed).
- An always-on helper between chats, answering from the phone or on a schedule through the existing Project State, GitHub and cbrain doors (Assumed).

### Cannot

- Run on the Claude subscription: real model calls bill by key or credits (Published).
- Drive apps on the PC's desktop: it runs on a server (Assumed).

## 06 Requirements check

| Speed run | Answer | Path |
|---|---|---|
| arch-renders | **Not this tool's job** | It makes no renders or clips (Assumed). |
| revit-model-states | **Not this tool's job** | Same (Assumed). |
| family-arcade | **Not this tool's job** | Games are browser pages; eve runs agents on a server (Assumed). |
| game-dev | **Not this tool's job** | Same (Assumed). |
| maker-build | **Not this tool's job** | It builds no hardware guides (Assumed). |

It serves no listed speed run, so it waits for block 4 (Assumed).

## 07 Risks and cover

- **Model spend outside the subscription.** Cover: keep the stand-in model for tests; real use waits on a yes to a monthly figure with an AI Gateway budget cap. The scaffold defaults to a paid model, so change it first (Tested / Published).
- **Tools run without approval unless told.** Cover: mark every send, delete or resume tool `always()` (Published).
- **Fast-moving releases.** Eleven minor versions in the month since 1.0, and some APIs marked experimental. Cover: pin the version and keep the approve, deny and restart evals (Tested / Published).
- **Silent channel failures.** Cover: a stack-inspector check that pings the channel (Published / Assumed).
- **Telemetry on by default.** Cover: `eve telemetry disable` in setup (Published / Tested).
- **Open auth by mistake.** Production refuses unsigned callers by default (Tested); the `none()` used in this test is for localhost only.

## 08 If adopted

- **What gets built:** one eve agent in its own repo on the existing Vercel team: a stop desk with one approval-gated resume tool, one phone channel, a write-back to Project State, and the three evals from this test.
- **Dollars:** framework $0; Vercel usage small at this volume; model use is a monthly figure for a yes first (Assumed).
- **Your hours:** one sign-in for the chat app channel, one for the model key, then answering stops (Assumed).
- **Proof of done:** a real night-build stop reaches the phone, is approved there, survives a redeploy while waiting, and the job resumes, with the trace showing every step.

## 09 Sources

- Discovery Brief: Always-on Agents That Wait for a Yes - eve (Vercel) (vercel-eve), 2026-12-12.
- Talk: "Inside Vercel's AI-era playbook: 'Recursive Founder Mode'", https://www.youtube.com/watch?v=DdbCtAScTsk
- npm registry entries for `eve` (1.11.0, publish dates, licence, engines) and `node` (24.24.0), read 2026-12-12.
- eve's bundled docs in the installed package (1.11.0): human-in-the-loop, sessions and streaming, execution model and durability, evals, telemetry.
- https://github.com/vercel/eve and https://vercel.com/docs/frameworks/agents/eve.md (via the brief).
- Not re-checked on the maker's pages: price and plan limits, carried from the brief written today.
- Test kit: `Chooch333/arch-renders` (private), `lab/always-on-agents-eve/test-kit.md`.
