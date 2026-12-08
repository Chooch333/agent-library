---
tool: OpenAI MCP extensions (plugin extensions)
does: "OpenAI's ChatGPT-only additions on top of MCP Apps: a page kept open beside the chat, the person's selection handed to the model, the server's items offered while typing, sidebar apps, file viewers, forms and deep links"
verdict: shelf
verdict_note: "ChatGPT only; the stack runs on Claude"
come_back_when: "a ChatGPT or Codex surface joins the stack, or Claude adds matching panel and mention features"
blocks: []
brief: mcp-apps-extensions
report: interactive-chat-views-mcp-apps
reviewed: 2026-12-08
draft: false
gives: [a conversation panel beside the chat, composer mentions of server items, sidebar and file-viewer entry points]
needs_beside: [MCP Apps, ChatGPT, the version 2 MCP server library]
waits_on: [a ChatGPT surface in the stack]
stack_parts: [cbrain-mcp, project-state-mcp, chats]
reusable_idea: "Offer the server's own items as pick-as-you-type mentions, so a question can name a record without the person spelling it out"
could_unlock: ""
inferred: [verdict, verdict_note, come_back_when, gives, needs_beside, waits_on, stack_parts, reusable_idea]
---
## Verdict history
- 2026-12-08 · Shelf (ChatGPT only) · Tested: composer-mentions search tool on the version 2 server library, 125 ms; found the library needs ext-apps 1.7, not 2.0 (interactive-chat-views-mcp-apps report)
- 2026-12-08 · Shelf · Discovery, unattended (mcp-apps-extensions)
