---
tool: Factory Workstreams (Factory)
does: "Factory's product for long agent work: chat with an orchestrator that only delegates, agents each on their own cloud or local machine, a shared folder of plans and learned preferences as the source of truth, automations on a schedule or event, and pull requests reviewed with walkthroughs"
verdict: shelf
verdict_note: "duplicates the harness's own lead-and-worker builds; what it adds is parallel fan-out and event triggers, behind an account and a plan"
come_back_when: "night builds need to fan out to many parallel workers or outside events need to start work; then a trial account for one large job beside a night build, after Charles's yes to the price"
blocks: [3, 6]
brief: factory-workstreams
report: delegated-agent-work-factory-workstreams
reviewed: 2026-12-08
draft: false
gives: [an always-available orchestrator chat, many parallel agents on their own machines, schedule and event automations, pull requests with walkthroughs]
needs_beside: [a Factory account and plan, a code repo, someone to approve automations and merges]
waits_on: [parallel night builds, an outside event source]
stack_parts: [build-chats, night-builds, overnight-runner, checker, project-manager, chief-engineer, github-mcp, b02, b03, b06]
reusable_idea: "Keep the lead agent free of hands-on work so it is always there to talk to, give every worker one shared folder as the record, and cap open pull requests so review keeps up"
could_unlock: "Afterward you could hand over one chore that touches every code repo as a single goal, and get back one pull request per repo, all worked on at the same time in the cloud, with any failed check sent back to the agent that wrote it, instead of night builds taking one brief at a time. It joins Factory's lead agent, cloud machines and auto-fix with the anti-slop-factory-practices row (each repo's own typed checks and tests are what auto-fix reacts to), shelf (the goal and its limits), github-mcp (reads the pull requests), checker (grades before merge), s04, s07, s10 and b06. Unlike the infinitary route, it needs no computer left on. First, each repo needs checks that run on its pull requests, and there has to be a yes to the sign-up, the repo access and a price. Inferred."
inferred: [verdict, verdict_note, come_back_when, blocks, gives, needs_beside, waits_on, stack_parts, reusable_idea, could_unlock]
---
## Verdict history
- 2026-12-08 · Shelf (duplicates the harness's builds; account and price needed) · Desk review, no hands-on test: harness check of agent-library against the talk's ideas, 4 followed, 2 in part, 5 missed (delegated-agent-work-factory-workstreams report)
- 2026-12-08 · Shelf · Discovery, unattended (factory-workstreams)
