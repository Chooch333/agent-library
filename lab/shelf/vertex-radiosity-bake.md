---
tool: Vertex radiosity bake (three-mesh-bvh)
does: "Technique: as a page opens, cast light rays with three-mesh-bvh to work out bounced light and store it in each vertex's colour, so a still scene gets soft indirect light at no per-frame cost and no extra download"
verdict: shelf
verdict_note: "day-18 source not published yet"
come_back_when: "Test run: bake bounced light into one still arcade level or Explore room; sooner to copy once mrdoob publishes the day-18 source"
blocks: []
brief: vertex-radiosity-bake
report: ""
reviewed: 2026-12-01
draft: false
gives: [bounced light on still scenery, small downloads]
needs_beside: [three-mesh-bvh, three.js, still (non-animated) models]
waits_on: [a test run]
stack_parts: [family-arcade, kids-ed, s06]
reusable_idea: "Compute expensive light once as the page loads instead of shipping it, so quality costs load time rather than download size or frame rate"
could_unlock: "Afterward you could light the still parts of family-arcade levels and kids-ed rooms with soft bounced light that costs nothing per frame and adds no download (s06), and, with pascal-editor and revit-fbx-intake, open an explorable building page whose rooms carry bounced light baked as it loads, once a test run measures bake time on a phone and the building page's models are dense enough to hold light per corner point (Inferred)"
inferred: [verdict, verdict_note, come_back_when, blocks, gives, needs_beside, waits_on, stack_parts, reusable_idea, could_unlock]
---
## Verdict history
- 2026-12-01 · Shelf · Discovery, unattended (vertex-radiosity-bake)
