---
tool: BM25 for agent search (ranked keyword search)
does: "A free, 30-year-old formula that ranks pages by the words they share with a search, with no AI model; the talk argues it suits agents, which write long exact searches, see why a page matched, and search again"
verdict: shelf
verdict_note: "can be enough when well set up, but not shown to beat meaning search like for like; one search here already favours rare words, so test it as added lanes; Hornet, the speaker's paid engine, is not needed at this size"
come_back_when: "test run: ranked keyword search added as two lanes (alone, and as a short list for plain file search) in the hand-scored search test waiting on the braintrust row, on about ten questions with known answer pages, half of them reworded"
blocks: [17]
brief: bm25-agentic-search
report: finding-the-right-page-bm25
reviewed: 2027-01-01
draft: false
gives: [a ranked list of pages for a keyword search, a visible reason each page matched, a short list of files for an agent to work through]
needs_beside: [text files or records to index, an agent that can reword and search again, meaning search for questions that use different words]
waits_on: ["test run", braintrust]
stack_parts: [cbrain-index, cbrain-mcp, project-state-mcp, subscriptions, agent-library, world-graph, s02, s11, b17]
reusable_idea: "Search in two steps: use a cheap ranked search to pull a short list of files, then let the agent work through that list with plain file tools, and score the finished answer rather than the first search"
could_unlock: "Afterward you could start any job by asking once what was already tried, and get one short ranked list of past lessons, skill rules and knowledge pages, each showing the words it matched, then have Claude work through only those files (project-state-mcp, agent-library, cbrain-mcp, s02, s11). It joins bm25-agentic-search with braintrust's scored test. First, that test must show a ranked list finds the right page more often or in fewer searches, with meaning search kept for reworded questions. Inferred."
inferred: [verdict, verdict_note, come_back_when, blocks, gives, needs_beside, waits_on, stack_parts, reusable_idea, could_unlock]
---
## Verdict history
- 2027-01-01 · Shelf (a lane beside meaning search, not instead of it) · Tested: 20 pages of this library, two searches each; ranked search put the right page first for 17 of 20 own-word searches against 12 for counting words, and in the top five for 7 of 20 reworded ones against 4; small sample; meaning search and repeated searching by an AI not tested (finding-the-right-page-bm25 report)
- 2026-12-31 · Shelf · Discovery, unattended (bm25-agentic-search)
