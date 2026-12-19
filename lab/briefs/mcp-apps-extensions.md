---
title: "Interactive Views Inside the Chat - MCP Apps and OpenAI MCP Extensions"
type: discovery-brief
discovered: 2026-12-08
tools: [mcp-apps, openai-mcp-extensions]
brief_url: ""
draft: false
mode: unattended
---

# Interactive Views Inside the Chat - MCP Apps and OpenAI MCP Extensions

Discovery Brief · 2026-12-08 · unattended first look (catch-up)

Judged as a way for the harness's own MCP servers (the doors chats use) to answer with a small page the person can click, instead of only text. Read from the talk's transcript ("Building Interactive Plugins With MCP Extensions", Martin Au-yeung of OpenAI, MCP Dev Summit, about 15 minutes) and the makers' public pages.

Evidence marks: **Published** = from the talk's transcript or the makers' own pages, checked today. **Assumed** = our judgment. **Inferred** = Claude's own answer to a use-case question, given unattended. Nothing here is Tested.

## What it is

Three layers, built on top of each other. Terms first:
- **MCP server**: a small service that gives an AI chat tools to call (read data, do actions). The harness already runs several (cbrain-mcp, project-state-mcp, github-mcp). *Published* (stack briefing).
- **MCP Apps**: the first official extension to MCP (January 26, 2026). A tool can point at a small web page (HTML, served as a `ui://` resource). The chat shows that page inside the conversation, sends it the tool's result, and lets the page call the server's tools and pass notes back to the model. Hosts at launch: Claude (web and desktop), ChatGPT, VS Code Insiders and Goose. *Published.*
- **OpenAI MCP extensions** (also called plugin extensions): OpenAI's own additions on top of MCP Apps, for ChatGPT only. Among them: **conversation panels** (the page stays open beside the chat), **extended model context** (what the person selects in the page is handed to the model), **composer mentions** (the person picks the server's items while typing), sidebar apps, file viewers, forms and deep links. *Published.*

The talk builds one plugin in three steps: a server whose tool returns go-kart race data as JSON, then an MCP App that draws it as a chart in the chat, then the extensions: a race replay open beside the chat, where selecting two cars and asking "what happened here?" sends the drivers and the moment to the model with no typing, plus turn names offered while typing. OpenAI also offers a "plugin creator" plugin that writes the metadata from a description. *Published.*

## Verdict by tool

| Tool | Verdict | Come back when |
|---|---|---|
| MCP Apps (open standard, `@modelcontextprotocol/ext-apps`) | Shelf | test run: one tool on an existing harness MCP server returns a small page, opened in a Claude chat |
| OpenAI MCP extensions (`@openai/mcp-extensions`) | Shelf | a ChatGPT or Codex surface joins the stack, or Claude adds matching panel and mention features |

Not Never: both are free, open-source libraries Claude can install and run with no screen, and nothing about them is unsafe. *Published / Assumed.* Not more than Shelf, because nothing moves past Shelf without a test the owner has seen. *Assumed.*

## Where it fits

**Harness:**
- s03 (you react): a stop question could arrive as a small form or board to click, not a wall of text.
- s07 (check on screen): a page in the chat can show a render, a chart or a diff for a person to judge.
- b04 (stop inbox with phone alert) and b08 (screen eyes).

*Assumed.*

**Stack parts, by id:**
- **cbrain-mcp, project-state-mcp, github-mcp**: the doors chats already use; one tool on any of them could answer with a page. *Assumed.*
- **chats**: where the page would open (Claude web and desktop are launch hosts). *Published* (hosts) / *Assumed* (fit).
- **cbrain-ui-app**: the same board could exist in the app and in a chat. *Assumed.*
- **kids-ed, family-arcade**: an explainer or game page shown inside a chat for a quick look. *Assumed.*

## What we could use it for

**Now** (Inferred):
- One Project State tool that answers "what needs me" as a clickable list, where the person's pick is handed back to the model as context.
- One cbrain search tool that shows results as cards instead of a text dump.

**Later:**
- MCP Apps: a stop waiting on you (a Next steps card from a night build, a first look or the Stack Repairer) shown in a desktop Claude chat as a page from project-state-mcp with its closed choice as buttons; the click goes to the model, which files the answer with the tool it already has (s03, b04; desk half only, the phone app shows no page). *Inferred.*
- MCP Apps: a night build's screenshots or a render shown in the chat from github-mcp so you mark what is wrong by clicking, and the marks become the fix list, giving s07 an outside judge instead of Claude grading its own work (night-builds, checker, family-arcade, kids-ed, b08). *Inferred.*
- OpenAI MCP extensions: once ChatGPT reaches a harness door as the Red Team, @-mentions of cbrain pages, plans and repo files and a side panel let a review point at one passage of one record; adds nothing in Claude. *Inferred.*

**Cannot:**
- Use the OpenAI extensions in Claude. They are ChatGPT features. *Published.*
- Rely on a page in the Claude phone app: the launch post names Claude web and desktop only. *Published.*

## What we checked

| Fact | Finding | Mark |
|---|---|---|
| Makers | MCP Apps: the MCP core maintainers, with people from Anthropic, OpenAI and the MCP-UI project. Extensions: OpenAI's plugin platform team | Published |
| Age | MCP Apps launched 2026-01-26. OpenAI's extensions were shown at OpenAI's Dev Day the week before this talk; the docs page carries no date or preview label | Published |
| Versions and licences (npm, today) | `@modelcontextprotocol/ext-apps` 2.0.4, MIT; `@modelcontextprotocol/sdk` 1.32.2, MIT; `@openai/mcp-extensions` 0.2.1, Apache-2.0 | Published |
| Price | Free libraries. Hosting the server is the only cost, and the harness's servers already run on Vercel | Published / Assumed |
| Runs with no screen | The server side is plain Node or Python. The page runs in the chat's browser frame | Published |
| How the link works | The tool's `_meta.ui.resourceUri` names a `ui://` page served as `text/html;profile=mcp-app`; the page talks to the chat over `postMessage` | Published |
| Extension metadata | `"openai/ui"` with `entrypoints` (`global`, `thread`, `file`); mentions declared as a server capability | Published |
| Tech Scout | Seated in the night run of 2026-12-19 (catch-up, mode B): filled `could_unlock` on both shelf rows and the Later lines above. Read the shelf rows these join (claude-artifact-desktop-apps, adaptive-mcp, agent-plugins-standard, claude-code-remote-control), the stack briefing of 2026-12-18 and the test report interactive-chat-views-mcp-apps; nothing tried hands-on | Inferred |

## What else does this job

- **Claude artifacts** (shelf row `claude-artifact-desktop-apps`): Claude writes a page on request. An MCP App is different: the server owns the page and its data, so it looks the same every time. *Assumed.*
- **cbrain-ui-app**: the harness's own web app already shows boards, outside the chat. *Published* (stack briefing).
- **What Claude does today without it:** answers in text or tables, or publishes a page as a separate link. *Assumed.*

## What others are building with it

Not searched (this catch-up run read the talk and the makers' pages only).

## Requirements check

- **family-arcade, game-dev, arch-renders:** not this tool's job. It shows things inside a chat; it makes nothing. *Assumed.*
- No listed speed run needs it today. That is a Shelf with a "maybe, when…", not a Never. *Assumed.*

## Risks and cover

- **Two versions of the MCP libraries in flight:** OpenAI's extensions name the new server library (version 2) for servers and the older app library (1.7) for pages. Cover: pin versions, and test on the exact pair before building. *Published / Assumed.*
- **Host support differs:** a page that works in ChatGPT may lose its extension features in Claude. Cover: build on MCP Apps alone; treat the extensions as extras. *Published / Assumed.*
- **A page runs code inside the chat:** keep it read-mostly and served from the harness's own server. *Assumed.*

## If adopted

- **What gets built:** one tool on one existing MCP server answering with a page; the page passes the person's selection back to the model.
- **Dollars:** $0 beyond existing hosting.
- **Your hours:** about 10 minutes opening it in a Claude chat and saying whether it beats the text answer.
- **Proof of done:** the page opens in a Claude chat, shows live data, and a selection made in it changes the model's next answer.

All *Assumed.*

## Test run, if we do one

- **Test problem:** can a harness MCP server answer with a clickable page whose selection reaches the model?
- **Input:** made-up progress data, then one real read-only tool.
- **Variants:** MCP Apps alone; MCP Apps plus OpenAI's panel and mention metadata.
- **Questions only a test can settle:** do the libraries install together; does the page get the tool's result; does a selection reach the model; does a Claude chat render it.
- **Run place:** the chat workspace (Node, with an in-memory host); a real Claude chat needs the server deployed and is left to a later step.

## Sources

- Talk transcript: "Building Interactive Plugins With MCP Extensions", Martin Au-yeung (OpenAI), Agentic AI Foundation channel, https://www.youtube.com/watch?v=IsLxUZpwlSA
- https://developers.openai.com/plugins/build/extensions.md
- https://developers.openai.com/apps-sdk/mcp-apps-in-chatgpt
- https://blog.modelcontextprotocol.io/posts/2026-01-26-mcp-apps/
- https://modelcontextprotocol.io/extensions/client-matrix.md
- npm registry entries for `@modelcontextprotocol/ext-apps`, `@modelcontextprotocol/sdk`, `@openai/mcp-extensions` (read 2026-12-08)
- cbrain `docs/advisor/stack-briefing.md` and `concepts/harness-map.md` (read 2026-12-08)
