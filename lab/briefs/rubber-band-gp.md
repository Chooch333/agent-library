---
title: "Physics-Built Levels and Measured Game Feel - Rubber Band GP"
type: discovery-brief
discovered: 2026-12-04
tools: [rubber-band-gp]
brief_url: ""
draft: false
mode: unattended
---

# Physics-Built Levels and Measured Game Feel - Rubber Band GP

Discovery Brief · 2026-12-04 · unattended first look (night run)

Judged as a reference for building physics-driven, procedurally generated browser games on Three.js, the kind the family arcade makes: which of its techniques the arcade's games and the game-making steps could reuse.

Evidence marks: **Published** = from the maker's own repo and pages, or another source checked today. **Assumed** = our judgment. **Inferred** = Claude's own answer to a use-case question, given unattended. Nothing here is Tested.

## What it is

Rubber Band GP is a free, open-source browser racing game. You drop a simulated latex exercise band. Wherever it lands becomes a 3–5 km Formula 1 circuit, with bridges where the band crossed itself, hills, kerbs, gravel traps and grandstands. You then race seven computer drivers on it. *Published.*

It is one HTML file with no build step, built on three.js r147 and the browser's Web Audio API, with no other libraries. Its maker, Cameron Spears, publishes a long README. The README explains each technique and backs it with measurements from small test programs ("benches") that run under Node. *Published.*

It is not a tool to install. Its value to us is how it was made. *Assumed.* Terms used below:
- **Procedural generation**: the level is made by code from a random starting number (a "seed"), not designed by hand.
- **Deterministic**: the same seed gives exactly the same result on every device.
- **XPBD**: a way of simulating soft objects in steps that behaves the same however many steps run. *Published.*

The shared post links to Slop Outlet, a third-party site that re-lists games it "found via AI". The maker's own page and repo are the sources used here. The post's video was read from its caption only. *Published.*

## Verdict by tool

| Tool | Verdict | Come back when |
|---|---|---|
| Rubber Band GP (reference game, techniques) | Shelf | test run: one arcade game whose level comes from a seeded, physics-dropped generator, plus a headless robot-player check, built in the chat workspace |

Not Never: it is MIT-licensed, Claude can read and run all of it with no screen, and nothing about it is unsafe. *Published / Assumed.* Not more than Shelf, because nothing moves past Shelf without a test you have seen. *Assumed.*

## Where it fits

**Harness:**
- s06 (make on screen): web games already work today.
- s07 (check on screen): its benches and blind look-judging answer s07's weak spot, "grades its own work too kindly".
- b16 (one skill per tool pack): the Game Maker skill could carry these patterns.
- b17 (rubric per domain): its measured checks are a ready-made rubric for games.
- b08 (screen eyes): its fixed-shot render comparisons.

*Assumed.*

**Stack parts, by id:**
- **family-arcade**: techniques for its games. *Assumed.*
- **family-players**: shareable level links, controller, phone and keyboard controls, and lower detail on phones. *Published* (features) / *Assumed* (fit).
- **kids-ed**: a band falling under real material numbers, checked against the textbook sag of a hanging strip, is a ready-made physics explainer. *Assumed.*

**Game dev workflow backbone** (`game-dev-workflow-backbone` brief):
- Step 5 (the world): physics-generated levels.
- Steps 4 and 6 (materials, sky, lighting and finishing): the same Poly Haven route the backbone already names, carried much further.
- Step 8 (gameplay and physics): hand-written physics instead of a library.
- Step 9 (play and tune): robot players and blind look tests before the kids play.

*Assumed.*

## What we could use it for

**Now** (Inferred unless marked):
- Read its README as a pattern book for the Game Maker skill (b16). The patterns, all Published as working in this game:
  - **Seeded level codes in the address.** A code like `m-204` holds the size and seed, so a shared link gives the exact same level.
  - **Cross-device sameness.** The drop uses only add, subtract, multiply, divide and square root, with its own sine, cosine and cube root. Chrome, Safari and Node then land a band identically, bit for bit.
  - **Generate, check, retry.** If two parts of a circuit would overlap, the game takes the next variation of that seed. 150 of 180 drops raced on the first try, and the next variation fixed the rest.
  - **Seed hunts.** Drop 4,000 bands and feature the standouts: most bridges, most hairpins.
  - **Hold-to-rewind** (up to 15 s), and a ghost of your best lap saved per level in the browser.
  - **Forgiving difficulty levels.** Easier levels are measured to keep every driving style on the road. Harder ones let mistakes cost time without being hopeless.
- Copy its checking habits into how Claude finishes a game (s07, b17):
  - Robot players that drive the game's own physics headless, about 90 times faster than real time, and count spins, time off the road and stuck cars.
  - A blind look judge: a vision model shown old and new shots side by side in random order, with the key hidden, then scored with a sign test. *Published* (method) / *Inferred* (use).

**Later:** A new arcade level each day, made from a seed and driven by robot players overnight before anyone plays, that every family device opens from one short code and races another player's saved ghost on (Inferred). With the one-file explainer format already adopted, kids-ed physics explainers whose live simulation the page's own check holds against the textbook answer (Inferred). Both wait on one test showing a seed lands the same in iPhone Safari and desktop Chrome, robot players that step the physics without drawing, and ghosts kept in the arcade's own saves rather than one browser (Inferred).

**Cannot:**
- Use it as a library or kit. It is one game file, not a package. *Published.*
- Rely on it for phones as-is. The maker says phones and long sessions are "still not tested". *Published.*
- Keep shared seeds across versions. The maker states that changing the drop physics changes every track. *Published.*

## What we checked

| Fact | Finding | Mark |
|---|---|---|
| Maker | Cameron Spears (cameronspears), "product manager who ships code"; his profile also lists Claude Code skills and a tool for many AI agents working in one repo | Published |
| Age and activity | Shared Dec 2, 2026. The repo's first commit page shows 35 commits on Dec 3–4, 2026 alone (first commit date not read); no releases; no open issues. Star count not read. Stated once here: it is new and moving fast | Published |
| Licence and price | MIT, free; company use allowed. Textures and tree scans are CC0 from Poly Haven | Published |
| Runs with no screen | Clone and serve the one `index.html`; the benches (`tools/*.mjs`) need only Node; the frame-time bench drives real Chrome | Published |
| Engine | three.js r147 and Web Audio API, no other dependencies. The arcade kit is on 0.160 and the newest is 0.187 | Published |
| Physics | Band: a 170-segment Cosserat rod (a twistable ribbon) using XPBD, with real latex numbers (1.5 MPa, 920 kg/m³), checked against the exact sag of a hanging strip (within about 10%). Car: 2024 F1 figures, a tyre grip budget, three gearboxes, rain and aquaplaning; braking within 2% of Brembo's published stops | Published |
| Level pipeline | Hang and drop → trace → lay out as straights and arcs → read curvature for corners, kerbs and grid → hills and bridges (ramps ≤ 18%) → racing line learned by trial and error against lap time → dress in one of six settings | Published |
| Look | Preetham sky from the three.js examples, photo-scanned ground textures, trees as "impostor" cards baked in Blender from scans (real 3D close up), a per-circuit sky-light bake, temporal anti-aliasing, motion blur, AMD's FSR sharpening. 60 fps on a MacBook Air M4; phones get half the trees and a smaller shadow map | Published |
| Characters | The car is built in code from rulebook sizes (off by 0.1%, against 55% for the downloaded model it replaced). Crowds are "block people" built in code that watch and cheer, replacing photo-real figures a play tester called scary | Published |
| Sound | No recordings. The engine is synthesised live; distance, Doppler and echoes come from geometry | Published |
| Download | Textures 4 MB, tree atlas 4.5 MB, near-tree models 1.1 MB, plus the HTML (size not read) | Published |
| Tech Scout | Seated by the night session (full mode); filled "Later" and the shelf row's could_unlock | — |

## What else does this job

- **Godot** (shelf, `game-dev-workflow-backbone`): a full engine with built-in physics. Basic graphics only in a browser. *Published* (lab record).
- **Rapier, cannon-es, Bullet**: physics libraries that plug into Three.js. Rapier ran the arcade's earlier browser racer (lab audit `gaming-lab-2026-11`). *Published.*
- **What Claude does today:** the Game Maker skill writes Three.js 0.160 games on the arcade kit with hand-coded gravity and bounce, and judges its own look. The lab audit records Claude rating its own result about Medium on a kid's chart. The arcade already has a robot player, a robot live check and one game whose levels come from a seed, so what is new here is fairness counts from robot drivers and generate, check, retry. *Published* (lab audit).

## What others are building with it

Nobody outside the maker has built on this game yet. Nearest: Three.js joined to a physics engine in browser racers, from people who built them:
1. **M / DRIVE**, by @shxwat on the three.js forum, 2026-10-30: Three.js with Rapier raycast vehicles, postprocessing, glTF cars and AI rivals. Live and playable at a public link, with screenshots. https://discourse.threejs.org/t/m-drive-a-three-js-arcade-racer-with-rapier-physics-nitro-and-cinematic-stunts/96147 *Published.*
2. **Speedmaxxing**, by @P3RPL3XITY, 2026-11-01: plain Three.js with cannon-es used only when a crash happens. Also a replay kept in an 11-second ring buffer and filmed on the device with MediaRecorder, and live two-player over Supabase realtime. Runs on phones. Live and playable. https://discourse.threejs.org/t/speedmaxxing-a-three-js-racer-on-dubai-s-sheikh-zayed-road-with-cannon-es-crashes-and-an-fpv-replay-director/96230 *Published.*
3. **Awards Racing**, by @uxblonde, 2026-09-17: three.js with the Bullet engine compiled to WebAssembly. Pooled physics clutter streamed in cells, soft-body drivers with no skeleton, WebGL2 and WebGPU, touch and portrait phone controls. Live demo and gameplay video. https://discourse.threejs.org/t/awards-racing-three-js-bullet/94423 *Published.*

## Requirements check

**family-arcade** (one-shot game, kids play and give feedback, Launch, saves on every device, 3D characters, phone-playable):
- Shareable, identical levels on every family device: **yes in concept**, because of the seed-in-the-link and safe-math pattern. *Published* (pattern) / *Assumed* (fit).
- Phone-playable: **path exists, not proven**. It has phone buttons and lower phone detail, but the maker has not tested phones, and the download is around 10 MB. *Published / Assumed.*
- Saves: **partly**. It saves best laps and ghosts in the browser only; the arcade's own saves would carry over. *Published / Assumed.*
- Kids' feedback rounds: **yes, as a pre-check**. Robot players catch broken or unfair levels before the kids play. *Assumed.*

**game-dev** ("looks like a real game"):
- **Yes as a method.** It measures every look change with fixed shots and a blind judge. It also reports what did not help (a photographed sky, procedural wear on CLIP) and that the car model was the biggest giveaway. Those lessons apply directly to the backbone's steps 4–6. *Published / Assumed.*

**arch-renders:** not this tool's job. Its colour-chart and path-tracer lighting checks are worth remembering for render work. *Assumed.*

## Risks and cover

- **Fast-moving repo** (dozens of commits a day): pin one commit before copying anything. *Published / Assumed.*
- **Robot checks as a gate**: fairness counts could veto a wild level a kid wants. Cover: the counts advise, never block a kid's own level. *Assumed.*
- **Older three.js (r147)**: some code needs porting to the newest Three.js (0.187) for new games. The maker had to work around r147 drawing every instanced tile. Cover: lift patterns first, code second. *Published / Assumed.*
- **Download weight on phones**: scanned textures and tree atlases total about 10 MB. Cover: code-built scenery, or the game's own phone tier. *Published / Assumed.*
- **Determinism is fragile**: a change to the physics changes every saved level. Cover: put a version in the level code. *Published / Assumed.*
- **Third-party re-host**: Slop Outlet is not the maker's site. Cover: read and play from the maker's GitHub page. *Published.*

## If adopted

- **What gets built:**
  - A techniques section in the Game Maker skill: seeded level codes, safe cross-device math, generate–check–retry, rewind and ghost, forgiving difficulty levels.
  - A small headless robot-player check and a blind look check for arcade games.
- **Dollars:** $0.
- **Your hours:** reacting to one test game and its numbers.
- **Proof of done:**
  - Two family devices open the same level link and get the same level.
  - The robot check reports its numbers before the kids play.
  - The blind judge's pick matches the kids'.

All *Assumed.*

## Test run, if we do one

- **Test problem:** one small arcade game whose level is built from a dropped physics object (or a seeded generator), shared by link, and checked by robot players before anyone plays.
- **Input:** the repo at a pinned commit; the arcade kit on Three.js 0.160.
- **Variants:**
  - (A) Claude builds from the README's description only.
  - (B) Claude reads `index.html` and lifts code.
  - (C) Variant B with Rapier for the physics instead of hand-written physics.
- **Questions only a test can settle:**
  - Does one seed give the same level in iPhone Safari and desktop Chrome?
  - What frame rate on a family phone?
  - Does the robot check catch an unplayable level that a quick look misses?
  - Does the blind look judge agree with the kids?
  - How large does the single file get?
- **Run place:** the chat workspace (headless Node and Chrome for the build and benches). The phone check is played on family devices afterwards.

## Sources

- https://x.com/slopoutletstore/status/2128160720428605894 (caption only)
- https://slopoutlet.com/g/rubber-band-gp
- https://github.com/cameronspears
- https://github.com/cameronspears/rubber-band-gp (README, licence, project layout) · https://github.com/cameronspears/rubber-band-gp/issues · https://github.com/cameronspears/rubber-band-gp/commits/main/
- https://discourse.threejs.org/t/m-drive-a-three-js-arcade-racer-with-rapier-physics-nitro-and-cinematic-stunts/96147 · https://discourse.threejs.org/t/speedmaxxing-a-three-js-racer-on-dubai-s-sheikh-zayed-road-with-cannon-es-crashes-and-an-fpv-replay-director/96230 · https://discourse.threejs.org/t/awards-racing-three-js-bullet/94423
- agent-library `lab/briefs/game-dev-workflow-backbone.md`, `lab/audits/gaming-lab-2026-11.md`, `lab/speed-run.md`; cbrain `docs/advisor/stack-briefing.md` and `concepts/harness-map.md` (read 2026-12-04)
