---
title: "Graphics-Card Effects for Browser Games - TypeGPU Kit"
type: rd-report
brief: typegpu-kit
reviewed: 2026-12-08
test_date: 2026-12-08
test_completed: 2026-12-08
status: draft
tools: [typegpu-kit]
report_url: ""
clips: []
clips_home: "Private project files, lab-outputs/gpu-effects-typegpu-kit/ (test page, recording test and its result, WebGPU probe, results.json; not in this repo)"
draft: true
---
# Graphics-Card Effects for Browser Games

## TypeGPU Kit · 0.1.3 (with TypeGPU 0.12.12 and three.js 0.187.0)

**Test problem:** Study whether Claude can install TypeGPU Kit, build a three.js page that shares the graphics card with it, check a Kit effect without a graphics card, and what it adds to a game's download.

**Test date:** 2026-12-08

**Test completion date:** 2026-12-08

**Rev history:**

0.  **2026-12-08** First report, unattended catch-up

**Report status:** Draft

Evidence key: Tested (we ran it and measured it), Published (from the maker's own documentation), Assumed (our judgment, not yet checked).

## 01 Tech description

**TypeGPU Kit** (`@typegpu/kit`) is a box of ready-made building blocks ("modules") for **WebGPU**, the newer way a web page uses the graphics card, which can also run many small calculations at once ("compute"). Modules cover cameras, lighting and shadows, sky, glow, depth of field, colour grading, particles, trails, crowds, glTF models with skeletons, and sharp text (Published). Each module borrows the page's graphics-card connection, so it can sit beside three.js's WebGPU renderer (Published). It is free (MIT licence), by Software Mansion, version 0.1.3 published 4 December 2026 (Published: npm). It is new and unproven: first published 19 October 2026, with 15 versions since.

The package ships a skill file for coding agents (`skills/typegpu-kit/SKILL.md`, 168 lines) and 66 pages of its docs as Markdown, matched to the installed version (Tested: read in the installed package).

### How it runs

- **Where:** in a browser with full WebGPU, on any device; there is no WebGL fallback (Published).
- **Subscription cost:** none. **Cost to run:** \$0 (Tested).
- **How Claude controls it:** by writing page code; and by a "recording root", a stand-in graphics device that logs what a module would draw, which runs in plain Node with no graphics card (Tested).
- **Needs:** a WebGPU browser and an npm build; shader functions written by hand need the `unplugin-typegpu` build plugin (Published). Ready-made modules worked without it (Tested).

## 02 Findings

The Kit installs and builds cleanly, and its no-graphics-card check works: a 4,096-slot spark particle system set up, recorded one frame (spawn, two steps, tidy-up) and reported 4 shaders, 4 pipelines and 7 buffers in plain Node, with the frame's recording taking 1.4 ms. A tiny page with three.js's WebGPU renderer, a box and Kit particles built in 0.6 s to **354 KB** zipped; the Kit's own part (particles and cameras) was only **79 KB** before zipping, but TypeGPU underneath adds 357 KB. What could not be done here is draw anything: this workspace has no graphics card, and Google's Dawn WebGPU for Node found no driver, so frame rate, the look, and whether the shared-device recipe still works on three.js 0.187 (the docs were written for r186) remain open. Verdict: **Shelf**, unchanged; the drawing test needs a WebGPU browser on a family device or the home PC.

**79 KB** · the Kit's own code for particles and cameras, minified (Tested)

**354 KB** · a whole test page zipped: three.js WebGPU + TypeGPU + Kit (Tested)

**0** · WebGPU devices available in this workspace (Tested)

### Inputs the workflow must supply

- A game already on three.js 0.187 with its WebGPU renderer (Published).
- A WebGPU device to draw on: a family device's browser, or the home PC (Tested that this workspace has none).
- A plain stand-in for each effect where WebGPU is missing (Published need; Assumed cover).

### Harness the Total Harness project needs to build

- A recording-root check in the arcade's tests, so each Kit effect is checked in Node before any device run (Assumed).
- The effects layer in the second game kit, with both versions pinned (Assumed).
- A device run place with WebGPU for the look and frame-rate test (Assumed).

## 03 Experiment parameters

We installed the Kit at today's version, ran one Kit module on its no-graphics-card recording device, bundled a page that joins it to three.js's WebGPU renderer, and probed for a real WebGPU device.

**Test input:** the Kit's particles module with its documented spark settings (4,096 slots, gravity, drag, one 40-spark burst) (Published settings; Tested run).

**The test:** (1) `recordingRoot()` + orbit camera + `particles.create`, `initAsync`, then spawn, two steps and compact in one compute pass; (2) esbuild bundle of a page that follows the Kit's "beside other renderers" recipe; (3) Dawn WebGPU in Node (`webgpu` 0.6 from npm) asked for an adapter.

**Capabilities tested:** install; the shipped skill and docs; a module on the recording device; bundling beside three.js.

**Capabilities not tested:**

- Drawing, frame rate and look, because there is no graphics card or browser in this workspace, and the Dawn package found no Vulkan driver (installing a software driver from the system's package list was not allowed here).
- The shared-device recipe at run time on three.js 0.187, for the same reason.
- How well Claude writes larger Kit scenes from the skill alone (a page this small proves little).

**Output:** recording log counts; bundle size by part.

**Settings:** esbuild 0.28.2, minified ES module, ES2022 target; Node 22.23.5.

**Machines and versions:** this cloud workspace, 4 processor cores, no graphics card (Tested).

**What we measured:**

- **Install time:** npm install of the Kit, TypeGPU, three.js and esbuild.
- **Recording:** shaders, pipelines, buffers and dispatches logged for one particle frame, and time to record it.
- **Bundle size:** bytes by library, and zipped total.
- **WebGPU:** whether a real device can be had in this workspace.

**Side checks:** the Kit's `peerDependencies` list `webgpu` (Dawn for Node) for its own tests (Published).

**Saved test files:** private project files, `lab-outputs/gpu-effects-typegpu-kit/`: `rec-test.mjs`, `recording_result.json`, `page.js`, `dawn-probe.mjs`, `results.json`.

## 04 Results by test environment

### Node, recording device (no graphics card)

TypeGPU Kit 0.1.3 · `recordingRoot` · **Verdict: Shelf**

- **Import:** 185 ms (Tested)
- **One particle frame recorded:** 1.4 ms; 5 compute dispatches, 1 submit (Tested)
- **Logged:** 4 shaders (6,177 characters of shader code), 4 pipelines, 7 buffers, no errors (Tested)
- **Cost:** \$0
- **Quality:** checks the module's structure, not its look.
- **Verdict note:** A real, cheap check for the arcade's robot tests; it does not replace drawing on a device.

### Page bundle beside three.js WebGPU (built, not drawn)

three.js 0.187.0 WebGPU + TypeGPU 0.12.12 + Kit 0.1.3 · **Verdict: Shelf**

- **Install:** 10.5 s (Tested)
- **Build:** 0.57 s; 1.24 MB minified, 354 KB zipped (Tested)
- **By part:** three.js WebGPU 820 KB, TypeGPU 357 KB, Kit 79 KB, our page 0.6 KB (Tested)
- **Cost:** \$0
- **Quality:** not seen.
- **Verdict note:** Size is fine for a game; come back to draw it on a WebGPU device.

### Dawn WebGPU in Node (real device attempt)

`webgpu` 0.6 · **Verdict: Shelf**

- **Result:** no adapter: "found no drivers" (Tested)
- **Cost:** \$0
- **Verdict note:** This workspace can't stand in for a family device; the drawing test needs a WebGPU browser.

No comparison image: nothing was drawn.

## 05 Use cases

### Now

- None running; today's games are on three.js 0.160 without WebGPU (Published).

### Later

- Glow, particles and depth of field in the second game kit, each with a plain stand-in (Assumed).
- Live graphics-card simulations (smoke, a flock) in Explore explainers once a kids-ed kit on WebGPU exists (Assumed).
- A recording-root check of every Kit effect in Node before any device run (Tested that it works).

### Cannot

- Run where WebGPU is missing; no WebGL fallback (Published).
- Draw in this cloud workspace (Tested).

## 06 Requirements check (game-dev speed run)

| Requirement            | Answer      | Path |
|------------------------|-------------|------|
| Looks like a real game | **Unknown** | Its glow, light and particles target exactly this step, but nothing was drawn (Assumed). |
| Every family device    | **Partly**  | WebGPU only; each effect needs a plain stand-in (Published). |
| Small downloads        | **Yes**     | 354 KB zipped for the whole test page; the Kit's own share is small (Tested). |

## 07 Risks and cover

- **The three.js recipe leans on three.js internals** and was written for r186. Cover: pin both and add the recording check (Published / Assumed).
- **No WebGL fallback.** Cover: a plain stand-in per effect (Published / Assumed).
- **Fast releases** (15 in seven weeks). Cover: pin the version; the shipped skill matches it (Published / Tested).

## 08 If adopted

- **What gets built:** an effects layer in the second game kit, a Node recording check per effect, and stand-ins for devices without WebGPU.
- **Dollars:** \$0.
- **Your hours:** playing one test game on a phone and a laptop (Assumed).
- **Proof of done:** one arcade game shows a Kit effect on a WebGPU device, its stand-in elsewhere, and its recording check passes in the robot test (Assumed).

------------------------------------------------------------------------

## 09 Sources

- Discovery Brief: Graphics-Card Effects for Browser Games and Explainers - TypeGPU Kit (typegpu-kit), 2026-12-01.
- npm registry: `@typegpu/kit` 0.1.3 (MIT; versions since 2026-10-19), `typegpu` 0.12.12, `three` 0.187.0, `webgpu` 0.6, read 2026-12-08.
- The Kit's shipped docs, read in the installed package 2026-12-08: `skills/typegpu-kit/SKILL.md`, `docs/kit/testing.md`, `docs/kit/particles.md`, `docs/kit/cameras.md`, `docs/recipes/other-renderers.md`.
- [TypeGPU Kit on GitHub](https://github.com/software-mansion/typegpu-kit) and [docs](https://docs.swmansion.com/typegpu-kit) (via the brief).
