---
title: "Film-Quality Light on One Object in a Web Page - Neural Precomputed Radiance Transfer"
type: rd-report
brief: neural-prt
reviewed: 2026-12-08
test_date: 2026-12-08
test_completed: 2026-12-08
status: draft
tools: [neural-prt]
report_url: ""
clips: []
clips_home: "No test outputs"
draft: true
---
# Film-Quality Light on One Object in a Web Page

## Neural precomputed radiance transfer · akella Codevember 2026 day 20 ("Cocoon"), notes read 2026-12-08

**Test problem:** Study whether neural precomputed radiance transfer could put one film-lit, live-relightable object in a page for us, and what a test would need.

**Test date:** 2026-12-08

**Test completion date:** 2026-12-08

**Rev history:**

0.  **2026-12-08** First report, unattended catch-up

**Report status:** Draft

Evidence key: Tested (we ran it and measured it), Published (from the maker's own documentation), Assumed (our judgment, not yet checked).

## 01 Tech description

**Neural precomputed radiance transfer (neural PRT)** renders one object many times offline with a film-quality renderer, then trains small neural networks to remember how that object takes light from any direction and looks from any angle. The web page runs only those small networks, so the object looks path-traced (lit by simulated light rays) while you turn it and move the lamps (Published: maker's notes; Assumed: plain-words summary). Light is worked out as a place-and-view part times a lamp-direction part, so any number of lamps costs the same as one (Published). The method is a 2022 research paper; this build is one artist's demo, new and unproven outside his page (Published).

### How it runs

- **Where:** offline render and training on a graphics card (the maker used an RTX 5080); the page needs **WebGPU**, the newer browser graphics interface (Published).
- **Subscription cost:** none. **Cost to run:** \$0 on an owned card (Assumed).
- **How Claude controls it:** Blender Cycles by script for the renders, Python scripts for training and export, a raw WebGPU page (Published for the maker's scripts).
- **Licence:** the repo has no licence file today, so his code can't be copied; the paper and notes can be built from (Published for the missing file).
- **Needs:** a graphics card able to train overnight; the PC has a 4 GB card not yet tried for this (Published in the brief; Assumed for the fit).

## 02 Findings

The maker's numbers are good: a 5.97 MB download, a 12.3 ms frame on an M1 Max laptop at 2268 by 1473 pixels, and 21.2 dB against the Cycles reference on views it never saw (Published). Every step needs a graphics card: 1,400 Cycles views at about 3 seconds each on an RTX 5080, overnight training on the same card, and WebGPU in the page. There is no CPU-only or small demo, and no official package, so nothing could be run in this workspace (Published; Tested that the workspace has no graphics card for this). Verdict: **Shelf**, unchanged: come back when the PC can take an overnight render-and-train job and a test shows its 4 GB card can train the networks.

**5.97 MB** · download for the object and its networks (Published)

**12.3 ms** · frame time on an M1 Max at 2268×1473 (Published)

**21.2 dB** · match against Cycles on unseen views (Published)

### Inputs the workflow must supply

- One still model with materials (Published for the need).
- About 1,400 rendered views and an overnight training run on a graphics card (Published).
- A WebGPU browser on the viewing device (Published).

### Harness the Total Harness project needs to build

- A render-train-export pipeline on the PC, written from the paper and the notes, not the unlicensed code (Assumed).
- A WebGPU viewer with a fallback still for devices without WebGPU (Assumed).

## 03 Experiment parameters

A desk review: we re-read the maker's notes page and the project README at the source and checked for a licence and for any CPU or small demo.

**Test input:** none run.

**The test:** re-check numbers, hardware needs, licence and any runnable demo.

**Capabilities tested:** none hands-on.

**Capabilities not tested:**

- Rendering and training, because they need a graphics card and this workspace has none; the PC needs a chat with its folder connected.
- The live page, because it needs WebGPU and this workspace has no browser.
- A tiny CPU demo, because none exists: the notes offer one WebGPU loop only, and there is no official package (Published).

**Output:** none.

**Settings:** none.

**Machines:** none.

**What we measured:** nothing; facts re-checked at the sources in 09.

**Side checks:** the networks together are 72 KB as half-precision numbers; nearly all of the 5.97 MB is the object's own learnt data (Published). The repo root has no LICENSE file today (Tested: the file is not there).

**Saved test files:** none.

## 04 Results by test environment

### Desk review (no hands-on test)

**Verdict: Shelf**

- **Time:** about 3 s a view × 1,400 views to render, plus overnight training, on an RTX 5080 (Published)
- **Cost:** \$0 on an owned card (Assumed)
- **Quality:** 21.2 dB against Cycles; the maker notes some single pixels come out dark or blue and strand glints are added by hand (Published)
- **Verdict note:** Not tested: needs a graphics card and WebGPU, and no CPU demo or package exists. Come back when the PC can run the overnight job unattended and its 4 GB card passes a training test.

## 05 Use cases

### Now

- Nothing (Assumed).

### Later

- One film-lit building detail on an arch-renders page that a viewer turns and relights (Assumed).
- One still showpiece, such as a trophy on an arcade cabinet (Assumed).

### Cannot

- Anything that moves or bends, or whole scenes at once (Published).
- Run without a graphics card for the offline work, or without WebGPU in the page (Published).

## 06 Requirements check

- **arch-renders** graphics quality: yes for one model or detail in a page; not for a whole building or a walk-through (Assumed).
- **game-dev:** only a still showpiece; about 6 MB per object is heavy for a family game (Published for the size; Assumed for the fit).
- **family-arcade** (every family device): unknown; measured only on a strong laptop (Published for the device).

## 07 Risks and cover

- **Graphics-card time:** cover: run on the PC with Cycles after a 4 GB training test (Assumed).
- **No licence on the code:** cover: build from the paper and notes (Published for the missing file).
- **Phones and older browsers without WebGPU:** cover: a fixed render as fallback (Assumed).

## 08 If adopted

- **What gets built:** a pipeline from one Blender model to a relightable web object, and a WebGPU viewer.
- **Dollars:** \$0 on the PC (Assumed).
- **Charles's hours:** leaving the PC rendering and training overnight (Assumed).
- **Proof of done:** one object in a page that a viewer turns and relights, judged beside a Cycles still.

------------------------------------------------------------------------

## 09 Sources

- Discovery Brief: Film-Quality Light on One Object in a Web Page - Neural Precomputed Radiance Transfer (neural-prt), 2026-12-01.
- akella.github.io/codevember-2026/20/notes.html, read 2026-12-08.
- github.com/akella/codevember-2026, `20-cocoon/README.md` and repo root (no LICENSE file), read 2026-12-08 through GitHub's raw file host.
- Rainer, Bousseau, Ritschel and Drettakis, "Neural Precomputed Radiance Transfer", Computer Graphics Forum, 2022 (via the brief).
