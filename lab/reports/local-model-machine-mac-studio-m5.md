---
title: "Local Model Machine for Agent Work - Mac Studio (M5 Max / M5 Ultra)"
type: rd-report
brief: mac-studio-m5
reviewed: 2026-12-18
test_date: 2026-12-18
test_completed: 2026-12-18
status: draft
tools: [mac-studio-m5]
report_url: ""
clips:
  - env: "Memory-fit script (own script, cloud workspace)"
    anchor: memory-fit
    file: fit_results.txt
  - env: "Desk re-check (Apple's specs page)"
    anchor: desk
    file: ""
clips_home: "the night run's own cloud workspace only (fit.py and fit_results.txt); not kept, and not in this repo. The script is described in full under 03 so it can be rewritten."
draft: true
---
# Local Model Machine for Agent Work

## Mac Studio · M5 Max (from $2,499) · M5 Ultra (from $5,499)

**Test problem:** Find out, for free and without a Mac, which Mac Studio memory size block 11 needs to run one to three open-model agents with long conversations, and what speed ceiling each chip's memory bandwidth allows.

**Test date:** 2026-12-18

**Test completion date:** 2026-12-18

**Rev history:**

0. 2026-12-18 · First report, unattended (night run)

**Report status:** Draft

Evidence key: Tested (we ran it and measured it), Published (from the maker's own documentation), Assumed (our judgment, not yet checked).

## 01 Tech description

The Mac Studio is Apple's small desktop computer. The 2026 model comes with one of two chips. The M5 Max has an 18-core CPU, a 32-core or 40-core GPU (graphics processor), 36 GB to 128 GB of unified memory (one pool shared by the CPU and GPU, so a model can use most of it) and 460 or 614 GB/s of memory bandwidth. The M5 Ultra is two M5 Max chips joined: a 30-core or 36-core CPU, a 64-core or 80-core GPU, 96 GB, 256 GB or 512 GB, and 1.2 TB/s of bandwidth. Each GPU core has a "Neural Accelerator" for the maths models run on. Thunderbolt 5, 10Gb Ethernet, 480 W maximum power (Published, Apple's specs page, read 2026-12-18). Announced 2026-08-25 and shipping since 2026-09-22 (Published, via the brief).

Two numbers decide what a model can do on it: memory size sets how big a model, and how much conversation, fits; memory bandwidth sets how fast it writes each word ("token") (Assumed: standard explanation).

### How it runs

- **Where:** at home, as a desktop on Charles's network; macOS can run with no screen and be reached over SSH (Published, via the brief).
- **Subscription cost:** none (Published).
- **Cost to run:** electricity, up to 480 W at full load (Published); the machine is the cost: $2,499 for the base M5 Max, $5,499 for the base M5 Ultra with 96 GB (Published, read today).
- **How Claude controls it:** through a model server on the Mac (such as `omlx`) that answers in the OpenAI and Anthropic formats, and a Claude Code session running on the Mac as the client (Published for the server, from the `omlx` report; Assumed for the set-up).
- **Needs:** the machine itself, bought with its memory fixed for life; a model server; open models in Apple's MLX format (Published).

## 02 Findings

No run place has a Mac, so the hands-on part of this review was a script that works out, from the published layouts of three open models, how much memory each needs for the model itself plus its working memory of the conversation (the "KV cache", which grows with every token of context and with every agent running at once), and checks that against what each Mac Studio size leaves free. The answer is that the size block 11 needs depends on the model class more than on the agent count. A 30B-class "mixture" model (only a small part of it works on each word) runs three agents at 64K tokens each in 27 to 37 GB, which fits even a 64 GB M5 Max. A 32B "dense" model (all of it works on every word) with three agents at 64K needs 70 GB with a full-precision cache, which rules out 64 GB but fits the 96 GB Ultra and the 128 GB Max. A 235B-class model needs 139 GB or more before any agents, so only the 256 GB and 512 GB Ultras hold it. Prices are unchanged today. The verdict stays **Shelf**: the route to adopt is to pick the model class first, then buy the smallest size the table below allows for it, after Charles's yes to the price.

**36.5 GB** · three agents at 64K on a 30B mixture model; fits every size, including the 64 GB M5 Max (Tested in calculation)

**70 GB** · three agents at 64K on a 32B dense model; needs the 96 GB Ultra or the 128 GB Max (Tested in calculation)

**139 GB** · the smallest a 235B mixture model needs with one agent; 256 GB Ultra or larger only (Tested in calculation)

### Inputs the workflow must supply

- A choice of model class for block 11 (30B mixture, 32B dense or 235B mixture), since it decides the memory size (Tested in calculation).
- How many agents run at once and how long their conversations get (Assumed: three at 64K, from the brief).
- Charles's yes to the price of the size that follows (Published price; Assumed rule).

### Harness the Total Harness project needs to build

- Block 11's server on the Mac (`omlx`), run headless, kept on localhost with a Claude Code session on the same machine, or behind a key before any tunnel (Assumed, as in the `omlx` report).
- A setting for the share of memory the GPU may use, if the model plus cache sits above the default share (Assumed).
- A measured run: three agents at 64K on the chosen model, with words per second and the checker's pass rate logged (Assumed).

## 03 Experiment parameters

We wrote a small script that adds a model's weight size to the size of its conversation cache for one to three agents, and checks the total against what each Mac Studio size leaves for the GPU; then re-checked today's price, memory options and bandwidth on Apple's specs page.

**Test input:** the published layouts (`config.json`: layers, key-value heads, head size) and parameter counts of three open models on Hugging Face: Qwen3-32B (dense), Qwen3-30B-A3B (mixture, about 3.3B working per word) and Qwen3-235B-A22B (mixture, about 22B working per word), all Apache-2.0 (Published, read 2026-12-18). Chosen because their layouts are public and they span the three size classes the brief names; they stand in for whatever model block 11 ends up running (Assumed).

**The test:** `fit.py`. Weights = parameters × 4.5 bits (4-bit plus scales). Cache = 2 × layers × key-value heads × head size × bytes per value × context tokens × agents, at 2 bytes (full precision) and 1 byte (8-bit cache). Free for the GPU = the smaller of (memory − 12 GB for macOS) and 75% of memory. Cases: 1 agent at 64K, 3 agents at 64K, 3 agents at 128K, each at both cache precisions, against five sizes. Also a words-per-second ceiling: bandwidth ÷ bytes of weights read per word.

**Capabilities tested:** whether each model class and agent load fits each memory size; the bandwidth ceiling per chip.

**Capabilities not tested:** real speed, prompt reading speed, model quality and tool calling, because no run place has a Mac and renting one costs money; whether macOS really leaves 75% to the GPU on each size, or whether that share can be raised safely, for the same reason; context past each model's native 40,960 tokens, which needs a stretching setting whose effect on quality we did not check.

**Output:** `fit_results.txt` (one line per case).

**Settings:** 4.5 bits per weight (Assumed: typical MLX 4-bit); 12 GB for macOS (the video's figure, Assumed); 75% GPU share (Assumed: common default on large-memory Macs).

**Machines and versions:** the night run's cloud workspace (Linux, Python 3.13); model files as published on 2026-12-18; Apple's specs page as read on 2026-12-18.

**What we measured:** weight size, cache size and total per case; fits or not per Mac size; the speed ceiling per chip.

**Side checks:** the M5 Ultra's 256 GB and 512 GB options need the $1,300-dearer 36-core / 80-core chip (Published, Apple's specs page).

**Saved test files:** none kept; they lived only in the night run's workspace (not in this repo).

## 04 Results by test environment

### Memory-fit script (own script, cloud workspace)

fit.py · 3 models × 3 loads × 2 cache precisions × 5 sizes · **Verdict: Shelf**

Output: `fit_results.txt`

- **Time:** under a second (Tested).
- **Cost:** $0 (Tested).
- **Free for the GPU, by size:** 64 GB → 48 GB; 96 GB → 72 GB; 128 GB → 96 GB; 256 GB → 192 GB; 512 GB → 384 GB (Tested in calculation, Assumed share).
- **30B mixture:** weights 17.2 GB; 1 agent at 64K 20–24 GB; 3 agents at 64K 27–37 GB; 3 agents at 128K 37–56 GB. Every size fits three at 64K; the 64 GB Max misses only three at 128K with a full-precision cache (Tested in calculation).
- **32B dense:** weights 18.4 GB; 1 agent at 64K 27–36 GB; 3 agents at 64K 44 GB (8-bit cache) or 70 GB (full); 3 agents at 128K 70 or 122 GB. Three at 64K with a full cache needs 96 GB or more; three at 128K with a full cache needs 256 GB (Tested in calculation).
- **235B mixture:** weights 132 GB; 1 agent at 64K 139–145 GB; 3 agents at 64K 151–170 GB; 3 agents at 128K 170–208 GB. Only the 256 GB and 512 GB Ultras fit; 256 GB misses three at 128K with a full cache (Tested in calculation).
- **Speed ceiling (weights read per word, one agent):** 32B dense 33 words/s on the M5 Max, 65 on the M5 Ultra; 30B mixture 331 and 646; 235B mixture 50 and 97. Real speed sits below these; the MacStories review measured about 108 a second for a mid-size mixture model on the M5 Ultra, which fits under its ceiling (Tested in calculation; Published measurement).
- **Quality:** the table settles size per model class; it does not say whether any of these models does the night's routine reading well enough (Assumed).
- **Verdict:** Shelf.
- **Verdict note:** The size question now has an answer per model class; the price still waits on Charles's yes.

### Desk re-check (Apple's specs page)

apple.com/mac-studio/specs · **Verdict: Shelf**

Output: none

- **Price:** M5 Max from $2,499; M5 Ultra from $5,499; unchanged from the brief (Published).
- **Memory options:** M5 Max 36 GB, configurable to 48, 64 or 128 GB; M5 Ultra 96 GB, configurable to 256 or 512 GB with the 36-core / 80-core chip (Published).
- **Bandwidth:** 460 GB/s (32-core Max), 614 GB/s (40-core Max), 1.2 TB/s (Ultra) (Published).
- **Licence:** ordinary hardware; a company may use it (Published).
- **Lead times:** not shown on the page read today; not rechecked (untested).
- **Verdict:** Shelf.
- **Verdict note:** Nothing found today changes it.

No comparison image: nothing was drawn.

## 05 Use cases

### Now

- None in the stack: no Mac, no local model server, and the machine is a purchase (Assumed).
- The size table is usable now, as the input to Charles's yes: pick the model class, read off the smallest size (Tested in calculation).

### Later

- A Claude Code session on the Mac planning and handing routine first-pass reading and builder edits to two or three local agents served by `omlx`, graded by the checker, kept off the weekly Claude pool. A 30B mixture model makes this possible on the cheapest size; a 32B dense model needs 96 GB or more (Tested in calculation for fit; Assumed for the workflow).
- A private second checker on a 235B-class model, only on the 256 GB Ultra or larger (Tested in calculation for fit; Assumed for use).
- Render jobs on its GPU for an engine that runs on Metal (Assumed).

### Cannot

- Run Claude itself; a local model is an open model, weaker than Claude (Published).
- Run tools built for NVIDIA's CUDA (Published).
- Add memory after purchase (Published).

## 06 Requirements check

It serves no listed speed run (arch renders, family arcade, game dev, maker build, Revit model states) as a local model machine: not this tool's job. As a GPU machine it could take render jobs, but render quality depends on the engine and scene, not the machine. Shelf with a when (Assumed, carried from the brief).

## 07 Risks and cover

- **Buying the wrong size.** Memory is fixed on the order. Cover: choose the model class first, then the smallest size the table allows for it plus room for growth (Tested in calculation; Assumed cover).
- **The GPU memory share is a guess here.** If macOS keeps more than assumed, a tight fit fails. Cover: leave 10 GB of headroom over the table, or plan the share setting into the build (Assumed).
- **Model quality.** None of the three models was run; whether one passes the checker on routine reading is open. Cover: the brief's test run on rented or borrowed hardware before buying, if one can be had (Assumed).
- **Price and lead times** moved several times in 2026. Cover: re-read both at Charles's yes (Published, via the brief).
- **Reach from the cloud.** Cover: keep the server on localhost with a Claude Code session on the Mac, or require a key before any tunnel (Assumed).

## 08 If adopted

- **What gets built:** one Mac Studio as block 11's machine, running `omlx` headless, with a Claude Code session on it calling local agents for routine work (Assumed).
- **Dollars:** $2,499 to about $4,000 for an M5 Max (64 GB or 128 GB), or $5,499 for the 96 GB Ultra; $6,799 plus $4,000 for 256 GB. Needs Charles's yes (Published for the base prices and the Ultra upgrades; the M5 Max memory upgrade prices are the brief's estimate, not checked).
- **Charles's hours:** unboxing and first sign-in, about an hour (Assumed).
- **Proof of done:** an overnight run in which three local agents at 64K do a fixed batch of routine first-pass reads, the checker passes them, and memory never spills to swap (Assumed).

## 09 Sources

- Discovery Brief: Local Model Machine for Agent Work - Mac Studio (M5 Max / M5 Ultra) (`mac-studio-m5`), 2026-12-18.
- [Apple, Mac Studio technical specifications](https://www.apple.com/mac-studio/specs/), read 2026-12-18.
- [Hugging Face, Qwen3-32B config.json and model listing](https://huggingface.co/Qwen/Qwen3-32B), read 2026-12-18.
- [Hugging Face, Qwen3-30B-A3B config.json and model listing](https://huggingface.co/Qwen/Qwen3-30B-A3B), read 2026-12-18.
- [Hugging Face, Qwen3-235B-A22B config.json and model listing](https://huggingface.co/Qwen/Qwen3-235B-A22B), read 2026-12-18.
- Lab report `local-agent-server-mac-omlx` (the server it would run), 2026-12-14.
- MacStories, "M5 Ultra Mac Studio Review: The Dream Mac for Local AI Agents", 2026-09-21, via the brief.
- Not tested, and why: the Mac itself, real speeds, model quality and tool calling need an Apple Silicon Mac, which no run place has, and renting one costs money. The hands-on part is a calculation from published model layouts, so it settles fit, not speed or quality.
