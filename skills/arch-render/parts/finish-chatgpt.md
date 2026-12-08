# Part: finish-chatgpt (slot 6 Post-production)

**Proof:** proven by hand. Charles did this himself with ChatGPT on the plaza job and judged it very successful (a plaza model with photo-wrapped buildings; ChatGPT cleaned the whole image to read as a photo). **It stays his step, by hand, for now** (Charles, 2026-12-08: "I will do it manually until such time that I try to automate it"). Claude-run automation is noted below, not built; the first-run brief (BB-2026-12-07-finish-slot-first-run) is set aside until he chooses to automate.

Part of `skills/arch-render` (slot 6). Moved here from arch-render 0.2.6's "AI finish pass" section; the fixed ask, the overlay check and the swap rule added.

## What it's for
Makes an approved render read as a real photograph without changing the design. The fixed last slot of every job, used as needed, done by Charles. ChatGPT fills the slot today; Claude may take it if its imaging gets good enough, Gemini if it shows promise (Charles, 2026-12-04).

## Use it when
A still has passed its checks (`parts/cycles-stills.md`), Charles has approved it (Camera View 1 first), and he wants it to read as a photo. One tool per job: the same tool for every render of that job.

## What you need to have
- The approved render, filed in the job's `options/<n>/renders/` (or `base/`).
- His ChatGPT or Gemini sign-in (his subscriptions). Both keep their own GitHub access to the job homes, faw-renders included, so they can read the render from the repo and save the result back (Charles, 2026-12-08: not locked out).
- For FAW jobs: client renders may be sent for this pass ("Yes, Ok to sent images." Charles, 2026-12-04, decision EB-560). The ask-another-model rule against sending client work covers asking for a model's view, not this. Nothing else of a client job leaves its home.

## Time and cost
$0 on his subscriptions. His time per image: not measured (*Inferred*: a few minutes per render). A paid image API is a money stop brought to him with its monthly cost.

## How it runs today (Charles, by hand)
1. Claude's walk ends at slot 5: the approved renders filed in the job's `options/<n>/renders/` (or `base/`), and Charles told they are ready.
2. Charles takes each render to ChatGPT (or Gemini), one image per render in a fresh chat, with the fixed ask below or his own prompt.
3. The finished image is filed beside its render and labelled **"Inferred · finish pass by <tool>"**: by Charles, or by the model saving back through its own GitHub access, or by Claude if he hands the file over.
4. If he asks, Claude runs the overlay check (below) on the pair.

**The fixed ask** (draft), word for word, for every render of a job:
> "Make this architectural render read as a real photograph. Keep the geometry, camera, framing, buildings, stairs, walls, ramps, piers and the layout of materials exactly as they are. Do not add, remove, move or resize anything. Change only what reads as computer-made: surface texture, light, sky, plants and people. Return one image the same size and shape as this one."
Charles's own prompt replaces it if he provides it. Signage counts as part of the buildings: it must come back unchanged.

## Automation (noted, not built)
Charles will say when he wants this automated. Until then nothing here runs. What is known so far:
- **A. Claude carries it:** in Chrome on his PC (`references/browser-use.md`), upload the render into the chat page (the upload tool takes 3.8 MB a call; shrink above that), send the fixed ask, download the result, bring it back over the PC link and file it beside the render. Unproven.
- **B. The model fetches and saves back** through its own GitHub access (his decision of 2026-11-20 for Gemini; confirmed for FAW jobs 2026-12-08). Unproven for image files. This is the "automated send to Gemini" he named.
- Either way: never through cbrain; the overlay check runs on every Claude-run finish before Charles sees it; three failed tries at the same check means stop and report.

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
Run by Charles by hand; not run by Claude. *Inferred · untested*: Charles's own hand finish of the plaza renders worked well; the same job showed that AI cleanup of site photos redraws geometry (riser counts, planter heights), which is why the overlay check counts those parts.
