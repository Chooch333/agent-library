---
title: "Bounced Light - Vertex Radiosity Bake"
type: rd-report
brief: vertex-radiosity-bake
reviewed: 2026-12-03
test_date: 2026-12-03
test_completed: 2026-12-03
status: draft
tools: [vertex-radiosity-bake]
report_url: https://claude.ai/artifact/JgHVwuCN2eZEyfrdmyAivS
clips:
  - env: Laptop-shaped screen, normal look
    anchor: normal
    file: shot_normal_laptop.png
  - env: Laptop-shaped screen, strong look
    anchor: strong
    file: shot_strong_laptop.png
  - env: Phone-shaped screen, processor slowed 4x
    anchor: phone
    file: compare_phone.png
  - env: Godot web version
    anchor: godot
    file: ""
image: compare_laptop.png
clips_home: "Screenshots on the published page and in family-arcade branch claude/project-thread-tc6jvb, runs/waddle-out-bounce/ (not in this repo)"
draft: true
---
# Bounced Light

## Vertex radiosity bake · three-mesh-bvh 0.8.3 · three.js r160

**Test problem:** Study whether working out bounced light as each room appears makes Waddle Out look better, and what it costs in speed, download size and upkeep.

**Test date:** 2026-12-03

**Test completion date:** 2026-12-03

**Rev history:**

0.  **2026-12-03** First draft: test copy, side-by-side page, three robot runs

**Report status:** Draft

Evidence key: Tested (we ran it and measured it), Published (from the maker's own documentation), Assumed (our judgment, not yet checked).

## 01 Tech description

In a real room, light bounces. Sun hits the floor, the floor lights the walls, corners go soft and dark, and a red wall tints the floor next to it pink. Waddle Out today has none of that: every spot is lit only by the sun and a flat sky light.

The **vertex radiosity bake** works that bounced light out once, the moment a room appears. It sends 24 invisible rays from every corner point (vertex) of the floor, walls and furniture. Rays that escape mean "this spot sees open sky". Rays that hit a nearby surface pick up its colour and how lit it is. The answer is stored on each corner point, so drawing it afterwards costs almost nothing (Tested). The ray tests use **three-mesh-bvh**, a free library (MIT licence) that sorts a model's triangles so rays can be tested quickly (Published). The technique comes from mrdoob's Codevember 2026 day 18; his code for that day wasn't published when the brief was written, so this test is our own version of it.

### How it runs

- **Where:** in the player's browser, on whatever device plays the game (Tested).
- **How Claude controls it:** one extra script file beside an unchanged copy of the game. It watches the game draw each frame, spots each new room and lights it. The game's own code isn't edited (Tested).
- **Subscription cost:** none. **Cost to run:** \$0 (Tested).
- **Needs:** the arcade's existing WebGL drawing (no WebGPU needed), and scenery that doesn't move. The penguin and butlers move, so they get no bounced light (Tested).

## 02 Findings

It works in the real game on the arcade's current graphics, with no errors, and both versions play side by side on the [compare page](https://family-arcade-git-claude-project-thr-3a6a8c-chooch333s-projects.vercel.app/games/waddle-out-bounce/compare.html). At the realistic setting the change is **too faint to notice** in Waddle Out's bright cartoon look: about 7% of the screen changes, by a shade or two. A **strong** setting, which also dims sunlight in tucked-away spots and doubles the coloured bounce, is clearly visible: soft dark bands at the base of walls and counters, and the counter's teal glowing onto the floor. The costs are small on download (+47 KB) and real on time: the light takes about **4 seconds** to arrive on a laptop and an estimated **20 seconds** on a phone, while the room shows today's look. Verdict: **Shelf** until you've looked at the strong setting and timed it on your phone.

**+47 KB** extra download, 286 → 333 KB (Tested)

**2.5 s** of processor work to light Room 1; 11.2 s with the processor slowed 4× like a phone (Tested)

**3.1×** triangles in the room, 20,330 → 62,898 (Tested)

### The trade-offs

| Trade-off             | What we found |
|-----------------------|---------------|
| Frame rate            | Not settled. The robot draws with software graphics (no graphics chip), which runs at 2 to 7 frames a second. There, the test copy was about 25% slower on a phone-shaped screen and no slower on a laptop-shaped one (Tested). Software graphics pays heavily for extra triangles and a real graphics chip barely notices 63,000 (Assumed). Your phone's own number comes from **Run speed test** on the compare page. |
| Load time             | The first picture comes just as fast (about 2 s either way) (Tested). The light itself arrives later: the work is spread over frames so the game never freezes, about 4 s on a laptop and 20 to 40 s on a phone, worked out from the measured work (Assumed). Until then the room looks like today, then the light fades in over half a second. |
| File size             | +47 KB over the wire, almost all the ray library (Tested). Memory: about 230 KB for the stored light plus the finer room shapes (Assumed). |
| Visual side effects   | Moving characters don't get the bounce, so they can look slightly pasted on in dim corners. Light follows the corner points, so it changes in soft patches about two-thirds of a metre wide, not fine detail. Teal and pink surfaces bleed colour more than corners darken, so the strong setting reads a little glowy (Tested). |
| Complexity and upkeep | One 14 KB script plus the ray library. It hooks the game's drawing step and edits the built-in lighting recipe, which depends on three.js r160's internals: a three.js upgrade could break it, and the game would then look like today rather than crash (Assumed). Building it took one fix: the first hook never ran, found by the robot. |
| Web and Godot         | Web: works (Tested). Godot: this script can't run there. Godot's own baked light (LightmapGI) does show in web exports, but it must be baked ahead of time in the editor on a computer with a graphics card (Published), which the cloud workspace doesn't have (Assumed). |

### Inputs the workflow must supply

- Rooms whose still scenery the game builds as one group, as Waddle Out does.
- The look chosen per game: normal, strong or off.
- A phone timing, so the light arrives within a few seconds.

### Harness the Total Harness project needs to build

- If adopted: a "bounced light" option in the arcade kit, not a per-game copy.
- For phones: a build step that works the light out once when the game is published and ships it with the room, so phones skip the 20-second wait.
- A check in the robot test that the light still turns on after any three.js upgrade.

## 03 Experiment parameters

We put today's Waddle Out beside an identical copy that adds bounced light, opened both in a robot browser at the start of Room 1 (The Kitchen), and compared the picture, the speed and the download.

**Test input:** Waddle Out Room 1, The Kitchen, exactly as live today: 20,330 triangles of still floor, walls and furniture (Tested).

**The test:** Light Room 1 when it appears, then screenshot the same moment with bounced light off, normal and strong, and time both versions.

**Capabilities tested:** Lighting the game's own scenery without editing the game; turning it on and off live; the two looks; running on the arcade's WebGL graphics; a phone-shaped screen; a slowed processor standing in for a phone.

**Not tested:** A real phone (needs your phone: press Run speed test). Whether the family notices (needs them to play). A Blender-baked light map: the rooms are built by code as the game runs, so there is no fixed model to paint ahead of time without new export work (Assumed). The Godot version (see above).

**Output:** Screenshots at 960×540 and 390×844, timings and download sizes per run, a pixel comparison of off against each look.

**Settings:** 24 rays per corner point; boxes re-cut into pieces of 0.67 m or less; 10 ms of light work per frame for players (the robot used 250 ms because its frames are so slow). Normal look: sky light shaded by 85%, coloured bounce ×1. Strong look: sky light shaded fully, sunlight shaded by 60% in tucked spots, bounce ×2.5.

**Machines:** GitHub's robot machine (Ubuntu 24.04, Chromium with software graphics), against the branch's preview site. 57,093 corner points × 24 rays (Tested).

**What we measured:**

- **Frames a second** over 10 s with no input.
- **Light work:** processor time spent working out the light, and the time until it was done.
- **Download:** bytes over the wire for the whole game.
- **Picture change:** share of screen pixels that change visibly against the same moment with the light off.

**Side checks:** The same robot runs with the processor slowed 4×, as a phone stand-in. Errors on the page: none from the light script; one harmless "not found" for the test copy's settings, so it uses the game's defaults (Tested).

**Saved test files:** family-arcade branch `claude/project-thread-tc6jvb`: the test copy (`public/games/waddle-out-bounce/`), the robot (`tools/lab-bounce.mjs`) and its results and screenshots (`runs/waddle-out-bounce/`). Nothing on the live arcade changed.

## 04 Results by test environment

### Laptop-shaped screen, normal look

960×540 · software graphics · 24 rays · **Verdict: Shelf**

Image: `shot_normal_laptop.png`

- **Light work:** 2.5 s of processor time (Tested)
- **Light arrives:** ≈ 4 s on a laptop (Assumed)
- **Frames a second:** 4.2 vs 3.3 today (software graphics) (Tested)
- **Download:** 333 KB vs 286 KB (Tested)
- **Picture change:** 7% of pixels, a shade or two (Tested)
- **Cost:** \$0
- **Quality:** Correct but too faint to see in this bright cartoon look: a slight warm tint on the floor by the brick walls and a soft teal glow off the counter.
- **Verdict note:** Come back for a darker, indoor game where sky light carries more of the picture.

### Laptop-shaped screen, strong look

960×540 · software graphics · bounce ×2.5 · **Verdict: Shelf**

Image: `shot_strong_laptop.png`

- **Light work:** Same as normal: one setting switch, no extra work (Tested)
- **Picture change:** 10–12% of pixels (Tested)
- **Cost:** \$0
- **Quality:** Visible: soft dark bands where floor meets wall and around the counter and pebble pile, and the counter's teal glowing onto nearby tiles. The colour bleed is stronger than the darkening, so it reads a little glowy.
- **Verdict note:** Come back when you, and ideally the boys, pick it over today's look on the compare page, and your phone's speed test shows no drop you'd notice.

### Phone-shaped screen, processor slowed 4×

390×844 · software graphics · phone stand-in · **Verdict: Shelf**

Image: `compare_phone.png` (today, normal, strong)

- **Light work:** 11.2 s of processor time (Tested)
- **Light arrives:** ≈ 20 s at 60 frames a second, ≈ 40 s at 30 (Assumed)
- **Frames a second:** Phone-shaped: 5.0 vs 6.5 today; slowed 4×: 2.9 vs 4.2 (software graphics) (Tested)
- **First picture:** 1.8 s vs 2.0 s today (Tested)
- **Cost:** \$0
- **Verdict note:** The wait for the light is the main cost on phones. Come back with a real phone timing; if it's slow, work the light out when the game is published instead of on the phone.

### Godot web version

Godot 4.7.2 · Compatibility graphics · not run · **Verdict: Shelf**

Not run. This script is for three.js only.

Image: none

- **Result:** Godot's web graphics can show light baked with its LightmapGI tool, but baking needs the editor on a computer with a graphics card (Published). Our Godot copy is one fixed room loaded from a 3D file, so baking it in the editor fits in principle (Assumed).
- **Cost:** \$0
- **Verdict note:** Come back if the Godot version becomes the main game; then bake its rooms on your PC's graphics card.

Comparison image (`compare_laptop.png`, on the published page): the same moment in Room 1, off, normal and strong, with a close-up of the counter and left wall (`closeup_laptop.png`).

## 05 Use cases

### Now

- Nothing running. The compare page lets you and the boys judge the look.

### Later

- Darker or indoor games and Explore rooms, where sky light carries more of the picture and the effect shows more (Assumed).
- An explorable building page, the demo it came from being a building interior (Assumed).

### Cannot

- Light moving things: characters, doors, anything animated (Tested).
- Light that changes after the room appears, like day to night, without redoing the work (Assumed).
- Run in the Godot version.

## 06 Requirements check (game-dev speed run)

| Requirement            | Answer      | Path |
|------------------------|-------------|------|
| Looks like a real game | **Partly**  | Normal is too faint to change how the game reads; strong does change it. Your eye decides (Tested). |
| Every family device    | **Unknown** | Runs on the arcade's existing graphics (Tested); phone speed not yet measured on a real phone. |
| Small downloads        | **Yes**     | +47 KB (Tested). |

## 07 Risks and cover

- **Phones wait for the light.** Cover: work the light out when the game is published and ship it with the room (about 230 KB uncompressed per room, less zipped) (Assumed).
- **A three.js upgrade breaks it quietly.** Cover: the robot test checks the light turns on.
- **Glowy colour bleed.** Cover: tune the strong setting's bounce down once you've seen it.

## 08 If adopted

- **What gets built:** a bounced-light option in the arcade kit, with the look chosen per game, and the publish-time version for phones if the phone timing is slow.
- **Dollars:** \$0.
- **Your hours:** about 5 minutes on the compare page, plus Run speed test on your phone (Assumed).
- **Proof of done:** Waddle Out with the chosen look, light arriving within a few seconds on your phone, and no frame drop you notice.

------------------------------------------------------------------------

## 09 Sources

- Discovery Brief: Bounced Light Baked at Load for Browser Scenes (vertex-radiosity-bake), 2026-12-01.
- Robot results: family-arcade branch `claude/project-thread-tc6jvb`, `runs/waddle-out-bounce/result.json`, tested commit ba342ce, 2026-12-03.
- [three-mesh-bvh](https://github.com/gkjohnson/three-mesh-bvh) 0.8.3, MIT licence.
- [Godot pull request 85120](https://github.com/godotengine/godot/pull/85120): lightmaps shown in the Compatibility (web) renderer; baking still needs Vulkan.
- mrdoob, Codevember 2026 day 18 (via the brief).
