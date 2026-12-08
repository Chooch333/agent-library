---
tool: Neural precomputed radiance transfer
does: "Technique: render one object many times offline in Blender Cycles, train small networks overnight, then run them live in WebGPU so a page shows that object lit like a film render while it is turned and relit"
verdict: shelf
verdict_note: "needs the PC's graphics card for overnight render and training"
come_back_when: "The PC can take an overnight render-and-train job with no one at it (b01) and a test shows its 4 GB graphics card can train the networks, and a page needs one object lit like a film; then a test run"
blocks: [1, 11]
brief: neural-prt
report: film-lit-object-neural-prt
reviewed: 2026-12-08
draft: false
gives: [film-quality light on one object in a page, live relighting at the cost of one lamp]
needs_beside: [Blender Cycles, a graphics card that can train the networks, WebGPU]
waits_on: [blender-cycles-pc, b01, a 4 GB graphics card training test]
stack_parts: [kids-ed, family-arcade, s06, b01, b11]
reusable_idea: "Spend graphics-card time once offline to teach a small network how an object takes light, then ship the small network instead of the renderer"
could_unlock: "Afterward you could put a film-lit hero object in a page that the viewer turns and relights live: a building detail from a revit-fbx-intake model rendered by blender-cycles-pc for an arch-renders page, or a family-arcade character from claude-blender-assets shown as a trophy on its cabinet (s06), once the PC can take an overnight render-and-train job with no one at it (b01) and one test shows its 4 GB graphics card can train the networks (Inferred)"
inferred: [verdict, verdict_note, come_back_when, blocks, gives, needs_beside, waits_on, stack_parts, reusable_idea, could_unlock]
---
## Verdict history
- 2026-12-08 · Shelf (needs a graphics card and WebGPU; no CPU demo or package) · Desk review, no hands-on test (film-lit-object-neural-prt report)
- 2026-12-01 · Shelf · Discovery, unattended (neural-prt)
