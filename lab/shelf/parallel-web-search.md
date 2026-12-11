---
tool: Parallel web search (Search, Extract, Monitor, free MCP connector)
does: "Web search, page reading and change watching built for AI agents: returns ranked excerpts sized for a model, and can call a webhook when a watched topic changes; search and reading are free over a remote MCP connector with no key"
verdict: shelf
verdict_note: "free connector to test first; paid Monitor half needs a card on file"
come_back_when: "test run from a session that can reach the connector (a claude.ai connector, or the host allowed for cloud runs; the night run's cloud workspace blocks it): the free connector compared with TinyFish fetch and built-in search on one first look's reading list; the paid Monitor half also waits on the owner's yes to a card on file"
blocks: [3, 5, 16]
brief: parallel-web-search
report: live-web-reading-parallel
reviewed: 2026-12-11
draft: false
gives: [ranked page excerpts, clean page text, cited research answers, change alerts by webhook or polling]
needs_beside: [an MCP-capable session that can reach mcp.parallel.ai, a webhook receiver or a polling step for Monitor, a spending cap for paid use]
waits_on: [a test run]
stack_parts: [rd-lab, expert-ce, overnight-runner, rss-feeds, collector, stack-advisor, s10, b03, b05, b16]
reusable_idea: "Let the web call the agent: a standing question checked on a schedule that wakes a run only when something new turns up"
could_unlock: "Afterward you could name a feed-less site or topic once and have it wake the stack only when it really changes, the new item already waiting for the collector and the night's first look, instead of runs re-reading pages to find nothing new (rss-feeds, collector, overnight-runner, rd-lab, expert-ce, s10, b03, b05), once a test shows the free connector reads well enough, a small receiver drops Monitor alerts into an existing queue, and the owner says yes to a card on file with auto-reload off and a spend limit (Inferred)"
inferred: [verdict, verdict_note, come_back_when, blocks, gives, needs_beside, waits_on, stack_parts, reusable_idea, could_unlock]
---
## Verdict history
- 2026-12-11 · Shelf (free connector to test first; paid Monitor half needs a card on file) · Desk review, no hands-on test of search: the night run's cloud workspace cannot reach mcp.parallel.ai; Tested: SDK 1.8.0 install, key requirement, Monitor polling (live-web-reading-parallel report)
- 2026-12-11 · Shelf · Discovery, unattended (parallel-web-search)
