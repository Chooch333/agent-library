---
title: "Precise Image Touch-Up Inside Slides and Docs - Google Pics"
type: discovery-brief
mode: unattended
discovered: 2026-12-20
tools: [google-pics]
brief_url: ""
draft: false
---
# Precise Image Touch-Up Inside Slides and Docs - Google Pics

Discovery Brief · 2026-12-20 · written unattended by the first look (no chat, no questions)

From a shared YouTube video ("This NEW Google AI Image Tool is WILD!", Julian Goldie SEO channel, saved 2026-09-03). It was read from its saved transcript, not watched. The video was made at launch, so every product fact below was checked again today against Google's own pages. Tags: Published = from the maker's own pages or another source checked today. Assumed = our judgment. Inferred = Claude's own answer to a question it would normally ask Charles. Nothing here is tested.

**Verdict · Shelf, test run.** Pics is a web app: the website pics.new plus an editor panel that opens over images in Google Docs, Slides and Drive. Google's pages describe no API, command line or connector for it, so the only route for Claude is driving the web app in Chrome on Charles's PC, which the stack already does for other Google web apps (s06, "have it for web apps"). That route is untested for Pics, so the when is a test run. With the PC off, the same model, Nano Banana 3, is reachable through the paid Gemini API, a separate tool already on the shelf (`gemini-api`). (Published / Assumed; verdict revised by the Tech Scout seat from Never, because a screen-only web app Claude can drive in Chrome is not a hard "cannot run it" fact.)

## What it is

- **Google Pics** is Google Workspace's AI image maker and editor. It went on general sale on 2026-09-01 after Google showed it at I/O in May 2026. Open it at pics.new, or click an image in Google Docs or Slides and Pics opens over the page. Drive support followed after launch. (Published: Google blog; Workspace Updates, 2026-09-01)
- **What it does:** makes several image options from one text prompt. "Object segmentation" means picking out one object in a picture and changing only that object, using a typed comment. It can edit or translate text inside an image without changing the font, crop for web, social or print, upscale to 2K or 4K, keep a version history, and share an image for editing together, like a Google Doc. (Published)
- **What it does now (2026-12-08 update):** runs on Nano Banana 3. New since launch: "layers", which detach objects into pieces you can move, resize, rotate and prompt on one at a time before the model blends them back with natural shadows and light. Also one-click object removal or replacement, local edits guided by a reference image, one-click background removal to a transparent background, and a gallery of examples to remix. Most of these also work inside Slides and Docs. A Nano Banana 2.1 upgrade came on 2026-11-16. (Published: Workspace Updates)
- **Who can use it:** Google AI Pro ($19.99/month) and Ultra personal plans; Workspace Business Standard and Plus and Enterprise Standard and Plus; Google AI Pro for Education. It is on by default for Workspace, and an admin can turn it off. Generative use has usage limits, and Google says access is "higher" at least through 2027-02-28 and may be limited after that. (Published)
- **The engine without the app:** `gemini-nano-banana-3` is on the paid Gemini API, with no free tier, at about $0.034 per 1K image, $0.05 at 2K and $0.11 at 4K. Through the API it offers layer splitting, transparent backgrounds, mask edits (only the marked pixels change) and layered SVG output. (Published: trade article quoting Google's pricing page and image guide, 2026-12-12)
- **The video's pitch:** in the video, the channel's presenter says Pics fixes the "start all over again" problem of prompt-only image tools. You click one part and change only that part. (Published from the transcript)

## Verdict by tool

| Tool | Verdict | Come back when |
|---|---|---|
| Google Pics (pics.new, and the editor in Docs, Slides and Drive) | Shelf | test run: Claude, driving Chrome on his PC, uploads one still to pics.new on a personal Google account, changes one marked object, and downloads it with nothing outside the edit changed |

## Where it fits

- Harness steps: s06 Make on screen (touching up one part of a generated or rendered image without remaking it) and s07 Check on screen (comparing the touched-up image with the original). (Assumed)
- Blocks: b16 One skill per tool pack, where an image touch-up skill driven through Chrome would live; b17 for the check that nothing outside the edit changed. (Assumed)
- Stack parts: `chats` (a chat making slides or documents with images), `kids-ed` (pictures for explainers), `family-arcade` (title cards and game art). (Assumed)
- It would replace: nothing that runs today. It would add a touch-up step that no part has now. (Assumed)

## What we could use it for

- **Now (Inferred):** nothing runs on it today. Claude could reach it only by driving Chrome on his PC, which is untested for Pics; that is the test run.
- **Later** (Tech Scout): Claude already works web apps by driving Chrome on his PC with nobody at it. A test run could prove the loop: upload one still to pics.new, mark one object, change only that, download it, and have a check (b17, or the grid measure in `likeness-heat-map`) confirm nothing outside the edit moved. If it holds, this becomes a touch-up step after a finished render or picture (s06, s07), at no extra cost if the Google plan in use includes Pics; it would also give `family-arcade` cut-outs and font-true text fixes in `kids-ed` pictures. Once that works, the same edit through `gemini-api`'s mask edit is the route for running it with the PC off, which waits on a yes to its per-image cost. (Inferred, nothing tested.)
- **Cannot:** be called by a chat, a night run or any stack part through an API or connector: Google lists none (Published, by its absence from Google's launch and update pages; Assumed that none exists unlisted). The only route is Claude driving Chrome on his PC, which needs the PC on and reaches only a personal Google account. Without layers, it also cannot hold a building's exact shape across edits, because a generative model repaints the region it edits (Assumed).

**Use-case answers, Inferred** (unattended mode asks no one): (1) Which job: touching up one part of an image, such as a still, a slide picture or an explainer picture, without remaking the whole image. (2) Who would use it: Claude, from a chat or a night run. Pics has no API or connector, so the route is Claude driving Chrome on his PC. (3) Which route if this job is wanted: Pics through Chrome while the PC is on; the same model through the Gemini API (shelf row `gemini-api`) with the PC off.

## What we checked

The saved transcript, read first. Then 9 pages read today: Google's launch post (2026-09-01); the Workspace Updates posts for launch (2026-09-01), the Nano Banana 2.1 upgrade (2026-11-16) and the Nano Banana 3 upgrade with layers (2026-12-08); the Workspace product page (it returned only sign-up text); 9to5Google's launch report; PCWorld's hands-on from I/O, updated 2026-09-01; Google One's plans page for the AI Pro price; and a trade article on Nano Banana 3's API price and features (2026-12-12). Built-in web search was used to look for a Pics API, an MCP server, or people joining Pics to other tools. It found none. Pics has been on sale for about three and a half months, and it is Google's own product inside Workspace. Tech Scout was seated by the night session afterwards (the Later line and `could_unlock`), and its seat moved the verdict from Never to Shelf.

## What else does this job

- **Nano Banana 3 through the Gemini API** (shelf row `gemini-api`): the same model, called by code with no screen. It offers mask edits, layer splitting and transparent backgrounds. It costs per image on the paid tier. (Published)
- **Canva Magic Layers:** the comparison the press and the video both draw. It has the same layer idea and its own integrations. (Published: PCWorld)
- **Photoshop and other desktop editors** (shelf row `photocraft` for the ArtCraft copy): manual touch-up. (Assumed)
- What Claude does today without it: remakes the whole image, or edits it in code (crops, overlays, titles added afterwards). (Assumed)

## What others are building with it

Searched. No user was found joining Google Pics to another tool. The reviews and tutorials found use it on its own. Google names partners for the Nano Banana 3 model, not for Pics: Adobe, Figma Weave, Comfy and Unreal Engine. Those are the maker's claims, so they are not counted here.

## Requirements check

arch-renders (from lab/speed-run.md). Its chain includes a touch-up step after the rendered stills.

| Requirement | Met? | Note |
|---|---|---|
| 1 Conventions (titles, callouts) | No | Text editing inside an image exists, but titles are better added by fixed method afterwards. (Assumed) |
| 2 Storyboard | No | Not this tool's job. (Assumed) |
| 3 Motion menu | No | Not this tool's job; stills only. (Assumed) |
| 4 Graphics quality, photo-like | Path exists, untested | The touch-up step is the right kind of job; the route is Claude driving Chrome on his PC, or the Gemini API row with the PC off. (Assumed) |

family-arcade, game-dev, maker-build, revit-model-states: not this tool's job. (Assumed)

## Risks and cover

- **Depends on the PC.** The only route runs through Chrome on his PC, so it stops when the PC is off, and it reaches only a personal Google account. Cover: the `gemini-api` mask edit for runs with the PC off. (Assumed)
- **Usage limits may tighten after 2027-02-28.** Google says so on the launch notice. Cover: none needed while nothing depends on it. (Published)
- **Default-on in Workspace.** Anyone on a qualifying plan has it unless an admin turns it off. Cover: nothing for the lab to do. (Published)

## If adopted

What gets built: a touch-up step (b16) in which Claude, driving Chrome on his PC, sends an image and a marked region to Pics, downloads the edited image and puts it next to the original, with a pixel check outside the edit. Dollars: nothing extra if the Google plan in use already includes Pics; otherwise Google AI Pro, $19.99/month. His hours: none beyond keeping the PC on with Chrome connected (Assumed). Proof of done: one still with one object moved or recoloured, and nothing else changed, checked by comparing pixels outside the edit.

## Test run, if we do one

- Through Claude driving Chrome on his PC; the same edit through Nano Banana 3's mask edit (`gemini-api`) is the comparison.
- The one test problem: change one object in a rendered still and check that the rest stays the same.
- Input: one rendered still and a mask of the object.
- Variants worth comparing: Pics through Chrome, against the Gemini API mask edit, against the Gemini API layer split.
- Questions only a test can settle: how many pixels outside the mask change; whether repeated edits drift; whether Claude can mark one object reliably in the Pics editor through Chrome.
- Run place: Claude in Chrome on his PC (a browser step), with the pixel check in the chat workspace.

## Sources

- Saved transcript, world-graph data/transcripts/Qb7A0a9xFzY.md (YouTube, Julian Goldie SEO channel)
- blog.google/products-and-platforms/products/workspace/google-pics/ — read 2026-12-20
- workspaceupdates.googleblog.com/2026/09/google-pics-brings-pro-level-ai-image-creation-and-editing-to-Google-Workspace.html — read 2026-12-20
- workspaceupdates.googleblog.com/2026/11/google-pics-upgrades-to-nano-banana-21-for-higher-quality-image-generation-and-editing.html — read 2026-12-20
- workspaceupdates.googleblog.com/2026/12/google-pics-upgrades-to-nano-banana-3-with-layer-editing-one-click-image-tools-and-visual-inspiration.html — read 2026-12-20
- workspace.google.com/products/pics/ — read 2026-12-20 (sign-up text only)
- 9to5google.com/2026/09/01/google-pics-launch/ — read 2026-12-20
- pcworld.com/article/3143834/look-out-canva-google-pics-ai-editing-is-scary-good.html — read 2026-12-20
- one.google.com/about/plans — read 2026-12-20
- beri.net article "Nano Banana 3 Adds 8K Images at $0.34 on Gemini API" (2026-12-12) — read 2026-12-20
