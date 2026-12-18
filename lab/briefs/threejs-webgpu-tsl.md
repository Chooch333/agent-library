---
title: "Real-Time 3D Scenes Claude Writes in Code - three.js WebGPU and TSL"
type: discovery-brief
mode: unattended
discovered: 2026-12-18
tools: [threejs-webgpu-tsl]
brief_url: ""
draft: false
---
# Real-Time 3D Scenes Claude Writes in Code - three.js WebGPU and TSL

Discovery Brief · 2026-12-18 · written unattended (no chat, no questions)

From a shared X post, a video post read from its caption only: this brief never describes what the video shows. The caption calls it a technical breakdown of day 17, "Kelp", of the poster's Codevember 2026 project, open source, with links to the code and the live page. Tags: Published = from the maker's own documentation or another source checked today. Assumed = our judgment. Inferred = Claude's own answer to a question it would normally ask Charles. Nothing here is tested.

The tech judged here is three.js's WebGPU renderer and its shading language TSL. The Codevember repo is read as a worked example of that pair: what a month of browser scenes built on it contains, and which of its methods a coding agent could reuse in the arcade and explainer kits.

**Verdict · Shelf.** Come back when: **test run** — Claude rebuilds one Codevember method (water caustics or plants bent on the graphics card) in TSL on three.js's WebGPU renderer, checked on both the WebGPU and the forced WebGL 2 path; sooner if the arcade's second game kit is queued. Nothing in the tech stops Claude using it: free, MIT, installs from npm, and the build runs with no screen.

## What it is

- **WebGPU** is the newer way a web page talks to the graphics card. Besides drawing, it can run "compute" work: many small calculations at once. (Assumed: plain-words summary)
- **WebGPURenderer** is three.js's next renderer. It uses WebGPU and falls back on its own to WebGL 2 where WebGPU is missing; `forceWebGL` forces the fallback for testing. It starts up asynchronously (`await renderer.init()`, or `setAnimationLoop`). The three.js team says its focus is now this renderer; the older WebGLRenderer is still maintained but gets no large new features. (Published: three.js manual, WebGPURenderer)
- **TSL** (Three.js Shading Language) writes shaders, the small programs the graphics card runs per pixel or per point, as JavaScript functions joined like a node graph. It outputs WGSL for WebGPU or GLSL for WebGL from the same code, and replaces the old way of patching shader text (`onBeforeCompile`). (Published: three.js TSL wiki)
- **The example: Codevember 2026** (github.com/acher249/codevember-2026) is one interactive 3D scene a day through November, each grabbable and flyable in the browser. It is built on three.js with the WebGPU renderer and TSL, React Three Fiber (React components for a three.js scene), Rapier physics through @react-three/rapier, Next.js and TypeScript, and sound synthesised with the Web Audio API, no audio files. Days fall back to WebGL 2 "where they can, with a simpler look". Each day's folder has a README with a "Technical overview". (Published: repo README)

**What the write-ups and code show, method by method** (Published: day READMEs for Kelp and Melt, `17-kelp/shade.ts`, `shared/engine/` file list; the lessons drawn are Assumed):

- *Split work between the main processor and the graphics card.* Kelp stems are point chains on the main processor, pushed by water drag and float lift and held to length from the root so they never stretch; the blades bend on the graphics card. Fish speed is worked out on the main processor and passed to the card as tail-beat phase and strength. Bubble positions are computed on the card from time alone, so nothing is sent each frame.
- *Light effects as code, not baked images.* Caustics (the bright rippling patterns under water) are traced up to the moving surface toward the sun; the sky shows through "Snell's window" bent by each wave's slope; light shafts swing with a sun dial; plankton near the lens blur into bokeh.
- *One finishing function for every material.* `shade.ts` is a single TSL function that gives every underwater material the same caustics, light through thin parts, and water fog toward the eye, with a switch to compute caustics at the corners for small moving parts where the saving does not show. The look of a whole scene lives in about 30 lines.
- *Shapes drawn without meshes.* Melt ray-marches liquid metal per pixel (up to 30 blobs merged with a smooth-minimum blend), traces reflections in the shader, and starts and stops rays at a bounding sphere so empty space costs nothing.
- *Quality tiers set in numbers.* Melt's tiers set march steps 60/42/28, reflection steps 22/14/off and blob count 30/22/14; every day has a settings panel "with quality settings that adapt to your GPU".
- *A shared engine under every day.* `shared/engine/` holds the renderer, post-processing, camera, grabbing, physics, sound and settings, plus files named `quality`, `instancing`, `dispose`, `random`, `failure` and `retry`. Detail is finest near the eye (Kelp's sand mesh, near and far kelp at two detail levels); thousands of pebbles are drawn.
- *Real-world assets.* Scanned rocks, plants and moss are CC0 from Poly Haven and ambientCG.

## Verdict by tool

| Tool | Verdict | Come back when |
|---|---|---|
| three.js WebGPU renderer + TSL | Shelf | Test run: one Codevember method rebuilt by Claude in TSL, checked on both backends; sooner if the arcade's second game kit is queued |

React Three Fiber and Rapier get no row of their own: they ride on the same scenes and are noted below.

## Where it fits

- Harness steps: s06 Make on screen (richer graphics in the web pages Claude already builds); s07 Check on screen (the quality tiers and settings panel give a page numbers to report). (Assumed)
- Blocks: b16 One skill per tool pack: a TSL skill for coding agents already exists outside (see below), and the day write-ups are the kind of method notes such a pack would hold. (Assumed)
- Stack parts: `family-arcade` (the planned second game kit is on three.js's WebGPU renderer with TSL and a WebGL 2 fallback), `kids-ed` (explainers whose light, water or growth is the lesson), `family-players` (the devices pages run on). (Assumed)
- It would replace: nothing that runs today. Today's arcade games and explainer kits are on older three.js releases with WebGLRenderer. In the second game kit, TSL is the path for effects, since `ShaderMaterial`, `onBeforeCompile` and `EffectComposer` do not work on WebGPURenderer. (Published for the ban; Assumed for the fit)
- React Three Fiber does not fit the kits as they are: they are single HTML files on an import map with no React build. (Assumed)

## What we could use it for

- **Now (Inferred):** a reading list. Claude can read the day write-ups and code as worked patterns before writing a new scene, with no install: the main-processor and graphics-card split, a single finishing function per scene, numbered quality tiers.
- **Later (Inferred):** two things, once a kids-ed kit or the arcade's second game kit runs on the WebGPU renderer. (1) Explore explainers where light is the lesson, such as how a water surface bends light and makes caustics, with the sun angle and the water's bending strength as sliders; the explainer check gate from the `sael-explainer-format` row would test those slider numbers against a published value by reading the shading function's inputs, not its pixels, so it can run in the cloud with no WebGPU device (`kids-ed`, s07, b17). (2) Arcade levels finished through one shared shading function laid over the soft bounced light from the `vertex-radiosity-bake` row, with numbered quality tiers per family device (`family-arcade`, `family-players`, s06), once a test shows the baked light looks the same on WebGPU and forced WebGL 2. Left out: Spark splat worlds (whether Spark draws under the WebGPU renderer was not checked) and the TypeGPU Kit's self-measuring quality idea (already on that row).
- **Cannot:** carry a day as is into a kit page (Next.js and React build, not a single file); judge how smooth a day runs from the cloud, where the headless browser has no WebGPU device (the lab's own TypeGPU Kit report found none). (Assumed, from that report)

**Use-case answers, Inferred** (unattended mode asks no one): (1) Who would use it: Claude writes the scene code; the family plays or explores in a browser. (2) Which job: lifting the graphics of browser games and explainers past flat colour, using methods a coding agent can write and check in text. (3) Worth a test now: one small one, a single method rebuilt in TSL, before the second game kit leans on it.

## What we checked

Read today: the saved post and its two linked pages; the repo's front page, `AGENTS.md`, `package.json`, `shared/engine/` file list, commit list and issues; the Kelp and Melt day folders and READMEs; Kelp's `shade.ts`; the Kelp live page (as text); the three.js manual page on WebGPURenderer; the three.js TSL wiki. Two built-in web searches for outside work. Twelve pages fetched, the cap.

Ground facts: three.js is free and MIT licensed (Published: wiki and manual are the maker's own). The repo pins `three` ^0.187.0, `@react-three/fiber` ^9.6.1, `@react-three/rapier` ^2.2.0, `next` ^16.4.5, `react` ^19.2.6, and also lists `@mediapipe/tasks-vision` and `three-mesh-bvh` (Published: package.json). The newest three.js release on npm was not read today. Codevember: by Adam Chernick, MIT; days 1 to 30 committed through 30 Nov 2026, more commits on 14 Dec; the GitHub page read today shows 84 stars, 22 forks and one open issue, while the post's saved copy recorded 198 stars and 45 forks, so one of the two counts is stale. The saved copy lists Claude among the two contributors, and one commit is co-signed by Claude (Published: commit list). New, one person's month of work, and untested by us: said once, here. Its `AGENTS.md` holds only the note Next.js writes for coding agents (read the version's docs inside the installed package before writing code). Claude can build, type-check and lint the repo with no screen; seeing a WebGPU frame needs a real graphics card. Tech Scout seat: seated (full mode, Expert Desk mode B), filled `could_unlock` and the "Later" line above, reading the shelf rows `typegpu-kit`, `vertex-radiosity-bake`, `sael-explainer-format`, `spark` and `character-finish-checks` and the stack briefing of 2026-12-16.

## What else does this job

- **WebGLRenderer with GLSL shaders**, what the kits use today: more examples and tools, no compute, no new large features. (Published: manual)
- **TypeGPU Kit** (shelf row `typegpu-kit`): ready-made WebGPU modules that can draw beside three.js; WebGPU only. (from the shelf)
- **Raw WebGPU and WGSL written by Claude**: most control, most code. (Assumed)
- **Rendering offline in Blender** for stills and clips, not real-time. (Assumed)
- What Claude does today without it: three.js scenes on WebGLRenderer with simple materials, instanced copies and a quality ladder. (Assumed)

## What others are building with it

1. **Adam Chernick, Codevember 2026** — github.com/acher249/codevember-2026, Nov 2026: three.js WebGPU and TSL joined with React Three Fiber, Rapier physics, Next.js, synthesised Web Audio and scanned CC0 assets, written with Claude as a listed contributor. Shown working: yes, a live page per day and a GIF recording per day in the repo (the scenes themselves not viewed here).
2. **dgreenheck, "WebGPU Three.js TSL Skill"** — github.com/dgreenheck/webgpu-claude-skill: a skill file that teaches Claude the WebGPU renderer and TSL. Date and working proof not read (found by search only; reading cap reached).
3. **Shader.se's scroll-driven WebGPU pipeline**, written up on Codrops (tympanus.net/codrops/?p=115509): a site whose scene transitions run on a WebGPU pipeline. Date and whether it is three.js not read (search title only).

## Requirements check

- **game-dev** ("looks like a real game", raised from a bare three.js game): yes in concept for lighting and finish, because TSL gives one finishing function per scene (caustics, fog, light through thin parts) and the WebGPU renderer keeps a WebGL 2 path. Not proven in an arcade game. (Published for the methods; Assumed for the fit)
- **family-arcade** (plays on every family device): partly. The renderer falls back on its own, but effects that need compute must carry a plain stand-in, and some Codevember days only "fall back where they can". (Published for the fallback; Assumed for the cover)
- **arch-renders** (requirement 4, photo-like quality): not this tool's job for stills and clips; an explorable building page could use sun-dial light and real-time shading later. (Assumed)

## Risks and cover

- **Fast-moving API.** TSL and WebGPURenderer change between releases (the kit brief's own ban list had to be re-proved per version). Cover: one exact pin per kit with its reason beside it. (Assumed)
- **Smoothness cannot be judged in the cloud.** Cover: frame rates from the family's own devices, never from a headless run. (Assumed, from the lab's TypeGPU Kit report)
- **Copying a whole day pulls in React, Next.js and Rapier.** Cover: copy methods into kit code, not files; credit the repo (MIT). (Assumed)

## If adopted

What gets built: a short method sheet in the arcade kit's game-maker skill (the processor and card split, one finishing function, numbered quality tiers), and one effect in the second game kit written in TSL with a plain stand-in. Dollars: $0. His hours: none beyond playing a test page. Proof of done: one kit page with a TSL effect runs on a family laptop and a phone on WebGPU and on forced WebGL 2, with its frame rate reported from each. (Assumed)

## Test run, if we do one

- The one test problem: can Claude rebuild Kelp's underwater finish (caustics plus fog toward the eye) as a single TSL function on a plain kit scene?
- Input: a bare scene on three.js's WebGPU renderer at the kit's pin; Kelp's `shade.ts` and README as the only reference.
- Variants worth comparing: TSL on WebGPU; the same TSL forced to WebGL 2; today's WebGLRenderer look with no TSL.
- Questions only a test can settle: does the same TSL code draw on both paths; frame rate on a family laptop and a phone; how many tries Claude needs with and without a TSL skill file.
- Run place: the chat workspace for building and the forced WebGL 2 check; Charles's PC for the WebGPU frame, only with a folder already connected in that chat.

## Sources

- The shared X post's caption and linked pages, saved by the Post Reader
- github.com/acher249/codevember-2026 — read 2026-12-18
- github.com/acher249/codevember-2026/tree/main/17-kelp — read 2026-12-18
- github.com/acher249/codevember-2026/blob/main/17-kelp/shade.ts — read 2026-12-18
- github.com/acher249/codevember-2026/tree/main/03-melt — read 2026-12-18
- github.com/acher249/codevember-2026/tree/main/shared/engine — read 2026-12-18
- github.com/acher249/codevember-2026/blob/main/package.json — read 2026-12-18
- github.com/acher249/codevember-2026/blob/main/AGENTS.md — read 2026-12-18
- github.com/acher249/codevember-2026/commits/main — read 2026-12-18
- github.com/acher249/codevember-2026/issues — read 2026-12-18
- adamwebsite.com/codevember/17-kelp — read 2026-12-18
- threejs.org/manual/pages/webgpurenderer.html — read 2026-12-18
- github.com/mrdoob/three.js/wiki/Three.js-Shading-Language — read 2026-12-18
- Web search results (titles only): github.com/dgreenheck/webgpu-claude-skill; tympanus.net/codrops/?p=115509 — 2026-12-18
