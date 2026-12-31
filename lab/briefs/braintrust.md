---
title: "Settling a How-Should-Claude-Work Question with a Scored Test - Braintrust (evals and run records)"
type: discovery-brief
mode: unattended
discovered: 2026-12-31
tools: [braintrust]
brief_url: ""
draft: false
---

# Settling a How-Should-Claude-Work Question with a Scored Test - Braintrust

Discovery Brief · 2026-12-31 · unattended first look

Judged for one kind of work: choosing between two ways for Claude to do a job, such as how it searches files, by scoring both on the same tasks. From the talk "Agentic Search vs Vector Search for Coding Agents: We Ran the Eval" by Jess, a developer relations engineer at Braintrust (AI Engineer channel). It is a shared YouTube video, read from its transcript only.

Evidence marks: **Published** = from the talk, the maker's pages, another source or our own files, read today. **Assumed** = our judgment. **Inferred** = Claude's own answer to a use-case question, given unattended. Nothing here is Tested.

## What it is

The talk teaches a method, shows the product that runs it, then works one example.

**The method.** An eval is a scored test of an AI system. It has four parts: a set of tasks, the setup being tried, a rule for scoring, and the experiment, which is one combination of the other three. Change one part, run again, compare. *Published.*

**The product.** Braintrust is a paid service with a free plan. It stores tasks, scores and experiments, compares runs row by row, and keeps traces (a step-by-step record of what the AI did). It can record Claude Code sessions, including helpers and tool calls. It works from a web page, a command-line tool called `bt`, or a connector for Claude. *Published.*

**The example.** Two ways for a coding agent to find the right code: *Published.*
- **Agentic search:** the agent looks the way a person would. It searches for a word, opens the file, and follows the trail to the next file. Claude Code does this by default.
- **Vector search:** the code is cut into chunks, each stored as numbers that stand for its meaning, and the closest chunks come back.

| Part of the test | What she did |
|---|---|
| Tasks | About 20 real bug fixes from one public Microsoft code repo, rolled back to before the fix |
| Setups | Claude Code in both; one searching normally, one limited to vector search |
| Score | Pass or fail on the repo's own tests |
| Result | Same accuracy; vector search cost four times as much |
| Her reason | Chunks came back without the code around them, so the agent kept searching. One run made 26 searches and still missed how three functions fit together |

She names the limits herself: one run per task, few tasks, one repo, and a "relatively weak" vector setup. The accuracy figure is not given in the talk. *Published.*

## Verdict by tool

| Tool | Verdict | Come back when |
|---|---|---|
| Braintrust | Shelf | test run: one set of questions with known answers, scored with plain file search, meaning search and both, the unused search switched off, each run repeated, cost beside score, by hand with no account; Braintrust itself only if scored tests become regular |

Not Never: it runs from a command line, has a free plan, and nothing found rules it out. The method can be copied without the product. *Published / Assumed.*

## Where it fits

**Harness:** s04 (plan pieces), s07 (check on screen: "grades its own work too kindly"), s11 (deliver: lessons vanish with the session). Blocks: b06 (planner, builder, checker), b16 (one skill per tool pack), b17 (rubric per domain). *Assumed.*

**Stack parts, by id** (*Assumed*):
- **Would test:** agent-library (the skills and rules), and the ways chats find things: cbrain-mcp with cbrain-index, project-state-mcp, and github-mcp.
- **Would stand beside:** checker and inspector, which judge finished work rather than compare two ways of doing it.
- **Could compare setups for:** overnight-runner, one night step at a time.
- **Overlaps:** project-state, where test results are filed today.

It would replace nothing in the blueprint.

## What we could use it for

**Now** (*Inferred*):
- Keep plain file search as the default for Claude working in code. This test gives no reason to build a vector index for our repos.
- When a test must rule out a tool or a file, block it; do not only ask. She found the written instruction was not enough and also had to switch the tools off.
- Give every comparison the same four parts, and write down the cost beside the score. Here the scores tied and the cost decided it.

**Later** (Tech Scout):
- Pick the search route for each kind of question by test, starting from the search list project-state-mcp already has. (Inferred)
- Move a night step to a cheaper setup only when it scores as well as today's, once each run records its usage and answers (overnight-runner, agent-usage-habits, agent-event-ledger). (Inferred)
- Use one set of questions for this row and bm25-agentic-search, so one test informs both. (Assumed)

**Cannot:**
- Say that vector search is worse in general. This was one small test of vector search alone against file search alone. *Published / Assumed.*
- Choose good tasks or a fair scoring rule by itself. *Assumed.*
- Keep a long record for free. The free plan holds data for 14 days. *Published.*

**Use-case answers, Inferred** (unattended mode asks no one): (1) Which job: comparing two ways for Claude to work, ahead of watching a live app. (2) Product or method first: method. (3) Worth a test run: yes, by hand, on a search question.

## What we checked

| Fact | Finding | Mark |
|---|---|---|
| Who | Braintrust; its chief executive, Ankur Goyal, asked for this test | Published |
| Age | Company age not looked up. The talk was fetched 2026-10-05; its own date was not found | Not checked |
| Version | The docs mention command-line version 0.34.0; the latest release was not looked up | Published |
| Price | Starter: $0, no card, 1 GB of data, 10,000 scores and 10 credits a month, 14-day retention; use above that is priced per unit. Pro: $249 a month, 30-day retention. Enterprise: custom | Published |
| Licence | The JavaScript toolkit is Apache-2.0 (free to use, including at a company) and shows 30 stars. The hosted service is not covered by that licence | Published |
| Company use | Sold to companies. The terms of service were not read | Published / not checked |
| Runs with no screen | Yes: `bt` runs in scripts with a key | Published |
| Runs without sending results | The command-line tool lists a setting to run evals without sending logs to Braintrust. Whether it still needs an account was not checked | Published / not checked |
| Data | Claude Code tracing sends prompts, replies, tool inputs and outputs, machine name and user name | Published |
| Free method guides | An Apache-2.0 set of 24 eval skills for Claude Code and similar agents, covering planning, scoring and judging results. Read on a copy of the library; its install line points at Braintrust's own repo | Published |
| Our own files | The fixed test set has six tasks, two setups and a separate blind grader | Published |
| Reading | Transcript, plus 12 web pages, the limit, and built-in web search. The slides were not seen | n/a |
| Tech Scout | Seated 2026-12-31, full; its edits are in | n/a |

**Other tests of the same question.** They measure different things, so the numbers cannot be lined up. *Published.*

| Who | Compared | Found |
|---|---|---|
| Cursor (2025-11-06) | file search alone, against file search plus its own trained meaning search | adding it gave 12.5% higher answer accuracy on average; code kept rose 2.6% in projects of 1,000 or more files |
| Kuba Rogut, turbopuffer (sells a vector database) | normal Claude Code, against short file reads, with and without meaning search, on 50 tasks | fewer irrelevant files read (part of that came from the short reads), but about the same share of the needed code found |
| Nikita Groshin (2026-04-29), testing his own tool | plain word search, tuned word search, and his code index, on 60 tasks | tuned word search was more accurate; his index used about a third of the tokens |
| Braintrust with Vercel (2026-01-22) | database queries, against file search, on counting-style questions over GitHub issues | database queries won at first, 100% to 53%; the gap narrowed after faults in the test were fixed; using both was the most reliable |

The talk says it was prompted by Cursor's post and treats "semantic search" as another name for agentic search. Cursor's post means the opposite: search by stored meaning, used together with word search. So the two results do not contradict each other. Cursor tested adding it; this talk tested swapping to it. *Published / Assumed.*

## What else does this job

- **What the stack does today:** the step-in scorer replays fixed tasks after a file changes, with a separate blind grader, and files the answers. That is already a small eval. It compares a plain chat with a seated expert; it does not compare ways of searching. *Published (our files).*
- **`tessl-software-factory` (shelf):** the same with-and-without idea aimed at skills, waiting on its own hand test. Choosing the model there costs $100 a month. *Published (our shelf).*
- **`agent-event-ledger` (shelf):** a record of every agent step that can be replayed. Braintrust's traces are a hosted version of the recording half. *Published (our shelf) / Assumed.*
- **`harness-prompt-audit` and `agent-enablement` (shelf):** both wait for a before-and-after score. *Published (our shelf).*
- **promptfoo, Inspect and Langfuse:** named beside Braintrust in a comparison article seen as a search title only. *Published (title only).*

## What others are building with it

Searched. These were seen as search-result titles only. None was opened, so dates, results and whether the changes were accepted are unknown.

- **GitHits' command-line tool:** a change by "jlitola" that exports matched local Claude skill evals to Braintrust. https://github.com/githits-com/githits-cli/pull/596
- **kaja:** a change by "wham" that turns the project's eval into a Braintrust eval. https://github.com/wham/kaja/pull/925
- **neunicorn:** a post on monitoring its agent platform that compares Datadog with Braintrust. https://www.neunicorn.com/blog/monitoring-llm-agent-datadog-braintrust/

The first is closest to our case: the tests run locally, and Braintrust holds the results. *Published (titles only) / Assumed.*

## Requirements check

arch-renders, family-arcade, game-dev, maker-build and revit-model-states: **not this tool's job**. It compares ways of working behind all of them and serves no step of any one. *Assumed.*

## Risks and cover

- **Private work would leave the stack.** Session tracing sends prompts and file contents. Cover: never switch on tracing for normal sessions; if it is tried, use one separate session on public files. *Published / Assumed.*
- **A small test can mislead.** With 20 tasks run once each, a tie may be luck. Cover: at least three runs per task, and report the spread. *Published / Assumed.*
- **A tie is not proof, and results do not travel.** A tie in a small one-run test is not proof the two are equal, and a result on bug fixes does not carry over to finding notes or decisions. Cover: test each kind of question on its own. *Assumed.*
- **The test itself can be wrong.** In the Vercel test, five questions had ambiguous or wrong expected answers. Cover: read the failed cases by hand before believing a score. *Published.*
- **The maker tests with its own product.** Cover: treat the four-times figure as one result, not a rule. *Assumed.*
- **Results vanish.** The free plan deletes after 14 days. Cover: keep the score table in our own files. *Published / Assumed.*

## If adopted

- **What gets built:** for the method, a short test sheet (tasks, setups, scoring rule, results with cost), with the questions kept out of this public repo. For the product, an account, one project holding public material only, and a small script that sends in the scores.
- **Dollars:** $0 added for the method, using the subscription's allowance. $0 for Braintrust while use stays inside the free plan; $249 a month for Pro, which nothing here needs.
- **Your hours:** none for the method. For Braintrust, one sign-up and one key.
- **Proof of done:** the same comparison run twice gives the same winner, and the sheet shows score, cost and the failed cases.

All *Assumed*, except the prices (*Published*).

## Test run, if we do one

- **Test problem:** for each kind of question, does Claude find the right answer more often, or more cheaply, by plain file search, by meaning search, or with both?
- **Input:** one set of questions with known answers, starting from the search list project-state-mcp already has, with questions about pages and files added. Some use the source's own words; some describe the idea in different words. The test questions are not written in this public repo.
- **Variants:** plain file search only, with meaning search switched off; meaning search only, with file search switched off; both. Each run is repeated, at least three times, by hand with no account. A separate grader that does not know which setup it is marking scores the final answer, and cost is written beside the score.
- **Questions only a test can settle:** which route is best for each kind of question; whether meaning search helps when the wording differs; how much each costs in tokens; whether Claude uses both well when it has both; how many runs it takes for a winner to hold.
- **Run place:** the chat workspace.

## Sources

- Talk transcript: "Agentic Search vs Vector Search for Coding Agents: We Ran the Eval — Braintrust", https://www.youtube.com/watch?v=T3SS931wU0I
- https://www.braintrust.dev/pricing · https://www.braintrust.dev/docs/reference/cli/overview (read in part) · https://docs.braintrust.dev/evaluate/run-in-code (read in part)
- https://www.braintrust.dev/docs/integrations/developer-tools/claude-code (read in part) · https://www.braintrust.dev/blog/agentic-eval-development (2026-04-08)
- https://github.com/braintrustdata/braintrust-sdk-javascript · https://github.com/Minoo7/eval-library (a copy of Braintrust's eval library)
- https://cursor.com/blog/semsearch (2025-11-06)
- https://vercel.com/blog/testing-if-bash-is-all-you-need (2026-01-22, written by Braintrust)
- https://ai.engineer/talks/zKk7sDMGDEQ-benchmarking-semantic-code-retrieval-on-claude (Kuba Rogut)
- https://dev.to/nike-17/i-benchmarked-code-retrieval-for-ai-coding-agents-on-60-tasks-f9h (2026-04-29)
- https://developer.chrome.com/blog/mwg-technical-deep-dive (2026-11-12; background on joining word and meaning search)
- Search titles only: https://developertoolkit.ai/en/ecosystem/observability/evals-coding-agents/ and the three links under "What others are building with it"
- agent-library `lab/README.md`, `lab/speed-run.md`, `tests/fixed-set.md`, `skills/step-in-scorer/SKILL.md`, the `tessl-software-factory` brief, and the shelf rows named above; cbrain `docs/advisor/stack-briefing.md` (generated 2026-12-28), `concepts/harness-map.md`

All read 2026-12-31.
