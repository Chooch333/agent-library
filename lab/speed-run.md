Method: `skills/speed-run` (discovery) → `skills/workflow` (canonize), both reached from Design Assist (Build 54). The Claude Doc framework tab is history.

## Active speed runs
- arch-renders · Speed run: arch renders · use-case card: Stage 1 of the Working Doc https://claude.ai/code/artifact/864ebc78-392a-4840-bf64-bca83b03f76c (drafted 2026-10-10, awaiting Charles's confirm; replaces the parked draft) · input is a standard plan set PDF, never a required DXF · style study: Build 33 · until the card is confirmed, its requirements are the text below.
- family-arcade · Speed run: family arcade (game factory) · Working Doc https://claude.ai/code/artifact/eb6b7b5f-c5f2-4cd3-a67f-3a1b4bd8bb0d · speed-run record Project State plan 5eb4d7db (total-harness) · Build 42 (plan 1b8c5990) builds the arcade site, starter kit, Launch step and game-maker skill · games are browser Three.js (TH-072); the arcade is its own Next.js + Tailwind site (TH-073) · added 2026-10-19 by the R&D lab with Charles's approval.
- game-dev · Speed run: game dev workflow (family arcade, "looks like a real game") · Working Doc https://claude.ai/artifact/2r9A3svybCUHupkEkQorCV · speed-run record Project State plan d2e68d6b (total-harness) · from Discovery Brief lab/briefs/game-dev-workflow-backbone.md · starts from an existing bare-bones Three.js game (arcade or chat) and raises its graphics and screens, still in the arcade; kind (new workflow or Game Maker upgrade) not decided · walked on Waddle Out · all four brief techs in (Charles, 2026-11-20); R&D asks: Hunyuan3D vs Meshy, Marble world through Spark (paid export needs Charles's yes), Godot after the walk · added 2026-11-20.
- maker-build · Speed run: maker lab (the infrastructure for physical builds with electronics, each ending in a guide installed on the PC) · scope is the lab itself: experts, the Maker Build skill, shop rules, tools to prove, where builds are saved (Charles, 2026-12-09: the speed run is the infrastructure, a build is its own thing) · infrastructure record https://claude.ai/artifact/AQYzwwDnGdnt6YxFnhNBQ7 · result: skills/maker-build (0.2.0, "New build:") · walked on its first build, the Automated Herb Garden (build 2 in cbrain projects/gemini-builds.md), whose own doc is "Maker build: Automated Herb Garden" https://claude.ai/artifact/SeNBXoK8ingZ1pQm4P5ebS and whose record is kids-ed docs/maker/builds/herb-garden/ · speed-run record Project State plan b38ca5f6 (total-harness) · pulls slices of blocks 7, 9, 10, 16, 17; wakes the web-serial shelf row once a board is on the desk · opened from an Ed App (Dean) chat; the lab is for Charles and the boys · added 2026-12-09.
- revit-model-states · Speed run: Revit model states (design options, multi-phase construction, cameras), an add-on to the arch renders workflow · Working Doc https://claude.ai/artifact/GpfJinvYjA4NKzsdQgqxtt · speed-run record Project State plan tagged `speed-run-revit-model-states` (total-harness) · builds on the adopted Revit FBX intake and FBX phasing reports (lab/reports/revit-model-intake.md, phasing-animation-revit-fbx.md) · open lab questions: Phase Demolished on 3+ phases from per-phase exports, design options from FBX, element ids stable across exports, a Revit schedule export as cross-check · live Revit connector parked (Revit 2027.2 only, employer PC) · browser walk-around shelved out of scope · opened from a Total Harness chat · added 2026-12-10.

Each new speed run adds one line here pointing at its own use-case card. How speed runs work: `skills/speed-run` (the "Speed-run framework" tab of the same doc is history).

## arch-renders: standing requirements

*From Charles's review of the first test clip, 2026-10-09. Every tool reviewed for this speed run is checked against these. The workflow that meets them is developed in the Total Harness project; the lab only asks whether a tool can comply, and by what path.*

1. **Conventions.** The video's content is standardized by conventions, not left to each prompt. In every video: opening text that says what we are looking at (project name, building type, location; Charles's example, "Innovation Hub"); material callouts by one fixed method; a rule for if, when and how 2D plans appear; camera angles and panning paths picked from a standard set.
2. **Storyboard.** A still-shot storyboard review before any motion is made. The AI can lead it.
3. **A menu of motion pieces.** Phasing, finish options review, and construction activity over time with a month tracker. Each is optional per clip.
4. **Graphics quality.** Photo-like, not necessarily photoreal. This is the most important one. The first test clip was too poor to use.

**How a review answers them.** For each requirement the tech card's "Requirements check" gives one of three answers: yes, because of this workflow; no, because it cannot do this; or not this tool's job. A conceptual path is enough. The card says which parts are tested and which are assumed.

# The speed run

*Draft, copied from the Lab Notebook on 2026-10-09. The finish line below is a draft by Claude, not yet Charles's.*

One use case, not two: architectural renderings and motion graphics for my work at FA Wilhelm, built ahead of harness order. Judge every tool against the whole chain: plans in, a model built from them, rendered stills, touch-up, motion and labels, one finished clip out. Say which of those steps the tool serves.

- Renders: design options and finish swaps, pursuit visuals, an explorable building page.
- Motion graphics: titles, animated phasing and sequencing, branded stills.
- Finish line: from one plan set and a finish list, with me only reacting at stops, deliver inside a day three rendered stills, one 20 to 30 second animated piece, and the editable files.

## Where each half stands (2026-10-09)

| Half | What Charles chose | Where it stands |
|---|---|---|
| Renders | Design options and finish swaps, pursuit visuals, and an explorable building page (variants B, C, D in the animation chat). ✓ | First test under way: white-box stills from 2D plans, to set a baseline. No tool reviewed yet. |
| Motion graphics | Better Claude-made animation and graphics for personal and work use (variants A and C in the ArtCraft chat). ✓ | Tool tested and reviewed. See the tech card. |

**Proposed finish line (Claude's draft, not yet Charles's).** From one plan set and a finish list, with Charles only reacting at stops, Claude delivers inside a day: three rendered stills, one 20 to 30 second animated piece with titles and a phasing diagram, and the editable files behind both.

Without a finish line, "serves the speed run" has no edge and every graphics tool would qualify for adopt now.

**One cost to see clearly.** Charles capped build fronts at two. The speed run takes one of them while block 3 is still open.
