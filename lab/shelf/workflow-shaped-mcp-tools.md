---
tool: Workflow-shaped MCP tools (Neon's pattern)
does: "Practice, not a product: a connector offers common multi-step jobs as single tools beside its small ones, and leaves finding and chaining the rest to the chat app; Neon's open @neon/tools package is the worked example"
verdict: shelf
verdict_note: "free practice; one stack tool already works this way, and code mode does not reach scheduled runs"
come_back_when: "test run: one whole-job tool added to a copy of a stack server finishes a real multi-step filing with the same result, in fewer calls and fewer tokens than the small tools; and, when one step is made to fail, it names what landed and a rerun finishes with no duplicates"
blocks: [16, 19]
brief: workflow-shaped-mcp-tools
report: workflow-shaped-mcp-tools
reviewed: 2026-12-30
draft: false
gives: [one-call versions of common multi-step jobs, fewer calls per filing, tool results a script can read]
needs_beside: [an MCP server whose code we control, a record of which calls repeat together, skills that name the new tool]
waits_on: ["test run"]
stack_parts: [github-mcp, project-state-mcp, cbrain-mcp, overnight-runner, night-builds, chats, build-chats, agent-library, s10, s11, b16, b19]
reusable_idea: "When the same calls always run in the same order, make them one tool that finishes the job or says exactly where it stopped, and keep the small tools beside it"
could_unlock: "Afterward you could let a night helper file its own finished work through one narrow door that can do that job and nothing else, instead of handing text back for the main session to file: a whole-job filing tool on github-mcp joined with standard-agents, overnight-runner, rd-lab, b19 and s10. First, a helper must be shown to load with only that tool, and a filing broken halfway must say what landed and finish on a rerun without duplicates."
inferred: [verdict, verdict_note, come_back_when, blocks, gives, needs_beside, waits_on, stack_parts, reusable_idea, could_unlock]
---
## Verdict history
- 2026-12-30 · Shelf (server half works on a stand-in; model half untested) · Tested: local practice server and repositories, no AI calls; two files saved and checked in 1 call instead of 4 with 42% less text, and four planned failures each finished on a rerun with no duplicates; not tested: whether a model picks the tool, real token use, live GitHub (workflow-shaped-mcp-tools report)
- 2026-12-30 · Shelf · Discovery, unattended (workflow-shaped-mcp-tools)
