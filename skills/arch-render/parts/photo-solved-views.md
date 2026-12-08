# Part: photo-solved-views (slots 2 Base and 4 Lock cameras)

**Proof:** proven — first plaza job (cameras solved for the site photos and Charles's cleaned images; median residuals a few pixels).

Part of `skills/arch-render` (slot 4; also used in slot 2 by `photo-matched-site`).

## What it's for
Solves a site photo's camera (lens and position) so the model can be built from the photo (slot 2) or rendered exactly from where the photo was taken (slot 4).

## Use it when
A view must match a site photo, or a photo is used to build skins or heights.

## What you need to have
- The photo, with its own lens data (EXIF), and the model or survey in the job's local frame.
- Known points: building corners, and near-field edges (stair nosings and feet, planter bases and caps, pier corners).
- Python with OpenCV; `pipeline/existing-site/render_view.py` to render from the result.

## Time and cost
$0. Minutes per photo once points are picked (*Inferred*).

## How to run it
1. Lens from the photo's own data (e.g. a phone's 26 mm equivalent).
2. Pick 4–6 known far points (building corners) **and** near-field edges; solve position (least squares; free focal when needed). Feature matches (SIFT) lifted onto the model's faces help for cleaned images.
3. Write the result as a Camera View file with its solved matrices (`R`, `t`, `F`, `w`, `h`, `cx`, `cy`, `asp`) and the residuals.
4. Render the model from it (`render_view.py`) and lay it over the photo.
5. Draft view numbering and locking as in `standard-views`.

## Checks and what goes wrong
- **Check on a photo not used to build:** it should still line up from its solved camera.
- A camera solved on far walls only misses the near stair and planters: include near-field edges.
- A camera solved on one part of a site is trusted only there.
- A fit forced by stretching an image's aspect hides that the image was redrawn: keep the image's own aspect; a stretch needed is a flag.
- render_view prints FLAG on any stretch; write it in HANDOFF.md.

## What the first plaza job taught
A photo never used to build the model still lined up from its solved camera. One image needed a sideways stretch to fit (it had been redrawn by AI cleanup) and one camera chained from another drifted far off where it was never checked; both are recorded in that job's front door.
