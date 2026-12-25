---
title: "Always-on Agents That Wait for a Yes - eve (Vercel)"
type: discovery-brief
discovered: 2026-12-12
tools: [vercel-eve]
brief_url: ""
draft: false
mode: unattended
---

# Always-on Agents That Wait for a Yes - eve (Vercel)

Discovery Brief · 2026-12-12 · unattended first look

Judged as a home for always-on agents: agents that live on a server, reach a person on a chat app, wait for an approval without running, and keep working through restarts, compared with how the stack's Vercel parts and Claude Code runs do that today. Read from the talk's transcript ("Inside Vercel's AI-era playbook: 'Recursive Founder Mode'", Guillermo Rauch, Vercel's CEO, on the Knuckle Up with Nakul channel), then eve's own pages and two people's write-ups. The talk is mostly about leadership and hiring; eve is the one tool it names as the way Vercel runs its internal agents, with one front door ("There's just one place to go," Rauch) routing each ask to the right agent.

Evidence marks: **Published** = from the talk's transcript, eve's own pages or a user's write-up, checked today. **Assumed** = our judgment. **Inferred** = Claude's own answer to a use-case question, given unattended. Nothing here is Tested.

## What it is

**eve** is Vercel's open-source framework for building agents (an agent here is a program where an AI model decides which tools to call, in a loop, until a job is done). *Published.*

- **An agent is a folder.** `instructions.md` is who it is; each file in `tools/` is one thing it can do; each markdown file in `skills/` is a procedure loaded only when needed; `connections/` points at MCP servers (the standard plug for giving a model tools) or APIs; `subagents/` are helpers it delegates to; `channels/` are where it talks (Slack, Teams, Discord, Telegram, iMessage, GitHub, Linear, web chat, plain HTTP); `schedules/` start it on a timer. *Published.*
- **Durable sessions.** Every conversation is saved step by step, so it survives a crash or a redeploy and resumes where it stopped. *Published.*
- **Approvals that wait.** Any tool can be marked as needing a person's yes; the agent pauses, "indefinitely if it has to, without consuming any compute", and carries on once approved. On Slack the approval is a button only the right person can press. *Published.*
- **A sandbox** (a walled-off computer) for any code the agent writes, separate from the agent itself. *Published.*
- **Traces and evals.** Every run records each model and tool call in order; evals (scored test files) can gate every deploy. *Published.*
- **Memory across sessions**, multi-person sessions, extensions to share tools and skills between agents, and a coding extension that follows a repo's `AGENTS.md`. *Published.*

Vercel says it runs more than a hundred internal agents on eve, with V in Slack as the router in front of them. *Published* (maker's claim).

## Verdict by tool

| Tool | Verdict | Come back when |
|---|---|---|
| eve (Vercel) | Shelf | block 4 (stop inbox with phone alert) is being built, or a second always-on agent is planned beside today's Vercel functions; then a test run with a mock model, before any spend on model use |

Not Never: it is free, Apache-2.0 licensed, and runs from the command line with no screen. Model use for deployed agents is billed outside the Claude subscription; that is a price question, which makes a Shelf, not a Never. *Published / Assumed.*

## Where it fits

**Harness:** s03 (you react: a stop that waits for an answer), s10 (iterate alone: runs that keep going), b04 (stop inbox with phone alert), b03 (wake-up set: schedules), b06 (planner, builder, checker: subagents), b15 (health check: traces), b17 (rubric per domain: evals). *Assumed.*

**Stack parts, by id:** vercel (where it would run), email-watcher, email-approval-gate and archivist (today's own-built approval and filing flow), stack-inspector (timed checks), cbrain-mcp, project-state-mcp and github-mcp (tools an agent would connect to), night-builds and overnight-runner (the work that today waits on a person). *Assumed.*

## What we could use it for

**Now** (Inferred):
- Nothing runs on it today. The first fitting job is a stop desk: one agent that gets a stop from a night build or a first look, puts it on a phone chat app with Approve and Change buttons, waits without running, and resumes the job on the answer. That is block 4's missing phone alert.
- Use-case answers (Inferred): (1) Replace the night run's Claude Code sessions with eve agents? No: those run on the Claude subscription, and eve agents bill model use separately. (2) Is the use an always-on agent that reaches a person by phone and waits for a yes? Yes, that is where it adds something the stack lacks. (3) Build one front door routing to every part, like V? Not now: the Operators in chats already play that role; later, if the parts multiply.
- Uses not asked about: evals as a b17 rubric gate for prompt changes; its traces as the per-step record agent-event-ledger waits on; schedules as b03 wake lines; email-approval-gate's approval wait rebuilt on eve's approvals instead of own code.

**Later** (Inferred; Tech Scout):
- A stop that reaches the phone and wakes its own job: a night build's stop goes to a small eve agent on vercel, which sends Approve / Change to the phone and pauses with no compute; the answer is written back through project-state-mcp as the event for an event-only wake line (night-run step 6c, which today has nothing to fire it), and overnight-runner resumes at that step. Joins b04, b03, s03, s10. First: a mock-model test run, a yes to the per-stop model cost, and the channel and key clicks only the person can make. *Inferred.*
- An always-on helper between chats: an agent-library skill rewritten as an eve agent folder (instructions, skills, connections to the existing project-state-mcp, github-mcp and cbrain-mcp doors, a schedule) that answers a message from the phone or acts on a schedule without a chat being open. Joins vercel, the three doors and s10. First: the stop-desk test above shows the shape works, and a monthly cost figure for an agent that runs every day. *Inferred.*
- Added 2026-12-25 from a second talk (Andrew Qu, Vercel; Tech Scout): skills written from the questions that keep coming back. A weekly pass counts the questions asked again across chats and drafts one skill for each that passes a set count, so the next chat starts with the method instead of working it out again. The idea is Vercel's, where a recurring job turned recent queries into roughly 100 skills; it does not need eve. Joins chats, project-state, the claude-dreaming row (the same pass, reading questions as well as corrections), inspector-repairer, b16, b17 and s02. First: a hand count over one month of chats showing enough repeats, drafts only, each tried with and without the skill, and no question wording or names in a public file. *Inferred.*
- Left out: eve's traces and deploy evals as the event log and b17 check (they cover only work that runs inside eve, and the night run stays in Claude Code; agent-event-ledger's own route fits better); email-approval-gate rebuilt on eve approvals (listed under Now). *Inferred.*

**Cannot:**
- Run on the Claude subscription: deployed model calls go through a key or provider credits. *Published.*
- Drive PC-only apps: it runs on a server or in a sandbox, not on the PC's desktop. *Assumed.*

## What we checked

| Fact | Finding | Mark |
|---|---|---|
| Maker | Vercel (makers of Next.js); repo github.com/vercel/eve | Published |
| Age and version | Public preview 2026-06-17 (Ship, London); 1.0 generally available 2026-11-17 after 230+ releases; semantic versioning, experimental APIs may still change | Published |
| Users | 6.3k stars, 712 forks, 365 open issues on 2026-12-12 | Published |
| Licence | Apache-2.0; company use allowed | Published |
| Price | Framework free; running it bills the Vercel services it uses (Functions, Workflows, Sandbox, AI Gateway, Blob, tracing) plus model use. Maker estimate: a 50-turn session about 1.3¢ in workflow cost, before model use. On the Hobby plan schedules run at most daily (user report) | Published |
| Model access | A ChatGPT subscription, a Vercel account, or an AI Gateway, OpenAI or Anthropic key; deployed agents can use Claude or ChatGPT API credits through Vercel's bring-your-own-key | Published |
| Runs with no screen | `eve init --non-interactive`, `eve dev --no-ui`, an HTTP session API, `eve eval`, `eve deploy` | Published |
| Where it runs | Vercel by default; self-hosting with session storage in Postgres, Redis, MongoDB or SQLite-style stores; local sandbox on Docker, microsandbox or just-bash | Published |
| Needs | Node.js 24 or newer | Published |
| Tech Scout | Seated 2026-12-12 (night First look, full mode): could_unlock and the Later section filled, all Inferred; README re-read at github.com/vercel/eve | — |

## What else does this job

- **The stack today:** own-built Vercel functions on timers (email-watcher, stack-inspector) and an own-built approval wait (email-approval-gate); Claude Code cloud runs on the subscription for the night work; no phone alert for a waiting stop (s03). *Published* (stack briefing).
- **Claude Code Remote Control** and **Rex** (on the shelf): reach a session from the phone, but they do not hold a stop open as an approval button. *Published* (shelf rows).
- **Factory Workstreams** and **Infinitary** (on the shelf): lead-and-crew build systems, not always-on agents. *Published* (shelf rows).
- **Mastra, LangGraph, Inngest AgentKit:** other agent frameworks with durable runs; Mastra is the closest TypeScript rival and runs anywhere. *Published* (The New Stack, 2026-06-17).
- **A phone stop alert through parts already on the plan:** a $0 route through the existing Project State door and a phone notice was proposed on 2026-12-11 for the same stop alert; it is the known route if its push works, and eve the one that needs a test. *Assumed.*

## What others are building with it

- **Zachary Proser** (2026-06-24, zackproser.com): three eve agents for his website (content, operations, growth), each in its own repo on Vercel, joined to Slack through Vercel Connect plus Plausible, Resend and Typefully. They hand work to each other over HTTP, and he approves public actions from his phone in Slack. He built them with Claude writing and Codex reviewing. Shown running, with honest friction: a Slack trigger path that fails silently, version drift in the beta, and daily-only schedules on Hobby.
- **Johnny Z** (2026-06-22, dev.to): a shopping-assistant agent with a custom channel that exposes eve over the AG-UI protocol (the event format CopilotKit front ends use), plus a walk-through of swapping session storage to Postgres for self-hosting. Shown working in the terminal UI, with sample code.

## Requirements check

- **arch-renders, revit-model-states:** not this tool's job; it makes no renders or models. *Assumed.*
- **family-arcade, game-dev:** not this tool's job; games are browser pages, and eve runs agents on a server. *Assumed.*
- **maker-build:** not this tool's job today. *Assumed.*
- It serves no listed speed run, so this is a Shelf with a "maybe, when…" naming block 4. *Assumed.*

## Risks and cover

- **Model spend outside the subscription.** Cover: test with a mock model first; any real model use waits on a yes to a monthly figure, with an AI Gateway budget cap. *Published / Assumed.*
- **No default limit on steps in one turn** since version 1.26.0 (checked 2026-12-25), so one runaway turn on a paid model costs more. Cover: set a step cap and a budget cap before any paid model. *Published / Assumed.*
- **Writes run without approval unless told.** "eve runs a tool call without approval unless you set a policy." Cover: mark every send, delete or publish tool as needing approval. *Published.*
- **Self-modification** (the agent proposing changes to its own code). Cover: leave it off, or allow draft pull requests only. *Published / Assumed.*
- **Silent channel failures.** A wrong trigger path means messages never arrive and nothing errors. Cover: a stack-inspector check that pings the agent's channel. *Published / Assumed.*
- **Tied to Vercel services on the hosted path.** Cover: the self-host route with Postgres session storage (the stack already has Supabase). *Published / Assumed.*

## If adopted

- **What gets built:** one eve agent in its own repo on the existing Vercel team, a stop desk with one phone channel. It takes stops from Project State, shows them with Approve and Change, and resumes the waiting job on the answer.
- **Dollars:** framework $0; Vercel usage small at this volume; model use is a figure for a yes first.
- **Your hours:** one sign-in for the chat app channel, one for the model key, then answering stops.
- **Proof of done:** a stop from a night build reaches the phone, is approved, and the job resumes, with a redeploy in between, and the trace shows every step.

All *Assumed* unless marked.

## Test run, if we do one

- **Test problem:** can an eve agent, run by Claude with no screen, hold a stop open until a yes comes, survive a restart in between, and leave a trace of each step?
- **Input:** a made-up stop record; one tool marked as needing approval; one schedule; one eval file.
- **Variants:** local file session storage vs Postgres storage; approval sent over the HTTP API vs a chat channel; a mock model (no spend) first, a real model only after a yes.
- **Questions only a test can settle:** whether `eve init` and `eve dev --no-ui` run in the cloud workspace; whether a ChatGPT subscription login works without a screen; whether the approval comes back cleanly after a kill and restart; the cost per turn with a real model.
- **Run place:** the chat workspace (Node 24 and npm), or lab-run in `Chooch333/arch-renders` if the chat workspace cannot install it.

## Sources

- Talk transcript: "Inside Vercel's AI-era playbook: 'Recursive Founder Mode'", Guillermo Rauch, Knuckle Up with Nakul, https://www.youtube.com/watch?v=DdbCtAScTsk
- https://vercel.com/blog/introducing-eve (2026-06-17)
- https://vercel.com/blog/eve-is-now-generally-available (2026-11-17)
- https://vercel.com/docs/frameworks/agents/eve.md
- https://eve.dev/docs (Getting Started)
- https://github.com/vercel/eve and its issues page (read 2026-12-12)
- https://thenewstack.io/vercel-launches-eve-an-open-source-framework-that-treats-agents-as-directories/ (2026-06-17)
- https://zackproser.com/blog/reviewing-vercels-eve-agent-framework (2026-06-24)
- https://dev.to/stormhub/agent-with-vercels-eve-framework-3c2l (2026-06-22)
- Shelf rows claude-code-remote-control, rex, factory-workstreams, infinitary, agent-event-ledger; cbrain `docs/advisor/stack-briefing.md` (read 2026-12-12)
