---
tool: MCP Apps (open MCP extension, ext-apps library)
does: "Open MCP extension that lets a tool answer with a small web page shown inside the chat; the page gets the tool's result, can call the server's tools and hands the person's selection back to the model; supported by Claude web and desktop, ChatGPT, VS Code and Goose"
verdict: shelf
verdict_note: "works in a test build; no chat job asks for a clickable answer yet"
come_back_when: "a chat job wants a view to click instead of text; then one tool on an existing harness MCP server serves a page and it is opened in a Claude chat"
blocks: [4, 8]
brief: mcp-apps-extensions
report: interactive-chat-views-mcp-apps
reviewed: 2026-12-08
draft: false
gives: [a clickable page inside a chat answer, the person's selection passed back to the model, page-to-server tool calls through the chat]
needs_beside: [an MCP server the harness already hosts, a host chat that supports MCP Apps, a pinned pair of library versions]
waits_on: [a chat job that needs a clickable answer]
stack_parts: [cbrain-mcp, project-state-mcp, github-mcp, chats, cbrain-ui-app, s03, s07, b04, b08]
reusable_idea: "Let the server own a small page for its answer, and let what the person selects in it become context for the model's next turn, so nobody has to type names or times"
could_unlock: ""
inferred: [verdict, verdict_note, come_back_when, blocks, gives, needs_beside, waits_on, stack_parts, reusable_idea]
---
## Verdict history
- 2026-12-08 · Shelf (works in a test build; no chat job needs it yet) · Tested: a tool-to-page loop with the page calling a server tool and passing a selection to the host, in Node with an in-memory host, 61 ms (interactive-chat-views-mcp-apps report)
- 2026-12-08 · Shelf · Discovery, unattended (mcp-apps-extensions)
