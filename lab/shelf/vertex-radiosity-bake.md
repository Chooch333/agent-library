---
tool: Vertex radiosity bake (three-mesh-bvh)
does: "Technique: as a page opens, cast light rays with three-mesh-bvh to work out bounced light and store it in each vertex's colour, so a still scene gets soft indirect light at no per-frame cost and no extra download"
verdict: shelf
verdict_note: "Works in Waddle Out on the arcade's WebGL graphics (+47 KB); the realistic setting is too faint to notice in its bright look, the strong one shows, and phones wait about 20 s for the light (estimated)"
come_back_when: "Charles picks the strong look over today's on the compare page and a real phone speed test shows no drop he'd notice; or a darker indoor game or Explore room where sky light carries more of the picture"
blocks: []
brief: vertex-radiosity-bake
report: waddle-out-bounced-light
reviewed: 2026-12-03
draft: false
gives: [bounced light on still scenery, small downloads]
needs_beside: [three-mesh-bvh, three.js, still (non-animated) models]
waits_on: [Charles's look at the strong setting, a real phone timing]
stack_parts: [family-arcade, kids-ed, s06]
reusable_idea: "Compute expensive light once as the page loads instead of shipping it, so quality costs load time rather than download size or frame rate"
could_unlock: "Afterward you could light the still parts of family-arcade levels and kids-ed rooms with soft bounced light that costs nothing per frame and adds no download (s06), and, with pascal-editor and revit-fbx-intake, open an explorable building page whose rooms carry bounced light baked as it loads, once a test run measures bake time on a phone and the building page's models are dense enough to hold light per corner point (Inferred)"
inferred: [verdict, verdict_note, come_back_when, blocks, gives, needs_beside, waits_on, stack_parts, reusable_idea, could_unlock]
---
## Verdict history
- 2026-12-03 · Shelf · Tested on Waddle Out Room 1: works, faint at the realistic setting, visible at strong (waddle-out-bounced-light report)
- 2026-12-01 · Shelf · Discovery, unattended (vertex-radiosity-bake)
