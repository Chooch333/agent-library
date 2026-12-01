---
title: "Saved Posts to Drafted Write-ups - X Bookmarks Pull"
type: discovery-brief
mode: unattended
discovered: 2026-12-01
tools: [x-bookmarks-pull]
brief_url: ""
draft: false
---
# Saved Posts to Drafted Write-ups - X Bookmarks Pull

Discovery Brief · 2026-12-01 · written unattended by the first look (no chat, no questions)

From a shared X post: a reply in a thread about "boring but useful" automations, where Federico Ulfo says he runs a script that reads his X bookmarks, turns them into news items on aisocratic.org, and emails him a draft each time one is ready. The script itself is not public. This brief covers the technique and the one real piece it rests on, the X API's bookmarks reader. Tags: Published = checked at the source today. Assumed = our judgment. Inferred = Claude's own answer to a question it would normally ask Charles. Nothing here is tested.

**Verdict · Shelf.** Come back when: **the share step becomes the bottleneck** (saving on X is easier than sharing to the relay), and **Charles says yes to the X API figure** (about a dollar a month at a few hundred bookmarks; credits are bought up front). It duplicates what the stack already does by another door; nothing in the technique stops Claude from using it.

## What it is

A technique: bookmarking a post on X is the "save" gesture; a script reads the bookmark list on a timer, an AI drafts a write-up for each new one, and the draft arrives by email for a person to approve. (Published, the post; the drafting and review steps are described by the site's editorial policy: AI may assist with drafting, publication stays an editor's decision, and claims are checked against their sources)

The site, aisocratic.org, is an AI engineering community site run by the poster, with a "High Signal AI News" page of short items, several bylined to him. (Published) Its GitHub organization has six public tools (a Claude Code session watcher, an agent kanban board and others), but not the bookmarks script. (Published)

**The real piece: X API bookmarks.** X's developer API has an endpoint that lists the signed-in user's bookmarks, and folders of them. (Published) It needs an approved developer account, an app, and a user sign-in token. (Published) Price: pay per use with credits bought up front; reading your own bookmarks counts as an "Owned Read" at $0.001 per post, so 1,000 bookmarks cost $1; reads of the same post within a day are charged once; spending caps can be set. (Published)

## Verdict by tool

| Tool | Verdict | Come back when |
|---|---|---|
| X bookmarks pull (X API Owned Reads, feeding the existing post pipeline) | Shelf | the share step becomes the bottleneck, and Charles's yes to about $1 a month of X API credits |

## Where it fits

- Harness steps: s01 You ask (one tap on X becomes the ask). (Assumed)
- Blocks: b05 Secrets vault and capped card (the API token and the prepaid credits need a home and a cap). (Assumed)
- Stack parts: it would stand beside `yt-mobile` (the phone share sheet that sends a post today) and feed `yt-relay` and `shared-posts`, after which `post-reader`, `collector` and `rd-lab` carry on as now; the emailed draft matches what `gmail-out` already does for other reports. (Published from the stack briefing for the parts; Assumed for the fit)
- It would replace: the share-sheet step for X posts only. Instagram and YouTube shares would stay on the share sheet. (Assumed)

## What we could use it for

- **Now:** nothing urgent; the share sheet already brings X posts in with a typed steer, which a bookmark cannot carry. (Assumed)
- **Later:** (Tech Scout, both Inferred) (1) Bookmark folders as fixed piles: once shared posts are sorted into piles, one folder per pile carries the sort, so a one-tap save on X lands in the right pile with nothing typed (`yt-relay`, `shared-posts`, `post-reader`, s01). (2) A one-time backlog read: posts saved on X before the share sheet existed could go through the first look in one batch and feed the lab shelf (`rd-lab`), if the bookmark list returns older saves (a test question below). Left out: the emailed draft for approval, which `gmail-out` already does for other reports.
- **Cannot:** carry a note with the save. A bookmark is a bare save, so the steer that comes with a share today would be lost, unless bookmark folders stand in for a few fixed steers. (Published that folders exist; Assumed for the use)

**Use-case answers, Inferred** (unattended mode asks no one): (1) Who would use it: a scheduled run reading Charles's own bookmarks, not Charles by hand. (2) Which job: catch posts he saves on X but never shares to the relay. (3) Worth paying for now: no; the share sheet works and adds the steer.

## What we checked

The saved post and the post page (the reply and the question it answers); aisocratic.org's home, news and editorial-policy pages; its GitHub organization; X's bookmarks API page and pricing page; one write-up by a user and one open-source project found by built-in web search. The stored copy of the post could not read the site at capture time; it read fine today. Tech Scout was seated after the first look (Expert Desk mode B, full) and wrote `could_unlock` and "What we could use it for: later".

## What else does this job

- **The stack's own post pipeline:** the phone share sheet sends X and Instagram posts to the relay, the Post Reader saves each with a first read, and the night's first look writes briefs like this one. That is the same loop with a typed steer and no X API cost. (Published, stack briefing)
- **Smaug** (open source, MIT): archives X bookmarks to markdown files on a timer and has Claude Code file each one into a knowledge folder. (Published) It reads bookmarks with the account's browser sign-in cookies instead of the API. (Published) See Risks.
- **x-to-second-brain** (open source): a Claude Code workflow that sorts saved posts into do, save or skip, and asks the person only about "do". (Published)

## What others are building with it

- **Fisher521, HackerNoon, 2026-06-24:** joined X bookmarks to a Claude Code workflow ruled by one instruction file: each saved post is classed do, save or skip; save and skip are filed automatically; only "do" items come back to the person. Shares the workflow as open source; describes the design, no run shown. (Published)
- **Smaug** (github.com, 2026): bookmarks fetched on a 30-minute timer, then Claude Code files GitHub repos and articles into separate knowledge folders, using Haiku subagents for the routine filing; shows sample output and a token-cost table. Shown working by its maker. (Published)
- **Federico Ulfo, X, 2026-11-27** (this post): bookmarks to drafted news items on a public site with an emailed draft for approval. Described, not shown. (Published)

## Requirements check

It serves no listed speed run (arch renders, family arcade, game dev): not this tool's job. It feeds the intake side of the stack, not a speed run. Shelf with a when, never Never. (Assumed)

## Risks and cover

- Sign-in cookies: Smaug's route copies the browser's X sign-in cookies into a config file, which hands a full account sign-in to a script. Cover: only the official API route with its own user token is considered; Claude never holds Charles's sign-ins. (Published for Smaug's route)
- Prepaid credits with auto-recharge: the X API takes a saved card and can top itself up. Cover: Charles's yes to the figure, auto-recharge off and a spending cap set. (Published for the controls)
- Lost steer: a bookmark carries no note. Cover: keep the share sheet for posts that need a steer. (Assumed)
- Duplicates: a post both shared and bookmarked would arrive twice. Cover: the relay keys posts by their id already, so a second copy can be skipped. (Assumed)

## If adopted

What gets built: one scheduled step in the relay that reads new bookmarks through the X API and writes each as a post entry with an empty steer, then the existing pipeline runs. Dollars: about $1 a month at a few hundred bookmarks, in prepaid credits. His hours: about twenty minutes for the developer account, app and token (his clicks). Proof of done: a post bookmarked on X shows up as a shared post the next day.

## Test run, if we do one

The one test problem: ten posts bookmarked on X arrive in the relay as post entries without being shared. Input: ten bookmarks. Variants worth comparing: bookmarks alone against bookmarks sorted into two or three folders that stand for fixed steers. Questions only a test can settle: does the bookmark list return every saved post, including older ones; what the credits come to in a real month. Run place: the chat workspace for a one-off read with a token (Charles's clicks first); lab-run is not needed.

## Sources

- The shared X post and the question it answers, read 2026-12-01
- aisocratic.org (home), aisocratic.org/news, aisocratic.org/editorial-policy, github.com/aisocratic, read 2026-12-01
- docs.x.com bookmarks endpoint page and X API pay-per-usage pricing page, read 2026-12-01
- hackernoon.com "I Built a Claude Workflow to Triage My X Bookmarks", 2026-06-24, read 2026-12-01
- github.com Smaug README, read 2026-12-01
