---
tool: Rubber Band GP (reference game, techniques)
does: "Free, open-source one-file Three.js racing game: a physics-simulated band is dropped and becomes a raceable circuit; every technique is measured by headless robot drivers and blind look tests"
verdict: shelf
verdict_note: "a reference to learn from, not a tool to install"
come_back_when: "test run: one arcade game whose level comes from a seeded, physics-dropped generator, plus a headless robot-player check, built in the chat workspace"
blocks: [16, 17]
brief: rubber-band-gp
report: physics-levels-rubber-band-gp
reviewed: 2026-12-08
draft: false
gives: [seeded shareable level codes, a generate-check-retry level pipeline, hand-written soft-body and car physics, headless robot-player benches, a blind look-judging method, rewind and ghost patterns]
needs_beside: [the arcade kit on Three.js, a pinned commit of the repo, Node for the benches]
waits_on: [a test run]
stack_parts: [family-arcade, kids-ed, family-players, s06, s07, b08, b16, b17]
reusable_idea: "Build the level from a seeded simulation that every device computes identically, check it with robot players before anyone plays, and judge every look change blind"
could_unlock: "Afterward you could post a new family-arcade level each morning from a seed, made and driven overnight by headless robot players so only fair, drivable levels go out, and let every family-players device open the same level from one short code and race another player's saved ghost on it (family-arcade, family-players, s07, s10, b17); and, with sael-explainer-format, build kids-ed explainers whose live physics the page's own check holds against the textbook answer (kids-ed, b17), once one test shows a seed lands the same in iPhone Safari and desktop Chrome, the robot players step the physics without drawing, and ghosts live in the arcade's own saves instead of one browser (Inferred)"
inferred: [verdict, verdict_note, come_back_when, blocks, gives, needs_beside, waits_on, stack_parts, reusable_idea, could_unlock]
---
## Verdict history
- 2026-12-08 · Shelf (a reference to learn from, not a tool to install) · Tested: own Node prototype of seeded drop, generate-check-retry and robot laps over 200 seeds, 10 ms a level, repeatable (physics-levels-rubber-band-gp report)
- 2026-12-04 · Shelf · Discovery, unattended (rubber-band-gp)
