---
title: "Bounced Light Baked at Load for Browser Scenes - Vertex Radiosity with three-mesh-bvh"
type: discovery-brief
mode: unattended
discovered: 2026-12-01
tools: [vertex-radiosity-bake]
brief_url: ""
draft: false
---
# Bounced Light Baked at Load for Browser Scenes - Vertex Radiosity with three-mesh-bvh

Discovery Brief · 2026-12-01 · written unattended (no chat, no questions)

From a shared X post by mrdoob, the creator of three.js: day 18 of his Codevember 2026 series. A video post read from its caption only: this brief never describes what the video shows. The caption names the technique ("vertex-based radiosity baked at load time, ray traced with three-mesh-bvh"), "hashblur floor reflections", a 980 KB total size, and tags the work #claude. The post shows off a technique, not a product, so the shelf row is for the technique, with three-mesh-bvh as the tool that does the hard part. Tags: Published = from the maker's own documentation or another source checked today. Assumed = our judgment. Inferred = Claude's own answer to a question it would normally ask Charles. Nothing here is tested.

**Verdict · Shelf.** Come back when: **test run**, baking bounced light into one still arcade level or Explore room (sooner to copy once mrdoob publishes the day-18 source). Nothing in the tech itself stops Claude using it: three-mesh-bvh is free, MIT-licensed and runs in the page.

## What it is

- **Radiosity** is light that bounces: sun hits the floor, the floor lights the walls and ceiling softly. It is much of what makes an indoor scene read as real rather than flat. (Assumed: plain-words summary)
- **Vertex-based, baked at load:** when the page opens, it works out that bounced light once and stores it as a colour on each corner point (vertex) of the 3D model. After that, drawing it costs nothing each frame, and nothing extra is downloaded: the demo is 980 KB in total. (Published: caption; Assumed: how the parts fit)
- **three-mesh-bvh** (by Garrett Johnson) sorts a model's triangles into a search tree, a BVH (bounding volume hierarchy), so a page can test huge numbers of light rays against the model quickly. Its examples include path tracing on the graphics card, including WebGPU compute versions. MIT licence, 3.5k stars. (Published: repo)
- **Hashblur floor reflections:** blurred mirror-like reflections on the floor. How they are made is not documented in what was read. (Published that they exist; method not checked)
- **The demo page** is an interactive WebGPU scene, a procedural Gothic cathedral you can walk through. It needs a graphics card that allows 256 MB buffers. (Published: page and the Post Reader's saved read)

## Verdict by tool

| Tool | Verdict | Come back when |
|---|---|---|
| Vertex radiosity bake (three-mesh-bvh) | Shelf | Test run: bake bounced light into one still arcade level or Explore room; sooner to copy once the day-18 source is published |

## Where it fits

- Harness steps: s06 Make on screen (better light in web scenes Claude already builds). (Assumed)
- Stack parts: `family-arcade` and `kids-ed` (still parts of a scene: rooms, buildings, terrain). (Assumed)
- Speed runs: game-dev step 6, lighting and finishing; arch-renders, the explorable building page. (Assumed)
- It would replace: nothing running. Today's scenes have no bounced light. (Assumed)

## What we could use it for

- **Now (Inferred):** nothing running.
- **Later (Inferred, Tech Scout):** still arcade levels and Explore rooms with soft bounced light that costs nothing per frame and adds no download, a step toward the game-dev speed run's real-game look on phones; and, with Pascal Editor and the Revit FBX intake, an explorable building page whose rooms get bounced light baked as the page opens, the demo itself being a building interior. The test should also settle whether the bake helper runs on the arcade's older WebGL renderer, since vertex colours draw there. Left out: baking light that moves (day and night), which is Speedball GI's job, not this one's.
- **Cannot:** light moving or bending things (characters, animated parts): the BVH is not dynamic, and skinned or morphing models cannot use it (Published: three-mesh-bvh notes). Light that changes after load needs a new bake (Assumed). Devices whose graphics card refuses large buffers will not run the demo's version (Published for the demo).

**Use-case answers, Inferred** (unattended mode asks no one): (1) Who would use it: Claude writes the bake into a page. (2) Which job: soft bounced light on the still parts of a game level or explainer, at no per-frame cost and no extra download. (3) Worth a test now: yes, a small one on one still level.

## What we checked

Read today: the saved post and its linked demo page, mrdoob's Codevember index and repo, the three-mesh-bvh repo, one three.js forum thread on baking light into vertex colours, the react-three-lightmap repo and the Speedball GI readme. One built-in web search for outside work. Ground facts: mrdoob's repo describes the series as "daily creative agentic coding experiments" (MIT, 33 stars); its README lists source for days 1 to 7 only, so day 18's code is not published yet. three-mesh-bvh is mature and widely used (3.5k stars). Claude can run the bake with no screen in principle; whether the cloud workspace's headless browser has WebGPU is not known (see Test run). Tech Scout was seated on this brief the same day and filled "Later" and `could_unlock`.

## What else does this job

- **Lightmaps baked in Blender** and loaded as textures: the classic route; costs download size. (Assumed)
- **react-three-lightmap:** an in-browser lightmap and ambient-occlusion baker for three.js (MIT, 156 stars; its own list says denoising and speed still need work). (Published)
- **Speedball GI:** live bounced light every frame for three.js WebGPU, using probes traced with three-mesh-bvh; suits light that moves, such as day and night. (Published)
- What Claude does today without it: tone mapping, soft shadows and a sky light map, no bounced light. (Assumed)

## What others are building with it

1. **Speedball GI** (author's demo site under the handle cl0nazepamm): bounced light for three.js WebGPU, traced against three-mesh-bvh, with glass caustics and spectral path tracing in the same package (MIT). Date not shown (version 0.6.7). Shown working: two live demos linked (a classic test palace and glass dispersion); not opened. https://cdn.jsdelivr.net/npm/speedball-gi@0.6.7/README.md (Published)

Only one finding; the forum thread found (March 2026) was a question, not a build.

## Requirements check

- **game-dev** ("looks like a real game"): yes in concept, because bounced light is a large part of what reads as real, and baking it keeps phones fast. Not proven. (Assumed)
- **family-arcade** (every family device): unknown; the demo's 256 MB buffer need may rule out some phones. Only a test settles it. (Published for the need; Assumed for phones)
- **arch-renders:** graphics quality: yes in concept for an explorable building page, the demo itself being a building interior. Conventions, storyboard and the motion menu: not this tool's job. (Assumed)

## Risks and cover

- **Load time:** the bake runs on the viewer's device as the page opens; a big model on a phone may be slow. Cover: a smaller bake on phones, or ship a pre-baked copy. (Assumed)
- **Detail follows the mesh:** light stored per corner point needs dense models to look smooth. Cover: compare with a lightmap in the test. (Assumed)
- **No source yet** for this exact demo. Cover: the method is standard and three-mesh-bvh's own path-tracing examples show the ray part. (Published for the examples)

## If adopted

What gets built: a bake helper in the second game kit that lights still scenery at load. Dollars: $0. His hours: none beyond playing a test level. Proof of done: one still arcade level with bounced light, loading in a few seconds on a phone, picked over the unbaked version by the family. (Assumed)

## Test run, if we do one

- The one test problem: one still arcade level or Explore room with bounced light.
- Input: that scene's models.
- Variants worth comparing: no bake (today); vertex bake with three-mesh-bvh at load; a Blender-baked lightmap texture.
- Questions only a test can settle: bake time on a laptop and a phone; whether the family sees the difference; download size of each; whether it runs on the older WebGL renderer or needs WebGPU.
- Run place: the chat workspace for building and screenshots; phone timing on a real device.

## Sources

- The shared X post's caption, saved by the Post Reader
- mrdoob.github.io/codevember-2026/18 — read 2026-12-01
- mrdoob.github.io/codevember-2026 — read 2026-12-01
- github.com/mrdoob/codevember-2026 — read 2026-12-01
- github.com/gkjohnson/three-mesh-bvh — read 2026-12-01
- discourse.threejs.org/t/vertex-colors-with-lighting-info/90690 — read 2026-12-01
- github.com/pmndrs/react-three-lightmap — read 2026-12-01
- cdn.jsdelivr.net/npm/speedball-gi@0.6.7/README.md — read 2026-12-01
