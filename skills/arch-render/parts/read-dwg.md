# Part: read-dwg (slot 1 Brief in)

**Proof:** proven — first plaza job (option DWGs read directly; CAD fit onto the model on fixed points, rms under 0.1 ft).

Part of `skills/arch-render` (slot 1).

## What it's for
Reads a DWG directly, so its linework and dimensions come in exact, and moves that linework into the model's frame.

## Use it when
Any DWG comes in. It is a rule as well as a part: a DWG is always read this way. Never ask Charles for a DXF or any other format, never use the DWG's preview image or a screenshot for dimensions ("I don't want that push back ever again." Charles, 2026-12-04).

## What you need to have
- The DWG file(s) in the job's `cad/` (or, for one that stays on Drive, its file and revision recorded there).
- Node and npm in the cloud workspace.
- `Chooch333/arch-renders` `pipeline/existing-site/` at a pinned commit: `dwg_dump.mjs` and `cad_frame.py` (README there).

## Time and cost
$0. Install about a minute; a site DWG reads in seconds (*Inferred*, not timed).

## How to run it
1. `mkdir -p /home/claude/dwgtool && cd /home/claude/dwgtool && npm init -y && npm install @mlightcad/libredwg-web`
2. Copy `pipeline/existing-site/dwg_dump.mjs` there and run `node dwg_dump.mjs <in.dwg> <out.json>`. It prints the entity count per layer. "Open dwg file with error code: 68" is a warning; the entities still read.
3. Read the layer list: which layers are existing conditions and which are the design. Write that in the job's `HANDOFF.md`.
4. Fit the CAD to the model frame on fixed points (a rigid fit: rotation and shift): run `cad_frame.py <json> [LAYER] --origin E N --rot DEG --shift X Y` (or `to_model(p, origin, rot, sh)`) with the job's own fit; record all three in HANDOFF.md. Record the fit's rms there too.
5. Cross-check: run a known older drawing (an earlier option) through the same steps and confirm it lands on that option's model.

## Checks and what goes wrong
- **A refused install** (the session's safety check blocks `npm install`) is a stop: retry once, then one line asking Charles to approve it in that chat. It went through once he approved it before (2026-12-04). Never fall back to the preview image (±0.9 ft).
- Fit rms over ~0.1 ft (≈30 mm; *assumed*, set from the first plaza job's fit of 0.075 ft on four piers) on fixed points: re-pick the points before using any dimension.
- Layer names differ between offices and jobs: read the layer list each time; never assume a layer's meaning from another job.

## What the first plaza job taught
An option was first drawn from a DWG's preview image (±0.9 ft) and stayed provisional until the DWG was read directly; reading it directly gave exact treads and ramps. Existing-condition layers were identical across the option DWGs, so one fit on four fixed piers placed every option.
