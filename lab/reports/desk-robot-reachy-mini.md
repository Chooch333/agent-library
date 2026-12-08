---
title: "Desk Robot Claude Can Drive - Reachy Mini"
type: rd-report
brief: reachy-mini
reviewed: 2026-12-08
test_date: 2026-12-08
test_completed: 2026-12-08
status: draft
tools: [reachy-mini]
report_url: ""
clips:
  - env: Cloud workspace, MuJoCo simulator headless
    anchor: sim-headless
    file: sim_sdk_test.json
clips_home: "/mnt/project-files/lab-outputs/desk-robot-reachy-mini/ (SDK test script and result, simulator log, the robot's web API description)"
draft: true
---
# Desk Robot Claude Can Drive

## Reachy Mini · reachy-mini 1.15.1 (SDK and daemon) · MuJoCo 3.3.0 simulator

**Test problem:** Study whether Claude can install the Reachy Mini software and drive a simulated robot from a cloud session with no screen, before any kit is bought.

**Test date:** 2026-12-08

**Test completion date:** 2026-12-08

**Rev history:**

0.  **2026-12-08** First report, unattended catch-up

**Report status:** Draft

Evidence key: Tested (we ran it and measured it), Published (from the maker's own documentation), Assumed (our judgment, not yet checked).

## 01 Tech description

Reachy Mini is a small open-source desk robot from Pollen Robotics and Hugging Face: a head that moves in six directions, a body that turns, two moving antennas, a wide camera, four microphones and a speaker; nine motors in all. It ships as a kit in three boxes that takes about 2.5 hours to put together, with no soldering or printer (Published, brief 2026-12-02). A **daemon** (a background program) runs on the robot, or on a computer in simulation, and offers a web API; the Python SDK talks to it (Tested). The **simulator** runs the robot in MuJoCo, a free physics program, with no hardware (Published, Tested). Shipping since 2025 (Published).

### How it runs

- **Where:** the daemon on the robot (Wireless) or on a USB-tethered computer (Lite); in simulation, on any Linux, Mac or Windows computer (Published). In this cloud workspace, headless (Tested).
- **Price today:** Wireless $499, Lite $399, per the store pages' own descriptions; the store showed euro prices to this workspace (€435 and €350). Import duties are added at checkout; lead time up to 90 days (Published, read 2026-12-08).
- **Licence:** software Apache 2.0; hardware non-commercial share-alike (Published, brief).
- **Cost to run:** $0 for the simulator (Tested).
- **How Claude controls it:** Python SDK (`goto_target`, `look_at_world`, joint reads), or plain web calls to the daemon: 86 web addresses, among them `/api/move/goto`, `/api/state/full`, `/api/media/play_sound` (Tested).
- **Needs:** for the kit, home Wi-Fi and the PC from block 1 to run Claude's side; for the simulator on Linux, two system packages (below) (Tested).

## 02 Findings

It works headless. From an empty folder, the SDK and simulator installed in about 30 seconds once two Ubuntu packages were added, the simulator started with no screen, and a script turned the head to look at a point, nodded twice, moved the antennas and turned the body 45°, reading every position back; the whole run took **5.6 seconds** (Tested). A plain web call (no SDK) also turned the head, so a web page or any tool can drive it (Tested). The first install failed: on Ubuntu the package needs the system's GObject and GStreamer developer files (`libgirepository1.0-dev`, `gir1.2-gstreamer-1.0`), which the PyPI page does not mention (Tested). The camera and sound were switched off for the test, so "look through the camera" was not tried. Verdict stays **Shelf**: the free half the brief asked about is proven, and the kit waits on a yes to $499 plus duties.

**5.6 s** for look, nod, antennas and body turn in the simulator, all read back (Tested)

**~30 s** install once the two system packages are present (Tested)

**86** web API addresses on the daemon (Tested)

### Inputs the workflow must supply

- On Linux: the two system packages before `pip install "reachy-mini[mujoco]"`.
- For the real robot: the kit, assembled, on home Wi-Fi, and a PC Claude can reach.
- A privacy choice: no default cloud voice service (Published, brief).

### Harness the Total Harness project needs to build

- A small Claude skill or connector that starts the simulator headless and offers look, nod, antennas, body turn and sound as tools (the community MCP server named in the brief does this; it was not run here).
- A test that runs every app against the simulator before it touches the real robot.

## 03 Experiment parameters

We installed the published package by its exact name, started the simulator with no screen, and drove it twice: through the Python SDK and through a plain web call.

**Test input:** `reachy-mini[mujoco]==1.15.1` from PyPI into an empty folder; a 40-line script we wrote.

**The test:** start the daemon with `--sim --headless --no-media`; from the SDK, look at a point 0.5 m ahead and 0.2 m left, nod twice, set the antennas to ±0.6 rad, turn the body 45°, return home; read back positions; time each step. Then one web call to `/api/move/goto`.

**Capabilities tested:** install, headless simulator, SDK moves and read-back, the web API.

**Not tested, because:** the camera, microphones and speaker were off (`--no-media`), so seeing and sound were not tried; the community MCP server was not run (a small outside repository; read about in the brief only); the real robot costs $499.

**Output:** JSON timings and read-back values, the simulator log, the API description.

**Settings:** default analytic kinematics; moves of 0.4 to 1.0 s with smooth (minimum-jerk) motion.

**Machines and versions:** the cloud workspace (Ubuntu 24.04, Python 3.13, no graphics card); reachy-mini 1.15.1; MuJoCo 3.3.0.

**What we measured:** install time; time per move; positions read back against targets.

**Side checks:** a first install failed on a missing system package and passed after two Ubuntu packages were added (Tested).

**Saved test files:** `/mnt/project-files/lab-outputs/desk-robot-reachy-mini/sim_test.py`, `sim_sdk_test.json`, `daemon_sim_headless.log`, `rest_api_openapi.json`.

## 04 Results by test environment

### Cloud workspace, MuJoCo simulator headless

Ubuntu 24.04 · reachy-mini 1.15.1 · MuJoCo 3.3.0 · **Verdict: Shelf**

Output: `sim_sdk_test.json`

- **Time:** connect 0.03 s; look 1.0 s; two nods 2.0 s; antennas 0.5 s; body turn 1.0 s; home 1.0 s; total 5.6 s (Tested).
- **Read-back:** antennas 0.58 rad for a 0.6 target; body 44.4° for 45°; head turned 18.5° toward a point 21.8° off-centre (part of the turn is taken by the body when automatic body turning is on) (Tested). Web call: head reached 0.37 rad for 0.40 (Tested).
- **Cost:** $0 (Tested).
- **Quality:** every move ran on time and close to target; no errors.
- **Verdict:** Shelf.
- **Verdict note:** the free simulator half works in a cloud session with no screen, so apps can be written and tried before a kit arrives. The kit waits on a yes to $499 plus import duties at checkout.

## 05 Use cases

### Now

- Write and try robot apps against the simulator in a cloud session (Tested).

### Later

- A robot that reacts while a child works through an explainer or plays an arcade game, every app first tried in the simulator (Assumed, from the brief).
- The robot's camera as a first pair of eyes on things at home (Assumed).

### Cannot

- Reach the real robot from a cloud session; it sits on the home network (Assumed).
- Be rebuilt to sell: the hardware licence is non-commercial (Published).

## 06 Requirements check

| Requirement | Answer | Path |
|---|---|---|
| arch-renders | **Not this tool's job** | (Assumed) |
| family-arcade, game-dev | **Not this tool's job** | A game that also moves a robot would be a new piece; its web API makes it possible (Tested for the API). Shelf with a when, not Never. |

## 07 Risks and cover

- **Missing system packages on Linux.** Cover: name the two packages in the skill (Tested).
- **Long wait for the kit (up to 90 days).** Cover: simulator work fills it (Published).
- **Duties on top of $499.** Cover: the yes is to the checkout total (Published).
- **Camera and microphones near children; the stock voice app uses a cloud service.** Cover: Claude's own tools or a local voice; robot off when unused (Published, brief).

## 08 If adopted

- **What gets built:** a simulator skill with the move tools; then, after the kit, the same tools pointed at the real robot.
- **Dollars:** $0 for the simulator; $499 plus shipping and duties for the Wireless kit (Published).
- **Your hours:** about 3.5 to order, assemble and set up (Assumed, from the brief).
- **Proof of done:** from a chat, the real robot looks around, nods and plays a sound, after the same commands passed in the simulator.

------------------------------------------------------------------------

## 09 Sources

- Discovery Brief: Desk Robot Claude Can Drive - Reachy Mini (reachy-mini), 2026-12-02.
- PyPI `reachy-mini` 1.15.1 (released 2026-11-24), installed and run 2026-12-08.
- store.pollen-robotics.com, Wireless and Lite product pages — prices, duties, lead time, read 2026-12-08.
- Test results in the saved files, 2026-12-08.
