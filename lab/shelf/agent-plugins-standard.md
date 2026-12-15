---
tool: Agent Plugins standard (with the Agent Skills format)
does: "Open package format (version 1.0, August 2026) that bundles skills and MCP server settings with a plugin.json so one package loads in several agent clients (Codex, VS Code, Cursor, Kiro and more); skills follow the Agent Skills format, a short fixed front matter with extras under metadata"
verdict: shelf
verdict_note: "none of the library's 54 skills pass the skills validator as written; a converted copy passes for 41, and no second client loads these skills yet"
come_back_when: "skills are to be loaded by a second agent client or as native skills; first add descriptions to the 13 skills without a What section, fix the 3 front matters that are not valid YAML, and move extra fields under metadata"
blocks: [3, 16]
brief: agent-plugins-standard
report: portable-skill-packages-agent-plugins
reviewed: 2026-12-08
draft: false
gives: [one package of skills that several agent clients load, a fixed skill front matter checked by a validator, per-client areas for client-only settings]
needs_beside: [a description on every skill, extra fields moved under metadata, a second agent client to load the package]
waits_on: [a second agent client in the stack]
stack_parts: [chats, build-chats, night-builds, overnight-runner, s01, b03, b16]
reusable_idea: "Keep the shared format small and put the rest in the layer that owns it: dependencies in the package or installer, experiments under metadata or a per-client area, never new top-level fields"
could_unlock: "Afterward you could have an agent from a different maker re-check a finished build the way checker does: it opens the real files, runs the build's own rubric and returns its own PASS, FAIL or CAN'T CHECK with what it measured, so a miss Claude's models share has a second chance of being caught. This joins a small package (the checker skill plus the github-mcp door) with build-chats and a second agent client such as Codex (s07, b06, b17). First, that one skill needs a description and its extra fields moved under metadata, the client must be shown to load the package and reach the door without writing through it, and a side-by-side on builds with known faults must show it catches something checker passed. Its verdict stays a second read, never the pass mark. Inferred."
inferred: [could_unlock, verdict, verdict_note, come_back_when, blocks, gives, needs_beside, waits_on, stack_parts, reusable_idea]
---
## Verdict history
- 2026-12-08 · Shelf (0 of 54 skills pass as written; 41 after a mechanical conversion) · Tested: the skills validator on all 54 skills, a converted copy with a plugin.json checked against the 1.0 manifest rules, 5.9 s (portable-skill-packages-agent-plugins report)
- 2026-12-08 · Shelf · Discovery, unattended (agent-plugins-standard)
