# Part: read-revit (slot 1 Brief in)

**Proof:** proven in the lab (Build 53, `pipeline/revit-intake/`); the first real FBX job is still to come.

Part of `skills/arch-render` (slot 1).

## What it's for
Takes a building in from a Revit FBX (one 3D view): real doors, fixtures and openings at true scale, with Revit's material names, skipping the takeoff.

## Use it when
Someone with Revit can export the building as FBX (about 5 minutes, *Inferred*). It feeds `revit-model` (slot 2), or `building-into-site` (slot 3).

## What you need to have
- The FBX (one 3D view exported from Revit), in the job's private folder; never committed (`*.fbx` is ignored).
- `Chooch333/arch-renders` `pipeline/revit-intake/` (README has the run order) and Blender 5.2.

## Time and cost
$0. About 1 s to load in Blender (measured, Build 53).

## How to run it
`python3 intake.py open --fbx model.fbx --out RUN` → `RUN/base.blend`, `RUN/names.json`. Check the printed counts and bounds (metres, lowest point at z = 0). Material mapping is `revit-model`'s step.

## Checks and what goes wrong
- Bounds not in metres or the model not upright: stop and check the export settings.
- Reading Revit's own material records (`fbx_matnames.py`) is lab-proven only; an FBX not from Revit falls back to the material names Blender imported on each slot (`intake-report.json` `name_source`).

## What the first plaza job taught
Not used on that job. *Inferred · untested* on a real job.
