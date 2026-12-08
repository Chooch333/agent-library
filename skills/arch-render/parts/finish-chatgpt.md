# Part: finish-chatgpt (slot 6 Post-production)

**Proof:** untested by Claude (draft). Charles did this by hand with ChatGPT and judged it very successful (a plaza model with photo-wrapped buildings; ChatGPT cleaned the whole image to read as a photo). The first Claude-run pass is its own daytime brief (BB-2026-12-07-finish-slot-first-run); after it, the chat that ran it rewrites these steps from what happened and drops "draft".

Part of `skills/arch-render` (slot 6). Moved here from arch-render 0.2.6's "AI finish pass" section; the fixed ask, the overlay check and the swap rule added.

## What it's for
Makes an approved render read as a real photograph without changing the design. The fixed last slot of every job, used as needed. ChatGPT fills the slot today; Claude may take it if its imaging gets good enough, Gemini if it shows promise (Charles, 2026-12-04).

## Use it when
A still has passed its checks (`parts/cycles-stills.md`), Charles has approved it (Camera View 1 first), and he wants it to read as a photo. One tool per job: the same tool for every render of that job.

## What you need to have
- The approved render, filed in the job's `options/<n>/renders/` (or `base/`).
- Charles's PC on and reachable, with Chrome and his ChatGPT sign-in (his subscription). Getting to the page follows `references/browser-use.md` (which browser, which of his two PCs).
- For FAW jobs: client renders may be sent for this pass ("Yes, Ok to sent images." Charles, 2026-12-04, decision EB-560). The ask-another-model rule against sending client work covers asking for a model's view, not this. Nothing else of a client job leaves its home.

## Time and cost
$0 on his subscriptions. A paid image API is a money stop brought to him with its monthly cost. Time per image: not yet measured (*Inferred*: a few minutes of browser work per render).

## How to run it
1. The still has passed its checks and is filed.
2. Open ChatGPT in a new tab: it fills the slot today. Claude or Gemini may take the slot only after the swap rule below.
3. Get the render to the model. Two routes, both unproven; the first real run tries A, then B, and this page keeps the one that works:
   - **A. Claude carries it**: upload the render into the chat page (the upload tool takes 3.8 MB a call; shrink above that), ask for the finish, download the result through Chrome, bring it back over the PC link and file it beside the render. Needs the PC link up on the PC being driven.
   - **B. The model fetches and saves back** through its own connection to his GitHub (his decision of 2026-11-20 for Gemini). Unproven for image files.
     Personal jobs only. FAW jobs use route A. Never ask ChatGPT or Gemini to read or write faw-renders: they reach GitHub through the same open GitHub MCP address as the chats, so only this rule keeps them out.
   Never route the image through cbrain.
4. **The fixed ask** (draft), word for word, for every render of a job, one image per render, in a fresh chat each:
   > "Make this architectural render read as a real photograph. Keep the geometry, camera, framing, buildings, stairs, walls, ramps, piers and the layout of materials exactly as they are. Do not add, remove, move or resize anything. Change only what reads as computer-made: surface texture, light, sky, plants and people. Return one image the same size and shape as this one."
   Charles's own prompt replaces it if he provides it. Signage, which the earlier draft ask named ("keep the geometry, camera, buildings and signage exactly"), counts as part of the buildings: it must come back unchanged.
5. **Check the result against the render before Charles sees it** (the overlay check, below): same building, same camera, nothing added or removed. A changed design is a fail, not a nicer picture.
6. File both, the finished image beside its render; label the finished one **"Inferred · finish pass by <tool>"**.
7. Stop: show Charles each finished image beside its render.

**Swap rule.** Gemini or Claude takes the slot only after a side-by-side on the same approved renders, at least one per Camera View, with the same ask; both results pass the overlay check; Charles picks by eye. Not on one impressive image of its own (arch-visualization Our way 2-3; decision TH-656).

## Checks and what goes wrong
**Overlay check** (a fresh checker agent, never the maker):
1. Image size and aspect first: a reframed or stretched result fails. Never rescale to fit.
2. The render's edges (or its id pass) laid over the finished image.
3. Count risers, piers, wall tops and openings in both, and confirm signs and lettering are unchanged.
4. It flags; it never passes on its own. Pixel tolerance *Inferred*, set on the first real run.

What goes wrong:
- The AI redraws stairs, piers or wall heights while it "cleans" (seen already when site photos were cleaned).
- A reworded ask per option, so options differ by prompt rather than design.
- A finish pushed until it reads as an artistic effect rather than the design.
- Three failed tries at the same check: stop, write down what was tried, report.

## What the first plaza job taught
Not yet run by Claude. *Inferred · untested*: Charles's own hand finish of the plaza renders worked well; the same job showed that AI cleanup of site photos redraws geometry (riser counts, planter heights), which is why the overlay check counts those parts.
