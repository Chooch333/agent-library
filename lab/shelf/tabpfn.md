---
tool: TabPFN (Prior Labs; local package, hosted API and MCP connector)
does: "A pre-trained model that predicts a missing column of a small table (category or number) from the known rows in one pass, with no training or tuning; runs as a Python package or through a hosted API and remote MCP connector"
verdict: shelf
verdict_note: "nothing needs it today; newer local weights are non-commercial"
come_back_when: "a stack table needs a prediction (e.g. which first looks or night runs will fail) and holds at least about 200 labelled outcomes with about 30 failures (today's night-run and first-look tables are likely only a few dozen rows), then a test run against a trees baseline on a time split; the connector's free tier for the stack's own data only"
blocks: [10, 16, 18]
brief: tabular-foundation-models
report: small-table-predictions-tabicl-tabpfn
reviewed: 2026-12-21
draft: false
gives: [predicted labels with probabilities, predicted numbers, per-column explanations (add-on)]
needs_beside: [a table with a known history, a time-ordered split and a baseline, a Prior Labs sign-in for the hosted connector]
waits_on: [a test run, a stack table with a prediction question]
stack_parts: [project-state, graph-mirror, supabase-mcp, rd-lab, night-builds, overnight-runner, stack-advisor, s09, s10, b10, b16, b18]
reusable_idea: "Hand prediction questions to a model built for tables instead of letting the chat model guess, and always show its held-out score beside a simple baseline"
could_unlock: "Afterward you could ask, from any chat, which queued briefs are likely to fail overnight. Through the remote MCP connector beside supabase-mcp, the chat reads the night-builds and overnight-runner outcomes kept in project-state and gets a risk score for each brief before it goes on the shelf for the night. First this needs some hundreds of labelled outcomes and a win over a trees baseline on a time split; the newer local weights are non-commercial, so the free tier of the hosted connector is the likely route. Inferred."
inferred: [verdict, verdict_note, come_back_when, blocks, gives, needs_beside, waits_on, stack_parts, reusable_idea, could_unlock]
---
## Verdict history
- 2026-12-21 · Shelf (nothing needs it today; newer local weights are non-commercial) · Tested: install only; default 3.5 weights gated (sign-in), v2 fallback host blocked, hosted connector not tried (sign-in) (small-table-predictions-tabicl-tabpfn report)
- 2026-12-21 · Shelf · Discovery, unattended (tabular-foundation-models)
