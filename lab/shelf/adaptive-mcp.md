---
tool: Adaptive MCP (learned tool metadata)
does: "Open-source TypeScript layer (MIT, pre-1.0) that records every MCP tool call, derives each tool's failure rate, time and cost, and serves learned advice (model, retry policy, approval) back to the agent as a metadata file, so tool use tunes itself from its own history"
verdict: shelf
verdict_note: "the idea runs on our own history; needs an evaluator to steer anything"
come_back_when: "the harness's check workflows are marked as checks and a weekly fold of run history names a failing step the Inspector had not filed"
blocks: [3, 15, 19]
brief: adaptive-tool-metadata
report: self-tuning-tool-use-adaptive-mcp
reviewed: 2026-12-08
draft: false
gives: [per-step failure rates and times, flaky-step flags with a retry policy, model and approval advice per tool]
needs_beside: [a stream of run events per step, an evaluator that knows which steps are checks]
waits_on: [a list of which workflows are checks]
stack_parts: [night-builds, overnight-runner, stack-inspector, stack-repairer, inspector, project-state, project-state-mcp, cbrain-mcp, github-mcp, stack-advisor, s07, s10, s11, b03, b15, b19]
reusable_idea: "Keep tools simple and let a layer around them learn from every run, but judge outcomes with an evaluator before the numbers steer anything"
could_unlock: "Afterward you could let stack-repairer choose retry, fix or hand-back for a red dot from that workflow's own history instead of opening a repair for each one: re-run the steps whose failures are known passing faults (outside-service asset jobs, runner hiccups, cold deploys) under a cap on how often it asks, and spend repair sessions only on failures that are new to that step. This joins the adaptive-mcp fold of run history read through github-mcp with stack-inspector (the red dots), stack-repairer (acts on them), project-state (its existing lessons become the evaluator's rules) and inspector (reads the weekly what-keeps-failing note), and agent-event-ledger would later carry it from workflows to night-run steps (overnight-runner, night-builds, s10, b15). First it needs the list of which workflows are checks, the known passing-fault lessons written as rules, and one month of the fold beside the repairer's own log. Inferred."
inferred: [verdict, verdict_note, come_back_when, blocks, gives, needs_beside, waits_on, stack_parts, reusable_idea, could_unlock]
---
## Verdict history
- 2026-12-08 · Shelf (idea runs on our history; needs an evaluator) · Tested: our own version of the loop folded 407 GitHub Actions runs from six repos into failure rates; 9 of 40 workflows flagged, 4 of them checks whose failures may be the check working (self-tuning-tool-use-adaptive-mcp report)
- 2026-12-08 · Shelf · Discovery, unattended (adaptive-tool-metadata)
