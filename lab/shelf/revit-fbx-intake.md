---
tool: Revit FBX intake
does: "Revit's own FBX export into Blender, plus a script that rebuilds materials from the Revit material names; intake for arch renders when a Revit model exists"
verdict: adopt-now
verdict_note: "with the material script; the FBX alone brings no materials"
come_back_when: ""
blocks: []
brief: ""
report: revit-model-intake
reviewed: 2026-10-27
draft: false
gives: [Blender scenes with materials from a Revit model]
needs_beside: [a Revit model, the material script]
waits_on: []
stack_parts: [s06, b16]
reusable_idea: "Rebuild materials from their names when an export drops them"
could_unlock: ""
inferred: [gives, needs_beside, waits_on, stack_parts, reusable_idea]
---
## Verdict history
- 2026-10-27 · Adopt now (with the material script) · First review (revit-model-intake)
