---
tool: Rex (Superlogical terminal and multiplexer)
does: "A terminal whose background server keeps every session and program running across a laptop, remote servers and an iPhone, with a JSON command line agents can drive and a status signal that shows when an agent is working, blocked or done"
verdict: shelf
verdict_note: "Windows desktop app still early access (general release expected early 2027)"
come_back_when: "Rex's Windows desktop app opens to all (expected early 2027); the PC half (Windows server and command line, watched from the iPhone app) can be tested sooner from a chat with the PC folder connected"
blocks: [1, 4, 20]
brief: rex
report: phone-agent-sessions-rex
reviewed: 2026-12-08
draft: false
gives: [persistent terminal sessions, a phone view of PC sessions, agent working and blocked status, a scriptable JSON command line, sessions resumed after restart]
needs_beside: [Tailscale or SSH between devices, the Rex Windows app on the PC, the Rex iPhone app]
waits_on: ["Rex Windows desktop app open to all"]
stack_parts: [build-chats, chats, yt-relay, s01, s03, s10, b01, b04, b20]
reusable_idea: "Let every program report one line of status (working, blocked, done) in a shared standard, so one place can tell you which job is waiting on you"
could_unlock: "Afterward you could keep every long Claude Code job on the PC, and on a Linux box in the cloud, in one place the phone opens, see at a glance which one is blocked waiting on you, and have a small script raise an alert the moment one blocks, the missing alert of s03 for PC-side work (build-chats, chats, s03, s10, b01, b04, b20), once Rex's iPhone app opens to all testers and Charles chooses to join the testing waitlist; Claude Code Remote Control stays the route for sessions opened in the Claude app (Inferred)"
inferred: [verdict, verdict_note, come_back_when, blocks, gives, needs_beside, waits_on, stack_parts, reusable_idea, could_unlock]
---
## Verdict history
- 2026-12-08 · Shelf (waitlist gone and iPhone app open since 2026-12-03; Windows desktop app still early access) · Desk review, no hands-on test (phone-agent-sessions-rex report)
- 2026-12-01 · Shelf · Discovery, unattended (rex)
