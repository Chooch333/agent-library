---
name: maker-cover-clip
version: 0.2.3
status: fallback, only if Charles asks (since 2026-12-22 Claude makes the cover film itself; maker-build 0.6.0, stage 11)
runs_in: Gemini app (gemini.google.com, Charles's Google account), not Claude
triggers: ["the carry prompt below, pasted into Gemini with a build's to-gemini files attached"]
owner: Charles
updated: 2026-12-19
source: Charles, Total Harness chat, 2026-12-19: "hand off the 3D file that's on the front of the guide to Gemini to create a polished model/clip ... The clip that rotates a third of the around it and showing the build in action as appropriate ... This needs to be sort of the final step in the maker work flow."
copy_for_gemini: Google Doc "Gemini skill - Maker cover clip" in Drive folder "Maker Handoffs". Claude rewrites that Doc from this file whenever this file changes; Gemini reads the Doc, never this repo.
used_by: nothing by default; skills/maker-build/SKILL.md, stage 11, names it as the fallback
---

# Gemini skill: Maker cover clip

*This page is written for Gemini. Claude keeps it in Charles's agent library and puts a copy in Google Drive for Gemini to read.*

## Your goal

Make one short, polished video of a finished maker build for the cover of its build guide. The guide is an app Charles and his sons follow at the workbench. The cover shows the finished build turning slowly while it works.

Claude has already turned the build's 3D model into a plain draft clip. Your job is to make that draft look real and finished. Do not redesign the build.

## Where to find the files

Google Drive, folder **Maker Handoffs**, then the folder named after the build (for example `herb-garden`), then **to-gemini**:

| File | What it is | How to use it |
|---|---|---|
| `draft-clip.mp4` | The plain draft: the true shape of the build, every part, the camera path and what moves | Follow it exactly for shape, parts, camera and motion |
| `ref-1-start.png` | The first frame | The clip opens on this view |
| `ref-2-middle.png` | The middle frame | Halfway through the turn |
| `ref-3-end.png` | The last frame | The clip ends on this view |
| `job` (a Google Doc) | The build's name, what it is, what moves and in what order, and a ready video prompt | Read it first |

The video and pictures must be attached to the message: Gemini's Drive connection returns text only, so it can't open them from Drive (first run, 2026-12-19). The video must be made with Gemini's Video tool; an ordinary chat has no way to make one.

## What to make

- **Camera:** the camera turns one third of the way around the build (120 degrees), as in the draft, starting slowly and stopping slowly. Same height and distance as the draft. No cuts, no zooms, no shake.
- **The build working:** show what the job Doc says moves, in its order. Nothing else moves.
- **Same build:** every part the draft shows, in the same place, size and count. Add nothing, remove nothing. Do not invent buttons, screens, wires or mechanisms.
- **Polished look:** real materials (matte plastic, clear water, damp soil, real leaves), soft studio light, a gentle shadow on a light wooden workbench, plain light background, sharp focus.
- **Format:** landscape 16:9, the highest quality offered (1080p if you can choose), as long as the draft or the longest you can make up to 10 seconds.
- **Leave out:** sound (the cover plays muted), text, logos, people, hands.

## Check before you hand it back

Compare your clip with the three stills. If a part changed shape, a count changed (an extra pot, a missing pump), or the camera turned the wrong way or too far, make it again with the same files and say what you fixed. At most three tries.

## Where to save it

You can't save into Drive yourself, and Gemini's share link doesn't hand the file over either (tried 2026-12-19), so the clip comes back by download. End your reply with these three things:

1. The video.
2. This line, filled in: **"Download this video, then attach it in the build chat or drop it into Drive: Maker Handoffs / [build] / from-gemini."**
3. Three short lines: what matches the draft, what you changed on purpose (only the look), and anything that came out differently.

**File format.** The download as Gemini makes it is fine: no renaming, no converting. The first one was an MP4 (H.264, 1280 x 720, 24 frames a second, 9 seconds, about 3 MB, with a sound track). Claude takes any MP4, MOV or WebM, removes the sound, and re-saves it small (about 0.4 MB) for the cover; the original goes in `from-gemini` as the record.

In the build chat, Charles says the video is done (any words) and attaches it or drops it in `from-gemini`; Claude checks it against the draft and puts it on the guide's cover.

## The carry prompt (what Charles does)

Gemini's Drive connection reads only text (Docs), not videos or pictures, and only its Video tool makes video. So the carry is three steps in one Gemini chat:

1. In Gemini, open **Tools** and pick **Video**.
2. Click **+**, choose **Drive**, open *Maker Handoffs > [build] > to-gemini*, and select `draft-clip.mp4`, `ref-1-start.png` and `ref-3-end.png`. If it won't take a video and pictures together, attach `draft-clip.mp4` alone.
3. Paste the **Video prompt** from the `job` Doc in that same folder. It carries everything this skill says, so nothing else needs reading.

## Changelog
- 0.2.2 (2026-12-19): loose ends from the first run, at Charles's ask ("Make sure you can use this file format. If you care about file format make sure its stated in the skill."): the clip comes back by download (Gemini's share link gives no file), attached in the build chat or dropped in from-gemini; any MP4, MOV or WebM is taken as is; no renaming needed. First clip on the herb garden cover 2026-12-19.
- 0.2.1 (2026-12-19): established. Charles ran the herb garden clip through Gemini's Video tool: "video done. Lock this workflow done. THis was perfect."
- 0.2.0 (2026-12-19): first run in Gemini found its Drive connection returns text only (the clip and stills came back empty) and that a plain chat has no video tool. The carry is now: Video tool, attach the clip and two stills from Drive, paste the job Doc's video prompt.
- 0.1.2 (2026-12-19): the carry prompt calls Google Drive by name and gives the exact Doc title and folder path (no Doc link: the Doc is rewritten when the skill changes, which would break a link).
- 0.1.1 (2026-12-19): Gemini finds the files in Drive itself; the carry prompt is one line with nothing to attach (Charles: "are you tell me to navigate through a repo?").
- 0.1.0 (2026-12-19): first version, written with the herb garden as the first build. Not yet run in Gemini.
