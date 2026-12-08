---
title: "One Lead Agent Running a Crew - Infinitary"
type: rd-report
brief: infinitary
reviewed: 2026-12-08
test_date: 2026-12-08
test_completed: 2026-12-08
status: draft
tools: [infinitary]
report_url: ""
clips: []
clips_home: "Private lab outputs folder, lab-outputs/crew-of-agents-infinitary/ (crew.sh, crew-out.txt, watch.sh, watch-out.txt); not in this repo"
draft: true
---
# One Lead Agent Running a Crew

## Infinitary (desktop app, 0.8.14-alpha.99 per the brief) · firstmate (its terminal core)

**Test problem:** Check the two mechanisms Infinitary's crew rests on, each worker in its own git copy of the project and a watcher that wakes the lead only when something changes, with our own small scripts, and re-read the app's and firstmate's own pages for what changed since the brief.

**Rev history:** 0 · 2026-12-08 · First report, unattended catch-up

**Report status:** Draft

Evidence key: Tested (we ran it and measured it), Published (from the maker's own documentation), Assumed (our judgment, not yet checked).

## 01 Tech description

Infinitary is a free, open-source desktop app for running a crew of AI coding agents. You tell one lead agent, the "first mate", what you want; it plans the work and hands each task to a "crewmate" that works in its own git worktree (a separate working copy of the same repository, on its own branch), so tasks run side by side. Results come back as cards with their evidence, and by default a change waits for you to press Merge (Published, README read today). It runs on your own subscriptions; for Claude it uses your installed Claude Code (Published). It is alpha software, released several times a day (Published, via the brief). Underneath is the same author's **firstmate**, a folder of instructions, skills and scripts that turns a terminal agent such as Claude Code into the lead, with crewmates in tmux windows, each in a clean worktree, and a bash watcher (`bin/fm-watch.sh`) that "sleeps on the fleet" and wakes the lead only when something is actionable, at no token cost (Published, firstmate README and architecture page read today).

What changed since the brief (Published today): the iPhone and iPad app is now on the App Store, no longer in private testing; Windows is listed as experimental, with an unsigned installer; Claude Code wakes the firstmate lead through its Stop hooks.

### How it runs

- **Where:** Infinitary on a Mac, an x64 Linux computer or a Windows 11 PC (experimental), plus phone apps; firstmate in any terminal with git, the GitHub command line signed in, and tmux (Published).
- **Subscription cost:** free; MIT licence for both (Published; LICENSE files present today).
- **Cost to run:** only your own AI subscription's usage (Published).
- **How Claude controls it:** the desktop app is driven by a person; firstmate is run by Claude Code itself in a terminal (Published).
- **What it needs:** a computer that stays on, Claude Code signed in, GitHub access (Published).

## 02 Findings

Both mechanisms hold up in a plain test. Three workers each edited the same file in their own worktree at the same moment, and every copy stayed apart: the main branch was untouched and each worktree held only its own edit, in 0.56 s (Tested). The catch showed at merge time, not during the work: two of the three edits merged cleanly, and the one on a line next to an already-merged edit stopped with a conflict (Tested). So separate copies keep crewmates from treading on each other while they work, but the lead still has to sequence or resolve merges when tasks touch the same part of a file. A wake-on-change watcher of our own polled a folder 20 times in 20 seconds and woke the lead twice, once for each change, instead of 20 times (Tested). That is the same habit the agent-usage-habits row lists. The app itself and firstmate were not run: both need GitHub and model sign-ins, and the app needs a computer that stays on. Verdict: **Shelf**, unchanged.

**0** collisions between three workers editing one file at once in separate worktrees; **1** conflict at merge (Tested)

**2 wakes in 20 polls** for 2 changes with a wake-on-change watcher (Tested)

**iPhone app on the App Store** since the brief (Published)

### Inputs the workflow must supply

- Tasks split so that two crewmates rarely touch the same lines, or an order for merging them.
- A repo with its own tests, which crewmates run before a card comes back (Published, via the brief).

### Harness the Total Harness project needs to build

- If ever used: a build of Infinitary from source on a computer that stays on (an installed build sends anonymous usage events and a daily update ping; a source build sends nothing, Published).
- For the cloud route: a Build Brief that tries firstmate in a cloud Claude Code session on three small unrelated fixes.

## 03 Experiment parameters

We tested the two mechanisms with our own scripts (no code from either project run) and re-read the makers' own pages.

| Item | Detail |
|---|---|
| Test input | A throwaway git repo with one shared three-line file; a throwaway folder for the watcher |
| The test | (1) Three worktrees on three branches, each edits a different line of the same file at the same moment, then merge all three. (2) A loop polls the folder once a second for 20 s; two files land at 5 s and 13 s; count wakes |
| Capabilities tested | Worktree isolation during parallel work; merge-time conflict; wake only on change |
| Capabilities not tested | The Infinitary app and its cards: not run, because it is a desktop app driven by a person and needs model and GitHub sign-ins and a computer that stays on. firstmate itself: not run, because it needs `gh auth login` and a Claude Code session signed in to a plan, and its 128 KB architecture is too large to judge from a ten-minute run. Usage burnt by the lead while watching: needs a real run. |
| Output | `crew-out.txt`, `watch-out.txt` |
| Settings | git 2.x default merge; 1 s poll; folder listing hash as the change signal |
| Machines and versions | Cloud workspace, Linux, bash and git |
| What was measured | Isolation, merge outcomes, total time; polls and wakes |
| Side checks | Re-read Infinitary README and firstmate README and architecture page (raw files, today). The GitHub release page could not be read from this workspace today, so the version stays the brief's 0.8.14-alpha.99 of 2026-12-01 |
| Saved test files | lab-outputs/crew-of-agents-infinitary/: crew.sh, crew-out.txt, watch.sh, watch-out.txt |

## 04 Results by test environment

### Cloud workspace, the crew mechanisms with our own scripts

- **Time:** 0.56 s for three worktrees, three parallel commits and three merges; 20 s for the watcher run (Tested)
- **Cost:** $0 (Tested)
- **Quality:** Copies stayed apart; one of two later merges conflicted on adjacent lines; the watcher woke exactly once per change (Tested).
- **Verdict:** Shelf
- **Verdict note:** The mechanisms work; the app adds the cards and the phone front door. Come back when a computer that stays on is in the phone's reach (Block 1), or when the stack's own orchestration stops keeping up with parallel builds; firstmate can be tried first in a cloud session.

## 05 Use cases

### Now

- Borrow the two habits for the harness's own builds: each parallel builder in its own worktree, and a wake only on change (Tested mechanisms).

### Later

- Start several builds from the phone and answer each by its card, once a computer that stays on is in reach; the iPhone app is now public (Published for the app; Assumed for fit).

### Cannot

- Be run by a cloud Claude session with no screen: the app is a desktop app a person drives (Published). Its firstmate core can be, in a terminal (Published).

## 06 Requirements check

| Speed run | Answer | Path |
|---|---|---|
| arch-renders | Not this tool's job | A way to run any speed run's builds in parallel (Assumed). |
| family-arcade | Not this tool's job | Same (Assumed). |
| game-dev | Not this tool's job | Same (Assumed). |

## 07 Risks and cover

- **Usage events from an installed copy.** Cover: build from source if ever used (Published).
- **Alpha, several builds a day.** Cover: pin one build for any trial (Assumed).
- **Merges collide when tasks touch the same lines.** Cover: the lead splits work by file area and merges in order (Tested that collisions show at merge).
- **Whether driving a Claude subscription through a third-party app fits Anthropic's terms** was not checked; it runs your own Claude Code (Assumed). Cover: check before any use.

## 08 If adopted

- **What gets built:** Infinitary from source on a computer that stays on, signed in with Claude Code and pointed at the stack's repos; or firstmate in a cloud session first.
- **Dollars:** $0 for the app; usage from the existing plan (Published).
- **Charles's hours:** setup on the home computer, about an hour (Assumed).
- **Proof of done:** three builds handed out at once come back as cards, each with its tests passed, and merge cleanly.

## 09 Sources

- Discovery Brief: One Lead Agent Running a Crew - Infinitary (infinitary), 2026-12-01.
- github.com/infinitary-labs/infinitary-apps README and LICENSE, read raw 2026-12-08.
- github.com/kunchenguid/firstmate README, LICENSE and docs/architecture.md, read raw 2026-12-08.
