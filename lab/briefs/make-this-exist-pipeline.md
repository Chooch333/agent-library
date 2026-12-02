---
title: "Turning a Shared Post into a Build - the make-this-exist pipeline"
type: discovery-brief
mode: unattended
discovered: 2026-12-02
tools: [make-this-exist-pipeline]
brief_url: ""
draft: false
---
# Turning a Shared Post into a Build - the make-this-exist pipeline

Discovery Brief · 2026-12-02 · revised unattended by the first look (first written 2026-12-01; no chat, no questions)

From a shared X post by Viv, text only (61 words). It describes a technique, not a product, and names "@bot" (Grok Bot's X tag) as one route. This revision judges the technique as a design pattern to hold against the harness's own share-to-build loop: step by step, what it does that the stack already does, what the stack lacks, what is worth copying and what to skip. Tags: Published = checked at the source on 2026-12-01 or 2026-12-02. Assumed = our judgment. Inferred = Claude's own answer to a question it would normally ask Charles. Nothing here is tested.

**Verdict · Shelf.** Come back when: two pieces exist: (1) a first look whose post asks for a build can put one small Build Brief on the queue, and (2) block 4, the stop inbox with a phone alert, can ask one question mid-build. Then a test run on one post. The other three of its five steps already run in the stack.

## What it is

A technique in five steps, as the post lists them (Published):

1. Copy a post you like to a "Chief of Staff" agent (one lead agent that takes requests).
2. The Chief of Staff hands the work to a swarm of agents (several agents working at once) and starts building.
3. You get updates on your phone and give feedback.
4. The thing exists.
5. Review, loop.

The post adds that you can copy it to "@bot" to get your own version. Tagging @bot on X hands a post to a Grok Bot, which works on a cloud computer, reports in its own phone app, and picks the AI model itself; it comes with paid X or Cursor plans. (Published, Grok Bot docs, read 2026-12-01)

## Verdict by tool

| Tool | Verdict | Come back when |
|---|---|---|
| The make-this-exist pipeline (technique) | Shelf | a first look can queue one small Build Brief for a post that asks for a build, and block 4 can ask one question by phone mid-build; then a test run |

## Where it fits

Step by step against the stack (Published for the parts, from the stack briefing generated 2026-12-02 and the harness map; Assumed for the match):

| Their step | What the stack does today | Copy or skip |
|---|---|---|
| 1. Copy a post to one lead agent | `yt-mobile` (phone share sheet) into `yt-relay` and `shared-posts`; `post-reader` reads it; since tech-discovery 0.8.0 (2026-12-02) the note on a post directs the first look the way a first chat message would | Have it. The note on a post is already the request. |
| 2. Lead agent starts a swarm building | The first look (`rd-lab`) ends at a brief and a Shelf or Never verdict. Build Briefs reach the queue (`shelf`) only from Design Assist (`da-chats`), `night-builds`, the speed run, `stack-advisor`, `stack-repairer` and the workflow skill. `night-builds` and `overnight-runner` build briefs tagged Overnight; `checker` checks inside a build. | Copy, narrowed: let a first look write one small Build Brief when the post asks for a build, and queue it under the same rules the Stack Advisor's briefs follow. This is the largest gap. |
| 3. Updates and feedback by phone | `gmail-out` emails after the fact; `project-manager` answers when asked in a chat. Nothing asks a question mid-build and waits for a phone answer: s03 says "the alert is missing", and block 4's first Build Brief (Build 43) was abandoned. | Copy: block 4. |
| 4. The thing exists | `night-builds` with `checker`; `inspector` weekly | Have it. Keep the checker: their list has no check step. |
| 5. Review, loop | the night seat, `inspector`, lessons (s11) | Have it. |

- Harness steps: s01 You ask, s03 You react, s04 Plan pieces, s10 Iterate alone, s11 Deliver. Blocks: b04 Stop inbox with phone alert (the gap), b06 Planner, builder, checker (already the stack's swarm). (Assumed)
- It would replace nothing; it adds one path (post, then a queued brief, then a night build) beside the path that exists (post, then a brief and a verdict, then a build only after a chat writes a Build Brief). (Assumed)

## What we could use it for

- **Now (Assumed):** a yardstick. Three of its five steps run today. The lessons, in order of worth:
  1. **The request is the spec.** Their loop needs no second meeting to turn "I like this" into a build. Ours needs a chat to write a Build Brief after the first look. Copy: a first look that can end in a queued Build Brief.
  2. **Ask mid-build, from the phone.** Their human reacts while the work runs. Ours reacts the next morning. Copy: block 4, the one missing harness block in the loop.
  3. **Show proof where the person is.** Outside builds of the same loop post a screenshot and a live link back to the chat as the finish line (see "What others are building with it"). Copy: a night build that came from a post reports back with its proof, not only a status line.
- **Skip:** building with no judgment first ("YOLO"): the first look's verdict and the usual money and approval gates stay in front of any build. A bigger swarm: b06 (planner, builder, checker) already covers the work; more agents is not the gap. A route that picks the model for you (Grok Bot). (Assumed)
- **Later (Tech Scout, Inferred):** afterward you could share a post from your phone with a note asking for a small build, get one question on the phone while it runs, and open a working version the next morning, built from the first look's own Build Brief (`yt-mobile`, `shared-posts`, `post-reader`, `rd-lab`, `shelf`, `night-builds`, `checker`, `gmail-out`, s01, s03, s10, b04). Two steps on, the same lane would let a shelf row whose when is met (a price yes, a block finished) queue its own small build without a chat. Two rows filed 2026-12-01 carry halves of b04's alert: `rex` (an iPhone view that shows which coding session is blocked) and `claude-artifact-desktop-apps` (a desktop app that can notify). Left out: a crew-of-agents app (`infinitary`) as the build step, since `night-builds` already does it.
- **Cannot:** run the Grok Bot route with Claude: it chooses its own model. (Published)

**Use-case answers, Inferred** (unattended mode asks no one): (1) What it is judged for: as a design pattern for the harness's own share-to-build loop, not as a tool to adopt. (2) Which parts it is held against: s01 to s11 and the parts named above. (3) Worth a test run: yes, once a first look can queue a brief; a test before that only re-proves steps the stack already has.

## What we checked

The saved post text and the post page (read 2026-12-01); Grok Bot's FAQ and "Tag @bot on X" pages (read 2026-12-01); the harness map and today's stack briefing; Project State for block 4's status (Build 43, the stop alert, abandoned) and for which parts write Build Briefs; two outside reports (below), read today. Built-in web search twice across both days. Tech Scout seated in the Tech Scout role for `could_unlock` and the Later line, judged for this use.

Ground facts: a five-line description, not a product; it shows nothing working. Grok Bot is SpaceX Super Intelligence's agent app (docs updated 2026-11-19). (Published)

## What else does this job

- The stack's own pipeline, mapped above. (Published for the parts)
- Agent-team apps where one lead agent runs a crew with approvals and review roles, such as Paperclip AI (below) or Infinitary (its own brief, `infinitary`). (Published there)
- Agent chat platforms where an agent takes one message in a channel, builds and posts back, such as Buzz (below). (Published by a user)
- Grok Bot via @bot, the route the post names. (Published)

## What others are building with it

1. **Vivek Shetye, dev.to, 2026-07-07:** set up an agent "company" in Paperclip AI (lead, architect, engineer, tester, security reviewer). The lead made a plan and asked for approval before any work started; testing and security review ran after each piece; a second round was a new task with acceptance criteria. Built a working CRM dashboard; says it will not build a production app from one prompt. Shown working: yes, with a video walkthrough. https://dev.to/vivek_shetye/i-built-an-ai-company-that-shipped-an-app-from-scratch-using-paperclip-ai-3a5k (Published)
2. **Vinny, Wasp blog, 2026-07-30:** typed one message in a Buzz chat channel; an agent running on a Claude Code subscription built a small CRM, deployed it and posted screenshots and a live link back to the channel; further changes were more messages in the same channel. His lesson: a deploy can report success too early, so the finish line is the live page plus a screenshot. Shown working: yes, live link and code. The writer works on the framework used, so partly a maker's account. https://raw.githubusercontent.com/wasp-lang/wasp/release/web/blog/2026-07-30-buzz-wasp-one-message-app.mdx (Published)

No outside report found of anyone running the post's exact share-a-post-to-a-swarm loop. (Published that none was found)

## Requirements check

It serves no listed speed run directly; not this tool's job. It is a shape for how any speed run's work could start from a shared post. Shelf with a when. (Assumed)

## Risks and cover

- A build that skips judgment can spend effort, or money, on something nobody weighed. Cover: the new lane starts only from a first look, queues only small briefs, and keeps the money and approval gates every Build Brief has. (Assumed)
- A queue filled by every shared post. Cover: only a post whose note asks for a build, at most one brief a night, the same nightly brake the first look already has. (Assumed)
- A phone ask nobody answers stalls a night build. Cover: the build parks the question and moves to the next brief, as s03 intends. (Assumed)
- The Grok Bot route spends a separate usage pool on a model chosen for you. Cover: not adopted. (Published)

## If adopted

What gets built (two Total Harness builds; Assumed):
1. **A build lane in the first look:** when a post's note asks for a build and the verdict allows it, the first look also writes one small Build Brief and queues it the way the Stack Advisor's briefs are queued; the brief carries the post, the brief path and a proof of done.
2. **Block 4:** a stop inbox that sends one question to the phone mid-build and takes the answer back into the build.
3. **Proof back:** a night build that came from a post reports with a screenshot or live link.

Dollars: none expected beyond today's subscriptions (Assumed; any phone-alert service would be priced in its own brief). His hours: approving the two Build Briefs, about 30 minutes. Proof of done: one post shared from the phone with a note asking for a small build reaches a working result the next morning, with one phone question answered mid-build and the proof posted back.

## Test run, if we do one

- The one test problem: one shared post taken from share to a working small build overnight.
- Input: one post whose first look ended in Shelf with trigger "test run".
- Variants worth comparing: today's route (first look, a Build Brief written in a chat, then a night build) against the new lane (first look queues the brief itself), with and without one phone check-in mid-build.
- Questions only a test can settle: how many days and stops the new lane saves; whether skipping the chat-written brief costs wasted builds; whether one phone question is enough.
- Run place: the chat workspace (a cloud Claude Code session; nothing to install).

## Sources

- The shared X post's text, saved by the Post Reader, and the post page, read 2026-12-01
- docs.x.ai/grok-bot/faq and docs.x.ai/grok-bot/tag-on-x, read 2026-12-01
- Chooch333/cbrain concepts/harness-map.md and docs/advisor/stack-briefing.md (generated 2026-12-02), read 2026-12-02
- dev.to/vivek_shetye/i-built-an-ai-company-that-shipped-an-app-from-scratch-using-paperclip-ai-3a5k, read 2026-12-02
- raw.githubusercontent.com/wasp-lang/wasp/release/web/blog/2026-07-30-buzz-wasp-one-message-app.mdx, read 2026-12-02
