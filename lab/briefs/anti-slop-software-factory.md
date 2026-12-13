---
title: "Unattended Builds Without Slop - 12 Factor Factories (anti-slop practices)"
type: discovery-brief
discovered: 2026-12-08
tools: [anti-slop-factory-practices]
brief_url: ""
draft: false
mode: unattended
scout: pending
---

# Unattended Builds Without Slop - 12 Factor Factories (anti-slop practices)

Discovery Brief · 2026-12-08 · unattended first look (catch-up)

Judged as a checklist for the harness's own build machine: the night builds, build chats and checker that turn briefs into code without anyone watching. Read from the talk's transcript (AI Engineer channel, about 20 minutes) and the speaker's and named projects' public pages.

Evidence marks: **Published** = from the talk's transcript or the maker's own pages, checked today. **Assumed** = our judgment. **Inferred** = Claude's own answer to a use-case question, given unattended. Nothing here is Tested.

## What it is

A practice, not a product. Dex Horthy (co-founder of HumanLayer, now part of Factory, a company that sells a coding-agent platform) gives a dozen rules for a "software factory": a setup where coding agents build features from a queue with little human time. His view is that a factory is "just good engineering": the same tracker, tests, review and monitoring teams had before, with "an agent builds the thing" in the middle. *Published.*

Terms used below:
- **Slop**: work that took less effort to make than it asks of the person who has to understand it (his definition). *Published.*
- **Forward pressure**: what starts work by itself (requests, incidents routed straight to agents). **Back pressure**: the checks that push the agent's output toward good before a human sees it (agent review, tests, linters, typed checks). *Published.*
- **Linter**: a program that reads code and flags patterns by rule, without running it. *Published* (general).

The practices the talk names, in its order (the automatic transcript names eleven; the twelfth is the manifesto's stance on review): *Published.*
1. Loops are forward pressure plus back pressure.
2. Know your enemy: unattended models do not keep a codebase healthy over time. His evidence is Slop Code Bench, a University of Wisconsin benchmark that grows a codebase feature by feature, where the best models score about 15–16%.
3. Plan before you build, as much as the "expected pain" calls for: how likely a part is to change times how hard it is to change. Database shapes yes; button colours no.
4. Align visually: HTML mockups, tables and charts instead of walls of text (his "Show Me" skill).
5. Help agents test their own work: screenshots, browsers, running the app.
6. Fight slop with rules: rule sets such as Anti Slop by GitHub user dmmulroy, a Cloudflare engineer per the talk (MIT, 23 Oxlint rules that reject type escapes, silent error swallowing and the like) and Factory's own lint plugin.
7. Slop is a tool: prototypes and one-off work may be rough on purpose.
8. Give models a feature-flag system so they can try things and measure.
9. Compound: evaluate everything and learn from past sessions.
10. Unify your forge: keep designs and decisions next to the code.
11. You can't buy everything: only you know how to verify your code.
12. The No AI Slop Manifesto (slopmanifesto.com, from the AI Engineer Code Summit 2026): own what you ship, say when an agent wrote it, and keep reviewing some share of the output in proportion to the stakes.

## Verdict by tool

| Tool | Verdict | Come back when |
|---|---|---|
| 12 Factor Factories (anti-slop practices) | Shelf | test run: check the harness against the twelve rules from its own files and repos, then one rule set and the missing typecheck scripts tried on one TypeScript repo |

Not Never: free, nothing to install, nothing unsafe. *Assumed.* Not more than Shelf, because nothing moves past Shelf without a test. *Assumed.*

## Where it fits

**Harness:** s04 (plan pieces), s07 (check on screen: "grades its own work too kindly"), s10 (iterate alone), s11 (deliver and record); b02 (standard project folder), b06 (planner, builder, checker), b17 (rubric per domain), b19 (pre-approved command lists). *Assumed.*

**Stack parts, by id:** night-builds, checker, build-chats, da-chats, overnight-runner, inspector, stack-repairer, family-arcade, kids-ed, cbrain-ui-app. *Assumed.*

## What we could use it for

**Now** (Inferred):
- A checklist for the build machine's own skills: which of the twelve the night builds and checker already follow, and which they skip.
- A rule set aimed at agent habits (not style) for the TypeScript repos the night builds touch.

**Later** (Inferred; Tech Scout):
- A night build on any Vercel-hosted code repo is stopped by its own typed checks before anyone uses it, and a failing check comes back the same night as a revision instead of a broken app. Joins this practice's back pressure (typecheck in each repo's `prebuild`, the pattern cbrain-ui-app already runs since Build 79, plus an agent-habit rule set as warnings) with night-builds and overnight-runner (step 5 logs a red deploy; step 5a revises and never leaves it red), checker, family-arcade, kids-ed and project-state-mcp, s07 and b06. First: those repos get typecheck scripts, and the night run's deploy check names more Vercel projects than cbrain-ui. *Inferred.*
- Slow decay in the code shows on the stack map before it hurts: each night build records the rule set's warning count for the repo it changed, and a dot turns amber when a repo's count keeps climbing. Joins the rule set with night-builds, stack-inspector, cbrain-ui-app (the stack map), agent-event-ledger (one record per build step), s10 and b15. First: one repo carries the rule set, and the count is written where stack-inspector reads. *Inferred.*
- Left out: a review share by stakes (a sample of night-build diffs shown to Charles); decision CB-792 and the charter keep checking by use, so it waits until decay shows. *Inferred.*

**Cannot:**
- Buy it. The talk's own point is that verification is yours to define. *Published.*
- Use Slop Code Bench on our repos directly: it is a benchmark of models, not a checker for one codebase. *Published / Assumed.*

## What we checked

| Fact | Finding | Mark |
|---|---|---|
| Speaker | Dex Horthy, HumanLayer co-founder, now at Factory; earlier wrote "12 Factor Agents" and an essay "Why Software Factories Fail" in HumanLayer's public repo | Published |
| Talk | "12 Rules for a Software Factory That Doesn't Ship Slop", AI Engineer channel, late Nov 2026 | Published |
| Licence and price | Ideas are free. Anti Slop rules: MIT, copied into the repo (no npm package); its README now recommends Cloudflare's oxlint config instead | Published |
| Runs with no screen | Yes: everything is files, scripts and checks | Assumed |
| Newness | Practice from late 2026; the manifesto and benchmark data were released the week of the talk | Published |
| Tech Scout | Seated 2026-12-13 (night catch-up, full mode): could_unlock and the Later line filled, all Inferred | — |

## What else does this job

- **What Claude does today:** night builds pick briefs from a queue, a fresh-context checker grades each feature against a rubric, experts seat on each night build and revise it, and Charles's corrections are folded back into the experts each night (agent-library `skills/night-run`, `skills/checker`). *Published* (our files).
- **Ash Hart's skills** (shelf row `ashhart-skills`): an evidence receipt on every "done". Overlaps rule 11. *Published* (lab record).
- **Cloudflare's Codex**: written engineering rules turned into lint packages plus an AI reviewer in CI. *Published.*

## What others are building with it

1. **Cloudflare engineering** (Timo Reimann, blog, 2026-08-04): standards as RFCs, mechanical rules as oxlint packages, an AI reviewer that blocks merges on "must" rules. Reports about 230,000 findings flagged, 16,000 blocking. Shown working with numbers. https://blog.cloudflare.com/engineering-standards-enforcement/ *Published.*
2. **Rick Cogley, eSolia** (dev.to, 2026): "engineering backpressure" across about ten SvelteKit repos: oxlint, ESLint with custom rules and ast-grep rules synced from one central repo. Says the rules caught SQL injection and unbounded queries the linters missed; no counts. https://dev.to/rickcogley/engineering-backpressure-keeping-ai-generated-code-honest-across-10-sveltekit-repos-3foi *Published.*

## Requirements check

**family-arcade** (game factory: one-shot game, kids' feedback, Launch, saves, phones):
- Back pressure before the kids play: **yes, already**, because of the arcade's robot live check and `check-game`. *Published* (our files).
- Rule-based slop checks: **not this tool's job** for one-file games with no build step. *Assumed.*

**arch-renders, game-dev:** not this tool's job. *Assumed.*

## Risks and cover

- **Rules that block too much** slow night builds. Cover: start with rules as warnings in one repo. *Assumed.*
- **A rule set copied in goes stale.** Cover: one home for it, synced, as Cogley does. *Published / Assumed.*
- **The talk is partly a pitch** for Factory and its own tools. Cover: take the rules, not the product. *Assumed.*

## If adopted

- **What gets built:** a twelve-rule check of the build machine's skills; the missing typecheck and test scripts in the TypeScript repos; one agent-habit rule set tried as warnings in one repo.
- **Dollars:** $0.
- **Your hours:** none beyond reading the result.
- **Proof of done:** each TypeScript repo runs typecheck and tests; a month of night builds shows the rule set's findings fixed, not suppressed.

All *Assumed.*

## Test run, if we do one

- **Test problem:** which of the twelve rules the build machine follows today, read from its own skill files and repos.
- **Input:** agent-library skills, AGENT.md and references; the local copies of the code repos the night builds change.
- **Variants:** the harness as it is; one TypeScript repo with an agent-habit rule set added as warnings.
- **Questions only a test can settle:** how many repos have typecheck, test and lint scripts today; whether the rule set finds anything real in our code.
- **Run place:** the chat workspace.

## Sources

- Talk transcript: "12 Rules for a Software Factory That Doesn't Ship Slop — Dex Horthy, Factory", https://www.youtube.com/watch?v=-NFMsM2y0Vk (read 2026-12-08)
- https://www.sean-weldon.com/blog/2026-11-28-12-rules-for-a-software-factory-that-doesnt-ship-slop-dex-horthy-factory (talk summary)
- https://github.com/humanlayer/advanced-context-engineering-for-coding-agents/blob/main/wsff.md ("Why Software Factories Fail")
- https://raw.githubusercontent.com/dmmulroy/anti-slop/main/README.md
- https://slopmanifesto.com
- https://blog.cloudflare.com/engineering-standards-enforcement/ · https://dev.to/rickcogley/engineering-backpressure-keeping-ai-generated-code-honest-across-10-sveltekit-repos-3foi
- agent-library `skills/night-run`, `skills/checker`, `lab/shelf/ashhart-skills.md`; cbrain `docs/advisor/stack-briefing.md`, `concepts/harness-map.md` (read 2026-12-08)
