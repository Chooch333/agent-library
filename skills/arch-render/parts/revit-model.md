# Part: revit-model (slot 2 Base)

**Proof:** proven in the lab (Build 53); the first real FBX job is still to come.

Part of `skills/arch-render` (slot 2).

## What it's for
Uses a Revit FBX as the base model as-is, with Revit material names mapped to the material library.

## Use it when
A Revit FBX came in (`read-revit`) and the building is used as drawn.

## What you need to have
- `RUN/base.blend` and `RUN/names.json` from `read-revit`.
- The material library export (`materials.json`, including `revit_patterns` and `revit_rank`); `Chooch333/arch-renders` `pipeline/revit-intake/`; the assets clone only when a texture material is used.

## Time and cost
$0. Setup in seconds to a minute; previews ~1 min each.

## How to run it
1. `python3 intake.py setup --run RUN --materials materials.json [--overrides RUN/overrides.json] [--assets ASSETS_DIR]` → `RUN/model.blend`, `RUN/takeoff.json`, `RUN/intake-report.json`.
2. Previews and id passes with `pipeline/revit-intake/render_revit.py` (same arguments as `render.py`, `--blend` in place of `--glb`), cameras `revit` and `cutaway`.
3. Feedback rounds: map a Revit name to another library slug in `overrides.json`, add a flat library row when none fits (logged as an assumption), hide a category, or nudge the camera; re-run setup and previews as the next version.

## Checks and what goes wrong
- Every Revit name left unmatched is listed as assumed; unnamed slots too.
- An FBX not from Revit falls back to the material names Blender imported (`name_source: imported-slots`).

## What the first plaza job taught
Not used on that job. *Inferred · untested* on a real job.
