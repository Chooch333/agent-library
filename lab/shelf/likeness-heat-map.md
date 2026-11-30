---
tool: Likeness heat map (2D-3D Maker tool)
does: "Scores a character's .glb against its drawing on a 32x32 grid (shape, dark details, colour) and names the worst areas and the parts in them, so Opus fixes only what is off, by measuring the drawing; ~15 s per check, $0"
verdict: adopt-now
verdict_note: "as the measure inside the game-maker Character maker (run E workflow, Opus only)"
come_back_when: ""
blocks: [7, 16, 17]
brief: ""
report: likeness-heat-map
reviewed: 2026-10-25
draft: false
gives: [a likeness score, the worst areas named]
needs_beside: [a drawing, a character .glb]
waits_on: []
stack_parts: [family-arcade, s07, b07, b17]
reusable_idea: "Measure a result against its source on a grid so fixes go only where it is off"
could_unlock: ""
inferred: [gives, needs_beside, waits_on, stack_parts, reusable_idea]
---
## Verdict history
- 2026-10-25 · Adopt now (as the measure inside the Character maker) · First review (likeness-heat-map); Charles: "Run E is the standard"; Opus built Super Sweets in ~27 min at 84.5% against 79 min at 58% without it
