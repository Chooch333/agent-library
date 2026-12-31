---
tool: Tessl (skill tests, registry and factory loops)
does: "Paid service with a free plan for improving coding agents: tests a skill by running the same tasks with and without it, stores versioned skills with quality and security scores, runs skills unattended on a schedule or event, and reads past reviews and runs for repeated mistakes"
verdict: shelf
verdict_note: "Claude Code's own plugin eval command and Skill Creator already offer the with-and-without skill test on the plan, so try those first; the hosted runs overlap the night builds, and choosing the model needs the $100/month plan"
come_back_when: "test run: one real skill change scored with no skill, the old text and the new text on at least five fixed tasks, with Claude Code's plugin eval or Skill Creator on the subscription; Tessl itself only if that proves useful but falls short, and there is a yes to an account and $100/month"
blocks: [3, 6, 16, 17]
brief: tessl-software-factory
report: skill-change-proof-tessl
reviewed: 2026-12-31
draft: false
gives: [a with-and-without score for a skill, a versioned skill store with security scores, unattended skill runs on a schedule or event, a list of repeated mistakes with evidence]
needs_beside: [fixed tasks drawn from real past mistakes, a separate grader, a GitHub repo and a Tessl account for the product itself]
waits_on: ["test run", "free scoring in Claude Code proven useful but falling short", "price: $100/month"]
stack_parts: [agent-library, chat-protocol, inspector, inspector-repairer, expert-ce, checker, night-builds, overnight-runner, project-state, s04, s07, s10, s11, b03, b06, b16, b17]
reusable_idea: "Treat a skill change like a code change: run the same fixed tasks without the skill, with the old text and with the new text, and keep the change only if the score shows it helped"
could_unlock: "Afterward you could retire a skill on evidence instead of a hunch: when a new Claude model arrives, each skill's fixed tasks run with and without it, and any skill that no longer changes the result is proposed for merging or retiring, joining this test with workshop-before-factory, agent-library, inspector-repairer, b16 and b17; first one hand-run test must tell a useful skill from a useless one, each skill needs its own tasks, and money, safety and approval rules stay off the table."
inferred: [verdict, verdict_note, come_back_when, blocks, gives, needs_beside, waits_on, stack_parts, reusable_idea, could_unlock]
---
## Verdict history
- 2026-12-31 · Shelf (Claude Code already has a free with-and-without test; small tests mislead) · Tested: blank test case made with Claude Code's plugin eval, Skill Creator's averaging on made-up scores, and a simulation of test size (4 tasks x 3 runs confirms a real 15-point gain 32% of the time); no real skill scored because no AI runs were allowed, and Tessl itself not tested because its download was refused here and its scoring needs an account (skill-change-proof-tessl report)
- 2026-12-30 · Shelf · Discovery, unattended (tessl-software-factory)
