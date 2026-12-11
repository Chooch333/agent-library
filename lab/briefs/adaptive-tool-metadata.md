---
title: "Self-Tuning Tool Use - Adaptive MCP (learned tool metadata)"
type: discovery-brief
discovered: 2026-12-08
tools: [adaptive-mcp]
brief_url: ""
draft: false
mode: unattended
---

# Self-Tuning Tool Use - Adaptive MCP (learned tool metadata)

Discovery Brief · 2026-12-08 · unattended first look (catch-up)

Judged for the harness's unattended runs: whether the steps and tools they call could learn, from their own history, which ones fail, cost or need a person, and adjust routing, retries and approvals. Read from the talk's transcript (Agentic AI Foundation channel, MCP Dev Summit Seoul, about 25 minutes), the speaker's slides, project site and repo page.

Evidence marks: **Published** = from the talk's transcript or the maker's own pages, checked today. **Assumed** = our judgment. **Inferred** = Claude's own answer to a use-case question, given unattended. Nothing here is Tested.

## What it is

Kemal Elmizan (lead software engineer at GoTo, Indonesia) argues that people think in goals ("fix this outage"), agents act in tool calls, and the layer between them is where most agent systems keep their logic, usually as tangled glue code. **MCP** (Model Context Protocol, the standard way to hand an AI model a set of tools) gives each tool a clear boundary with a name and description, which is the natural place to attach more facts about it. *Published.*

He weighs three ways to fill the gap: hierarchies (intent → workflow → skill → tool) go stale as organisations change; fixed workflows can't meet new problems; hand-written metadata on tools (risk, owner, needs approval) becomes stale documentation. His answer is **adaptive metadata**: watch every tool call (which model, success, time, cost, whether a person overrode it), score the outcomes with an evaluator (a technically successful call can still fail the user), keep the repeating patterns as memory, and derive recommendations: which model to use, retry policy, how much randomness ("temperature") a task wants, and when a person should approve. The tool stays simple; only the metadata learns. He also suggests approval at the level people think in (approve the intent or the plan, not each call). *Published.*

**Adaptive MCP** is his open-source TypeScript implementation (adaptivemcp.dev): about a dozen `@adaptivemcp/*` packages (telemetry, memory, evaluation, routing, orchestration, approval and more). Events go into a local SQLite store; a `tools-metadata.yaml` view is derived from it and served to clients as an MCP resource. A tool with a failure rate of 10% or more is flagged flaky and given a retry policy. *Published.*

## Verdict by tool

| Tool | Verdict | Come back when |
|---|---|---|
| Adaptive MCP (learned tool metadata) | Shelf | test run: derive the talk's metadata from the harness's own run history with a small script of our own, and see whether it says anything the harness does not already know |

Not Never: MIT licence, runs locally, nothing unsafe. *Published.* The packages themselves are young and little used (6 stars), so a test should copy the idea rather than run the code. *Published / Assumed.*

## Where it fits

**Harness:** s10 (iterate alone), s11 (deliver and record: "lessons vanish with the session"), s07; b15 (health check), b19 (pre-approved command lists), b03 (wake-up set). *Assumed.*

**Stack parts, by id:** night-builds, overnight-runner, stack-inspector, stack-repairer, inspector, project-state, project-state-mcp, cbrain-mcp, github-mcp, stack-advisor. *Assumed.*

## What we could use it for

**Now** (Inferred):
- Fold the run history the harness already keeps (Actions runs, night-run outcomes) into per-step failure and time figures, as the talk does for tool calls.

**Later:** the Stack Repairer picks retry, fix or hand-back for a red dot from that workflow's own history. It re-runs known passing faults (the outside-service asset jobs, runner hiccups, cold deploys) under a cap on how often it asks, and saves repair sessions for failures new to that step. The evaluator's rules come from lessons Project State already holds, plus the list of which workflows are checks. Once the night run writes one event per step (the agent-event-ledger row), the same fold covers night-run steps. A step with a long clean record could then be tried on a lighter model, with its usage measured (the agent-usage-habits row). Approvals already sit at the plan, not the single call (R&D Report), so nothing here loosens a gate; the most it does is suggest a stop-and-ask for a step whose record has turned bad (Inferred).

**Cannot:**
- Change how claude.ai or Claude Code pick models or temperature per tool call; those are set by the product, not by us. *Assumed.*
- Learn anything without an evaluator: raw failure counts mix real breakage with checks doing their job. *Published* (talk) / *Assumed.*

## What we checked

| Fact | Finding | Mark |
|---|---|---|
| Speaker | Kemal Elmizan, lead software engineer, GoTo (Gojek) | Published |
| Talk | "Self-Improving MCP Agents", MCP Dev Summit Seoul, 2026-08-14 | Published |
| Project | github.com/kemalelmizan/adaptive-mcp, site adaptivemcp.dev; TypeScript; 180 commits on main, 6 stars, 0 forks, 1 open issue; status "experimental… the API may shift before 1.0" | Published |
| Licence and price | MIT, free | Published |
| Runs with no screen | Yes: local libraries; a quickstart feeds calls through the loop and prints the derived YAML. Needs Node 22+ and pnpm 11+, built from source | Published |
| Tech Scout | Seated in a later night's catch-up (Tech Scout, full, 2026-12-11); `could_unlock` filled on the shelf row | — |

## What else does this job

- **What Claude does today:** the night run logs an outcome per build (built, stuck, deploy failed, skipped, interrupted); the step-in scorer counts each time Charles had to correct a chat; the Inspector turns repeating lessons into fixes; the agent-usage habits row covers lighter models. *Published* (our files).
- **MCP observability tools** (tracing and dashboards for MCP servers): record the calls but do not derive advice. *Published* (search results) / *Assumed.*

## What others are building with it

Nobody outside the maker found in one search. The nearest public work is tracing and dashboards for MCP servers, which record calls without learning from them. *Published* (search) / *Assumed.*

## Requirements check

No listed speed run needs it: arch-renders, family-arcade and game-dev make things; this tunes how runs behave. **Not this tool's job** for each. *Assumed.*

## Risks and cover

- **Young code that may change shape** (pre-1.0, few users). Cover: copy the idea in a small script of our own rather than install the packages. *Published / Assumed.*
- **Learning the wrong lesson**: a check that fails often looks "flaky" when it is doing its job. Cover: an evaluator that knows which steps are checks. *Assumed.*
- **Auto-tuned approvals** could loosen a gate Charles set. Cover: recommendations only; gates stay his. *Assumed.*

## If adopted

- **What gets built:** a small job that folds run history into per-step figures and a short "what keeps failing" note for the Inspector.
- **Dollars:** $0.
- **Your hours:** none.
- **Proof of done:** the note names a failing step the Inspector had not already filed, at least once a month.

All *Assumed.*

## Test run, if we do one

- **Test problem:** from the harness's own run history, derive the talk's per-tool metadata (failure rate, time, flaky flag) and judge whether it tells us something new.
- **Input:** recent GitHub Actions runs in the harness's repos (read-only), plus the harness's skill files for what already watches outcomes.
- **Variants:** raw failure rate with the talk's 10% flaky threshold; the same with check workflows marked as checks.
- **Questions only a test can settle:** how much history exists; how many steps cross the threshold; how many of those are real breakage.
- **Run place:** the chat workspace.

## Sources

- Talk transcript: "Self-Improving Agents - Kemal Elmizan", https://www.youtube.com/watch?v=8quUT1Yn4eg (read 2026-12-08)
- https://hosted-files.sched.co/mcpseoul2026/a1/MCP-DevSummit-Seoul-Kemal-Elmizan.pdf · https://mcpseoul2026.sched.com/event/2PYdz
- https://adaptivemcp.dev · https://github.com/kemalelmizan/adaptive-mcp
- agent-library `skills/night-run`, `skills/step-in-scorer`, `skills/inspector`, `lab/shelf/agent-usage-habits.md`; cbrain `docs/advisor/stack-briefing.md`, `concepts/harness-map.md` (read 2026-12-08)
