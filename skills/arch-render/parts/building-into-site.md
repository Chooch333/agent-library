# Part: building-into-site (slot 3 Options)

**Proof:** untested. *Inferred · untested* throughout.

Part of `skills/arch-render` (slot 3).

## What it's for
Places a new building (from drawings or a Revit FBX) into a surveyed, photo-matched site, so a proposed building is seen on its real street with the site's light and cameras.

## Use it when
The base is a photo-matched site (`photo-matched-site`) and the option is a building. The building comes from `model-from-drawings` or `revit-model`.

## What you need to have
- The locked site base and its Camera Views.
- The building model, and a CAD file (or the plan set) that shows the building on the site's survey, with fixed points both share.
- `Chooch333/arch-renders` `pipeline/existing-site/cad_frame.py` for the fit.

## Time and cost
$0. Not measured.

## How to run it
1. Fit the building's CAD to the site's survey frame on fixed points both share (rigid fit; record rms).
2. Place the building model by that fit, in its own option folder (`option-folders`).
3. Cross-check: run a known older drawing through the same steps and confirm it lands where it should (as the first plaza job did for its option CAD).
4. Render from the site's Camera Views so light and image scale match the base.

## Checks and what goes wrong
- Fit rms over ~0.1 ft (≈30 mm; *assumed*, set from the first plaza job's fit of 0.075 ft on four piers): re-pick points.
- Library materials on the building beside photo skins on the site may read as two worlds; flag it for Charles rather than repainting.
- Grades where the building meets the site: survey wins; anything assumed is marked.

## What the first plaza job taught
Not yet run. *Inferred · untested*: the job's option DWGs were fitted onto the photo-matched model on four fixed points and checked by running an earlier option's CAD through the same steps; this part assumes the same fit works for a whole building.
