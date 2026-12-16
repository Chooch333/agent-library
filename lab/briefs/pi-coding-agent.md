---
title: "A Small Agent That Runs on Any Model - Pi"
type: discovery-brief
discovered: 2026-12-16
tools: [pi-coding-agent]
brief_url: ""
draft: false
mode: unattended
---

# A Small Agent That Runs on Any Model - Pi

Discovery Brief · 2026-12-16 · unattended first look

Judged for two uses: driving an open model on our own machine for routine unattended work, and giving a finished build a second check from a model that is not Claude. Read from the talk's transcript ("This 100% minimal AI Agent can do anything… just watch", David Ondrej's channel), not watched, then checked against the maker's current pages.

Evidence marks: **Published** = from the transcript, the maker's own documentation or another source checked today. **Assumed** = our judgment. **Inferred** = Claude's own answer to a use-case question, given unattended. Nothing here is Tested.

## What it is

**Pi** is an agent harness: the program that wraps an AI model so it can read files, run commands and keep going until a job is done. Claude Code is one too. Pi's difference is how little it starts with. *Published.*

- **Four tools are on by default:** read, write, edit and bash (run a command). Its system prompt, the standing instructions sent with every request, is about 1,000 tokens (roughly 750 words). *Published.*
- **The rest is added.** Helper agents, plan mode and permission prompts are extensions: small code files you write, install, or ask Pi to write for itself. In the talk Ondrej has Pi restyle its own screen and add a system monitor, one prompt each. *Published.*
- **It works with many models:** over 30 hosted providers, or a local model. *Published.*
- **It runs four ways:** on screen, once from a script, as a process another program controls, or as a code library. OpenClaw, a widely used personal agent, is built on its parts. *Published.*
- **Sessions are trees.** You can go back to an earlier point and branch without losing the main line. *Published.*

**The talk is behind the product in two places.** It walks through hand-editing files to save the model key; a sign-in command now does that. Pi also now connects to outside tools through MCP (the standard plug for agent tools), which it long refused to build in. *Published.*

## Verdict by tool

| Tool | Verdict | Come back when |
|---|---|---|
| Pi (minimal coding agent) | Shelf | block 11 has a machine serving an open model that needs an agent to drive it, or a second check must open the real files or run with the PC off; then the test run below |

Not Never. The licence is open, Claude can start it from a command line, and its lack of permission prompts can be covered by running it in a container. *Published / Assumed.*

## Where it fits

**Harness:** s06 (make on screen: file and code work), s07 (check on screen: a second reader), s10 (iterate alone: scripted runs), s05 (provision: it needs its own model access). Blocks: b11 (local model server: Pi would be the agent in front of it), b06 (planner, builder, checker), b16 (it loads skills in the open Agent Skills format), b19 (a list of allowed tools can be set per run; it does not cover outside MCP tools unless they are switched off). *Assumed.*

**Stack parts, by id** (*Assumed*):
- **Would stand beside:** build-chats and night-builds, as a second kind of builder; checker and the ask-another-model steps, as a second opinion.
- **Could take routine reading from:** collector, post-reader and video-reader, once an open model proves good enough.
- **Could connect to:** github-mcp, cbrain-mcp and project-state-mcp, through its MCP support. Sign-in to each is unproven.

It would replace nothing today.

## What we could use it for

**Now** (Inferred):
- Borrow the rule without the tool: start each unattended job with the fewest tools and the shortest instructions that do the work, and add a piece only when a job shows it is needed.
- Borrow the safety stance: put the boundary around the whole agent (what files, keys and sites it can reach), not in prompts nobody is there to answer.

**Later** (Inferred; Tech Scout):
- **Find out which model can be trusted with which routine job.** Give the same finished build, with faults we already know about, to Claude and to one or two other models. Pi keeps the rules and tools the same, so the model is the only thing that changes. Count what each one catches and what it wrongly flags. Several shelf rows (`omlx`, `ods`, `inkling-2-small`) wait on this kind of proof before any work moves off Claude. It joins `checker` and its rubric with `agent-plugins-standard` (s07, b06, b11, b17). First: one other model to use, a small set of builds with known faults, and a closed container.
- **Then, if one does well, a second check that needs no PC.** Pi could open the real files and run the tests itself, from a script. It could be the second agent the `agent-plugins-standard` row is waiting for. It stays a second read: nothing waits on it, and it never marks a build as passed. First: a model sign-in only the owner can do, the checker skill changed to the open format, and proof that it cannot change what it checks.
- **Left out:** moving the nightly reading to an open model. `ods` and `inference-optimisation-skill` already hold that idea, and Claude Code can do it through `omlx` without Pi.

**Cannot:**
- Run on a Claude plan's normal allowance. Pi accepts the sign-in, but its own warning says this use "draws from extra usage and is billed per token, not your Claude plan limits". *Published.*
- Keep itself within bounds. It has no built-in permission system, and its maker says watching it work is not a safety boundary. *Published.*
- Make a weak model good. A small prompt leaves a local model more room, but the model still has to be able to use tools. *Assumed.*

## What we checked

| Fact | Finding | Mark |
|---|---|---|
| Maker | Created by Mario Zechner; owned since April 2026 by Earendil, a Vienna company co-founded by Armin Ronacher (creator of Flask) | Published |
| Age and standing | Repo created August 2025; 1.0 on 2026-10-01; 127,300 stars and 16,500 forks on the page read today | Published |
| Version | 1.10.0, released 2026-12-11, on the npm package registry. The older `@mariozechner` package name is retired | Published |
| Licence | MIT; company use is allowed. The owner says the core stays MIT, with some paid add-ons planned | Published |
| Price | $0 for the program. You pay for the model, or nothing per use with a local one | Published |
| Runs with no screen | Yes: one command runs a prompt, prints the answer and exits | Published |
| Model access | Provider keys, a ChatGPT plan and several other plans, or a local model address. Claude plan use is billed as extra usage | Published |
| Skills | Loads the open Agent Skills format; a skill with no description is not loaded | Published |
| Independent view | Thoughtworks' Technology Radar moved Pi from Assess to Trial in November 2026, mostly as a base for other tools, and rates OpenCode better for direct company use | Published |
| Reading | Full transcript; 12 pages; the published package's own docs and changelog, opened but not installed; built-in web search used four times | — |
| Not checked | Anthropic's own page on plan use with outside agents. The billing line above is Pi's wording | — |
| Tech Scout | Seated by the night session (Expert Desk, mode B); Shelf stands; `could_unlock` filled; Later written | Inferred |

## What else does this job

- **What Claude does today:** Claude Code does the same work on the Claude plan, with permission controls, helper agents and scheduled cloud runs already in use. For Claude models there is no reason to switch. *Assumed.*
- **Ask another model (`references/ask-another-model.md`):** today's free second opinion from a model that is not Claude. It needs the PC on and reads one uploaded file; it cannot open a project or run its tests. `gemini-api` (shelf) is the paid route with the PC off. *Published* (our files).
- **OpenCode:** an open-source agent with more built in; Thoughtworks' pick of the two for direct use. Not on our shelf. *Published.*
- **`ods` and `omlx` (shelf):** these serve a local model. `omlx` also lets Claude Code itself point at one, which is the main rival to using Pi. *Published* (our shelf) / *Assumed.*
- **`zeta` (shelf):** wakes agents on events and checks handoffs. Pi does neither; it is the worker, not the dispatcher. *Published* (our shelf) / *Assumed.*
- **`vercel-eve` (shelf):** a hosted agent with approvals that wait for a person. Pi leaves approvals to you. *Published* (our shelf) / *Assumed.*

## What others are building with it

- **Pi + small local models + 30-odd extensions:** Itay Inbar's little-coder, an agent tuned for models that run on one machine (https://github.com/itayinbarr/little-coder, read 2026-12-16; no date shown on the page). Working: the code and its benchmark scripts are public. *Published.*
- **Pi + a local Gemma 4 model + Parallel's free web search:** a command-line news briefing built and run for $0 in model fees (https://parallel.ai/blog/free-CLI-agent.md, 2026, day not shown). It worked, with stalls, loops and some restarts. Parallel sells the search service, so it has a stake. *Published.*

## Requirements check

No listed speed run needs it. arch-renders, family-arcade, game-dev, maker-build and revit-model-states already have Claude Code for the code and file work, and their gaps are in graphics, models and hardware. **Not this tool's job** for each. *Assumed.*

## Risks and cover

- **It acts without asking, with every permission of the account that starts it.** Cover: run it only in a container or virtual machine, with copies of files and narrow, short-lived keys. *Published / Assumed.*
- **Text it reads can steer it.** Instruction files in a folder load even when you decline to trust that folder. Cover: switch that loading off for outside material, and allow read-only tools with outside connections switched off (`--no-mcp`), because the tool list alone does not remove them. *Published / Assumed.*
- **Add-ons are other people's code with the same access.** Cover: use none at first; read any before installing. *Published / Assumed.*
- **Four security notices were published on 2026-06-08, one rated high** (a way to gain access on shared Linux machines). Cover: use a current version; we did not confirm which release fixed each. *Published / Assumed.*
- **It changes fast.** There were 14 releases between 2026-10-07 and 2026-12-11, and the newest lists a breaking change. Cover: pin one version. *Published / Assumed.*
- **A failed run can look fine to a script.** In its JSON mode a failed answer does not by itself return an error code. Cover: use print mode, which does, or read the events. *Published / Assumed.*
- **A metered key could run up a bill overnight.** Cover: a local model, or a key with a hard spending limit. *Assumed.*

## If adopted

- **What gets built:** a pinned Pi in a container, one model connection, a short instruction file, and one routine job with a pass-or-fail check on its output.
- **Dollars:** $0 for Pi. $0 per use with a local model once block 11 has a machine; a hosted model is metered and would be a separate money question.
- **Your hours:** under one, for a model sign-in or key if a hosted model is used.
- **Proof of done:** the job runs from a timer with no chat open, its result passes the same check as today's version, and nothing outside its folder changed.

All *Assumed.*

## Test run, if we do one

- **Test problem:** can Pi do one small file job from a script, inside a closed folder, and report success or failure correctly?
- **Input:** a folder with three short text files, one instruction file, one skill, and a stand-in model at a local address that returns fixed answers.
- **Variants:** all four tools vs read-only tools; read-only with an MCP server connected vs `--no-mcp`; print mode vs JSON mode on a forced failure; a folder instruction file loaded vs switched off.
- **Questions only a test can settle:** how many tokens the first request really carries; whether the read-only list holds; whether a failure reaches the calling script; whether one of our skills loads as written; with a real open model later, whether its work passes the checker.
- **Run place:** the chat workspace (local files and a stand-in model; no sign-in, no money).

## Sources

- Talk transcript: "This 100% minimal AI Agent can do anything… just watch", David Ondrej, https://www.youtube.com/watch?v=9KYfx_GzY1o (read 2026-12-16)
- https://pi.dev · https://docs.pi.dev/latest/subscriptions
- https://github.com/earendil-works/pi · its issues and security advisories · `docs/providers.md`, `docs/cli.md`
- npm registry: `@earendil-works/pi-coding-agent` 1.10.0 (its `security.md`, `cli-integration.md`, `skills.md`, `settings.md` and changelog, read from the package) and the retired `@mariozechner/pi-coding-agent`
- https://earendil.com/posts/you-said-no-mcp/
- https://www.thoughtworks.com/radar/tools/pi (2026-11-04)
- https://www.eesel.ai/blog/pi-coding-agent (2026-11-24; ownership, dates, prompt size)
- https://github.com/itayinbarr/little-coder · https://parallel.ai/blog/free-CLI-agent.md
- cbrain `docs/advisor/stack-briefing.md` (generated 2026-12-14), `concepts/harness-map.md`; agent-library `lab/README.md`, `lab/speed-run.md`, `references/ask-another-model.md`, shelf rows `ods`, `omlx`, `zeta`, `vercel-eve`, `local-ai-registry`, `agent-plugins-standard` (read 2026-12-16)
