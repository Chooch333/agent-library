---
tool: TypeGPU Kit
does: "Free set of graphics-card building blocks (lighting, glow, particles, smoke, crowds, sharp text) for WebGPU web pages and phone apps; can draw beside three.js"
verdict: shelf
verdict_note: "WebGPU only, no WebGL fallback"
come_back_when: "The arcade's second game kit on the newest Three.js with WebGPU is being built; then a test run of one Kit effect beside three.js"
blocks: [16]
brief: typegpu-kit
report: gpu-effects-typegpu-kit
reviewed: 2026-12-08
draft: false
gives: [graphics-card effects in a web page, GPU crowds and simulations, sharp 3D text labels]
needs_beside: [a WebGPU browser, an npm and Vite build, three.js's WebGPU renderer or its own frame loop]
waits_on: [a second game kit on three.js WebGPU]
stack_parts: [family-arcade, kids-ed, family-players, s06, s07, b16]
reusable_idea: "Ship a coding-agent skill and Markdown docs inside the package, matched to the installed version, so Claude writes against the right rules"
could_unlock: "Afterward you could have family-arcade games measure their own graphics-card cost on each family device (family-players, s07) and switch glow, particles and crowd size up or down to stay smooth, joining the Kit's GPU timers with three.js's WebGPU renderer in the planned second game kit; and, with sael-explainer-format, build kids-ed explainers around a live GPU simulation (smoke, a flock, flowing liquid) that the robot check (b17) still passes, once a kids-ed kit on WebGPU carries a plain fallback for devices without it (Inferred)"
inferred: [verdict, verdict_note, come_back_when, blocks, gives, needs_beside, waits_on, stack_parts, reusable_idea, could_unlock]
---
## Verdict history
- 2026-12-08 · Shelf (WebGPU only, no WebGL fallback) · Tested: install, a particles frame on the no-GPU recording device, a 354 KB zipped page beside three.js WebGPU; no WebGPU device in the cloud (gpu-effects-typegpu-kit report)
- 2026-12-01 · Shelf · Discovery, unattended (typegpu-kit)
