---
title: "Game Dev Workflow Backbone - Godot, Hunyuan3D, Spark, World Labs Marble"
type: rd-report
brief: game-dev-workflow-backbone
reviewed: 2026-12-08
test_date: 2026-12-08
test_completed: 2026-12-08
status: draft
tools: [godot, hunyuan3d, spark, world-labs-marble]
report_url: ""
clips: []
clips_home: "Private project files, lab-outputs/game-dev-backbone-four-tools/ (Spark test scene, Node packing script, bundle size breakdown, results.json; not in this repo)"
draft: true
---
# Game Dev Workflow Backbone

## Spark 2.4.0 · Godot 4.7.2 · Hunyuan3D 2.1 · World Labs Marble 1.1

**Test problem:** Study which of the four backbone tools can be built and run by Claude today for the arcade's "looks like a real game" step, and what each costs in download size, hardware and money.

**Test date:** 2026-12-08

**Test completion date:** 2026-12-08

**Rev history:**

0.  **2026-12-08** First report, unattended catch-up

**Report status:** Draft

Evidence key: Tested (we ran it and measured it), Published (from the maker's own documentation), Assumed (our judgment, not yet checked).

## 01 Tech description

The brief names four tools for steps 2 to 8 of the game dev workflow:

- **Spark** shows **Gaussian splat** worlds (a 3D picture made of millions of soft coloured dots) inside an ordinary three.js web page, mixed with normal 3D objects. Free, MIT licence, made by World Labs, version 2.4.0 on npm (Published). It needs three.js r180 or newer (Published; Tested below).
- **Godot** is a free, open-source game engine (MIT licence) with physics, character animation blending and a level editor. Latest stable 4.7.2; 4.8 is at its second release candidate (4 December 2026) (Published). Its web export uses only the basic "Compatibility" graphics (Published).
- **Hunyuan3D 2.1** is Tencent's picture-to-3D model maker: a shape model (3.3 billion settings) and a surface-paint model that makes realistic materials. Code and model files are free to download under Tencent's own community licence (Published).
- **World Labs Marble** turns text or a picture into a walkable 3D world (splats plus a plain "collider" shape for walking on), version 1.1 (Published). **World Labs will shut Marble down on 8 January 2027.** Plan changes and credit purchases end today, 8 December 2026; the Marble API stops on 8 January; world files stay at their links until 28 February 2027, then are deleted (Published: World Labs billing page; Radiance Fields, 20 November 2026). Its replacement is **Atlas**, a separate World Labs product with its own accounts and API that outputs splats, which World Labs points to Spark for viewing (Published).

Spark's npm package is new in its 2.x line and moves monthly; that is said once here.

### How it runs

- **Spark:** in the player's browser on WebGL2, inside the arcade's three.js page. $0. Claude controls it by writing the page code; built in this workspace in under a second (Tested).
- **Godot:** an installed editor on a computer, or run without a screen (`--headless`) for imports and exports; the result plays in a browser. $0 (Published). This workspace could not download it today (Tested, see 03); an earlier lab copy built on 2026-11-21 is in the arcade repo (Published: arcade lab record).
- **Hunyuan3D 2.1:** Python and PyTorch on an NVIDIA graphics card: 10 GB of graphics memory for the shape, 21 GB for the paint, 29 GB for both in one run, with a low-memory mode (Published). $0 for the software; a graphics card or a rented one by the hour (Assumed).
- **Marble:** a website and paid API, now closing (Published). Atlas is priced in credits: a draft run $0.50, a full run $5 (Published, third-party news report).

## 02 Findings

Only Spark could be run here, and it works: a three.js 0.187 page with a plain 3D object standing on a 50,000-dot splat hill installed in 3.3 s and built in 0.7 s. The cost is size: Spark adds **2.7 MB** of code before compression (about 1.1 MB zipped with three.js), heavier than a whole Waddle Out today. On the arcade's current three.js 0.160 it fails: npm refuses the install, and if forced, Spark calls a three.js part (`Timer`) that 0.160 does not have, so it would stop at start-up. Godot's web export from the earlier lab copy is **10 MB zipped**, nearly all of it the engine. Hunyuan3D's full shape-and-paint run needs **29 GB** of graphics memory, more than most home graphics cards hold, so it needs the low-memory mode or a rented card. The big news is Marble: it closes on 8 January 2027, so the brief's plan (judge worlds on Marble's free plan, then pay for exports) can no longer happen. Spark keeps its value, because World Labs' replacement, Atlas, outputs splats that Spark 2.4.0 reads. Verdicts stay **Shelf** for all four; Marble's row needs a lead decision (see 04).

**+2.7 MB** · Spark's code in a built page, before compression; 1.1 MB zipped with three.js (Tested)

**10 MB** · the earlier Godot 4.7.2 web export, zipped (39.5 MB raw engine file) (Tested: measured today)

**29 GB** · graphics memory for a full Hunyuan3D 2.1 run (Published)

### Inputs the workflow must supply

- The arcade kit moved to three.js r180 or newer before any splat world (Tested).
- A splat world file (`.spz`, `.ply` or similar) from a source that still exists: Atlas, a phone capture app, or an open world generator (Assumed).
- For Hunyuan3D: a graphics card with enough memory, or a rented one, and the boys' drawing as a clean picture (Published / Assumed).
- For Godot: the engine and its export templates on a computer that can download them (Tested that this workspace can't).

### Harness the Total Harness project needs to build

- The second game kit on three.js 0.187 with Spark loaded only by games that use a splat world, so other games stay small (Assumed).
- A world-source step that names Atlas (or another splat source) in place of Marble (Assumed).
- A run place for Hunyuan3D: the home PC's graphics card or a rented one, with the low-memory mode as the default (Assumed).

## 03 Experiment parameters

We built a tiny three.js page with Spark at today's versions, tried the same page on the arcade's three.js 0.160, packed a splat world in Node, measured the arcade's existing Godot export, and re-checked versions, prices and licences at the source.

**Test input:** a made-up hill of 50,000 green splats (seeded, so repeatable) and one blue box standing in for a character (Tested).

**The test:** install `three@0.187.0` and `@sparkjsdev/spark@2.4.0` from npm into an empty folder, bundle the page with esbuild, record size by part; repeat with `three@0.160.0`; import Spark in Node and pack the 50,000 splats on the processor.

**Capabilities tested:** installing and bundling Spark; mixing a normal three.js object and a splat object in one scene (build only); building a splat world in code; version needs.

**Capabilities not tested:**

- Drawing the scene and its frame rate, because this workspace has no browser and could not download one (its network allows npm and a few code hosts only).
- Godot itself, because godotengine.org and GitHub release downloads are refused by this workspace's network rules.
- Hunyuan3D, because it needs an NVIDIA graphics card (none here) and Hugging Face model downloads are refused here.
- Marble and Atlas, because both need an account; Marble is also closing.

**Output:** a built page bundle and its size breakdown; packing times; Godot export file sizes.

**Settings:** esbuild 0.28.2, minified ES module; Node 22.

**Machines and versions:** this cloud workspace (4 processor cores, no graphics card), Node 22.23.5 (Tested).

**What we measured:**

- **Install time:** npm install of three.js and Spark.
- **Build time and size:** bundle bytes by part, and zipped size.
- **Packing time:** Spark building 50,000 splats on the processor.
- **Version fit:** whether Spark installs and starts on three.js 0.160.

**Side checks:** the Godot export from the 2026-11-21 lab copy passed the arcade's robot check on 2026-11-22 (player saves, controls, no errors) (Published: arcade test record).

**Saved test files:** private project files, `lab-outputs/game-dev-backbone-four-tools/`: `spark_scene_main.js`, `spark_pack_node.mjs`, `spark_bundle_meta.json`, `results.json`.

## 04 Results by test environment

### Spark in the cloud workspace (three.js 0.187, Node and bundler)

Spark 2.4.0 · three.js 0.187.0 · **Verdict: Shelf**

- **Install:** 3.3 s for three.js and Spark (Tested)
- **Build:** 0.7 s; 3.24 MB minified, 1.08 MB zipped; Spark 2.70 MB, three.js 0.54 MB, our scene 0.7 KB (Tested)
- **Packing:** 50,000 splats in 76 ms on the processor; 16 bytes a splat in memory (Tested)
- **On three.js 0.160:** npm refuses (Spark asks for 0.180 or newer); forced, it bundles, but `THREE.Timer` is missing in 0.160 and Spark's renderer creates one at start-up (Tested)
- **Cost:** \$0
- **Quality:** not seen; no browser here.
- **Verdict note:** Works on today's three.js and reads World Labs' current splat files; come back when the second game kit on three.js 0.187 is being built and a splat world source is chosen.

### Godot (desk, plus the earlier lab export measured)

Godot 4.7.2 · web Compatibility graphics · not run today · **Verdict: Shelf**

- **Result:** not run; the download is refused here (Tested).
- **Earlier export, measured today:** engine file 39.5 MB raw, 10.1 MB zipped; game data 1.4 MB; start-up script 68 KB zipped (Tested)
- **Cost:** \$0 (Published)
- **Verdict note:** About ten times the download of a three.js game for basic web graphics. Come back after the backbone walk, if the browser kit can't reach the look.

### Hunyuan3D 2.1 (desk review)

Hunyuan3D 2.1 · not run · **Verdict: Shelf**

- **Result:** not run; no graphics card here and its model host is refused (Tested).
- **Needs:** 29 GB graphics memory for a full run, 10 GB shape only; Python 3.10, PyTorch 2.5.1 with CUDA 12.4 (Published)
- **Licence (read today):** Tencent Hunyuan 3D 2.1 Community Licence. Not licensed in the European Union, the United Kingdom or South Korea; a separate licence above 1 million monthly users; its outputs may not be used to improve other AI models (Published).
- **Cost:** \$0 software; graphics card time (Assumed)
- **Verdict note:** Licence fits family use; the graphics memory is the catch. Come back for a side-by-side with Meshy on the home PC's card in low-memory mode, or a rented card.

### World Labs Marble (desk review)

Marble 1.1 · not run · **Verdict: Shelf (the lead should decide on Never)**

- **Result:** not run; needs an account (Tested that its sites are refused here).
- **Status:** closing 8 January 2027; no plan changes or credit purchases from today; API off on 8 January (Published).
- **Cost:** Standard \$20 and Pro \$35 a month until plans end (Published)
- **Verdict note:** The brief's test (judge the look on the free plan, then a paid export) can no longer happen. Under the lab's verdict rule, "the maker is closing it" is a hard fact about the tech, so this row looks like Never, coming back if World Labs' Atlas gets its own look. Kept at Shelf here because no test changed it.

No comparison image: nothing was drawn in this workspace.

## 05 Use cases

### Now

- None running. Spark is ready to try as soon as a game kit is on three.js 0.187 (Tested).

### Later

- Splat worlds (from Atlas or a phone capture) as backdrops in arcade games, with the action kept close to the detailed area (Assumed).
- Hunyuan3D for props and figures at no credit cost, on a large graphics card (Assumed).
- Godot if the browser kit can't carry animation blending and physics (Assumed).

### Cannot

- Spark on the arcade's current three.js 0.160 (Tested).
- Marble after 8 January 2027 (Published).
- Hunyuan3D's full run on a graphics card under 29 GB without the low-memory mode (Published).
- Godot's full graphics in a browser (Published).

## 06 Requirements check (game-dev speed run)

| Requirement            | Answer      | Path |
|------------------------|-------------|------|
| Looks like a real game | **Unknown** | Nothing drawn here; the backbone walk on the home desktop decides (Assumed). |
| Every family device    | **Partly**  | Spark targets WebGL2 phones (Published); Godot web runs where WebGL2 does (Published); neither timed on a phone. |
| Small downloads        | **No, as is** | Spark +1.1 MB zipped with three.js before any world file; Godot 10 MB zipped (Tested). Load them only in games that need them. |

## 07 Risks and cover

- **Marble closing.** Cover: plan around Atlas or another splat source; anything made in Marble must be downloaded before 8 January 2027 (Published).
- **Spark's size.** Cover: load Spark only in games that use a splat world (Assumed).
- **Hunyuan3D licence.** Its outputs may not train other AI models, and it is not licensed in the EU, UK or South Korea. Cover: family use in the US only (Published / Assumed).
- **Fast-moving versions** (Spark monthly, Godot 4.8 near). Cover: pin versions in the kit (Assumed).

## 08 If adopted

- **What gets built:** the second game kit on three.js 0.187 with Spark as an option, a world-source step naming Atlas, and a Hunyuan3D run place.
- **Dollars:** \$0 for Spark, Godot and Hunyuan3D software; Atlas credits (\$0.50 to \$5 a run) only on your yes; graphics card time if rented (Published / Assumed).
- **Your hours:** the backbone walk, then reacting at its stops (Assumed).
- **Proof of done:** one arcade game with a splat backdrop that loads on a phone in a few seconds and plays smoothly (Assumed).

------------------------------------------------------------------------

## 09 Sources

- Discovery Brief: Game Dev Workflow Backbone - Godot, World Labs Marble, Spark, Hunyuan3D (game-dev-workflow-backbone), 2026-11-20.
- npm registry: `@sparkjsdev/spark` 2.4.0 (peer three >=0.180.0, MIT), `three` 0.187.0, read 2026-12-08.
- [Spark](https://github.com/sparkjsdev/spark) README, shipped in the npm package, read 2026-12-08.
- [World Labs: Marble account and billing](https://docs.worldlabs.ai/marble/support/account-billing), read 2026-12-08.
- [Radiance Fields: World Labs will discontinue Marble on January 8, 2027](https://radiancefields.com/world-labs-will-discontinue-marble-on-january-8-2027), 2026-11-20.
- [World Labs: Atlas](https://worldlabs.ai/blog/atlas) and [Radiance Fields: Atlas opens to everyone](https://radiancefields.com/world-labs-opens-atlas-world-model-to-everyone), 2026-11-13.
- [Godot 4.7](https://godotengine.org/releases/4.7/) and [Godot 4.8 RC 2](https://godotengine.org/article/release-candidate-godot-4-8-rc-2/), read 2026-12-08.
- [Hunyuan3D 2.1 README](https://github.com/Tencent-Hunyuan/Hunyuan3D-2.1) (graphics memory, versions) and its licence text (a mirror of the repo's LICENSE), read 2026-12-08.
- Arcade lab records: the Godot copy of Waddle Out (lab folder README, 2026-11-21) and its robot check result (2026-11-22).
