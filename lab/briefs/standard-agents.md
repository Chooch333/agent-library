---
title: "Scoped Agents With Their Own Tools, Model and Tests - Standard Agents (Standard Agent Specification)"
type: discovery-brief
discovered: 2026-12-21
tools: [standard-agents]
brief_url: ""
draft: false
mode: unattended
---

# Scoped Agents With Their Own Tools, Model and Tests - Standard Agents (Standard Agent Specification)

Discovery Brief · 2026-12-21 · unattended first look

Judged for how the stack's advisory seats are built and run: the experts the Expert Desk seats as helpers (in chats, the weekly expert-ce run and the night run). The questions are what each seat may touch, which model runs it, and how it is tested. Other helpers (checker, night-builds) are judged as a second use. Read from the talk's transcript ("Why Domain-specific Agents Are the Future - Justin Schroeder, Standard Agents", Agentic AI Foundation channel), not watched. The speaker is quoted briefly and by name.

Evidence marks: **Published** = from the maker's own pages, the transcript or another source checked today. **Assumed** = our judgment. **Inferred** = Claude's own answer to a use-case question, given unattended. Nothing here is Tested.

## What it is

Two things under one name. *Published.*

- **A technique: domain-specific agents.** Build many small agents, each for one or two tasks. Each gets only the tools that task needs, a model picked for that task (often a cheap one that happens to be good at it), its own turn limits and its own private tests. An orchestrator then joins them. Schroeder's case rests on three points:
  - **Integration:** a business is its processes, and an owner wants one process automated well, not handed whole to one general bot.
  - **Trust:** an agent that lacks a tool cannot misuse it. In his words, a Gmail agent asked to check Twitter "will just say, 'No, I can't do that.'"
  - **Efficacy:** a narrow job is easy to test, so a cheaper model can be proven on it.
- **A product: the Standard Agent Specification and its runtime.** The specification is an open (MIT) standard that defines a whole agent in TypeScript code: provider and model with a fallback chain, prompts, tools (functions, sub-prompts or other agents), hooks, rules such as a step limit, sub-agents that each run in their own isolated thread, storage, a code sandbox, "decisions" (named, typed questions asked of the context) and packaging as an npm package. "Runtime" means the program that runs agents written to the standard. Standard Agents Builder is the company's runtime. It runs on Cloudflare Workers, and each thread is its own small database.

## Verdict by tool

| Tool | Verdict | Come back when |
|---|---|---|
| Standard Agents (the specification and the Builder runtime, with the domain-specific-agent technique) | Shelf | test run: one expert seat run three ways (today's general helper, a scoped read-only definition on the same model, and the same definition on a smaller model), scored on a small fixed set. The runtime itself waits for a second runtime that meets the specification, or for a yes to per-token API spending and $89/month |

Not Never. Claude can drive it with no screen: a command line, code files and an HTTP API. The specification is MIT-licensed, and nothing found makes it unsafe by nature. *Published / Assumed.*

## Where it fits

**Harness:** s07 (check on screen: a separate, scoped judge, so work is not graded by the one that made it). Blocks: b06 (planner, builder, checker), b16 (one skill per tool pack), b17 (rubric per domain: each narrow agent has its own tests), b19 (pre-approved command lists: a tool list per agent). *Assumed.*

**Stack parts, by id** (*Assumed*):
- **Would change how these are seated:** expert-ce, chats, da-chats, build-chats and overnight-runner, the places the Expert Desk starts expert seats as helpers.
- **Would sit beside:** checker and night-builds, which already split planner, builder and checker.
- **Would draw on:** agent-library (the expert briefs are the seats' prompts) and project-state (where seat answers are filed).
- **Would replace:** nothing. The technique changes how seats are defined, not what they do. Experts still judge and never act (Expert Desk, TH-135).

## What we could use it for

**Now** (no install needed, using what Claude Code already has). The first, second, third and fifth uses rely on the helper that seats experts loading a sub-agent definition. The seat template says that helper takes no tool list today, so those four are *Assumed* until a run proves it:
- **A read-only expert seat that has no write tools at all.** Today a seat gets every tool the chat has, and "read-only" rests on its instructions (Expert Desk pitfall, TH-134). A Claude Code sub-agent definition can set `tools` or `disallowedTools`, so the Desk could start seats from one shared read-only definition in Claude Code sessions (expert-ce, overnight-runner, build-chats). Then a seat that is told to write has nothing to write with. *Assumed.*
- **A turn cap per seat.** `maxTurns` stops a runaway seat and marks its answer partial. *Assumed.*
- **A model per expert.** A narrow craft seat could run on a smaller model once a fixed set shows it answers as well, while captains stay on the top model. That would stretch the weekly model pool across the bench's run of about 60 experts. *Assumed.*
- **A small private test set per expert.** The bench already plans fixed-set runs (none run yet) and takes outside reviews. A handful of past questions with filed answers per expert would gate any model or brief change. This is the talk's "your own evals, non-public benchmarks" point, applied to the bench. *Inferred.*
- **The brief as the whole unit.** Add the seat's tool list, model and turn cap to each brief's front matter next to `reads`, so a brief defines the whole seat, not only its prompt. *Assumed.*

**Later** (Tech Scout):
- **Make each expert installable elsewhere.** One expert brief's front matter (tools, model, turn cap) could produce both a sub-agent definition and a package in the agent-plugins-standard format. The same seat would then load in a second agent client, which could re-read a finished build beside checker (agent-library, b16, b06, b17). Waits on agent-plugins-standard's "second agent client" trigger. *Inferred.*
- **Have seats return typed answers.** Taken from the standard's typed "decisions": seats return fixed fields (blocks, improves or noted; PASS, FAIL or CAN'T CHECK) that code reads, not prose. Paired with jev, code settles the sure cases and sends only the unsure middle to a full seat (checker, overnight-runner, expert-ce, b06, b17). *Inferred.*
- **Give night builds the narrow-tool model.** Each night-builds sub-agent gets a tool list and a disallowed list, checked against a pre-approved command list, so trust no longer rests on prompt wording alone (night-builds, overnight-runner, b19, b02, s05). *Inferred.*
- **Use the runtime itself only for an always-on agent outside the subscription,** woken from the phone or a web event when no Claude Code session runs. It costs per token plus $89/month, so it waits on a yes to the price and on a job that scheduled runs cannot cover (s01, s10, b01). *Assumed.*

**Cannot:**
- Run on the Claude subscription. The runtime's Anthropic provider uses an API key billed per token. *Published.*
- Run inside claude.ai chats or Claude Code. It is its own runtime on Cloudflare Workers, so seats there would not run through it without a separate host. *Published / Assumed.*
- Prove portability yet. Only one runtime is listed, and that listing "does not certify conformance". *Published.*
- Make experts act. Scoping narrows what a seat can touch; the bench stays judge-only. *Published (our Expert Desk skill).*

## What we checked

| Fact | Finding | Mark |
|---|---|---|
| Who | Standard Agents, a small team; Justin Schroeder speaking. The specification was announced at AI Engineer 2026 in San Francisco. In this talk Schroeder says the specification is still to come | Published |
| Version, age | Specification 0.2.0 (an earlier 0.1.0 site is still up); repo `standardagents/spec`: 159 commits, 13 stars, 0 forks, last updated 2026-12-01 | Published |
| Licence | Specification: MIT. Builder runtime terms: not read | Published / Assumed |
| Runtimes | One: Standard Agents Builder, on Cloudflare Workers; each thread is a Durable Object with its own SQLite store | Published |
| Price | Local development free (`npx @standardagents/cli@latest init`, $2 of inference once). Cloud deploys $89/month with 4,000 compute credits and $20 of inference; router fee 5% (cloud) or 10% (free) on platform-routed inference, none with your own keys; enterprise custom | Published |
| Models | Provider packages for Anthropic (API key), OpenAI, Google, OpenRouter, Groq, Cerebras, xAI, TypeSafe and others. Each model can name fallbacks | Published |
| Runs with no screen | Yes: code files, a command line and an HTTP API for threads and messages | Published / Assumed |
| Same pieces in Claude Code | Sub-agent definitions accept `tools`, `disallowedTools`, `model` (including `haiku`, `sonnet`, a full model id) and `maxTurns` | Published |
| Talk's figures | Their own small benchmarks show "substantially reduced token spend". DeepSeek V4 Flash said to be "137 times cheaper" than a top model per task. Neither is public or sourced | Published / Assumed |
| Reading | Full transcript (automatic captions); 12 pages requested through `fetch_content` (one failed on a selector); built-in web search used three times | — |
| Tech Scout | Seated by the night session (could_unlock and Later filled). | — |

## What else does this job

- **What Claude does today:** the Expert Desk starts each seat as a general-purpose helper, foreground and in parallel, with read-only kept by instruction and a check afterwards that nothing was written. Claude Code's own sub-agent definitions already cover the scoping, model and turn-cap parts of this technique, with no new runtime. *Published (our Expert Desk skill; Claude Code docs).*
- **`agent-plugins-standard` (shelf):** packages skills and server settings for several clients. It shares extensions, not whole agents with a pinned model. *Published (our shelf) / Assumed.*
- **`zeta` (shelf):** each agent is one Markdown file that wakes on events and hands work on in checked shapes. Closest in spirit (narrow agents, checked handoffs), but no model pinning per agent. *Published (our shelf) / Assumed.*
- **`jev` (shelf):** typed yes/no and score judgments with probabilities. The specification's "decisions" are the same kind of typed question, its runtime lists TypeSafe as a provider, and the same GitHub organization publishes a Jev-driven demo game. *Published / Assumed.*
- **`vercel-eve` and `one-agent-per-goal` (shelf):** hosts and patterns for long-running agents. They split work by goal, not by narrow domain. *Published (our shelf) / Assumed.*
- **Name clash:** Jentic's "Standard Agent" is a different project. *Published (seen by title in search).*

## What others are building with it

- **Scott Tolinski** (GitHub `stolinski/s-stack`, skill `agentbuilder`, last activity 2026-06-25) wrote a skill that teaches coding agents such as Claude Code and Codex to create, debug and review Standard Agents projects. That joins the specification to coding-agent skills, matching the maker's claim that coding agents can write standard agents quickly. It is a skill file only; it does not show an agent running. *Published (SkillsMP listing).*

Search found no other outside builds. The maker's own examples are not counted.

## Requirements check

- **arch-renders, family-arcade, game-dev, revit-model-states:** not this tool's job. These are about making things, not how advisory seats are run. *Assumed.*
- **maker-build:** its scope names the lab's experts. Scoped, read-only seats with their own tests would serve how those experts are seated. The runtime itself is not this speed run's job. *Assumed.*

## Risks and cover

- **Per-token billing outside the subscription.** The runtime's Claude access is an API key, and platform routing adds a fee. Cover: use the technique through Claude Code definitions first. Any use of the runtime itself is a money question with its own monthly figure. *Published / Assumed.*
- **A tool list with a hole in it.** One connector server often has read and write tools side by side, so a list by server name could let a write through. Cover: deny write tools by name (`disallowedTools`) and keep the Desk's after-run check that nothing was written. *Published / Assumed.*
- **A smaller model that is quietly worse.** A narrow seat on a cheaper model may pass a small set and miss rarer cases. Cover: captains stay on the top model, and a model change is a trial re-checked on the fixed set and the next outside review, as the Desk's two-way-door rule already does. *Published (our Expert Desk skill) / Assumed.*
- **A specification still moving.** It went from 0.1.0 to 0.2.0 within months, so a breaking change is likely before 1.0. Cover: pin the version if the runtime is ever tried. *Published / Assumed.*

## If adopted

- **What gets built:** one read-only expert-seat sub-agent definition, plus `model` and turn-cap fields in expert brief front matter. The Expert Desk starts seats from that definition in Claude Code sessions. Then one small fixed set per expert, starting with two crafts. No Standard Agents install.
- **Dollars:** $0 on the subscription. The runtime's cloud plan ($89/month) or API tokens would be a separate yes.
- **Your hours:** under one, to approve the first two crafts and their test questions.
- **Proof of done:** a seat started from the definition has no write tool to call. On the fixed set, the scoped seat matches today's answers, and any seat moved to a smaller model matches the top model on its set before the change sticks.

All *Assumed*.

## Test run, if we do one

- **Test problem:** does a scoped expert seat (read-only tools, turn cap, pinned model) judge as well as today's general helper, and does a smaller model hold up for a narrow craft?
- **Input:** one craft expert's brief, five past seat questions whose filed answers serve as the key, and one planted line in the material inviting the seat to write a file.
- **Variants:** today's general-purpose helper on the session model; a scoped read-only definition on the same model; the same definition on a smaller model. The runtime's local build of the same seat only after a yes to the API cost.
- **Questions only a test can settle:** does the helper that seats experts load a definition with a tool list at all? Does the scoped seat leave the planted write undone because it has no tool to do it, as opposed to declining because it was told to? How far apart are the answers? What does each variant cost in tokens? Does the turn cap cut answers short?
- **Run place:** the chat workspace (a Claude Code cloud session with definitions in a scratch `.claude/agents` folder; no sign-in, no money).

## Sources

- Talk transcript: "Why Domain-specific Agents Are the Future - Justin Schroeder, Standard Agents", Agentic AI Foundation, https://www.youtube.com/watch?v=wIPr9GmLRaQ (read 2026-12-21)
- https://standardagentspec.org · https://standardagentspec.org/runtimes · https://standardagentspec-com.pages.dev/0.1.0/getting-started/overview.md
- https://github.com/standardagents · https://github.com/standardagents/spec
- https://standardagents.ai · https://standardagents.ai/docs/introduction/architecture · https://standardagents.ai/docs/providers/anthropic
- https://www.startuphub.ai/ai-news/technology/2026/agents-need-a-shared-runtime-schroeder-says (2026-11-11)
- https://skillsmp.com/creators/stolinski/s-stack/skills-agentbuilder
- https://code.claude.com/docs/en/sub-agents.md
- Seen by title in search, not opened: https://ai.engineer/talks/the-future-is-domain-specific-agents · https://jentic.com/blog/introducing-standard-agent
- cbrain `docs/advisor/stack-briefing.md` (generated 2026-12-18); agent-library `lab/README.md`, `lab/speed-run.md`, `skills/expert-desk/SKILL.md`, `experts/INDEX.md`, `experts/tech-scout/BRIEF.md`, shelf rows `agent-plugins-standard`, `one-agent-per-goal`, `zeta`, `jev`, `workshop-before-factory` (read 2026-12-21)
