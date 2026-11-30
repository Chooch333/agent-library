---
tool: Revit FBX phasing
does: "Reads every element's construction phase from a Revit FBX exported with the Show All phase filter (Phase Created, Phase - Demo, Phase - Exist) and animates phases from Charles's named Revit camera views, holding or moving between two views"
verdict: adopt-now
verdict_note: "Show All export; render from the view Charles names"
come_back_when: ""
blocks: []
brief: ""
report: phasing-animation-revit-fbx
reviewed: 2026-10-27
draft: false
gives: [phase-by-phase construction animations]
needs_beside: [a Show All Revit FBX export, named camera views]
waits_on: []
stack_parts: [s06, b16]
reusable_idea: "Read construction phases from the export itself and animate them"
could_unlock: ""
inferred: [gives, needs_beside, waits_on, stack_parts, reusable_idea]
---
## Verdict history
- 2026-10-27 · Adopt now (Show All export; named camera views) · First review (phasing-animation-revit-fbx)
