---
title: "Phone Drives the PC Through a Relay - Claude Code Remote Control"
type: rd-report
brief: claude-code-remote-control
reviewed: 2026-12-08
test_date: 2026-12-08
test_completed: 2026-12-08
status: draft
tools: [claude-code-remote-control]
report_url: ""
clips: []
clips_home: "Private lab outputs folder, lab-outputs/phone-to-pc-claude-code-remote-control/remote-control-help.txt; not in this repo"
draft: true
---
# Phone Drives the PC Through a Relay

## Claude Code Remote Control · Claude Code 2.1.339 (cloud workspace CLI)

**Test problem:** Check what Remote Control's server mode offers for starting and driving PC sessions from the phone, from the installed command's own help and the maker's page re-read today, against the Block 1 cloud-to-PC route.

**Rev history:** 0 · 2026-12-08 · First report, unattended catch-up

**Report status:** Draft

Evidence key: Tested (we ran it and measured it), Published (from the maker's own documentation), Assumed (our judgment, not yet checked).

## 01 Tech description

A Claude Code feature that lets the Claude phone app or claude.ai/code in a browser continue a Claude Code session running on your own computer. Claude keeps running on the computer, so its files, MCP servers (tool plug-ins), skills and settings stay in use; the phone is a window into that session (Published, Claude Code docs read today). The computer only makes outbound HTTPS requests to Anthropic and never opens an inbound port; Anthropic's service relays the conversation and stores the transcript (Published). Start it as a server that waits for connections and starts sessions on demand (`claude remote-control`), as a normal session that is also reachable (`claude --remote-control`), or with `/remote-control` inside a session, the desktop app's Code tab or VS Code (Published). It shipped in February 2026 (Published, via the brief).

### How it runs

- **Where:** on the computer that runs `claude`; the phone and browser only show it (Tested, the command's help text: "Claude and its commands run on this computer").
- **Subscription cost:** included in Pro, Max, Ultra, Team and Enterprise plans; API keys, gateways and non-Anthropic endpoints are not supported (Published, read today).
- **Cost to run:** $0 beyond the plan's usage (Published).
- **How Claude controls it:** a command line; server mode takes `--spawn worktree` (each new session in its own git copy), `--capacity` (default 32), `--permission-mode`, `--continue` and `--session-id` to reattach (Tested, help printed here).
- **What it needs:** the computer on and awake with the command running; a paid plan signed in; on Team and Enterprise an owner's toggle (Published).

## 02 Findings

The command is present in Claude Code 2.1.339 and its server mode does what the brief hoped: sessions started from the phone, each optionally in its own git worktree, up to 32 at once, reattachable for about 4 hours after the server stops (Tested for the options shown; Published for behaviour). Two facts the brief carried as a user's report are now on the maker's page: in server mode, if the computer is awake but loses the network, Claude Code gives up after roughly 10 minutes and the server exits; and the brief's security worry has a maker's answer, an optional "Require trusted devices" setting that asks for a verified device before anyone can view or steer a session (Published). It still duplicates the Block 1 route for most work; what only it adds is a session that uses the PC's own installed apps, MCP servers and files directly. A side-by-side run needs the PC and the phone, so the comparison is not done. Verdict: **Shelf**, unchanged.

**32** concurrent sessions by default in server mode (Tested, help text)

**about 10 minutes** of lost network before server mode exits (Published)

**about 4 hours** after the server stops during which `--continue` can reattach (Tested, help text; Published)

### Inputs the workflow must supply

- A PC that stays awake, with `claude remote-control --spawn worktree` started in the projects folder (or run at login).
- The one small PC-only job to compare against the Block 1 route.

### Harness the Total Harness project needs to build

- A server-mode start on the PC at login, with a restart when it exits after a network loss.
- A note in the Block 1 setup on when to use Remote Control rather than the cloud route.
- Trusted devices turned on before first use.

## 03 Experiment parameters

We printed the installed command's own help in the cloud workspace (which starts no server and needs no sign-in) and re-read the maker's page, then compared both with the brief.

| Item | Detail |
|---|---|
| Test input | Claude Code 2.1.339 in the cloud workspace; code.claude.com/docs/en/remote-control, read 2026-12-08 |
| The test | `claude remote-control --help`; read requirements, limitations and security sections |
| Capabilities tested | Presence of server mode and its options (worktree spawn, capacity, reattach, permission mode, settings file) |
| Capabilities not tested | A real session driven from the phone, sleep behaviour and speed against Block 1: not tested, because they need Charles's PC and phone, and starting a server here would tie a session to this workspace's sign-in rather than his PC. |
| Output | `remote-control-help.txt` |
| Settings | None; no server started |
| Machines and versions | Cloud workspace, Linux, Claude Code 2.1.339 |
| What was measured | Options and defaults as printed |
| Side checks | The maker's page now states the server-mode network give-up, a 30-minute presence heartbeat for interactive sessions, and Trusted Devices (Published) |
| Saved test files | lab-outputs/phone-to-pc-claude-code-remote-control/remote-control-help.txt |

## 04 Results by test environment

### Cloud workspace, command help only

- **Time:** under a second to print the help (Tested)
- **Cost:** $0 (Tested)
- **Quality:** Every option the phone-to-PC use needs is there, including worktree isolation per session (Tested).
- **Verdict:** Shelf
- **Verdict note:** The real run needs Charles's PC and phone. Come back with one server-mode session on the PC, started and driven from the phone, beside the Block 1 route for the same PC-only job.

## 05 Use cases

### Now

- Start a PC session from the phone for a job that needs the PC's own apps, MCP servers or files, and approve its steps there (Published for the feature; Assumed for fit).
- Send a photo or file from the phone into a PC session (Published).

### Later

- A phone-started PC session that drives a PC-only app by script, such as a Blender render (Inferred in the brief).

### Cannot

- Run with the PC off, or survive more than about 10 minutes without network in server mode (Published).
- Work through an API key, a gateway or a non-Anthropic endpoint (Published).

## 06 Requirements check

| Speed run | Answer | Path |
|---|---|---|
| arch-renders | Not this tool's job | Lets a PC-only render job be started from the phone (Assumed). |
| family-arcade | Not this tool's job | None (Assumed). |
| game-dev | Not this tool's job | Lets a PC-only game editor job be started from the phone (Assumed). |

## 07 Risks and cover

- **The session link works like a key.** Cover: turn on Require trusted devices, never paste or screenshot the link, and stop sessions when done (Published for the setting; Assumed for the rest).
- **The transcript is stored by Anthropic while connected.** Cover: the same as any Claude Code session (Published).
- **Server mode exits after a network loss.** Cover: restart it at login or from a small watcher on the PC (Published for the exit; Assumed for the cover).

## 08 If adopted

- **What gets built:** a server-mode start on the PC and a Block 1 note; nothing else.
- **Dollars:** $0 beyond the plan (Published).
- **Charles's hours:** a few minutes at the PC for the first start, its one-time yes and the trusted-device setup (Assumed).
- **Proof of done:** a session started from the phone runs a PC-only job and its result shows on the phone.

## 09 Sources

- Discovery Brief: Phone Drives the PC Through a Relay - Claude Code Remote Control (claude-code-remote-control), 2026-12-01.
- code.claude.com/docs/en/remote-control, read 2026-12-08.
- `claude remote-control --help`, Claude Code 2.1.339, run 2026-12-08.
