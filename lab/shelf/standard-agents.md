---
tool: Standard Agents (Standard Agent Specification and Builder runtime)
does: "Open MIT standard (0.2.0) and a Cloudflare Workers runtime for domain-specific agents: each agent is defined whole in TypeScript (pinned provider and model with fallbacks, prompts, only the tools it needs, hooks, turn rules, sub-agents in isolated threads, typed decisions, a code sandbox) and packaged on npm so others can install and compose it"
verdict: shelf
verdict_note: "the technique fits the expert bench and Claude Code's own sub-agent definitions already cover its scoping and model parts; the runtime bills per token outside the subscription, and Builder's licence allows production only on the maker's hosting"
come_back_when: "test run: one expert seat run as today's general helper, as a scoped read-only definition, and on a smaller model, scored on a small fixed set; the runtime itself when a second runtime is shown to meet the specification, or on a yes to per-token API spending and $89/month"
blocks: [6, 16, 17, 19]
brief: standard-agents
report: scoped-expert-seats-standard-agents
reviewed: 2026-12-21
draft: false
gives: [agents limited to the tools their job needs, a pinned model per agent with fallbacks, a turn cap per agent, sub-agents in isolated threads, typed decision questions, agents packaged for install]
needs_beside: [a small fixed test set per agent, a list of write tools to deny by name, an API key with a spending cap for the runtime itself]
waits_on: ["test run of a scoped expert seat", "a second runtime shown to meet the specification (one unlisted local runtime claims it since 2026-11-22, unproven)", "price: $89/month"]
stack_parts: [expert-ce, chats, da-chats, build-chats, overnight-runner, night-builds, checker, agent-library, project-state, s07, b06, b16, b17, b19]
reusable_idea: "Give each agent only the tools its job needs, a model chosen and tested for that job, and its own small private test set, so a seat cannot do what it was never meant to and a cheaper model is proven before it is trusted"
could_unlock: "Afterward you could run every expert seat at night as a read-only seat with a pinned model and a turn cap. Each expert would be scored on its own small private test set before and after a fold changes its brief, so a fold that makes an expert worse is caught before it lands. Today a seat holds every tool of the chat that calls it, and read-only rests on the prompt alone. This joins Claude Code sub-agent definitions (the idea taken from standard-agents) with expert-ce, overnight-runner, agent-library, checker, b06, b17, b19 and s07. First: the helper that seats experts in the overnight-runner and expert-ce runs must be shown to load a sub-agent definition with tools, disallowedTools, model and maxTurns (the seat template says it takes no tool list today), each expert needs a test set kept out of the public repo, and one side-by-side run must show a scored seat catching a fold that hurt. Inferred."
inferred: [verdict, verdict_note, come_back_when, blocks, gives, needs_beside, waits_on, stack_parts, reusable_idea, could_unlock]
---
## Verdict history
- 2026-12-21 · Shelf (technique via Claude Code definitions; runtime waits on price and a proven second runtime) · Tested: a scoped seat in the specification's types and checker (write tool by bare name refused, by `mcp:` prefix let through; caps optional), second runtime read not run; seat runs not tested, need an API key or a with-you session (scoped-expert-seats-standard-agents report)
- 2026-12-21 · Shelf · Discovery, unattended (standard-agents)
