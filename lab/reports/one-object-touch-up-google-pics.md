---
title: "Precise Image Touch-Up Inside Slides and Docs - Google Pics"
type: rd-report
brief: google-pics
reviewed: 2026-12-20
test_date: 2026-12-20
test_completed: 2026-12-20
status: draft
tools: [google-pics]
report_url: ""
clips:
  - env: "Outside-the-edit pixel check on simulated edits (cloud workspace)"
    anchor: outside-check
    file: outside_check_results.json
  - env: "pics.new reach from a cloud browser fetch (no sign-in)"
    anchor: reach
    file: ""
  - env: "Pics driven by Claude in Chrome on the home PC"
    anchor: pics-chrome
    file: ""
clips_home: "The night run's cloud workspace scratch folder (pics/: the synthetic still, its mask, six simulated edits as PNG, outside_check_results.json, and the script); not kept after the run and not in this repo"
draft: true
---
# Precise Image Touch-Up Inside Slides and Docs

## Google Pics on Nano Banana 3 (pics.new, December 2026 update)

**Test problem:** Re-check whether Google Pics can be reached by anything but a signed-in browser, and build and prove the check its test run depends on: that nothing outside the marked edit changed.

**Test date:** 2026-12-20

**Test completion date:** 2026-12-20

**Rev history:**

0. 2026-12-20 · First report, unattended night review

**Report status:** Draft

Evidence key: Tested (we ran it and measured it), Published (from the maker's own documentation), Assumed (our judgment, not yet checked).

## 01 Tech description

**Google Pics** is Google Workspace's AI image maker and editor: the website pics.new, plus an editor panel over images in Google Docs, Slides and Drive (Published). It went on general sale on 2026-09-01; that is said once, here. Since the 2026-12-08 update it runs on Nano Banana 3 and adds **layers** (objects detached into pieces you move, resize, rotate and prompt on one at a time, then blended back with natural shadows and light), one-click object removal or replacement, local edits guided by a reference image, one-click background removal to a transparent background, and a remixable inspiration gallery. The new features are English-only for now; the rollout reached all domains from 2026-12-15 (Published, Workspace Updates, read 2026-12-20). It also edits or translates text inside an image, crops for web, social or print, upscales to 2K or 4K, and keeps a version history (Published, via the brief).

An **edit mask** is the marked region an edit is allowed to change; everything outside it should stay pixel for pixel the same.

### How it runs

- **Where:** in a browser, on Google's servers, signed in to a Google account (Published). A cloud browser fetch of pics.new returned "login required" (Tested).
- **Subscription cost:** included in Google AI Pro (\$19.99/month, read today on Google One's plans page) and Ultra; Workspace Business Standard and Plus, Enterprise Standard and Plus; AI Pro for Education; the AI Expanded Access add-on (Published).
- **Cost to run:** nothing per image inside a plan, within Google's usage limits, which may tighten after 2027-02-28 (Published, via the brief).
- **How Claude controls it:** no API, command line or connector is listed on Google's pages; a web search today found none, only unrelated Google Photos tools (Published by absence; Assumed that none exists unlisted). The only route is Claude driving Chrome on the home PC, signed in (Assumed; untested).
- **Needs:** the home PC on with Chrome and the Claude extension connected, a Google account on a plan that includes Pics, and a pixel check outside the edit (Assumed).
- **The same model without the app:** `gemini-nano-banana-3` on the paid Gemini API, no free tier: \$0.0336 per 1K image, \$0.0504 at 2K, \$0.113 at 4K, \$0.3402 at 8K, with layer decomposition, object segmentation and transparency (Published, Google's Gemini API pricing page, read 2026-12-20; now confirmed on Google's own page, where the brief had it from a trade article).

## 02 Findings

Nothing that sets the verdict changed: Pics is still a signed-in web app with no API, so the test run still needs Claude driving Chrome on the home PC, which the night run may not do. What this review added is the check that test run will be judged by, built and proved on simulated edits. A plain "count changed pixels outside the mask" check misses a faint re-tone of the whole picture (the kind of drift a generative repaint can cause) and raises a false alarm when the edited picture comes back as a JPEG. A **two-gate check** fixes both: fewer than 0.1% of pixels outside the mask (plus an 8-pixel blend band) may move by more than 12 levels, and the outside must stay at or above 40 dB PSNR (a standard closeness score; higher is closer). It caught a 12-pixel spill past the mask, a 3-pixel shift of an untouched building and a 2% whole-picture re-tone, and passed a clean edit, a clean edit upscaled 2×, and a JPEG download compared against the original put through the same JPEG save. Each check took about a third of a second on a 1280×720 still. Verdict stays **Shelf**.

**3 of 3** faults caught by the two-gate check (spill, shift, whole-picture re-tone) with no false alarms on 3 clean cases (Tested)

**1 of 3** faults missed by a changed-pixel count alone (the re-tone), plus a false alarm on a JPEG download (Tested)

**\$0.0504** per 2K image for the same model's mask edit through the Gemini API, the route with the PC off (Published)

### Inputs the workflow must supply

- The original still, saved losslessly (PNG), and a mask of the object to change.
- The edit request in words.
- The edited picture downloaded as PNG, or, if only JPEG is offered, the original put through the same JPEG save as the baseline.

### Harness the Total Harness project needs to build

- The two-gate outside-the-edit check as a small script beside the touch-up step (b17), with the blend band, tolerance and PSNR floor as named settings (Assumed; logic Tested here).
- A browser step (b16) that uploads, marks, edits and downloads in Pics through Chrome on the home PC (Assumed; untested).

## 03 Experiment parameters

We wrote and ran the outside-the-edit check on a synthetic still with six simulated edits, re-read Google's update and pricing pages, tried to fetch pics.new from a cloud browser without signing in, and searched for any API or connector.

**Test input:** a synthetic 1280×720 still made by the script (textured background, a "building" block, a "tree" block, a title line), with a mask around the tree. No real render or project material.

**The test:** six simulated edits of the tree: a clean recolour inside the mask; the same plus a 2% whole-picture re-tone; the same with a 12-pixel spill past the mask; the clean edit saved as JPEG (quality 90); the clean edit upscaled 2×; and the clean edit plus a 3-pixel shift of the untouched building. Each was checked by a one-gate rule (changed-pixel share) and the two-gate rule (changed-pixel share and PSNR outside the mask), after resizing back to the original grid. The JPEG case was also checked against a JPEG-saved original.

**Capabilities tested:** the pixel check Pics's test run needs; reach to pics.new without a sign-in.

**Capabilities not tested:** any edit in Pics itself (marking an object, changing only it, downloading), repeated-edit drift, layers, and the Gemini API mask edit, because Pics needs a signed-in Google account in a browser on the home PC and the API needs a paid key; the night run may use none of these.

**Output:** `outside_check_results.json` and the PNG test images (kept out of this repo; see `clips_home`).

**Settings:** blend band 8 px, tolerance 12 levels (of 255) on the largest colour-channel difference, changed share under 0.1%, PSNR floor 40 dB.

**Machines and versions:** the night run's cloud workspace, Python 3 with Pillow 13.0.0 and NumPy 2.5.3.

**What we measured:** for each case, the share of outside pixels changed beyond tolerance, PSNR outside the mask, the share changed inside the mask, the verdict under each rule, and the time per check.

**Side checks:** the first version of the shift case moved pixels inside a flat-coloured block and showed no change; it was redone over the block's edges, where the shift shows (Tested). A cloud browser fetch of pics.new returned "login required" (Tested).

**Saved test files:** the check script and its results stayed in the run's scratch folder; the logic is written out above so a with-you review can rebuild it in a minute.

## 04 Results by test environment

### Outside-the-edit pixel check on simulated edits (cloud workspace)

Python · Pillow · NumPy · **Verdict: Shelf**

Output: `outside_check_results.json`

- **Time:** about 0.33 s a check on a 1280×720 still (Tested).
- **Cost:** \$0 (Tested).
- **Clean edit:** 0% outside changed, PSNR 99 dB (identical): pass under both rules (Tested).
- **Edit plus 2% whole-picture re-tone:** 0% changed beyond tolerance but PSNR 35.4 dB: one-gate pass (missed), two-gate fail (caught) (Tested).
- **Edit spilling 12 px past the mask:** 1.14% changed, 29.3 dB: fail under both (caught) (Tested).
- **Clean edit saved as JPEG:** 9.35% changed, 33.1 dB: fail under both (false alarm); against a JPEG-saved original, 0% changed, 68.6 dB: pass (Tested).
- **Clean edit upscaled 2×:** 0.008% changed, 43.2 dB after resizing back: pass under both (Tested).
- **Edit plus 3 px shift of the untouched building:** 1.38% changed, 35.9 dB: fail under both (caught) (Tested).
- **Verdict:** Shelf.
- **Verdict note:** the check the test run needs is ready; use both gates, and a matching baseline when the download is JPEG.

### pics.new reach from a cloud browser fetch (no sign-in)

**Verdict: Shelf**

- **Time:** one fetch (Tested).
- **Cost:** \$0.
- **Result:** "login required" (Tested).
- **Verdict:** Shelf.
- **Verdict note:** confirms the brief: nothing reaches Pics without a signed-in browser.

### Pics driven by Claude in Chrome on the home PC

not run · **Verdict: Shelf**

- **Time / cost / quality:** not measured.
- **Verdict:** Shelf.
- **Verdict note:** what a test needs: the home PC on with Chrome and the Claude extension connected, a Google account on a plan with Pics, one PNG still and a mask; Claude uploads to pics.new, marks the object, changes only it, downloads as PNG, and runs the two-gate check above. Repeat the same edit three times to see drift.

**Comparison image:** none; the simulated edits are not a comparison across Pics environments.

## 05 Use cases

### Now

- The two-gate outside-the-edit check, on any touch-up from any tool, including code edits already done today (Tested logic; Assumed fit).

### Later

- One-object touch-ups on finished stills, slide pictures and explainer pictures through Pics in Chrome while the PC is on; through the Gemini API mask edit with the PC off once its per-image cost is a yes (Assumed).
- Cut-outs for arcade art and font-true text fixes in explainer pictures (Assumed, carried from the brief).

### Cannot

- Be called from a chat, a night run or any stack part through an API or connector (Published by absence; Tested that pics.new needs sign-in).
- Run with the home PC off (Assumed).

## 06 Requirements check (arch renders)

| Requirement | Answer | Path |
|---|---|---|
| 1. Conventions | No | Titles are better added by a fixed method afterwards (Assumed). |
| 2. Storyboard | Not this tool's job | (Assumed) |
| 3. Menu of motion pieces | Not this tool's job | Stills only (Assumed). |
| 4. Graphics quality | Path exists, untested | A touch-up step after the render; the check that it changed only the marked part is now built and proved on simulated edits (Tested), the edit itself is not (Assumed). |

family-arcade, game-dev, maker-build, revit-model-states: not this tool's job (Assumed).

## 07 Risks and cover

- **Depends on the home PC and a signed-in account.** Cover: the Gemini API mask edit for runs with the PC off, after a yes to its price (Published price; Assumed fit).
- **A repaint that quietly re-tones the whole picture.** Cover: the PSNR gate; the changed-pixel count alone misses it (Tested).
- **JPEG downloads look like changes everywhere.** Cover: download PNG, or compare against the original put through the same save (Tested).
- **Usage limits may tighten after 2027-02-28.** Cover: none needed while nothing depends on it (Published).
- **New features English-only for now.** Cover: none needed; the stack works in English (Published).

## 08 If adopted

- **What gets built:** the two-gate check script (b17) and a Chrome-driven touch-up step (b16) (Assumed).
- **Dollars:** nothing extra if the Google plan in use includes Pics; otherwise \$19.99/month for Google AI Pro (Published).
- **Owner's hours:** none beyond keeping the PC on with Chrome connected (Assumed).
- **Proof of done:** one real still with one object changed in Pics, passing the two-gate check, and the same edit three times without drift (Assumed).

## 09 Sources

- Discovery Brief: Precise Image Touch-Up Inside Slides and Docs - Google Pics (`google-pics`), 2026-12-20.
- Hands-on: the outside-the-edit check on simulated edits in the night run's cloud workspace, 2026-12-20 (results in `clips_home`).
- [Workspace Updates: Google Pics upgrades to Nano Banana 3](https://workspaceupdates.googleblog.com/2026/12/google-pics-upgrades-to-nano-banana-3-with-layer-editing-one-click-image-tools-and-visual-inspiration.html), 2026-12-08, read 2026-12-20.
- [Gemini API pricing](https://ai.google.dev/gemini-api/docs/pricing) (Nano Banana 3 section), read 2026-12-20.
- [Google One plans](https://one.google.com/about/plans), read 2026-12-20.
- pics.new, cloud browser fetch, 2026-12-20 ("login required").
- Web search for a Google Pics API, MCP server or connector, 2026-12-20 (none found).
- What was not tested and why: any edit in Pics (needs a signed-in Google account in Chrome on the home PC), and the Gemini API mask edit (paid key, no free tier).
