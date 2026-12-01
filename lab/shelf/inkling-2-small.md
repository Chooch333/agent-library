---
tool: Inkling 2 Small (Thinking Machines)
does: "Thinking Machines Lab's open-weights model that reads text and images and writes text; 594B total, 17B used per word, Apache 2.0, hosted on Tinker and other providers"
verdict: shelf
verdict_note: "no job needs a non-Claude model today"
come_back_when: "a job needs an open-weights model (fine-tuned or run privately) that Claude cannot do, and Charles says yes to the hosted price"
blocks: [11]
brief: inkling-2-small-derisked
report: ""
reviewed: 2026-12-01
draft: false
gives: [text answers from text and images, screen and chart reading, a model we may fine-tune]
needs_beside: [a hosted API key, or 2 to 4 data-center graphics cards to self-host]
waits_on: ["price: $0.30/million input tokens, $1.00/million output tokens"]
stack_parts: [chats, s06, s07, b11]
reusable_idea: "A second, open-weights model reached by API for the one job where its card shows it strongest, beside Claude rather than instead of it"
could_unlock: "Afterward you could have a model from a different maker grade the screens Claude builds, such as kids-ed pages and family-arcade games, as a second checker that does not share Claude's blind spots (s07, b06, b17), once a test shows it catches what Claude's own check misses and Charles says yes to the per-token price (Inferred)"
inferred: [verdict, verdict_note, come_back_when, blocks, gives, needs_beside, waits_on, stack_parts, reusable_idea, could_unlock]
---
## Verdict history
- 2026-12-01 · Shelf · Discovery, unattended (inkling-2-small-derisked)
