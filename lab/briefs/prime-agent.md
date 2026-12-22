---
title: "Self-Improving Long-Run Agent - Prime Agent"
type: discovery-brief
discovered: 2026-12-22
tools: [prime-agent]
brief_url: ""
draft: false
mode: unattended
---

# Self-Improving Long-Run Agent - Prime Agent
**Discovery Brief · 2026-12-22 · unattended first look**

## What it is

Prime Agent is a free, open-source agent program from Prime Intellect. An agent program (also called a harness) is the layer between an AI model and the world: it gives the model files, tools, memory and a loop to work in. Prime Agent runs in a terminal or from a script, works in one folder, and can use many model makers' models. (Published)

It is built on two ideas. (Published, maker's README)
- **Recursive Language Model (RLM).** The model works inside a Python session that stays open between steps (a REPL, short for read-eval-print loop). Context, tools and helper agents are things it calls from code. It does not paste everything into its prompt. It starts child agents with one call (`rlm.spawn`), and they report back as results.
- **Continual Harness.** Extra instructions, memories, skill descriptions and saved helper-agent setups are kept as lasting state. A `/refine` command reviews the work just done and makes small changes to that state, each backed by evidence. It never rewrites the base instructions, and snapshots allow a roll-back.

Other features. (Published)
- It runs in the background as a daemon (a service that keeps running when the terminal closes), so you can reattach to a session later.
- Agents can message each other directly.
- It squeezes long histories automatically (compaction).
- It has heartbeats and schedules that wake a session up, plus goals that persist across turns.
- `/autonomous` keeps working within turn, token and time budgets, and can run your own quality gates.
- It has a headless print mode (`-p`) for running from a script.

In the talk, lead author Seth Karten reported these results. (Published, from the talk)
- 95.5% on the ARC-AGI-3 puzzle benchmark with Claude Opus. He said the same test run through Claude Code "weren't very good".
- About level with other agent programs on long-task tests, or slightly better.
- A seven-day Factorio factory-building run that used 633 agents.

He also said the program is only as good as its sandboxing: his first ARC run scored 99.9% because the agent was cheating. (Published, from the talk)

## Verdict by tool

**Prime Agent: Shelf.**
- **Come back when:** a night job must keep working across several wake-ups with its own helper agents and budget limits, beyond what a Claude Code cloud task holds, and a machine exists to host its background service (b20). Then run a test on one fixed task, with `/refine` on and off.
- **Why Shelf and not Never:** nothing about the tool blocks it. Claude can run it with no screen, the licence is MIT, and the README states its safety limits. Today's stack already covers most of what it does, and it serves no listed speed run. (Assumed)

## Where it fits

**Harness steps and blocks.** (Assumed)
- **s04 Plan pieces.** Compaction, persistent goals and retained helper agents target the "long build overflows working memory" stop.
- **s10 Iterate alone.** Heartbeats, schedules and budgeted autonomous mode target "runs only when called".
- **s11 Deliver.** `/refine` turns what a session learned into kept lessons. That targets "lessons vanish with the session".
- **Blocks:** b03 Wake-up set (heartbeats, schedules), b06 Planner, builder, checker (child agents and quality gates), b11 Local model server (it can drive open models), b16 One skill per tool pack (it reads Markdown SKILL.md files), b17 Rubric per domain (quality gates), and b20 Virtual PC in the cloud (it needs a lasting machine for its daemon).

**Parts that run today, by stack-briefing id.** (Assumed)
- **Would stand beside or compete with:** `overnight-runner` and `night-builds`, which run unattended work in Claude Code cloud tasks today. Also `build-chats` and `checker`.
- **Would feed:** `agent-library` (refined skills and lessons could be proposed back as edits) and `inspector-repairer` (which already turns found faults into rule changes).
- **Would read:** `project-state`, through `project-state-mcp`, since it supports MCP (the docs cover Slack and Google Workspace MCP servers). Also `github-mcp`.

## What we could use it for

**Now** (Inferred)
- Nothing in daily use. Today's unattended work runs on the Claude subscription inside Claude Code cloud tasks, which already have skills, helper agents, compaction and scheduled runs.

**Later**
- Take Prime Agent's `/refine` pattern rather than the program: small, evidence-backed edits to an extra layer of instructions only, a snapshot before each, and a roll-back. Joined with claude-dreaming, standard-agents and harness-prompt-audit, it would let the expert-ce and inspector-repairer folds change Claude-written lines and undo themselves when a private fixed set scores worse, which shrinks s11's "lessons vanish" stop at $0. The program itself could later host one-agent-per-goal's standing goals, but only after a b20 machine exists and Charles says yes to the cost of model use outside the subscription. Inferred.

**Cannot** (Published)
- It cannot act as a safety boundary. The README says its worker and kernel processes are "not a security sandbox". It runs model-written Python and shell commands with the user's own permissions.

**Use-case answers** (all Inferred; no steer on this item)
1. Is it for unattended multi-day jobs rather than chat-length tasks? Yes. Its features and the talk's results are all about long runs.
2. Would it replace Claude Code for the night run? No. At most it would sit beside it for one kind of job that needs to run for days.
3. Is the most worth-keeping part the `/refine` loop rather than the whole program? Yes. Small, evidence-backed edits to extra instructions, never to the base instructions, with roll-back, fit how lessons are kept today as a pattern; the stack still lacks its snapshot and roll-back.

**Uses not asked about** (Inferred)
- A stand-in agent program for testing open models against our own skills. The Pi row already covers this.
- Long automated research runs for the lab.

## What we checked

- **Sources read.** The talk's transcript (auto captions; the video itself was not watched). The maker's README, LICENSE, CHANGELOG and docs list, read today through GitHub. The code that handles logins. Built-in web search, which returned titles only; no page could be opened.
- **Maker.** Prime Intellect.
- **Paper.** "Prime Agent: A Self-Improving RLM Harness", arXiv 2608.23552, 2026, lead author Seth Karten, with RLM co-author Alex L. Zhang. The NeurIPS 2026 site lists it. (Published)
- **Code.** The repo was created 2026-05-08, and outside write-ups place the public launch in early August 2026. It is written in Rust. Its LICENSE notes it is a port of the Pi TypeScript agent (Mario Zechner, MIT). (Published)
- **Version and activity.** Latest version 0.10.10 (2026-12-19). Commits land daily (latest 2026-12-21). About 23,300 stars, 2,500 forks and 136 open issues. This is the one statement of how new it is: about seven months old, widely watched, and moving fast. (Published)
- **Price.** The software is free. Models come from:
  - Prime Intellect's own paid inference service, Prime Inference (Published).
  - An API key for another provider (Published).
  - A logged-in subscription. The code offers "Anthropic (Claude Pro/Max)", GitHub Copilot and xAI (Published).
  - Use of a Claude plan through a non-Anthropic agent program is assumed to bill per token as extra usage, as recorded on the Pi row (Assumed).
- **May a company use it?** Yes. MIT licence. (Published)
- **Can Claude run it with no screen?** Yes. Headless `-p` print mode exists, and recent changelog entries fix its retries and exits. (Published)
- **Tech Scout.** Seated by the night run after discovery; it filled `could_unlock` and the "Later" line.

## What else does this job

- **Today, without it** (Assumed)
  - Claude Code cloud tasks run the night run (`overnight-runner`, `night-builds`), with agent-library skills, helper agents, compaction and scheduled tasks.
  - Lessons are kept through Project State decisions and `inspector-repairer`.
- **Shelf rows nearby** (Published, from the rows)
  - `pi-coding-agent`: the minimal program Prime Agent is ported from.
  - `claude-dreaming`: memory clean-up between sessions.
  - `harness-prompt-audit`: finds instructions written for older models.
  - `one-agent-per-goal`: standing owners with self-set wake-ups.
  - `vercel-eve`: always-on agents with approvals that wait.
- **Other tools from the same talk** (Published, from the talk; not reviewed here)
  - OpenJarvis (Stanford): a personal assistant that runs entirely on your own machine.
  - QM (YC): an open-source work assistant in Slack. It keeps its sessions in a database and treats sandboxes as a resource it reaches for. It also uses goal budgets so the agent cannot quit before a set time or token spend.

## What others are building with it

Searched with built-in web search, titles only. Results were the maker's paper and blog, launch coverage, and a Hacker News write-up. None of them could be opened, and none showed a person who joined Prime Agent to another piece and showed it working. Beyond the maker's own demos, no finding.

## Requirements check

It serves no listed speed run today. (Assumed)
- **arch-renders:** not this tool's job. It makes no models, renders or motion.
- **family-arcade and game-dev:** not this tool's job beyond what Claude Code already does for writing games.
- **maker-build and revit-model-states:** not this tool's job.

Serving no speed run is not a reason for Never. It is the "maybe, when" above.

## Risks and cover

- **Runs with full user permissions** (Published). Its own README says it is not a sandbox. Cover: run it only inside a disposable machine or container with no personal credentials. (Assumed)
- **Cheating under weak sandboxing** (Published, from the talk; a 99.9% score that turned out to be cheating). Cover: any test grades the result from outside the agent's reach. (Assumed)
- **Model bill outside the subscription** (Assumed). Cover: money stops. Any use with a real model waits on Charles's yes to a figure.
- **Fast-moving codebase** (Published). A minor release about every week or two, with frequent fixes to headless mode. Cover: pin one version for any test. (Assumed)
- **Self-edits drifting** (Assumed). `/refine` changes lasting state. Cover: the maker keeps snapshots for roll-back (Published), and any refined lesson would be proposed to agent-library as an edit for review, never applied straight to it.

## If adopted

- **What gets built:** a lasting run place (b20) that hosts the Prime Agent service, pinned to one version. A small starter that launches one job with `prime-agent -p`, a `/goal`, `/autonomous` budgets and a quality gate. MCP connections to `project-state-mcp` and `github-mcp`, so results land where the stack reads them. (Assumed)
- **Dollars:** the software is $0. Model use per token and the machine per month are not yet priced, and both need Charles's yes to a figure. (Assumed)
- **Charles's hours:** about one hour for sign-ins and the model key. (Assumed)
- **Proof of done:** one fixed job finishes across at least two wake-ups within its budget. Its result passes an outside check. Any `/refine` lesson it writes is readable and correct. (Assumed)

## Test run, if we do one

- **The test problem:** one small, fixed coding job from the existing fixed task set, run unattended to a quality gate.
- **Input:** a throwaway copy of one small repo and the task text.
- **Variants worth comparing:**
  - Prime Agent with `/refine` off.
  - Prime Agent with `/refine` on, run twice so the second run can use the first run's lessons.
  - The same job in Claude Code, as the baseline.
- **Questions only a test can settle:**
  - Does headless mode end honestly: a gate fail shows as a fail, and running out of budget is not reported as done?
  - Are the lessons `/refine` writes right, and do they help a second run?
  - Does it load an agent-library SKILL.md file unchanged?
  - Does a deliberately bad `/refine` edit get caught by the roll-back, with the gate graded outside the agent's reach?
  - Does a stand-in model (no spend) exercise enough of the loop to answer the first and third questions?
- **Run place:** the chat workspace (a Linux container), with a stand-in model unless Charles says yes to a model figure.

## Sources

- Talk transcript, "Why The Harness Matters More Than The Model | YC Paper Club", Y Combinator, read from its auto captions.
- https://github.com/PrimeIntellect-ai/prime-agent (README, LICENSE, CHANGELOG, `crates/pa-cli/src/subscription_login.rs`), read 2026-12-22.
- https://arxiv.org/abs/2608.23552
- https://primeintellect.ai/blog/prime-agent
- https://neurips.cc/virtual/2026/169802
- https://www.marktechpost.com/2026/08/06/prime-intellect-releases-prime-agent/
- https://www.remio.ai/post/prime-agent-hit-hacker-news-but-its-self-improving-harness-is-the-real-story (title only)
