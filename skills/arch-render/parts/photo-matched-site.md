# Part: photo-matched-site (slot 2 Base)

**Proof:** proven — first plaza job (existing site locked four times as frozen versions).

Part of `skills/arch-render` (slot 2). Uses `photo-solved-views` for its cameras.

## What it's for
Builds an existing site as a 3D model whose shape comes from the survey and whose look comes from the site's own photos, so renders read as that place (the field's "verified view").

## Use it when
The base is an existing site and a survey plus site photos came in (`read-site-photos`). Also for photo skins on a model from drawings, combined with `model-from-drawings`.

## What you need to have
- The survey in the job's local frame; the photos sorted by face; solved cameras for the photos used to build (`photo-solved-views`).
- Blender 5.2 (cloud workspace), Python with ezdxf, OpenCV.

## Time and cost
$0. The first plaza job took several chats over about a week to its first lock, then shorter rounds per version (*Inferred* from its front door's dates).

## How to run it
1. **Shape from the survey.** Footprints, stairs, walls, planters and grades from the survey lines and spot elevations. Heights the survey lacks are back-projected from photos onto known wall planes (good to about ±1 ft) and marked as such.
2. **Model detail as geometry,** never painted: stairs as real blocks, recessed panels, balusters, piers, window reveals, trim. Painted panels drew crooked lines.
3. **Photo skins:** each facade photo straightened to true scale (the plaza used 30 px/ft); foreground (trees, rails) masked out before wrapping; each texel taken from the first photo in that face's list that sees it unblocked.
4. **What no photo sees clean** is rebuilt from a clean sample of the same building (a seamless tile cut from it, phase-aligned and colour-matched) and marked rebuilt. Mirror a symmetric building only after its survey lines are shown to overlap; watch for mirrored lettering.
5. **Plants are photo cut-outs** on upright cards at their plan spot, square to their source camera, one set per view where needed.
6. **Background planes** ring the site so a look-through view never shows modelled nothing: photo-painted planes, and an assembled tree line where no photo sees; their distances are labelled assumed.
7. **Charles-picked cleaned images** are used only as whole-face skins on faces he picks; never painted over the model in general, never measured from.
8. **Feedback rounds** inside this slot until Charles locks the base: freeze it as branch `<slug>/base-vN` plus a copy in `base/`. Draft camera views may start here (`photo-solved-views`).

## Checks and what goes wrong
- A photo not used to build should still line up from its solved camera.
- A new skin blended into an old one leaves seams at the face edges: a skin replaces a face whole.
- A skin repainted after geometry changed under it: flag the mismatch, don't repaint.
- Survey and photo disagree: the survey wins unless Charles says otherwise.
- Every height and position marked verified (survey, photo, which) or assumed in `HANDOFF.md`.

## What the first plaza job taught
Painting Charles's four AI-cleaned images onto the model was judged "NOT good enough": the paint fought the geometry, streaked the paving and left a stair a step off. Rendering the model from each image's own solved camera, with the model's own materials, replaced it; a cleaned image became a skin only on the faces he picked. Background planes fixed empty look-throughs. Handrails and trees were removed from skins by that job's own rules, which stay in its front door.
