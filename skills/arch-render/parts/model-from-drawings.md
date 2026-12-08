# Part: model-from-drawings (slot 2 Base)

**Proof:** proven — Build 35 run of 2026-10-11 (two-storey commercial building, Pascal GLB route); the screen route (`skills/arch-renders-run`) runs it end to end.

Part of `skills/arch-render` (slot 2).

## What it's for
Builds a new building's model from its plan set: the takeoff becomes a Pascal scene, Pascal exports a GLB on Charles's PC, and library materials go on by signature.

## Use it when
The base is a new building from a plan set (`read-plan-set`). Combine with `photo-matched-site` for photo skins, or with `building-into-site` to place it on a real site.

## What you need to have
- A checked `takeoff.json` (`read-plan-set`).
- The material library (cbrain `materials`) and `Chooch333/arch-renders` `pipeline/pascal/` (README has the run order).
- Charles's PC on, with Pascal (skill `pascal-editor`) and the Claude app's browser pane showing.

## Time and cost
$0. Scene and validate in seconds; the PC export is the one hands-on moment per version; check renders 50–60 s each (measured 2026-10-11).

## How to run it
1. `node generate.mjs takeoff.json materials.json scene.v1.json --seed <slug>`; stop on any `unsourced` value.
2. `node validate.mjs scene.v1.json` must exit 0 (`@pascal-app/core@1.0.3`).
3. Export on Charles's PC per `pipeline/pascal/export.md` and skill `pascal-editor`. Never a cloud export (it is broken). The browser pane must be showing (a hidden-pane export lost most walls).
4. Blender 5.2.2 imports the GLB with every wall, window and door as a named part (`wall_<id>`, `window_<id>`, `door_<id>`).
5. Preview and id-pass renders (`pipeline/pascal/render.py --mode preview` and `--mode idpass`); materials map by signature (`sign_glb.mjs`, calibrated per Pascal version into `materials.pascal_signature`), never by name.
6. Feedback rounds (pins on parts) until Charles locks the base.

## Checks and what goes wrong
- A material that doesn't map by signature: stop and run calibration.
- Shape and materials pass together at one model stop.
- The four fix rules and every invented site item listed as assumed (`parts/cycles-stills.md`).

## What the first plaza job taught
Not used on that job. *Inferred · untested* on an existing-site job.
