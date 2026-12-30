---
title: "Connections That Do a Whole Job in One Call - Workflow-Shaped MCP Tools (Neon's pattern)"
type: discovery-brief
discovered: 2026-12-30
tools: [workflow-shaped-mcp-tools]
brief_url: ""
draft: false
mode: unattended
---

# Connections That Do a Whole Job in One Call - Workflow-Shaped MCP Tools (Neon's pattern)

**Discovery Brief · 2026-12-30 · unattended first look**

Judged as a way to improve the connections the stack already runs, so a chat or a scheduled run finishes a common job in fewer steps. *Inferred.*

Read from the transcript of a Neon Postgres video ("MCP Just Got a Whole Lot Better"), plus public pages. The video itself was not watched.

Evidence marks: **Published** = from the transcript, a maker's own pages, our own code or another source checked today. **Assumed** = our judgment. **Inferred** = Claude's own answer to a use-case question, given unattended. Nothing here is Tested.

## What it is

**MCP** (Model Context Protocol) is the open standard that lets an AI chat use outside tools. An **MCP server** is the small service on the other end; Claude calls one a connector. Each thing it can do is a **tool**.

This is a design practice, not a product. The video's argument (*Published, transcript*):

1. **The old way.** Servers made one tool per API endpoint (one per small operation). Hundreds of tool descriptions filled the chat's working memory, and similar names confused the model.
2. **What changed.** Chat apps now handle much of that themselves. **Progressive discovery** loads a tool's description only when it is needed. **Code mode** lets the model write a short script that chains several tools and reads back only the result.
3. **What still matters.** If a common job takes several calls in a set order, the model works the order out again every time. The server should offer that job as one tool, beside the small ones.

Neon's example: a database branch takes three calls (create it, attach compute, get the connection string). Neon offers them as one. Its open package, `@neon/tools`, holds both kinds of tool and feeds its own MCP server and two agent frameworks.

The video's summary: "the server is controlling what tools are available, but then the client handles discovering and executing those tools."

## Verdict by tool

| Tool | Verdict | Come back when |
|---|---|---|
| Workflow-shaped MCP tools | **Shelf** | Test run: one whole-job tool added to a copy of a stack server finishes a real multi-step filing with the same result, in fewer calls and fewer tokens than the small tools; and, when one step is made to fail, it names what landed and a rerun finishes with no duplicates |

- **Not Never:** it is a free practice, and Claude can build it with no screen. *Assumed.*
- **`@neon/tools` gets no row of its own.** It only operates Neon databases, and the stack briefing lists none. It is the worked example. *Published / Assumed.*

## Where it fits

**Harness** (*Assumed*):
- **s10 (iterate alone):** unattended runs repeat the same filing steps most often.
- **s11 (deliver):** recording a result is a chain of small calls today.
- **b16 (one skill per tool pack):** some of a skill's "do these in order" steps could move into the tool.
- **b19 (pre-approved command lists):** one named job is easier to approve than a string of general writes.

**Stack parts, by id:**
- **github-mcp:** 23 tools. One is already shaped this way: `replace_in_file` reads, checks, edits and saves in one call. Two gaps remain. Saving takes one call and one commit per file, or per edit. Our tool for starting a workflow returns no run number, so following it takes more calls; GitHub itself has returned one on request since 2026-02-19. *Published (our code, read today).*
- **project-state-mcp:** 54 tools, mostly one per operation. *Published (our code) / Assumed (reading of it).*
- **overnight-runner, night-builds:** the heaviest repeat users. *Assumed.*
- **chats, build-chats:** would gain the same shortcuts. *Assumed.*
- **cbrain-mcp:** same family of server; its code was not read. *Assumed.*

## What we could use it for

**Now** (*Inferred*):
- **Save several files in one commit and read them back**, as one github-mcp tool. One commit covers one repository only, so a job that writes to two still takes two.
- **Start a workflow and return its run number**: a small fix to the github-mcp tool that already starts one, not a new tool.
- **Describe what each tool returns.** The MCP guide asks servers to publish an output description so code mode can use results precisely. We found none in the two servers read. *Published (guide, our code).*

**Later** (*Inferred*; Tech Scout):
- **A night helper files its own result through one narrow tool**, joining `standard-agents`, github-mcp and overnight-runner. The limited-helper half is unproven.
- **Each whole-job tool writes a start and end record**, giving `agent-event-ledger` part of the run point it waits on. It covers tool steps only, not the model's reasoning.
- **A long job answers with a job number and reports back when done**, joining `mcp-skills-and-tasks`; `dbos` could hold its place after a crash. Both need server work first.

**Cannot:**
- **Rely on code mode in scheduled runs.** In Claude Code it is experimental and off by default. It works only in an interactive terminal session, not in cloud sessions, the desktop app or VS Code. *Published.*
- **Fix a job whose steps need judgment between them.** Only fixed sequences belong in one tool. *Assumed.*

## What we checked

| Fact | Finding | Mark |
|---|---|---|
| Maker of the example | Neon, a Postgres database company. The launch post is by Andre Landgraf | Published |
| Age | `@neon/tools` launched 2026-09-03 and is at version 4.0.2 | Published (blog, npm) |
| Licence and price | `@neon/tools` is Apache-2.0; the Neon MCP server repo is MIT with 667 stars. Company use is allowed. The practice costs nothing | Published / Assumed |
| Size of Neon's server | 104 tools: 85 generated and 19 written by hand, in 12 categories that can be switched off | Published |
| Neon's proof | The Neon pages we read give no before-and-after token or success figure | Published |
| Progressive discovery | The official MCP guide recommends it once tool descriptions pass about 1% to 5% of working memory. Claude Code does it by default, so extra tools cost little there | Published |
| Code mode in Claude Code | The video says agents such as Claude Code are implementing it. Anthropic released it as an opt-in beta on 2026-11-12 | Published |
| Anthropic's own advice | Same direction: a few tools aimed at whole jobs, each doing several operations inside | Published |
| Runs with no screen | Yes, for the server work | Assumed |
| Reading done | Full transcript, 12 web pages, two stack servers' code, the stack briefing, the harness map and matching shelf rows | n/a |
| Tech Scout | Judged by the Tech Scout expert on 2026-12-30: keep Shelf, test a failed step too | n/a |

## What else does this job

- **Written steps in a skill.** This is today's way. It is easy to change, but the model still makes every call. *Assumed.*
- **A script in the session.** Claude Code can already run a script that does many steps, where it has the access. It does not help ordinary chats. *Assumed.*
- **Code mode.** It chains any tools without changing the server, but only where it runs (see Cannot). *Published.*
- **Merging tools.** One tool per subject with an "action" choice. This cuts the number of tools, which matters less where descriptions load on demand. *Published (examples below) / Assumed.*
- **Served skills and long jobs** (row `mcp-skills-and-tasks`). A companion: that row covers delivering the rules and waiting on slow work. *Published.*
- **Learning from tool history** (row `adaptive-mcp`). It could show which calls fail; a similar count could show which calls always travel together. *Assumed.*

## What others are building with it

Two findings, each a team reporting on its own server:
- **Amplitude, 2026-10-06** ([write-up](https://amplitude.com/blog/lessons-from-consolidating-our-mcp-server)). It started at 96 tools, which used 57% of one customer's working memory on connection. Saving a chart took a chain of calls. Of 18,703 users who queried data, 20% rendered a chart and under 5% saved it. Sixteen chart tools became four, with define-and-query in one call. Errors rose at first because the new tools check more; the team says recovery stayed high. The post gives no new save rate.
- **Doriku, 2026-07-06** ([write-up](https://dev.to/dorikuio/we-collapsed-76-mcp-tools-into-12-and-cut-per-session-context-cost-by-60-do)). 76 tools became 12, and the descriptions shrank from 38,818 to 15,514 bytes. Old names still work. The author says the new set was not based on a usage audit.

Both mainly merged tools. Neither measured the exact thing we would test: adding a whole-job tool beside the small ones.

## Requirements check

- **arch-renders:** not this tool's job.
- **family-arcade, game-dev, maker-build, revit-model-states:** not this tool's job. Their filing steps could get shorter, but no requirement depends on it.

All *Assumed.* No listed speed run needs it today, which makes it a Shelf, not a Never.

## Risks and cover

- **A job stops halfway and reports success.** Cover: save all files in one commit, or return exactly which steps finished. *Assumed.*
- **One approval covers more than it should.** Amplitude checks permission for each action inside a merged tool. Cover: do the same, and never bundle a delete. *Published / Assumed.*
- **Skills name today's tools.** Cover: add new tools and keep every old name working, as Doriku did. *Published / Assumed.*
- **Too many shortcuts bring the clutter back.** Cover: add one only for a chain seen repeatedly in real runs. *Assumed.*

## If adopted

- **What gets built:** one tool added to github-mcp (save several files and read them back) and one fixed (starting a workflow returns its run), with output descriptions. Then the filing skills are pointed at them.
- **Dollars:** $0 beyond existing hosting.
- **Your hours:** none expected; possibly a few minutes to refresh the connector.
- **Proof of done:** one night's filing uses the new tool, the files match, and the count of calls drops.

All *Assumed.*

## Test run, if we do one

- **Test problem:** does one whole-job tool beat the small tools on a real filing job?
- **Input:** two made-up lab files to save, read back and confirm in a practice repository.
- **Variants:** (a) today's small tools; (b) the same tools plus one "save several and read back" tool; (c) one merged tool with an action choice.
- **Questions only a test can settle:**
  - How many calls and tokens does each variant use?
  - Does the model pick the whole-job tool without being told?
  - Does it recover cleanly when one file is refused?
  - Which chains really repeat in our own run history?
- **Run place:** the chat workspace, with a small local server and a local practice repository. No live connection is touched.

## Sources

- Video transcript: "MCP Just Got a Whole Lot Better", Neon Postgres channel, https://www.youtube.com/watch?v=BqRhBq-_kgE
- https://neon.com/blog/give-your-agent-neon-tools
- https://neon.com/guides/build-neon-mcp-server-with-tools
- https://neon.com/blog/is-mcp-good-yet
- https://github.com/neondatabase/mcp-server-neon
- https://registry.npmjs.org/@neon/tools/latest
- https://modelcontextprotocol.io/docs/2026-07-28/develop/clients/client-best-practices
- https://code.claude.com/docs/en/mcp
- https://code.claude.com/docs/en/code-mode
- https://claude.com/changelog/claude-code-code-mode
- https://www.anthropic.com/engineering/writing-tools-for-agents
- https://blog.github.com/changelog/2026-02-19-workflow-dispatch-api-now-returns-run-ids/
- https://amplitude.com/blog/lessons-from-consolidating-our-mcp-server
- https://dev.to/dorikuio/we-collapsed-76-mcp-tools-into-12-and-cut-per-session-context-cost-by-60-do
- Our own records: github-mcp and project-state-mcp tool code, lab/shelf/mcp-skills-and-tasks.md, lab/shelf/adaptive-mcp.md, the stack briefing and the harness map
