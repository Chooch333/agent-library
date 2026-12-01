---
title: "Phone Drives the PC Through a Relay - Claude Code Remote Control"
type: discovery-brief
mode: unattended
discovered: 2026-12-01
tools: [claude-code-remote-control]
brief_url: ""
draft: false
---
# Phone Drives the PC Through a Relay - Claude Code Remote Control

Discovery Brief · 2026-12-01 · written unattended by the first look (no chat, no questions)

From a shared X post (text only) in which the Grok account, answering a question in a thread, explains how remote control of a coding agent works: the computer opens an outbound connection to a relay (Cloudflare for T3 Connect, Anthropic for Claude Code Remote Control), the phone talks to the relay, and no inbound port is opened; it calls this the same pattern as ngrok, Tailscale and VS Code Remote, and says giving the remote side full local agent powers is the point. The post shows a technique; this brief judges the one piece of it within reach, Claude Code Remote Control, and names the others under "What else does this job". Tags: Published = checked at the source today. Assumed = our judgment. Inferred = Claude's own answer to a question it would normally ask Charles. Nothing here is tested.

**Verdict · Shelf.** Come back when: **test run**, one Remote Control session on the PC started and driven from the phone, side by side with the cloud-to-PC route Block 1 already uses. It mostly duplicates that route today; the test shows what only it adds.

## What it is

A Claude Code feature: a Claude Code session running on your own computer can be continued from the Claude phone app or claude.ai/code in a browser. Claude keeps running on the computer the whole time, so its files, MCP servers (the tool plug-ins), skills and project settings all stay available; the phone and browser are a window into that session. (Published, Claude Code docs)

**How it connects, the relay pattern.** The computer makes only outbound HTTPS requests to Anthropic and never opens an inbound port; Anthropic's service passes chat messages and tool results between the computer and the phone, and stores the transcript. A general tunnel (ngrok, Tailscale, VS Code tunnels) forwards raw network traffic instead; this relay forwards only the conversation, so it cannot expose other ports or services. (Published, docs and the post; the comparison is a user's analysis, dev.to, 2026-02-26)

Ways to start it: `claude remote-control` (a server that waits for connections and can start new sessions on demand, up to 32 by default, each optionally in its own git worktree), `claude --remote-control` (a normal session also reachable remotely), or `/remote-control` inside a session, the desktop app's Code tab or VS Code. It shows a link and a QR code; it reconnects by itself after sleep or a network drop. (Published)

## Verdict by tool

| Tool | Verdict | Come back when |
|---|---|---|
| Claude Code Remote Control | Shelf | test run: one phone-driven session on the PC beside the Block 1 route |

## Where it fits

- Harness steps: s01 You ask (a phone reaching the PC), s03 You react (approve a waiting step from the phone), s06 Make on screen (jobs that need apps only the PC has). (Assumed)
- Blocks: b01 Phone drives PC, already done through the cloud reaching the PC by the desktop app; this would be a second route, not a new block. (Published for the block's state; Assumed for the fit)
- Stack parts: `chats` and `build-chats` (Claude Code sessions are where it runs). (Published for the parts; Assumed for the fit)
- It would replace: nothing; it stands beside the Block 1 route. (Assumed)

## What we could use it for

- **Now:** (1) start a Claude Code session on the PC from the phone when the job needs the PC's own installed apps, MCP servers or files, and watch it there; (2) approve a step a PC session is waiting on, from the phone; (3) send a photo or file from the phone into a PC session. (Inferred)
- **Later (Inferred, Tech Scout):** a phone-started PC session that drives a PC-only app by script (an Unreal project through its Python remote execution, a Blender render), which desktop control cannot reach; and, with Rex or an installed artifact app beside it, an alert on the desk or phone when that session waits on a step (b04).
- **Cannot:** run with the PC off or asleep past about ten minutes of lost network (a user's report; the docs say only that it reconnects when the machine comes back); start a fresh session from the phone unless a server-mode process is already running; work through an API key, a gateway or a non-Anthropic endpoint. (Published, docs; the ten minutes is a user's report)

**Use-case answers, Inferred** (unattended mode asks no one): (1) Who would use it: Charles from his phone. (2) Which job: run PC-only work away from the desk. (3) Worth a test run: yes, to see whether it beats the existing cloud-to-PC route for any job.

## What we checked

The saved post text and the post page; Anthropic's Claude Code docs page on Remote Control; one user's deep dive on how the relay works (2026-02-26) and one user's report of running it daily (2026-07-08); Project State for Block 1's state. Built-in web search four times. Tech Scout was seated on this brief the same day and filled "Later" and `could_unlock`. T3 Connect's own pages were not read.

Ground facts: made by Anthropic; part of Claude Code on Pro, Max, Team and Enterprise plans (no API keys); a company may use it, and on Team and Enterprise an owner turns it on; Claude Code itself can start it from a command line with no screen, though the first run asks a one-time yes. (Published) It shipped in February 2026, per a user's write-up dated 2026-02-26. (Published)

## What else does this job

- **The Block 1 route**: Claude in the cloud reaching the PC through the desktop app, already set up and tested from the phone. (Published, Project State)
- **T3 Connect** (T3 Code's remote access, relayed through Cloudflare, per the post). Not read today. (Published as the post's claim)
- **A private network plus a terminal**: Tailscale with SSH and tmux, or a terminal app built for it such as Rex (its own brief). Full terminal, but more setup. (Assumed)
- **ngrok or a Cloudflare tunnel**: exposes a whole port; wider than needed for chatting with an agent. (Assumed)

## What others are building with it

- **Tatsuya Shimomoto, dev.to, 2026-07-08**: Remote Control as the main phone interface, joined to a tmux one-line skill that has a live session start new named Remote Control sessions in other folders, a VNC hop over Tailscale only to redo an expired sign-in, and GitHub's device sign-in so pushes work from a detached session. Shown working with command output and the app's session list. (Published)

## Requirements check

Serves no listed speed run as a tool; not this tool's job. It serves the arch-renders and game-dev runs only indirectly, by letting a PC-only job (a local renderer or game editor) be started from the phone. That is a Shelf with a when, never Never. (Assumed)

## Risks and cover

- The session link works like a key: anyone with it can drive the session, which can run commands and read files on the PC. Cover: never paste or screenshot the link; stop the session when done. (Published as a user's security analysis; Assumed for the cover)
- The relayed transcript is stored by Anthropic. Cover: the same as any Claude Code session. (Published, the post)
- The phone app may not show that the PC has dropped off, so messages can fail quietly (a user's report of an early version). Cover: check the session list before relying on it. (Published as a user report)

## If adopted

What gets built: nothing; a short note in the Block 1 setup on when to use Remote Control instead of the cloud route, and a server-mode start on the PC. Dollars: none beyond the subscription. His hours: a few minutes at the PC for the first start and the one-time yes. Proof of done: a session started from the phone runs a PC-only job and its result shows on the phone.

## Test run, if we do one

The one test problem: from the phone, have a PC session run one job that needs a PC-only app, then the same job through the Block 1 route. Input: one small PC-only job. Variants worth comparing: Remote Control server mode against the Block 1 cloud route. Questions only a test can settle: which route is faster and less fragile from the phone; whether a session survives the PC's sleep settings; whether new sessions can be started from the phone without a desk visit. Run place: the PC, only with its folder already connected in that chat.

## Sources

- Grok on X, the shared post's text, 2026-11-24, read 2026-12-01
- code.claude.com/docs/en/remote-control ("Continue local sessions from any device with Remote Control"), read 2026-12-01
- dev.to, Chen-Hung Wu, "Deep Dive: How Claude Code Remote Control Actually Works", 2026-02-26, read 2026-12-01
- dev.to, Tatsuya Shimomoto, "Claude Code from iPhone: Plugging 3 Holes in Remote Control", 2026-07-08, read 2026-12-01
