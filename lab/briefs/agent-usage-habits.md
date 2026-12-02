---
title: "Making the Weekly Usage Last - Eight Agent Usage Habits"
type: discovery-brief
mode: unattended
discovered: 2026-12-02
tools: [agent-usage-habits]
brief_url: ""
draft: false
---
# Making the Weekly Usage Last - Eight Agent Usage Habits

Discovery Brief · 2026-12-02 · written unattended by the first look (no chat, no questions); first written 2026-12-01, redone 2026-12-02 for two uses

From a shared X post (text and one image; the image was not read) that promotes an 8-page guide of eight habits for making an AI agent plan's weekly usage pool last longer, written for Grok Bot. The guide itself was not linked and was not read; this brief works from the eight habits as the post lists them, the Grok Bot maker's own help pages, a Cursor support answer, one user's guide, and Anthropic's own Claude Code cost page. Tags: Published = checked at the source. Assumed = our judgment. Inferred = Claude's own answer to a question it would normally ask Charles. Nothing here is tested.

**Judged for two uses.** (1) The parts of the stack that run on Claude today: which habits they already follow, by map id, and which they could take up now. (2) A setup checklist kept on the shelf for any always-on bot built on another provider's model that might join the stack later, with what changes when the product, not the user, picks the model.

**Verdict · Shelf.** Come back when: **test run**, one measured week of the Claude-run night parts with the habits they do not follow yet; and the checklist is read again the day a bot on another provider's model joins the stack. Nothing in the technique stops Claude from using it; most of it is already Anthropic's own advice.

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

**Why these work, in one line.** Agent plans meter the text a model reads and writes (in "tokens", a word or part of a word), and every reply re-reads everything the agent is carrying. Grok Bot's weekly percentage is the cost of its model calls, priced by tokens read, written and re-read from cache, not a count of steps or messages; support says big one-run jumps usually come from routines that carry a long conversation history. (Published, Cursor support answer) Claude Code draws from a five-hour window and a weekly window shared with chat, and Anthropic names the same drain: a scheduled task that fires while idle carries its whole conversation each time. (Published, Claude Code cost page)

## Verdict by tool

| Tool | Verdict | Come back when |
|---|---|---|
| The eight habits | Shelf | test run: one measured week of the Claude-run night parts with the habits not yet followed; read again as a setup checklist when a bot on another provider's model joins the stack |

## Where it fits

- Harness steps: s10 Iterate alone (runs that keep going unattended are the ones that burn the pool) and s04 Plan pieces (fresh agents per piece instead of one long thread). (Assumed)
- Blocks: b03 Wake-up set (habit 1); b16 One skill per tool pack (habit 3); b06 Planner, builder, checker (habit 6, a lighter model for routine steps with a checker after). (Assumed)
- Stack parts that think on the Claude plan: `overnight-runner`, `night-builds`, `checker`, `post-reader`, `video-reader`, `collector`, `stack-advisor`, `stack-repairer`, `expert-ce`, `inspector`, `repairer`, `auditor`, `chats`. Cheap timed checks that do not use Claude: `stack-inspector` (every 15 minutes), `yt-relay` (every 30 minutes); `email-watcher` runs on a 15-minute timer and uses the Anthropic API. (Published, stack briefing)
- It would replace: nothing; it changes how existing runs are set up. (Assumed)

## What we could use it for

### Now: the Claude-run parts, habit by habit

| Habit | Already followed | Not yet, and what would change |
|---|---|---|
| 1 Wake only on change | `stack-inspector` watches every 15 minutes without Claude and hands work to `stack-repairer`; `yt-relay` collects without a model; the hourly wake dispatcher was retired on 2026-11-25 after 24 empty starts a day (Published, stack briefing and night-run changelog) | `collector`, `post-reader`, `video-reader` and `stack-repairer` start every day on a clock. Each one's first step should be the cheapest read of whether anything waits (waiting articles, posts, videos, a red dot), and stop there when nothing does. Whether they already stop that early was not checked. (Assumed) |
| 2 Shared cache | the stack briefing is built once and read by every run; a post's text and links are saved once in the world graph and read by the first look; the lab shelf is one set of files (Published) | Tech Scout reads every shelf row on every seat (Published, its brief); a one-file shelf index, rebuilt when a row changes, would be the shared copy. (Assumed) |
| 3 Skills per agent | agent-library skills and experts load per job, each skill naming its own `requires:` (Published) | Keep always-loaded start-up files short, as Anthropic advises, so each run carries only what its job needs. (Published for the advice; Assumed for the gain) |
| 4 Fresh copy | `overnight-runner` builds each brief in one fresh helper and each revision in another fresh helper (Published, night-run steps 4 and 5a) | The night session itself does the builds' bookkeeping, the seats, the fold, the wake lines, the first look and the re-check of up to 15 cards in one session that grows all night. Step 7's card re-check, which reads up to 15 sources, could go to one helper that returns only the verdicts. (Published for the steps; Assumed for the gain) |
| 5 Built-in search | the first look reads pages as text and uses built-in search, never a browser (Published) | Nothing to change. |
| 6 Lighter model | none: no step in the night run names a model, so every helper runs on the default (Published that none is named) | Name a lighter model for routine steps that have a check after them: the card re-check, wake-line bookkeeping, marker writes, the Post Reader's pre-reads. Anthropic advises a smaller model for simple subagent work. (Published for the advice; Assumed for the steps) |
| 7 Text, not screenshots | `post-reader`, `collector` and the first look read pages as text (Published) | Nothing to change; s07 screen checks need pictures by nature. |
| 8 One message, several asks | each helper gets the whole job in one prompt (Published, night-run step 4) | Nothing to change: expert seats are kept separate on purpose, so their judgments do not lean on each other. (Assumed) |

So habits 2, 3, 5, 7 and 8 are already followed, and 1 is followed by the timed checks; the gains left are in 1 for the daily Claude routines, 4 for the night session itself, and 6 everywhere. (Assumed)

### Later: a bot on another provider's model

What the eight habits look like when the agent is an always-on bot on another maker's plan, using as the example Grok Bot, the product the post is written for (Published, its own pages, read 2026-12-02):
- **Habit 6 changes shape.** There is no model picker: the product picks a model per task and does not show which. The lighter-model route is handing routine code work to Cursor's cloud agents, which bill to the Cursor plan, not the bot's weekly pool.
- **Habit 1 is built in.** Routines run on a schedule or on an event (a message, a repository change, a webhook); event-driven routines were widened on 2026-12-01. The maker warns that an hourly schedule or a busy trigger can use a week of usage in a day.
- **Habit 2 is built in, with a catch.** All of one person's bots share one cloud computer, its files and its logins, so a shared research file is free; the maker says separate bots are not a security boundary.
- **Habit 3 is built in.** Skills are one library shared by the bots, loaded by name.
- **Habit 5 is the product's own X search**, and a post can be handed to a bot by tagging it on X.
- **Money.** Past the weekly pool, usage spills into paid on-demand credit when that is on; a spending limit of $0 stops the spill.

What the stack would hand such a bot (Assumed): the agent-library skills as plain files for its skill library; Project State as the shared memory a fresh bot reads first; the stack's own doors (`github-mcp`, `project-state-mcp`, `cbrain-mcp`) as its connectors, each with its own key. Habits 1, 2, 3, 4, 7 and 8 carry over to any provider; 5 and 6 depend on the product.

**Tech Scout (both Inferred).** (1) With a usage reading per run, the night run's brake and its one-first-look-a-night cap, both set today without a meter, could be set from measured headroom, so more night builds and first looks fit in a week (`overnight-runner`, `night-builds`, `post-reader`, `rd-lab`, s10). What would have to change: one measured week, and each run noting its own usage. (2) The watch-and-sort jobs that today wake a Claude run on a clock (reading new shared posts and their links, checking for waiting work) could move to an always-on bot on another provider's plan that reaches the same files and doors (`shared-posts`, `post-reader`, `github-mcp`, `project-state-mcp`; s10, b03), so its weekly pool pays for the watching and Claude's goes to builds and reviews. What would have to change: such a bot set up with the skills it needs, its own keys to the doors, a $0 overflow cap, and Charles's yes to its plan price. Left out: habit 1 as the event source for the night run's event-only wake lines, which still wait for an event runner; and habit 5, since the stack has no click-through-a-browser search loop to replace.

- **Cannot:** choose the model inside Grok Bot (it chooses for you), so habit 6 there is out of the user's hands except through Cursor's cloud agents. (Published) On a Claude plan, model choice is in our hands. (Published)

**Use-case answers, Inferred** (unattended mode asks no one): (1) Who would use it: the night session and every scheduled Claude Code run now; any bot on another provider's model later. (2) Which job: keep a weekly pool from running dry before the week ends. (3) Worth a test run: yes, because the gain is unmeasured and cheap to measure on Claude; for another provider, only once such a bot exists.

## What we checked

The saved post text (the image was not read; the 8-page guide is not linked anywhere in the post and was not found); the post page itself; Grok Bot's frequently-asked-questions page and its skills-and-routines page; a Cursor support answer on how the bot's weekly pool is counted; one user's long guide to Grok Bot; one Cursor forum thread from a user; Anthropic's Claude Code cost page; the night run's own skill, for which habits the stack follows. Built-in web search four times. Tech Scout was seated (Expert Desk mode B, full) for `could_unlock` and "What we could use it for: later"; re-judged 2026-12-02 for both uses.

The post is an anonymous account's promotion of a guide; the guide's authorship ("engineers just dropped") is not shown anywhere checked. Grok Bot left beta with version 1.0 in November 2026. (Published)

## What else does this job

- **Anthropic's own advice for Claude Code** covers most of the eight: clear between tasks instead of carrying history (4), move instructions out of always-loaded files into skills that load on demand (3), pick a smaller model for simple subagent work (6), hand verbose work to subagents so only a summary returns, use hooks that trim tool output before Claude reads it (7, in spirit), and give specific prompts. (Published) It also names the hidden drains: scheduled tasks that fire while idle carry the whole conversation each time, the first message after a break past the cache lifetime re-reads everything, and every subagent sends its own requests. (Published)
- **Claude Code's usage breakdown** shows what share of recent usage goes to each skill, subagent, connector and scheduled loop, with suggested fixes. (Published) That is the measuring tool a test run would use, where the run can open it.
- **Grok Bot's own advice** for a pool running out: pause routines you do not need, widen schedules and narrow triggers before raising a plan or on-demand limit. (Published)
- What Claude does today without it: the habits the stack already follows, in the table above. (Published for the parts; Assumed for each match)

## What others are building with it

- **A Cursor forum user, 2026-09-10** (forum.cursor.com): reports a Grok Bot weekly pool at 65%, 84% and 99% used on days one to three, about 284 million tokens over two days, mostly re-reads of cached context; support's answer was that the bot's own work draws its weekly pool while work it hands to Cursor cloud agents draws Cursor's separate allowance, and the user is considering building the workflow on that split. Not shown working. (Published)
- **Smaug, an open-source X bookmarks archiver** (github.com, MIT, 2026): runs its routine filing work on Haiku subagents instead of Sonnet and reports the same speed at about half the cost ($0.53 against $1.00 for 20 bookmarks), shown with its own token table. That is habit 6 joined to a Claude Code batch job, shown working by its maker. (Published)
- **Flavio Copes's Grok Bot guide, 2026-08-22, updated since** (flaviocopes.com): passes on a builder's pattern for groups of bots, a small checker bot that looks in on the others, nudges a stalled one once and contacts the person only when someone must step in, plus event triggers and connectors in place of polling to save usage. That is habits 1 and 2 joined to a multi-bot team. Described, not shown working. (Published)

## Requirements check

It serves no listed speed run (arch renders, family arcade, game dev) as a tool; not this tool's job. It serves every speed run indirectly, by leaving more of the weekly pool for them. That is a Shelf with a when, never Never. (Assumed)

## Risks and cover

- A fresh copy forgets: habit 4 loses what the long thread knew. Cover: the stack already carries memory in Project State and files, so a fresh run reads what it needs. (Assumed)
- A lighter model can do routine work worse. Cover: move only steps with a check after them. (Assumed)
- The post's "3x longer" and "whole week" are a promoter's claims with no before-and-after shown. Cover: measure before believing. (Published that nothing is shown)
- Another provider's bot: its model is chosen for you and not shown, its bots share one computer and its logins, and usage past the pool can bill on-demand. Cover: give it its own narrow keys, set the overflow cap to $0, and treat any plan as Charles's yes. (Published for the product facts)

## If adopted

Now, on Claude: a short checklist in the night run's skill and each daily Claude routine (stop at once when nothing waits; card re-check in one helper; a lighter model named for the listed routine steps), plus a weekly look at the usage breakdown. Dollars: none; it spends less of the plan. His hours: none. Proof of done: the weekly pool lasts the week with the same runs.
Later, another provider: the same checklist used to set up the bot (skills, shared files, routines on events), with the overflow cap at $0. Dollars: that plan's price, Charles's yes. His hours: the sign-in and keys, under an hour. Proof of done: one watch job runs a week on that bot's pool without touching the Claude pool.

## Test run, if we do one

The one test problem: the same week of night runs, before and after the habits not yet followed (4 for the night session, 6 on routine steps, 1 for the daily routines). Input: the night run's list of steps. Variants worth comparing: top model throughout against a lighter model on routine steps; one long night session against the card re-check in a helper. Questions only a test can settle: how much of the weekly pool each habit saves; whether a lighter model's routine output passes the check after it as often. Run place: the chat workspace (a Claude Code session can read its own usage breakdown; nothing to install). The other-provider half has no test until such a bot exists; it would then need a plan, which is a money stop.

## Sources

- The shared X post's text, saved by the Post Reader, and the post page, read 2026-12-01
- docs.x.ai/grok-bot/faq (also served at cursor.com/help/grok-bot/faqs and /plans), read 2026-12-01 and 2026-12-02
- docs.x.ai/grok-bot/skills-routines-and-automations, read 2026-12-02
- forum.cursor.com thread "Can Cursor clarify exactly which Grok Bot usage counts against the weekly pool", support answer 2026-09-10, read 2026-12-02
- forum.cursor.com thread "Grok Bot Ultra users: how do you make the weekly allowance last?", 2026-09-10, read 2026-12-01
- flaviocopes.com "A deep dive into Grok Bot", read 2026-12-02
- code.claude.com/docs/en/costs ("Manage costs effectively"), read 2026-12-01
- github.com Smaug README (X bookmarks archiver), read 2026-12-01
- agent-library skills/night-run/SKILL.md, read 2026-12-02
