---
tool: Infinitary (Infinitary Labs)
does: "Free, open-source desktop app where one lead agent plans your ask and hands each task to a crew of agents, each in its own copy of the project; results and decisions come back as cards, on your own computers and AI subscriptions"
verdict: shelf
verdict_note: "alpha desktop app; duplicates the stack's own orchestration"
come_back_when: "block 1 gives a computer that stays on for a desktop app, or the stack's own orchestration stops keeping up with parallel builds; its terminal core, firstmate, needs no PC and can be tried first in a cloud session as a test run"
blocks: [1, 4, 6]
brief: infinitary
report: crew-of-agents-infinitary
reviewed: 2026-12-08
draft: false
gives: [several builds run at once in separate project copies, results and decisions as cards with evidence, merge only on your yes]
needs_beside: [a computer that stays on, an installed Claude Code signed in, GitHub access]
waits_on: [phone-drives-pc]
stack_parts: [chats, build-chats, night-builds, overnight-runner, checker, project-manager, chief-engineer, s01, s03, s04, s10, b01, b04, b06]
reusable_idea: "Each worker in its own copy of the project, and every result back as one card with its evidence, so nothing needs babysitting"
could_unlock: "Afterward you could ask for three shelf builds from your phone and have them run side by side, each in its own copy of the repo, each coming back as a card with its tests and evidence for a Merge or a change (build-chats, night-builds, checker, project-manager, s03, s04, s10, b01, b04, b06), once block 1 puts a computer that stays on within the phone's reach and the iPhone app leaves private testing, or with no PC once its firstmate core is shown to keep parallel builds apart in a cloud build session (Inferred)"
inferred: [verdict, verdict_note, come_back_when, blocks, gives, needs_beside, waits_on, stack_parts, reusable_idea, could_unlock]
---
## Verdict history
- 2026-12-08 · Shelf (alpha desktop app; duplicates the stack's own orchestration) · Tested: worktree isolation and wake-on-change watcher with own scripts; app and firstmate not run (crew-of-agents-infinitary report)
- 2026-12-01 · Shelf · Discovery, unattended (infinitary)
