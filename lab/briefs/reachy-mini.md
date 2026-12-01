---
title: "Desk Robot Claude Can Drive - Reachy Mini (open hardware)"
type: discovery-brief
mode: unattended
discovered: 2026-12-01
tools: [reachy-mini]
brief_url: ""
draft: false
---
# Desk Robot Claude Can Drive - Reachy Mini (open hardware)

Discovery Brief · 2026-12-01 · written unattended by the first look (no chat, no questions)

From a shared X post, a video post read from its caption only: this brief never describes what the video shows. The caption says Reachy Mini is now open-sourced "down to its circuit boards" (three custom boards, editable CAD, wiring and assembly), rebuilt end to end in HeyPCB. The post's link did not load (two tries), and the release itself could not be opened today, so the board files are known from the caption only. Tags: Published = from the maker's own pages or another source checked today. Assumed = our judgment. Inferred = Claude's own answer to a question it would normally ask Charles. Nothing here is tested.

**Verdict · Shelf.** Come back when: **a test run in Reachy Mini's free simulator (no robot), then Charles's yes to $499 for the Wireless kit (or $399 for the Lite)**. Nothing in the tech itself stops Claude using it: the robot is programmed in Python or JavaScript, has a documented web API, and its repository ships instructions written for coding agents.

## What it is

- **Reachy Mini** is a small expressive desk robot (about 28 cm tall, 1.5 kg) from Pollen Robotics and Hugging Face: a head that moves in six directions, a turning body, two moving antennas, a wide-angle 12 MP camera, four microphones and a 5 W speaker. It ships as a kit that takes 2 to 3 hours to assemble, no soldering. (Published: Hugging Face launch post, hardware datasheet, Pollen FAQ)
- **Two versions:** Lite (plugs into a Mac, Linux or Windows computer by USB, which does the thinking) and Wireless (its own Raspberry Pi CM4 computer, battery and Wi-Fi). (Published)
- **Software:** an open-source Python SDK and a JavaScript SDK; most apps are web pages that drive the robot from any browser. A REST API with live updates runs on the robot, and a MuJoCo simulator lets code run with no robot. Community apps install from Hugging Face. (Published: GitHub README, Pollen FAQ)
- **Built for coding agents:** the repository has an AGENTS.md guide and tells users of Claude Code and similar tools to point their agent at it to start building apps. (Published)
- **The hardware files:** the robot's own repository says hardware design files are under a Creative Commons non-commercial share-alike licence; Pollen's FAQ says printable STL parts are out and full STEP (editable CAD) files are planned. The post says the three circuit boards, editable CAD, wiring and assembly are now published through HeyPCB, a website where an AI designs circuit boards (already on the shelf). Not seen today. (Published for the licence and FAQ; caption only for the board release)

## Verdict by tool

| Tool | Verdict | Come back when |
|---|---|---|
| Reachy Mini (kit, SDKs, simulator, open hardware files) | Shelf | A simulator test run; a kit waits on Charles's yes to $499 (Wireless) or $399 (Lite) |

## Where it fits

- Harness steps: s08 Make physical (a robot that moves in the room) and s09 Check for real (its camera and microphones are eyes and ears Claude can read). (Assumed)
- Blocks: b10 Electronics bench and b14 Fabrication and parts accounts (only for the build-it-yourself route from the open board files), b09 Printer kit (printable shell parts and custom skins). (Assumed)
- Stack parts: `kids-ed` and `family-arcade` (both are web sites; Reachy Mini apps are web pages too, so an explainer or game could move the robot), `family-players` (the family plays with it), `chats` (through a community MCP server, see below). (Assumed)
- It would replace: nothing that runs today. (Assumed)

## What we could use it for

- **Now (Inferred):** nothing running. Claude could write and run apps against the simulator today.
- **Later (Tech Scout, Inferred):** (1) a kids-ed explainer or family-arcade game that also moves the robot, so a page and something on the desk react together, written and tried against the simulator first (kids-ed, family-arcade, family-players); (2) a camera Claude can aim at the desk, a first pair of eyes for s09: looking at a print off b09 or a board from b10 and saying what it sees; (3) an all-local voice setup once b11 (local model server) exists, so nothing the robot hears leaves the house. Left out: building the robot from the open board files through heypcb, since that release could not be opened today.
- **Cannot:** be reached from a cloud session on its own: the robot sits on the home network, so a person's computer or a home link (b01) has to be in between (Assumed). It cannot be legally rebuilt to sell: the hardware licence is non-commercial (Published).

**Use-case answers, Inferred** (unattended mode asks no one): (1) Who would use it: Claude writes the apps and drives the robot through an MCP server; the family assembles the kit and plays with it. (2) Which job: a physical companion for kids-ed explainers and family games, and a desk robot Claude can see and speak through. (3) Kit or build from the open boards: the kit first, because the board release is unverified and building means ordering boards, motors and printed parts.

## What we checked

The saved post caption (a video post: caption only). Read today: the Reachy Mini GitHub README (Apache 2.0 software, 1.7k stars, 357 forks, release v1.15.0), Hugging Face's launch post (2025-07-09, prices now shown as $399 Lite and $499 Wireless plus tax and shipping), the hardware datasheet, Pollen's FAQ, Pollen's 2021 forum post releasing the electronics of the larger Reachy robot, HeyPCB's home page, and three outside builds (below). The post's short link timed out twice; two built-in searches found no public page for the board release. A February 2026 review gives $449 for the Wireless version, so prices have moved. Reachy Mini has shipped since 2025 and has an active community. Tech Scout was seated on this brief on 2026-12-01 (full mode, run in the filing session itself rather than a separate helper) and wrote the "Later" line and the shelf row's `could_unlock`.

## What else does this job

- **Building it from the open files** (the route the post describes): boards ordered from a board maker, servo motors bought, shell parts printed. Not priced today. (Assumed)
- **HeyPCB** (shelf row `heypcb`): its home page now lists "API and MCP access" on every plan, which the October brief found missing. That changes how Claude could reach it, worth a re-read of that row. (Published today)
- What Claude does today without it: nothing physical; Claude only makes web pages and renders.

## What others are building with it

1. **Jeff Geerling, 2026-02-13:** built the Wireless kit with his children and ran the Conversation App; flagged a network setup bug and that the app talks to OpenAI by default without asking. Shown working: yes, with a video and photos. https://www.jeffgeerling.com/blog/2026/testing-reachy-mini-hugging-face-robot/ (Published)
2. **Hackaday, 2026-06-28:** a guide joining Reachy Mini to an all-local voice stack (voice detection, speech-to-text, a small local language model, text-to-speech) with head and antenna gestures. Shown working: described; not seen. https://hackaday.com/2026/06/28/reachy-mini-desktop-robot-gets-all-local-conversational-ai/ (Published)
3. **reachy-mini-mcp by Artur Skowronski, February 2026:** an MCP server with 16 tools so Claude can see through the camera, scan the room, track a face, move the head and antennas and play sounds, robot or simulator. Shown working: a recorded dry run in the simulator. https://github.com/ArturSkowronski/reachy-mini-mcp (Published)

## Requirements check

- arch-renders: not this tool's job. (Assumed)
- family-arcade and game-dev: not this tool's job today; the games are on screens. A game that also moves a robot would be a new piece, not a requirement either speed run has. (Assumed)

Serving no listed speed run is a reason for Shelf with a when, never Never.

## Risks and cover

- **Open hardware is partly unverified:** a June 2026 commenter noted that full CAD and boards were not yet out, and the board release in the post could not be opened today. Cover: buy the kit, treat the open files as a bonus until they are seen. (Published for the comment)
- **Non-commercial hardware licence:** fine for a family build; rules out any product built on it. (Published)
- **Privacy:** the stock Conversation App sends audio to OpenAI by default, and the robot has a camera and microphones near children. Cover: use a local voice stack (finding 2) or Claude through an MCP server, and keep the robot off when not in use. (Published for the default; Assumed for cover)
- **Delivery delays:** several buyers on the launch post report long waits past the stated 90 days. (Published: launch-post comments)
- **Money:** $399–$499 plus tax and shipping. Cover: nothing is bought until Charles says yes. (Published)

## If adopted

What gets built: a small set of Reachy Mini web apps (for example, the robot reacting to a kids-ed explainer or an arcade score) and an MCP connection so Claude can see and move it. Dollars: $499 for the Wireless kit (or $399 Lite), plus tax and shipping. His hours: about 2.5 hours of assembly, a good family build, and about 30 minutes of Wi-Fi setup (Published for assembly; Assumed for setup). Proof of done: Claude, from a chat, has the robot look around the room and describe it, and a family web page makes it react.

## Test run, if we do one

- The one test problem: from a chat, Claude installs the SDK and simulator, runs a community MCP server against the simulator, and has the simulated robot look at a point, nod and play a sound.
- Input: the Reachy Mini SDK, its MuJoCo simulator and the reachy-mini-mcp server.
- Variants worth comparing: the Python SDK against a JavaScript web app; the MCP server against Claude writing SDK calls directly.
- Questions only a test can settle: does the simulator run headless in a cloud workspace; how much of the app work Claude can do from AGENTS.md alone; whether the HeyPCB board files can be opened and match the shipped robot.
- Run place: the chat workspace (simulator only, no robot).

## Sources

- The shared X post's caption, saved by the Post Reader
- github.com/pollen-robotics/reachy_mini — read 2026-12-01
- huggingface.co/blog/reachy-mini — read 2026-12-01
- huggingface.co/docs/reachy_mini/platforms/reachy_mini/hardware — read 2026-12-01
- pollen-robotics.com/reachy-mini/faq — read 2026-12-01
- forum.pollen-robotics.com/t/electronics-cad-release/340 — read 2026-12-01
- heypcb.ai — read 2026-12-01
- jeffgeerling.com/blog/2026/testing-reachy-mini-hugging-face-robot — read 2026-12-01
- hackaday.com/2026/06/28/reachy-mini-desktop-robot-gets-all-local-conversational-ai — read 2026-12-01
- github.com/ArturSkowronski/reachy-mini-mcp — read 2026-12-01
