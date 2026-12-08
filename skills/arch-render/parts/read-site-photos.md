# Part: read-site-photos (slot 1 Brief in)

**Proof:** proven — first plaza job (survey DXF and PDF plus phone photos of the site).

Part of `skills/arch-render` (slot 1).

## What it's for
Takes in an existing site: the survey (the shape) and the site photos (the look and the camera references). Feeds `photo-matched-site` (slot 2) and `photo-solved-views` (slots 2 and 4).

## Use it when
The job is an existing site: design options on it, or a new building placed on it.

## What you need to have
- The survey (DXF and/or PDF): building lines, stairs, walls, planters, spot elevations.
- Site photos with their own data (EXIF lens), from several sides; close-ups of details (stair ends, piers, balusters) help.
- Charles's edited or cleaned photos, if any, kept apart from the originals and named as his.

## Time and cost
$0. Reading the survey takes minutes; sorting the photos (which face each one sees) is part of the first round.

## How to run it
1. Read the survey with ezdxf (DXF) and align the PDF to it at its scale. The survey is the backbone: building lines, stairs, planters, walls, spot elevations.
2. Set a local frame (an origin offset from the survey's coordinates, in feet) and write it in `HANDOFF.md`.
3. List the photos: which faces each sees, its lens from EXIF, and whether it is an original or Charles's edit.
4. Note what no photo sees (it will be rebuilt and marked rebuilt in slot 2).

## Checks and what goes wrong
- A photo of uncertain origin used as an original: keep originals and Charles's edits apart by name.
- Geometry read off a cleaned (AI-edited) photo: never. Cleanup redraws geometry.
- Site photos cleaned by Charles by hand stay his step, outside this workflow.

## What the first plaza job taught
The survey DXF was the backbone (building lines, stairs, planters, walls, spot elevations); every later step leaned on it. Photos of the far side of buildings and close-ups of details were the gaps Charles was asked to fill.
