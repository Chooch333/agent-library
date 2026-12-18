---
title: "Real-Time 3D Scenes Claude Writes in Code - three.js WebGPU and TSL"
type: rd-report
brief: threejs-webgpu-tsl
reviewed: 2026-12-18
test_date: 2026-12-18
test_completed: 2026-12-18
status: draft
tools: [threejs-webgpu-tsl]
report_url: ""
clips:
  - env: "TSL finish on WebGPU (headless Chrome, software device, cloud)"
    anchor: tsl-webgpu
    file: still_webgpu_cloud.png
  - env: "Same TSL forced to WebGL 2 (headless Chrome, software, cloud)"
    anchor: tsl-webgl2
    file: still_webgl2_cloud.png
  - env: "Day write-ups read as a method source (30 READMEs)"
    anchor: day-docs
    file: ""
image: compare_webgpu_webgl2_cloud.png
clips_home: "the night run's own cloud workspace only (test page source, bundle, both stills, the comparison image, both generated shaders, results.json); not kept, and not in this repo. The test page is described in full under 03 so it can be rewritten."
draft: true
---
# Real-Time 3D Scenes Claude Writes in Code

## three.js 0.187.0 · WebGPURenderer + TSL (WebGPU and forced WebGL 2)

**Test problem:** Study whether Claude, working from the Codevember day write-ups and one shading file, can rebuild the Kelp day's underwater finish (caustics plus water fog toward the eye) as one shared TSL function that draws the same on WebGPU and on the forced WebGL 2 path, and what the write-ups give a coding agent as a source of graphics methods.

**Test date:** 2026-12-18

**Test completion date:** 2026-12-18

**Rev history:**

0. 2026-12-18 · First report, unattended (night run)

**Report status:** Draft

Evidence key: Tested (we ran it and measured it), Published (from the maker's own documentation), Assumed (our judgment, not yet checked).

## 01 Tech description

**WebGPURenderer** is three.js's newer renderer. It draws with WebGPU (the newer way a web page uses the graphics card, which can also run many small calculations at once, "compute") and falls back on its own to WebGL 2 where WebGPU is missing; `forceWebGL` forces the fallback for testing (Published: three.js manual). **TSL** (Three.js Shading Language) writes shaders, the small programs the graphics card runs per pixel or per corner point, as JavaScript functions, and turns the same code into WGSL for WebGPU or GLSL for WebGL (Published: three.js TSL wiki). three.js is free under the MIT licence; 0.187.0 is still the newest release on npm today, published 2026-10-30 (Published: npm, read 2026-12-18).

The worked example is the Codevember 2026 repo: thirty interactive browser scenes, one a day through November, on three.js's WebGPU renderer and TSL with React Three Fiber, Rapier physics and Next.js, MIT licensed. Each day has a README with a "Technical overview" (Published: repo, read 2026-12-18). It is one person's month of work, new, with Claude listed as a contributor: said once, here.

### How it runs

- **Where:** in a web browser, on any device; full effects need WebGPU, and the renderer falls back to WebGL 2 elsewhere (Published).
- **Subscription cost:** none; MIT (Published).
- **Cost to run:** $0 (Tested).
- **How Claude controls it:** by writing page code, building it with npm and esbuild, and checking it in headless Chrome; Chrome in this workspace offered a WebGPU device (a software one) as well as WebGL 2, so both paths can be drawn and read back with no screen (Tested).
- **Needs:** an npm or import-map build; a WebGPU browser for the full path; a real graphics card to judge smoothness (Published for the build; Tested that the software device draws; Assumed for smoothness).

## 02 Findings

Claude rebuilt the Kelp day's finishing idea as one TSL function (`underSea`: moving caustics traced up to the surface toward the sun, light through thin blades, then water fog and depth darkening toward the eye) and laid it over every material in a plain test scene (sand floor, six rocks, nine blades). It compiled and drew on the first build on both paths: the same function became a 10,086-character WGSL shader on WebGPU and a 9,299-character GLSL shader on forced WebGL 2, and the two frames match to a mean of 0.13 out of 255 per channel, with 0.27% of pixels off by more than 2. So "one shader source for both paths" holds for this kind of finish, and it can be checked in the cloud. What stays open is smoothness on a family device: both draws ran on a software device, so no frame rate here means anything. The thirty day write-ups turn out to be a method index rather than a recipe book: every day has a technical overview (about 310 words), most name their numbers (counts, grid sizes, march steps, tiers), six cite the papers they follow, but none says what changes on the WebGL 2 fallback, none gives a frame rate, and only the code says how a method is written. Verdict: **Shelf**. The rebuild the shelf row asked for is done in the cloud; the route to adopt is the same test page on a family laptop and phone, then the effect in the arcade's second game kit.

**1 build** · for the TSL finish to compile and draw on both WebGPU and forced WebGL 2 (Tested)

**0.13 / 255** · mean difference per channel between the WebGPU and WebGL 2 frames of the same TSL (Tested)

**0 of 30** · day write-ups that say what their WebGL 2 fallback drops (Tested: read all thirty)

### Inputs the workflow must supply

- The kit's exact three.js pin (0.187.0 today) and `three/webgpu` plus `three/tsl` imports (Tested).
- The method's code, not only its write-up: the day READMEs name methods and numbers; the shading files say how (Tested).
- A plain stand-in for any effect that needs compute, since the fallback path has none (Published need; Assumed cover).

### Harness the Total Harness project needs to build

- A headless Chrome check for kit pages: draw one frame on WebGPU and one on forced WebGL 2, read both back through a render target, and fail on a pixel difference above a set limit (Tested that it works).
- A short method sheet in the game-maker skill: one shared finishing function per scene, main processor versus graphics card split, numbered quality tiers (Assumed).
- Frame rates from family devices, never from the cloud (Assumed).

## 03 Experiment parameters

We installed three.js at today's version, wrote one shared TSL finishing function after the Kelp write-up and its `shade.ts`, drew a test scene with it on both paths in headless Chrome, compared the two frames, and read all thirty day write-ups to see what they give a coding agent.

**Test input:** a plain scene: an 80 m sand plane, six rough rocks, nine upright thin blades, a sun and a sky light, camera at 3 m looking across; 640 × 360 pixels; time frozen at 1.7 s so both paths draw the same caustic pattern (Assumed shape). Reference: the Kelp README and `17-kelp/shade.ts` only; its `water.ts` (where the real caustics live) was not read, so the caustics are Claude's own: the point is pushed up to a surface 12 m above along the sun's direction, four moving sine waves are summed, sharpened to the sixth power, faded with depth and by how much the surface faces the sun. Fog: 1 − e^(−0.055 × distance) toward a water colour darkened with depth (Tested build; Assumed look).

**The test:** (1) `npm install three esbuild puppeteer-core`; (2) esbuild bundle of the page; (3) headless Chrome 158 (already in the workspace) with a software WebGPU device and SwiftShader WebGL 2, once with WebGPU and once with `forceWebGL: true`; (4) each frame drawn into a render target and read back, saved as a still; (5) generated shader text taken from `renderer.debug.getShaderAsync`; (6) the two stills compared pixel by pixel; (7) all thirty day READMEs read and tallied by method keyword.

**Capabilities tested:** TSL as one source for both paths; `forceWebGL`; drawing and reading back with no screen; the size of a page with the WebGPU renderer; how far the write-ups alone get Claude.

**Capabilities not tested:**

- Frame rate and smoothness, because both draws ran on software devices in the cloud; the 1 ms per frame the page logged is command submission, not drawing time.
- Compute-shader effects (GPU particles, simulations), because the fallback has no compute and one finish was enough for one test.
- Today's WebGLRenderer look with no TSL, the brief's third variant, left out to keep the test to about ten minutes.
- How many tries Claude needs with and without a TSL skill file, because only one try was needed and no skill file was installed (running code from a repo nobody vouches for is outside unattended limits).
- The Codevember days themselves, which were read, not run.

**Output:** `still_webgpu_cloud.png`, `still_webgl2_cloud.png`, `compare_webgpu_webgl2_cloud.png`, both generated shaders, `results.json`.

**Settings:** esbuild minified ES module, ES2022 target; Chrome flags for a software WebGPU device and SwiftShader WebGL 2; 640 × 360, pixel ratio 1, no antialiasing.

**Machines and versions:** the night run's cloud workspace, 2 processor cores, no graphics card; Node 22.23.5; three.js 0.187.0; Chrome for Testing 158 (Tested).

**What we measured:**

- **Install:** 4.6 s for three.js, esbuild and puppeteer-core.
- **Build:** 0.13 s; 1.1 MB minified, 314 KB zipped.
- **Draw:** first frame after set-up, per path (software, for scale only).
- **Match:** mean and largest per-channel difference between the two frames; share of pixels off by more than 2/255.
- **Shader:** generated fragment shader length per path.
- **Write-ups:** words, sections, and how many days mention each method family.

**Side checks:** `renderAsync()` prints a deprecation warning (deprecated since r181; `render()` after `await renderer.init()` is the current form), a sign of how fast this API moves (Tested). A plain page screenshot of the WebGPU canvas came back black while the render-target readback was correct, so checks must read pixels back, not screenshot the page (Tested).

**Saved test files:** none kept; they lived only in the night run's workspace (not in this repo).

## 04 Results by test environment

### TSL finish on WebGPU (headless Chrome, software device, cloud)

three.js 0.187.0 · WebGPURenderer · **Verdict: Shelf**

Output: `still_webgpu_cloud.png`

- **Backend reported:** WebGPU (Tested).
- **First frame:** 160 ms after set-up, software device (Tested; not a device figure).
- **Shader:** WGSL, 10,086 characters for the sand's fragment shader (Tested).
- **Errors:** none; one deprecation warning (Tested).
- **Cost:** $0 (Tested).
- **Quality:** sand lit by moving caustic lines, rocks and blades fading into blue-green water toward the horizon; reads as underwater (Tested: looked at the still). Light through the blades does not show from this camera, which looks across rather than up toward the sun (Tested).
- **Verdict:** Shelf.
- **Verdict note:** The finish works on the full path; smoothness waits on a family device.

### Same TSL forced to WebGL 2 (headless Chrome, software, cloud)

three.js 0.187.0 · WebGPURenderer with `forceWebGL` · **Verdict: Shelf**

Output: `still_webgl2_cloud.png`

- **Backend reported:** WebGL2 (Tested).
- **First frame:** 192 ms after set-up, software (Tested; not a device figure).
- **Shader:** GLSL ES 3.0, 9,299 characters for the same fragment shader (Tested).
- **Match with WebGPU:** mean 0.13/255 per channel; 0.27% of pixels off by more than 2/255; largest 38/255 at a few caustic edges (Tested).
- **Errors:** none (Tested).
- **Cost:** $0 (Tested).
- **Quality:** the same picture as the WebGPU path (Tested: looked at both).
- **Verdict:** Shelf.
- **Verdict note:** One TSL source drew the same on both paths for a finish with no compute.

### Day write-ups read as a method source (30 READMEs)

github.com/acher249/codevember-2026, days 01–30 · **Verdict: Shelf**

Output: none

- **Coverage:** 30 of 30 days have a technical overview; about 9,300 words in all, about 310 a day, three or four sub-headings of two bullets each (Tested).
- **Method families named (days, by keyword):** one draw for many copies (instancing) 17; physics or cloth worked out on the main processor 14; TSL by name 13; ray marching, distance fields or traced rays 12; simulation or particles on the graphics card 11; quality tiers or phone settings 10; scanned CC0 assets 10; WebGPU by name 7; an Optimisations or Performance section 7; Rapier 6; papers or named methods cited 6; fog, mist or absorption 6; switching looks without rebuilding a shader 6; work moved to a background thread 4; caustics 3 (Tested; keyword counts can miss a day that uses other words).
- **Numbers given:** 25 of 30 name concrete figures (counts, grid sizes, march steps, resolutions) (Tested).
- **Not given:** what each day's WebGL 2 fallback drops (0 of 30; only the front README says days fall back "where they can"), any frame rate, failure notes, or code (Tested).
- **Use to Claude:** enough to choose a method and its scale; the code is needed to write it. The rebuild above used the Kelp README for the idea and `shade.ts` for the structure of one shared finishing function (Tested).
- **Cost:** $0 (Tested).
- **Verdict:** Shelf.
- **Verdict note:** A good index of methods to read before writing a scene; it does not replace the code or a device test.

### Comparison

`compare_webgpu_webgl2_cloud.png`: the same frame, WebGPU on the left, forced WebGL 2 on the right; no difference visible by eye (Tested).

## 05 Use cases

### Now

- Reading the day write-ups as a method index before Claude writes a new scene, then reading the one code file the chosen method lives in (Tested).
- A headless two-path check for any page on the WebGPU renderer: draw, read back, compare (Tested).

### Later

- One shared TSL finishing function (light, fog, glow) per scene in the arcade's second game kit, with numbered quality tiers per family device (Assumed).
- Kids-ed explainers where light is the lesson (caustics, the bright window overhead under water) with the sun angle as a slider; the check can read the function's inputs in the cloud, and now also draw it there (Tested that drawing works; Assumed for the explainer).

### Cannot

- Judge smoothness in the cloud; the device here is software (Tested).
- Run compute effects on the WebGL 2 path without a stand-in (Published).
- Carry a Codevember day into a single-file kit page as is; it is a Next.js and React build (Published).

## 06 Requirements check

| Requirement | Answer | Path |
|---|---|---|
| game-dev: looks like a real game | **Partly** | One shared TSL finish gave a scene a water look with no textures in one build (Tested); not yet in an arcade game (Assumed). |
| family-arcade: plays on every family device | **Partly** | The same TSL drew the same on WebGPU and forced WebGL 2 (Tested); frame rates on family devices and compute stand-ins untested. |
| arch-renders: photo-like quality | **Not this tool's job** | Real-time finish, not offline stills or clips (Assumed). |

## 07 Risks and cover

- **Fast-moving API.** `renderAsync()` is already deprecated in 0.187. Cover: one exact pin per kit with its reason beside it, and the headless two-path check on every upgrade (Tested warning; Assumed cover).
- **Page screenshots of a WebGPU canvas can come back black.** Cover: read pixels back through a render target, as here (Tested).
- **Smoothness cannot be judged in the cloud.** Cover: frame rates from family devices only (Tested that the device here is software).
- **Copying a whole day pulls in React, Next.js and Rapier.** Cover: copy methods into kit code, not files; credit the repo (MIT) (Assumed).
- **Page size.** The WebGPU renderer alone makes a 314 KB zipped page. Cover: fine for a game; watch it in explainers (Tested size; Assumed judgment).

## 08 If adopted

- **What gets built:** the headless two-path check in the arcade's tests; one TSL finish in the second game kit with a plain stand-in; a short method sheet in the game-maker skill (Assumed).
- **Dollars:** $0 (Tested).
- **Charles's hours:** opening one test page on a laptop and a phone (Assumed).
- **Proof of done:** one kit page with a TSL finish runs on a family laptop and phone on WebGPU and forced WebGL 2, the headless check passes, and frame rates from both devices are logged (Assumed).

## 09 Sources

- Discovery Brief: Real-Time 3D Scenes Claude Writes in Code - three.js WebGPU and TSL (`threejs-webgpu-tsl`), 2026-12-18.
- [Codevember 2026 repo: README, LICENSE, day READMEs 01–30](https://github.com/acher249/codevember-2026), read 2026-12-18.
- [17-kelp/shade.ts](https://github.com/acher249/codevember-2026/blob/main/17-kelp/shade.ts), read 2026-12-18.
- npm registry: `three` 0.187.0 (MIT, published 2026-10-30), read 2026-12-18.
- three.js manual (WebGPURenderer) and TSL wiki, via the brief.
- Lab report `gpu-effects-typegpu-kit` (no WebGPU device found by Dawn in Node), 2026-12-08.
- Not tested, and why: frame rate and smoothness need a real graphics card, which no run place here has; compute effects, the no-TSL variant and a TSL skill file were left out to keep to one small test and to unattended limits.
