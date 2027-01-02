---
tool: intent.md (Anthropic's AI-native SDLC playbook)
does: "Method, not a product: write each request as a short file (problem, outcome, who it affects, limits, open questions) that the spec, the plan, the build and its review all trace back to"
verdict: shelf
verdict_note: "method; build briefs already carry a frozen 'Asked for' block, so a separate file adds little; what is left to test is checking the finished build against those words"
come_back_when: "test run: a fresh checker compares the 'Asked for' words of about ten finished builds first with the brief's acceptance checks, then with the finished work, including one build known to have closed with its request unmet and one planted miss, and we count real misses, where each began, and false alarms"
blocks: [2, 6, 17]
brief: intent-md
report: builds-match-the-request-intent-md
reviewed: 2027-01-02
draft: false
gives: [a short record of what was asked for and why, a chain of files from request to result, a fixed point to check finished work against]
needs_beside: [an interview step that draws out the request, a separate checker, tests that show the build works]
waits_on: ["test run"]
stack_parts: [da-chats, shelf, project-state, build-chats, night-builds, overnight-runner, checker, inspector, stack-repairer, stack-advisor, agent-library, s04, s07, s11, b02, b06, b17]
reusable_idea: "Freeze the request in the asker's own words before design starts, then check the finished work against those words, not only against the plan made from them"
could_unlock: "Afterward you could have a night build held to the words of the request from both ends: before it starts, anything asked for that no acceptance check covers is added to the brief, and after it lands, anything still missing is fixed in the same night's revision round instead of the build closing as done. It joins the frozen request (da-chats, shelf) with overnight-runner and night-builds (the expert read before and after a build, and the revision round), the checker's fresh-reader rule, s04, s07 and b06. First the test run must show the comparison finds real misses with few false alarms, and those two reads must be told to make it. Inferred."
inferred: [verdict, verdict_note, come_back_when, blocks, gives, needs_beside, waits_on, stack_parts, reusable_idea, could_unlock]
---
## Verdict history
- 2027-01-02 · Shelf (method; no separate file needed) · Tested: 13 finished builds read against their requests by one reader, not a fresh checker; the known miss and one possible new miss found, 3 could not be judged (builds-match-the-request-intent-md report)
- 2027-01-02 · Shelf · Discovery, unattended (intent-md)
