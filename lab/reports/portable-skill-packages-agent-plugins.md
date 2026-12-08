---
title: "Portable Skill Packages - Agent Plugins Standard"
type: rd-report
brief: agent-plugins-standard
reviewed: 2026-12-08
test_date: 2026-12-08
test_completed: 2026-12-08
status: draft
tools: [agent-plugins-standard]
report_url: ""
clips: []
clips_home: "Scripts and results in the project files folder, lab-outputs/portable-skill-packages-agent-plugins/ (skills_check, to_plugin, check_manifest, plugin.json, validate.txt); not in this repo"
draft: true
---
# Portable Skill Packages

## Agent Plugins 1.0 · Agent Skills validator skills-ref 0.1.1

**Test problem:** Study how far agent-library is from a valid Agent Plugin whose skills follow the open Agent Skills format, and whether a copy can be converted mechanically.

**Test date:** 2026-12-08

**Test completion date:** 2026-12-08

**Rev history:**

0.  **2026-12-08** First report, unattended catch-up

**Report status:** Draft

Evidence key: Tested (we ran it and measured it), Published (from the maker's own documentation), Assumed (our judgment, not yet checked).

## 01 Tech description

Agent Plugins is an open package format (version 1.0, August 2026) that bundles skills and MCP server settings with a `plugin.json` manifest so one package loads in several agent clients; its first adopters were Codex, VS Code, Cursor and Kiro (Published). Its skills follow the Agent Skills format: a `skills/<name>/SKILL.md` file whose front matter has only `name`, `description`, `license`, `compatibility`, `allowed-tools` and `metadata`, with a validator, `skills-ref` (Published). The talk's main lesson for a skill author: do not grow a skill's front matter with new top-level fields; put dependencies in the package or installer and experiments under `metadata` (Published).

### How it runs

- **Where:** files on disk; a Python validator from PyPI (Tested).
- **Subscription cost:** none. **Cost to run:** $0 (Tested).
- **How Claude controls it:** writes the files and runs the validator (Tested).
- **Needs:** Python and `skills-ref` (Tested).

## 02 Findings

None of agent-library's 54 skills pass the Agent Skills validator as written (Tested). The main cause is the library's own front matter fields (status, version, owner, wiring, triggers and others) outside `metadata`, and 47 skills with no `description`, the field clients use to choose a skill (Tested). Three skills have front matter that is not valid YAML at all (Tested). A mechanical conversion of a copy (extras moved under `metadata`, description taken from each skill's "What" section) passes for 41 of 54; the other 13 need a description written by hand (Tested). A `plugin.json` built for the copy passes the 1.0 manifest rules (Tested). The folder layout already matches the standard (Tested). Verdict: **Shelf**, because only Claude Code loads these skills today and it picks them through `AGENT.md`'s trigger tables, not descriptions (Tested, read in `AGENT.md`).

**0 of 54** skills pass as written (Tested)

**41 of 54** pass after a mechanical conversion (Tested)

**3** skills with front matter that is not valid YAML (Tested)

### Inputs the workflow must supply

- A one-to-three sentence description for each skill, the 13 without a "What" section first.

### Harness the Total Harness project needs to build

- If adopted: a validator run in the library's checks, and a converter or a one-time move of extra fields under `metadata`.

## 03 Experiment parameters

We ran the reference validator on every skill, sorted the failures, converted a copy and validated it again, then checked a built manifest.

**Test input:** a read-only copy of agent-library's 54 `skills/*/SKILL.md` files in the workspace; the repo itself was not changed.

**The test:** (A) `skills-ref validate` on each skill as written; (B) the same with ordinary YAML parsing, to separate the validator's strict parser from real problems; (C) a converter that keeps `name`, writes `description` (from front matter, else the "What" section), and moves every other field under `metadata`; then the validator again; (D) a `plugin.json` checked against the 1.0 manifest rules.

**Capabilities tested:** skill front matter rules, description length, manifest rules, folder layout.

**Capabilities not tested:** loading the package in a real client (Codex, VS Code, Cursor or Kiro; none here); MCP server settings in `mcp.json` (the library ships none); hooks (not in 1.0, Published).

**Output:** JSON summaries and the validator's text output.

**Settings:** validator defaults.

**Machines and versions:** cloud workspace, Python 3.13, skills-ref 0.1.1.

**What we measured:** skills passing, failure kinds and counts, description lengths, seconds.

**Side checks:** the standard's website was blocked from this workspace, so its JSON schema could not be downloaded; the manifest was checked against the rules as published on its page (read through a page fetch).

**Saved test files:** project files folder, `lab-outputs/portable-skill-packages-agent-plugins/`.

## 04 Results by test environment

### Cloud workspace, agent-library as written

Python 3.13 · skills-ref 0.1.1 · **Verdict: Shelf**

- **Time:** 5.9 s for 54 skills (Tested)
- **Cost:** $0 (Tested)
- **Quality:**
  - 0 of 54 pass. 51 fail first on the validator's strict parser rejecting `[a, b]` style lists (ordinary YAML accepts them).
  - With ordinary parsing, 51 carry extra fields: status 51, version 51, owner 50, wiring 50, triggers 49, updated 47, requires 46, dependencies 38, source 29.
  - 47 have no `description`.
  - 3 (job-update, operator-run, operator-setup) are not valid YAML: a `triggers` item opens with a quoted string followed by more text.
  - Descriptions that exist run 226–673 characters, under the 1,024 limit.

  (Tested)
- **Verdict note:** the gap is mostly where fields sit, not what the skills say.

### Cloud workspace, converted copy and manifest

Python 3.13 · **Verdict: Shelf**

- **Time:** seconds; the validator run is the same 6 s or so (Assumed)
- **Cost:** $0 (Tested)
- **Quality:** 41 of 54 pass. The 13 that fail have no description to borrow: arch-massing, arch-render, arch-renders-run, checker, checkpoint-deploy, execute-build-task, next-steps-sweep, night-run, orchestrate-build, pascal-editor, project-folder, stack-manager, wake. The `plugin.json` passes the manifest rules (Tested).
- **Verdict note:** a one-evening job when a second client needs it (Assumed).

## 05 Use cases

### Now

- Fix the 3 front matters that are not valid YAML; other tools that read them may fail too (Assumed).

### Later

- Ship agent-library as one Agent Plugin, when a second agent client loads these skills (Assumed).
- Add descriptions so a client can pick skills without the trigger tables (Assumed).

### Cannot

- Hooks across clients: not in 1.0 (Published).
- Rely on dependency fields in a skill: the talk argues they belong to packaging, and the format has none (Published).

## 06 Requirements check

| Speed run | Answer | Path |
|---|---|---|
| family-arcade | **Not this tool's job** | Packaging, not games (Assumed). |
| game-dev | **Not this tool's job** | Same (Assumed). |
| arch-renders | **Not this tool's job** | Same (Assumed). |

## 07 Risks and cover

- **Moving fields breaks today's tooling.** At least one knowledge-layer job (the project index rebuild) reads `wiring` (Tested, searched today); `AGENT.md` routes by its own trigger tables (Tested). Cover: convert on a copy; teach the readers to look under `metadata` first (Assumed).
- **A client loads the wrong skill from a weak description.** Cover: write descriptions from each skill's trigger phrases (Assumed).

## 08 If adopted

- **What gets built:** a description on all 54 skills; extra fields under `metadata`; a `plugin.json`; the validator in the library's checks.
- **Dollars:** $0.
- **Your hours:** none beyond reading the 13 new descriptions (Assumed).
- **Proof of done:** all 54 skills and the manifest pass, and Claude Code still routes by the trigger tables.

## 09 Sources

- Discovery Brief: Skills That Load in Any Agent Client - Agent Plugins Standard (agent-plugins-standard), 2026-12-08.
- Talk transcript: Jonathan Hefner (Vercel), https://www.youtube.com/watch?v=wz9xCv_UHts
- https://agent-plugins.org (specification 1.0, read through a page fetch 2026-12-08)
- `skills-ref` 0.1.1 package (PyPI, Apache-2.0)
- agent-library `AGENT.md` and `skills/` (read 2026-12-08)
- Test files: project files folder, `lab-outputs/portable-skill-packages-agent-plugins/`.
