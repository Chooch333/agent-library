---
title: "Skills That Load in Any Agent Client - Agent Plugins Standard"
type: discovery-brief
discovered: 2026-12-08
tools: [agent-plugins-standard]
brief_url: ""
draft: false
mode: unattended
scout: pending
---

# Skills That Load in Any Agent Client - Agent Plugins Standard

Discovery Brief · 2026-12-08 · unattended first look (catch-up)

Judged as a packaging format for this library's own skills: could agent-library ship as one plugin that several agent clients load, and do its skills follow the open skills format? Read from the talk's transcript ("Lessons from Creating Agent Plugins", Jonathan Hefner of Vercel, Agentic AI Foundation channel, about 25 minutes) and the standard's public pages.

Evidence marks: **Published** = from the talk's transcript or the standard's own pages, checked today. **Assumed** = our judgment. **Inferred** = Claude's own answer to a use-case question, given unattended. Nothing here is Tested.

## What it is

Three open standards, layered: *Published.*
- **MCP**: how a chat calls outside tools.
- **Agent Skills**: one folder per skill with a `SKILL.md` file; its front matter has a short fixed list of fields (`name`, `description`, `license`, `compatibility`, `allowed-tools`, `metadata`). Anything else goes under `metadata`.
- **Agent Plugins 1.0** (released August 2026): a package that holds skills and MCP server settings together, with a `plugin.json` manifest, so one package works in several agent clients. First adopters: OpenAI Codex, VS Code, Cursor and AWS Kiro. Client-specific settings go in each client's own named area so clients do not clash.

The talk is less a how-to than a set of design lessons from writing these standards: *Published.*
- **A standard is a promise.** Only require what the clients have agreed to build; a gap between the promise and the products breaks trust in the whole standard.
- **Put the fix in the right layer.** Shared files and skills that depend on each other belong to a build tool, installer or package format, not to more fields in a skill's front matter. "What looks like a few extra fields can actually become a much larger commitment."
- **Leave room instead of guessing.** "It is better to be simply wrong than elaborately wrong." Use `metadata` and per-client areas to try ideas before they are standard.
- **Escape hatches cost portability.** The proposed hooks (code a client runs on events such as "before a tool call", proposed for version 1.1) give a common "portable tool profile" plus the client's raw inputs; plugins that use the raw inputs only work where their author tested.

## Verdict by tool

| Tool | Verdict | Come back when |
|---|---|---|
| Agent Plugins standard (with Agent Skills) | Shelf | a second agent client is to load these skills, or skills are to load as the client's own native skills; test run: convert a copy of agent-library and validate it |

Not Never: the standard is free and open, its tools are open source, and Claude can build and check a package with no screen. *Published / Assumed.*

## Where it fits

**Harness:** s01 (wake-up: which skills load), b16 (one skill per tool pack), b03 (wake-up set). *Assumed.*

**Stack parts, by id:** chats, build-chats, night-builds, overnight-runner (all load these skills). *Assumed.*

## What we could use it for

**Now** (Inferred):
- Check the library's skill files against the open skills format, to see how far they are from loading as native skills.
- Move the library's own extra fields (status, version, owner, wiring, triggers…) under `metadata`, the place the format keeps for them.

**Later** (Inferred; Tech Scout):
- A second checker from a different maker, working to the same rules. Package only the checker skill and the github-mcp door, not the whole library, and load it in a second agent client such as Codex. It re-runs a finished build's rubric on the real files and returns its own verdict beside checker's (build-chats, checker, github-mcp; s07, b06, b17). It differs from the `inkling-2-small` row, where a hosted model grades screens at a per-token price: this is an agent that can open files and run checks. First: convert that one skill, prove the client loads it and cannot write through the door, and run it on builds with known faults. Keep client work out, and treat its answer as a second read that nothing waits on.
- Two steps on, if that works: each tool pack ships as one package, its skill and its tool server's settings together, so a new machine or client gets the pack in one install instead of being set up by hand (b16, s05, b20). Sign-ins and pre-approved command lists (b19) would still be set up in each client, because version 1.0 carries only skills and tool-server settings.

**Cannot:**
- Hooks: not in version 1.0. *Published.*
- Count on every client honouring every part: clients choose which parts they support. *Published.*

## What we checked

| Fact | Finding | Mark |
|---|---|---|
| Maker | An open specification; the speaker helped write Agent Plugins, Agent Skills and MCP | Published |
| Version | Agent Plugins 1.0, August 2026; hooks proposed for 1.1 | Published |
| Licence | Specification text under CC BY 4.0; the skills validator `skills-ref` is Apache-2.0 | Published |
| Price | Free | Published |
| Runs with no screen | Files and a command-line validator | Published |
| Clients | Codex, VS Code, Cursor and Kiro at launch, more since; the talk does not name Claude among the first four | Published |
| Site access | The standard's website was blocked from this workspace; its rules were read through a page fetch | Published |
| Tech Scout | Seated 2026-12-15 by the night session (Expert Desk, mode B); `could_unlock` filled; Later written | Inferred |

## What else does this job

- **Today's library layout**: one folder per skill with a `SKILL.md`, the same shape the standard uses; skills are chosen by trigger phrases in `AGENT.md`, not by each skill's description. *Published* (read today).
- **Claude's own plugin format**: a client-specific package; the standard is the shared one. *Assumed.*

## What others are building with it

Not searched.

## Requirements check

- **family-arcade, game-dev, arch-renders:** not this tool's job. It changes how skills are packaged, not what they make. *Assumed.*
- No speed run needs it today; a Shelf with a "maybe, when…". *Assumed.*

## Risks and cover

- **Breaking how skills are found today**: moving fields could break the trigger tables or the checks that read them. Cover: test on a copy and keep the old fields readable. *Assumed.*
- **Spending time on a standard nobody here loads**: Cover: wait until a second client is in use. *Assumed.*

## If adopted

- **What gets built:** a `plugin.json`, a description for every skill, extra fields moved under `metadata`, and a validator run in the checks.
- **Dollars:** $0.
- **Your hours:** none beyond review. *Assumed.*
- **Proof of done:** every skill passes the skills validator and the plugin manifest check.

All *Assumed.*

## Test run, if we do one

- **Test problem:** how far is agent-library from a valid Agent Plugin, and can a copy be converted mechanically?
- **Input:** a copy of agent-library's `skills/`.
- **Variants:** as-is; converted (fields moved under `metadata`, descriptions filled from each skill's own text).
- **Questions only a test can settle:** how many skills pass now; how many pass after conversion; which need hand-written descriptions.
- **Run place:** the chat workspace (Python validator).

## Sources

- Talk transcript: "Lessons from Creating Agent Plugins", Jonathan Hefner (Vercel), https://www.youtube.com/watch?v=wz9xCv_UHts
- https://agent-plugins.org (specification 1.0, read through a page fetch 2026-12-08)
- PyPI entry for `skills-ref` (0.1.1, Apache-2.0, read 2026-12-08)
- agent-library `AGENT.md` and `skills/` (read 2026-12-08)
