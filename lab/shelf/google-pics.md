---
tool: Google Pics
does: "Google Workspace's AI image maker and editor (pics.new, and an editor panel in Docs, Slides and Drive) on Nano Banana 3: change one object or one layer of a picture without remaking the rest, edit or translate text in an image, remove backgrounds, upscale to 4K; screen-only, no API or connector"
verdict: shelf
verdict_note: "reachable only by Claude driving Chrome on his PC; untested; with the PC off, the same model is on gemini-api"
come_back_when: "test run: Claude, driving Chrome on his PC, uploads one still to pics.new on a personal Google account, changes one marked object, and downloads it with nothing outside the edit changed"
blocks: [16, 17]
brief: google-pics
report: one-object-touch-up-google-pics
reviewed: 2026-12-20
draft: false
gives: [images with one object or layer changed and the rest kept, edited or translated text inside an image, transparent-background cutouts, 2K and 4K upscales]
needs_beside: [his PC on with Chrome and the Claude extension connected, a Google plan that includes Pics, a two-gate pixel check outside the edit (changed share and PSNR) on a PNG download]
waits_on: [a test run through Claude in Chrome]
stack_parts: [chats, kids-ed, family-arcade, s06, s07, b16, b17]
reusable_idea: "Touch up one marked region or layer of an image instead of re-prompting the whole image, and check that nothing outside the edit changed"
could_unlock: "Afterward you could change one object in a finished still and keep the rest, checked by comparing the pixels outside the edit (s06, s07, b17) or measuring it on a grid (likeness-heat-map), first by Claude driving Chrome on his PC, later with the PC off through the same model's mask edit (gemini-api, once its cost is a yes); also cut-outs for family-arcade and font-true text fixes in kids-ed pictures (Inferred)"
inferred: [could_unlock, verdict, verdict_note, come_back_when, blocks, gives, needs_beside, waits_on, stack_parts, reusable_idea]
---
## Verdict history
- 2026-12-20 · Shelf (still screen-only; the outside-the-edit check is built) · Tested: a two-gate pixel check on six simulated edits caught all three faults with no false alarms; pics.new needs sign-in (one-object-touch-up-google-pics report)
- 2026-12-20 · Shelf · Discovery, unattended (google-pics)
