---
title: "Film-Quality Light on One Object in a Web Page - Neural Precomputed Radiance Transfer"
type: discovery-brief
mode: unattended
discovered: 2026-12-01
tools: [neural-prt]
brief_url: ""
draft: false
---
# Film-Quality Light on One Object in a Web Page - Neural Precomputed Radiance Transfer

Discovery Brief · 2026-12-01 · written unattended (no chat, no questions)

From a shared X post by akella (Yuri Artiukh): day 20, "Cocoon", of his Codevember 2026 series. A video post read from its caption only: this brief never describes what the video shows. The caption, his day-20 notes page and the repo folder name the technique: neural precomputed radiance transfer (neural PRT). The post shows off a technique, not a product, so the shelf row is for the technique. Tags: Published = from the maker's own notes or another source checked today. Assumed = our judgment. Inferred = Claude's own answer to a question it would normally ask Charles. Nothing here is tested.

**Verdict · Shelf.** Come back when: **the PC can take an overnight render-and-train job with no one at it (b01) and one test shows its 4 GB graphics card can train the networks**, and a page needs one object lit like a film; then a test run. It is free and its maker's numbers are good, but it needs a graphics card for the offline work, and the PC's is not yet set up or tested for it.

## What it is

- **The idea:** render one object thousands of times offline with a film-quality renderer, then train small neural networks to remember how that object takes light from any direction and looks from any angle. The web page then runs those small networks live, so the object looks path-traced while you turn it and move the lamps. (Published: notes; Assumed: plain-words summary)
- **His offline step:** 1,400 views at 576×576, 48 samples each, rendered in Blender Cycles with two workers on an RTX 5080, about 3 seconds a view. The networks then train overnight on the same card. (Published: notes)
- **His page:** the networks run in raw WebGPU; three.js only provides the camera and orbit controls. Light is worked out as colour × W(place, eye) × B(lamp direction), so any number of lamps costs the same as one. (Published: notes)
- **His numbers:** 5.97 MB download; a 12.3 ms frame on an M1 Max laptop at 2268×1473; 21.2 dB against the Cycles reference. (Published: notes)
- **Limits he states:** the object is learned on its own and does not move or bend; the shadows between cocoons come from simple ellipsoid shapes, not from the networks. (Published: notes)
- **Where the method comes from:** Rainer, Bousseau, Ritschel and Drettakis, "Neural Precomputed Radiance Transfer" (Computer Graphics Forum, 2022), building on Sloan and others' precomputed radiance transfer (2002). (Published: notes cite them)

## Verdict by tool

| Tool | Verdict | Come back when |
|---|---|---|
| Neural precomputed radiance transfer | Shelf | The PC can take an overnight render-and-train job with no one at it (b01) and a test shows its 4 GB graphics card can train the networks, and a page needs one object lit like a film; then a test run |

## Where it fits

- Harness steps: s06 Make on screen (a hero object in a web page). (Assumed)
- Stack parts: `kids-ed` (an Explore object you can turn and relight), `family-arcade` (a showpiece object), `b01` phone drives PC (an overnight job on the PC with no one at it) and `b11` local model server for the training. (Assumed)
- Speed runs: arch-renders, graphics quality, for a single model or detail shown in a page rather than a whole building. game-dev step 6, lighting and finishing, for one showpiece only. (Assumed)
- It would replace: nothing running. Today a hero object gets ordinary real-time light or a fixed render. (Assumed)

## What we could use it for

- **Now (Inferred):** nothing; the PC is not set up for overnight training with no one at it.
- **Later (Inferred, Tech Scout):** one film-lit object in a page that a viewer turns and relights live: a building detail rendered by Blender Cycles on the PC from a Revit FBX model for an arch-renders page, or a game character from the Meshy and Blender pipeline shown still, as a trophy on its arcade cabinet. Both wait on the PC taking an overnight render-and-train job with no one at it (b01) and on one test showing its 4 GB graphics card can train the networks; the maker used a far larger card. Left out: a cloud graphics card as the run place, since the record has rented graphics machines retired.
- **Cannot:** anything that moves or bends (characters, animated parts); whole scenes or buildings at once (it learns one object); work with no graphics card for the offline render and training. (Published for the first two in his notes; Assumed for the third)

**Use-case answers, Inferred** (unattended mode asks no one): (1) Who would use it: Claude builds the offline pipeline and the page; Charles's PC does the heavy work. (2) Which job: one object in a page that must look like a film render while people turn it and move the light. (3) Worth a test now: not until the PC can take the overnight job and its card passes a training test.

## What we checked

Read today: the saved post, akella's day-20 page and its notes page, the repo folder's README and the repo root. One built-in web search for outside work. Ground facts: the maker publishes his own measured results against Cycles; the repo has 41 stars and shows no licence file, so copying his code needs care; the method is a published research paper from 2022. This exact build is new and unproven outside his own page. Tech Scout was seated on this brief the same day and filled "Later" and `could_unlock`.

## What else does this job

- **A fixed render or turntable video from Blender Cycles:** film quality, but the viewer cannot relight it; the shelf row `blender-cycles-pc` covers it. (Assumed)
- **Ordinary real-time light in three.js** with good environment maps: what Claude does today; cheaper but plainer. (Assumed)
- **Gaussian splats** (shelf row `spark`): captured or generated objects that look real from any angle, but with the light baked in. (Assumed)

## What others are building with it

1. **akella's own Cocoon page** (posted 2026-11-26): neural PRT running live in WebGPU, measured against Cycles. Shown working: his live page and notes with numbers. https://akella.github.io/codevember-2026/20/notes.html (Published)

No other build found in one search.

## Requirements check

- **arch-renders** graphics quality: yes for one model or detail shown in a page; not for a whole building or the walk-through. Conventions, storyboard and motion pieces: not this tool's job. (Assumed)
- **game-dev** ("looks like a real game"): only for a still showpiece; its download (about 6 MB per object) is heavy for a family game. (Published for the size; Assumed for the fit)
- **family-arcade** (every family device): unknown; measured only on a strong laptop. (Published for the device; Assumed for the rest)

## Risks and cover

- **Graphics-card time:** the offline render and overnight training need a strong card. Cover: run on the PC with Cycles, after one test shows its 4 GB card can train the networks. (Assumed)
- **No licence on the repo:** cover: build from the 2022 paper and his written notes, not his code, unless he adds a licence. (Published for the missing file; Assumed for the cover)
- **Phones:** cover: measure in the test; fall back to a fixed render on weak devices. (Assumed)

## If adopted

What gets built: a pipeline from one Blender model to a relightable web object (render views, train, export, a WebGPU viewer). Dollars: $0 on the PC. His hours: leaving the PC rendering and training overnight. Proof of done: one object in a page that a viewer turns and relights, judged against a Cycles still. (Assumed)

## Test run, if we do one

- The one test problem: one detailed model, lit in a page, relit live.
- Input: one model with its materials.
- Variants worth comparing: today's real-time light; a fixed Cycles turntable; neural PRT.
- Questions only a test can settle: hours of rendering and training on the PC; download size; frame time on a phone; whether viewers see the difference.
- Run place: Charles's PC, only from a chat where a folder on it is already connected.

## Sources

- The shared X post's caption, saved by the Post Reader
- akella.github.io/codevember-2026/20 — read 2026-12-01
- akella.github.io/codevember-2026/20/notes.html — read 2026-12-01
- github.com/akella/codevember-2026 (repo root and the 20-cocoon folder README) — read 2026-12-01
