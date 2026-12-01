---
title: "Turning a Shared Post into a Build - the make-this-exist pipeline"
type: discovery-brief
mode: unattended
discovered: 2026-12-01
tools: [make-this-exist-pipeline]
brief_url: ""
draft: false
---
# Turning a Shared Post into a Build - the make-this-exist pipeline

Discovery Brief · 2026-12-01 · written unattended by the first look (no chat, no questions)

From a shared X post by Viv, text only (61 words), quoting a post by John Suh. It names no product of its own except "@bot", which Grok Bot's documentation confirms is how an X post is handed to a Grok Bot. This brief treats the post as a technique and checks the one product route it names. Tags: Published = checked at the source today. Assumed = our judgment. Inferred = Claude's own answer to a question it would normally ask Charles. Nothing here is tested.

**Verdict · Shelf.** Come back when: the stop inbox with a phone alert (block 4) is built, so a build started from a shared post can ask for feedback by phone mid-build, and a first look can put a small Build Brief on the Overnight line, as the Stack Advisor already does for its small upgrades. The rest of the pipeline duplicates what the stack already runs.

## What it is

A technique in five steps, as the post lists them (Published):

1. Copy a post you like to a "Chief of Staff" agent (one lead agent that takes requests).
2. The Chief of Staff hands the work to a swarm of agents and starts building.
3. You get updates on your phone and give feedback.
4. The thing exists.
5. Review, loop.

The post adds that you can copy it to "@bot" and get your own version. The quoted post calls such an agent platform "the end game" for software. (Published)

**The one product route named: Grok Bot.** Tagging @bot on X hands that post (and any post it replies to or quotes, with still photos) to your Grok Bot as a task; the work runs on a cloud computer and the results stay in the Grok Bot app, with phone apps for following along. Grok Bot comes with X's Premium, Super and Ultra subscriptions or a paid Cursor plan, draws from a weekly usage pool, and picks the AI model itself: there is no model picker. A post with a video or GIF is not handed over. (Published, Grok Bot docs)

## Verdict by tool

| Tool | Verdict | Come back when |
|---|---|---|
| The make-this-exist pipeline (technique) | Shelf | block 4, the stop inbox with a phone alert, is built and a first look can queue a small Build Brief |

## Where it fits

- Harness: s01 You ask, s03 You react ("once you walk away, a stop sits unseen; the alert is missing"), s10 Iterate alone; block b04 Stop inbox with phone alert. (Published from the harness map; Assumed for the fit)
- Stack parts, step by step (Published for the parts; Assumed for the match):
  1. Copy a post in: `yt-mobile` (phone share sheet) into `yt-relay` and `shared-posts`.
  2. A lead agent reads it: `post-reader`, then the first look in `rd-lab`.
  3. Building: `night-builds` and `overnight-runner` build shelved briefs tagged Overnight; `build-chats` run builds by hand.
  4. Updates on the phone: `project-manager` (the Operator in Duet or any chat) and `gmail-out`; the mid-build phone alert is the missing piece (s03, b04).
  5. Review and loop: the next morning's look, the `inspector` weekly.
- The difference: the stack goes post, then a brief and a verdict, then a build only if tagged. The post's pipeline goes straight from post to build. (Assumed)

## What we could use it for

- **Now:** a yardstick: the stack already has four of the five steps. (Assumed)
- **Later:** (Tech Scout, Inferred) the missing link is not only the phone alert: today a first look ends at a brief and a verdict, and only Design Assist and the Stack Advisor put Build Briefs on the Overnight line. If a first look could also queue one small Build Brief for a post shared as a build request, with the same day's wait the Advisor's own briefs get, the stack would run the post's whole loop overnight. A crew-of-agents app (`infinitary`) is another route for the build step. Two rows filed the same day carry halves of block 4's alert: `rex` (an iPhone view of coding sessions on a PC that shows which one is blocked) and `claude-artifact-desktop-apps` (an installed desktop app that can notify when a stop lands).
- **Cannot:** use Grok Bot with Claude by choice: it picks its own model. (Published)

**Use-case answers, Inferred** (unattended mode asks no one): (1) Who would use it: Charles from his phone, handing in a post. (2) Which job: get from a shared post to a working thing with fewer stops. (3) Worth a test run: not until the phone alert exists; without it, step 3 has no channel.

## What we checked

The saved post text; the post page, which shows the quoted post; Grok Bot's frequently-asked-questions page and its "Tag @bot on X" page. Built-in web search once. Tech Scout was seated on this brief (catch-up, 2026-12-01) for `could_unlock` and the Later line.

Ground facts: the post is a five-line description, not a product, and shows nothing working. Grok Bot is SpaceX Super Intelligence's agent app (docs updated 2026-11-19); price depends on the X or Cursor plan and was not checked as a figure. (Published)

## What else does this job

- The stack's own pipeline, mapped under "Where it fits". (Published for the parts)
- Agent apps where one lead agent runs a crew and reports back as cards, such as Infinitary (its own brief, `infinitary`). (Published there)
- Grok Bot via @bot, the route the post names. (Published)

## What others are building with it

Searched once; no outside report found of someone running this exact post-to-build loop and showing the result. The post itself shows no result. (Published that none was found)

## Requirements check

It serves no listed speed run directly; not this tool's job. It is a shape for how any speed run's work could start. Shelf with a when. (Assumed)

## Risks and cover

- Straight from post to build skips the brief and verdict, so a build can start on something no one has judged. Cover: keep the first look in front of any build, as the stack does. (Assumed)
- The Grok Bot route spends a separate usage pool and sends the work to a model chosen for you. Cover: not adopted; named only as the post's route. (Published)

## If adopted

What gets built: nothing new beyond block 4; the stack's existing pieces carry the other steps. Dollars: none. His hours: none. Proof of done: a post shared from the phone reaches a finished build, with one phone ask in the middle answered and acted on.

## Test run, if we do one

The one test problem: one shared post taken from share to a working small build in a day. Input: one post already filed with a Shelf verdict and trigger "test run". Variants worth comparing: the current route (first look, then a tagged night build) against a straight route with one phone check-in mid-build. Questions only a test can settle: how many stops the straight route saves; whether skipping the verdict costs wasted builds. Run place: the chat workspace (a cloud Claude Code session; nothing to install).

## Sources

- The shared X post's text, saved by the Post Reader, and the post page with the quoted post, read 2026-12-01
- docs.x.ai/grok-bot/faq (served at docs.grok.com), read 2026-12-01
- docs.x.ai/grok-bot/tag-on-x, read 2026-12-01
