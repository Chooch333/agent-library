---
title: "Running Open Models on Our Own Graphics Card - Sybil Local AI Registry and Inference Skill"
type: rd-report
brief: sybil-local-ai
reviewed: 2026-12-08
test_date: 2026-12-08
test_completed: 2026-12-08
status: draft
tools: [local-ai-registry, inference-optimisation-skill]
report_url: ""
clips:
  - env: "Registry catalog read (free JSON, cloud workspace)"
    anchor: catalog
    file: catalog_small_cards.txt
  - env: "Speed-ceiling arithmetic (the skill's step 1, own script)"
    anchor: ceiling
    file: ceiling_check.txt
clips_home: "/mnt/project-files/lab-outputs/local-model-server-sybil/ (catalog_small_cards.txt, catalog_inkling.txt, ceiling_check.txt and the scripts that made them; not in this repo)"
draft: true
---
# Running Open Models on Our Own Graphics Card

## Sybil Local AI Registry (catalog of 2026-12-08) · Inference optimisation skill (main branch, 2026-12-08)

**Test problem:** Find out, for free, whether any tested open model runs on a 4 GB graphics card like the PC's, how fast, and how much room the inference skill would have to speed it up.

**Test date:** 2026-12-08

**Test completion date:** 2026-12-08

**Rev history:**

0. 2026-12-08 · First report, unattended catch-up

**Report status:** Draft

Evidence key: Tested (we ran it and measured it), Published (from the maker's own documentation), Assumed (our judgment, not yet checked).

## 01 Tech description

Two free pieces from Sybil Solutions for running open-weights AI models (models whose files anyone can download and run) on your own machine instead of at a provider. Both are MIT-licensed (Published, licence file and brief, read 2026-12-08). Both are a few weeks to two months old; that is said once, here.

- **Local AI registry.** For each graphics card, which model to run and exactly how: pinned model files, a pinned engine image (the server program that runs the model) and settings. A recipe is listed only after a run on that card passes six checks: it loads, chats, reasons, calls tools, holds its context window, and writes at 15 tokens a second or more (a token is a word-piece). Recipes are never hand-written. The whole catalog is one free JSON file (Published, README, read 2026-12-08).
- **Inference optimisation skill.** A `SKILL.md` agent skill that has a coding agent speed up a model server one measured step at a time. Its first step works out the ceiling: decode speed is limited by memory bandwidth, so the fastest possible speed is the card's bandwidth divided by the bytes read for each token. It then changes one setting at a time between two control runs, logs every result, and passes a long-document check before calling a setting best (Published, SKILL.md, read 2026-12-08).

### How it runs

- **Where:** the registry is read anywhere (Tested); a recipe and the skill run on the machine that has the graphics card (Published).
- **Subscription cost:** none (Published).
- **Cost to run:** reading the catalog is free (Tested). Adding a recipe with the registry's `lab.py try` rents a card on Vast or RunPod unless pointed at your own machine (Published).
- **How Claude controls it:** plain JSON plus command-line scripts; the skill is instructions plus scripts, all without a screen (Tested for the JSON; Published for the scripts).
- **Needs:** a machine with a graphics card serving a model, and shell access to it, for anything beyond reading (Published).

## 02 Findings

The free read answers the first question. The registry's catalog (94 cards, 525 recipes) has tested recipes on three NVIDIA cards with 4 GB or less, each passing all six checks: a GTX 1650 Super (the same Turing generation as the PC's Quadro T2000) runs Liquid AI's LFM2.5-2.6B at 20.3 tokens a second; a laptop RTX 3050 Ti runs LFM3-1.7B at 100.5 and LFM2.5-2.6B at 74.9; a 3 GB laptop GTX 1050 runs LFM3-1.7B at 48.4. The T2000 itself has no entry. The ceiling arithmetic, done the skill's way, puts the T2000's limit at roughly 120 tokens a second for LFM3-1.7B and 80 for LFM2.5-2.6B, and shows the GTX 1650 Super recipe running at only about 19% of its own ceiling, so the skill would have real room there. These are small models, good for quick tool calls, not for Claude's kind of work. Both stay **Shelf**: the registry's come-back-when is nearly met (a sibling 4 GB card passes) but not met (no recipe on the PC's own card), and block 11, a local model server, still has no machine or job.

**3** NVIDIA cards of 4 GB or less with recipes passing all six checks; none is the PC's T2000 (Tested)

**≈ 120 tokens/s** rough decode ceiling for LFM3-1.7B on a T2000 (Tested arithmetic on Assumed inputs)

**19%** of its ceiling reached by the GTX 1650 Super recipe: room for the skill (Tested arithmetic on Assumed inputs)

### Inputs the workflow must supply

- The card's name and real memory bandwidth (measured on the machine, as the skill says).
- A job that wants an open model Claude cannot be.
- A machine set aside for block 11, since the skill's scripts run long jobs and stop processes.

### Harness the Total Harness project needs to build

- Block 11's first server: model and launch taken from the registry, tuned with the skill (Assumed).
- A ledger beside it: speed against ceiling, with the long-context check passed (Published method; Assumed fit).

## 03 Experiment parameters

We read the registry's free catalog in the cloud workspace and pulled every recipe for small NVIDIA cards, then applied the skill's ceiling method in a small script of our own to those recipes and to the PC's card.

**Test input:** the registry's `dist/catalog.json` (1.56 MB), fetched from the maker's public GitHub repo; the skill's `SKILL.md` and README; the skill's ceiling calculator, read but not run (Tested for the fetch).

**The test:** (1) list cards and recipes, filter NVIDIA cards of 8 GB or less, and keep recipes whose newest proof passed all six checks; (2) decode ceiling = memory bandwidth ÷ model file size, compared with each recipe's measured speed.

**Capabilities tested:** reading the catalog without the website; finding a recipe for a card; reading a recipe's proof and launch; the skill's step 1 ceiling method.

**Capabilities not tested:** running any recipe or the skill's tuning loop, because this workspace has no graphics card and the PC is out of scope; the registry's own website, because this workspace's network refused it (the same catalog file was read from the maker's repo instead); the skill's own scripts, because they come from a young repo and were read instead of run; adding a recipe, because `lab.py try` rents a card.

**Output:** the small-card recipe list (`catalog_small_cards.txt`), the Inkling entries (`catalog_inkling.txt`) and the ceiling table (`ceiling_check.txt`).

**Settings:** bandwidths: GTX 1650 Super 192 GB/s, RTX 3050 Ti laptop 192 GB/s, Quadro T2000 128 GB/s (Assumed, from spec sheets); GTX 1050 laptop 112 GB/s (Published, catalog). Bytes per token taken as the whole model file (Assumed; a rough method that ignores memory-cache and state reads).

**Machines and versions:** Claude's cloud workspace (no graphics card), Python 3; catalog as published on 2026-12-08.

**What we measured:** download and query time; recipe counts by card; measured speed against ceiling.

**Side checks:** of 525 recipes, the newest proof is a full six-check pass for 371, an older two-check pass for 82, a run on a sibling card for 6, and other for 66 (Tested).

**Saved test files:** `/mnt/project-files/lab-outputs/local-model-server-sybil/` (private, not in this repo).

## 04 Results by test environment

### Registry catalog read (free JSON, cloud workspace)

dist/catalog.json · 94 cards · 525 recipes · **Verdict: Shelf** (local-ai-registry)

Output: `catalog_small_cards.txt`

- **Time:** 0.3 s to download, under 0.1 s to query (Tested).
- **Cost:** \$0 (Tested).
- **Small-card recipes:** GTX 1650 Super 4 GB: LFM2.5-2.6B, vLLM, 8K context, 20.3 tokens/s; RTX 3050 Ti laptop 4 GB: LFM3-1.7B, llama.cpp, 128K context, 100.5 tokens/s, and LFM2.5-2.6B, 64K, 74.9; GTX 1050 laptop 3 GB: LFM3-1.7B, 8K, 48.4; all six checks passed, run on the owner's own cards in October and November 2026 (Tested read of Published proofs).
- **PC's card:** no Quadro T2000 entry (Tested).
- **Quality:** each recipe carries its weights pinned to a commit, its engine pinned to an image digest, and a dated proof with its log hash (Tested).
- **Verdict:** Shelf.
- **Verdict note:** Nearly met: a 4 GB card of the same generation passes. Come back when a recipe passes on the PC's own card, or block 11 gets a machine with a bigger card; then a test run.

### Speed-ceiling arithmetic (the skill's step 1, own script)

bandwidth ÷ bytes per token · **Verdict: Shelf** (inference-optimisation-skill)

Output: `ceiling_check.txt`

- **Time:** under a second (Tested).
- **Cost:** \$0 (Tested).
- **GTX 1650 Super, LFM2.5-2.6B (1.79 GB):** ceiling ≈ 107 tokens/s; measured 20.3, about 19% (Tested arithmetic on Assumed bandwidth).
- **RTX 3050 Ti laptop:** LFM3-1.7B (1.05 GB) ≈ 183, measured 100.5, about 55%; LFM2.5-2.6B (1.59 GB) ≈ 121, measured 74.9, about 62% (Tested arithmetic on Assumed bandwidth).
- **Quadro T2000 (PC):** LFM3-1.7B ≈ 122; LFM2.5-2.6B ≈ 80 (Tested arithmetic on Assumed bandwidth).
- **Quality:** the method is quick and tells early when a speed target is above what the card can do, as the skill claims (Tested).
- **Verdict:** Shelf.
- **Verdict note:** Nothing to tune until block 11 runs a model on a card. Come back when it does and a job needs it faster.

## 05 Use cases

### Now

- Answer "which open model runs on card X, and how fast" for free from the catalog (Tested).

### Later

- Start block 11 from a launch command with its six passed checks attached, then tune it with the skill against its ceiling (Assumed).
- A small open model for fast first-pass sorting or tool calls in night runs, so less of the weekly Claude pool goes to it (Assumed).
- A T2000 recipe run on the PC with `lab.py try --on endpoint`, which the registry pays a \$50 bounty for (Published for the bounty; Assumed for the fit).

### Cannot

- Run anything without a machine that has a graphics card (Published).
- Do Claude's kind of work with a 2-billion-parameter model (Assumed).

## 06 Requirements check

They serve no listed speed run (arch renders, family arcade, game dev): not this tool's job. Shelf with a when (Assumed).

## 07 Risks and cover

- **Renting cards costs money.** Cover: reading the catalog is free; any rented run waits for Charles's yes to the figure (Published that it rents; Assumed cover).
- **The skill's scripts run long jobs and stop processes.** Cover: only on a machine set aside for block 11 (Published that they do; Assumed cover).
- **Ceilings from spec-sheet bandwidth.** Cover: the skill's own rule, measure bandwidth on the machine first (Published).

## 08 If adopted

- **What gets built:** block 11's first server, from a registry recipe, tuned with the skill (Assumed).
- **Dollars:** none for the software; the machine is block 11's cost (Published for the software).
- **Charles's hours:** none beyond block 11 (Assumed).
- **Proof of done:** a ledger showing the tuned server against its own ceiling, with the long-context check passed (Assumed).

## 09 Sources

- Discovery Brief: Running Open Models Fast on Your Own Graphics Card - Sybil inference skill and Local AI registry (`sybil-local-ai`), 2026-12-01.
- [local-ai-registry README and dist/catalog.json](https://github.com/sybil-solutions/local-ai-registry), read 2026-12-08.
- [inference-optimisation-skill README, SKILL.md, licence and ceiling calculator](https://github.com/sybil-solutions/inference-optimisation-skill), read 2026-12-08.
- [Quadro T2000 Mobile specifications (TechPowerUp)](https://techpowerup.com/gpu-specs/quadro-t2000-mobile.c3434), read 2026-12-08.
