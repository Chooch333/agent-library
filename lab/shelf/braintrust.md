---
tool: Braintrust (evals and run records for AI agents)
does: "Paid service with a free plan for scoring AI systems: runs the same tasks through different setups, compares the scores row by row, and records each step an agent took, including Claude Code sessions; works from a web page, a command line or a Claude connector"
verdict: shelf
verdict_note: "the four-part test is worth copying by hand first; the free plan would do, but it keeps data 14 days and session tracing sends prompts and file contents out"
come_back_when: "test run: one set of questions with known answers, scored with plain file search, meaning search and both, the unused search switched off, each run repeated, cost beside score, by hand with no account; Braintrust itself only if scored tests become regular"
blocks: [6, 16, 17]
brief: braintrust
report: scored-comparison-braintrust
reviewed: 2026-12-31
draft: false
gives: [a scored comparison of two ways of working, a row-by-row list of which tasks changed, a step-by-step record of an agent run]
needs_beside: [tasks with known right answers, a scoring rule or a separate grader, a Braintrust account and key for the product itself, public-only material]
waits_on: ["test run", "more scored tests than can be compared by hand"]
stack_parts: [agent-library, cbrain-mcp, cbrain-index, project-state-mcp, github-mcp, project-state, checker, inspector, overnight-runner, s04, s07, s11, b06, b16, b17]
reusable_idea: "Settle a how-should-the-agent-work argument by running both ways on the same tasks and recording cost beside score, and switch the ruled-out tool off instead of only telling the agent not to use it; in the talk's small test, file search and vector search tied on accuracy and vector search cost four times as much"
could_unlock: "Afterward you could give each kind of question the search route a test shows is best (plain file search, meaning search or both), with cost beside the score, instead of relying on habit. It joins this method with project-state-mcp, cbrain-mcp, github-mcp, agent-library, s07 and b17. First the list needs questions about pages and files, a score for the final answer, and repeat runs with the unused search switched off. Inferred."
inferred: [verdict, verdict_note, come_back_when, blocks, gives, needs_beside, waits_on, stack_parts, reusable_idea, could_unlock]
---
## Verdict history
- 2026-12-31 · Shelf (method first, free tools optional) · Tested: the free tools score locally with no account and nothing sent, but the local summary hides which tasks changed; search comparison and hosted service not tested (scored-comparison-braintrust report)
- 2026-12-31 · Shelf · Discovery, unattended (braintrust)
