---
title: "Every Session Starts Briefed - Context as Code (10X)"
type: discovery-brief
discovered: 2026-12-08
tools: [context-as-code]
brief_url: ""
draft: false
mode: unattended
---

# Every Session Starts Briefed - Context as Code (10X)

Discovery Brief · 2026-12-08 · unattended first look

Judged as a way to keep agent build sessions on plan: typed plan documents kept apart from code, a context packet handed to every agent at session start, and a validator that checks the plan documents against rules, compared with how the harness briefs its own build sessions today. Read from the talk's transcript only ("$75M founder reveals his Agentic Engineering setup", David Ondrej's podcast with Alex Lieberman, co-founder of Morning Brew and 10X, and Dan, 10X's director of engineering). A YouTube video read from its transcript; speakers are quoted briefly and by name.

Evidence marks: **Published** = from the talk's transcript or a source checked today. **Assumed** = our judgment. **Inferred** = Claude's own answer to a use-case question, given unattended. Nothing here is Tested.

## What it is

**Context as code** is a working method, not a product you can get. 10X (a firm that helps large companies adopt AI) runs every engineering project from two kinds of repo. *Published.*

- **A project-management repo, separate from the code repos.** It holds typed markdown "artifacts", each with metadata at the top so an agent can find and parse it. The demo repo has 6 **epics** (what is being built and its milestones), 20 **specs** (detailed technical documents, "ticket by ticket how we're going to build the thing") and 35 **docs**, among them **conventions** files (prefix `con`) that index the coding rules. A running log is written back after any significant work. *Published.*
- **A command-line tool (CLI)** that reports all of this in two modes: `10x context` for a human (counts, version) and for an agent (every artifact, the architecture, the conventions, the recent log). `10x skills status` shows the team's shared skills, one per artifact type, so an agent knows how to write each kind. *Published.*
- **A session-start hook** (a script the agent tool runs automatically when a session opens) hands every agent session at 10X that context packet. Dan calls it "benevolent prompt injection": the agent "should start as like a senior engineer on the project". *Published.*
- **A validator.** `10x validate` checks every artifact against "a really long rule set" that follows the team's steps from customer requirement to landed pull request. The demo catches a project marked complete while some of its tasks were still under review. *Published.*
- **Long unattended runs.** Dan says he can spend about four hours on plans and architecture documents, start the run, "go to bed and wake up" to the work done, with tickets moved in Linear (an issue tracker) and the record written back to the repo. *Published* (his claim; not shown end to end).

The talk also shows a "content machine" for writing social posts (an idea finder over the last week of work tools, interviewer personas as skills, a scoring council with a 9-out-of-10 gate, a lessons file re-read before each write). That is a writing pipeline, not the engineering setup this brief judges, and it gets no row here. *Published / Assumed.*

## Verdict by tool

| Tool | Verdict | Come back when |
|---|---|---|
| Context as code (10X's plans repo, context hook and validator) | Shelf | maybe, when the ontology-guardrails check runs at one point where plans are written (Project State plan writes or the night run's pick): add 10X-style cross-record rules there and read a month of what they flag |

The start packet largely overlaps today's stack (chat-protocol plus Project State start reads), so it is a Shelf with a "maybe, when…" under the lab's verdict rule, not a test-run trigger. Not Never: 10X's own CLI is not public (asked about open-sourcing it, the speakers called it "an open discussion"), but the method is plain files, a start hook and a rules script, all of which Claude can build and run with no screen. *Published / Assumed.*

## Where it fits

**Harness:** s02 (pick lane: "each session starts knowing nothing about past builds or what the harness can do"), s04 (plan pieces), s07 (check), s11 (lessons kept); b02 (standard project folder), b06 (planner, builder, checker), b16 (one skill per tool pack: here one skill per artifact type), b17 (rubric per domain: the validator's rule set). *Assumed.*

**Stack parts, by id:** build-chats, da-chats, chats, shelf, project-state, night-builds, overnight-runner, checker, inspector, inspector-repairer, agent-library, chat-protocol. The context packet would feed build-chats and overnight-runner; the validator would stand beside checker and inspector-repairer. *Assumed.*

## What we could use it for

**Now** (Inferred):
- Read the harness's session start against the method: what a build session is handed today by instruction (the protocol and agent rules it is told to read, the brief, Project State) versus what a start hook would hand it automatically.
- Check open build briefs and shelved plans against a written rule set (a plan marked done with steps still open, a brief missing a section the completeness framework names) before a night build takes them.

**Later** (Inferred):
- A validator pass over Project State plans and drafts that catches "done but not really done". An earlier count of 28 draft briefs never shelved, mostly "prove it live" follow-ups nothing runs, is the first countable rule set (a count from records, not a test of this method).
- One build lane starts from a packet built from records the harness already keeps (chat-protocol rules, the plan, open decisions and lessons from project-state) instead of reading them one by one.

**Cannot:**
- Use 10X's CLI or rule set: neither is published. *Published.*

## What we checked

| Fact | Finding | Mark |
|---|---|---|
| Maker | 10X (10x.co), an AI adoption firm for large companies; co-founder Alex Lieberman, director of engineering Dan | Published |
| Source | Podcast on David Ondrej's channel, transcript fetched 2026-08-27; read from the transcript only | Published |
| Availability | Internal; open-sourcing "an open discussion" at recording | Published |
| Price | None to buy; the method is files, a hook and a script | Assumed |
| Runs with no screen | The demo is a command-line tool and an agent session hook | Published |
| Maker's site | 10x.co unreachable through fetch today | — |
| New or unproven | One team's internal setup, shown in one demo; no public users or repo | Published |
| Tech Scout | Seated 2026-12-08 night: `could_unlock`, the Later line and the split "come back when" are from the seat | — |

## What else does this job

- **The harness today:** chats read the chat protocol and agent rules at the start by instruction, not by hook; build briefs and the shelf hold plans apart from code; Project State holds decisions and notes; the Inspector compares built work against the rules weekly. *Assumed* (from the stack briefing and skill names, read today).
- **Ontology guardrails** (on the shelf): a cheap script that refuses agent records breaking the shape, the same idea as 10X's validator, already tested on the shelf rows. *Published* (shelf row).
- **12 Factor Factories** (on the shelf): checks the agent cannot argue with, before a human looks. *Published* (shelf row).
- **Factory Workstreams** (on the shelf): a shared folder of plans as the source of truth for long agent work. *Published* (shelf row).
- **A public "10x" skill** (github.com/z3z1ma/10x, a different maker with the same name, no tie to the firm shown): a `.10x/` folder of decisions, specs, tickets, evidence and knowledge, loaded at every conversation start. *Published.*

## What others are building with it

- David Ondrej (the host), in the talk: one repo per business function (hiring, brand deals, videos), everyone working in Claude Code or Codex so the work lands as markdown and skills any teammate's agent can load. Described as a working habit; not shown on screen. *Published.*
- openclawdatabase.com writeup of the same talk (2026-08-20): keeps the structure (a process layer in git, a personal layer on disk, persona skills, a numeric gate, a lessons file) as the reusable part. A summary, not a build of its own. *Published.*
- z3z1ma/10x (date not checked): the same records-folder-plus-start-load pattern packaged as one always-on skill. *Published*; not shown working.

## Requirements check

- **family-arcade, game-dev:** serves the builds behind them, not the games: a briefed session drifts less on a long night build. *Assumed.*
- **arch-renders:** not this tool's job. *Assumed.*
- It mostly overlaps what the harness has (briefs, shelf, Project State, Inspector). What is new is the automatic start hook, typed artifact types with one skill each, and a validator over plans rather than code. That makes it a Shelf with a "maybe, when…". *Assumed.*

## Risks and cover

- **Packet bloat:** a context packet on every session spends usage on every start. Cover: an agent-mode packet that lists paths and counts and loads full files only on demand, as the demo's agent mode does. *Assumed.*
- **A second rules book:** a validator rule set can drift from the charter and protocol it copies. Cover: generate the rules from the existing files, not a new copy. *Assumed.*
- **Plans trusted over code:** the speakers rank plans above code; Dan himself says deep engineering judgment still matters and AI "amplifies" bad habits. Cover: keep the checker on the built code too. *Published / Assumed.*

## If adopted

- **What gets built:** 10X-style cross-record rules added to the ontology-guardrails check where plans are written; later, a start hook for one build lane that prints a short packet (open brief, conventions index, recent log).
- **Dollars:** none beyond usage.
- **Your hours:** none to build; reading the first month's flagged plans.
- **Proof of done:** a month in which the check flags at least one plan or brief whose status contradicts its own parts before a build or chat trusts it.

All *Assumed*.

## Test run, if we do one

- **Test problem:** does a cross-record rule set catch plans that are "done but not really done" that today's reads miss, and does an automatic start packet beat today's read-at-start rules?
- **Input:** Project State plans and drafts; agent-library's `AGENT.md`, build skills and open Build Briefs.
- **Variants:** a validator pass alone over plans and briefs; today's instruction-only start; a start hook with a short packet.
- **Questions only a test can settle:** how many mismatches the rules find; what a start packet costs per session against what it saves.
- **Run place:** the chat workspace (reading records and running a script over them).

## Sources

- Talk transcript: "$75M founder reveals his Agentic Engineering setup", David Ondrej with Alex Lieberman and Dan (10X), https://www.youtube.com/watch?v=QBfXiWvM0qc
- https://openclawdatabase.com/news/videos/2026-08-20-context-as-code-content-machine/ (read 2026-12-08)
- https://raw.githubusercontent.com/z3z1ma/10x/main/SKILL.md (read 2026-12-08)
- https://10x.co (unreachable 2026-12-08)
- Shelf rows ontology-guardrails, anti-slop-factory-practices, factory-workstreams (read 2026-12-08); cbrain `docs/advisor/stack-briefing.md` (generated 2026-12-07, read 2026-12-08)
