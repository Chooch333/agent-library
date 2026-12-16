---
title: "Hand Over a Goal, Not a Prompt - Factory Workstreams"
type: discovery-brief
discovered: 2026-12-08
tools: [factory-workstreams]
brief_url: ""
draft: false
mode: unattended
---

# Hand Over a Goal, Not a Prompt - Factory Workstreams

Discovery Brief · 2026-12-08 · unattended first look (catch-up)

Judged as a way to run long build work: one lead agent that only delegates, many workers, a shared folder and automations, compared with how the harness's own lead-and-worker builds run today. Read in full from the talk's transcript ("Stop Prompting, Start Delegating", Ross Cefalu and Dex Horthy of Factory, AI Engineer channel, a workshop of about 61 minutes, partly a live demo) and Factory's public docs.

Evidence marks: **Published** = from the talk's transcript or Factory's own pages, checked today. **Assumed** = our judgment. **Inferred** = Claude's own answer to a use-case question, given unattended. Nothing here is Tested.

## What it is

**Factory** sells a coding-agent platform; its agent is called Droid. **Workstreams** is its newest product, following "Missions" (January 2026), for work that runs for days or weeks. *Published.*

How a workstream runs: *Published.*
- **An orchestrator** you chat with, "almost like an engineering manager". Its tools create agents, ask what they are doing, message or interrupt them, and create automations. "They really should not be doing any work"; staying free keeps it always available to talk.
- **Agents** that do the work, each usually on its own machine: Factory's cloud sandboxes, your own machine, or both mixed. Long-lived or throwaway; each with its own model, skills and MCP servers. The advice is a model cascade: the strongest model on top, cheaper ones as the work gets simpler.
- **A shared folder**: plans, specs, notes, hand-offs and learned preferences that humans, the orchestrator and agents all read and write, "the source of truth". It is how coherence holds over weeks when the goal is fuzzy. The speaker keeps a folder per teammate with the mistakes each tends to make.
- **Automations**: a schedule ("every weekday at 9:00, summarize the open to-dos") or an event. The orchestrator can propose one when it notices a repeated chore, asking first if you want.
- **Pull requests as the output**, reviewed in Factory's app with walkthroughs and semantic diffs, because a workstream can open "100 PRs in a day". The demo workstream keeps two PRs open at a time and auto-merges small approved ones.

Five starter uses: a standing development partner, finding and fixing security holes, code migrations, long "auto research" runs against a number, and PR review automation; plus custom. *Published.*

## Verdict by tool

| Tool | Verdict | Come back when |
|---|---|---|
| Factory Workstreams | Shelf | night builds need to fan out to many parallel workers, or outside events need to start work; then a trial account for one migration-sized job, after Charles's yes to the price |

Not Never: its agent runs from a command line, workstreams run from an app Claude might drive (a guess, not shown), and nothing about it is unsafe. Price and the account are Charles's call, which makes it a Shelf, not a Never. *Published / Assumed.*

## Where it fits

**Harness:** s04 to s08 (plan, build, check), b06 (planner, builder, checker), b02 (standard project folder), b03 (wake-up set). *Assumed.*

**Stack parts, by id:** build-chats, night-builds, overnight-runner, checker, project-manager, chief-engineer, github-mcp. *Assumed.*

## What we could use it for

**Now** (Inferred):
- Compare the harness's own build lead, shared project folder and wake lines with the talk's orchestrator, shared folder and automations, and list what is missing.

**Later** (Inferred; Tech Scout):
- **One chore, every repo, at the same time.** Afterward you could hand over a job that touches every code repo as one goal. Each repo gets its own agent in the cloud and comes back as one pull request. If a check fails, it goes back to the agent that wrote the change. Today night builds take one brief at a time, and a build that breaks its preview stops there.
  - **Joins:** `anti-slop-factory-practices` (the checks that catch bad work), shelf, github-mcp, checker, s04, s07, s10, b06.
  - **A fair first job:** the missing typed checks. Our count on 2026-12-08 found them in only 2 of 10 package repos.
  - **What has to change first:** checks that run on each repo's pull requests, then a yes to the sign-up, the repo access and a price.
- **The same thing without Factory.** Let night builds run side by side when they touch different repos. `infinitary`'s terminal core is another route to this. Both need a test first, and this is the one to try before paying for anything.
- **What could go wrong:** more pull requests than one person can read, a second set of rules to keep up, and a new bill for model and cloud use. Set a limit on open pull requests from day one.
- **Left out:** outside events waking a parked job. `zapier-next-gen-zaps`, `vercel-eve` and `dbos` already cover that and sit closer to what runs today.

**Cannot:**
- Try it without an account: Workstreams is on every Factory plan, the free one included, but it needs a sign-up. *Published (re-checked 2026-12-16).*
- Replace Claude Code: Workstreams is Factory's own harness around its own agent. *Published.*

## What we checked

| Fact | Finding | Mark |
|---|---|---|
| Maker | Factory (factory.ai), coding agents for companies; agent named Droid | Published |
| Speakers | Ross Cefalu, technical staff; Dex Horthy, formerly HumanLayer, now at Factory | Published |
| Age | Missions launched January 2026; Workstreams new in late 2026 | Published |
| Price | Plans: Free (bring your own model access: a ChatGPT, GitHub Copilot, OpenRouter or Vercel AI Gateway sign-in, or your own keys; a Claude subscription is not listed), Pro, Plus and Max (Factory's model access); cloud machines use paid credits; figures not on the docs page | Published |
| Automations | Schedules (UTC cron), Slack, GitHub events and webhooks; Droid can create them; up to 10 per managed computer; paused after 5 failures in a row | Published |
| Runs with no screen | A command-line agent and cloud runs exist, but the docs say workstreams are started and steered in the app. Whether Claude could drive one itself is our guess | Published / Assumed |
| Tech Scout | Seated by a later night session (2026-12-16, Expert Desk, mode B); `could_unlock` filled; Later written; plan availability corrected from Factory's docs | Inferred |

## What else does this job

- **The harness's own builds**: a lead that manages and never edits, workers on one task each, a shared project folder and a separate checker (orchestrate-build, project-folder, checker). *Published* (read today).
- **Infinitary** (on the shelf): a free desktop app, one lead agent and a crew each in its own copy. *Published* (shelf row).
- **Make-this-exist pipeline** (on the shelf): one lead agent, a swarm, feedback by phone. *Published* (shelf row).
- **12 Factor Factories** (anti-slop-factory-practices, reviewed today): a different talk by Dex Horthy on rules for agent build queues. *Published* (shelf row).

## What others are building with it

Not searched.

## Requirements check

- **family-arcade, game-dev:** could build them, as any coding agent can; nothing here needs Factory over Claude Code. *Assumed.*
- **arch-renders:** not this tool's job; it makes code, not renders. *Assumed.*
- Duplicates what the stack has, so a Shelf with a "maybe, when…". *Assumed.*

## Risks and cover

- **A second harness to keep up**: Factory's orchestrator, folders and automations beside the existing ones. Cover: borrow the ideas, not the product, until a job needs the fan-out. *Assumed.*
- **Volume outruns review**: a hundred PRs a day is more than one person reads. Cover: a cap on open PRs and walkthroughs, as the demo shows. *Published.*
- **Cost**: managed plans bill for model use. Cover: Charles's yes to a figure first. *Published / Assumed.*

## If adopted

- **What gets built:** one workstream on a trial account for one large job, compared against a night build of the same job.
- **Dollars:** unknown until a plan is chosen.
- **Your hours:** the sign-up, then reviewing its PRs. *Assumed.*
- **Proof of done:** the same job finished faster or with less of Charles's review time than a night build.

All *Assumed* unless marked.

## Test run, if we do one

- **Test problem:** which of the talk's ideas does the harness already follow, and which would help long builds?
- **Input:** agent-library's skills, `AGENT.md` and `references/`.
- **Variants:** a read-only check now; a Factory trial only after a yes to the price.
- **Questions only a test can settle:** whether parallel workers and event triggers shorten a real night build.
- **Run place:** the chat workspace (reading files).

## Sources

- Talk transcript: "Stop Prompting, Start Delegating", Ross Cefalu and Dex Horthy (Factory), https://www.youtube.com/watch?v=OU0iA4Xo3Xw
- https://docs.factory.ai (pricing and automations pages, read 2026-12-08)
- Shelf rows infinitary, make-this-exist-pipeline, anti-slop-factory-practices (read 2026-12-08)
- agent-library `skills/orchestrate-build`, `skills/project-folder`, `skills/wake`, `skills/night-run` (read 2026-12-08)
