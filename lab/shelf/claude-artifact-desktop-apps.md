---
tool: Claude artifact desktop apps (Install as app)
does: "Installs an artifact Claude built as a Mac or Windows app with its own window and icon; with the person's permission it can read and write files, run commands, float on top, use global shortcuts, notify and sit in the menu bar or tray, alongside the connectors and Claude calls every artifact has"
verdict: shelf
verdict_note: "one week old; install and permissions are the person's clicks"
come_back_when: "test run: one small installed tray status app on the PC that reads Project State and notifies when a stop waits"
blocks: [1, 4]
brief: claude-artifact-desktop-apps
report: desktop-status-app-claude-artifacts
reviewed: 2026-12-08
draft: false
gives: [a desktop app with its own window and icon, desktop notifications, a menu bar or tray item, local file and command access]
needs_beside: [the Claude desktop app signed in, a published artifact, the person's install click and permission answers, connectors for any outside data]
waits_on: []
stack_parts: [chats, project-state-mcp, stack-inspector, family-arcade, kids-ed, family-players, s03, s06, s11, b01, b04]
reusable_idea: "Ship a small tool as something you install and click, not a link you have to find again; ask for each power (files, alerts, tray) only when first used"
could_unlock: "Afterward you could have one installed app on the PC that lists every Next steps card waiting on you from Project State, pops a desktop notification the moment a new stop lands from a night build, a first look or the Stack Repairer, and carries a button that starts the PC-side job that stop needs (a blender-cycles-pc render) through full access (project-state-mcp, project-state, overnight-runner, stack-repairer, blender-cycles-pc, s03, s06, b04), once a test shows a personal account's own artifact gets full access and the custom connector answers inside an installed app on Windows; the phone half of b04 still needs another route (Inferred)"
inferred: [verdict, verdict_note, come_back_when, blocks, gives, needs_beside, waits_on, stack_parts, reusable_idea, could_unlock]
---
## Verdict history
- 2026-12-08 · Shelf (install and permissions are the person's clicks) · Desk review, no hands-on test; platform definition re-read at contract 0.2.107 (desktop-status-app-claude-artifacts report)
- 2026-12-01 · Shelf · Discovery, unattended (claude-artifact-desktop-apps)
