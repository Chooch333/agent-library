---
title: "Agent Sessions That Follow You to the Phone - Rex"
type: rd-report
brief: rex
reviewed: 2026-12-08
test_date: 2026-12-08
test_completed: 2026-12-08
status: draft
tools: [rex]
report_url: ""
clips: []
clips_home: "No test outputs"
draft: true
---
# Agent Sessions That Follow You to the Phone

## Rex (Superlogical) · macOS 0.1.0-preview.37, iOS 0.1.1 to 1.0.0, server API revision 24

**Test problem:** Study whether Rex can keep long Claude Code jobs on the PC alive and watchable from the phone, with a signal when one is blocked, and what still stands between it and a test.

**Test date:** 2026-12-08

**Test completion date:** 2026-12-08

**Rev history:**

0.  **2026-12-08** First report, unattended catch-up

**Report status:** Draft

Evidence key: Tested (we ran it and measured it), Published (from the maker's own documentation), Assumed (our judgment, not yet checked).

## 01 Tech description

**Rex** is a terminal (the text window where commands run) with a built-in **multiplexer**: a background Rex server owns every shell and running program, and the desktop and phone apps only attach to it, so closing an app or switching devices leaves the work running (Published). Programs can report their state through an open signal called **OSC 7501**: idle, working, blocked (waiting on permission, a question or a sign-in), done, error (Published). Nearly every `rex` command answers in JSON, with set exit codes, so Claude can drive it with no screen (Published). Rex is new: public testing started 2026-10-05 (Published).

### How it runs

- **Where:** server on macOS, Windows 10 (1809+), Linux and FreeBSD; apps on macOS and iPhone/iPad. The Windows desktop app is still an alpha through the maker's Discord, with a general release expected in early 2027 (Published).
- **Access:** the waitlist was removed on 2026-12-03; no invite or account is needed for the macOS app, the iPhone app or the servers (Published, two write-ups).
- **Subscription cost:** none; "free and always will be", per the maker as quoted (Published). **Cost to run:** \$0 (Published).
- **How Claude controls it:** `rex ... --json`, `rex api list/describe/call`, `rex wait` returning a program's exit status (Published).
- **Licence:** closed source; only its drawing core, libghostty, is MIT (Published).
- **Needs:** Tailscale or SSH between devices, since Rex has no login of its own (Published).

## 02 Findings

Rex fits the job on paper: a PC session that survives closing the app, a phone view of it, and a "blocked" signal a small script can turn into an alert. Since the brief, one blocker has gone: the waitlist ended on 2026-12-03 and the iPhone app is open to all. The other remains: the PC runs Windows, and the Windows desktop app is still an early-access alpha, with a general release expected in early 2027. The Windows server and command line are open, so the PC half of a test (sessions plus a notify script) could run now, viewed from the iPhone. Nothing was run today: the PC is out of reach from this workspace, and Rex is a closed-source binary from the maker's own site, outside the registries a lab test may install from. Verdict: **Shelf**, unchanged.

**2026-12-03** · waitlist removed; iPhone app and all servers open to everyone (Published)

**Early 2027** · expected general release of the Windows desktop app (Published)

**\$0** · price, now and promised (Published)

### Inputs the workflow must supply

- Rex server on the PC, and Tailscale on PC and phone (Published).
- Claude Code reporting OSC 7501 states, and Rex's skill and start-up hook installed for it (Published).
- One notify target for "blocked" (Assumed).

### Harness the Total Harness project needs to build

- A small script that subscribes to "blocked" and sends a phone alert, the missing alert of s03 for PC-side work (Assumed).
- A side-by-side note against Claude Code Remote Control for the same job (Assumed).

## 03 Experiment parameters

A desk review: we re-read the maker-quoted facts in two current write-ups and a news piece, and set them against the brief's come-back-when.

**Test input:** none run.

**The test:** check today's access, platforms, price and licence; check what of the brief's when is now met.

**Capabilities tested:** none hands-on.

**Capabilities not tested:**

- Sessions on the PC, because the test needs Charles's PC, which this workspace cannot reach.
- The Linux server in this workspace, because Rex is a closed-source binary from the maker's site, not a package from an official registry, and the lead set Rex as a desk review.
- The phone view and "blocked" alert, because they need the iPhone.

**Output:** none.

**Settings:** none.

**Machines:** none.

**What we measured:** nothing; facts re-checked at the sources in 09.

**Side checks:** the brief said Claude Code reports OSC 7501 by itself since 2.1.295; today's write-up does not name a version, so that stays from the brief (Published in the brief, not re-checked).

**Saved test files:** none.

## 04 Results by test environment

### Desk review (no hands-on test)

**Verdict: Shelf**

- **Time:** not measured
- **Cost:** \$0 (Published)
- **Quality:** not seen; two hands-on write-ups show phone approval of a blocked Claude Code step working on macOS (Published, from the brief).
- **Verdict note:** Not tested because it needs Charles's PC and phone and a closed-source install. Half of the when is met (waitlist gone, iPhone app open); the Windows desktop app is not. The PC half (server, command line, notify script, iPhone view) could be tested now in a chat with the PC folder connected.

## 05 Use cases

### Now

- Nothing running (Assumed).

### Later

- Long Claude Code jobs on the PC kept in Rex, checked and unblocked from the iPhone (Assumed).
- A "blocked" alert script for PC-side work (b04) (Assumed).
- A Rex server on a Linux box in the cloud as a first-class host (b20) (Assumed).

### Cannot

- See Claude Code cloud tasks; only terminals on machines running a Rex server (Published).
- Guard itself: no built-in login, so it relies on Tailscale or SSH (Published).

## 06 Requirements check

- Serves no listed speed run as a tool; it would serve every run by keeping long PC jobs watchable (Assumed).

## 07 Risks and cover

- **Windows desktop app not general yet:** cover: start with the Windows server and command line, viewed from the iPhone (Published for the platforms; Assumed for the cover).
- **Resume records stored in plain text** in a private file: cover: keep risky flags out of the trust rules (Published).
- **No login of its own:** cover: Tailscale or SSH only, never an open address (Published).
- **Closed source, business model not announced:** cover: nothing depends on it alone; Remote Control stays beside it (Assumed).

## 08 If adopted

- **What gets built:** Rex on the PC with its agent skill, the phone paired over Tailscale, one notify-on-blocked script.
- **Dollars:** \$0 (Published).
- **Charles's hours:** about 30 minutes of install and pairing at the PC (Assumed).
- **Proof of done:** a Claude Code job started on the PC is checked, and a blocked step approved, from the phone; the session survives closing the app.

------------------------------------------------------------------------

## 09 Sources

- Discovery Brief: Agent Sessions That Follow You to the Phone - Rex (Superlogical) (rex), 2026-12-01.
- Flavio Copes, "A deep dive into Rex", flaviocopes.com/rex, updated copy read 2026-12-08 (platform table, waitlist removal, price, OSC 7501, JSON command line, security).
- The New Stack, "Rex terminal coding agents", read 2026-12-08 (public opening, Windows client expected early 2027).
- Web search, 2026-12-08: several news items dated 2026-12-03 and 2026-12-04 on Rex opening to everyone.
