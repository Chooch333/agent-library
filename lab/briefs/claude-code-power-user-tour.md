---
title: "Night Build Loops and Checks - Claude Code Power-User Tour (Gui Ferreira, NDC Oslo 2026)"
type: discovery-brief
discovered: 2026-12-22
tools: [claude-code-power-user-tour]
brief_url: ""
draft: false
mode: unattended
---

# Night Build Loops and Checks - Claude Code Power-User Tour
**Discovery Brief · 2026-12-22 · unattended**

## What it is
A conference talk, "What Claude Code Can Do That You Haven't Tried" (Gui Ferreira, NDC Oslo 2026). It is a quick tour of about 40 lesser-used Claude Code commands, settings and habits. The speaker says he is not linked to Anthropic. Claude Code is Anthropic's coding agent. It runs in a terminal, an editor, the desktop app or cloud sessions. Published (transcript).

The tech judged here is the set of features the talk teaches, in four groups. This review judges them for what the stack's own Claude Code sessions do, both unattended (night builds, the daily routines) and in build chats. Inferred.

1. **Set up once.** `/import` brings settings over from other coding agents. A short CLAUDE.md: the speaker cites an ETH Zurich study that found long instruction files cost about 3% in success and about 20% more spend. `@path` imports pull one file into another instead of copying it. `.claude/rules/` holds rules for one language or file type. `CLAUDE.local.md` holds personal notes kept out of git. A user-level CLAUDE.md applies to every project. `/doctor` now checks CLAUDE.md for duplicates and for lines that belong in a skill. `permissions.deny` in `.claude/settings.json` blocks files and commands Claude must never read or run. A custom status line shows the model, branch and how full the context is. Published (transcript); study existence Published (arXiv 2602.11988, InfoQ, titles seen today).
2. **Daily habits.** Ctrl+G opens a plan in your editor so you can change it by hand. "Interview me" pushes Claude to ask its questions before it plans. `/rewind` (double Esc) goes back instead of piling corrections on top. `/model` and effort levels; "ultrathink" gives one prompt the highest effort. Ctrl+S puts a half-written prompt aside. `/btw` asks a side question without filling the context. `/status` and `/context` show cost and what loads on start. Run `/compact` yourself instead of waiting for it. `/memory` audits what Claude remembered and moves keepers into CLAUDE.md. `!` runs a shell command with no reasoning. `/diff` shows changes in a side pane. Remote control works from the phone, and `/voice` takes speech. Screenshots can be pasted in. Git worktrees, plus `/color` and `/rename`, keep parallel work apart. **`/goal` sets a target and a way to check it, and Claude loops until the check passes.** `/focus` hides in-between messages. `claude agents` gives one view of many sessions. Published (transcript); `/goal`, agent view and focus mode Published (Anthropic changelog and docs page titles seen today).
3. **Platform layer.** Hooks run your tests or linter after each edit or at the end, as a fixed command instead of an instruction Claude may skip. Skills are folders that can carry scripts, not just a SKILL.md. Built-in skills include `/simplify`, `/batch` (splits a big change across parallel agents) and `/loop` (repeats a check on a timer, such as "is it deployed yet"). A project `.mcp.json` lists the tool connections a team shares. Headless runs (`claude -p "<prompt>"`) put Claude inside scripts and pipes. Published (transcript); `/simplify` and `/batch` Published (search titles).
4. **Beyond code.** A markdown notes vault that Claude reads and writes. A skill that pulls run data each day plus a weekly planning skill. Sorting a downloads folder. Writing a quarterly review from past sessions. `/insights` reports how you use Claude Code. Published (transcript).

This review was read from the video's transcript, not the video. The automatic captions mishear the name ("Cloud", "Clojure") and probably heard "/batch" as "/patch". Commands are given here as the docs name them.

## Verdict by tool
| Tool | Verdict | Come back when |
|---|---|---|
| Claude Code power-user features (tour) | **Shelf** | Test run: one queued night build run in a cloud session under `/goal` with a written stop condition, and a Stop hook that runs the checker's commands, beside the same build run the usual way. |

Most of the tour is desk habits for someone at a keyboard. Three features could change how unattended runs work: `/goal`, hooks, and `permissions.deny`. Whether they behave the same in a cloud or headless session is the open question, and only a test settles it. Assumed.

## Where it fits
**Harness.** Step s10 (iterate alone): `/goal` is a built-in loop that builds and checks with its own stop rule. Step s07 (check on screen): hooks run checks as fixed commands, so a passing grade does not rest on Claude grading itself. Step s04 (plan pieces): Ctrl+G, "interview me" and `/rewind`. Step s02 (pick lane): a lean CLAUDE.md, `@` imports and `.claude/rules/` shrink what each session reads at start. Blocks: b06 (planner, builder, checker), b19 (pre-approved command lists, which `permissions.deny` and hooks are halves of), b05 (secrets: keep keys out of Claude's reads), b02 (standard project folder: `.claude/rules/`, `.mcp.json`). Assumed.

**Stack parts, by briefing id.**
- **overnight-runner, night-builds and checker:** `/goal` plus a Stop or PostToolUse hook could take over part of the checker's work as a fixed command. Assumed.
- **build-chats:** Ctrl+G, `/rewind`, `/btw`, `/diff`, worktrees with `/color` and `/rename`, and `claude agents` are desk features for this part only. Assumed.
- **stack-repairer and stack-inspector:** `/loop` duplicates the stack-inspector's 15-minute watch for the one-off "wait for the deploy" case inside a build. Assumed.
- **chat-protocol and agent-library:** the lean-CLAUDE.md rules and `/doctor`'s CLAUDE.md check apply to the startup reads every session does. Assumed.
- **collector, post-reader, video-reader and stack-advisor:** `/context` on an empty session and `/insights` measure what each cloud task loads. This joins the `agent-usage-habits` row. Assumed.
- Remote control already has its own row (`claude-code-remote-control`). Assumed.

## What we could use it for
**Now (Inferred).**
- Run `/context` once in an empty cloud session for each daily task to see what skills and connections load before work starts.
- Put a `permissions.deny` list in the settings of any repo a session works in that holds keys or env files.
- Run `/doctor`'s CLAUDE.md review over the protocol files sessions read at start.

None of these needs a build. All are cheap reads or one-line settings, but each still needs a person or a build chat to apply it. Assumed.

**Later.** Hooks are the run point three shelf rows wait on (agent-event-ledger, ontology-guardrails, context-as-code). Once the test run shows they fire on connector tool calls in a cloud session, overnight-runner and night-builds could refuse a badly shaped Project State or rd-lab record before it lands and log one event per tool call for inspector to read weekly. The same hooks could make the expert seats in overnight-runner and expert-ce truly read-only by refusing write tools to seat helpers, which standard-agents now leaves to the prompt. That needs a hook to tell a helper's call from the lead session's (b19, b06, s07). For visual work, a `/goal` stop condition also needs a look step (b08), not tests alone. Inferred.

**Cannot.** `/voice`, themes, Ctrl+G, Ctrl+S, `/color`, `/focus` and agent view are screen and keyboard features. They do nothing for unattended runs. Assumed.

## What we checked
- **Ground facts.** Claude Code is Anthropic's product. It comes with the Claude subscription the stack already pays (claude-subscription), and business use is under Anthropic's commercial terms. Published (stack briefing; Anthropic product pages, titles).
- **Runs with no screen:** yes. Headless `claude -p` and cloud sessions; the stack already runs about 14 parts as Claude Code cloud tasks. Published (stack briefing).
- **Version.** Version 2.1.339 was in use on 2026-12-08 (our own `claude-code-remote-control` report); today's version was not checked. Agent view shipped as a beta on 2026-05-11. `/goal` has its own changelog entry and docs page. Published (changelog and docs titles seen today).
- **Age of the material.** The talk is from NDC Oslo 2026. The speaker counted 104 built-in slash commands "on Friday" and said the list changes faster than anyone can keep up. It is one snapshot, and some names may have changed since. This is the one note on age.
- **Reading done.** The full transcript from world-graph, and nine web searches (results gave titles and links only; no page was opened because TinyFish was off tonight and no fetch tool was available). Our shelf, briefs, speed-run list, stack briefing, and Project State total-harness plans (one queued build, nine drafts, none on these features).
- **Already in use?** A code search of agent-library found no `/goal`, no `claude -p` and no PostToolUse or Stop hook in any skill. Published (search today).
- **Tech Scout** was seated by the night run after discovery and filled `could_unlock` and "Later".

## What else does this job
- **The checker** (`checker`) already checks inside builds; the Inspector and Repairer do it weekly.
- **The night run's own loop** (skills/night-run) already does build, check and revise, written as skill steps rather than `/goal`.
- **The stack-inspector** already watches deploys every 15 minutes (vs `/loop`).
- **The protocol's start reads** do what CLAUDE.md does.
- **The `agent-usage-habits` and `context-as-code` rows** already cover lean start packets and loading only needed skills.
- **Claude without these features:** follows the same rules as written instructions it may skip. The talk's main point is that hooks make them commands. Assumed.

## What others are building with it
Searched; no finding meets the bar. Results showed people writing about `/goal` with routines, `/goal` with `/loop`, and `/btw`. Only titles were visible and no page could be opened, so no claim of a working build is recorded here.

## Requirements check
- **arch-renders:** not this tool's job. It is how build sessions work, not a render step. Conceptual path only: `/goal` with a stop condition ("three stills rendered and the overlay check passes") could run a render build loop overnight. Assumed.
- **family-arcade and game-dev:** a conceptual path. `/goal` with "the game loads and the smoke test passes" as its stop condition fits the "make it look like a real game" loop. A hook running the build after each edit gives fast feedback. Assumed.
- **maker-build and revit-model-states:** not this tool's job. Assumed.

None of these makes the tour a speed-run tool. Its value is in how the build machine runs.

## Risks and cover
- **`/goal` loops can eat the weekly usage pool.** Cover: a turn or time cap in the stop condition, and run it only on one queued build at first. Assumed.
- **Hooks run shell commands with the session's access.** Cover: keep hook scripts in the repo, readable, with the same deny list. Assumed.
- **Interactive-only features may not exist in cloud or headless sessions.** Cover: the test run checks `/goal` and hooks there first. Assumed.
- **Focus mode has open bug reports about hiding final answers.** Cover: don't rely on it for reading results. Published (issue titles seen today).
- **Speech-to-text errors in the transcript** (command names misheard). Cover: names checked against docs titles, and "/patch" read as `/batch`. Assumed.

## If adopted
- **What gets built:**
  - A Stop hook (or PostToolUse hook) in the night-build session settings that runs the checker's commands and feeds failures back before the session calls the work done.
  - A "stop condition" line in build briefs that `/goal` can use.
  - A `permissions.deny` list in the settings of repos that hold keys.
  - One `/doctor` and `/context` pass over the startup reads.
- **Dollars:** $0 (already in the subscription).
- **Your hours:** about one, reading the result.
- **Proof of done:** one night build whose log shows `/goal`'s check passing, the hook's command output, and no read of a denied file.

## Test run, if we do one
- **The problem:** does `/goal` plus a Stop hook finish a queued night build with fewer checker rounds and no false "done", in a cloud session?
- **Input:** one small queued brief from the shelf, with a stop condition you can test (for example "the smoke tests pass and the page returns 200").
- **Variants:** (a) the usual night-run loop; (b) `/goal` with the stop condition; (c) (b) plus a Stop hook running the checks.
- **Questions only a test can settle:**
  - Are `/goal` and hooks available in cloud and headless sessions?
  - Does the goal's checker stop on a real pass, or end early?
  - How much of the usage pool does each variant take?
  - Does `permissions.deny` block a read of `.env` in a cloud session?
  - Do hooks fire on connector (MCP) tool calls in a cloud session, and can a hook tell a helper's call from the lead session's?
  - For visual work, does the stop condition include a look step, not tests alone? A Stop hook that keeps refusing "done" needs the same turn cap as `/goal`.
- **Run place:** the chat workspace (a Claude Code cloud session).

## Sources
- Transcript: "What Claude Code Can Do That You Haven't Tried - Gui Ferreira - NDC Oslo 2026", NDC Conferences, https://www.youtube.com/watch?v=P3TCZ2xrvbo (read 2026-12-22)
- NDC Oslo agenda entry: https://ndcoslo.com/agenda/what-claude-code-can-do-that-you-haven-t-tried/ab53f3a28164
- Goal command docs: https://code.claude.com/docs/en/goal
- Goal command changelog entry: https://claude.com/changelog/claude-code-goal-command
- Agent view docs: https://code.claude.com/docs/en/agent-view
- Agent view changelog (beta, 2026-05-11): https://claude.com/changelog/claude-code-agent-view
- Commands reference: https://code.claude.com/docs/en/commands
- Context-file study: https://arxiv.org/html/2602.11988
- Context-file study coverage: https://infoq.com/news/2026/03/agents-context-file-value-review/
- Routines in Claude Code: https://claude.com/resources/articles/introducing-routines-in-claude-code
- Our own records: lab/shelf/claude-code-remote-control.md, lab/shelf/agent-usage-habits.md, lab/shelf/context-as-code.md, lab/shelf/claude-changelog.md
