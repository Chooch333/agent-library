---
title: "Attention-Paced Building - Workshop Before the Software Factory"
type: discovery-brief
discovered: 2026-12-08
tools: [workshop-before-factory]
brief_url: ""
draft: false
mode: unattended
---

# Attention-Paced Building - Workshop Before the Software Factory

Discovery Brief · 2026-12-08 · unattended first look (catch-up)

Judged for how the harness spends the one thing that does not grow with better models: the person's attention, across many projects started and few kept up. Read from the talk's transcript (AI Engineer channel, about 20 minutes) and the speaker's public pages.

Evidence marks: **Published** = from the talk's transcript or the maker's own pages, checked today. **Assumed** = our judgment. **Inferred** = Claude's own answer to a use-case question, given unattended. Nothing here is Tested.

## What it is

A practice, not a product. Armin Ronacher (Earendil, which works on the Pi coding agent) argues for building the craftsman's workshop before the software factory: use agents to make more ambitious, higher-quality software, not simply more of it. *Published.*

His evidence is his own Pi sessions over a year: *Published.*
- Pi's core (four tools: read, write, edit, bash) has not changed, yet it does far more, because the models got better. Plugins once needed (an "autoresearch" loop) are now unnecessary.
- The corrections he has to make fell with each model. The 90th-percentile time an agent runs on one task rose from about 2.5 minutes (December 2025) to 14 minutes or more.
- His prompts per day stayed flat (about 120–190) while agent working time grew to many times his working day.
- He started 141 repositories in a year but kept up only 10–15 (committed on more than five days and came back to).

His conclusions: *Published.*
1. **Human attention is the limit**, not the model. Starting is cheap; maintaining is not.
2. **Know when to push back.** An agent is rewarded for finishing the goal, not for a system that still fits together later.
3. **Stay within your understanding.** His habit: at about 70% of a task, before the agent verifies, have it write a short executive summary and a typeset HTML page explaining what it did, since he no longer reads most code.
4. **Few dependencies, but no uncontrolled growth.** Write more yourself, yet keep to shared standards and file formats, and work with other people (upstream a fix) instead of forking everything.
5. **Strive for excellence:** verified, faster, memory-safe software.
6. **Harness directions:** durable agents that can stop, suspend and resume (cheaper "flex" model pricing can mean minutes with no tokens); **code mode**, where the agent writes a small script that calls many tools at once instead of one call at a time; and cheap **classifier models** at each branch point of such a script.

"Now that we can build everything, maybe we should not." *Published.*

## Verdict by tool

| Tool | Verdict | Come back when |
|---|---|---|
| Workshop before factory (attention-paced practice) | Shelf | test run: measure the harness's own "started vs kept up" and check its skills against the six conclusions |

Not Never: free, nothing to install. *Assumed.*

## Where it fits

**Harness:** s03 (you react), s04 (plan pieces), s10 (iterate alone), s11 (deliver and record); b02 (standard project folder), b04 (stop inbox), b06 (planner, builder, checker). *Assumed.*

**Stack parts, by id:** chats, build-chats, night-builds, overnight-runner, inspector, project-state, agent-library, stack-chief-of-staff, chief-engineer, family-arcade, kids-ed. *Assumed.*

## What we could use it for

**Now** (Inferred):
- Count, for the harness's own skills and repos, how many were started and how many are kept up, as he did for his repositories.
- A short "what I did" page from long builds before they verify, so the person can judge without reading code.

**Later** (Inferred; Tech Scout):
- A long job that waits on something slow (a full-size render, a reply, later a print) parks at that step and picks up there when the wait ends, instead of a later night re-running it from the top. Joins the durable-run pattern with overnight-runner and night-builds, the wake lines night-run step 6c reads from project-state (an event-only line waits today; nothing fires events yet), agent-event-ledger (one event per step as the resume point), b03 and s10. First: something fires events for event-only wake lines, and the night run writes one event per step. *Inferred.*
- Each month the Inspector's walk names which skills are kept up, which sit untouched and which keep drawing corrections, and the idle ones are kept, merged or retired, so each session loads fewer skills and the night's usage stretches further. Joins this row's started-vs-kept-up count with agent-enablement's human-touches count, inspector, agent-library, project-state (correction decisions) and agent-usage-habits (load only the skills a job needs). First: the count runs in the Inspector's walk (this row's when). *Inferred.*
- Left out: code mode with cheap classifiers sorting many items in one script. It waits on a night session that can start a lighter-model helper (agent-usage-habits' measured week), and a classifier on a paid model is a new meter for c-stack. *Inferred.*

**Cannot:**
- Make the models pace themselves: the pacing is the person's and the harness's job. *Assumed.*
- Use Pi's own extensions as-is inside claude.ai; they are for the Pi agent. *Published / Assumed.*

## What we checked

| Fact | Finding | Mark |
|---|---|---|
| Speaker | Armin Ronacher, Earendil; writes at lucumr.pocoo.org; uses the Pi coding agent, written by Mario Zechner, almost exclusively | Published |
| Talk | "Build the Workshop Before the Software Factory", AI Engineer Code 2026, reported 2026-11-26 | Published |
| Licence and price | A practice: free. Pi: open source on GitHub (badlogic/pi-mono) | Published |
| Runs with no screen | Yes: habits and scripts | Assumed |
| Tech Scout | Seated 2026-12-12 (night catch-up, full mode): could_unlock and the Later line filled, all Inferred | — |

## What else does this job

- **What Claude does today:** the step-in scorer counts each time Charles had to correct a chat (his "corrections" graph); the night run resumes an interrupted build the next night; Next steps cards and the close-out rule keep what waits on him short. *Published* (our files).
- **12 Factor Factories** (shelf row `anti-slop-factory-practices`): the factory side of the same question. *Published* (lab record).

## What others are building with it

1. **Tobias Lütke, Shopify** (2026-03-13, via Simon Willison): Pi running an autoresearch loop that sped up Shopify's Liquid template engine; the pull request lists 93 commits from about 120 experiments and a 53% benchmark gain. Shown working. https://github.com/Shopify/liquid/pull/2056 *Published.*
2. **Prime Radiant with Simon Willison** (2026-11-17): sandbox servers that Pi, Claude Code or Codex call to run code outside the agent; screenshot and three released versions, no full Pi session shown. https://blog.primeradiant.com/external-sandboxes-for-coding-agents/ *Published.*

Neither uses the attention practice itself; that part has no outside users found. *Published* (search).

## Requirements check

**family-arcade** (one-shot games, kids' feedback, Launch): **yes in concept**: the arcade is many small things started, and the practice asks which to keep up. Kids' feedback is the "push back" step. *Assumed.*

**arch-renders, game-dev:** not this tool's job. *Assumed.*

## Risks and cover

- **Measuring activity mistakes "finished" for "abandoned"**: a skill nobody edits may simply work. Cover: read the untouched ones before calling them stale. *Assumed.*
- **More summaries cost attention too.** Cover: one short page per long build, not per step. *Assumed.*

## If adopted

- **What gets built:** a monthly "started vs kept up" count for skills and repos in the Inspector's walk; a short summary page from long builds before they verify.
- **Dollars:** $0.
- **Your hours:** a few minutes a month reading the count.
- **Proof of done:** the count is read each month, and each untouched part is kept, merged or retired.

All *Assumed.*

## Test run, if we do one

- **Test problem:** how many of the harness's parts were started and how many are kept up, and which of the six conclusions its skills already follow.
- **Input:** agent-library's commit history per skill (GitHub API, read-only) and its skill files.
- **Variants:** kept up over the last 30 days and the last 60 days.
- **Questions only a test can settle:** the real started-vs-kept-up ratio; which conclusions the files already follow.
- **Run place:** the chat workspace.

## Sources

- Talk transcript: "Build the Workshop Before the Software Factory — Armin Ronacher, Earendil", https://www.youtube.com/watch?v=JNexz3Tbiu8 (read 2026-12-08)
- https://aiweekly.co/alerts/ronachers-pi-audit-human-attention-caps-ai-code-gains
- https://lucumr.pocoo.org/2026/1/31/pi/
- https://simonwillison.net/tags/pi/ · https://github.com/Shopify/liquid/pull/2056 · https://blog.primeradiant.com/external-sandboxes-for-coding-agents/
- agent-library `skills/step-in-scorer`, `skills/night-run`, `references/charter.md`; cbrain `docs/advisor/stack-briefing.md`, `concepts/harness-map.md` (read 2026-12-08)
