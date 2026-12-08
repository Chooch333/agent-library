---
title: "Interactive Views Inside the Chat - MCP Apps and OpenAI MCP Extensions"
type: rd-report
brief: mcp-apps-extensions
reviewed: 2026-12-08
test_date: 2026-12-08
test_completed: 2026-12-08
status: draft
tools: [mcp-apps, openai-mcp-extensions]
report_url: ""
clips: []
clips_home: "Test scripts and results in the project files folder, lab-outputs/interactive-chat-views-mcp-apps/ (apps_test.mjs, apps_result.json, mentions_test.mjs, mentions_result.json, npm_peer_conflict.txt); not in this repo"
draft: true
---
# Interactive Views Inside the Chat

## MCP Apps (ext-apps 1.7.5) · OpenAI MCP extensions 0.2.1 · MCP TypeScript SDK 1.32.2 and 2.4.0

**Test problem:** Study whether an MCP server can answer with a small clickable page whose selection reaches the model, and whether OpenAI's extensions add to it, using only free libraries in the cloud workspace.

**Test date:** 2026-12-08

**Test completion date:** 2026-12-08

**Rev history:**

0.  **2026-12-08** First report, unattended catch-up

**Report status:** Draft

Evidence key: Tested (we ran it and measured it), Published (from the maker's own documentation), Assumed (our judgment, not yet checked).

## 01 Tech description

**MCP Apps** is the first official extension to MCP, the protocol AI chats use to call outside tools. A tool names a small web page (a `ui://` resource). The chat shows the page inside the conversation, hands it the tool's result, lets it call the server's tools, and takes notes from it for the model's next turn. Claude (web and desktop), ChatGPT, VS Code and Goose support it (Published). It is new: launched 2026-01-26.

**OpenAI MCP extensions** add ChatGPT-only features on top: a page that stays open beside the chat (conversation panel), the person's selection handed to the model (extended model context), the server's items offered while typing (composer mentions), plus sidebar apps, file viewers and forms (Published).

### How it runs

- **Where:** the server runs wherever the harness's MCP servers run (Vercel today); the page runs in the chat's browser frame (Published).
- **Subscription cost:** none. **Cost to run:** $0 beyond existing hosting (Published / Assumed).
- **How Claude controls it:** Claude writes the server code and the page; both are plain TypeScript or Python (Tested).
- **Needs:** Node, the two npm libraries, and a host chat that supports MCP Apps (Tested / Published).

## 02 Findings

The full loop works with free libraries: a tool linked to a page, the page receiving the tool's result, the page calling another server tool through the host, and the page's "user selected this" note reaching the host for the model. It took 61 ms in one Node process (Tested). OpenAI's composer mentions also work as published: one line registers a search tool and declares it to the host (Tested). The catch is versions: OpenAI's library wants the newer server library (version 2) for servers but the older app library (1.7) for pages, and it refuses the newest app library (2.0.4) (Tested). Nothing was opened in a real Claude or ChatGPT chat, which needs a deployed server and a sign-in. Verdict: **Shelf** for both, until a chat job wants a clickable answer.

**61 ms** full loop: tool, page, server call from the page, model note (Tested)

**2** library generations needed together for OpenAI's extensions (Tested)

**5.3 s** to install the app libraries; 1.6 s for the version 2 server libraries (Tested)

### Inputs the workflow must supply

- One tool worth seeing rather than reading (a board, a list to pick from, a chart).
- The page itself, small and read-mostly.
- A pinned pair of library versions.

### Harness the Total Harness project needs to build

- One tool on an existing MCP server (cbrain-mcp or project-state-mcp) serving a page, deployed to its current host.
- A note in the server's skill on which library versions go together.

## 03 Experiment parameters

We built a tiny "progress board" server with a plain data tool and a page-linked tool, then played the chat's part with an in-memory client and the library's own host bridge, and checked every message.

**Test input:** made-up progress data (two stages with done counts). No personal or client data.

**The test:** (1) MCP Apps loop on the version 1 SDK; (2) OpenAI composer mentions on the version 2 server SDK; (3) installing all three libraries together.

**Capabilities tested:** tool-to-page link metadata; page served with the MCP Apps type; OpenAI `thread` entrypoint metadata (conversation panel) carried through; tool result delivered to the page; page calling a server tool through the host; page's model-context note reaching the host; mentions search tool and capability.

**Capabilities not tested:** a real Claude or ChatGPT chat rendering the page (needs a deployed, reachable server and a signed-in account); how the page looks (no host frame); ChatGPT's panel and mention screens themselves (ChatGPT only, needs an account); OpenAI forms and file viewers (not needed for the question).

**Output:** two JSON result files and the npm conflict report.

**Settings:** page auto-resize off (it needs a browser window; Tested).

**Machines and versions:** cloud workspace, Node 22.23.5; `@modelcontextprotocol/ext-apps` 1.7.5, `@modelcontextprotocol/sdk` 1.32.2, `@openai/mcp-extensions` 0.2.1, `@modelcontextprotocol/server` and `client` 2.4.0, zod 4.6.7.

**What we measured:** wall time per loop, install time, whether each message arrived intact.

**Side checks:** installing the newest `ext-apps` (2.0.4) beside OpenAI's library fails with a peer-version conflict (Tested).

**Saved test files:** project files folder, `lab-outputs/interactive-chat-views-mcp-apps/`.

## 04 Results by test environment

### Cloud workspace, MCP Apps loop (SDK version 1)

Node 22 · in-memory host · **Verdict: Shelf**

- **Time:** 61 ms for the whole loop; 0.39 s including Node start (Tested)
- **Cost:** $0 (Tested)
- **Quality:** Every step arrived intact. The tool carried `ui.resourceUri` (the library also added the older `ui/resourceUri` key by itself) and OpenAI's `thread` entrypoint; the page was served as `text/html;profile=mcp-app`; the page got both stages, fetched stage 2 through the host, and its note "User selected stage 2 (Framing), 0 of 6 done" reached the host (Tested).
- **Verdict note:** Works as published. Come back when a chat job wants a clickable answer, and open one in a real Claude chat.

### Cloud workspace, OpenAI composer mentions (server SDK version 2)

Node 22 · in-memory client · **Verdict: Shelf**

- **Time:** 125 ms (Tested)
- **Cost:** $0 (Tested)
- **Quality:** One call registered a `search_mentions` tool hidden from the model (`visibility: app`) and declared `openai/mentions` to the host; searching "fr" returned the Framing item (Tested). Only ChatGPT uses it (Published).
- **Verdict note:** Works, but only adds value in ChatGPT, which the stack does not use.

### Cloud workspace, installing all three libraries

npm · **Verdict: Shelf**

- **Time:** fails at once with the newest app library; 5.3 s with `ext-apps` 1.7.5 (Tested)
- **Cost:** $0
- **Quality:** OpenAI's 0.2.1 asks for `ext-apps` ^1.7.5 and the version 2 server library; `ext-apps` 2.0.4 itself moved to the version 2 libraries. So a page and a server can need different generations (Tested).
- **Verdict note:** Pin the pair before any build.

## 05 Use cases

### Now

- Nothing running. A first candidate: one Project State or cbrain tool answering with a pick-list whose selection goes back to the model (Assumed).

### Later

- Stop questions (s03, b04) answered by clicking in a chat page rather than typing (Assumed).
- Renders or game screenshots shown in a chat for a quick judgment (s07) (Assumed).

### Cannot

- Use OpenAI's panel, mentions or sidebar in Claude (Published).
- Show the page in the Claude phone app; the launch named web and desktop only (Published).

## 06 Requirements check

| Speed run | Answer | Path |
|---|---|---|
| family-arcade | **Not this tool's job** | It shows things in a chat; it makes no games (Assumed). |
| game-dev | **Not this tool's job** | Same (Assumed). |
| arch-renders | **Not this tool's job** | Could show a still for review in a chat, but the clip pipeline doesn't need it (Assumed). |

## 07 Risks and cover

- **Two library generations at once.** Cover: pin `ext-apps` 1.7.x with SDK 1.x for pages; move together when OpenAI's library accepts `ext-apps` 2 (Tested).
- **Host differences.** Cover: build on MCP Apps alone; extensions as extras (Published / Assumed).
- **Page code inside the chat.** Cover: read-mostly pages served by the harness's own server (Assumed).

## 08 If adopted

- **What gets built:** one page-backed tool on one existing MCP server, deployed where that server runs today.
- **Dollars:** $0.
- **Your hours:** about 10 minutes opening it in a Claude chat (Assumed).
- **Proof of done:** the page opens in a Claude chat with live data, and a selection in it changes the next answer.

## 09 Sources

- Discovery Brief: Interactive Views Inside the Chat - MCP Apps and OpenAI MCP Extensions (mcp-apps-extensions), 2026-12-08.
- Talk transcript: Martin Au-yeung (OpenAI), https://www.youtube.com/watch?v=IsLxUZpwlSA
- https://developers.openai.com/plugins/build/extensions.md and https://developers.openai.com/apps-sdk/mcp-apps-in-chatgpt
- https://blog.modelcontextprotocol.io/posts/2026-01-26-mcp-apps/
- `@openai/mcp-extensions` 0.2.1 README (installed copy, read 2026-12-08); npm registry entries for the four packages (2026-12-08).
- Test files: project files folder, `lab-outputs/interactive-chat-views-mcp-apps/`.
