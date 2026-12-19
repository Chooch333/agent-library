---
title: "Claude Product News Reading - Claude Changelog"
type: rd-report
brief: claude-changelog
reviewed: 2026-12-19
test_date: 2026-12-19
test_completed: 2026-12-19
status: draft
tools: [claude-changelog]
report_url: ""
clips: []
clips_home: "No output files saved; the test measured text only, in the night run's own cloud workspace"
draft: true
---
# Claude Product News Reading

## Claude Changelog · claude.com/changelog (official feed, entry pages) and the community mirror feed, read 2026-12-19

**Test problem:** Study whether ten recent changelog entries can each be saved as an article that holds only its own entry, at a useful length, by three reads: the community mirror's summary, the entry page cut at its "Earlier updates" heading, and the page's description tag.

**Test date:** 2026-12-19

**Test completion date:** 2026-12-19

**Rev history:**

0. 2026-12-19 · First report, unattended (night run)

**Report status:** Draft

Evidence key: Tested (we ran it and measured it), Published (from the maker's own documentation), Assumed (our judgment, not yet checked).

## 01 Tech description

The Claude changelog is Anthropic's single public page listing what changed across the Claude apps, Claude Code, Claude Platform and its other Claude products, with each entry tagged by launch stage, product, feature, surface, department and account type (Published, via the brief; tags seen on all ten pages read today, Tested). It has an official RSS feed (the standard format news readers pull) that carries a title, a link and a date per entry and no text (Tested: 42 items, 0 with a description). A third-party open-source project, rss-feeds, builds a second feed from the page that adds each entry's one-sentence summary and its stage and product tags (Tested: 377 items). The page began in early December 2026, which is its one "new" fact (Published, via the brief).

### How it runs

- **Where:** any machine that can read a public web page. Today's reads ran from the night run's cloud workspace through a page reader (Tested). Whether the GitHub runner gets the same pages is not tested (see 03).
- **Subscription cost:** none; public page, no sign-in (Tested: all twelve reads needed no account).
- **Cost to run:** $0; a few seconds of reading per night (Assumed).
- **How Claude controls it:** plain feed and page reads, no screen (Tested).
- **Licence:** the changelog is a public page for reading; the mirror project's code is MIT-licensed (Published, its LICENSE file read today).
- **Needs:** nothing beyond the existing nightly feed pipeline (Assumed).

## 02 Findings

Every read worked from the cloud workspace and the cut at "Earlier updates" held on all ten entries: the heading appeared exactly once on every page, the text above it held no other entry's title, and the text below it held two to six other entries (about 250 to 290 words each page) that a whole-page read would have mixed in (Tested). The cut text runs a median of 158 words with title and tags, 103 words of entry body alone; the mirror's summary runs a median of 21 words, and only 3 of the 10 reach a 25-word floor (Tested). The description tag is word for word the mirror's summary on 10 of 10, so variant C adds nothing over A (Tested). Two side findings matter for a feed line: the mirror was ahead, holding seven Dec 18 entries the official feed did not yet list, and the official feed's dates are not the entry dates (4 of 10 differ by one to four days; the mirror's dates match the pages on all ten) (Tested). The route to adopt is the page read cut at "Earlier updates", with the mirror as the list of new entries and the fallback text. Verdict stays **Shelf**: the one open question is whether the GitHub runner, which does the nightly pull, can open the entry pages, and a workflow run is outside an unattended review.

**10 of 10** entry pages cut cleanly at "Earlier updates", no other entry left above the cut (Tested, 2026-12-19)

**103 words** median entry body after the cut, against **21 words** for the mirror summary (Tested, 2026-12-19)

**7 entries** in the mirror not yet in the official feed at read time (Tested, 2026-12-19)

### Inputs the workflow must supply

- The list of new entries: the mirror feed (newer, true dates) or the official feed.
- One page read per new entry, cut at the "Earlier updates" heading.
- An account-type rule (which tags to skip) and a rule for entries with no account tag.

### Harness the Total Harness project needs to build

- A page-read option in the nightly feed pipeline that keeps only the text above a named heading (Assumed).
- The words-per-entry and other-titles check on every pull, so a layout change shows on the feed light (Assumed).
- An account-type filter and the Advisor mark for this source (Assumed).

## 03 Experiment parameters

Three ways of getting one changelog entry's text were compared on the same ten entries, the newest ten in the official feed at read time.

**Test input:** claude.com/changelog/rss.xml (built Dec 18 17:58 GMT) and the rss-feeds mirror's feed_claude_changelog.xml, both read 2026-12-19; the ten entry pages the official feed listed first.

**The test:** read both feeds and the ten pages, then a short script Claude wrote measured, per entry: whether the "Earlier updates" heading appears once, words above and below it, words of entry body (after the tags block), whether any other mirror entry's title appears above the cut, the description tag's words and whether it equals the mirror summary, the account-type tag, and the date shown on the page against both feeds' dates.

**Capabilities tested:** official feed contents; mirror feed contents and freshness; entry page reading with no screen; the cut at "Earlier updates"; description tag; account-type tags; entry dates.

**Capabilities not tested:** whether the GitHub runner gets HTTP 200 on entry pages, because answering it needs a workflow run, which an unattended review does not start; a plain HTTP read (today's reads went through a page reader that renders in a browser, so a plain read may see different markup); the cut on entries with no headline, because none of the ten lacked one.

**Output:** text measurements only; no files saved.

**Settings:** variant A, mirror summary; variant B, page text above "## Earlier updates"; variant C, page description tag.

**Machines and versions:** the night run's cloud workspace, page reader with a fresh read (no cache); Python 3 for the counts.

**What we measured:** words per entry per variant, clean cut yes or no, other entries mixed in, feed lag, date match, account-type spread.

**Side checks:** account types on the ten: Enterprise only 3, API only 1, Individual only 2, mixed 3, none 1 (a Claude for Government entry with no account-type tag at all) (Tested). A rule that skips Enterprise-only entries would drop 3 of 10, and the Government entry would pass it unless a product rule catches it (Tested for the counts; Assumed for the rule).

**Saved test files:** none; nothing here is a later workflow step's input.

## 04 Results by test environment

### A · Mirror one-sentence summary

rss-feeds mirror feed · cloud workspace · **Verdict: Shelf**

- **Time per output:** one feed read for all entries (Tested).
- **Time for the full deliverable:** one read (Tested).
- **Cost:** $0 (Tested).
- **Quality:** clean, own entry only; median 21 words, range 13 to 34; 3 of 10 reach 25 words (Tested). Newest of the three lists, with true entry dates (Tested).
- **Verdict:** Shelf.
- **Verdict note:** Good as the list of new entries and as fallback text; too short alone for a 25-word floor.

### B · Entry page cut at "Earlier updates"

claude.com entry pages · cloud workspace via page reader · **Verdict: Shelf**

- **Time per output:** one page read per entry (Tested; ten read in one batch).
- **Time for the full deliverable:** one batch of up to ten pages (Tested).
- **Cost:** $0 (Tested).
- **Quality:** the cut held on 10 of 10; no other entry above the cut; median 158 words with tags, 103 words of body, range 41 to 187 body words (Tested).
- **Verdict:** Shelf.
- **Verdict note:** The best text of the three; Shelf until the GitHub runner is shown to open the pages.

### C · Entry page description tag

claude.com entry pages · cloud workspace · **Verdict: Shelf**

- **Time per output:** one page read per entry (Tested).
- **Time for the full deliverable:** one batch (Tested).
- **Cost:** $0 (Tested).
- **Quality:** identical to the mirror summary on 10 of 10 (Tested).
- **Verdict:** Shelf.
- **Verdict note:** Adds nothing over A and costs a page read each.

### Comparison across variants

| Entry | A mirror words | B body words | C tag words | Cut clean |
|---|---|---|---|---|
| Web search turns on by default | 19 | 87 | 19 | yes |
| Usage and spend views, Claude for Government | 25 | 131 | 25 | yes |
| Your library | 21 | 70 | 21 | yes |
| Claude finds verification codes | 23 | 121 | 23 | yes |
| Project tags GA | 33 | 97 | 33 | yes |
| Claude Data certified queries GA | 13 | 187 | 13 | yes |
| Claude Whiteboards GA | 16 | 104 | 16 | yes |
| Smart Reports MCP beta | 17 | 111 | 17 | yes |
| Enterprise Frontier Safeguards beta | 21 | 102 | 21 | yes |
| Connect multiple Google accounts | 34 | 41 | 34 | yes |

All counts Tested, 2026-12-19.

## 05 Use cases

### Now

- Nothing runs on it yet (Assumed).

### Later

- A nightly source that saves each new Claude product change with its own text, for the graph and the Stack Advisor (Tested that the text can be cut cleanly; Assumed for the use).
- A release that wakes the shelf rows and clean-ups waiting on it, by matching entry tags to rows' waiting lines (Assumed; the brief's idea).
- Dated retirement entries as early warnings before a part breaks (Assumed).

### Cannot

- Give entry text through the official feed (Tested: 0 of 42 items carry any).
- Give true entry dates through the official feed (Tested: 4 of 10 differ from the page).

## 06 Requirements check

It serves no listed speed run: not this tool's job. It feeds the stack's reading side (Assumed).

## 07 Risks and cover

- **Runner reach unproven.** The nightly pull runs on the GitHub runner; today's reads did not. Cover: one reach check from the runner before the source line is added (Assumed).
- **Plain read differs from page reader.** The page reader renders like a browser; a plain read may see raw markup. Cover: the same reach check counts words above the cut (Assumed).
- **Layout change moves the heading.** Cover: the words-per-entry and other-titles check on every pull (Assumed).
- **Wrong dates from the official feed.** Cover: take the date from the mirror or the page, not the official feed (Tested that those match).
- **Entries with no account tag.** Cover: a product rule beside the account-type rule (Tested that one in ten has none).
- **Third-party mirror stops.** Cover: the official feed still lists new entries, a little later (Tested that it lags; Assumed for the cover).

## 08 If adopted

- **What gets built:** a page-read option cut at a named heading in the nightly feed pipeline, one source line for the changelog, an account-type filter and the Advisor mark (Assumed).
- **Dollars:** $0 (Assumed).
- **Charles's hours:** none (Assumed).
- **Proof of done:** the first nightly pull from the runner saves at most fifteen changelog entries, each holding only its own entry at 40 words or more, and a Claude feature from the changelog appears in the graph the next day (Assumed).

## 09 Sources

- Discovery Brief: Claude Product News Reading - Claude Changelog (`claude-changelog`), 2026-12-19.
- claude.com/changelog/rss.xml, read 2026-12-19.
- github.com/Olshansk/rss-feeds feed_claude_changelog.xml and LICENSE, read 2026-12-19.
- Ten claude.com/changelog entry pages with page metadata: web-search-on-by-default, government-usage-and-spend-views, your-library, claude-finds-verification-codes, project-tags-is-now-generally-available, claude-data-certified-queries-live-sharing-ga, claude-whiteboards-is-now-generally-available, smart-reports-mcp, enterprise-frontier-safeguards-for-platforms-beta, connect-multiple-google-accounts; read 2026-12-19.
- Not tested, and why: the GitHub runner's reach to the entry pages (needs a workflow run, outside an unattended review); a plain HTTP read (the run's only reach is a page reader); entries with no headline (none in the ten).
