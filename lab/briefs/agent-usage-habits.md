---
title: "Making the Weekly Usage Last - Eight Agent Usage Habits"
type: discovery-brief
mode: unattended
discovered: 2026-12-01
tools: [agent-usage-habits]
brief_url: ""
draft: false
---
# Making the Weekly Usage Last - Eight Agent Usage Habits

Discovery Brief · 2026-12-01 · written unattended by the first look (no chat, no questions)

From a shared X post (text and one image; the image was not read) that promotes an 8-page guide of eight habits for making an AI agent plan's weekly usage pool last longer, written for Grok Bot. The guide itself was not linked and was not read; this brief works from the eight habits as the post lists them, the Grok Bot maker's own help pages, and Anthropic's own Claude Code cost page. Tags: Published = checked at the source today. Assumed = our judgment. Inferred = Claude's own answer to a question it would normally ask Charles. Nothing here is tested.

**Verdict · Shelf.** Come back when: **test run**, one measured week of the night's Claude Code runs with the habits the stack does not follow yet. Nothing in the technique stops Claude from using it; most of it is already Anthropic's own advice.

## What it is

A technique, not a product: eight habits that cut how much of a plan's weekly usage pool an always-on agent burns, without changing the plan. (Published, the post's list)

1. **Script watcher.** A ten-line script does the repeated checking; the agent wakes only when something changed.
2. **Shared cache.** One agent researches once and writes a file; the others read the file.
3. **Skills per agent.** Each agent loads only the instructions its job needs.
4. **Fresh copy, not a long thread.** Start a new agent with the same skills instead of dragging the whole history along on every reply.
5. **Built-in search.** One search call instead of many clicks through a browser.
6. **Lighter models for routine work.** Routine code changes do not need the top model.
7. **Text, not screenshots.** A page read as text costs a fraction of a picture of it.
8. **One message, several asks.** The context loads once, not once per ask.

The post claims the weekly pool "now lasts the whole week". (Published as the post's claim; not shown)

**What "usage pool" means here.** Grok Bot, an agent product by SpaceXSI that signs in with a Cursor account, draws on a weekly usage pool shared with Cursor and the Grok apps; usage is measured by agent steps and tokens (the units of text a model reads and writes), not by messages sent. (Published, Grok Bot help pages) Claude plans work the same way: Claude Code usage draws from a five-hour window and a weekly window shared with chat. (Published, Claude Code cost page)

## Verdict by tool

| Tool | Verdict | Come back when |
|---|---|---|
| The eight habits (applied to the night's Claude Code runs) | Shelf | test run: one measured week |

## Where it fits

- Harness steps: s10 Iterate alone (runs that keep going unattended are the ones that burn the pool) and s04 Plan pieces (fresh agents per piece instead of one long thread). (Assumed)
- Blocks: b03 Wake-up set (habit 1, wake only on change); b16 One skill per tool pack (habit 3); b06 Planner, builder, checker (habit 6, a lighter model for the builder or checker). (Assumed)
- Stack parts, the ones that run on the Claude plan: `night-builds`, `overnight-runner`, `post-reader`, `video-reader`, `collector`, `stack-advisor`, `stack-repairer`, `expert-ce`, `inspector`, `chats`. (Published from the stack briefing for the list; Assumed for the fit)
- What the stack already does, per the briefing: `stack-inspector` and `email-watcher` are timed checks on Vercel that hand work on, which is habit 1; the lab shelf, knowledge pages and world graph are files many runs read, which is habit 2; agent-library skills and experts load per job, which is habit 3; the first look reads pages as text with a page reader, which is habit 7. (Published for the parts; Assumed that each matches the habit)
- It would replace: nothing; it changes how existing runs are set up. (Assumed)

## What we could use it for

- **Now:** check the night's runs against the four habits the stack shows no sign of yet: a fresh agent per piece instead of one long session (4), a lighter model for routine steps (6), one batched message instead of several (8), and wake-only-on-change for any run that wakes on a timer just to look (1). (Inferred)
- **Later:** (Tech Scout, both Inferred) (1) With a usage reading per run, the night run's brake (seats and revision builders) and its one-first-look-a-night cap, both set today without a meter, could be set from measured headroom, so more night builds and first looks fit in a week (`overnight-runner`, `night-builds`, `post-reader`, `rd-lab`, s10). What would have to change: one measured week, and each run noting its own usage. (2) Habit 1 joined to the wake lines: a cheap timed check that already runs on Vercel, such as `stack-inspector` or `email-watcher`, could be the watcher that fires the event-only wake lines, which today wait because nothing fires events, so a Claude run starts only when something changed (b03, s10). What would have to change: an event runner and its token, which wait on the first outside event source. Left out: habit 5, since the stack has no click-through-a-browser search loop to replace.
- **Cannot:** pick the model inside Grok Bot (it chooses for you), so habit 6 there is out of the user's hands. (Published) On a Claude plan, model choice is in our hands. (Published)

**Use-case answers, Inferred** (unattended mode asks no one): (1) Who would use it: the night session and every scheduled Claude Code run, not Charles by hand. (2) Which job: keep the weekly Claude pool from running dry before the week ends. (3) Worth a test run: yes, because the gain is unmeasured and cheap to measure.

## What we checked

The saved post text (the image was not read; the 8-page guide is not linked anywhere in the post and was not found); the post page itself; Grok Bot's help pages at docs.x.ai and cursor.com (the same frequently-asked-questions page served at three addresses); one Cursor forum thread from a user; Anthropic's Claude Code cost page. Built-in web search three times. Tech Scout was seated after the first look (Expert Desk mode B, full) and wrote `could_unlock` and "What we could use it for: later".

The post is an anonymous account's promotion of a guide; the guide's authorship ("engineers just dropped") is not shown anywhere checked. (Published that no source is given)

## What else does this job

- **Anthropic's own advice for Claude Code** covers most of the eight: clear between tasks instead of carrying history (4), move instructions out of always-loaded files into skills that load on demand (3), pick a smaller model for simple subagent work (6), hand verbose work to subagents so only a summary returns, use hooks that trim tool output before Claude reads it (7, in spirit), and give specific prompts. (Published) It also names the hidden drains: scheduled tasks that fire while idle carry the whole conversation each time, the first message after a break past the cache lifetime re-reads everything, and every subagent sends its own requests. (Published)
- **Claude Code's usage breakdown** shows what share of recent usage goes to each skill, subagent, connector and scheduled loop, with suggested fixes. (Published) That is the measuring tool a test run would use, where the run can open it.
- What Claude does today without it: the habits the stack already follows, listed under "Where it fits". (Assumed)

## What others are building with it

- **A Cursor forum user, 2026-09-10** (forum.cursor.com): reports a Grok Bot weekly pool at 65%, 84% and 99% used on days one to three, about 284 million tokens over two days, mostly re-reads of cached context; support's answer was that Grok Bot's coordination draws its own pool while work it hands to Cursor agents draws Cursor's separate allowance, and the user is considering building the workflow on that split. Not shown working. (Published)
- **Smaug, an open-source X bookmarks archiver** (github.com, MIT, 2026): runs its routine filing work on Haiku subagents instead of Sonnet and reports the same speed at about half the cost ($0.53 against $1.00 for 20 bookmarks), shown with its own token table. That is habit 6 joined to a Claude Code batch job, shown working by its maker. (Published)

## Requirements check

It serves no listed speed run (arch renders, family arcade, game dev) as a tool; not this tool's job. It serves every speed run indirectly, by leaving more of the weekly pool for them. That is a Shelf with a when, never Never. (Assumed)

## Risks and cover

- A fresh copy forgets: habit 4 loses what the long thread knew. Cover: the stack already carries memory in Project State and files, so a fresh run reads what it needs. (Assumed)
- A lighter model can do routine work worse. Cover: try it only on steps with a checker after them. (Assumed)
- The post's "3x longer" and "whole week" are a promoter's claims with no before-and-after shown. Cover: measure before believing. (Published that nothing is shown)

## If adopted

What gets built: a short checklist in the night run's skill (which runs wake on a timer, which steps take a lighter model, where a run restarts fresh), plus a weekly look at the usage breakdown. Dollars: none; it spends less of the plan. His hours: none. Proof of done: the weekly pool lasts the week with the same runs.

## Test run, if we do one

The one test problem: the same week of night runs, before and after the habits not yet followed (4, 6, 8, and 1 where a run wakes just to look). Input: the night run's list of steps. Variants worth comparing: top model throughout against a lighter model on routine steps; one long session against a fresh agent per piece. Questions only a test can settle: how much of the weekly pool each habit saves; whether a lighter model's routine output passes the checker as often. Run place: the chat workspace (a Claude Code session can read its own usage breakdown; nothing to install).

## Sources

- The shared X post's text, saved by the Post Reader, and the post page, read 2026-12-01
- docs.x.ai/grok-bot/faq (also served at cursor.com/help/grok-bot/faqs and /plans), read 2026-12-01
- forum.cursor.com thread "Grok Bot Ultra users: how do you make the weekly allowance last?", 2026-09-10, read 2026-12-01
- code.claude.com/docs/en/costs ("Manage costs effectively"), read 2026-12-01
- github.com Smaug README (X bookmarks archiver), read 2026-12-01
