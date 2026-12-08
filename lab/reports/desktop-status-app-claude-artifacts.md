---
title: "Small Desktop Apps Claude Builds - Claude Artifact Desktop Apps"
type: rd-report
brief: claude-artifact-desktop-apps
reviewed: 2026-12-08
test_date: 2026-12-08
test_completed: 2026-12-08
status: draft
tools: [claude-artifact-desktop-apps]
report_url: ""
clips: []
clips_home: "No test outputs"
draft: true
---
# Small Desktop Apps Claude Builds

## Claude artifact desktop apps · artifact runtime contract 0.2.107

**Test problem:** Judge whether a small installed status app (a tray or menu-bar item that reads Project State and notifies when a stop waits) can be built on this feature, from the platform's own definition re-read today.

**Rev history:** 0 · 2026-12-08 · First report, unattended catch-up

**Report status:** Draft

Evidence key: Tested (we ran it and measured it), Published (from the maker's own documentation), Assumed (our judgment, not yet checked).

## 01 Tech description

An artifact (a page or small tool Claude publishes from a chat) can be installed as a desktop app from the Claude desktop app's "Install as app", with its own window and icon (Published, platform capability definition read today). Inside that window the page can ask for five permissions, each on first use: **full access** (files, programs, a terminal), **overlay** (a floating or always-on-top window), **shortcuts** (keys that work anywhere), **notifications**, and **menu bar** (a macOS menu-bar item, or a Windows tray icon) (Published). Every artifact can also use the person's connectors and call Claude (Published, via the brief). The feature launched 2026-11-24 (Published, via the brief).

What changed since the brief (contract 0.2.100 → 0.2.107, Published today): the definition now names Linux behaviour as well as Mac and Windows; full access can also be allowed on an artifact written only by an owner Anthropic has approved, for people outside the organization; menu items can open a web link directly; an artifact holds at most 32 shared slots (running programs, terminals, shortcuts, menus, the tray item).

### How it runs

- **Where:** in its own window on the person's computer, through the Claude desktop app; elsewhere (a browser, the phones) only an install button exists (Published).
- **Subscription cost:** part of the Claude plan (Published, via the brief).
- **Cost to run:** each user's usage counts against their own plan when the app calls Claude (Published, via the brief).
- **How Claude controls it:** Claude writes and publishes the page; the install and each permission are the person's clicks (Published).
- **What it needs:** the Claude desktop app signed in on the computer; the person's install click and permission answers (Published).

## 02 Findings

The status app the brief describes fits the platform as defined today, with one real limit that a desk read settles and one that only an install can. What the definition settles: notifications and a tray or menu-bar item are separate permissions, asked on first use; full access is allowed on an artifact of the person's own organization that no outsider has written in, which a personal artifact Claude publishes for Charles should meet; and a new published version asks for each permission again, so a status app should be republished rarely (Published). The limit: programs, shortcuts and the tray item end when the window closes or the page reloads. On macOS, while the app has a menu-bar item, closing the window only hides it, so a status item keeps running; on Windows, closing may end the app or only hide it, "so count on neither" (Published). Charles's PC runs Windows (Assumed, from earlier lab reports' file paths), so the status app can only be trusted while its window is open (minimised is fine). Nothing was installed here: the install is Charles's click on his PC. Verdict: **Shelf**, unchanged; come back with one install on the PC.

**5** permissions, each asked once on first use and again on each new published version (Published)

**32** shared slots per app for programs, terminals, shortcuts, menus and the tray item (Published)

**$0** beyond the plan; each user's Claude calls count against their own plan (Published, via the brief)

### Inputs the workflow must supply

- The Project State connector, reachable from an artifact (an artifact can use the person's connectors, Published).
- What counts as "a stop waits": the Next steps cards with waiting_on you.

### Harness the Total Harness project needs to build

- One small status artifact: tray icon, a list of waiting cards, one notification per new card, polling on a timer while the window is open.
- A note in the Block 4 setup: on Windows, keep the window open or minimised; closing it may end the app.

## 03 Experiment parameters

A desk review of the platform's own capability definition for desktop apps, re-read today, against the status app the brief names.

| Item | Detail |
|---|---|
| Test input | The `desktop` capability definition and type file, artifact runtime contract 0.2.107, read 2026-12-08 |
| The test | Read each part the status app needs (install, tray, notifications, window close behaviour, permission rules) |
| Capabilities tested | None hands-on |
| Capabilities not tested | Install, tray and notifications on the PC: not tested, because the install is a click in the Claude desktop app on Charles's PC, which this workspace cannot reach. Whether the Project State connector answers inside an installed app on Windows: not tested, same reason. Publishing a test artifact: not done, because publishing writes to Charles's account and helpers on this job make no connector writes. |
| Output | None |
| Settings | None |
| Machines and versions | Cloud workspace; runtime contract 0.2.107 |
| What was measured | Nothing measured; facts read from the definition |
| Side checks | Compared with the brief's contract 0.2.100: Linux behaviour now named, full access widened for Anthropic-approved owners, menu-item web links, the 32-slot limit (Published) |
| Saved test files | None |

## 04 Results by test environment

### Desk review (no hands-on test)

- **Time:** about 15 minutes of reading
- **Cost:** $0
- **Quality:** Every piece the status app needs is in the definition; the Windows close behaviour is the open question (Published).
- **Verdict:** Shelf
- **Verdict note:** Not tested here because installing needs Charles's click in the Claude desktop app on his PC. Come back with one tray status app installed on the PC: does it get full access, does the connector answer, and does it keep running when minimised.

## 05 Use cases

### Now

- A tray status app for the PC that lists waiting cards and notifies on a new one (Assumed fit; Published pieces).
- Arcade games and explainers that are already artifacts installed with their own icon on a family computer signed in to Claude (Assumed).

### Later

- The same app with a button that starts a PC-side job, using full access (Inferred in the brief).

### Cannot

- Run with its window closed on Windows, to be relied on (Published).
- Install itself, or run on a phone (Published).
- Get full access on an artifact someone outside the organization wrote in, unless its owner is Anthropic-approved (Published).

## 06 Requirements check

| Speed run | Answer | Path |
|---|---|---|
| arch-renders | Not this tool's job for image quality | A storyboard pick app that reads stills from a folder is a conceptual path for requirement 2 (Assumed). |
| family-arcade | Yes, conceptually | Games that are already artifacts can install as apps; each player needs the Claude desktop app signed in (Published for the requirement; Assumed for fit). |
| game-dev | Yes, conceptually | Same (Assumed). |

## 07 Risks and cover

- **Full access with no platform question before a delete or command.** Cover: put any destructive step behind one button press and move files to the Trash rather than delete (Published advice).
- **Permissions re-asked on each published version.** Cover: republish a working app rarely (Published).
- **Windows may end the app when its window closes.** Cover: keep it minimised; for alerts that must survive, the phone half of Block 4 still needs another route (Published for the behaviour; Assumed for the cover).

## 08 If adopted

- **What gets built:** one small status artifact published from a chat, with notifications and a tray icon.
- **Dollars:** $0 beyond the plan (Published, via the brief).
- **Charles's hours:** about 5 minutes: one install click and the permission answers (Assumed).
- **Proof of done:** the app opens from the Start menu, shows the waiting cards, and a notification fires when a new card is posted.

## 09 Sources

- Discovery Brief: Small Desktop Apps Claude Builds - Claude Artifact Desktop Apps (claude-artifact-desktop-apps), 2026-12-01.
- Claude artifact runtime contract 0.2.107, `desktop` capability definition and type file, read 2026-12-08.
