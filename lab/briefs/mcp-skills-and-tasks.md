---
title: "Rules and Long Jobs Delivered by the Stack's Own Connections - MCP's 2026 Version (Skills over MCP and Tasks)"
type: discovery-brief
discovered: 2026-12-26
tools: [mcp-skills-and-tasks]
brief_url: ""
draft: false
mode: unattended
---

# Rules and Long Jobs Delivered by the Stack's Own Connections - MCP's 2026 Version (Skills over MCP and Tasks)

**Discovery Brief · 2026-12-26 · unattended first look**

Judged as an upgrade to the connections the stack already runs, so they can hand a chat its working rules and carry long jobs, as well as list tools. *Inferred.*

Read from the transcript of a talk by David Soria Parra, co-creator of MCP, at Anthropic ("Why Agents Need Connectivity, Not Better Models"), plus the makers' public pages. The video itself was not watched.

Evidence marks: **Published** = from the transcript, the makers' own pages or another source checked today. **Assumed** = our judgment. **Inferred** = Claude's own answer to a use-case question, given unattended. Nothing here is Tested.

## What it is

**MCP** (Model Context Protocol) is the open standard that lets an AI chat use outside tools. An **MCP server** is the small service on the other end; Claude calls one a connector. The stack runs several. *Published.*

The talk argues that models are now good enough for long work, so the limit is what they can connect to. It covers four things. *Published (transcript):*

1. **A stateless core.** Each request stands alone, with no opening handshake and no session to remember. This shipped as the 2026-07-28 version of the standard.
2. **Tasks.** A server can answer "started, here is the job number" and hand back the result minutes or hours later. The speaker describes this as calling a server "as an agent".
3. **Skills over MCP.** A server can deliver skills (written instructions plus supporting files) beside its tools. The speaker is "personally the most excited" about this one, and says it could make one company-wide home for skills.
4. **Identity and permission** for agents acting on someone's behalf. He calls it the largest share of the current work.

**What has changed since the talk.** Tasks, and Elicitation (a server pausing to ask the person a question), became generally available in Claude on 2026-11-24. Skills over MCP followed on 2026-12-18. *Published.*

## Verdict by tool

| Tool | Verdict | Come back when |
|---|---|---|
| MCP 2026-07-28 with Skills over MCP and Tasks | **Shelf** | Test run: a separate deployed copy of one stack server on the 2026-07-28 version, added as a connector, has one skill load unprompted in a new chat and one three-minute job report back unprompted, while an older client still lists every tool. Judge the two halves separately; either can earn its own next step |

- **Not Never:** it is free and open, Claude can build and run it with no screen, and it is live on the plan type the stack uses. *Published / Assumed.*
- **The stateless core alone is not a reason to upgrade.** Two of the stack's servers already keep no session, and Claude Code still connects to servers on older versions. The value is in Skills and Tasks, which both need the new version. *Published (docs, our code) / Assumed.*

## Where it fits

**Harness** (*Assumed*):
- **s02 (pick lane)** and **b16 (one skill per tool pack):** the instructions for a tool travel with the tool.
- **s10 (iterate alone)** and **b03 (wake-up set):** a long job reports back by itself, so no session has to keep checking.
- **s03 (you react)** and **b04 (stop inbox):** a job can stop and ask, but only where someone is there to answer.

**Stack parts, by id:**
- **project-state-mcp, cbrain-mcp:** hand-written servers on an earlier version of the standard, offering tools only. Each needs the upgrade before it can serve a skill or a task. *Published (our code, read today).*
- **github-mcp:** built on the older generation of the official library, so it needs the upgrade too. It can already start a workflow, which makes it the natural first place for a task. *Published (our code) / Assumed (fit).*
- **chats, build-chats:** where a served skill could load. *Published (support list) / Assumed (fit).*
- **agent-library:** the source the served copy would be made from. *Assumed.*
- **overnight-runner, night-builds:** can use Tasks but not served skills (see Cannot). *Published.*

## What we could use it for

**Now** (*Inferred*):
- **project-state-mcp carries its own check-in and plan rules.** A chat with the connection sees the skill listed and loads it when needed, instead of fetching rule files first.
- **github-mcp's "run a workflow" returns a task.** The chat carries on and picks up the result when the run ends.

**Later** (*Inferred*; Tech Scout): start a long scripted job from a chat, leave, and return to its result or its one question. This joins Tasks with `dbos`, project-state-mcp and supabase. The `dbos` row can park a job at a step, but lacks a sender to turn an answer into a wake-up. A task's question could be that sender, for jobs a person starts. First, one scripted job must be split into code steps, the server must store job state outside itself, and a real chat must show the question and return the answer. Claude's cloud tracking stops after seven days, so the job's record must live in the database. Second, smaller: a ChatGPT reviewer could read the same served rules as Claude, joining `agent-plugins-standard` and `openai-mcp-extensions`. MCP's client list marks ChatGPT's skill support partial; whether it reads live or keeps a copy is unchecked.

**Cannot:**
- **Deliver skills to scheduled runs.** Claude's docs list scheduled tasks, `claude -p`, GitHub Actions and the Agent SDK as unsupported. The night run and the daily jobs must keep reading rules from files. *Published.*
- **Ask a question from a scheduled run.** Nobody can answer there, and the question can cancel the task. *Published.*
- **Load skills in every chat.** Served skills do not load in most chats with the model picker on Auto, or without a supported model. *Published.*
- **Keep every skill feature.** Fields such as `allowed-tools`, `hooks` and `model` are ignored in a served skill. *Published.*

## What we checked

| Fact | Finding | Mark |
|---|---|---|
| Maker | Open standard hosted by the Agentic AI Foundation. The speaker is a lead maintainer, at Anthropic | Published |
| Age | MCP launched November 2024. The current version is dated 2026-07-28. Skills over MCP has been generally available in Claude for eight days | Published |
| Use | Over 700 million library downloads a month and over 10,000 connectors for Claude, by Anthropic's count | Published |
| Price and licence | Free. The official TypeScript server library is 2.6.0 (2026-12-17), Apache-2.0, so company use is allowed | Published (npm) |
| Plans | Skills, Tasks and Elicitation are on for Pro, Max and Ultra. Team and Enterprise differ | Published |
| Where served skills load | Claude chats on web, desktop and phone (in the combined chat and Cowork experience); Claude Code in a terminal, VS Code, the desktop app, and cloud sessions a person starts | Published |
| Where Tasks work | New claude.ai chats, cloud sessions you start, and cloud scheduled tasks you create, through claude.ai connectors on the new version. Servers set in a repo file or a plugin get no tasks in cloud sessions. Claude tracks a task for seven days | Published |
| What a server must add | The 2026-07-28 version, a discovery reply, skill list and get calls, and file reads with a checksum for every file. Library 2.5.0 and later does this | Published |
| Limits | 100 skills per server; 512 files and 16 MiB per skill | Published |
| Runs with no screen | The server side, yes. Adding or reconnecting a connector is the owner's click | Published / Assumed |
| Reading done | Full transcript, 12 web pages, three stack servers' code, the stack briefing and the matching shelf rows. The 2026-12-18 release was confirmed from the update note on Anthropic's article; its own changelog page was seen by title only | n/a |
| Tech Scout | Seated; `could_unlock` and Later filled; nothing tried hands-on | n/a |

## What else does this job

- **Fetching rule files at the start of a chat.** This is today's way. It works everywhere, scheduled runs included, but relies on each chat doing it. *Assumed.*
- **A line of standing instructions from the server.** A server can send a short note when it connects, pointing at the rules. It is a much smaller change, but it is only a pointer. *Assumed.*
- **Plugins** (row `agent-plugins-standard`). Anthropic advises a plugin when a skill is the same for every user, and a served skill when the content depends on the user's account. For rules that never vary, that advice favours a plugin. *Published.*
- **Clickable answers** (row `mcp-apps`). A sister extension that shows a page; it carries no rules or long jobs. *Published.*
- **Claude Code's own backgrounding.** Tool calls longer than two minutes already move to the background in interactive sessions, but that job is lost when the session ends. A task on a remote server keeps running. *Published.*

## What others are building with it

One finding met the bar:
- **AgentsRoom, 2026-11-30** ([write-up](https://agentsroom.dev/blog/skills-over-mcp-claude-code-tested)). They served one release-notes skill to Claude Code from a small FastMCP server (a Python library) and ran it beside a local copy. They showed the numbers: same result, five model requests against four, and 22% more input tokens. A second server on the official TypeScript library 2.4.0 connected, but its skill never appeared. One task, one run each.

Company examples in Anthropic's announcement (Shopify, HubSpot, ZoomInfo, Supabase) are the maker's claims and are not counted.

## Requirements check

- **arch-renders:** not this tool's job. A conceptual path exists for its long steps: a render could run as a task and report back when finished. *Assumed.*
- **family-arcade, game-dev, maker-build, revit-model-states:** not this tool's job. *Assumed.*

No listed speed run needs it today, which makes it a Shelf, not a Never.

## Risks and cover

- **Two copies of the rules drift apart.** Cover: generate the served copy from the library, never edit it by hand. *Assumed.*
- **A served skill can change at any time and can tell Claude to run code.** Cover: serve only from the stack's own servers, only text that is already public, and limit who can change it. *Published (risk) / Assumed (cover).*
- **The upgrade touches a connection every chat depends on.** Cover: build it on a separate copy, keep answering the older version, and switch only after a pass. *Published (docs say keep the older version) / Assumed.*
- **A skill can fail to show with no error.** Cover: the docs say to serve through the library's `createMcpHandler` or `serveStdio`, and that a connector's skills can take a day to appear. *Published.*
- **The library's skills need tidying first.** Our 2026-12-08 check found none of 54 passed the skill-format checker as written, and 13 lacked a description. Cover: convert only the one or two served. *Assumed (carried from the `agent-plugins-standard` row; not re-run).*

## If adopted

- **What gets built:** project-state-mcp moved to the 2026-07-28 version with one served skill made from the library, then github-mcp's workflow tool answering as a task.
- **Dollars:** $0 beyond existing hosting.
- **Your hours:** about 15 minutes, to reconnect the connector and approve the skill if asked.
- **Proof of done:** a new chat that was told nothing about the rules loads the skill from the connection and checks in correctly; a workflow started from a chat reports its result unprompted; older clients still work.

All *Assumed.*

## Test run, if we do one

- **Test problem:** can a small server on the 2026-07-28 version deliver one skill and finish one long job as a task, while still answering older clients?
- **Input:** one check-in skill in the standard format, and a made-up job that takes three minutes.
- **Variants:** (a) rules fetched from files, as today; (b) a line of standing instructions; (c) a served skill.
- **Questions only a test can settle:**
  - Does the official library, 2.5.0 or later, now show its skill in Claude Code, where 2.4.0 did not?
  - Does Claude load the skill unprompted at the right moment, more reliably than (a) or (b)?
  - Does the served skill cost more to read than the files do today?
  - Does a task's result reach a scheduled run before that run ends?
  - Does an older client still list and call every tool?
- **Run place:** a local server in the chat workspace can prove the server side only. The rest needs a separate deployed copy added as a connector, which is one click for the owner.

## Sources

- Talk transcript: "Why Agents Need Connectivity, Not Better Models - David Soria Parra, Co-creator of MCP, Anthropic", Agentic AI Foundation channel, https://www.youtube.com/watch?v=3LwylP2as8A
- https://blog.modelcontextprotocol.io/posts/2026-07-28/
- https://claude.com/resources/articles/bringing-mcp-2026-07-28-to-claude
- https://claude.com/resources/articles/skills-over-mcp-tasks-and-more (updated 2026-12-18)
- https://claude.com/changelog/mcp-servers-now-deliver-skills
- https://claude.com/changelog/skills-from-mcp-servers-are-generally-available (title only)
- https://claude.com/docs/connectors/building/skills.md
- https://code.claude.com/docs/en/mcp
- https://modelcontextprotocol.io/extensions/skills/overview.md
- https://modelcontextprotocol.io/extensions/tasks/overview.md
- https://modelcontextprotocol.io/extensions/client-matrix.md
- https://thenewstack.io/mcp-skills-tasks-claude/
- https://agentsroom.dev/blog/skills-over-mcp-claude-code-tested
- npm registry entry for `@modelcontextprotocol/server` (read 2026-12-26)
- Our own records: lab/shelf/agent-plugins-standard.md, lab/shelf/mcp-apps.md, the stack briefing and the harness map
