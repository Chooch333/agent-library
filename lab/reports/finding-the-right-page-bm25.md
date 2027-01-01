---
title: "Finding the Right Page for an Agent - BM25 (ranked keyword search)"
type: rd-report
brief: bm25-agentic-search
reviewed: 2027-01-01
test_date: 2027-01-01
test_completed: 2027-01-01
status: draft
tools: [bm25-agentic-search]
report_url: ""
clips: []
clips_home: "Scripts, questions and results in the project files folder, lab-outputs/bm25-agentic-search/test-files.md; not in this repo"
draft: true
---
# Finding the Right Page for an Agent

## BM25, through the free bm25s library 0.3.18 and SQLite 3.55.0

**Test problem:** Study whether ranked keyword search puts the right page nearer the top than plain word matching does, on this library's own pages, when the question uses the page's words and when it does not.

**Test date:** 2027-01-01

**Test completion date:** 2027-01-01

**Rev history:**

0.  **2027-01-01** First report, unattended (night run)

**Report status:** Draft

Evidence key: Tested (we ran it and measured it), Published (from the maker's own pages, a paper's page or our own files), Assumed (our judgment, not yet checked). The use case and the verdict are Claude's own, so both are Inferred. No AI did any searching here: each question was searched once, with no second try.

## 01 Tech description

**BM25** is a public formula, about 30 years old, that ranks pages by the words they share with a search. Rare words count for more, and page length is allowed for. It uses no AI model (Published). **bm25s** is a free Python library that runs it. **SQLite**, a small free database that comes with Python, has its own version built in (Tested). **Hornet**, the speaker's company, sells a search engine for agents; it is not needed to use BM25 (Published).

### How it runs

- **Where:** on any machine with Python. It gave the same results with the network removed (Tested).
- **Version:** bm25s 0.3.18, released 2026-12-28 (Published; installed today).
- **Subscription cost:** none for bm25s or SQLite (Published). Hornet's home page shows no price, and its pricing address returned "page not found" (Tested).
- **Cost to run:** $0. Preparing 539 pages took about 0.4 seconds; a search took under 1 millisecond (Tested).
- **How Claude controls it:** a short script, a command line, or a built-in connector (an "MCP server", a door Claude can use). All three ran, the last two only after a fix (Tested; see section 04).
- **Needs:** Python and the text files. No account and no graphics card (Tested).
- **Licence:** MIT, which allows company use (Published).

## 02 Findings

**When the question used the page's own words, ranking put the right page first more often.** BM25 had it first for 17 of 20 questions and in the top five for all 20. Simply counting how many of the words each page contains had it first for 12 and in the top five for 17 (Tested).

**When the question was reworded, every method was poor.** BM25 had the right page in the top five for 7 of 20; counting words, 4 of 20. Asking for pages that contain every word returned nothing at all for 16 of the 20 (Tested). Ranking softens the problem of different words; it does not solve it.

**Twenty questions is a small test.** In the top five, BM25 won three questions and lost none on each half. A gap that size can happen by chance about one time in four (Tested). The direction agrees with the brief; the size of the gain is not settled.

**Copied settings and extra steps did not clearly help.** The university project's settings (k1 = 25, b = 1) did no better on own-word questions, and found 5 reworded answers in the top five against 7 with the defaults (Tested).

Route: use ranked keyword search beside meaning search, never in place of it, and start with default settings. Verdict: **Shelf**, unchanged (Inferred). The comparison with meaning search, and with Claude free to search again, is still to run.

**17 against 12** of 20 own-word questions with the right page first: BM25 against counting words (Tested)

**7 against 4** of 20 reworded questions with the right page in the top five (Tested)

**$0**, and about 0.4 seconds to prepare 539 pages (Tested)

### Inputs the workflow must supply

- The text files, and a step that prepares them again when they change.
- Searches written with exact names and terms, and a second wording when the first fails.

### Harness the Total Harness project needs to build

- A small search script over one set of files that returns page names and short extracts, not whole pages.
- Meaning search kept as the other lane for reworded questions.
- A rule that an empty "every word" search is not proof that a page does not exist (Assumed).

## 03 Experiment parameters

We asked the same 40 searches of ten search methods and recorded where the right page landed.

**Test input:** all 539 Markdown pages of this public library, about 882,000 words, at commit `4cd12dc`.

**The test:** a fixed random draw picked 20 pages: 12 working pages (skills, experts, references, designs) and 8 lab pages. For each page we wrote one search in its own words and one reworded to avoid its key terms. The questions were fixed before the first run and not changed after it.

**What counts as right:** the drawn page. For a lab page, its own brief, shelf row or report also counts. No other page counts, even if it might help, so the scores may be a little low for every method.

**Capabilities tested:** ranking, default and copied settings, whole pages against sections, treating "runs" and "running" as one word (stemming), a shortlist of 20 pages followed by word counting, long searches, the command line, the connector, running offline.

**Capabilities not tested:**
- Meaning search: it needs an AI model's files or a paid key, neither of which this night review may use.
- Claude rewording and searching again, which is the talk's main argument: it needs AI runs.
- Whether a finished answer improves: same reason.
- The live searches in use today: a result on these files does not carry over to them.
- Hornet: it is a hosted or licensed product with no price shown.

**Output:** the position of the right page for each search and method.

**Settings:** bm25s defaults (k1 = 1.5, b = 0.75, common English words dropped), unless a row says otherwise. Own-word searches ran 6 to 15 words; reworded ones 8 to 17.

**Machines and versions:** cloud workspace, 2 processor cores, Python 3.13.18, bm25s 0.3.18, SQLite 3.55.0.

**What we measured:** right page first, in the top 5, in the top 20; searches that returned nothing; time.

**Side checks:** a second run and a run with no network gave the same positions (Tested). SQLite's separate version of BM25 matched bm25s in the top five on both halves, 20 and 7, so the result does not hang on one library (Tested).

**A known bias:** Claude wrote both versions of each question after reading parts of the page. Every own-word search used only words found in its page, which flatters every keyword method.

**Saved test files:** project files folder, `lab-outputs/bm25-agentic-search/test-files.md`.

## 04 Results by test environment

Right page found, out of 20. All Tested.

| Method | Own words: first | Own words: top 5 | Reworded: first | Reworded: top 5 | Reworded: top 20 |
|---|---|---|---|---|---|
| Pages with every word, in folder order | 12 | 17 | 0 | 0 | 1 |
| Pages with any word, in folder order | 0 | 0 | 0 | 0 | 1 |
| Count of words matched | 12 | 17 | 2 | 4 | 8 |
| **BM25, defaults, whole pages** | **17** | **20** | **2** | **7** | **11** |
| BM25 with stemming | 16 | 20 | 2 | 6 | 11 |
| BM25, k1 = 25, b = 1 | 17 | 20 | 3 | 5 | 7 |
| BM25 on sections | 16 | 19 | 5 | 7 | 10 |
| BM25 shortlist of 20, then count words | 13 | 19 | 2 | 5 | 11 |
| SQLite, every word (its default) | 16 | 19 | 0 | 0 | 0 |
| SQLite, any word | 17 | 20 | 3 | 7 | 10 |

### Plain word matching

No ranking, or a simple count · **Verdict: no change; it stays as it is**

- **Time:** 5 to 26 milliseconds a search (Tested)
- **Result:** very good when the exact words are known: every own-word search listed the right page, among a median of 2 files (Tested).
- **Cost:** $0
- **Quality:** it breaks on rewording. Asking for every word returned nothing for 16 of 20; asking for any word returned about 510 of the 539 pages (Tested).

### BM25 in bm25s

Defaults, whole pages · **Verdict: Shelf**

- **Time:** 0.4 milliseconds a search (Tested)
- **Result:** the best or equal best in the top five on both halves (Tested).
- **Cost:** $0
- **Quality:** searching sections put the right page first for 5 reworded questions against 2, but the top five were no better (Tested). That is worth another look with more questions.
- **Verdict note:** good enough to be a lane, not proof that it can work alone.

### BM25 in SQLite

Built in, nothing to install · **Verdict: Shelf**

- **Time:** 0.3 to 3 milliseconds a search (Tested)
- **Result:** with "any word" set, level with bm25s. In its default, which needs every word, it returned nothing for 18 of 20 reworded searches and 1 of 20 own-word ones (Tested).
- **Cost:** $0
- **Verdict note:** the simplest way to try this. The "any word" setting is essential, because agents write long searches.

### The library's command line and connector

bm25s 0.3.18, fresh install · **Verdict: Shelf**

- **Time:** 2.5 seconds to prepare the pages and 5.5 seconds for a first search by command line (Tested)
- **Result:** installed with its "cli" and "mcp" extras, neither worked at first. The command line stopped until `numba` was added. The connector exited with an error code and no message, because it does not work with version 2 of the connector toolkit that gets installed; adding `mcp<2` fixed it (Tested).
- **Quality:** the connector returns whole pages. Ten results for one search came to about 35,000 words (Tested).
- **Verdict note:** index sections, or write a short script instead.

No comparison image: the outputs are text.

## 05 Use cases

### Now

- Search with exact names and terms first, then try other words before deciding a page does not exist (Inferred, from the test above).
- Treat an empty result from an "every word" search as "try again", not as "not there" (Inferred, same).

### Later

- Add a ranked keyword lane to the scored test waiting on the `braintrust` row, beside plain file search and meaning search, with rewording allowed (Inferred).
- One ranked short list across past lessons, skill rules and knowledge pages, if that test supports it (Inferred).

### Cannot

- Reliably find a page that uses different words: 13 of 20 reworded searches missed the top five (Tested).
- Show that meaning search is unnecessary. This test did not include it.

## 06 Requirements check

| Speed run | Answer | Path |
|---|---|---|
| arch-renders | **Not this tool's job** | It helps find past notes; it makes no renders (Assumed). |
| family-arcade | **Not this tool's job** | No requirement depends on it (Assumed). |
| game-dev | **Not this tool's job** | Same (Assumed). |
| maker-build | **Not this tool's job** | Same (Assumed). |
| revit-model-states | **Not this tool's job** | Same (Assumed). |

## 07 Risks and cover

- **Reading too much into 20 questions.** Cover: treat the direction as a lead, and use more questions before moving any live search.
- **Dropping meaning search.** The reworded half shows what would be lost if keywords worked alone. Cover: add, never replace.
- **A search that needs every word fails silently.** Cover: set "any word", and test one long search before trusting a tool.
- **The connector floods the session with text.** Cover: index sections and ask for few results.
- **A fresh install of the connector is broken today.** Cover: pin `mcp<2`, or use SQLite.
- **The speaker sells a search engine.** Cover: nothing here relies on his figures.

## 08 If adopted

- **What gets built:** one short search script over one set of files, using SQLite or bm25s.
- **Dollars:** $0 (Tested for the software; no paid part is needed).
- **Your hours:** none (Assumed).
- **Proof of done:** on questions with known answers, Claude reaches the right page more often, or in fewer searches, than with today's search, with rewording allowed in both.

## 09 Sources

- Discovery Brief: Finding the Right Page for an Agent - BM25 (bm25-agentic-search), 2026-12-31. The talk was not re-read: "The unreasonable effectiveness of BM25 for agentic search", https://www.youtube.com/watch?v=fZH97QHHYjY
- https://github.com/xhluca/bm25s · https://pypi.org/project/bm25s/ (version, licence)
- https://hornet.dev/ · https://hornet.dev/blog (index page only) · https://hornet.dev/pricing (not found)
- https://ricky42613.github.io/piserini (settings; its GPT-5 figure is unchanged at 74.58%, and its best listed result is 83.13% with a newer model)
- https://supabase.com/docs/guides/database/extensions (updated 2026-12-29; the page still does not say whether a BM25 add-on is offered)
- Lab report: Settling a How-Should-Claude-Work Question with a Scored Test - Braintrust (scored-comparison-braintrust), 2026-12-31.
- Packages installed: `bm25s` 0.3.18, `PyStemmer` 3.2.1, `numba` 0.68.1, `mcp` 2.4.1 and 1.30.0 (PyPI).
- Not tested, and why: meaning search, repeated searching by an AI, the live searches and Hornet. See section 03.
- Test files: project files folder, `lab-outputs/bm25-agentic-search/test-files.md`.

All read 2027-01-01.
