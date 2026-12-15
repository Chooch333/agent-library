---
title: "Agents That Wake on Events and Hand Work On - Zeta"
type: discovery-brief
discovered: 2026-12-15
tools: [zeta]
brief_url: ""
draft: false
mode: unattended
---

# Agents That Wake on Events and Hand Work On - Zeta

Discovery Brief · 2026-12-15 · unattended first look

Judged for the harness's own unattended agents: the readers, checkers and night jobs that run on timers today. The question is whether a small runtime could wake an agent when something happens, check every handoff between agents, and keep an exact record of what each model call saw. Read from the talk's transcript ("Agent Frameworks Considered Harmful", AI Engineer channel), not watched. The speaker is quoted briefly and by name.

Evidence marks: **Published** = from the talk's transcript or another source checked today. **Assumed** = our judgment. **Inferred** = Claude's own answer to a use-case question, given unattended. Nothing here is Tested.

## What it is

Rémi Louf, CEO of .txt (the company behind the Outlines structured-output library), took two weeks to build the morning briefing he wanted waiting with his coffee. The result is **Zeta**, an open-source runtime (the program that starts, feeds and records agents). He says it is not a product and the company does not intend to sell it: "you can steal the code". *Published.*

How it works, *Published* (transcript and the repo's docs):

- **An agent is one Markdown file.** The top of the file lists the events it accepts, the tools it may use and the events it may send. The body is the prompt.
- **Events wake agents.** An event is a saved record that something happened: a new file, a chat message, a scheduled time, another agent finishing. Agents subscribe to events, so nobody draws or maintains a flow chart. "All you need is events."
- **Handoffs are checked.** Each event type has a written shape (a JSON schema). A result that does not fit the shape is not passed on.
- **One log that only grows.** Every event is kept and points to the event that caused it, so a result can be traced back to its start.
- **Exact prompt records.** Each piece of a prompt (instructions, skill, tool list, message) is stored under a fingerprint of its content. You can compare two runs piece by piece, or rebuild an old request, check that it matches the original, and send it to a different model.

Louf says the runtime grew out of failures in his first week. A brief posted twice led to a proper queue that counts attempts. A lost voice note led to the log. A prompt edit he could not trace led to the fingerprinted prompts. His summary is that the hard parts are "good old engineering problems".

## Verdict by tool

| Tool | Verdict | Come back when |
|---|---|---|
| Zeta (open-source agent runtime) | Shelf | block 11 has an always-on machine with an open model, or a background job must keep its files off outside services; then the two-agent test run below |

Not Never. The licence is open, it runs from a command line with no screen, and nothing found makes it unsafe by nature. *Published / Assumed.*

## Where it fits

**Harness:** s10 (iterate alone: event wake-ups and schedules), s03 (you react: an agent can send a phone alert and wait for a reply event), s07 (check: compare and replay prompts), s11 (deliver and record). Blocks: b03 (wake-up set), b04 (stop inbox with phone alert), b06 (planner, builder, checker as separate agents with checked handoffs), b11 (local model server: it accepts a local model address), b15 (health check). *Assumed.*

**Stack parts, by id** (*Assumed*):
- **Would stand beside:** overnight-runner, night-builds, collector, video-reader and post-reader. These are agent jobs started by a clock.
- **Could feed it events:** email-watcher, yt-relay, shared-posts, stack-inspector.
- **Overlaps:** project-state, which already holds runs, plans and decisions. A second log would compete with it.
- **Would read its records:** checker, inspector, rd-lab.

It would replace nothing today. It is a possible way to build b03 and part of b04.

## What we could use it for

**Now** (Inferred):
- Borrow the handoff rule without the tool: each unattended job declares what it accepts and what it returns, and a script refuses a result of the wrong shape before the next job reads it.
- Borrow the prompt fingerprint: save which version of each skill, brief and instruction a night job loaded, so a bad result can be traced to the one piece that changed.

**Later** (Inferred; Tech Scout): nothing of its own yet. Its main ideas are already on the shelf in forms that fit the stack better: `dbos` for a job that waits and resumes, `agent-event-ledger` for the record and replay, `ontology-guardrails` for refusing a badly shaped handoff, and `vercel-eve` or `zapier-next-gen-zaps` for the event or phone answer that wakes a job.
- **Where it could still matter:** if block 11 gives the stack an always-on machine with an open model, Zeta is one way to run small background agents there: a file dropped in a folder wakes a reader, its checked result wakes a filer, and neither the file nor the prompt leaves the machine (b11, s10, b03). It would stand beside the agent and workflow add-ons `ods` lists and the hosted `vercel-eve` route. All three stay on the picture, and this one needs R&D. First: block 11 has a machine, the test run below passes, and a side-by-side shows Zeta does the job better than the `ods` add-ons.
- **Worth carrying to another row now:** its fingerprinted prompt fills a gap in `agent-event-ledger`. If each night step also recorded the exact version of every skill, brief and instruction it loaded, a bad result could be traced to the piece that changed, with no new runtime.

**Cannot:**
- Run on the Claude subscription as it comes. Its documented model routes are a Codex login or an address that speaks the OpenAI chat format. Claude would need a custom model provider written for it. *Published / Assumed.*
- Record what happens inside a Claude Code or chat session. It records only the model calls it makes itself. *Assumed.*
- Make a well-shaped answer a right one. The shape check catches a malformed handoff, not a poor decision. *Assumed.*
- Make a replay give the same answer. It proves the request was the same; the model may still answer differently. *Published / Assumed.*

## What we checked

| Fact | Finding | Mark |
|---|---|---|
| Maker | Rémi Louf, CEO of .txt (a 15-person company, by his account). The repo is under his own name | Published |
| Age and standing | A preview with 135 stars and 10 forks. A 2026-04-17 post by Louf describes a runtime of the same shape, then called Turbo. The same project under an earlier name is our reading | Published / Assumed |
| Version | Not established: the package page did not load for the fetch tool | — |
| Activity | Newest commits on the page read today are dated 2026-08-14. 15 open issues, all opened in August 2026 | Published |
| Licence | Apache-2.0; company use is allowed | Published |
| Price | $0 for the code. Model use is extra, through a Codex login or your own model address | Published |
| Runs with no screen | Yes: a command-line install (Python 3.11+). One command clears waiting work and exits; another stays on | Published |
| Models | Codex by default, or any OpenAI-style address, including a local one. Custom model providers can be written in Python | Published |
| Connectors | Folder watch, Slack, Telegram and Pushover (phone alerts) | Published |
| Maker's own use | Louf says about 20 agents ran inside .txt after a month, some written by non-technical staff, and that he moved his own work to open models | Published |
| Reading | Full transcript; 12 pages requested, 11 read; one repo settings file; built-in web search used three times | — |
| Tech Scout | Seated by the night session's first look (Expert Desk, mode B); Later written; `could_unlock` left empty because other shelf rows already cover what it would open | Inferred |

## What else does this job

- **What Claude does today:** timed cloud sessions and timers start the stack's agents, git and project-state hold the record, and each skill describes its own handoff in words. Nothing checks a handoff's shape in one common place, and the exact prompt is not kept. *Assumed.*
- **`vercel-eve` (shelf):** also makes an agent a folder of files, with approvals that wait and a trace of each call. It is the hosted route. Zeta keeps everything in one local database file and is stronger on exact prompt replay. *Published* (our shelf) / *Assumed.*
- **`dbos` (shelf):** resumes plain code steps after a crash. It does not route work between agents or store prompts. *Published* (our shelf) / *Assumed.*
- **`agent-event-ledger` (shelf):** the same log-first idea as a technique. Zeta is a working example of it, as is ActiveGraph, named in that brief. *Published* (our shelf) / *Assumed.*
- **`zapier-next-gen-zaps` (shelf):** hosted event triggers from outside apps, without the prompt record. *Published* (our shelf) / *Assumed.*

## What others are building with it

Searched; nothing found from anyone outside the maker who has joined Zeta to something else.

## Requirements check

No listed speed run needs it. arch-renders, family-arcade, game-dev, maker-build and revit-model-states are about making things, not running background agents. **Not this tool's job** for each. *Assumed.*

## Risks and cover

- **Leaving out the tools line grants every tool**, including the one that runs shell commands. Cover: list tools in every agent file, and have a script refuse a file without the line. *Published / Assumed.*
- **A failed run can look like a success.** An open bug (issue 30) says the run command reports success when an attempt fails. Cover: read the attempts list, not the exit code. *Published / Assumed.*
- **Upgrades can drop old records.** The current release does not open state saved by earlier previews. Cover: pin one version and keep project-state as the lasting record. *Published / Assumed.*
- **No commits seen since 2026-08-14.** Cover: treat it as code to learn from or copy, as Louf invites, not a service to lean on. *Published / Assumed.*
- **The default model route sends prompts, and any file contents the tools read, to OpenAI.** Cover: use a local address, or keep private files out of its folder. *Published / Assumed.*
- **Shell commands are not retried after an unclear failure, and a phone alert can arrive twice.** Cover: keep outside effects in small steps that are safe to repeat. *Published / Assumed.*

## If adopted

- **What gets built:** one small event-driven job beside the stack (for example, a new file wakes a reader, and its checked result wakes a filer), an always-on place to run it, and a step that copies its results into project-state.
- **Dollars:** $0 for the code. Model use depends on the route chosen. Hosting is $0 on a computer already on; a rented always-on machine would be a separate money question.
- **Your hours:** under one, for a model sign-in if Codex is used and a phone-alert sign-in if wanted.
- **Proof of done:** a dropped file leads to a filed result with no chat open, a malformed handoff is refused and visible, and the result traces back to the exact prompt.

All *Assumed.*

## Test run, if we do one

- **Test problem:** can two small agents hand work to each other through checked events, survive a hard kill, and leave a record good enough to replay?
- **Input:** a folder with three short text files, two agent files (a reader and a filer), one event shape, and a stand-in model served from a local address that returns fixed answers.
- **Variants:** a correct handoff vs a malformed one; a kill before vs after the first agent's write; a replay of the same prompt vs a comparison after one edited instruction.
- **Questions only a test can settle:** whether a refused handoff is easy to see; whether a kill repeats a write; how fast the database grows per run; whether the install works cleanly today; whether the run-once mode fits a timer.
- **Run place:** the chat workspace (local files and a stand-in model; no sign-in, no money).

## Sources

- Talk transcript: "Agent Frameworks Considered Harmful — Rémi Louf, .txt", AI Engineer, https://www.youtube.com/watch?v=KHudyx5wW3U (read 2026-12-15)
- https://ai.engineer/talks/KHudyx5wW3U-agent-frameworks-considered-harmful (the event's own write-up of the talk)
- https://www.thetypicalset.com/blog/your-agent-framework-is-a-chatbot (Louf, 2026-04-17)
- https://github.com/rlouf/zeta · its commits, issues and issue 30 · `docs/concepts.md`, `docs/demos/trace-replay.md`, `docs/python-providers.md`, `docs/native-cli.md`, `examples/executors`, `pyproject.toml`
- cbrain `docs/advisor/stack-briefing.md` (generated 2026-12-14), `concepts/harness-map.md`; agent-library `lab/README.md`, `lab/speed-run.md`, brief `agent-event-ledger`, shelf rows `agent-event-ledger`, `vercel-eve`, `dbos`, `zapier-next-gen-zaps`, `ontology-guardrails`, `context-as-code` (read 2026-12-15)
