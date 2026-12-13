---
title: "Scheduled Jobs That Keep Running After the Chat Closes - Zapier MCP and Next Gen Zaps"
type: discovery-brief
discovered: 2026-12-13
tools: [zapier-next-gen-zaps]
brief_url: ""
draft: false
mode: unattended
---

# Scheduled Jobs That Keep Running After the Chat Closes - Zapier MCP and Next Gen Zaps

Discovery Brief · 2026-12-13 · unattended first look

Judged as a way for chats to build jobs that run on a schedule or on an app event, on someone else's servers, and as one connector that reaches apps the stack has no door for. Read from the transcript of a shared YouTube video (My First Million, "How a $5B founder is using AI (3 tutorials)", with Zapier co-founder and CEO Wade Foster), then Zapier's own docs, pricing and repos, and two outside write-ups. The video was read from its transcript only.

Evidence marks: **Published** = from the transcript or a page checked today. **Assumed** = our judgment. **Inferred** = Claude's own answer to a use-case question, given unattended. Nothing here is Tested.

## What it is

Zapier connects web apps to each other. In the talk, Foster demos its newer layer for AI agents. You describe a job to Claude, ChatGPT or Cursor. Zapier then writes it as a fixed workflow, mostly plain code with a model call only at the steps that need judgment, and runs it on its own servers, so no laptop or chat has to stay open. When a step breaks, an AI looks for the cause and fixes it. His example is a 6 am morning brief built this way: calendar, mail, notes and to-dos in, a Slack message out. He argues that this costs fewer tokens and gives the same result every time, where an agent redoing the job daily does not. *Published.*

Terms used below:
- **MCP** (Model Context Protocol): the open standard Claude uses to call outside tools.
- **Zap**: one Zapier workflow, made of a trigger (an event or a schedule) and the steps that follow it.
- **Task**: Zapier's billing unit. Roughly one successful app action or one outside call.

The product pieces: *Published.*
- **Zapier MCP**: a hosted MCP server (Streamable HTTP only, no SSE). Any MCP client can call more than 30,000 actions across more than 10,000 apps. Zapier holds the app logins. It has two modes. In agentic mode the AI finds and adds the actions it needs. In managed mode you pick a fixed set of actions.
- **Next Gen Zaps** (open beta): Zaps an agent builds, edits and deploys through MCP, or in a new Workflow Manager. They add loops, unlimited branches, steps written in TypeScript, step-level run history and versions. **Agentic management** retries a failed step. If it still fails, an agent works out what went wrong and either suggests a fix or applies it on its own (your choice). It still asks first before switching apps, sending data to a new place or swapping an app login.
- **Zapier SDK** (TypeScript) and **Zapier CLI** (`npx zapier`): the same actions with generated input types, plus raw API calls to about 3,000 apps, with Zapier adding the stored login.

A side finding: Foster's "war council" skill is published in `zapier/wade-skills` (MIT). It runs seven critic personas as sub-agents (three standing, four chosen per question) and returns a ranked recommendation. *Published.*

## Verdict by tool

| Tool | Verdict | Come back when |
|---|---|---|
| Zapier MCP + Next Gen Zaps | Shelf | a chat or night job needs an app the stack has no door for, or keeping the stack's own timed jobs and their repairs becomes the bottleneck; then a test run on the free plan, and Charles's yes to $19.99/month only if it is adopted |

Not Never. Claude can drive it with no screen (MCP over HTTP, SDK, CLI), the plugin repo is MIT, and nothing about it is unsafe. The parts that run today already do most of the job, which makes this a Shelf with a "maybe, when…" (verdict rule, 2026-11-29). *Published / Assumed.*

## Where it fits

**Harness:** *Assumed.*
- s10 (iterate alone): jobs that run while nobody is in a session.
- s05 (provision): app logins held by the service, never by the agent.
- b05 (secrets vault): the same login-holding idea.
- b15 (health check): run history, retries and proposed fixes.
- b19 (pre-approved command lists): managed mode, a fixed set of allowed actions.

**Stack parts, by id:**
- **chats, github-mcp, personal-gmail-mcp:** the doors chats have today. Zapier MCP would sit beside them as one door to many more apps. *Assumed.*
- **email-watcher, stack-inspector:** the stack's own timed jobs on Vercel, the same job a hosted Zap does. *Assumed.*
- **stack-repairer:** the stack's own break-then-fix loop, the counterpart of agentic management. *Assumed.*
- **overnight-runner, night-builds:** Claude Code cloud tasks that run agentically every night, the "agent redoes it each time" pattern the talk argues against for fixed jobs. *Assumed.*
- **gmail-out:** a hosted job's output would reach Charles this way, or through Slack. *Assumed.*

## What we could use it for

**Now** (Inferred):
- Not for jobs the stack already times. GitHub Actions, Vercel timers and Claude Code cloud tasks run them at no added cost.
- As a door, only when a chat needs an app with no MCP in the stack. One connector instead of building a server per app.
- Copy the pattern into our own jobs: write the fixed part as code and keep the model call to the one step that needs judgment.

**Later** (Inferred; Tech Scout):
- An outside event that wakes a parked night job: a hosted Zap watches one app (a reply, a new file, a calendar change) and writes a wake event into project-state, so night-run step 6c's event-only wake lines, which nothing fires today, finally have a source, and overnight-runner or night-builds resume at the step they parked on. Joins overnight-runner, night-builds, project-state, project-state-mcp, the workshop-before-factory and agent-event-ledger rows, b03 and s10. First: a free-plan test that a one-action Zap can make that write without Zapier holding a broad database key (a code or webhook step may need the paid plan), and the night run writing one event per step. *Inferred.*
- A third route for the phone stop alert (b04, s03): the night run hands a stop to a Zap that sends it to the phone with an approval step and writes the answer back through project-state-mcp. It sits beside vercel-eve's stop desk and the $0 Project State route proposed 2026-12-11; all three stay on the picture, this one "known, plug in" once Zapier is signed in. First: a test run on made-up stops, and a yes to $19.99/month, since an approval step needs a multi-step Zap; the per-call task meter from 2027-01-05 is a cost line for c-stack. *Inferred.*
- Left out: moving email-watcher or stack-inspector onto Zaps (duplicates jobs that already run free, and adds a task meter); personal-gmail through Zapier (a third party would see personal mail); the war-council skill as a desk pattern (how experts are seated is another corner). *Inferred.*

**Cannot:**
- Run on our own servers: Zapier hosts every Zap. *Published.*
- Share a server with others without the Team plan or higher ($69/month). *Published.*
- Keep a Classic Zap's code step when it is imported. Since 2026-11-17 those steps stop with an error and have to be rebuilt. *Published.*

## What we checked

| Fact | Finding | Mark |
|---|---|---|
| Maker | Zapier, Inc. (founded 2011; about 730 staff per the talk) | Published |
| Version and age | Zapier MCP generally available; Next Gen Zaps in open beta (community roundup dated 2026-12-01); SDK in beta. The plugin repo `zapier/mcp` has 467 stars, 106 commits, MIT | Published |
| Price | Free plan: 100 tasks, Zapier MCP, Next Gen Zaps limited to 1 action per Zap. Professional from $19.99/month (750 tasks, multi-step, agentic management). Team from $69/month. MCP tool calls use no tasks until 2027-01-05 12 pm ET, then 1 task per successful call | Published |
| Next Gen billing | Zapier's page says building and running are free during early access. A third-party guide says task billing for Next Gen runs was set for 2026-12-01 17:00 UTC. The two disagree | Published |
| Company use | Commercial plans; SOC 2 Type II | Published |
| Runs with no screen | Yes, after a one-time OAuth sign-in and app connection by a person | Published |
| Clients | Claude Code, Claude Cowork, Cursor, Codex, Copilot CLI, Gemini CLI, VS Code | Published |
| Tech Scout | Seated 2026-12-13 by the night session (night first look, full mode): could_unlock and the Later section filled, all Inferred | — |

## What else does this job

- **The stack's own timers:** GitHub Actions and Vercel timed functions run code on a schedule today (email-watcher, nightly-loader, stack-inspector). Free within current plans, but every app connection is ours to build and keep working. *Published* (stack briefing, read today).
- **Claude Code cloud tasks:** scheduled agent sessions (overnight-runner, video-reader). Flexible, but they reason through the whole job on every run. *Published / Assumed.*
- **Native connectors and our own MCPs:** github-mcp, personal-gmail-mcp, project-state-mcp, cbrain-mcp. Each covers one service well. *Published.*
- **Other hosted automation tools** (Make, n8n): same kind of tool, not checked today. *Assumed.*

## What others are building with it

- Drew Sadik, GTM engineer at Proof (Zapier customer story, 2026-12-02). He had Claude rebuild a live inbound-reply Zap from the CLI: Salesforce and Clay lookups, one AI step to route and one to draft, prompts versioned in GitHub, and a Slack approval before anything sends. About 3 to 4 hours of work. He reports it running and that he never opened the editor. https://zapier.com/blog/proof-next-gen-zaps/ *Published* (a user's account, on the maker's blog).
- Rohit Ramachandran (rohitai.com, 2026-11-20): a repair guide for imported Zaps whose code steps broke after the 2026-11-17 change. Imports start with healing set to fix on its own, and tests run against live app logins. https://rohitai.com/blog/zapier-next-gen-code-step-repair *Published.*

## Requirements check

- **arch-renders, revit-model-states, family-arcade, game-dev, maker-build:** not this tool's job. It moves data between business apps and does not make or check anything visual or physical. *Assumed.*
- It serves no listed speed run today. That makes it a Shelf with a "maybe, when…", not a Never. *Assumed.*

## Risks and cover

- **Fixes go live with no one checking:** imported workflows start on "Automatically fix", and fixes may run live tests without asking. Cover: set Healing to "Suggest fixes". *Published.*
- **Tests touch real accounts:** a draft test sends real messages and writes real records. Cover: test against made-up sheets and a test inbox only. *Published.*
- **Costs start later:** MCP calls start using tasks on 2027-01-05, and Next Gen billing is in flux. Cover: stay on the free plan for any test, and any spend waits for Charles's yes to the monthly figure. *Published / Assumed.*
- **A third party holds the app logins and sees the data that passes through:** Cover: connect only made-up or low-risk accounts in a test, and keep personal mail on the existing door. *Assumed.*
- **Beta features change:** classic code steps already broke once on import (2026-11-17). Cover: build fresh rather than importing. *Published.*

## If adopted

- **What gets built:** one Zapier MCP connection for chats, plus one hosted job for an app the stack cannot reach today. Managed mode would limit it to a fixed set of actions.
- **Dollars:** $0 on the free plan (one action per Zap). $19.99/month for Professional if multi-step jobs and agentic management are needed.
- **Your hours:** the one-time Zapier sign-in and app connections, then answering proposed fixes now and then.
- **Proof of done:** a month of runs with no missed or doubled run and every failure either fixed or turned into a proposed fix.

All *Assumed.*

## Test run, if we do one

- **Test problem:** can a chat build, deploy and later repair a scheduled job on Zapier with less upkeep than the same job written as a stack timer?
- **Input:** a made-up daily digest that reads a test Google Sheet and writes a test email or Slack message.
- **Variants:** (a) a Next Gen Zap built from a chat through Zapier MCP; (b) the same job as a GitHub Actions script Claude writes; (c) a Claude Code cloud task that does the job agentically each day.
- **Questions only a test can settle:** tokens and minutes per run for each variant; what happens to each when a sheet column is renamed; whether "Suggest fixes" names the real cause; whether the chat can do the whole build with no screen after the one-time sign-in; tasks used per run.
- **Run place:** the chat workspace (MCP over HTTP), after a one-time Zapier sign-in by Charles on the free plan.

## Sources

- Transcript: "How a $5B founder is using AI (3 tutorials)", My First Million, with Wade Foster (Zapier), https://www.youtube.com/watch?v=TVpLs0F1zpA
- https://docs.zapier.com/mcp/home (last modified 2026-12-09)
- https://zapier.com/blog/zapier-mcp-vs-sdk/
- https://zapier.com/workflows
- https://zapier.com/pricing
- https://zapier.com/compare/zapier-vs-claude
- https://github.com/zapier/mcp
- https://github.com/zapier/wade-skills and https://www.skills.sh/zapier/wade-skills/war-council
- https://community.zapier.com/next-gen-zaps-144/everything-you-need-to-know-about-next-gen-zaps-54149
- https://zapier.com/blog/proof-next-gen-zaps/
- https://rohitai.com/blog/zapier-next-gen-code-step-repair
- https://createwith.com/tool/zapier/updates/zapier-healing-setting-controls-how-zaps-fix-errors
- cbrain `docs/advisor/stack-briefing.md` (generated 2026-12-11, read 2026-12-13)
