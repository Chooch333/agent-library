---
tool: Claude memory and dreaming (Managed Agents)
does: "Agents keep memory as versioned files they search and edit as they work; a separate scheduled 'dream' reads up to 100 past sessions with the memory store and writes a reorganised copy: duplicates merged, stale entries replaced, cross-session patterns added"
verdict: shelf
verdict_note: "technique worth copying by hand; hosted Dreams API is a research preview on paid tokens and reads only Managed Agents sessions"
come_back_when: "test run: a hand-built pass over a batch of the stack's own records (correction decisions, lessons, night notes) against one memory target, proposals only; the hosted Dreams API only once the sessions it would read run on Managed Agents, access is granted and there is a yes to its token cost"
blocks: [2, 6, 15, 16]
brief: agent-memory-dreaming
report: memory-curation-dreaming
reviewed: 2026-12-13
draft: false
gives: [a cleaned copy of a memory store, patterns seen across many sessions, proposed memory changes with example sessions and counts, a version history of every memory change]
needs_beside: [a batch of session records or transcripts, a memory store kept as plain files, a review step before a new store is used]
waits_on: ["test run"]
stack_parts: [project-state, expert-ce, inspector-repairer, inspector, overnight-runner, night-builds, build-chats, chats, chat-protocol, agent-library, auditor, s02, s04, s11, b02, b06, b15, b16]
reusable_idea: "Split memory into two passes: agents note what they learn as they work, and a separate scheduled pass with its own budget reads many sessions at once, merges and dates the notes, and proposes changes with evidence for review"
could_unlock: "Afterward you could catch a correction that keeps coming back but never landed in a skill: a weekly pass over a batch of the stack's own records (correction decisions, lessons, night notes, lens-notes) proposes 'this mistake recurred in N sessions, here are the examples, the skill or rule that should change is this one', and hands the proposal to the folds that already write into agent-library, joining the dreaming pass with project-state (where those records live), expert-ce and inspector-repairer (the weekly folds that apply fixes), agent-library, agent-enablement (its human-touches count shows whether the repeat stopped), s11 and b16; first a hand-built pass on the subscription over one month of records, proposals only, checked against the corrections already known not to have landed. Inferred."
inferred: [verdict, verdict_note, come_back_when, blocks, gives, needs_beside, waits_on, stack_parts, reusable_idea, could_unlock]
---
## Verdict history
- 2026-12-13 · Shelf (pattern works by hand; hosted API reads only Managed Agents sessions) · Tested: a hand-built pass over the 57 public skill files found 16 candidate cross-skill repeats, 9 true on a hand read, and one Project State caveat copied 10 times in 6 skills but missing from the shared reference, at $0; plus the SDK's dream and memory methods inspected with no key (memory-curation-dreaming report)
- 2026-12-12 · Shelf · Discovery, unattended (agent-memory-dreaming)
