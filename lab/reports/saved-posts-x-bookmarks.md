---
title: "Saved Posts to Drafted Write-ups - X Bookmarks Pull"
type: rd-report
brief: x-bookmarks-pull
reviewed: 2026-12-08
test_date: 2026-12-08
test_completed: 2026-12-08
status: draft
tools: [x-bookmarks-pull]
report_url: ""
clips: []
clips_home: "No test outputs"
draft: true
---
# Saved Posts to Drafted Write-ups

## X Bookmarks Pull · X API v2 bookmarks endpoint, pay-per-use

**Test problem:** Check whether reading Charles's own X bookmarks through X's developer API is still a cheap, workable second door into the shared-post pipeline, at today's price.

**Test date:** 2026-12-08

**Test completion date:** 2026-12-08

**Rev history:**

0. 2026-12-08 · First report, unattended catch-up

**Report status:** Draft

Evidence key: Tested (we ran it and measured it), Published (from the maker's own documentation), Assumed (our judgment, not yet checked).

## 01 Tech description

The X bookmarks pull is a technique: bookmarking a post on X is the "save" gesture, a script reads the bookmark list on a timer, an AI drafts a write-up for each new one, and the draft arrives by email for a person to approve (Published, via the brief). The one real piece under it is X's developer API (the paid interface programs use to read X), whose bookmarks endpoint lists the signed-in user's bookmarks and bookmark folders (Published, via the brief). The poster's own script is not public (Published, via the brief).

### How it runs

- **Where:** a scheduled step in the relay that already receives shared posts (Assumed).
- **Subscription cost:** none. X's API is pay-per-use with credits bought up front: "No contracts, subscriptions, or minimum spend" (Published, X pricing page, read 2026-12-08).
- **Cost to run:** reading your own bookmarks is an "Owned Read" at \$0.001 per post, \$1 per 1,000; a post read again within the same UTC day is not charged twice (Published, read 2026-12-08).
- **How Claude controls it:** an HTTP call with a user sign-in token, no screen (Published for the endpoint; Assumed for the fit).
- **Needs:** an approved X developer account, an app, a user sign-in token, prepaid credits with a spending cap, and auto-recharge left off (Published for each control, read 2026-12-08).

## 02 Findings

Nothing material changed since the brief. The price is the same: \$0.001 per bookmarked post read, no minimum, a spending cap per billing cycle, and auto-recharge that only runs with a saved card and can be cancelled (Published, read today). At a few hundred bookmarks a month that is still about \$1 a month. The route still duplicates the phone share sheet, which already brings X posts in with a typed note that a bookmark cannot carry. No hands-on test fits: every step needs an X developer account, a sign-in token and prepaid credits. Verdict stays **Shelf**, gated on the price yes and on the share step becoming the bottleneck.

**\$0.001** per bookmarked post read, \$1 per 1,000 (Published, 2026-12-08)

**\$0** monthly minimum (Published, 2026-12-08)

**24 h** window in which a re-read post is charged once (Published, 2026-12-08)

### Inputs the workflow must supply

- An X developer account, app and user token (Charles's clicks).
- A spending cap and auto-recharge set to off.
- Optionally, a few bookmark folders that stand for fixed notes.

### Harness the Total Harness project needs to build

- One scheduled relay step that reads new bookmarks and writes each as a post entry with an empty note, skipping posts already shared (Assumed).
- A home for the token and the capped credits (block 5) (Assumed).

## 03 Experiment parameters

A desk review: today's price and controls were re-checked at X's own developer pricing page and compared with the brief.

**Test input:** X's developer pricing page, read 2026-12-08.

**The test:** re-check the bookmarks read price, minimums, de-duplication window, spending caps and auto-recharge.

**Capabilities tested:** none hands-on.

**Capabilities not tested:** reading real bookmarks, folders and older saves, because it needs an X developer account, a user sign-in token and prepaid credits (money and an account); the real monthly credit total, for the same reason.

**Output:** none.

**Settings:** not applicable.

**Machines and versions:** Claude's cloud workspace, web reading only.

**What we measured:** today's published price and controls.

**Side checks:** a monthly cap of 3 million post reads on pay-per-use plans, far above this use (Published, read 2026-12-08).

**Saved test files:** none.

## 04 Results by test environment

### Desk review (no hands-on test)

X API pay-per-use · read 2026-12-08 · **Verdict: Shelf**

- **Time:** not measured; no run.
- **Cost:** about \$1 a month at a few hundred bookmarks (Published price; Assumed volume).
- **Quality:** not tested.
- **Verdict:** Shelf.
- **Verdict note:** No test fits for free: the API needs an account, a token and prepaid credits. Shelf until the share step becomes the bottleneck and Charles says yes to about \$1 a month; then the brief's ten-bookmark test.

## 05 Use cases

### Now

- Nothing: the share sheet brings X posts in with a note (Assumed).

### Later

- Bookmark folders as fixed piles, so a one-tap save lands already sorted (Published that folders exist; Assumed for the use).
- A one-time read of posts saved before the share sheet existed, if the list returns older saves (Assumed; a test question).

### Cannot

- Carry a typed note with the save (Published that a bookmark has none, via the brief).

## 06 Requirements check

It serves no listed speed run (arch renders, family arcade, game dev): not this tool's job. It feeds the intake side of the stack (Assumed).

## 07 Risks and cover

- **Auto-recharge on a saved card.** Cover: auto-recharge off and a spending cap set (Published for both controls).
- **Account sign-in cookies** (the route some open-source tools take). Cover: only the official API with its own token (Assumed).
- **Lost note.** Cover: keep the share sheet for posts that need one (Assumed).
- **Duplicates.** Cover: skip a post the relay already holds (Assumed).

## 08 If adopted

- **What gets built:** one scheduled relay step reading new bookmarks into post entries (Assumed).
- **Dollars:** about \$1 a month in prepaid credits (Published price; Assumed volume).
- **Charles's hours:** about 20 minutes for the developer account, app and token (Assumed).
- **Proof of done:** a post bookmarked on X shows up as a shared post the next day (Assumed).

## 09 Sources

- Discovery Brief: Saved Posts to Drafted Write-ups - X Bookmarks Pull (`x-bookmarks-pull`), 2026-12-01.
- [X API pricing](https://docs.x.com/x-api/getting-started/pricing), read 2026-12-08.
