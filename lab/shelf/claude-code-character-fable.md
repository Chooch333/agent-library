---
tool: Claude code character, fast mode (Fable 5.1 + parts library)
does: "Drawing in -> Fable builds the character from the standing parts library -> editable character.js plus a validated .glb in about 7 min, $0; without the library Fable's result is much rougher and a time budget does not help; with the heat-map loop (run F) ~26 min at 88.3%"
verdict: shelf
verdict_note: "not used: the Character maker is Opus only"
come_back_when: "Charles asks for a faster or cheaper character mode than Opus's ~30 minutes"
blocks: [7, 16, 17]
brief: ""
report: likeness-heat-map
reviewed: 2026-10-25
draft: false
gives: [editable character.js, validated .glb]
needs_beside: [the standing parts library]
waits_on: [claude-code-character-opus]
stack_parts: [family-arcade, b07, b16]
reusable_idea: "A cheaper model builds well when a stronger one has written its parts library first"
could_unlock: ""
inferred: [gives, needs_beside, waits_on, stack_parts, reusable_idea]
---
## Verdict history
- 2026-10-25 · Shelf (was Adopt now) · likeness-heat-map; Charles: "This is only an opus run. Nothing for fable." Run F (Fable with the heat map) scored 88.3% in ~26 min but with flat slab wrapper ends and fists off the hips
- 2026-10-24 · Adopt now (as the fast tier; reads the library, never rebuilds it) · First review (drawing-to-game-character-claude); Charles: "the right speed"; the library, not time, closed the gap
