---
title: "Self-Repairing Modular Robot Kit - Truss Links"
type: rd-report
brief: truss-links
reviewed: 2026-12-08
test_date: 2026-12-08
test_completed: 2026-12-08
status: draft
tools: [truss-links]
report_url: ""
clips:
  - env: Cloud workspace, PyBullet headless
    anchor: pybullet-headless
    file: link_sim_result.json
clips_home: "/mnt/project-files/lab-outputs/robot-modules-truss-links/ (stand-in link script and its timing result)"
draft: true
---
# Self-Repairing Modular Robot Kit

## Truss Links (Columbia Creative Machines Lab) · PyBullet 3.2.7

**Test problem:** Study whether the Truss Links physics simulation can run headless in a cloud workspace before any part is bought, and what a working link costs.

**Test date:** 2026-12-08

**Test completion date:** 2026-12-08

**Rev history:**

0.  **2026-12-08** First report, unattended catch-up

**Report status:** Draft

Evidence key: Tested (we ran it and measured it), Published (from the maker's own documentation), Assumed (our judgment, not yet checked).

## 01 Tech description

A Truss Link is a stick-shaped robot module, 28 cm long, that stretches to 43 cm with two small linear motors inside, with a magnetic ball connector at each end that can let go. Links join into shapes, drop a broken link and take in a spare; the lab calls this "robot metabolism" (Published, brief 2026-12-02). Released under the MIT licence: print files and a build guide, firmware, a Python controller over Wi-Fi, and a simulation built on **PyBullet**, a free physics program (Published). It is a university lab release: the simulation repository has 2 stars and no forks, and no outside build was found (Published, read 2026-12-08). In the paper's experiments a person steered the links or ran pre-written scripts (Published).

### How it runs

- **Where:** the simulation on any computer with Python; real links on a home Wi-Fi network, steered by a PC on the same network (Published).
- **Subscription cost:** none; all MIT (Published).
- **Cost to run:** $0 for the simulation (Tested). About $230 in bought parts for one real link, about $1,300 for six (Assumed, from the brief; the motor maker's page did not load today, so the $90-a-motor price is carried from the brief).
- **How Claude controls it:** Python, both for the simulation and the Wi-Fi controller (Published).
- **Needs:** a desktop printer (block 9), a soldering bench (block 10), a PC on the links' Wi-Fi (block 1); the original Wi-Fi board is no longer sold, so the firmware must move to a current board first (Published, brief).

## 02 Findings

PyBullet installs from PyPI and runs headless (no screen) in this cloud workspace: a stand-in for six links, each stretching from 0.28 m to 0.43 m and back, simulated 20 seconds in 0.65 seconds, about **30 times faster than real time**, hitting both lengths exactly (Tested). The install built PyBullet from source and took 2 minutes 23 seconds (Tested). The lab's own simulation was read, not run: it is a 2-star university repository, its README launches the experiments with a `--gui` flag (a screen) and shows no headless switch, pins PyBullet 3.2.6 (one version older than tested), and also pulls in PyTorch, OpenCV and Numba (Published). So the physics engine fits a cloud run; whether the lab's experiment scripts run without a screen is still open. Verdict stays **Shelf**: the free simulation path is confirmed workable, and the hardware still waits on blocks 9, 10 and 1, the firmware port, and a yes to the figure.

**~30×** faster than real time, six stand-in links headless (Tested)

**2 m 23 s** to install PyBullet from PyPI (Tested)

**~$230** in bought parts for one real link (Assumed, from the brief)

### Inputs the workflow must supply

- The lab's simulation repository and its experiment files.
- For hardware: the print files, a current Wi-Fi board, two linear motors per link, batteries.
- The home Wi-Fi details written into the firmware, on a guest network.

### Harness the Total Harness project needs to build

- A headless run of the lab's experiments (a small patch or wrapper that opens PyBullet without a screen), saving videos or numbers.
- The firmware moved to a current Wi-Fi board, compiled but not flashed.

## 03 Experiment parameters

We checked whether the simulation engine runs headless here, using our own small model of a link rather than the lab's unpopular repository.

**Test input:** a script we wrote: one link modelled as two tubes on a sliding joint (0 to 0.15 m of travel, so 0.28 to 0.43 m long), six of them on a floor, gravity on.

**The test:** install PyBullet 3.2.7 by exact name into an empty folder; open it with no screen (DIRECT mode); stretch every link for 5 s and shrink it for 5 s, twice (20 simulated seconds at 240 steps a second); time it.

**Capabilities tested:** install from PyPI, headless start, a sliding motor joint like the link's, speed.

**Not tested, because:** the lab's own experiment scripts were read, not run (a 2-star repository, and its README shows only the screen mode); real links need about $230 of parts, a printer and a bench; the firmware port needs the board's build tools and was not attempted today.

**Output:** a JSON result with timing and link lengths.

**Settings:** 1/240 s time step; motor force 50 N; speed limit 0.05 m/s.

**Machines and versions:** the cloud workspace (Ubuntu 24.04, Python 3.13, no graphics card); PyBullet 3.2.7.

**What we measured:** install time; wall-clock time for 20 simulated seconds; link length at the end of each 5-second phase.

**Side checks:** headless start time 0.014 s (Tested).

**Saved test files:** `/mnt/project-files/lab-outputs/robot-modules-truss-links/link_sim.py` and `link_sim_result.json`.

## 04 Results by test environment

### Cloud workspace, PyBullet headless

Ubuntu 24.04 · Python 3.13 · PyBullet 3.2.7 · DIRECT mode · **Verdict: Shelf**

Output: `link_sim_result.json`

- **Time:** 0.65 s for 20 simulated seconds, six links (Tested); install 2 m 23 s (Tested).
- **Cost:** $0 (Tested).
- **Quality:** each link reached 0.43 m stretched and 0.28 m shrunk on schedule (Tested). This is our stand-in, not the lab's model with magnetic ends.
- **Verdict:** Shelf.
- **Verdict note:** the engine runs headless and fast here, so the lab's fold-and-swap experiments can be tried in a cloud session once someone adds a no-screen switch to them. Hardware still waits on blocks 9, 10 and 1, the firmware port, and a yes to about $230 for one link.

## 05 Use cases

### Now

- Simulation work in a cloud session: try link shapes and moves with no hardware (Tested for the engine).

### Later

- One link, then six, built mostly from files: printed shells, bought motors, Claude's parts list and firmware port (Assumed, from the brief).
- A kids explainer built on the simulation (Assumed).

### Cannot

- Find and take in spare links by itself; the paper's runs were steered by a person or scripts (Published).
- Reach real links on a home network from a cloud session (Assumed).

## 06 Requirements check

| Requirement | Answer | Path |
|---|---|---|
| arch-renders, family-arcade, game-dev | **Not this tool's job** | None of the listed speed runs has a robot (Assumed). Shelf with a when, not Never. |

## 07 Risks and cover

- **The lab's experiment scripts may assume a screen.** Cover: run them with PyBullet's no-screen mode; it works here (Tested for the engine).
- **The Wi-Fi board is no longer sold.** Cover: port the firmware before any parts list (Published, brief).
- **Cost sits in the motors.** Cover: one pilot link before six (Assumed).
- **Soldering, heat gun and strong magnets.** Cover: adult work at the bench (Assumed).

## 08 If adopted

- **What gets built:** a headless runner for the lab's experiments; then the firmware port and parts list; then one pilot link.
- **Dollars:** $0 for the simulation; about $230 for one link, about $1,300 for six (Assumed, from the brief).
- **Your hours:** none for the simulation; 4 to 6 to build the first link (Assumed, from the brief).
- **Proof of done:** the lab's diamond-to-tetrahedron fold runs headless in a cloud session and saves a video; later, a real link's stretch matches the simulation's.

------------------------------------------------------------------------

## 09 Sources

- Discovery Brief: Self-Repairing Modular Robot Kit - Truss Links (truss-links), 2026-12-02.
- github.com/RobotMetabolism/TrussLinkSimulation — files, MIT licence, requirements, run commands, read 2026-12-08 (the fetched copy of the page was dated 2026-10-20).
- PyPI `pybullet` 3.2.7, installed and run 2026-12-08.
- Test result: `link_sim_result.json`, 2026-12-08.
