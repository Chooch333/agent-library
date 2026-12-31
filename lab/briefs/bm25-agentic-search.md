---
title: "Finding the Right Page for an Agent - BM25 (ranked keyword search)"
type: discovery-brief
mode: unattended
discovered: 2026-12-31
tools: [bm25-agentic-search]
brief_url: ""
draft: false
---

# Finding the Right Page for an Agent - BM25

Discovery Brief · 2026-12-31 · unattended first look

Judged for one kind of work: how well Claude finds the right page in the harness's own notes, records and knowledge pages. From the talk "The unreasonable effectiveness of BM25 for agentic search" by Jo Kristian Bergum, CEO of Hornet (AI Engineer channel). It is a shared YouTube video, read from its transcript only.

Evidence marks: **Published** = from the talk, a paper, a maker's page or our own files, read today. **Assumed** = our judgment. **Inferred** = Claude's own answer to a use-case question, given unattended. Nothing here is Tested.

## What it is

BM25 ("best match 25") is a formula, about 30 years old, for ranking pages by the words they share with a search. A rare word counts for more than a common one, and page length is allowed for. It needs no AI model. The usual alternative, meaning search, uses an AI model to turn text into numbers and finds pages with a similar meaning even when the words differ. *Published.*

Bergum's argument is that the formula has not changed; the searcher has. *Published:*
- **Agents search well.** They know names, dates and terms, write long exact searches, read the results and search again.
- **Word matches explain themselves.** The agent can see why a page came back, and reword.
- **The settings matter.** His question is "which BM25 do you mean?" A popular benchmark made BM25 look weak partly because its settings did not suit long pages.
- **Search, then work on the files.** Use BM25 to pull likely pages into a folder, then let the agent use its ordinary file tools on that folder.
- **Judge the finished task.** Score whether the agent got the right answer in the end, not whether its first search did.

Hornet, his company, sells a search engine for agents. It is one way to run BM25, not a requirement.

## Verdict by tool

| Tool | Verdict | Come back when |
|---|---|---|
| BM25 for agent search | Shelf | test run: add ranked keyword search as two more lanes in the hand-scored search test waiting on the `braintrust` row |
| Hornet (covered by the same row, no row of its own) | Shelf | a collection reaches millions of pages and free tools are too slow, and there is a price to say yes to |

Not Never: free versions run from a command line under an open licence. *Published.*

## Where it fits

**Harness:** s02 (pick lane: each session starts knowing nothing of past builds) and s11 (deliver: a lesson helps only if it is found again). Block: b17 (rubric per domain), for judging search by the finished task. *Assumed.*

**Stack parts, by id** (*Assumed*):
- **Would join:** cbrain-index and cbrain-mcp, which already search by meaning and by keyword.
- **Partly has it:** project-state-mcp, which already gives rare words more weight. *Published (our files).*
- **Could feed:** subscriptions and agent-library, whose records are full of exact names.
- **Already has it:** world-graph. Graphiti, the open-source library under it, includes BM25 in its search. *Published (our files).*

It would replace nothing in the blueprint.

## What we could use it for

**Now** (*Inferred*):
- Search with exact names, dates and quoted phrases, then reword after reading the results, before deciding something is not there.
- Pull a short list of pages first, then use plain file search inside that list.
- When judging a search tool, score the final answer and count the searches it took.

**Later:**
- Ask once what was already tried, and get one short ranked list from past lessons, skill rules and knowledge pages, with the matching words shown. *Inferred.*
- Pull likely repeats of an old correction by their exact words, so a weekly review reads a short list instead of everything. *Inferred.*
- Both wait on the test showing that ranking helps at our size; meaning search stays for reworded questions. *Assumed.*

**Cannot:**
- Match different words for the same idea. "Reset my password" will not find a page called "Account recovery". *Published.*
- Fix a missing page. If the fact was never saved, no ranking finds it. *Assumed.*

**Use-case answers, Inferred** (unattended mode asks no one): (1) Which job: finding pages in our own records, not searching the web. (2) Technique or product first: technique. (3) Worth a test run: yes, as two added lanes in a test already waiting, not a separate one.

## What we checked

| Fact | Finding | Mark |
|---|---|---|
| Who and how old | A public formula, about 30 years old; no owner | Published (talk) |
| Free version to try | `bm25s`, a Python library: MIT licence, about 1,800 stars, adjustable settings, a command line, and a built-in MCP server (a door Claude can use) | Published |
| Runs with no screen | Yes | Published |
| Company use | The MIT licence allows it | Published |
| Benchmark, same AI model | GPT-5 on BrowseComp-Plus (830 riddle-like questions, about 100,000 web pages): 58% with the original BM25 setup, 73% with meaning search, 75% with tuned BM25 and better search tools | Published (Waterloo's Pi-Serini page) |
| What that does not show | The 75% run changed the tools as well as BM25, and the page lists no meaning-search run with those same tools. It shows BM25 can be enough, not that it beats meaning search | Assumed |
| BM25 alone at larger scale | A paper the talk praises (Dr-DCI) says BM25 alone does "substantially worse" as the collection grows from 100,000 to 10 million pages. Search plus working on the pulled files holds up: 71% to 73% on the same benchmark | Published |
| A separate study, not from Waterloo | Agents write web-style searches with quoted phrases, which suits keyword search and also some newer AI-based methods. Searching passages avoids the page-length problem; a second ranking step helps a lot | Published (SIGIR 2026) |
| Settings | Pi-Serini used k1 = 25 and b = 1; common defaults are 1.2 and 0.75 | Published |
| Our database type | Postgres's built-in text ranking is not BM25; real BM25 needs an add-on. Supabase's overview page does not say whether one is offered | Published / not confirmed |
| Hornet | Runs as a hosted service, on your own machines or in your own cloud. No price on its home page. Its speed chart compares unnamed rivals | Published (maker's claims) |
| Reading | Transcript plus 12 web pages, the limit. Papers were read as abstracts or project pages, not in full; the slides were not seen | n/a |
| Tech Scout | Seated 2026-12-31, full mode; filled `could_unlock` and Later | n/a |

## What else does this job

- **What Claude does today:** plain file search in a repo, plus the meaning-and-keyword search behind cbrain-mcp and project-state-mcp. Plain file search finds every match but does not rank them. That is fine for a few hundred files and gets noisy as they grow. *Published (our files) / Assumed.*
- **Meaning search:** better when the words differ, but it needs an AI model to process every page. *Published.*
- **Both together:** the common compromise. Hornet's own blog says there is no single best mix; it depends on the kind of search. *Published.*
- **Shelf rows on the same ground:** `braintrust` (filed the same night) covers a different talk that compared file search with meaning search for coding agents. `parallel-web-search` searches the open web, not our records. `files-to-database-pipeline` improves the records themselves. *Published (our shelf).*

## What others are building with it

Searched; three accounts from people who used it. *Published.*

- **Eric Tramel** (2026-02-07) joined BM25 to Claude Code's saved conversations through a one-file MCP server. He showed the code and real searches. Asked to review its own history, the agent found habits such as briefing its helpers too vaguely. https://eric-tramel.github.io/blog/2026-02-07-searchable-agent-memory
- **Enjoy Kumawat** (2026-07-04) joined SQLite's built-in BM25 search to a coding agent's logs and tool output, instead of meaning search. He showed code, not measurements, and would still use meaning search for ordinary prose. https://dev.to/enjoy_kumawat/i-ditched-vector-search-for-my-coding-agents-memory-fts5-won-22g2
- **Tim Uy** (2026-02-26) joined three keyword indexes to meaning search in srclight, a code search server. He reports Claude Code going from about 20 tool calls a task to about 6, and says you need both kinds. https://dev.to/tofutim/how-we-built-a-hybrid-fts5-embedding-search-for-code-and-why-you-need-both-4ec2

## Requirements check

arch-renders, family-arcade, game-dev, maker-build and revit-model-states: **not this tool's job**. It helps Claude find past work for any of them and serves no step of any one. *Assumed.*

## Risks and cover

- **The speaker sells a BM25 engine.** Cover: rely on the university papers and our own test, not his speed chart. *Published / Assumed.*
- **Copied settings can hurt.** Pi-Serini's were chosen for long web pages; ours are mostly shorter notes. Cover: start with the defaults and change one setting at a time. *Assumed.*
- **Dropping meaning search would lose reworded matches.** Cover: add ranked keyword search beside it; remove nothing on the strength of this talk. *Assumed.*
- **A keyword search can fail on long searches.** Some tools return only pages that contain every word, and agents write long searches. Cover: check that a ten-word search still returns ranked results. *Assumed.*

## If adopted

- **What gets built:** a ranked keyword lane beside the existing search, or a small searchable index over one set of files.
- **Dollars:** $0 for the free library. Hornet's price was not found.
- **Your hours:** none.
- **Proof of done:** on questions with known answers, Claude reaches the right page more often, or in fewer searches, than it does today.

All *Assumed*, except the free licence (*Published*).

## Test run, if we do one

- **Test problem:** does ranked keyword search help Claude find the right page in our own files, compared with the lanes already planned for the `braintrust` test?
- **Input:** the public agent-library files, and about ten questions whose answer page is known: half using the page's own words, half reworded.
- **Variants worth comparing:** add two lanes to that test's three: BM25 with default settings, and BM25 to pull 20 pages followed by plain file search inside them. Allow rewording in every lane.
- **Questions only a test can settle:** whether ranking matters at our size; how much is lost on the reworded questions; whether searching sections beats searching whole pages; how many searches each lane needs.
- **What it would not settle:** a result on these files says nothing certain about the two live searches; each needs its own check.
- **Run place:** the chat workspace.

## Sources

- Talk transcript: "The unreasonable effectiveness of BM25 for agentic search — Jo Kristian Bergum, Hornet.dev", https://www.youtube.com/watch?v=fZH97QHHYjY
- https://hornet.dev/ · https://hornet.dev/blog (index page only)
- https://frutik.github.io/awesome-search/Articles/This-Is-What-Agentic-Retrieval-Looks-Like (a third party's summary of Hornet's query study)
- https://ricky42613.github.io/piserini (Pi-Serini, University of Waterloo; arXiv 2605.10848)
- https://arxiv.org/abs/2606.14885 (Dr-DCI, 2026-06-12; abstract)
- https://arxiv.org/abs/2602.21456 (Revisiting Text Ranking in Deep Research, SIGIR 2026; abstract)
- https://github.com/xhluca/bm25s
- https://neon.com/faqs/bm25-relevance-ranking-postgres-full-text-search · https://supabase.com/docs/guides/database/extensions
- The three accounts linked above
- agent-library `lab/README.md`, `lab/speed-run.md` and the shelf rows named above (`braintrust` was filed the same night); cbrain `docs/advisor/stack-briefing.md` (generated 2026-12-28), `concepts/harness-map.md`

All read 2026-12-31.
