---
title: "Fixing the System That Builds - Agent Enablement (fix the system, shared harness, human-touch count)"
type: discovery-brief
discovered: 2026-12-11
tools: [agent-enablement]
brief_url: ""
draft: false
mode: unattended
---

# Fixing the System That Builds - Agent Enablement

Discovery Brief · 2026-12-11 · unattended first look

Judged for how the harness's build machine gets better over time: whether agent mistakes are fixed once in the shared skills and rules (the "system") rather than patched by hand in each build, and how that is measured. Read from the talk's transcript (AI Engineer channel, about 15 minutes), the conference's slide notes, and the speaker's and his company's public pages. The talk is a shared YouTube video, so it was read from its transcript only.

Evidence marks: **Published** = from the talk's transcript, its slides or the maker's own pages, checked today. **Assumed** = our judgment. **Inferred** = Claude's own answer to a use-case question, given unattended. Nothing here is Tested.

## What it is

A practice, not a product. Patrick Debois (Tessl; known for coining "DevOps") argues that tuning one agent (prompts, harness, context, tool servers, evals) is becoming table stakes, and that the gain now comes from organising people and shared parts around agents. He calls the function **Agent Enablement** and walks it up four levels: the agent, the team, the platform, the organisation. He says himself the talk is organisational, not technical. *Published.*

The practices he teaches: *Published.*
1. **Fix the system, not the code.** When an agent's output is wrong, do not patch the code; improve the context, harness and loops that wrote it ("build the thing that builds the thing"). Keep the usual engineering practice: tests, docs.
2. **Put the skeptics on the harness.** People who complain about agent quality are the right ones to write better context and checks.
3. **New ceremonies.** Planning routes well-defined work straight to agents and sends thin-context work back to people to break down. The retro asks where the agents went wrong and what to change in the system next cycle.
4. **Maturity stages:** prompting → context → harness → loops. The lead sets the pace, e.g. "stop prompting; make the context reusable".
5. **Two measures.** *Human touches* per change (corrections, review comments, manual fixes) should fall as the system improves; the *multiplier* is how widely one fix is shared, so one gain helps every user. His fuller notes call the first "turns per task".
6. **Platform:** a shared registry of skills, harnesses and context with a named owner per area, tested, modular and security-scanned, offered as a small catalogue of "paved roads" instead of forks; show each team what its agent runs cost.
7. **Dim factory, not dark factory:** choose per feature how much autonomy to allow, and invest in audit, verifiers and situational awareness where it runs alone.
8. **The lasting edge is captured knowledge** in skills, context and harness: "continuous learning" as the successor to continuous delivery.

He mentions a website listing these patterns, still being written. *Published.*

## Verdict by tool

| Tool | Verdict | Come back when |
|---|---|---|
| Agent enablement (practice) | Shelf | maybe, when the harness has a with-and-without check for a skill change (b17), or a second person or team starts sharing the harness's skills, so the team and platform levels apply |

Not Never: a practice, free, nothing to install. *Assumed.* Most of the talk is about teams and organisations; the harness has one person and his agents, so only the agent-level practices (1, 3, 4, 5) apply today. *Assumed.*

## Where it fits

**Harness:** s02 (pick lane: each session starts knowing nothing), s04 (plan pieces), s10 (iterate alone), s11 (deliver: lessons vanish with the session); b06 (planner, builder, checker), b16 (one skill per tool pack), b17 (rubric per domain). *Assumed.*

**Stack parts, by id:** agent-library and chat-protocol (the shared skills and rules, the "system" to fix), build-chats, da-chats and night-builds (where work is routed to agents), checker, inspector and inspector-repairer (the weekly look at what went wrong, close to his retro), project-state (where corrections and lessons are kept), expert-ce. *Assumed.*

## What we could use it for

**Now** (Inferred):
- Read the harness's own loop against practice 1: when a build or chat is corrected, how often does the correction land as a skill or rule change rather than a one-off fix.
- Use "human touches per build" as one number for the night builds: corrections, reopened plans and punch items per finished build, by month.
- Treat the Inspector's weekly walk explicitly as the agent retro (practice 3): its output is a system change, not patched code.

**Later** (Inferred):
- A with-and-without check on every skill or rule fix, by replay: when a correction lands as a change in agent-library or chat-protocol, replay the recorded nights where the same mistake needed a human touch against the changed skill, and see whether the touch would still have been needed. Joins this practice with the agent-event-ledger shelf row (replay from recorded nights), inspector-repairer (writes the weekly fixes), overnight-runner and night-builds (the runs replayed), project-state (correction decisions as the touch count) and inspector (reads the trend). First the night run must write one event per step and keep model answers (agent-event-ledger's when), and each correction decision must name the skill or rule it changed. The result is evidence beside the fix, not a gate: a skill is active the day it is built.
- Touches per build steering the night run's routing (practice 3): briefs in an area whose builds keep needing touches go back to a Design Assist chat to be broken down instead of being tagged Overnight, with a cost line per night run (agent-usage-habits) beside each count. Joins shelf, overnight-runner, da-chats and project-state, and context-as-code's plan flags once they run where plans are written.

**Cannot:**
- The team and organisation levels (hiring, champions, paved-road catalogues across teams, approval of shared skills between teams) have no counterpart in a one-person harness today. *Assumed.*
- The talk gives no exact metric formulas; his own notes say the measures are still vague. *Published.*

## What we checked

| Fact | Finding | Mark |
|---|---|---|
| Speaker | Patrick Debois, at Tessl; organised the first DevOpsDays (2009), co-author of the DevOps Handbook; writes at jedi.be | Published |
| Talk | "Coding Agents Don't Scale Themselves. Neither Do Your Teams.", AI Engineer Summit San Francisco 2026; the same material, longer, was given at AI Native DevCon London 2026 as "Agent Enablement" | Published |
| Age | The ideas date from his 2025–2026 posts (Context Development Lifecycle, Context Flywheel, CI/CD for Context); the enablement framing is new this year and, by his own account, not finished | Published |
| Licence and price | A practice: free. His company's product, Tessl, is a skills registry and governance platform: Free ($0, 1,000 credits a month), Team ($100 a month), Enterprise (custom) | Published |
| Runs with no screen | The practice: yes, habits and scripts. Tessl: has a command-line tool (`npx tessl`) | Published / Assumed |
| Product shown in the talk | None. Tessl is named only as his employer; no tool is demonstrated | Published |
| Reading | Transcript, the conference's slide notes, one talk outline, the speaker's site, Tessl's registry, docs and pricing pages (7 pages) | — |
| Tech Scout | Seated (Tech Scout, full, 2026-12-11); `could_unlock` filled on the shelf row | — |

## What else does this job

- **What the harness does today:** correction decisions and lessons are logged in project-state; the step-in scorer counts corrections; the Inspector and Repairer turn weekly findings into fixes in agent-library; the night run tags well-scoped briefs Overnight and builds them unattended, which is practice 3's routing. *Published* (our files).
- **Shelf rows on the same ground:** `context-as-code` (typed context handed to every session, checked by a validator), `workshop-before-factory` (already counts corrections; attention as the limit), `anti-slop-factory-practices` (back-pressure checks before a human looks), `agent-usage-habits` (cost per run). This talk adds the "fix the system, count human touches, share the fix" frame across them. *Assumed.*
- **Tessl** (the speaker's company): a registry and package manager for agent skills, with best-practice scoring, Snyk security scans, with-and-without evals of a skill's impact, observability of where skills activate, and policies for which skills a workspace must install. It is the product version of practice 6. *Published.* For one person, agent-library already plays the registry role; the eval piece is what it lacks. *Assumed.*

## What others are building with it

Searched; no outside user found showing the practice joined to another tool and working. Results were the maker's own pages (Tessl registry entries and blog). The closest is the maker's own use: AI Native DevCon's talks published as installable skills in Tessl's registry, including this talk's outline. https://tessl.io/registry/ainativedev/aidevcon-2026-ldn *Published.*

## Requirements check

**arch-renders, game-dev, family-arcade, maker-build, revit-model-states:** not this tool's job. It is about how the build machine that serves every speed run improves, not about any one speed run's output. Serving no speed run directly is not a reason for Never. *Assumed.*

## Risks and cover

- **Counting touches rewards fewer corrections, not better work.** A person who stops correcting would look like progress. Cover: read the count beside what shipped and what was reopened, never alone. *Assumed.*
- **Fixing the system for every mistake grows the skills without end.** Cover: a fix goes into a skill only when the same mistake shows up more than once (the retro's job). *Assumed.*

## If adopted

- **What gets built:** a monthly human-touches-per-build count for night builds and build chats from project-state, and a "landed as a system change?" mark on each correction decision; later, a with-and-without check for skill changes.
- **Dollars:** $0 for the practice. Tessl would need a price yes first, and is not needed for a one-person harness.
- **Your hours:** a few minutes a month reading the count.
- **Proof of done:** the count is read monthly, and its trend falls while builds shipped hold steady.

All *Assumed.*

## Test run, if we do one

- **Test problem:** does the harness fix the system or the code? For the last 30 days of night builds and build chats, count the human touches per finished build and how many corrections became a skill or rule change.
- **Input:** project-state plans, decisions tagged as corrections, punch items and lessons for 30 days; agent-library commit history for the same days (read-only).
- **Variants:** night builds against build chats; by speed run or project.
- **Questions only a test can settle:** the real touches-per-build number; what share of corrections landed as a system change; whether repeated corrections cluster in a few skills.
- **Run place:** the chat workspace.

## Sources

- Talk transcript: "Coding Agents Don't Scale Themselves. Neither Do Your Teams. — Patrick Debois, Tessl", https://www.youtube.com/watch?v=zCJtYuqwm7E (read 2026-12-11)
- Slide notes: https://ai.engineer/talks/zCJtYuqwm7E-coding-agents-dont-scale-themselves-neither-do
- Talk outline (London version): https://tessl.io/registry/ainativedev/aidevcon-2026-ldn/files/talk-debois-agent-enablement/outline.md
- Speaker's site: https://www.jedi.be/
- Tessl: https://tessl.io/registry · https://docs.tessl.io/ · https://tessl.io/pricing
- agent-library `lab/shelf/` (context-as-code, workshop-before-factory, anti-slop-factory-practices, agent-usage-habits), `lab/speed-run.md`; cbrain `docs/advisor/stack-briefing.md` (read 2026-12-11)
