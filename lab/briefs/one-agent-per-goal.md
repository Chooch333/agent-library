---
title: "Standing Agents That Own One Goal and Wake Themselves - One Agent per Goal (Kavak)"
type: discovery-brief
discovered: 2026-12-16
tools: [one-agent-per-goal]
brief_url: ""
draft: false
mode: unattended
---

# Standing Agents That Own One Goal and Wake Themselves - One Agent per Goal (Kavak)

Discovery Brief · 2026-12-16 · unattended first look

Judged for the harness's long jobs: work that waits days between steps and needs something to remember the goal, pick its next step and wake up again. The question is whether one standing agent per goal would do that better than today's timed jobs. Read from the talk's transcript ("Kavak's Playbook for Rebuilding a Company Around AI", a16z channel), not watched. The speaker is quoted briefly and by name.

Evidence marks: **Published** = from the talk's transcript or another source checked today. **Assumed** = our judgment. **Inferred** = Claude's own answer to a use-case question, given unattended. Nothing here is Tested.

## What it is

Kavak buys, repairs, sells and finances used cars in Latin America. Alejandro Maza Ayala, its chief product and AI officer, describes how it moved from agents that each do a task to **one agent per customer**. This is a technique, not a product: no code, tool name or design document came with the talk. *Published.*

The pieces, *Published* (transcript):

- **One agent owns one customer and one long goal.** The goal is that customer's value over time, not a single sale. The agent chooses its own steps.
- **Its own small computer.** Each agent runs in a virtual machine (a walled-off computer made in software) with its memory, its tests, its goal and one command line that reaches every company tool.
- **It sets its own alarm.** An agent wakes, works for three minutes or three days, sets an alarm for its next task and sleeps.
- **No flow chart.** Kavak ran tens of thousands of agents arranged in fixed graphs, then threw that away when a stronger model arrived. Maza Ayala says the graph "will constrain this level of intelligence".
- **Tests get half the effort.** Kavak spends about as much time and money on evals (scored tests of an agent's work) as on the agents. The first score is the real result, such as whether the customer bought, not calls or minutes. Good tests are the brakes that make speed safe.
- **Help comes back to the agent.** A stuck agent asks a person for help and then carries on with the case. Handing the case away loses the lesson.
- **Spending is ranked.** Best is model use tied to a result. Next is use judged indirectly. Last is use nobody can account for.

## Verdict by tool

| Tool | Verdict | Come back when |
|---|---|---|
| One agent per goal (technique) | Shelf | test run: one standing goal kept as a small record and woken several times, scored against today's project folder plus a wake line, and a plain timed job. The separate-computer half waits until a goal must run untrusted code or hold its own files |

Not Never. It is a pattern Claude can follow with no screen, no licence applies, and nothing found makes it unsafe by nature. *Assumed.*

## Where it fits

**Harness:** s10 (iterate alone: the agent picks its next wake-up), s04 (plan pieces: the goal and what was learned live outside the chat), s07 (check: a score tied to the result), s03 (you react: ask, then carry on). Blocks: b02 (project folder: the goal record), b03 (wake-up set), b04 (stop inbox), b06 (planner, builder, checker), b17 (rubric per domain). b20 (virtual PC) only for the separate-computer half. *Assumed.*

**Stack parts, by id** (*Assumed*):
- **Would build on:** overnight-runner and night-builds, whose wake lines already hold a dated "do this next" instruction, and the standard project folder, where a goal record would live (project-state holds its wake line).
- **Would stand beside:** project-manager, stack-chief-of-staff, chief-engineer and dean. Each minds an area when asked; none wakes itself for one goal.
- **Would score it:** checker and inspector.
- **Not a fit for:** collector, nightly-loader and video-reader. They do the same short job on many items, where a timer is simpler and cheaper.

It would replace nothing today.

## What we could use it for

**Now** (Inferred):
- Extend the standard project folder so one long-waiting job has a goal record: the goal, the result that counts as success, what was tried, what was learned, the next wake-up and a stop date. Each wake reads it, does one step and writes it back.
- Close the help loop: when a job stops on a question, the answer goes back to the same job with its history, and the lesson is written down.
- Score a standing job by its result (finished, fixed, used), not by how often it ran.

**Later** (Inferred; Tech Scout):
- **Hand over a result, not only a build.** Afterward you could say "this stays fixed" and have one goal look after it. It stays open after the fix ships and wakes on dates it picks. Each time it checks the real result, then closes or drafts the next small fix, knowing what was already tried.
  - **Joins:** the standard project folder (b02), wake lines (b03), overnight-runner, night-builds, project-state, stack-inspector, shelf and checker.
  - **Why it matters:** an earlier lab test found 7 of 8 named follow-up plans never ran. Since 2026-12-08 the night run raises a card for these, but it does not own the result.
  - **What must change first:** the project folder must accept a goal with no last step. That means a result to watch, a cap on wakes and a stop date. It also needs a rule for when a goal may queue its own small fix.
  - **Limits:** it would ride the existing night run, with no new timer, so it wakes at most once a night. Start with one goal. It suits results a script can read, such as a status light, not matters of taste.
- **Left out:** waking a goal the moment a reply or outside event arrives. The `vercel-eve`, `dbos` and `zapier-next-gen-zaps` rows already carry that idea.

**Cannot:**
- Be installed. Kavak published no code, so each piece has to be built or rented. *Assumed, from finding none.*
- Learn the way Kavak's agents do. Their feedback comes from a very large number of customers and quick sale results. A one-person stack has few repeats, so a score moves slowly. *Assumed.*
- Wake on an outside event today. The stack's wake lines fire on a date; lines that wait only for an event have nothing to fire them. *Published (our night-run skill).*

## What we checked

| Fact | Finding | Mark |
|---|---|---|
| Who | Kavak; Alejandro Maza Ayala, chief product and AI officer. The a16z episode page is dated 2026-08-10 | Published |
| Standing | Kavak's own account, told on a show run by an investor in it. No independent check of its figures was found | Published / Assumed |
| Scale claimed | 96% of customer interactions and 95% of transactions handled by agents; between 100,000 and 200,000 agents started a day | Published |
| Results claimed | Agents convert 2.1 times as well as the human team; customer satisfaction tripled. No method or comparison group was given | Published |
| "AI CEO" trial | One city, six weeks in when recorded. The first-month goal was double the profit; it reached 1.5 times and missed the goal | Published |
| The hard part | One host says the change "didn't work for a year" and needed dramatic downsizing; the speaker agrees | Published |
| Version, licence | None: a technique | Assumed |
| Price | $0 for the idea. Kavak gave no cost per agent. Renting the pieces costs money; prices were not checked | Published / Assumed |
| Runs with no screen | Yes for the record, the timer and the steps, with tools the stack has | Assumed |
| Ready-made pieces | Cloudflare's `agents` package (0.37.0, 2026-12-15, MIT): each agent keeps its own memory and alarm and uses no compute asleep. Fly.io Sprites: a small computer per agent that sleeps, wakes and rolls back. Claude Managed Agents: timed runs, in public beta when announced in June 2026 | Published |
| Reading | Full transcript (automatic captions); 12 pages requested, 10 returned; built-in web search used five times; one package registry lookup | — |
| Tech Scout | Seated by the night session (Expert Desk, mode B). One possibility kept: a goal that stays open after a fix ships and checks that the result holds. The standard project folder and wake lines already cover much of the record and the wake-up | Inferred |

## What else does this job

- **What Claude does today:** the standard project folder gives a large project its own record, progress log and separate checker, and a wake line can resume it on a date the session sets. It ends when its feature list passes. Nothing keeps a goal open afterward to check that the result holds. *Published (our project-folder, wake and night-run skills) / Assumed.*
- **`vercel-eve` (shelf):** a framework for an always-on agent with lasting sessions and waits. It could host one such agent; it does not say how to split work by goal. *Published (our shelf) / Assumed.*
- **`dbos` (shelf):** parks a coded job at an exact step and resumes it. It suits fixed steps, not an agent that picks its next step. *Published (our shelf) / Assumed.*
- **`zeta` (shelf):** wakes agents on events and checks handoffs between them. Work is split by job, the arrangement Kavak moved away from. *Published (our shelf) / Assumed.*
- **`agent-enablement` (shelf):** covers the same lesson about fixing the system after a miss, without the standing goal. *Published (our shelf) / Assumed.*
- **`claude-dreaming` (shelf):** tidies memory across many sessions. It could clean the goal records; it does not act on them. *Published (our shelf) / Assumed.*

## What others are building with it

Close relatives of the pattern, not copies of Kavak's system. All *Published*.

- **PostHog** (Cleo Lant and Alessandro Pogliaghi, https://posthog.com/blog/cloud-agents-runtime, 2026-10-08) joined agents in rented virtual machines to a job engine (Temporal), Postgres and Slack. The machine can die and the run carries on, because nothing important lives only inside it. They describe it running in their own products. Their agents are split by task, not by customer.
- **Cosal** (Robin, GitHub user RobinLmn, https://github.com/RobinLmn/cosal, no date shown) joins one small virtual machine per person's agent with Supabase and a schedule the agent writes for itself. The code can be read but not reused: all rights reserved. Its page describes screenshots; we did not see it run.
- **Agent37cloud** (Vishnu K, https://www.indiehackers.com/post/what-changed-after-giving-every-customer-their-own-ai-agent-f45f986520, 2026-06-25) gives each customer an agent through one call. The post says mixed-up memory bugs went away and cost followed activity, not the number of customers. They sell this service, and the post shows no demo.

## Requirements check

No listed speed run needs it. arch-renders, family-arcade, game-dev, maker-build and revit-model-states are about making things in sessions, not minding a goal for weeks. **Not this tool's job** for each. *Assumed.*

## Risks and cover

- **An agent told to raise a number may push too hard.** A goal such as "maximise value" can reward pestering or cutting corners. Cover: name what it must not do, cap wakes and messages, and keep money, deletions and outside messages behind a yes. *Assumed.*
- **Standing agents pile up.** Each wake uses the weekly model pool even when nothing changed. Cover: a cap on open goals, a stop date on each, and a cheap script that checks for change before waking the agent. The stack's own hourly wake check was retired in November 2026 because nothing had come due, so standing goals should ride the night run and stay few. *Published (our wake skill) / Assumed.*
- **One command line to every tool is a lot of reach.** Cover: give each goal only the tools it needs, and treat text from outside as untrusted. PostHog blocks unapproved web addresses at the network, not only in the prompt. *Published / Assumed.*
- **Separate agents drift apart.** A reader of the Agent37cloud post warns that a bad change then shows up as scattered complaints. Cover: record which skill version each wake used. *Published / Assumed.*
- **The agent marks its own work.** Cover: a separate checker reads the result, as checker does now. *Assumed.*

## If adopted

- **What gets built:** a standing-goal option in the project folder template, a rule in the night run that wakes a goal, does one step and sets its next date, and a score line the inspector reads.
- **Dollars:** $0 with the existing subscription and timers. Separate computers or a hosted agent service would be a separate money question.
- **Your hours:** under one, to name the first goal and what counts as success.
- **Proof of done:** one goal runs across several wakes with no chat open, each wake builds on the last, a question is answered and the same goal resumes, and it stops on its stop date.

All *Assumed.*

## Test run, if we do one

- **Test problem:** does a goal record with self-chosen wake-ups finish a multi-step job better than a fixed timed job that starts fresh?
- **Input:** one made-up goal with a clear finish (for example, get three stale pages in a sample folder brought up to date), a scripted folder that changes between wakes, and one blocked step that needs an answer.
- **Variants:** goal record vs today's project folder plus a wake line vs fresh start each time; self-chosen next wake vs a fixed daily one; an answer returned to the same goal vs handed to a new job.
- **Questions only a test can settle:** whether the agent repeats steps it already did; whether it picks sensible wake times; whether it stops when the goal is met; how much reading each wake costs as the record grows.
- **Run place:** the chat workspace (local files and a simulated clock; no sign-in, no money).

## Sources

- Talk transcript: "Kavak's Playbook for Rebuilding a Company Around AI", a16z, https://www.youtube.com/watch?v=n34CIw3gk1k (read 2026-12-16)
- https://a16z.com/podcast/the-self-improving-company-kavaks-ai-playbook/ (2026-08-10)
- https://a16z.com/es/announcement/invirtiendo-en-kavak/ (a16z's post on investing in Kavak; seen by title in search, not opened)
- https://developers.cloudflare.com/agents/concepts/agentic-patterns/long-running-agents/ · npm registry entry for `agents`
- https://fly.io/agents-need-a-computer · https://www.morphllm.com/long-running-agent-sandbox
- https://claude.com/blog/whats-new-in-claude-managed-agents (2026-06-09)
- https://posthog.com/blog/cloud-agents-runtime · https://github.com/RobinLmn/cosal · https://www.indiehackers.com/post/what-changed-after-giving-every-customer-their-own-ai-agent-f45f986520
- Requested but not readable: two news pages on Kavak (descubre.vc and thelogisticsworld.com). Airbyte's "One Agent Per Customer" (two addresses) returned only its headings, so it is not used
- cbrain `docs/advisor/stack-briefing.md` (generated 2026-12-14), `concepts/harness-map.md`; agent-library `lab/README.md`, `lab/speed-run.md`, `skills/night-run/SKILL.md`, `skills/project-folder/SKILL.md`, `skills/wake/SKILL.md`, shelf rows `vercel-eve`, `dbos`, `zeta`, `agent-enablement`, `claude-dreaming` (read 2026-12-16)
