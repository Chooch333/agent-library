---
tool: Claude's prompt-audit and harness-audit (claude-api skill)
does: "Two Claude Code commands from Anthropic that read an agent's instructions (prompt-audit) and the code around it (harness-audit), report what was written for older models, is out of date or contradicts itself, and propose edits without applying them"
verdict: shelf
verdict_note: "comes with Claude Code and only proposes; prompt-audit fits the harness's written skills, harness-audit only the parts whose code calls Claude"
come_back_when: "the fixed set of tasks is ready to run before and after a skill edit, or the default Claude model changes; then run prompt-audit again with the longer note of what must stay (add read-backs, length guides and helper rules), and try harness-audit on one part that calls Claude from code (email-watcher)"
blocks: [6, 15, 16, 17]
brief: harness-prompt-audit
report: outgrown-instructions-prompt-audit
reviewed: 2026-12-17
draft: false
gives: [a list of outdated or contradictory instructions with file and line, proposed edits one finding at a time, a checklist of harness habits newer models no longer need]
needs_beside: [git 2.45 or newer with a full-history clone if line ages are wanted, a check of each proposal against the live part, a note of what must stay, a fixed set of tasks to run before and after a change (six exist; the guide asks for 20 to 30)]
waits_on: ["a before-and-after run on the fixed set of tasks"]
stack_parts: [agent-library, chat-protocol, overnight-runner, night-builds, checker, build-chats, da-chats, inspector, inspector-repairer, cbrain-mcp, project-state-mcp, github-mcp, world-graph, email-watcher, email-approval-gate, archivist, cbrain-ui-app, smoke-tests, s04, s07, s10, s11, b06, b15, b16, b17]
reusable_idea: "Treat every rule, check and limit as a patch for one model: write down which failure it was added for, and when the model changes, test whether that failure still happens before keeping the patch"
could_unlock: "Afterward you could have each new Claude model set off a clean-up of the harness's own instructions: prompt-audit lists the lines in agent-library and chat-protocol written for older models, each proposed fix is tried alone against the same fixed tasks before and after, and only fixes that score no worse go to inspector-repairer, with changelogs, decision references, approval gates and expert seats off the table. It joins this audit with agent-library, chat-protocol, inspector-repairer, agent-enablement (whose missing with-and-without check this would supply), b15 and b17. First a test run must show the findings are mostly right, the fixed task set must grow from six toward the 20 to 30 the guide asks for, and something must start the audit when a model is released. Inferred."
inferred: [verdict, verdict_note, come_back_when, blocks, gives, needs_beside, waits_on, stack_parts, reusable_idea, could_unlock]
---
## Verdict history
- 2026-12-17 · Shelf (finds real faults, but every proposal needs checking by hand) · Tested: the public guide followed by hand on night-run, stack-repairer and video-reader, proposals only (10 of 17 findings right, 8 of 14 proposed edits); the command itself, harness-audit and any effect on cost or quality not tested (outgrown-instructions-prompt-audit report)
- 2026-12-17 · Shelf · Discovery, unattended (harness-prompt-audit)
