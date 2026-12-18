---
tool: three.js WebGPU renderer + TSL
does: "three.js's newer renderer (WebGPU, with its own WebGL 2 fallback) and its JavaScript shading language TSL; seen in a month of open-source interactive browser scenes (Codevember 2026) on React Three Fiber"
verdict: shelf
verdict_note: "one TSL finish rebuilt and drawn the same on both paths in the cloud; device frame rates untested"
come_back_when: "a family laptop and phone run the TSL test page on WebGPU and on forced WebGL 2 with frame rates logged; sooner if the arcade's second game kit is queued"
blocks: [16]
brief: threejs-webgpu-tsl
report: browser-3d-finish-threejs-webgpu-tsl
reviewed: 2026-12-18
draft: false
gives: [graphics-card shaders written in JavaScript, one shader source for WebGPU and WebGL 2, real-time light effects in a web page]
needs_beside: [a WebGPU browser for the full path, an npm or import-map build, a plain stand-in for compute effects]
waits_on: [a second game kit on three.js WebGPU, typegpu-kit]
stack_parts: [family-arcade, kids-ed, family-players, s06, s07, b16]
reusable_idea: "Finish every material in a scene through one shared shading function (light, fog, glow), so the whole look lives in one short file a coding agent can read and change"
could_unlock: "Afterward you could build kids-ed explainers where light itself is the lesson (bending at a water surface, the bright window overhead, rippling caustics), with the sun angle and the water's bending strength as sliders, and have the sael-explainer-format check gate (b17, s07) prove those numbers against a published value by reading the TSL function's inputs rather than its pixels, so the check runs in the cloud with no WebGPU device; once a kids-ed kit runs on three.js's WebGPU renderer with its forced WebGL 2 path checked. And, with vertex-radiosity-bake, finish family-arcade levels through one shared TSL function over light bounced into each corner point as the page loads, with numbered quality tiers per family-players device (s06), once the second game kit exists and a test shows the baked light reads the same on both paths (Inferred)"
inferred: [verdict, verdict_note, come_back_when, blocks, gives, needs_beside, waits_on, stack_parts, reusable_idea, could_unlock]
---
## Verdict history
- 2026-12-18 · Shelf (one TSL finish rebuilt and drawn the same on both paths in the cloud; device frame rates untested) · Tested: Kelp-style caustics and fog rebuilt as one TSL function, drawn on WebGPU and forced WebGL 2 in headless Chrome (software devices) and compared pixel by pixel; all thirty day write-ups read as a method source (browser-3d-finish-threejs-webgpu-tsl report)
- 2026-12-18 · Shelf · Discovery, unattended (threejs-webgpu-tsl)
