---
tool: Context as code (10X)
does: "Method, not a product: typed plan documents (epics, specs, conventions, a work log) in a repo apart from the code, handed to every agent session by a start hook, and checked by a validator against a written rule set"
verdict: shelf
verdict_note: "method; 10X's own tool is not public, and the start packet largely overlaps today's stack (chat-protocol plus Project State start reads)"
come_back_when: "maybe, when the ontology-guardrails check runs at one point where plans are written (Project State plan writes or the night run's pick): add 10X-style cross-record rules there and read a month of what they flag"
blocks: [2, 6, 16, 17]
brief: context-as-code
report: every-session-briefed-context-as-code
reviewed: 2026-12-08
draft: false
gives: [a session-start context packet, typed plan documents with one skill each, a plan validator, a running work log]
needs_beside: [a run point where plans are written, a rule set drawn from the existing charter and protocol]
waits_on: [ontology-guardrails]
stack_parts: [build-chats, da-chats, chats, shelf, project-state, night-builds, overnight-runner, checker, inspector, inspector-repairer, agent-library, chat-protocol, s02, s04, s07, s11, b02, b06, b16, b17]
reusable_idea: "Don't ask each session to go and read the plan; hand it a short, typed briefing automatically when it starts, and let a script refuse a plan that contradicts itself"
could_unlock: "A cheap script could flag any plan whose status contradicts its own parts before the night run picks it or a chat trusts it (e.g. a succeeded build whose check was handed to a follow-up nobody runs, or a draft brief never shelved), joining 10X-style cross-record rules with ontology-guardrails (the shape check where records are written), project-state (where plans live) and inspector (the weekly walk reads what was flagged). Inferred."
inferred: [verdict, verdict_note, come_back_when, blocks, gives, needs_beside, waits_on, stack_parts, reusable_idea, could_unlock]
---
## Verdict history
- 2026-12-08 · Shelf (rules proven on read; not yet run where plans are picked) · Tested: 12 read-only cross-record rules over 335 Project State plans, 7 of 8 follow-up plans named by succeeded builds never ran; open-plans packet 2.4 KB vs ~64 KB start reading; start hook not tried (every-session-briefed-context-as-code report)
- 2026-12-08 · Shelf · Discovery, unattended (context-as-code)
