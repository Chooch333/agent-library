---
title: "Physics-Built Levels with Robot Playtests - Rubber Band GP"
type: rd-report
brief: rubber-band-gp
reviewed: 2026-12-08
test_date: 2026-12-08
test_completed: 2026-12-08
status: draft
tools: [rubber-band-gp]
report_url: ""
clips: []
clips_home: "Private project files, lab-outputs/physics-levels-rubber-band-gp/ (our prototype script, 200-level results, summary, a picture of six tracks; not in this repo)"
draft: true
---
# Physics-Built Levels with Robot Playtests

## Rubber Band GP techniques · repo main branch read 2026-12-08 (three.js r147) · our prototype in Node 22

**Test problem:** Study whether the game's core techniques (a seeded physics drop that becomes a level, generate-check-retry, and robot drivers that check a level before anyone plays) can be rebuilt quickly by Claude from the README alone, and how fast and repeatable they are.

**Test date:** 2026-12-08

**Test completion date:** 2026-12-08

**Rev history:**

0.  **2026-12-08** First report, unattended catch-up

**Report status:** Draft

Evidence key: Tested (we ran it and measured it), Published (from the maker's own documentation), Assumed (our judgment, not yet checked).

## 01 Tech description

**Rubber Band GP** is a free, open-source browser racing game (MIT licence) by Cameron Spears. A simulated latex band is dropped; where it lands becomes a Formula 1-sized circuit, with bridges where it crossed itself. It is one HTML file on three.js r147 with no other libraries (Published: repo files read today). The game file is 1.0 MB and the README 205 KB (Tested: downloaded today). It is a reference to learn from, not a tool to install, and it is new and moving fast (dozens of commits a day in early December).

Terms: a **seed** is the starting number that code turns into a level; **deterministic** means the same seed gives exactly the same level on every device; a **robot driver** is code that drives the game's own physics with no screen, much faster than real time.

The techniques the README documents (Published):

- a short level code in the page address (such as `m-204`) that holds size and seed, so a shared link gives the same level;
- only add, subtract, multiply, divide and square root in the drop, with its own sine, so Chrome, Safari and Node land the band bit for bit the same;
- generate, check, retry: if parts of a circuit overlap, take the next variation of the seed;
- robot drivers ("benches") of different skill that count spins and time off the road, used to tune every change.

### How it runs

- **Where:** any browser for the game; Node for its benches (Published).
- **Subscription cost:** none. **Cost to run:** \$0 (Tested for our prototype).
- **How Claude controls it:** reads the README and game file; for our own games, writes the same patterns into the arcade kit (Tested: prototype).
- **Needs:** nothing beyond Node for the checks (Published / Tested).

## 02 Findings

The techniques transfer. From the README's description alone, Claude wrote a 150-line Node prototype: a seeded band of 96 points relaxed by simple physics into a closed loop, scaled to a 3.2 km track, checked for overlaps and too-tight corners, retried on failure, then lapped by three robot drivers. Over **200 seeds**: all accepted, 194 on the first try (6 needed one retry), **10 ms** a level, and every level came out identical on a second run (same machine). The robots drove about 13.5 hours of laps in **under 1 second**, roughly 49,000 times faster than real time. The weak part was ours, not the technique: our robot drivers were crude, so they barely differed by skill and flagged 90 of 200 tracks as unfair with a 10-second off-road limit. That limit needs tuning against real play, exactly as the maker did with play testers. Not tested: the game itself in a browser, and whether a seed lands the same in iPhone Safari as in desktop Chrome. Verdict: **Shelf**, unchanged.

**10 ms** · to drop, check and accept one level (Tested)

**≈ 49,000×** · robot laps faster than real time (Tested)

**200 / 200** · levels identical on a repeat run (same machine) (Tested)

### Inputs the workflow must supply

- A level size and a seed per level, carried in the game's address (Published pattern; Tested in the prototype).
- Track limits per game: width, tightest corner, closest approach (Tested: ours were 12 m, 18 m, 24 m).
- Robot driver profiles tuned to how the boys actually play, from one real play session (Assumed).

### Harness the Total Harness project needs to build

- A "seeded level" pattern in the Game Maker skill: level code in the link, safe maths, generate-check-retry (Assumed).
- A robot-player check that laps each new level headless and reports counts before the kids play, advising and never blocking a kid's own level (Assumed).
- A cross-device check: the same seed's level hash in iPhone Safari and desktop Chrome (Assumed).

## 03 Experiment parameters

We read the README and game file at today's main branch, then wrote our own small version of the drop, the checks and the robot drivers, and ran it on 200 seeds.

**Test input:** seeds 1 to 200; up to 8 variations each (Tested).

**The test:** for each seed, drop the band (96 points, 220 relaxation passes: keep segment lengths, resist bending, push apart parts that come close), scale to 3.2 km, reject on any crossing, any parts closer than two track widths, or a corner tighter than 18 m; then three robot drivers (careful, average, clumsy: different reaction lag, steering noise and bravery) each lap it; repeat the drop and compare a fingerprint (hash) of every coordinate.

**Capabilities tested:** seeded levels; own-sine safe maths; generate-check-retry; repeatability; headless robot drivers; speed.

**Capabilities not tested:**

- The game itself in a browser, because this workspace has no browser.
- Same level across devices and browsers, because only one JavaScript engine is here.
- The maker's own benches, because running a new single-author repo's code is outside a lab test here; we read it instead.
- 3D drop under gravity, bridges, hills: our prototype is flat, top-down.
- Blind look judging, because it needs a vision model run and screenshots.

**Output:** per-level code, fingerprint, check numbers and robot results; a summary; a picture of six tracks.

**Settings:** track width 12 m, minimum corner radius 18 m, 3.2 km length; robots at 60 steps a second, 9 m/s² grip.

**Machines and versions:** this cloud workspace, Node 22.23.5, 4 processor cores (Tested).

**What we measured:**

- **First-try rate and retries:** levels accepted with no retry.
- **Time per level:** drop plus check.
- **Repeatability:** fingerprint match on a second run.
- **Robot results:** lap time and time off the road, median and 90th percentile, and speed against real time.

**Side checks:** game file confirmed on three.js r147 and using a seeded random function of the same family the README describes (Tested: read today). The README still says phones are not tested (Published).

**Saved test files:** private project files, `lab-outputs/physics-levels-rubber-band-gp/`: `band-level.mjs`, `levels_200.json`, `summary_200.json`, `tracks_m1-m6.svg`.

## 04 Results by test environment

### Node prototype in the cloud workspace

Our code · Node 22.23.5 · 200 seeds · **Verdict: Shelf**

- **Accepted:** 200 of 200; 194 first try; 0.04 retries on average; none gave up (Tested)
- **Time:** 2.0 s for all 200, 10 ms a level (Tested)
- **Repeatability:** 200 of 200 identical on a second run, same machine (Tested)
- **Tracks:** tightest corner 30 to 414 m (median 62 m); closest approach of far-apart parts 58 to 198 m (Tested)
- **Robot laps:** median about 81 s for 3.2 km for all three robots; time off the road median 7.2 s careful, 9.7 s average, 10.9 s clumsy (Tested)
- **Robot speed:** 48,560 s of laps in 0.99 s (Tested)
- **Flagged unfair (average robot over 10 s off the road):** 90 of 200, a sign our robots and limit need tuning, not that the tracks are bad (Tested / Assumed)
- **Cost:** \$0
- **Quality:** a flat loop, not a race track look; the technique, not the art, was under test.
- **Verdict note:** The method is cheap and repeatable; come back when an arcade game wants generated levels, and tune the robots on one real play session.

### Rubber Band GP game itself (desk review)

three.js r147 · not run · **Verdict: Shelf**

- **Result:** not run; no browser here (Tested).
- **Download:** about 10 MB of textures and tree images plus the 1.0 MB game file (Published / Tested)
- **Cost:** \$0
- **Verdict note:** Read it as a pattern book; don't copy its old three.js code into new games.

Comparison image: `tracks_m1-m6.svg` (private), six accepted tracks side by side.

## 05 Use cases

### Now

- The seeded-level, safe-maths and generate-check-retry patterns for any arcade game with made-up levels (Tested in prototype).
- A headless robot lap check before the kids play (Tested in prototype).

### Later

- A new level each day from a seed, robot-checked overnight, opened on every family device from one short code (Assumed).
- Physics explainers whose live simulation is checked against the textbook answer (Assumed).

### Cannot

- Install it as a library: it is one game file (Published).
- Keep old level codes after a physics change: every level changes (Published). Cover: a version in the code.

## 06 Requirements check (family-arcade and game-dev speed runs)

| Requirement                 | Answer      | Path |
|-----------------------------|-------------|------|
| Same level on every device  | **Unknown** | Same on repeat runs here (Tested); across browsers not tested. |
| Kids' feedback rounds       | **Yes, as a pre-check** | Robots lap a level in milliseconds (Tested); limits need tuning (Assumed). |
| Small downloads             | **Yes for the technique** | The prototype is 11 KB of code (Tested); the game's own art is about 10 MB (Published). |
| Looks like a real game      | **Not this test's job** | Its look lessons are in the README (Published). |

## 07 Risks and cover

- **Robot checks that are too strict** would veto good or wild levels. Cover: they advise, never block a kid's level; tune on real play (Tested need / Assumed cover).
- **Cross-device drift** if any built-in maths slips in. Cover: own sine and the hash check on two browsers (Published / Assumed).
- **Fast-moving repo.** Cover: pin a commit before lifting anything (Published / Assumed).

## 08 If adopted

- **What gets built:** a seeded-level section in the Game Maker skill and a small robot-lap check in the arcade's tests.
- **Dollars:** \$0.
- **Your hours:** one play session with the boys to tune the robots (Assumed).
- **Proof of done:** two family devices open the same level link and get the same level hash; the robot check reports before the kids play (Assumed).

------------------------------------------------------------------------

## 09 Sources

- Discovery Brief: Physics-Built Levels and Measured Game Feel - Rubber Band GP (rubber-band-gp), 2026-12-04.
- [Rubber Band GP repo](https://github.com/cameronspears/rubber-band-gp): `README.md`, `LICENSE` (MIT), `index.html`, read from the main branch 2026-12-08. The GitHub page itself (stars, commit count) could not be read today: the fetch service's limit for that site was reached.
- Our prototype and results: private project files, `lab-outputs/physics-levels-rubber-band-gp/`.
