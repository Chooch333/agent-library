---
tool: Inference optimisation skill (Sybil Solutions)
does: "Agent skill that has a coding agent speed up a local AI model server step by step: compute the hardware's ceiling, change one setting at a time against control runs, log every result, and pass long-context checks before calling it best"
verdict: shelf
verdict_note: "no local model server yet"
come_back_when: "a local model server (block 11) runs on a machine with a graphics card and a job needs it faster"
blocks: [11]
brief: sybil-local-ai
report: local-model-server-sybil
reviewed: 2026-12-08
draft: false
gives: [a tuned model-server launch, a log of every setting tried and why it was kept or dropped, the hardware's speed ceiling]
needs_beside: [a machine with a graphics card serving an open model, shell access for the agent]
waits_on: [local-model-server, inkling-2-small, local-ai-registry]
stack_parts: [b11, s06, s10, chats]
reusable_idea: "Compute the ceiling before tuning, change one thing at a time between two control runs, and log the failures: negative results are the most reusable output"
could_unlock: "Afterward you could hand routine first-pass reading in the night's runs (post-reader, video-reader, collector) to an open model served on a graphics card the stack owns, tuned to a measured share of its speed ceiling, so less of the weekly Claude pool goes to it (b11, s06, s10, agent-usage-habits), once block 11 has a machine whose card holds a model that passes the registry's checks and a test shows that model's reading passes the checker on the same job (Inferred)"
inferred: [verdict, verdict_note, come_back_when, blocks, gives, needs_beside, waits_on, stack_parts, reusable_idea, could_unlock]
---
## Verdict history
- 2026-12-08 · Shelf (no local model server yet; a 4 GB recipe runs at about 19% of its ceiling) · Tested: the skill's ceiling arithmetic on catalog recipes (local-model-server-sybil report)
- 2026-12-01 · Shelf · Discovery, unattended (sybil-local-ai)
