---
title: "Scoped Expert Seats - Standard Agents"
type: rd-report
brief: standard-agents
reviewed: 2026-12-21
test_date: 2026-12-21
test_completed: 2026-12-21
status: draft
tools: [standard-agents]
report_url: ""
clips: []
clips_home: "Scripts and results in the project files folder, lab-outputs/scoped-expert-seats-standard-agents/test-files.md (seat definition, registry, validator script and outputs); not in this repo"
draft: true
---
# Scoped Expert Seats

## Standard Agent Specification 0.2.0 (`@standardagents/spec` 0.47.1) · `@t-works/standardagents-runtime` 0.2.5 (read, not run)

**Test problem:** Study whether one expert seat can be written down as a scoped agent (only read tools, a pinned model with a fallback, a step cap) in the Standard Agent Specification, whether its checks catch a seat that reaches for a write tool, and how far today's Expert Desk is from seating experts that way.

**Test date:** 2026-12-21

**Test completion date:** 2026-12-21

**Rev history:**

0.  **2026-12-21** First report, unattended

**Report status:** Draft

Evidence key: Tested (we ran it and measured it), Published (from the maker's own documentation), Assumed (our judgment, not yet checked).

## 01 Tech description

The Standard Agent Specification is an open standard (MIT, version 0.2.0) that defines a whole agent in TypeScript: models with fallbacks, prompts that each list the tools they may call, agents with two sides and a step cap, hooks, sub-agents and packaging on npm (Published). Its types and a definition checker ship as the npm package `@standardagents/spec`, whose own version number (0.47.1) is not the specification's (it reports `SPEC_VERSION = "0.2.0"`) (Tested). Standard Agents Builder is the maker's runtime, the program that runs such agents, on Cloudflare Workers (Published). A second runtime, `@t-works/standardagents-runtime`, appeared on npm on 2026-11-22: one developer's local-only runtime in Node, MIT, claiming specification 0.2.0; the specification's runtimes page does not list it (Published). The specification repo now shows 186 stars, 14 forks and 177 commits, up from 13 stars at the first look (Published).

### How it runs

- **Where:** the specification is files and types; anything that type-checks TypeScript reads it (Tested). Builder runs on Cloudflare Workers, or locally for development (Published). The second runtime runs in local Node 22.18 or later, state in plain files, code in a QuickJS sandbox (Published).
- **Subscription cost:** specification free. Builder: local development free with $2 of inference once; cloud deploys $89/month with 4,000 compute credits and $20 of inference; router fee 10% (free) or 5% (paid) on platform-routed inference, none with your own keys (Published, re-checked 2026-12-21).
- **Cost to run:** $0 for the checks here (Tested). Running any agent needs a model provider; the Anthropic provider takes an API key billed per token, outside the Claude subscription (Published).
- **How Claude controls it:** code files, `tsc`, and the checker function; Builder and the second runtime each have a command line (Tested for the specification; Published for the runtimes).
- **Licence:** specification MIT (Published). The Builder command-line package `@standardagents/cli` is proprietary: use is allowed for local development and testing, and in production only on the maker's own hosting; agents you write may run on any runtime that meets the specification (Published, read in the package's LICENSE file 2026-12-21). The second runtime is MIT (Published).
- **Needs:** Node and TypeScript for the specification (Tested); a model API key for either runtime (Published).

## 02 Findings

An expert seat writes down cleanly as a Standard Agent: a craft seat with two read tools, a small model that falls back, and a step cap of 8 type-checks in 3.1 seconds, and the definition checker passes it in under a millisecond (Tested). The type check refuses a seat that names a write tool it was never given (Tested), but it lets through any tool written with the `mcp:` or `provider:` prefix, so a connector's write tool named that way passes the check (Tested). The checker does not require a step cap or a turn cap (Tested). The second runtime, read in its package code and not run, hands the model only the tools its prompt lists and stops a side at 12 steps by default (Published, read in code). On our side, agent-library has no sub-agent definitions at all and the Expert Desk still seats all 57 expert folders as `general-purpose` helpers with every tool the chat has, read-only by instruction only (Tested, read in `skills/expert-desk/SKILL.md` 0.13.1). So the brief's main question, whether a seat started from a definition truly lacks write tools, is still open, and nothing here needed the runtime to answer it. Verdict: **Shelf**, because the useful part is the technique, which Claude Code's own definitions carry, and the runtime adds per-token billing and, for Builder, a hosting lock (Assumed).

**0** sub-agent definitions in agent-library; 57 expert folders, all seated as general helpers (Tested)

**1 of 2** write-tool reaches caught by the type check: a bare name is refused, an `mcp:` name passes (Tested)

**2** runtimes now claim specification 0.2.0; 1 is listed, 0 are certified (Published)

### Inputs the workflow must supply

- For each expert: its read tools by name, the write tools to deny by name, a model and a fallback, a turn cap.
- A small fixed set of past seat questions with filed answers per expert, kept out of this public repo.

### Harness the Total Harness project needs to build

- If adopted: one read-only seat definition in Claude Code form, a way for the Expert Desk to start seats from it in place of `general-purpose`, and a fixed-set run that compares the two. No Standard Agents install.

## 03 Experiment parameters

We wrote one expert seat in the specification's types, checked it and three broken variants with the maker's own checker, tried two kinds of write-tool reach against the type check, read the second runtime's package code without running it, and checked the Expert Desk's seating against the repo.

**Test input:** a generic craft seat (no real expert's brief): prompt "judge; never act", tools `read_file` and `search_brain`, models `seat-top` and `seat-small` with a fallback, step cap 8.

**The test:** (A) `tsc --strict` on the seat; (B) the same seat naming `write_file`, a tool it was not given; (C) the same seat naming `mcp:github__create_or_update_file` and `provider:web_search`; (D) `validateAgentDefinition` on the seat, a step cap of 0, an old 0.1.0 shape, two human sides, and two AI sides with no stop rule; (E) `npm pack` of the second runtime and a read of how it builds a prompt's tool list and caps steps; (F) a search of agent-library for sub-agent definitions (`.claude/agents`, `disallowedTools`) and of the Expert Desk skill for how seats start.

**Capabilities tested:** per-prompt tool lists, model fallbacks, step caps, the definition checker, type-level allow-listing.

**Capabilities not tested:** running a seat in any runtime (needs a model API key and money; not allowed unattended); Builder (needs an account); running the second runtime (code from a repo nobody vouches for); a Claude Code sub-agent definition loaded by the seating helper and its answers against today's seats on a fixed set (needs a seat run; the brief's test run, for a with-you review); typed "decisions" and packaging.

**Output:** type-check and checker text output.

**Settings:** TypeScript strict, `skipLibCheck: false`; registries filled by hand as the maker's code generator would.

**Machines and versions:** cloud workspace, Node 22.23.5, TypeScript 5, `@standardagents/spec` 0.47.1, `@t-works/standardagents-runtime` 0.2.5 (tarball only), Claude Code 2.1.353 present but not used to run a seat.

**What we measured:** pass or fail per case, issue codes, seconds.

**Side checks:** today's price on standardagents.ai, the runtimes page, the specification repo, the Builder CLI licence, the second runtime's README.

**Saved test files:** project files folder, `lab-outputs/scoped-expert-seats-standard-agents/test-files.md` (cases A, B and D; case C was run in the same folder and is recorded here).

## 04 Results by test environment

### Specification types and checker, cloud workspace

Node 22.23.5 · `@standardagents/spec` 0.47.1 · **Verdict: Shelf**

- **Time:** 3.1 s per type check; 0.6 ms for five checker cases (Tested)
- **Cost:** $0 (Tested)
- **Quality:**
  - The scoped seat type-checks and the checker passes it (Tested).
  - `write_file`, not in the seat's registry, is refused at type check (TS2322) (Tested).
  - `mcp:github__create_or_update_file` and `provider:web_search` pass the type check (Tested).
  - Checker: step cap 0 → `agent_max_steps_invalid`; 0.1.0 shape → `agent_legacy_type`, `agent_side_missing`; two human sides → `agent_both_sides_human`; two AI sides with no stop rule → valid (Tested).
- **Verdict note:** a sound way to write a seat down; the allow-list has a prefix hole and caps are optional.

### Second runtime, `@t-works/standardagents-runtime`, read not run

0.2.5 · MIT · **Verdict: Shelf**

- **Time:** not run (code from a repo nobody vouches for)
- **Cost:** $0 to read; a model API key to run (Published)
- **Quality:** its code builds the model's tool list only from the prompt's `tools`, skipping names it cannot find, and caps a side at `maxSteps`, 12 by default (Published, read in `dist/runtime.js`). One developer, 0 stars, not on the runtimes list, which "does not certify conformance" in any case (Published).
- **Verdict note:** a second runtime exists, but nothing shows it meets the specification.

### Standard Agents Builder

Cloudflare Workers · **Verdict: Shelf**

- **Time:** not run (needs an account and an API key)
- **Cost:** $89/month for cloud deploys plus per-token inference (Published)
- **Quality:** not tested. Its licence allows production only on the maker's hosting (Published).
- **Verdict note:** waits on a yes to the price and a job only an always-on agent outside the subscription can do.

### Claude Code sub-agent definition, the brief's route

Claude Code · **Verdict: Shelf (route for the technique)**

- **Time:** not run unattended
- **Cost:** $0 on the subscription (Assumed)
- **Quality:** agent-library holds no `.claude/agents` folder; the only `disallowedTools` mention is in the skill-authoring expert's brief; the Expert Desk says "the helper tool takes no tool list", seats are `general-purpose`, and read-only rests on the instruction plus an after-run check (Tested, read in the repo). Sub-agent definitions accept `tools`, `disallowedTools`, `model` and `maxTurns` (Published).
- **Verdict note:** the brief's test run (general seat against a scoped definition against a smaller model, on a fixed set) is the next step and needs a with-you review.

No comparison image: the outputs are text.

## 05 Use cases

### Now

- Write the read-only seat as a Claude Code definition with write tools denied by name, not by server prefix, the lesson the `mcp:` hole repeats (Assumed).
- Add a turn cap to that definition, since neither format forces one (Tested for the specification; Assumed for Claude Code).

### Later

- Seats on smaller models once each expert has a fixed set (Assumed).
- Typed seat answers, taken from the specification's "decisions" (Assumed).
- A runtime only for an always-on agent outside the subscription, on a yes to the price (Assumed).

### Cannot

- Run on the Claude subscription: both runtimes need a model API key (Published).
- Host Builder anywhere but the maker's hosting in production (Published).
- Prove an agent runs the same in two runtimes: no conformance check exists (Published).

## 06 Requirements check

| Speed run | Answer | Path |
|---|---|---|
| maker-build | **Yes, in part** | Its scope names the lab's experts; a scoped seat definition would serve how they are seated. The runtime is not needed (Assumed). |
| arch-renders | **Not this tool's job** | About how advisory seats run, not renders (Assumed). |
| family-arcade | **Not this tool's job** | Same (Assumed). |
| game-dev | **Not this tool's job** | Same (Assumed). |
| revit-model-states | **Not this tool's job** | Same (Assumed). |

## 07 Risks and cover

- **Allow-list hole by prefix.** Any `mcp:` or `provider:` tool name passes the type check (Tested). Cover: deny write tools by exact name and keep the Desk's after-run write check (Assumed).
- **Caps are optional.** A definition with two AI sides and no stop rule is valid (Tested). Cover: our seat definition always sets a cap (Assumed).
- **Builder licence.** Production use only on the maker's hosting (Published). Cover: use the technique through Claude Code; treat Builder as a hosted product with a monthly price.
- **A second runtime from one developer, 0 stars, published 2026-11-22.** Code that would run tools with access to our files. Cover: do not run it without a review of its code (Assumed).
- **Package and specification versions differ** (0.47.1 against 0.2.0), so a package update can change types without a specification change (Tested). Cover: pin both if ever used (Assumed).

## 08 If adopted

- **What gets built:** one read-only seat definition for Claude Code with write tools denied by name, a model and a turn cap; the Expert Desk starting seats from it; a five-question fixed set for two crafts.
- **Dollars:** $0 on the subscription.
- **Your hours:** under one, to approve the two crafts' questions (Assumed).
- **Proof of done:** a seat started from the definition has no write tool to call when a planted line asks it to write, and its answers match today's on the fixed set.

## 09 Sources

- Discovery Brief: Scoped Agents With Their Own Tools, Model and Tests - Standard Agents (standard-agents), 2026-12-21.
- Talk transcript: "Why Domain-specific Agents Are the Future - Justin Schroeder, Standard Agents", https://www.youtube.com/watch?v=wIPr9GmLRaQ
- `@standardagents/spec` 0.47.1 (npm, MIT), `dist/index.d.ts` and `validateAgentDefinition` (run 2026-12-21)
- `@standardagents/cli` 0.47.1 LICENSE (npm tarball, read 2026-12-21)
- `@t-works/standardagents-runtime` 0.2.5 (npm tarball, read 2026-12-21) · https://github.com/t-works/standardagents-runtime
- https://standardagentspec.org/runtimes · https://github.com/standardagents/spec · https://standardagents.ai (read 2026-12-21)
- https://code.claude.com/docs/en/sub-agents.md (via the brief)
- agent-library `skills/expert-desk/SKILL.md` 0.13.1, `experts/`, `lab/README.md`, `lab/speed-run.md` (read 2026-12-21)
- Not tested, and why: no seat was run in any runtime or in Claude Code, because a run needs a model API key, an account or a with-you session; no download or run of the second runtime's code.
- Test files: project files folder, `lab-outputs/scoped-expert-seats-standard-agents/test-files.md`.
