---
tool: Claude Code Remote Control
does: "Lets the Claude phone app or a browser continue a Claude Code session running on your own computer, through Anthropic's relay, with no inbound ports opened; the computer keeps its files, tools and settings"
verdict: shelf
verdict_note: "duplicates the Block 1 cloud-to-PC route for now"
come_back_when: "test run: one Remote Control session on the PC started and driven from the phone, beside the Block 1 cloud route"
blocks: [1]
brief: claude-code-remote-control
report: phone-to-pc-claude-code-remote-control
reviewed: 2026-12-08
draft: false
gives: [a phone or browser window into a session on the PC, approvals from the phone, files and photos sent from the phone into the PC session]
needs_beside: [the PC on and awake, Claude Code signed in on a paid plan, a server-mode process to start new sessions from the phone]
waits_on: []
stack_parts: [chats, build-chats, s01, s03, s06, b01]
reusable_idea: "Have the home machine call out to a relay instead of opening a door in, and relay only the conversation, not the whole network"
could_unlock: "Afterward you could start, from the phone, a Claude Code session on the PC that drives a PC-only app by script (an Unreal project through its Python remote execution, a blender-cycles-pc render), which desktop control cannot reach, approve its steps from the phone, and have a server-mode process open each new project as its own named session with no desk visit (build-chats, chats, blender-cycles-pc, s01, s03, s06, b01), once a side-by-side test shows server mode survives the PC's sleep settings and beats the Block 1 route for that job; an alert when the session waits still needs b04 (Inferred)"
inferred: [verdict, verdict_note, come_back_when, blocks, gives, needs_beside, waits_on, stack_parts, reusable_idea, could_unlock]
---
## Verdict history
- 2026-12-08 · Shelf (duplicates the Block 1 route for now) · Tested: remote-control command help on Claude Code 2.1.339; phone and PC run not possible here (phone-to-pc-claude-code-remote-control report)
- 2026-12-01 · Shelf · Discovery, unattended (claude-code-remote-control)
