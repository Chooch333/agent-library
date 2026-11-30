---
tool: FBX2glTF
does: "Command-line converter from FBX to glTF/GLB (Godot's unmaintained copy)"
verdict: shelf
verdict_note: "maybe; adds a step to Revit intake and nothing the FBX lacks today"
come_back_when: "Maybe, when Blender's FBX import breaks on a future Revit export"
blocks: []
brief: ""
report: revit-model-intake
reviewed: 2026-10-27
draft: false
gives: [glTF and GLB files from FBX]
needs_beside: [a Revit FBX export]
waits_on: [revit-fbx-intake]
stack_parts: [s06, b16]
reusable_idea: "A no-Blender converter kept in reserve as a second route for model intake"
could_unlock: ""
inferred: [gives, needs_beside, waits_on, stack_parts, reusable_idea]
---
## Verdict history
- 2026-11-30 · Shelf (was Never) · re-read under the 2026-11-29 Never rule, Inferred: "duplicates what we have" is not a hard fact about the tool
- 2026-10-27 · Never · First review (revit-model-intake), retired before running
