---
title: "Agents That Learn Between Sessions - Claude Memory and Dreaming"
type: discovery-brief
discovered: 2026-12-12
tools: [claude-dreaming]
brief_url: ""
draft: false
mode: unattended
---

# Agents That Learn Between Sessions - Claude Memory and Dreaming

Discovery Brief · 2026-12-12 · unattended first look

Judged for the stack's own written memory (Project State lessons, notes and correction decisions, the night run's notes): whether a separate scheduled pass that reads many past sessions together, merges and dates what they learned, and proposes changes would keep that memory accurate. Read from the talk's transcript (an AI DevCon talk by Lamis, a member of technical staff on Anthropic's applied AI team, re-posted on a third-party YouTube channel; the name is spelled as the auto-captions give it); speakers are quoted briefly and by name.

Evidence marks: **Published** = from the talk's transcript or the maker's own pages, checked today. **Assumed** = our judgment. **Inferred** = Claude's own answer to a use-case question, given unattended. Nothing here is Tested.

## What it is

Two things: a technique the talk teaches, and Anthropic's hosted product that implements it.

**The technique.** The talk sums up a year of Anthropic's context engineering: a CLAUDE.md file read at the start of each session, memory tools the agent uses on its own, skills that load only when needed ("progressive disclosure"), and memory kept as plain markdown files the agent searches with ordinary file tools. *Published.* Scaling that memory to many agents needs four guards: **versioning** (every change kept, with who made it and from which session, so it can be rolled back); **concurrency** (the agent takes a hash of a memory before editing it and commits only if the hash is unchanged, otherwise it re-reads and retries); **permissions** (organisation-wide memory read-only, an agent's own scratch pad writable); and **portability** (a clean API so other surfaces can reach the memory). *Published.*

Then comes **dreaming.** Memory written during a session ("in band") has two limits: the agent splits its effort between the task and curating memory, and it cannot see patterns across sessions or across other agents. Dreaming is a second process that runs in batch with its own budget. An orchestrator hands transcripts to sub-agents, gathers the patterns they find, and proposes changes to the memory store, each with example transcripts and a count of how often the pattern appeared. A person then accepts or rejects each change. Lamis's analogy is a head teacher who reads every pupil's work, spots that everyone gets one topic wrong, and fixes the curriculum. *Published.*

**The product (Claude Managed Agents, Anthropic).** A *memory store* is a set of text files mounted as a folder in an agent's sandbox. Every change creates a fixed version (an audit trail with point-in-time recovery). Edits can carry a `content_sha256` precondition so they don't overwrite each other. A store can be attached read-only or read-write, several per session. *Published.* A *dream* is an asynchronous API job. It takes one memory store plus 1 to 100 past Managed Agents sessions, and optional instructions to steer it. It writes a new, reorganised store with duplicates merged, stale entries replaced and new insights surfaced, and it never changes the input store. Jobs take minutes to a few hours. *Published.* A Claude Cookbook recipe builds the same thing by hand: an analyzer agent per transcript, then one organizer agent, writing small linked files with an index. You choose the prompts, models and schedule. *Published.*

## Verdict by tool

| Tool | Verdict | Come back when |
|---|---|---|
| Claude memory and dreaming (technique, and the Managed Agents Dreams API) | Shelf | test run: a hand-built pass over a batch of the stack's own records (correction decisions, lessons, night notes) against one memory target, proposals only; the hosted Dreams API only once the sessions it would read run on Managed Agents, access is granted and there is a yes to its token cost |

Not Never: Claude can drive it by API and command line with no screen, commercial use is allowed, and nothing about it is unsafe. Its cost and the paid API are a Shelf question, not a Never fact. *Published / Assumed.*

## Where it fits

**Harness:** s02 (pick lane: "each session starts knowing nothing about past builds"), s04 (plan pieces: lessons carried between long builds), s11 (deliver: "lessons vanish with the session"); blocks b02 (standard project folder: memory as plain files), b06 (planner, builder, checker: a curator beside the checker), b15 (health check: stale or contradicted entries found on a schedule), b16 (one skill per tool pack: a repeat traced to the skill that should change). *Assumed.*

**Stack parts, by id:** project-state (the shared memory every chat reads and writes; its lessons, notes and correction decisions are what a pass would curate), expert-ce and inspector-repairer (the weekly folds that already apply fixes in agent-library), inspector (weekly comparison of what was built against the rules), overnight-runner and night-builds (their notes and night records would be the transcripts), build-chats, chats and chat-protocol (their session logs and start reads), agent-library (skills and experts' notebooks), auditor (already checks facts against their sources). *Assumed.*

## What we could use it for

**Now** (Inferred):
- Use the technique on the subscription, without the hosted API: a scheduled pass over a week of build-chat session logs and night-run notes that proposes merges, dated replacements and missing lessons for Project State lessons and repeated corrections (expert notebooks are already curated by the weekly expert review and the night fold). Each proposal carries the example sessions and a count. Proposals are filed labelled Inferred, never held as a queue for approval; one touching a written rule of the person's goes to him as a talk-first item, not a merge.
- Borrow the concurrency guard: wherever two runs can write the same note, write only if the note is unchanged since it was read. *Assumed* that the stack's writers don't all do this today.

**Later** (Inferred; Tech Scout):
- A correction that keeps coming back gets found and fixed at the source: a weekly dreaming pass over correction decisions, lessons, night notes and lens-notes in project-state proposes each repeat with its count and example sessions, naming the skill or rule that should change, and expert-ce or inspector-repairer applies it in agent-library through the folds they already run. agent-enablement's human-touches count then shows whether the repeat stopped. Joins s11, b16. First: a hand-built pass over one month of records, proposals only, scored against the corrections already known not to have landed. *Inferred.*
- Each session starts with a short, cleaned briefing instead of a long read: the same pass merges duplicate and stale project-state lessons into a smaller set of dated entries, which becomes the start packet context-as-code measured (about 2.4 KB against about 64 KB of start reading) for chats, build-chats and chat-protocol's start reads. Joins s02, b02. First: the cleaned set is tried on a few real session starts beside the full one, and no lesson that carries the person's own words is merged away. *Inferred.*
- Left out: the hosted Dreams API (it reads only Managed Agents session ids, and no part of the stack runs on Managed Agents); dreaming fed by grader scores (no per-session score exists yet; the step-in scorer's correction counts and agent-event-ledger's per-step record are the nearest inputs). *Inferred.*

**Cannot:**
- Point the hosted Dreams API at the stack's runs as they are. Its inputs must be Managed Agents session ids, and the stack's runs are Claude Code cloud tasks and claude.ai chats. *Published* (input type) / *Assumed* (our setup).
- Rewrite a curated store safely without review. A dream can harden a wrong pattern across every agent (the talk's own warning about organisation-wide memory). *Published / Assumed.*

Use-case answers (Inferred): (1) which use to judge for: curating the stack's own written memory from many sessions; (2) hosted API or by hand: the technique by hand first, on the subscription; (3) apply or propose: propose only, with evidence.

## What we checked

| Fact | Finding | Mark |
|---|---|---|
| Maker | Anthropic (Claude Platform, Managed Agents) | Published |
| Talk | Lamis (applied AI, Anthropic), "context engineering" talk at AI DevCon; on a third-party YouTube channel by 2026-08-27 | Published |
| Status and age | Memory on Managed Agents: beta since 2026-04-23. Dreams: research preview since 2026-05-06, access by request form. Beta headers `managed-agents-2026-04-01`, `dreaming-2026-04-21`, `agent-memory-2026-07-22` | Published |
| Price | Dreams billed at standard API token rates for the chosen model; cost grows with the number and length of sessions. The cookbook's hand-built dream: about $0.36 for 11 short transcripts, about $8 for 50 long ones (about 12 MB) at list price | Published |
| Company use | Yes (commercial API). Not eligible for zero data retention or HIPAA; session transcripts persist until deleted | Published |
| Runs with no screen | Yes: REST API, SDKs and the `ant` command line | Published |
| Limits | 1 to 100 sessions per dream; 10,000 memories per store; memory versions kept for a limited window (30 days per the docs) | Published |
| Models | Dreams run on current Opus, Sonnet, Haiku and Fable models | Published |
| Reading | Transcript, 4 maker pages, 3 outside pages (1 not found); built-in web search used | — |
| Tech Scout | Seated 2026-12-12 (night First look, full mode): could_unlock and the Later section filled, all Inferred; aimed at what the existing folds do not do (cross-session repeats, lesson cleanup), not at expert notebooks, which the weekly expert review and the night fold already curate | — |

## What else does this job

- **What Claude does today:** chats write lessons, notes and decisions into Project State as they work (in-band memory). expert-ce reviews every expert once a week, the inspector compares builds to rules weekly, and the auditor checks graph facts against their sources. None of them reads many sessions at once to merge, date and retire memory entries. *Published* (stack briefing) / *Assumed.*
- **The hand-built dream** (Claude Cookbook): the same pattern with your own prompts, models and schedule, updating a store in place. It is still a Managed Agents workflow on the paid API, but the shape copies to a Claude Code cloud task. *Published / Assumed.*
- **Open-source agents with their own learning loops** (Hermes Agent is named by one outside guide): not checked. *Published* (mention only).

## What others are building with it

No finding shows a person using dreaming joined to another tool and showing it working.
1. **Jangwook Kim** (dev.to, 2026-05-16) analysed dreaming with outcomes (a separate grader) and orchestration as one loop: run, grade, then dream over the graded sessions. He says plainly he had no access and did not run it. https://dev.to/jangwook_kim_e31e7291ad98/claude-managed-agents-dreaming-outcomes-and-orchestration-how-agents-self-improve-while-you-2mij *Published.* Not shown working.
2. **MindStudio** (setup guide, 2026-05-08) also pairs dreaming with outcomes so only good sessions teach memory. Its Console settings ("Dreaming cadence", "Memory extraction instructions") do not appear in the maker's docs, which describe dreams as API jobs. https://www.mindstudio.ai/blog/claude-dreaming-persistent-agent-memory-setup-guide *Published.* Not shown working; not relied on.

## Requirements check

No listed speed run needs it. arch-renders, family-arcade, game-dev, maker-build and revit-model-states are about making things, not curating agent memory. **Not this tool's job** for each. Serving none is a Shelf with a "maybe, when". *Assumed.*

## Risks and cover

- **Memory poisoning:** a dream can make a wrong pattern, or text injected through a transcript, look like a rule for every agent. Cover: the hosted dream writes a new store and never changes the input. Proposals carry their example sessions. Shared stores stay read-only to agents. Nothing a pass proposes replaces a line the person wrote. *Published / Assumed.*
- **Private material in transcripts:** hosted sessions persist until deleted and are not eligible for zero data retention. Cover: the hand-built path on existing records; on the hosted path, delete sessions after export, as the cookbook does. *Published.*
- **Research preview:** headers and behaviour may change, and access is by request. Cover: depend on the pattern, not the endpoint. *Published / Assumed.*

## If adopted

- **What gets built:** a scheduled curator (a Claude Code cloud task) that reads one week of records already in Project State (correction decisions, lessons, night notes, lens-notes) plus build-chat session logs, with one memory target (Project State lessons, or repeated corrections), and files proposals: what to merge, retire or add, each with example sessions and a count, labelled Inferred. The folds that already write into agent-library (expert-ce, inspector-repairer) apply those that point at a skill; one touching a written rule of the person's goes to him as a talk-first item. Full night-run transcripts are needed only for a richer pass later.
- **Dollars:** $0 on the subscription for the hand-built path. The hosted Dreams API would be paid tokens, roughly $8 per 50 long transcripts at list price, so about $35 a month if it ran weekly; it needs the sessions on Managed Agents, access, and a yes to the figure.
- **Your hours:** none.
- **Proof of done:** one week's proposals read back; most cite real repeated patterns; none would overwrite a stated decision; a later session uses one accepted lesson.

All *Assumed* except the price per transcript (*Published*).

## Test run, if we do one

- **Test problem:** does a pass over the stack's own records find repeated corrections and stale lessons that in-band writing missed, without proposing changes to the person's stated decisions?
- **Input:** records already in Project State suffice: one month of correction decisions, lessons, night notes and lens-notes, plus about 20 recent build-chat session-log closeouts; the memory target is Project State lessons or repeated corrections. Full night-run transcripts are needed only for a richer pass.
- **Variants:** (a) one pass by a single agent; (b) the cookbook's shape: an analyzer per record batch, then an organizer; (c) the hosted Dreams API, only once the sessions it would read run on Managed Agents, access is granted and there is a yes to its token cost.
- **Questions only a test can settle:** what share of proposals are true repeated patterns; how many of the corrections already known not to have landed it finds; how many proposals duplicate or contradict filed decisions; whether dated "superseded by" entries help the next session; cost and time per batch.
- **Run place:** the chat workspace.

## Sources

- Talk transcript: "Anthropic Engineer Reveals How AI Agents Prompt Themselves | Claude Agent Systems Explained", https://www.youtube.com/watch?v=haq30s9JdJ0 (read 2026-12-12)
- https://platform.claude.com/docs/en/managed-agents/dreams (read 2026-12-12)
- https://platform.claude.com/docs/en/managed-agents/memory (read 2026-12-12)
- https://platform.claude.com/cookbook/managed-agents-cma-dreaming-with-a-dynamic-workflow (read 2026-12-12)
- https://claude.com/changelog/managed-agents-dreaming-preview · https://claude.com/blog/new-in-claude-managed-agents (read 2026-12-12)
- https://dev.to/jangwook_kim_e31e7291ad98/claude-managed-agents-dreaming-outcomes-and-orchestration-how-agents-self-improve-while-you-2mij · https://www.mindstudio.ai/blog/claude-dreaming-persistent-agent-memory-setup-guide
- cbrain `docs/advisor/stack-briefing.md` (generated 2026-12-11); agent-library `lab/README.md`, `lab/speed-run.md`, `references/charter.md` (read 2026-12-12)
