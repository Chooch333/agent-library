---
title: "Desk Robot Claude Can Drive - Reachy Mini (open hardware)"
type: discovery-brief
mode: unattended
discovered: 2026-12-02
tools: [reachy-mini]
brief_url: ""
draft: false
---
# Desk Robot Claude Can Drive - Reachy Mini (open hardware)

Discovery Brief · 2026-12-02 · revised unattended by the first look (first written 2026-12-01; no chat, no questions)

From a shared X post, a video post read from its caption only: this brief never describes what the video shows. The caption says Reachy Mini is now open-sourced "down to its circuit boards" (three custom boards, editable CAD, wiring and assembly). This revision judges Reachy Mini as a home build: which kit, what it costs today, the steps, the hours, what Claude's side does, and how we would know it is done. Tags: Published = from the maker's own pages or another source checked today. Assumed = our judgment. Inferred = Claude's own answer to a question it would normally ask Charles. Nothing here is tested. Nothing was bought or signed up for.

**Verdict · Shelf.** Come back when: **Charles's yes to $499 for the Reachy Mini Wireless kit, plus shipping and import duties shown at checkout.** A simulator test run needs no money and can go first. Nothing in the tech stops Claude using it: the robot is programmed in Python or JavaScript, has a documented web API, and its repository ships a guide and 13 skill files written for coding agents.

**The circuit-board claim, checked today:** true in part. The boards are not Pollen Robotics' own files. HeyPCB (an AI circuit-board design site, shelf row `heypcb`) rebuilt the robot in its own tool from Pollen's open release (reachy_mini v1.13.0): 78 parts, three boards of its own design (a six-layer head board, a four-layer power board, a two-layer microphone strip), 17 cables and 51 assembly steps, under the same non-commercial share-alike hardware licence. HeyPCB's page calls it "an unofficial replica, not yet built": every check is digital. (Published: heypcb.ai/reachy-mini and HeyPCB's X article, both read today)

## What it is

- **Reachy Mini** is a small expressive desk robot (about 28 cm tall, 1.5 kg) from Pollen Robotics and Hugging Face: a head that moves in six directions on six servo motors, a body that turns ±160°, two moving antennas, a wide-angle camera, four microphones and a 5 W speaker. Nine servos in all. It ships as a kit in three boxes, tools included, about 2.5 hours to assemble, no soldering and no 3D printer. (Published: maker's product and store pages, today)
- **Two versions:** Wireless, $499, with its own Raspberry Pi CM4 computer (16 GB), battery, Wi-Fi and an accelerometer, and a phone app that sets it up and runs it with no computer; Lite, $399, plugs into a Mac, Windows or Linux computer by USB, which does the thinking. Same body, camera, microphones, speaker and apps. (Published today)
- **Add-ons (optional):** a two-wheeled Hoverboard base, $149, pre-order, Wireless only; an NFC Accessory Pack, $35 (three hats that switch the robot's character, a small board to fit in the head, four tags). (Published today)
- **Software:** open-source Python and JavaScript SDKs (Apache 2.0); most apps are web pages that drive the robot from any browser; a REST API on the robot; a free MuJoCo simulator (a physics program that runs the robot with no hardware); 540+ community apps. The repository has an AGENTS.md guide, a CLAUDE.md that points to it, and a `skills` folder of 13 short guides for coding agents (making apps, the web API, safe motor use, testing). (Published: GitHub repo and product page, today)

## Verdict by tool

| Tool | Verdict | Come back when |
|---|---|---|
| Reachy Mini Wireless kit (with SDKs, simulator) | Shelf | Charles's yes to $499 plus shipping and duties; a simulator test run can go first |
| Building one from HeyPCB's open replica | covered by the same row | not before the kit: the replica has never been built and is not priced |

## Where it fits

- Harness steps: s08 Make physical (the family assembles it; the robot moves in the room) and s09 Check for real (its camera and microphones are the first eyes and ears Claude can read at home). (Assumed)
- Blocks: b13 Simulation set (its MuJoCo simulator would be the set's first robot), b01 Phone drives PC (the PC is where Claude can reach a robot on the home network), b16 One skill per tool pack (the repo's own agent skills are most of that pack), b09 Printer kit (custom shells and hats, later), b10 Electronics bench and b14 Fabrication and parts accounts (only for a build from the open board files, later). (Assumed)
- Stack parts: `chats` (Claude drives it through an MCP server, a plug-in that gives Claude tools), `kids-ed` and `family-arcade` (web sites; Reachy Mini apps are web pages too, so an explainer or a game can move the robot), `family-players` (the family uses it). (Assumed)
- It would replace: nothing that runs today. (Assumed)

## What we could use it for

- **Now (Inferred):** Claude can write and run apps against the simulator today, before any kit.
- **Later (Tech Scout, Inferred):** (1) afterward you could have Claude, from a chat on the home PC, look through the robot's camera and turn its head to react while a child works through a kids-ed explainer or plays a family-arcade game, every app first tried in the simulator (`chats`, `kids-ed`, `family-arcade`, `family-players`, s08, s09, b01, b13); (2) two steps on, the same camera is a first pair of eyes for s09: it looks at a print off b09 and says what it sees; (3) an all-local voice once b11 (local model server) exists, so nothing it hears leaves the house; (4) once b10 exists, HeyPCB's replica is a worked starting point for a custom head board (a new sensor, a different camera) designed with HeyPCB's MCP access. Left out: the Hoverboard, which adds roaming but no new kind of work.
- **Cannot:** be reached from a cloud session by itself: it sits on the home network, so the PC (b01) runs the MCP server (Assumed). Cannot be rebuilt to sell: the hardware licence is non-commercial (Published).

**Use-case answers, Inferred** (unattended mode asks no one): (1) Which kit: Wireless, because the family can run it from the phone app with no computer on, and Claude reaches it over Wi-Fi from the PC; Lite saves $100 but ties it to a computer by cable. (2) Kit or build from the open boards: the kit; the replica is unbuilt and would need boards made and assembled, nine servos, a CM4 computer and printed parts. (3) Who does what: the family assembles; Claude writes the apps and the MCP link; Charles says yes to the price and places the order.

## What we checked

Read 2026-12-01: the GitHub README (Apache 2.0 software, 1.7k stars, release v1.15.0), Hugging Face's launch post (July 2025), the hardware datasheet, Pollen's FAQ, three outside builds. Read today: the post page and its thread, HeyPCB's X article and its Reachy Mini page, HeyPCB's home page and blog, the maker's product page and both store pages, the repo's file list, CLAUDE.md and skills folder. The post's short link timed out on both days; the thread named HeyPCB's article, which was read instead. Two built-in searches; no one found who has built the replica. Reachy Mini has shipped since 2025 and the maker cites 14,000+ community members. Tech Scout seated in the Tech Scout role for `could_unlock` and the Later line, judged for a home build.

## What else does this job

- **Building from HeyPCB's replica:** the full design opens in a browser on HeyPCB (an account is needed to open the project), but nobody has built it and nothing is priced. (Published for the page)
- **The Lite kit, $399:** the same robot driven by a computer over USB. (Published)
- What Claude does today without it: nothing physical; only web pages and renders.

## What others are building with it

1. **Jeff Geerling, 2026-02-13:** built the Wireless kit with his children and ran the stock conversation app; flagged a network setup bug and that the app talks to OpenAI by default. Shown working: yes, video and photos. https://www.jeffgeerling.com/blog/2026/testing-reachy-mini-hugging-face-robot/ (Published)
2. **Hackaday, 2026-06-28:** a guide joining Reachy Mini to an all-local voice setup with head and antenna gestures. Shown working: described, not seen. https://hackaday.com/2026/06/28/reachy-mini-desktop-robot-gets-all-local-conversational-ai/ (Published)
3. **reachy-mini-mcp by Artur Skowronski, February 2026:** an MCP server with 16 tools so Claude can see through the camera, track a face, move the head and antennas and play sounds, on the robot or in the simulator. Shown working: a recorded run in the simulator. https://github.com/ArturSkowronski/reachy-mini-mcp (Published)

## Requirements check

- arch-renders: not this tool's job. (Assumed)
- family-arcade and game-dev: not a requirement either speed run has; a game that also moves a robot would be a new piece. (Assumed)

Serving no listed speed run is a reason for Shelf with a when, never Never.

## Risks and cover

- **Wait:** up to 90 days after ordering (maker's own figure); launch buyers report longer waits. Cover: the simulator work fills the wait. (Published)
- **Shipping and duties:** not shown until checkout; made in China, so US import duties may add to the $499. Cover: the yes is to the checkout total, not the list price. (Published for the notice; Assumed for the size)
- **Privacy:** the stock conversation app sends audio to OpenAI by default, and the robot has a camera and microphones near children. Cover: Claude through the MCP server or a local voice setup; robot off when not in use. (Published for the default; Assumed for cover)
- **The replica is unbuilt:** HeyPCB says every check is digital. Cover: treat it as a reference, not a parts list. (Published)
- **Non-commercial hardware licence:** fine for a home build; rules out a product. (Published)

## If adopted

**The build, step by step** (Published for kit, prices and assembly time; Assumed for the rest):

| # | Step | Who | Hours | Dollars |
|---|---|---|---|---|
| 1 | Simulator test run (below): SDK and simulator in a cloud session, the community MCP server, one small web app | Claude | 1 to 2 (a session) | 0 |
| 2 | Order the Wireless kit; add the NFC hat pack only if wanted | Charles | 0.25 | $499 (+$35) plus shipping and duties at checkout |
| 3 | Wait for delivery; Claude writes the first two apps against the simulator meanwhile | Claude | 2 to 4 (build chats) | 0 |
| 4 | Assemble with the printed guide and video, as a family build | family | 2.5 | 0 |
| 5 | Set up with the phone app: Wi-Fi, updates, first moves | Charles | 0.5 | 0 |
| 6 | Claude's side on the PC (b01): run the MCP server, add a tool-pack skill (b16) that points to the repo's AGENTS.md and skills, set privacy (no default cloud voice) | Claude, with Charles at the PC once | 1 | 0 |
| 7 | Put the two apps on the real robot: the robot reacts to a kids-ed explainer and to a family-arcade score | Claude | 1 | 0 |

Parts list today: Reachy Mini Wireless kit $499.00 (everything in the box: structure, nine motors, electronics, CM4 computer, battery, power supply, camera, microphones, speaker, screws, tools). Optional: NFC Accessory Pack $35; Hoverboard $149 (pre-order). Already on hand (Assumed): home Wi-Fi, a phone, the PC from b01. Total: $499 plus shipping and duties; $534 with the hat pack.

His hours: about 3.5 (order, assembly, setup, one sitting at the PC). Claude: about 5 to 8 hours of sessions across steps 1, 3, 6 and 7.

Proof of done: from a chat, Claude has the robot look around the room and say what it sees; a kids-ed explainer page and a family-arcade game each make it move; nothing it hears goes to a cloud voice service by default.

## Test run, if we do one

- The one test problem: from a chat, Claude installs the SDK and simulator, runs the community MCP server against the simulator, and has the simulated robot look at a point, nod and play a sound; then writes one small JavaScript web app from the repo's AGENTS.md and skills alone.
- Input: the Reachy Mini SDK, its MuJoCo simulator, reachy-mini-mcp.
- Variants worth comparing: the MCP server against Claude writing SDK calls directly; the Python SDK against a JavaScript web app.
- Questions only a test can settle: does the simulator run headless (with no screen) in a cloud workspace; how far AGENTS.md and the skills folder carry Claude without help; whether HeyPCB's replica opens and matches the shipped robot (needs an account, so not in a first test).
- Run place: the chat workspace (simulator only, no robot).

## Sources

- The shared X post's caption, saved by the Post Reader; the post page and thread, read 2026-12-02
- x.com/heypcbai/status/2124582154747478478 (HeyPCB article "Design Your Own Reachy Mini"), read 2026-12-02
- heypcb.ai/reachy-mini, heypcb.ai, heypcb.ai/blog — read 2026-12-02
- pollen-robotics.com/reachy-mini — read 2026-12-02
- store.pollen-robotics.com/products/reachy-mini-wireless-version and reachy-mini-lite-version — read 2026-12-02
- github.com/pollen-robotics/reachy_mini (README, CLAUDE.md, skills folder) — read 2026-12-02
- huggingface.co/blog/reachy-mini; huggingface.co/docs/reachy_mini/platforms/reachy_mini/hardware; pollen-robotics.com/reachy-mini/faq — read 2026-12-01
- jeffgeerling.com/blog/2026/testing-reachy-mini-hugging-face-robot; hackaday.com/2026/06/28/reachy-mini-desktop-robot-gets-all-local-conversational-ai; github.com/ArturSkowronski/reachy-mini-mcp — read 2026-12-01
