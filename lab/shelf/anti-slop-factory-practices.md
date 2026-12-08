---
tool: 12 Factor Factories (anti-slop practices)
does: "Practice, not a product: twelve rules for coding agents that build from a queue without shipping slop, centred on forward pressure (work starts by itself) and back pressure (agent review, tests, rule sets and typed checks before a human looks)"
verdict: shelf
verdict_note: "practice; the harness follows 7 of 12 already"
come_back_when: "one TypeScript repo gets the missing typecheck script and one agent-habit rule set as warnings, and a month of night builds shows what it catches"
blocks: [2, 6, 17, 19]
brief: anti-slop-software-factory
report: unattended-builds-anti-slop-practices
reviewed: 2026-12-08
draft: false
gives: [a twelve-rule checklist for unattended builds, agent-habit lint rules, a review-by-stakes habit]
needs_beside: [typecheck and test scripts in each code repo, a checker that runs them]
waits_on: [typecheck scripts in every TypeScript repo]
stack_parts: [night-builds, checker, build-chats, da-chats, overnight-runner, inspector, stack-repairer, family-arcade, kids-ed, cbrain-ui-app, s04, s07, s10, s11, b02, b06, b17, b19]
reusable_idea: "Push the agent's output toward good with checks it cannot argue with (tests, typed checks, rules aimed at agent habits) before any human looks, and learn from every past session"
could_unlock: ""
inferred: [verdict, verdict_note, come_back_when, blocks, gives, needs_beside, waits_on, stack_parts, reusable_idea]
---
## Verdict history
- 2026-12-08 · Shelf (practice; 7 of 12 rules already followed) · Tested: the twelve rules read against agent-library's build skills, and typecheck, test and lint scripts counted in 13 code repos (unattended-builds-anti-slop-practices report)
- 2026-12-08 · Shelf · Discovery, unattended (anti-slop-software-factory)
