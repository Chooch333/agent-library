# Part: standard-views (slot 4 Lock cameras)

**Proof:** proven — render lab of 2026-10-10 and Build 35 (the conventions' camera set as data).

Part of `skills/arch-render` (slot 4).

## What it's for
Gives every job of a kind the same three views, so options shown from a shared view also share light and image scale.

## Use it when
No reference photo needs matching: a new building, or extra views of a site beyond the photo-matched ones.

## What you need to have
- cbrain `workflows.conventions` for `arch-renders`: the camera set (`aerial-34`, `street`, `entry`), sun and look.
- The locked base.

## Time and cost
$0. Seconds to place; a check render 45–80 s.

## How to run it
1. Place `aerial-34` (three-quarter aerial from the front-left), `street` (eye level 1.6 m, front-left) and `entry` (eye level 1.6 m at the main entry) from the conventions data.
2. **Level camera, lens shift for framing** (rotation x = 90°, `shift_y = (target_z − cam_z)/dist × focal/36`): verticals stay vertical. Focal 26–32 mm on a 36 mm sensor. Street: ~20 m out at ~30° off the facade, not square-on and not 25 m+ away.
3. Each view takes the next Camera View number when first rendered (marked draft). Until slot 4 settles it, the chat may adjust a draft view and logs it in `change_log`; a dropped draft's number is retired, never reused. Each view is written as `cameras/camera-view-<n>.json` with `name`, `description`, `added`, `position`, `aim`, `lens`, `image` (format in `pipeline/existing-site/README.md`).
4. The base lock freezes the views its renders used; slot 4 settles the drafts. At least one view is shared across every option.
5. Stop: Charles locks the cameras.

## Checks and what goes wrong
- A tilted camera, with building edges leaning.
- Descriptive camera names, or a chat renumbering or redefining a view: only Charles redefines a settled (non-draft) view, logged in its `change_log`.
- The sun must light the facades the cameras see.

## What the first plaza job taught
Views were first named by description and then renamed to numbers by Charles; Camera View 1 was redefined once by him (moved back from a photo camera) and logged in its file. Keeping camera files on their own branch, apart from model versions, let every option chat render the same views.
