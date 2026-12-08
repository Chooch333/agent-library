---
tool: Local AI registry (Sybil Solutions)
does: "Free catalog of tested recipes for running an open AI model on a given graphics card (pinned model files, engine and settings), each listed only after passing six checks on that card"
verdict: shelf
verdict_note: "no local model server yet; reading is free, adding recipes rents cards"
come_back_when: "its free catalog shows a recipe that passes on a graphics card the stack already has (the PC's is 4 GB), or block 11 gets a machine with a bigger card; then a test run"
blocks: [11]
brief: sybil-local-ai
report: local-model-server-sybil
reviewed: 2026-12-08
draft: false
gives: [a recommended model and exact launch command for a graphics card, measured speeds with their proof]
needs_beside: [a machine with a supported graphics card, an engine image that can run there]
waits_on: [local-model-server, inkling-2-small]
stack_parts: [b11, s05, s06, chats]
reusable_idea: "A recipe counts only with its proof attached: pinned versions plus a passing run of fixed checks on that exact hardware"
could_unlock: "Afterward you could settle in one free read whether the PC's 4 GB graphics card can host any open model that loads, chats, calls tools and holds its context, and if one can, start block 11 from a launch command with its six passed checks attached instead of trial and error, giving the inference optimisation skill and an open-model second checker (inkling-2-small) a server to work on (b11, s05, s06, blender-cycles-pc), once a job wants an open model that Claude cannot do (Inferred)"
inferred: [verdict, verdict_note, come_back_when, blocks, gives, needs_beside, waits_on, stack_parts, reusable_idea, could_unlock]
---
## Verdict history
- 2026-12-08 · Shelf (recipes pass on 4 GB cards of the same generation, none on the PC's own card) · Tested: read the free catalog and listed small-card recipes (local-model-server-sybil report)
- 2026-12-01 · Shelf · Discovery, unattended (sybil-local-ai)
