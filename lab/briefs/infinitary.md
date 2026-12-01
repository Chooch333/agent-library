---
title: "One Lead Agent Running a Crew - Infinitary"
type: discovery-brief
mode: unattended
discovered: 2026-12-01
tools: [infinitary]
brief_url: ""
draft: false
---
# One Lead Agent Running a Crew - Infinitary

Discovery Brief · 2026-12-01 · written unattended by the first look (no chat, no questions)

From a shared X post by Kun Chen, text only, saying Infinitary is free and open source, with the download site and the repo linked. Tags: Published = checked at the source today. Assumed = our judgment. Inferred = Claude's own answer to a question it would normally ask Charles. Nothing here is tested.

**Verdict · Shelf.** Come back when: a computer that stays on can host a desktop app (block 1, phone drives PC), or the stack's own orchestration stops keeping up with parallel builds. Its terminal core, firstmate, needs no PC and could be tried first in a cloud session. Today it duplicates what the stack runs.

## What it is

A free, open-source desktop app (Mac, Linux, Windows; iPhone and iPad in private testing) for running a crew of AI coding agents. You tell one lead agent, the "first mate", what you want, by typing or speaking. It plans the work and hands each task to a "crewmate", an agent that works in its own copy of the project on its own branch, so tasks run side by side without touching each other's files. (Published)

- **Results come back as cards:** a decision to make, or a result with its evidence (pictures, recordings, test results). (Published)
- **Checks before merge:** a crewmate runs the project's own tests, a change can get an independent review, and by default a change waits for you to press Merge. A task over a spending amount you set stops and asks. (Published)
- **Your subscriptions:** sign in with Claude, Codex, Grok, Copilot, Kimi, OpenRouter, Amazon Bedrock or a custom API; for Claude it uses your installed copy of Claude Code. It routes each task to a model and keeps passwords on your computer, used by name only after you allow it on a card. (Published)
- **Also:** scheduled chores, custom widgets, memory of how you like work done. (Published)
- **Underneath:** it comes from the same author's earlier open-source "firstmate", an "agent distro": a folder of instructions, skills and scripts that turns any terminal coding agent, Claude Code included, into the lead agent, with each crewmate in its own git worktree and a script that wakes the lead only when something needs it. No app to install. (Published)

## Verdict by tool

| Tool | Verdict | Come back when |
|---|---|---|
| Infinitary | Shelf | block 1 gives a computer that stays on for a desktop app, or the stack's own orchestration stops keeping up; its terminal core, firstmate, can be tried first in a cloud session |

## Where it fits

- Harness: s01 You ask, s03 You react, s04 Plan pieces, s10 Iterate alone; blocks b01 Phone drives PC, b04 Stop inbox with phone alert, b06 Planner, builder, checker. (Published from the harness map; Assumed for the fit)
- Stack parts it would stand beside or duplicate: `chats` and `build-chats` (the lead session), `night-builds` and `overnight-runner` (builds while away), `checker` (checks before done), `project-manager` and `chief-engineer` (the Operators that hand work out and report back). (Published for the parts; Assumed for the fit)
- What differs: the stack runs in the cloud (Claude Code cloud tasks, GitHub Actions, Vercel); Infinitary runs on a computer you own that stays awake. (Published)
- It would replace: nothing yet. (Assumed)

## What we could use it for

- **Now:** compare its two habits with ours: every crewmate in its own copy of the project, and every result as a card with evidence. (Assumed)
- **Later:** (Tech Scout, Inferred) with block 1 in place and the iPhone app out of private testing, you could start several builds from the phone and answer each one by its card. Its terminal core, firstmate, needs no PC and could be tried in a cloud Claude Code session first; its wake-only-on-change watcher is the habit the `agent-usage-habits` row lists. The evidence on its cards could be the Checked, Broke it and Not checked lines from `ashhart-skills`. T3 Code, a desktop app that drives several agents, is another route for the same step. For the phone half, `claude-code-remote-control` and `rex` are routes to a PC session from the phone that block 1 could use.
- **Cannot:** be run by a cloud Claude session with no screen: it is a desktop app a person drives. Its firstmate core can be, in a terminal. (Published for both)

**Use-case answers, Inferred** (unattended mode asks no one): (1) Who would use it: Charles, as a front door on a computer at home. (2) Which job: hand out several builds at once and get each back as a card. (3) Worth a test run: not before a computer that stays on is set up for it.

## What we checked

The saved post text with the download site and repo README; the repo's releases and issue list; the firstmate README. The docs page returned "not found". Built-in web search twice. Tech Scout was seated on this brief (catch-up, 2026-12-01) for `could_unlock` and the Later line.

Ground facts (Published): made by Infinitary Labs, Inc. (Kun Chen). MIT licence. Alpha: version 0.8.14-alpha.99 released 2026-12-01, several builds a day, "no promise that anything stays stable". 269 stars, 28 forks, 94 open issues, many opened today. Free; you pay only your own AI subscriptions. The Windows build is unsigned.

## What else does this job

- firstmate, the same author's terminal version (above). (Published)
- The stack's own orchestration, listed under "Where it fits". (Published for the parts)
- Grok Bot, a cloud agent app with several bots on one cloud computer (see the `make-this-exist-pipeline` brief). (Published there)

## What others are building with it

Searched twice; no independent report found. The only user words found are four quotes on the maker's own site (for example, one person running it across three computers), which are the maker's selection and not counted here. (Published)

## Requirements check

It serves no listed speed run directly; not this tool's job. It is a way to run any speed run's builds in parallel. Shelf with a when. (Assumed)

## Risks and cover

- An installed copy sends anonymous usage events (switchable off) and a daily update check that counts computers whatever the switch says; a copy built from source sends nothing. Cover: build from source if ever used. (Published)
- Whether driving a Claude subscription through a third-party app fits Anthropic's terms was not checked; it runs your own Claude Code, which is Assumed to be the allowed path. Cover: check before any use. (Assumed)
- Alpha, many builds a day: things may change under you. (Published)

## If adopted

What gets built: Infinitary on a computer that stays on, signed in with Claude Code, pointed at the stack's repos. Dollars: none for the app; usage comes from the existing subscription. His hours: setup on the home computer. Proof of done: three builds handed out at once come back as cards, each with its tests passed.

## Test run, if we do one

The one test problem: three small, unrelated fixes on one repo at once. Input: three backlog items. Variants worth comparing: Infinitary on a home computer against firstmate run by Claude Code in a terminal. Questions only a test can settle: do the crewmates' copies stay apart; how much of the usage pool the lead agent burns watching; do the cards carry enough evidence to merge without reading the change. Run place: the chat workspace for firstmate in a terminal; the desktop app only on Charles's PC with a folder already connected.

## Sources

- The shared X post's text, saved by the Post Reader, with getinfinitary.com and the infinitary-apps README, read 2026-12-01
- github.com/infinitary-labs/infinitary-apps (releases, issues), read 2026-12-01
- github.com/kunchenguid/firstmate README, read 2026-12-01
