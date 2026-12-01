---
title: "Agent Sessions That Follow You to the Phone - Rex (Superlogical)"
type: discovery-brief
mode: unattended
discovered: 2026-12-01
tools: [rex]
brief_url: ""
draft: false
---
# Agent Sessions That Follow You to the Phone - Rex (Superlogical)

Discovery Brief · 2026-12-01 · written unattended by the first look (no chat, no questions)

From a shared X post (text only) by Flavio Copes linking his hands-on deep dive into Rex, published 2026-11-30. Tags: Published = checked at the source today. Assumed = our judgment. Inferred = Claude's own answer to a question it would normally ask Charles. Nothing here is tested.

**Verdict · Shelf.** Come back when: **Charles chooses to join the testing waitlist, and Rex's Windows app and iPhone app open to all testers** (today only enrolled testers get them); then a test run on the PC with one long Claude Code job watched from the phone. The Windows server and command line already reach all testers, so the PC half of that test (the blocked signal and a notify script) could start before the Windows app does.

## What it is

Rex is a terminal (the text window where commands run) with a built-in multiplexer (a background keeper of many terminal sessions). A background Rex server owns every shell, tab and running program; the desktop and phone apps only attach to it, so closing the app or switching devices leaves the work running. (Published, maker's docs via two hands-on write-ups)

What matters for agents (Published, both write-ups):

- **Remote sessions:** the server can join a Tailscale private network by itself (no separate Tailscale app needed), and the iPhone app pairs by QR code and shows the same live session, with a compose box for long prompts and photo or file upload.
- **A full command line with JSON output:** create sessions, split panes, send keys, read the screen back, wait for a command's exit code, copy files, forward ports. Claude Code can drive it; Rex installs a small skill and a start-up hook that tell the agent which pane it is in.
- **Agent status, OSC 7501:** an open escape-code standard where a program reports working, blocked (waiting for permission, a question or a sign-in), done or error. Claude Code reports this by itself since version 2.1.295. Rex shows it per tab, and a script can subscribe to "blocked" and send a notification.
- **Resume after restart, OSC 7577:** a signed way for a program to register how to resume itself; Rex restores Claude Code sessions after a reboot, under trust rules you set.
- **Lua scripting** for key bindings, custom actions and event-driven scripts.

## Verdict by tool

| Tool | Verdict | Come back when |
|---|---|---|
| Rex | Shelf | Charles chooses to join the waitlist, and the Windows and iPhone apps open to all testers; then a test run |

## Where it fits

- Harness steps: s01 You ask (phone reaches the PC's sessions), s03 You react (a blocked agent shows on the phone and can raise a notification), s10 Iterate alone (sessions survive closing the app and, with resume rules, a reboot). (Assumed)
- Blocks: b01 Phone drives PC (a terminal route beside the cloud route), b04 Stop inbox with phone alert (blocked status as the signal), b20 Virtual PC in the cloud (a Rex server on a Linux box is a first-class host). (Assumed)
- Stack parts: `build-chats` and `chats` (Claude Code sessions run inside it), `yt-relay` (the one job that runs on the PC on a timer could live in a session viewable from the phone). (Published for the parts; Assumed for the fit)
- It would replace: nothing today; it stands beside Claude Code Remote Control and the Block 1 route. (Assumed)

## What we could use it for

- **Now:** nothing until the Windows app reaches all testers; the PC runs Windows. (Published for the platform table)
- **Then:** (1) run long Claude Code jobs on the PC inside Rex and check them, or approve a blocked step, from the phone; (2) a small Lua script that watches for "blocked" and notifies; (3) give a scheduled PC job a session whose output can be read later from anywhere. (Inferred)
- **Later (Inferred, Tech Scout):** one place that shows which PC or cloud agent job is blocked and alerts the moment one blocks (the s03 alert for PC-side work, b04); a Rex server on a Linux box as a first-class host for b20; Claude Code splitting a long job into panes it drives and watches through the JSON command line.
- **Cannot:** reach Claude Code cloud tasks (it only sees terminals on machines running a Rex server); run a Linux desktop app yet; authenticate callers on its own (it relies on SSH or Tailscale). (Published)

**Use-case answers, Inferred** (unattended mode asks no one): (1) Who would use it: Charles from his phone, and Claude Code sessions on the PC. (2) Which job: keep PC agent sessions alive and watchable away from the desk. (3) Worth a test run: yes, once the Windows app is open to him.

## What we checked

The saved post and Flavio Copes's deep dive (2026-11-30, macOS preview 0.1.0-preview.37, iOS 0.1.1); a second hands-on write-up from Classmethod (2026-10-31); Mitchell Hashimoto's founding post (2026-07-29); a DevClass news piece (2026-08-01); a Terminal Trove listing. Built-in web search twice. Tech Scout was seated on this brief the same day and filled "Later" and `could_unlock`. The maker's own site and docs were not read directly (the docs need a Discord sign-in for install pages).

Ground facts: made by Superlogical, founded in July 2026 by Mitchell Hashimoto (Ghostty, HashiCorp); public testing since 2026-10-05, invite-only via a waitlist and Discord sign-in; free, with the maker saying it will stay free and needs no account; closed source, built on the MIT-licensed libghostty; no telemetry, and the server makes no outbound connections by default. Platforms: macOS app for all testers; Windows app (beta) and iOS app for enrolled testers only; server and command line on Windows (Personal mode), Linux and FreeBSD for all testers. Claude can drive the command line with no screen. It is a preview whose commands and API change fast. (Published)

## What else does this job

- **Claude Code Remote Control:** the phone drives a Claude Code session on the PC through Anthropic's relay, with no terminal at all (its own brief). Narrower but already shipped. (Published)
- **The Block 1 route:** Claude in the cloud reaching the PC through the desktop app. (Published, Project State)
- **tmux or Zellij over SSH and Tailscale:** the old way; two layers fighting over scrolling and keys, no agent status. (Published, write-ups)
- **T3 Code:** an agent control screen with diffs and review guides; covers what a terminal leaves out. (Published, Flavio Copes's comparison)

## What others are building with it

- **Flavio Copes, flaviocopes.com, 2026-11-30:** Rex on a MacBook joined to Claude Code, Codex, OpenCode and Pi through its agent skill, and to his iPhone over Rex's built-in Tailscale; checks long-running agents and approves blocked steps from the phone. Shown working with screenshots and command output. (Published)
- **Reona Shimada, Classmethod, 2026-10-31:** Rex on a MacBook and a Mac mini joined over Tailscale, plus the iOS alpha; Claude Code drove Rex panes from a request and its working and blocked-for-permission states were read from outside the session. Shown working. (Published)
- **Josh Pigford, on X (quoted by Flavio Copes):** Rex on a MacBook, a Mac mini and an iPhone over Tailscale, "magical". A claim, not shown. (Published as quoted)

## Requirements check

Serves no listed speed run as a tool; not this tool's job. It would serve every run indirectly by keeping long PC jobs alive and watchable. That is a Shelf with a when, never Never. (Assumed)

## Risks and cover

- The Windows app is not yet open to all testers, and the PC runs Windows. Cover: the when above. (Published)
- Resume records, including kept flags, sit in plain text in a snapshot file today. Cover: drop risky flags in the trust rules (the maker shows how). (Published)
- The server has no login of its own: exposing it on a plain address with anonymous access opens the PC. Cover: only SSH or Tailscale. (Published)
- Closed source, and the maker's plan to make money from the wider product is not announced yet. Cover: nothing in the stack would depend on it alone; Remote Control stands beside it. (Published for the facts; Assumed for the cover)

## If adopted

What gets built: Rex on the PC with its agent skill, the phone paired over Tailscale, and one small script that notifies on "blocked". Dollars: none (Rex and Tailscale's personal plan are free). His hours: the waitlist sign-up and Discord sign-in, about 30 minutes of install and pairing at the PC. Proof of done: a Claude Code job started on the PC is checked and a blocked step approved from the phone, and the session survives closing the app.

## Test run, if we do one

The one test problem: run one long Claude Code job on the PC inside Rex and see it through from the phone. Input: one real multi-step job. Variants worth comparing: Rex with its iPhone app against Claude Code Remote Control for the same job. Questions only a test can settle: how the Windows build behaves; whether the phone approval works as smoothly as the write-ups show; whether a "blocked" notification arrives in time to matter. Run place: the PC, only with its folder already connected in that chat.

## Sources

- Flavio Copes, "A deep dive into Rex", flaviocopes.com/rex, 2026-11-30, read 2026-12-01
- Reona Shimada, "Trying Out the Beta Version of Superlogical's Rex", dev.classmethod.jp, 2026-10-31, read 2026-12-01
- Mitchell Hashimoto, "Superlogical", mitchellh.com, 2026-07-29, read 2026-12-01
- DevClass, "Dev who gave HashiCorp its name returns with a faster terminal multiplexer", 2026-08-01, read 2026-12-01
- Terminal Trove, "Rex by Superlogical", read 2026-12-01
