---
tool: TabICL (INRIA, TabICLv2)
does: "An open, permissively licensed pre-trained model that predicts a missing column of a table from the known rows in one pass, with no tuning; a Python package that runs on CPU for small tables, with community MCP servers"
verdict: shelf
verdict_note: "nothing needs it today; the local, free, company-usable choice"
come_back_when: "a stack table needs a prediction and holds at least about 200 labelled outcomes with about 30 failures (today's night-run and first-look tables are likely only a few dozen rows), then a test run on CPU against a trees baseline on a time split, on a run place that reaches huggingface.co for the weights or with a private copy of the checkpoint (the night workspace cannot reach huggingface.co)"
blocks: [10, 16, 18]
brief: tabular-foundation-models
report: small-table-predictions-tabicl-tabpfn
reviewed: 2026-12-21
draft: false
gives: [predicted labels with probabilities, predicted numbers, time-series forecasts (add-on), per-column explanations (add-on)]
needs_beside: [a table with a known history, a time-ordered split and a baseline, a Python run place, the TabICL checkpoint (huggingface.co or a private copy)]
waits_on: [a test run, a stack table with a prediction question]
stack_parts: [project-state, graph-mirror, supabase-mcp, rd-lab, night-builds, overnight-runner, stack-advisor, s09, s10, b10, b16, b18]
reusable_idea: "One pre-trained model as a tool for every small table, so no model is trained per question and nothing leaves the workspace"
could_unlock: "Afterward you could have the overnight run score itself with nothing leaving the box: tabicl runs on CPU inside the overnight-runner cloud task, reads the outcomes of past night-builds and first looks from project-state, and marks the risky ones before s10 runs alone. Once b18 and the s09 measurements exist, the same model could predict which settings in a print or bench table will pass. First the outcome rows need consistent columns, and b09/b10 have to exist for the physical half. Inferred."
inferred: [verdict, verdict_note, come_back_when, blocks, gives, needs_beside, waits_on, stack_parts, reusable_idea, could_unlock]
---
## Verdict history
- 2026-12-21 · Shelf (nothing needs it today; the local, free, company-usable choice) · Tested: install and CPU timing with random weights (2 s at 200 rows); accuracy untested, weights host blocked in the night workspace (small-table-predictions-tabicl-tabpfn report)
- 2026-12-21 · Shelf · Discovery, unattended (tabular-foundation-models)
