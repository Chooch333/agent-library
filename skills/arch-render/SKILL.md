---
name: arch-render
version: 0.3.5
status: active
triggers: ["Renders:"]
dependencies: [arch-massing, pascal-editor]
owner: Charles
updated: 2026-12-27
requires: [references/thread-checkin.md, references/browser-use.md]
wiring:
  runs: chat
  starts: "\"Renders:\" at the start of a message, in any chat, mid-chat included"
  runs_in: claude-chat
  reads: [what Charles drops in (DWG, plan-set PDF, Revit FBX, survey, site photos, an existing job's front door), the job's HANDOFF.md (FAW jobs: Chooch333/faw-renders jobs/<slug>/), cbrain workflows.conventions (cameras, look), asset kit, Chooch333/arch-renders pipeline/]
  writes: [the job's folder in Chooch333/faw-renders (FAW jobs) or Chooch333/arch-renders jobs/ (personal jobs)]
  stack: [total-harness]
  origin: yours
  label: Arch renders
---

# Arch renders

Makes still images of buildings and sites for Charles: design options on an existing site, a new building from drawings, or a new building on a real site. One workflow, six slots walked in order. At each slot this skill picks the part (or parts) that fit what Charles dropped in and what he asked for, says which and why in one line, and asks only what the files can't answer. No route through the slots is fixed in advance: parts are picked per job and may be combined (Charles, 2026-12-07: "I don't like committing to 3 paths… I do like the slots though"; slots locked the same day).

## Trigger
`Renders:` at the start of a message, in any chat, mid-chat included, with a job's files or a link, or the name of an existing job. Mentioning renders without it loads nothing.

## How the walk works
1. **Read what came in and the direction.** Charles drops material and gives direction together; more direction can come at any slot. Read every file before asking anything. Never ask for another file format (a DWG is read directly).
2. **At each slot, pick the part(s).** Say which and why in one line ("Slot 2: photo-matched site, because a survey and twelve site photos came in and the ask is options on the existing plaza"). Parts may be combined across what used to be separate routes (for example photo skins on a model from drawings).
3. **Ask only what the files can't answer**, in one turn: FAW or personal job; options or not; which views matter; and any input a picked part needs that didn't come (e.g. no survey: ask for one, or place the building by the photo alone, marked assumed). Never ask something a file or the message already answers.
4. **Close calls go to the expert.** When a slot's choice is close, seat the architectural visualization expert (AGENT.md, experts rule). The expert is the judgment; this skill is the house.
5. **Write as you go.** Every fix and finding goes into the job's `HANDOFF.md` the same turn. Every number is marked verified (with its source) or assumed.

## The six slots

### 1 Brief in
Charles drops material and gives direction together. More direction can come at any slot.

| Part | Use it when | Page |
|---|---|---|
| `read-dwg` | A DWG came in. Read it directly; never ask for another format, never use its preview image | [parts/read-dwg.md](parts/read-dwg.md) |
| `read-plan-set` | A plan-set PDF came in (arch-massing's takeoff reader) | [parts/read-plan-set.md](parts/read-plan-set.md) |
| `read-revit` | A Revit FBX came in | [parts/read-revit.md](parts/read-revit.md) |
| `read-site-photos` | A survey and site photos came in (existing site) | [parts/read-site-photos.md](parts/read-site-photos.md) |

### 2 Base
First output, then feedback rounds until the site or building is locked (a frozen lock). The feedback loop lives inside this slot. Draft camera views may start here.

| Part | Use it when | Page |
|---|---|---|
| `photo-matched-site` | The base is an existing site: survey sets shape, photos set look (uses `photo-solved-views`) | [parts/photo-matched-site.md](parts/photo-matched-site.md) |
| `model-from-drawings` | The base is a new building from a plan set: Pascal on Charles's PC, library materials | [parts/model-from-drawings.md](parts/model-from-drawings.md) |
| `revit-model` | The base is a building from a Revit FBX, used as-is with library materials | [parts/revit-model.md](parts/revit-model.md) |

### 3 Options
Optional. Each option starts from the locked base and must match the base renders before any change. Options may bring their own camera views.

| Part | Use it when | Page |
|---|---|---|
| `option-folders` | Design options on a locked base: one folder, script, notes file and chat per option | [parts/option-folders.md](parts/option-folders.md) |
| `building-into-site` | *Inferred · untested.* A new building (from drawings or FBX) placed into a surveyed site by CAD fit on fixed points | [parts/building-into-site.md](parts/building-into-site.md) |

### 4 Lock cameras
A view gets the next Camera View number when first rendered (marked draft). Until slot 4 settles it, the chat may adjust a draft view and logs it in `change_log`; a dropped draft's number is retired, never reused. The base lock freezes the views its renders used; slot 4 settles the drafts. At least one view is shared across every option so they compare side by side. Only Charles redefines a settled (non-draft) view. Cameras stay level and frame with lens shift.

| Part | Use it when | Page |
|---|---|---|
| `standard-views` | No reference photo to match: aerial, street and entry from the workflow's conventions | [parts/standard-views.md](parts/standard-views.md) |
| `photo-solved-views` | A view must match a site photo: lens and position solved from the photo (also used in slot 2) | [parts/photo-solved-views.md](parts/photo-solved-views.md) |

### 5 Render
Stills. Small fast rounds, full size at the end; Camera View 1 approved first.

| Part | Use it when | Page |
|---|---|---|
| `cycles-stills` | Every job today: Blender Cycles in the cloud workspace | [parts/cycles-stills.md](parts/cycles-stills.md) |

### 6 Post-production
The fixed last slot, used as needed. **Charles does it by hand for now**; the walk ends with the approved renders filed in `options/<n>/renders/` for him. One tool per job, the same ask every time, one image per render; the finished image is filed beside its render. Claude-run automation is noted on the part page, not built.

| Part | Use it when | Page |
|---|---|---|
| `finish-chatgpt` | Charles's hand finish in ChatGPT or Gemini; automation noted only | [parts/finish-chatgpt.md](parts/finish-chatgpt.md) |

**Swap rule.** Gemini or Claude takes the slot only after a side-by-side on the same approved renders, at least one per Camera View, with the same ask; both results pass the overlay check; Charles picks by eye. The tool then stays fixed for the whole job.

## Stops
Each reaches Charles in the chat; nothing waits silently.
- A refused DWG reader install (retry once, then one line asking him to approve it in that chat).
- Base lock (end of slot 2).
- A design flag from an option (slot 3).
- Camera lock (slot 4).
- Camera View 1 approval (slot 5).
- Approved renders filed and handed to Charles for his finish pass (slot 6 is his step).
- Any paid image route: a money stop, with its monthly cost.

## Rules
- **Shape from measured sources, look from photos and AI.** Survey, CAD, plan sets and Revit models set every position and height; photos and AI images set only the look. Where an image and the survey disagree, the survey wins unless Charles says otherwise. Never measure geometry off an AI-cleaned photo.
- **Every number is marked** verified (sheet, survey or photo named) or assumed. Every site item not on the drawings is listed as assumed.
- **One front door per job** (`HANDOFF.md`), read first by every chat on the job; a fix or learning is written there the same turn.
- **A job's own site rules** (what is shown, removed or never modelled on that site) stay in its front door, never in this skill.
- **Site photos cleaned by Charles by hand** (for example in ChatGPT) stay his step, outside this workflow. The permission to send FAW work out covers finished renders for slot 6 only (Charles, 2026-12-04).
- **Post-production is Charles's step, by hand, for now** (Charles, 2026-12-08). Claude does not run it; the walk hands him the approved renders, filed. Automating it is noted in `parts/finish-chatgpt.md`, not built, until he chooses to. ChatGPT and Gemini keep their own GitHub access to the job homes, faw-renders included (Charles: not locked out). Never through cbrain. Each finished image is labelled "Inferred · finish pass by <tool>".
- **Overlay check** (slot 6, when Charles asks for it, and on every Claude-run finish once automated): a fresh checker agent, never the maker. Size and aspect first: a reframed or stretched result fails; never rescale to fit. Then the render's edges (or id pass) over the finished image; count risers, piers, wall tops and openings in both, and confirm signs and lettering are unchanged. It flags; it never passes on its own.
- **No client names, site names, dimensions or sheets in agent-library** or any public place. Client files stay in the job's home.
- **Stop rule:** three failed tries at the same check means stop, write down what was tried, and report. Never relax a check to pass.

## Job layout
Every job, FAW or personal:
```
jobs/<slug>/
  HANDOFF.md        front door; opens with a table of contents
  cad/              drawings (one that stays on Drive: its file and revision, not a copy)
  source-images/    site photos, survey, Charles's cleaned images
  model/            the model and its build scripts
  cameras/          camera-view-<n>.json + change log
  base/             the locked base renders
  options/<n>/      script, OPTION.md, renders/ (each render beside its finished version)
```

## Homes
- **FAW jobs:** private `Chooch333/faw-renders`, `jobs/<slug>/`.
- **Personal jobs:** `Chooch333/arch-renders`, `jobs/<slug>/`.
- **Method code:** once, in `Chooch333/arch-renders` `pipeline/` (`existing-site/`, `pascal/`, `revit-intake/`), called at a pinned commit named in the job's `HANDOFF.md`.
- **Branches:** one live branch per job; frozen `<slug>/base-vN` branches are the locks (tag pushes are blocked).
- FAW jobs never use arch-renders' `lab-run` workflow (it commits into the personal repo).
- The card: the cbrain `workflows` row `arch-renders` lists this walk's steps and stops on the Workflows tab. A change to either here changes the row in the same edit. Its three past jobs, from the retired screen route, are a read-only record; every job starts here.

## Worked example: the first plaza job
Design options on an existing campus plaza (an FAW job, 2026-11). Its front door: `Chooch333/faw-renders`, `main`, `jobs/campus-plaza/HANDOFF.md` (moved from arch-renders with full history on 2026-12-08; old branches are its `campus-plaza/*` branches, old→new map in the front door). Start a chat on it with `Renders: campus plaza`.

| Slot | Part it used |
|---|---|
| 1 Brief in | `read-site-photos` (survey + site photos), later `read-dwg` (option DWGs) |
| 2 Base | `photo-matched-site` with `photo-solved-views`, locked four times |
| 3 Options | `option-folders` (one branch per option then, now `campus-plaza/archive/option-*`; folders on `main` since the move) |
| 4 Lock cameras | `photo-solved-views` for the matched images, then two numbered Camera Views shared across options |
| 5 Render | `cycles-stills` (the job's own render script) |
| 6 Post-production | by Charles, by hand in ChatGPT; stays his step (2026-12-08) |

## Progress tracking
Follows `references/thread-checkin.md` (naming convention and when to check in).
- kind: job
- build: the job's plain name + "renders", e.g. "Sample duplex renders"
- Opens when: the walk reaches its first stop (see Stops)
- Checks in: at each stop (thread_key "job:arch-render-<job slug>"; next_step says what Charles should look at or decide)
- Closes when: nothing on it waits on Charles (`close_thread`, closed_how "nothing left for you"; Closing out in `references/thread-checkin.md`)

## Changelog
- **0.3.5** (2026-12-27): the screen route is gone: its runner skill, the card's Start form and the code behind them were deleted, so this walk is the one way in. The lines about screen jobs and the runner's use of `cycles-stills` came out (here and in three part pages); the card's row now lists this walk's steps and stops. BB-2026-12-22-retire-render-runner; Charles's yes 2026-12-22 (CB-998).
- **0.3.4** (2026-12-22): the dead dependency on a skill that never existed and on the retired runner is gone. The card's Start form and runner go together in one night build. Stack assessment, Charles's yes 2026-12-22 (CB-998).
- 0.3.3 (2026-12-08) — Plaza move and manual finish (build "Arch renders: move the plaza job into the FAW home"; Charles 2026-12-08, TH-710): the worked example's front door is now `faw-renders` `jobs/campus-plaza/HANDOFF.md`; slot 6 is Charles's step by hand, Claude-run automation noted only; ChatGPT and Gemini keep their GitHub access to faw-renders (0.3.1–0.3.2's "never ask them to read or write faw-renders" withdrawn); the slot 6 stop is now the hand-off of approved renders; the overlay check runs when Charles asks, and on every Claude-run finish once automated.
- 0.3.2 (2026-12-08) — night seat revision, round two (BB-2026-12-07-render-kit; seats c-stack, arch-visualization): `finish-chatgpt` route B now says never ask ChatGPT or Gemini to read or write faw-renders, since they reach GitHub through the same open GitHub MCP address as the chats; `read-dwg` step 4 runs `cad_frame.py` with `--origin`, `--rot` and `--shift` (or `to_model`) and records all three in HANDOFF.md; "Only Charles redefines a settled (non-draft) view" here (slot 4) and in `standard-views`; AGENT.md's `Renders:` row names this version.
- 0.3.1 (2026-12-08) — night seat revision (BB-2026-12-07-render-kit; seats c-stack, arch-visualization): `finish-chatgpt` route B is for personal jobs only, FAW jobs use route A and no outside AI's GitHub connection is given faw-renders; the overlay check also confirms signs and lettering are unchanged (here and in `finish-chatgpt`); How the walk works also asks for any input a picked part needs that didn't come; draft Camera Views may be adjusted until slot 4 settles them, logged in `change_log`, and a dropped draft's number is retired (here and in `standard-views`); the fit threshold in `read-dwg` and `building-into-site` is marked assumed with its source; `photo-solved-views` says render_view's stretch FLAG goes in HANDOFF.md.
- 0.3.0 (2026-12-08) — The workflow's house (BB-2026-12-07-render-kit; Charles, decisions TH-681 and TH-682): `Renders:` trigger, `runs: chat`, `status: active`. This page is the six-slot walk; each part has its own page in `parts/` with the same seven headings and a proof mark. No fixed routes through the slots. Where 0.2.6's sections went: Route (settled), Asset kit, Materials, Geometry detail, Site, Render settings, Checks before Charles sees a still, Known open flaws, Animation, The Pascal GLB route, Fix rules, Gotchas → `parts/cycles-stills.md` (unchanged in substance); Cameras → `parts/cycles-stills.md` and `parts/standard-views.md`; the Pascal GLB route's model source → also `parts/model-from-drawings.md`, the Revit line → also `parts/revit-model.md`; AI finish pass → `parts/finish-chatgpt.md` (the fixed ask and overlay check added); Stop rule → Rules here and in `parts/cycles-stills.md`; Progress tracking → here (opens at the first stop, thread_key by job slug). Rules restored from the brief's first revision: shape vs look, verified vs assumed, one front door, job rules stay in the job, Charles's photo cleanup outside the kit, job layout, homes.
- 0.2.6 (2026-12-04) — AI finish pass: FAW client renders may be sent (Charles, decision EB-560).
- 0.2.5 (2026-11-24) — New section "AI finish pass" (draft): the steps moved here from `references/browser-use.md`, which is navigation rules only (Charles, 2026-11-24).
- 0.2.4 (2026-11-24) — Requires `references/browser-use.md`. The AI finish pass line now points there (Claude drives ChatGPT or Gemini in Chrome; free on his subscriptions; draft until first real run); the old "money stop" wording was about a paid route, not his rule. Charles's decision in a Stack Work chat, 2026-11-24.
- 0.2.3 (2026-11-10) — Build 78 (BB-2026-11-09-closing-out): the card finish no longer waits on Charles clicking Done; it closes itself once nothing on it waits on him (references/thread-checkin.md 0.4.0, Closing out).
- 0.2.2 (2026-10-27) — Revit models render with `pipeline/revit-intake/render_revit.py`; `render.py` stays the Pascal/PDF renderer (Build 53).
- 0.2.1 (2026-10-23) — Progress tracking section. Per BB-2026-10-21-next-steps-panel.
- 0.2.0 (2026-10-12) — Build 35 night run: Pascal GLB route, signature mapping, conventions as data, preview/id-pass/still modes, times, the four fix rules, the inspect.py gotcha. Draft until Build 35.1 renders by script.
- 0.1.0 — First version, from the 2026-10-10 render lab (Total Harness chat).
