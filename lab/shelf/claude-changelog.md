---
tool: Claude changelog (claude.com/changelog)
does: "Anthropic's single public list of what changed across Claude (apps, Claude Code, Platform), tagged by stage, product, surface and account type, with a titles-only RSS feed"
verdict: shelf
verdict_note: "official feed carries no entry text"
come_back_when: "runner check: the GitHub runner gets HTTP 200 on entry pages and the same clean text above the \"Earlier updates\" heading (the cut held on 10 of 10 entries from the cloud workspace, 2026-12-19)"
blocks: []
brief: claude-changelog
report: product-news-claude-changelog
reviewed: 2026-12-19
draft: false
gives: [dated Claude product change entries, launch stage and account-type tags, retirement dates]
needs_beside: [a reader that keeps only an entry's own section, or the community mirror feed, an account-type filter, the existing nightly feed pipeline]
waits_on: [rss-feeds, nightly-loader]
stack_parts: [rss-feeds, nightly-loader, collector, world-graph, stack-advisor, expert-ce, s02]
reusable_idea: "When an official feed carries only titles, keep the entry page's text up to its first repeated-list heading; a fixed cut point beats a whole-page read"
could_unlock: "Afterward you could have a Claude release wake the shelf rows and the clean-ups that wait on it, the day it ships: a changelog entry for a new default model starts the harness-prompt-audit pass its row still has no trigger for, and an entry for a feature a shelved row waits on (claude-dreaming's hosted pass, claude-code-remote-control's server mode) goes to chief-engineer as that row's come-back-when met, joining the changelog with rss-feeds, nightly-loader, rd-lab, chief-engineer, stack-advisor, harness-prompt-audit, claude-dreaming, claude-code-remote-control, s02 and s11; first the test run must give clean entry text, and something must match an entry's product and feature tags to the rows' waits_on and come_back_when lines, which no part does today. Inferred."
inferred: [verdict_note, come_back_when, blocks, gives, needs_beside, waits_on, stack_parts, reusable_idea, could_unlock]
---
## Verdict history
- 2026-12-26 · Runner check passed and the source is live: the GitHub runner opened 11 of 11 entry pages (HTTP 200, one "Earlier updates" heading each) and the nightly saved its first 10 entries, each with only its own text (world-graph data/claude-changelog-page-proof-status.md; BB-2026-12-22-claude-changelog-reader)
- 2026-12-19 · Shelf (official feed carries no entry text) · Tested: ten entries three ways from the cloud workspace; page cut at "Earlier updates" clean on 10 of 10 (median 103 body words), mirror summary median 21 words; GitHub runner reach not tested (product-news-claude-changelog report)
- 2026-12-19 · Shelf · Discovery, unattended (claude-changelog)
