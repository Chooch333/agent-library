---
title: "Unattended Builds Reviewed Until Clean - Greploop"
type: discovery-brief
discovered: 2027-01-02
tools: [greploop]
brief_url: ""
draft: false
mode: unattended
---

# Unattended Builds Reviewed Until Clean - Greploop

Discovery Brief · 2027-01-02 · unattended first look

Judged as a finishing check for code that agents write with nobody watching. Read from the talk's automatic transcript (Ras Mic channel), not from the video itself, plus public pages.

Evidence marks: **Published** = from the talk, a maker's own pages, a named author's post or our own files, read today. **Assumed** = our judgment. **Inferred** = Claude's own answer to a use-case question, given unattended. Nothing here is Tested.

## What it is

A loop that will not let a coding agent call its work done until a separate reviewer does. The agent proposes a change, the reviewer scores it from 0 to 5 and lists problems, the agent fixes them, and the reviewer looks again. It stops at 5 out of 5 with no open comments, or after five rounds. *Published.*

Two parts:
- **Greptile**: a paid service that reviews code changes using the whole codebase, not only the changed lines. *Published.*
- **Greploop**: Greptile's free instruction file (a "skill") that makes a coding agent such as Claude Code run the loop. *Published.*

Terms used below:
- **Pull request (PR)**: a proposed code change held for review before it joins the main copy. *Assumed* (general).
- **Confidence score**: Greptile's 0 to 5 rating, based on how serious and how many the problems are, how complex the change is, and how well it fits the codebase. 5 means "production ready". *Published.*
- **Credit**: Greptile's unit of payment, $1 each. *Published.*

In the talk, greploop is the last step of a longer routine: a separate working copy for each task, code written to a set structure, proof by video, screenshots or tests, then the loop. The speaker's public skills repo sets out the same steps. *Published.*

**Passed over in the same talk:** T3 Code (one screen for many coding agents across machines; close to `rex` and `claude-code-remote-control`), Paper and Mobbin (design), Effect, SvelteKit, Convex, PlanetScale and Cloudflare (app-building choices), Orgo (computers for agents), and a sponsored segment. Greploop was picked because it bears most directly on unattended builds. *Assumed.*

## Verdict by tool

| Tool | Verdict | Come back when |
|---|---|---|
| Greploop | Shelf | test run: a fresh Claude reader reads the last version of about ten finished night builds whose final fix no expert read, plus copies with a serious fault planted in that fix, and finds serious faults with few false alarms, using no more extra reads than a night has room for; Greptile itself only if that reader falls short and there is a yes to $1 a credit |

Not Never: Claude can run it, the skill is MIT licensed, and nothing found makes it unsafe. Not more than Shelf, because discovery cannot adopt. The idea can be tried without buying Greptile. *Assumed*, except the licence, which is *Published.*

## Where it fits

**Harness:** foundations and digital eyes layers. s04 (plan pieces), s07 (check on screen), s10 (iterate alone); b06 (planner, builder, checker) and b17 (rubric per domain). It would sharpen the checker half of b06 and replaces nothing in the blueprint. *Assumed.*

**Stack parts, by id:** night-builds and overnight-runner (where the loop would run), checker (the nearest existing reviewer), build-chats and stack-repairer (also change code), github-mcp (the door changes go through), cbrain-ui-app, family-arcade and kids-ed (code it could review). *Assumed.*

## What we could use it for

**Now** (Inferred):
- Borrow the finish line. Night builds already get an expert review and up to two rounds of fixes. In round two only the experts who objected look again, and no expert reads the fixes made after that. A written "clean" condition would re-check the whole latest version, including anything the last fix broke.
- Borrow the meaning of "serious", not the labels. Night reviews already sort findings into three levels and fix only the top two, much like Greptile's P0 (must fix), P1 (should fix) and P2 (consider). What is missing is a plain definition of a serious code fault.

**Later** (Inferred; Tech Scout):
- **One closing read of the version you open.** Afterward you could open any night build knowing a fresh reader has read that exact version, last fix included, both for serious faults and for anything asked for that is still missing.
  - **Joins:** `intent-md` (the check against the words of the request), overnight-runner, night-builds, checker, s07, s10 and b06.
  - **What must change first:** the test run finds real faults with few false alarms, "clean" gets one written meaning, and the night's limits leave room for one more read.
  - **Limits:** it never blocks a build. A serious fault is fixed if the night has room, and otherwise recorded for the expert it concerns.
- **Left out:** turning repeat mistakes into fixed checks, which the `claude-dreaming` and `anti-slop-factory-practices` rows already carry; and a reviewer from another maker, which the `agent-plugins-standard`, `pi-coding-agent` and `inkling-2-small` rows carry. Night builds already record what was found, fixed and turned down.

**Cannot:**
- Prove the work does what was asked. A clean score means the reviewer found nothing left, not that the feature is right. *Assumed.*
- Judge looks, game feel or renders. It reviews code. *Assumed.*
- Drop into night builds unchanged. The GitHub route expects a pull request and a signed-in GitHub command line; night builds commit to a branch through the GitHub connector. *Published* (skill and our files) / *Assumed* for the fit.

## What we checked

| Fact | Finding | Mark |
|---|---|---|
| Source | "My Agentic Development Stack", Ras Mic; the speaker dates it September 2026. The transcript garbles the names as "Gravile" and "GP loop"; his skills repo confirms Greptile and greploop | Published |
| Maker | Greptile; the skill is at version 1.3 and works with GitHub, GitLab and Perforce | Published |
| Age and use | The skill's age and its own star count were not found. The speaker's repo, which carries a copy, has 343 stars and 26 commits | Published |
| Licence | Skill: MIT, so a company may use it. Greptile itself is a paid service | Published |
| Price today | Pro: pay as you go, $1 a credit, no subscription. Core: $100 a month for one developer, with unlimited Lite reviews. Both start with 100 free credits, valid two weeks | Published |
| Price per review | Base 1 credit, Plus 3, Apex 10, Auto about 1.5; Lite 0.25 on Pro, through Auto only | Published |
| Cost of one full loop | Five rounds: about $5 at Base, $50 at Apex, if each round is billed as a new review | Assumed |
| Free for open source | Only for qualified non-commercial projects with an approved open-source licence | Published |
| Runs with no screen | Yes. The skill uses command-line tools, and Greptile's own command line accepts a key and can review a branch without a pull request | Published |
| Time | About 3 minutes a review, by Greptile's figure | Published |
| What happens to code | Kept in an encrypted cache until access is revoked. Greptile may train on de-identified customer data unless an admin turns that off. SOC 2 Type II | Published |
| Tech Scout | Seated 2027-01-02: Shelf kept, the come-back trigger and test run re-aimed at the unread last fix, the Later lines rewritten | Inferred |

## What else does this job

- **What Claude does today:** after each night build, experts review the commits, a fresh builder applies their objections, and the experts who objected look once more; two rounds at most, with the last fixes not read again. For project-folder builds, a checker in a fresh context grades each feature against a written rubric and stops after three fails. The library also has a `pr-reviewer` skill, a one-time code review started from a chat. *Published* (our files). This covers most of the job. *Assumed.*
- **A separate Claude reviewer in the same loop:** no new account, and it stays on the current subscription. *Assumed.*
- **Claude Code's own code review:** Anthropic has documentation for one. It was found by search but not opened, so its price and fit are unchecked.
- **dev-loop (MintMCP):** a free plugin (Apache 2.0) where Codex and Claude take turns reviewing until neither finds a real problem, four rounds by default. It needs an OpenAI key, and its maker says a run can take over 30 minutes. *Published.*
- **Shelf neighbours:** `anti-slop-factory-practices` (checks before a human looks), `claude-code-power-user-tour` (`/goal`, a loop that runs until a stated check passes), `factory-workstreams` (failed checks go back to the agent that wrote the change), `intent-md` (finished work checked against the request). None is a scored code-review loop. *Assumed*, from their shelf rows.

## What others are building with it

Only the first uses greploop itself; the other two use the same loop with other reviewers.

1. **Michael Shimeles (Ras Mic)**, talk, September 2026, and public repo: joins greploop to separate working copies and recorded proof, so a change arrives already scored. He opens an example pull request in the talk. https://github.com/michaelshimeles/skills *Published.*
2. **Dmitry Bondarchuk**, dev.to, 2026-03-19: Codex builds, Copilot reviews and Claude decides. It sent the same feedback four times because the spec contradicted itself. Trifles also cost two or three extra rounds. He added a "going in circles?" check and stopped looping on trifles. First-hand account, with the tool's code public. https://dev.to/ubcent/i-let-agents-write-my-code-they-got-stuck-in-a-loop-and-argued-with-each-other-36me *Published.*
3. **Sameer Mall, Atomic Object**, 2026-08-06: a twice-daily scheduled agent picks up labelled issues, opens a draft change, then works through test failures and review-agent comments until all clear. False positives come back to him. Described, not shown working. https://spin.atomicobject.com/buzz-around-loops/ *Published.*

## Requirements check

- **family-arcade and game-dev:** partly. It could catch code bugs before a game goes live; it does nothing for graphics or play. *Assumed.*
- **arch-renders** (conventions, storyboard, motion menu, graphics quality): not this tool's job. *Assumed.*
- **maker-build, revit-model-states:** not this tool's job, beyond checking any scripts they use. *Assumed.*

## Risks and cover

- **The agent can talk its way to clean.** The skill tells it to close a comment it judges a false positive, and the loop's finish depends on no open comments. Cover: the builder never closes a comment; the reviewer, or a third check, does. *Published* (the instruction) / *Assumed* (the risk).
- **Going in circles** when the brief contradicts itself. Cover: a round limit, plus a check for repeated feedback. *Published* (Bondarchuk).
- **Paying for trifles.** Cover: loop only on must-fix and should-fix comments. *Published* (Bondarchuk) / *Assumed* for our use.
- **Runaway cost**, since every round is another review. With Greptile that is money; with Claude it is the night's limited expert reads and fix helpers, so a long loop on one build can push others to the next night. Cover: one closing read for each build that was revised, not five rounds, and a fixed tier if Greptile is used. *Assumed.*
- **Private code held by another company.** Cover: use a Claude reviewer, or connect only chosen repos and turn training off. *Assumed.*

## If adopted

- **What gets built:** a short written definition of "clean"; one closing read by a fresh reader after the last fix, inside the night build's existing after-build step and its nightly limits; a going-in-circles check; the result added to the log line each build already gets.
- **Dollars:** $0 beyond the current subscription with a Claude reviewer, but each closing read uses one of the night's limited expert reads. With Greptile, roughly $1 to $5 a build at Base, and only after a yes to the spend.
- **Your hours:** none for the Claude version; under one to set up Greptile.
- **Proof of done:** a night build with a planted bug is caught, fixed and re-checked in the same night, and a clean build passes in one round.

All *Assumed.*

## Test run, if we do one

- **Test problem:** does one more fresh read of the final version find serious faults that today's two-round review leaves behind, and at what cost in reads?
- **Input:** about ten finished night builds whose last fix no expert read, plus copies of a few with a serious fault planted in that fix, and three clean ones. Builds already used in the `intent-md` test can be reused where they fit.
- **Variants worth comparing:** today's result as it stands; one closing read of the final version by a fresh Claude reader; the same read also given the words of the request; a loop until clean on must-fix and should-fix only. Greptile itself is an optional fifth, on its free credits, if an account is approved.
- **Questions only a test can settle:** bugs caught and missed by each; false alarms on clean changes; rounds and time used; whether fixes add new bugs; how often the builder wrongly dismisses a comment.
- **Run place:** the chat workspace.

## Sources

- Talk transcript: "My Agentic Development Stack", Ras Mic, https://www.youtube.com/watch?v=T1dQhQAm8Tc
- https://github.com/michaelshimeles/skills
- https://raw.githubusercontent.com/greptileai/skills/main/greploop/SKILL.md
- https://www.greptile.com/docs/mcp/skills
- https://www.greptile.com/docs/code-review/first-pr-review.md
- https://www.greptile.com/docs/code-review/review-tiers.md
- https://www.greptile.com/docs/code-review/greptile-cli.md
- https://www.greptile.com/pricing
- https://www.greptile.com/security.md
- https://github.com/mintmcp/dev-loop
- https://github.com/pingdotgg/t3code (README; passed over)
- https://dev.to/ubcent/i-let-agents-write-my-code-they-got-stuck-in-a-loop-and-argued-with-each-other-36me
- https://spin.atomicobject.com/buzz-around-loops/
- agent-library `skills/night-run`, `skills/orchestrate-build`, `skills/checker`, `lab/speed-run.md` and neighbouring shelf rows; cbrain `docs/advisor/stack-briefing.md`, `concepts/harness-map.md`

All read 2027-01-02.
