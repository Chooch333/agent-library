---
title: "Fast Local Model Server for Long Agent Sessions on a Mac - oMLX"
type: rd-report
brief: omlx
reviewed: 2026-12-14
test_date: 2026-12-14
test_completed: 2026-12-14
status: draft
tools: [omlx]
report_url: ""
clips:
  - env: "Prefix-cache simulation (own script, cloud workspace)"
    anchor: cache-sim
    file: sim_results.txt
  - env: "Desk re-check (maker's pages and PyPI)"
    anchor: desk
    file: ""
clips_home: "the night run's own cloud workspace only (prefix_sim.py and sim_results.txt); not kept, and not in this repo. The script is described in full under 03 so it can be rewritten."
draft: true
---
# Fast Local Model Server for Long Agent Sessions on a Mac

## oMLX 0.8.5 (stable) · 0.8.6rc2 (release candidate, 2026-12-13)

**Test problem:** Find out, for free and without a Mac, how much of the wait before each answer oMLX's reusable prompt memory removes over a 30-turn coding-agent session, and what on the client side breaks that reuse.

**Test date:** 2026-12-14

**Test completion date:** 2026-12-14

**Rev history:**

0. 2026-12-14 · First report, unattended (night run)

**Report status:** Draft

Evidence key: Tested (we ran it and measured it), Published (from the maker's own documentation), Assumed (our judgment, not yet checked).

## 01 Tech description

oMLX is a free model server for Macs with Apple's own chips (M1 to M5). It runs open-weights models (models anyone can download and run) on Apple's MLX framework and answers in the OpenAI format (`/v1/chat/completions`) and the Anthropic format (`/v1/messages`), so Claude Code can point at it directly. Its headline feature is a two-tier "KV cache": the model's working memory of text it has already read is kept in fixed-size blocks, recent blocks in RAM (hot tier) and older ones on the SSD (cold tier). A new prompt that starts the same way as an earlier one reloads those blocks instead of reading the text again, which shortens the wait before the first word (Published, README, read 2026-12-14). It is made by one developer and launched in February 2026; that is said once, here.

### How it runs

- **Where:** only on an Apple Silicon Mac with macOS 15 or later; the package is tagged macOS-only (Published, `pyproject.toml`, read 2026-12-14).
- **Subscription cost:** none; Apache-2.0 licence, so a company may use it (Published, LICENSE, read 2026-12-14).
- **Cost to run:** free software; the Mac is the cost (Published for the software; Assumed for the Mac).
- **How Claude controls it:** HTTP endpoints in OpenAI and Anthropic formats, an `omlx` command line, and an admin API that works with no screen given an API key (Published).
- **Needs:** an Apple Silicon Mac with memory sized to the model; full Xcode, or the DMG app, for the fast kernels some model families need (Published).
- **Install routes:** DMG app, Homebrew tap, or source. It is not on PyPI under the name `omlx`, so a throwaway Linux install is not possible (Tested, PyPI lookup returned 404).

## 02 Findings

oMLX cannot run anywhere Claude runs today, so the hands-on part of this review was a script that copies its published cache design (blocks matched from the start of the prompt, RAM then SSD) and plays a 30-turn agent session through it. With a client that keeps its prompt start fixed, the text read each turn falls from the whole conversation (110,000 tokens by turn 30) to about 3,000, so the wait stays flat after turn 1. Two client habits throw most of that away: putting a fresh note near the top each turn (82% re-read at turn 30, matching the maker's own bug report of about 137K of 170K tokens re-read per turn in Claude Code, fixed only in 0.8.6rc2, not in the stable 0.8.5), and reordering the tool list each call (88% re-read). The verdict stays **Shelf**: there is still no Mac in the stack and no local model server, and the route to adopt is a 32 GB or larger Apple Silicon Mac for block 11, a release that carries the Claude Code cache fix, and a client that keeps its prompt start fixed.

**97%** less text read across 30 turns with a fixed prompt start (113,656 vs 1,995,000 tokens) (Tested in simulation, Assumed session shape)

**82%** of turn 30 still re-read when a new note sits near the top each turn, the shape of the bug fixed in 0.8.6rc2 (Tested in simulation; Published bug figure 81%)

**88%** of turn 30 re-read when the tool list is reordered each call (Tested in simulation)

### Inputs the workflow must supply

- An Apple Silicon Mac, 32 GB or more, set aside for block 11 (Assumed).
- An open coding model sized to that Mac's memory (Assumed).
- A client that keeps the system prompt and tool list in the same order every call, and adds new material only at the end (Tested in simulation).

### Harness the Total Harness project needs to build

- Block 11's server on that Mac, run headless as a background service, with an API key before any network bind (Published that it supports this; Assumed fit).
- A check, turn by turn, that cached blocks grow and the wait stays flat; the dashboard shows hot and cold cache use (Published for the dashboard; Assumed for the check).

## 03 Experiment parameters

We wrote a small script that copies the cache design the README describes and played the same 30-turn agent session through eight cases, then re-checked version, licence and install routes on the maker's pages.

**Test input:** a made-up agent session: a 12,000-token system prompt, 20 tools of 400 tokens each (8,000), and 3,000 new tokens per turn (a tool result plus a reply), 30 turns (Assumed shape).

**The test:** `prefix_sim.py` splits each prompt into 256-token blocks, each named by a hash of everything up to its end, so a block matches only if all text before it matches too. A request reuses blocks from the start until the first miss and reads everything after it. Full RAM moves the oldest blocks to an SSD set, not deleted. Cases: no cache; fixed prompt start; fixed start with a restart at turn 20 (RAM lost); fixed start with a small RAM tier (120 blocks) so most blocks live on SSD; the same with a restart at turn 20; one note added near the top at turn 5; a fresh note each turn placed after the system prompt and tools; tool list reordered each call. Wait time = tokens read ÷ an assumed 500 tokens a second.

**Capabilities tested:** the prefix-match rule and two-tier cache as the README describes them; which client habits defeat it.

**Capabilities not tested:** oMLX itself, because it needs macOS on Apple Silicon and no run place has one; real read speed on any Mac, model quality and tool calling, for the same reason; whether RAM blocks are written to SSD before a restart (the README says the cache survives a restart; our script keeps only blocks already moved to SSD, so the restart case is a worst case); the source code, because running code from the repo is outside unattended limits.

**Output:** `sim_results.txt` (one table per case).

**Settings:** block size 256 tokens (Assumed; the README says only "block-based, inspired by vLLM"); read speed 500 tokens a second (Assumed, for scale only; the percentages do not depend on it).

**Machines and versions:** the night run's cloud workspace (Linux x86-64, no Mac, no graphics card), Python 3.13; oMLX pages as published on 2026-12-14.

**What we measured:** tokens read per turn, the share of the prompt that is, blocks restored from SSD, and totals over 30 turns.

**Side checks:** the MLX framework oMLX pins (0.32.5) does ship Linux wheels on PyPI, but oMLX itself is tagged macOS-only and pulls several dependencies straight from GitHub commits (Tested read of PyPI; Published `pyproject.toml`).

**Saved test files:** none kept; they lived only in the night run's workspace (not in this repo).

## 04 Results by test environment

### Prefix-cache simulation (own script, cloud workspace)

prefix_sim.py · 8 cases · 30 turns · **Verdict: Shelf**

Output: `sim_results.txt`

- **Time:** under 0.3 s per case (Tested).
- **Cost:** \$0 (Tested).
- **No cache:** turn 2 reads 26,000 tokens (~52 s), turn 12 56,000 (~112 s), turn 30 110,000 (~220 s); 1,995,000 over 30 turns (Tested in simulation). The growth matches the video's account of waits climbing turn after turn (Published as the speaker's account).
- **Fixed prompt start:** after turn 1 every turn reads about 3,000–3,250 tokens (~6 s), flat to turn 30; 113,656 in total (Tested in simulation).
- **Small RAM tier:** same totals; by turn 30, 297 blocks per turn come back from SSD instead of being read again (Tested in simulation).
- **Restart at turn 20:** with all blocks in RAM, turn 20 reads everything again (80,000); with most on SSD, turn 20 reads 60,544 (76%); either way turn 21 is back to ~3,100 (Tested in simulation, worst case).
- **One note near the top at turn 5:** one full re-read at turn 5, then flat again (Tested in simulation).
- **A fresh note each turn after the system prompt and tools:** 24% re-read at turn 2, 65% at turn 12, 82% at turn 30; 1,421,928 in total (Tested in simulation). The maker's 0.8.6rc2 notes give 137K of 170K (81%) re-read per turn for Claude Code before the fix (Published).
- **Tool list reordered each call:** 55% re-read at turn 2, 88% at turn 30; 1,644,280 in total (Tested in simulation).
- **Quality:** the cache design does what it claims only while the prompt start stays the same, token for token (Tested in simulation).
- **Verdict:** Shelf.
- **Verdict note:** The design holds up. Come back when a 32 GB or larger Apple Silicon Mac is set aside for block 11; then the real test the brief names.

### Desk re-check (maker's pages and PyPI)

github.com/jundot/omlx releases, README, pyproject, licence · **Verdict: Shelf**

Output: none

- **Version:** stable 0.8.5 (2026-12-04); release candidates 0.8.6rc1 (2026-12-07) and 0.8.6rc2 (2026-12-13), with DMGs for macOS 26/27 and macOS 15 (Published).
- **Licence:** Apache-2.0, unchanged (Published).
- **Price:** free (Published).
- **Claude Code cache fix:** in 0.8.6rc2 only; the stable 0.8.5 does not have it (Published).
- **Other cache fixes in 0.8.6rc2:** the SSD cache keeps its read order across restarts so shared system prompts are not evicted first; image requests no longer push out the system prompt's blocks (Published).
- **Install:** not on PyPI; DMG, Homebrew or source on macOS only (Tested for PyPI; Published for the rest).
- **Verdict:** Shelf.
- **Verdict note:** Nothing found today changes it.

## 05 Use cases

### Now

- None in the stack: no Mac and no local model server (Assumed).
- The idea is usable now: any client of a prefix-cached model gets the most reuse by keeping system prompts and tool lists in a fixed order and adding new material at the end (Tested in simulation; Assumed that it carries over to other servers).

### Later

- A Claude Code session on a set-aside Mac doing the long, routine half of a build (edits, test reruns, first reads) on an open model through oMLX's Anthropic endpoint, while Claude plans and the checker grades, so long loops do not use the weekly Claude pool and the wait stays flat (Assumed).

### Cannot

- Run on Linux, Windows or the PC (Published).
- Make a model write faster or better; it only shortens the wait before an answer starts (Published).

## 06 Requirements check

It serves no listed speed run (arch renders, family arcade, game dev, maker build, Revit model states): not this tool's job. Shelf with a when (Assumed).

## 07 Risks and cover

- **Stable release lacks the Claude Code cache fix.** Cover: use 0.8.6 once it is stable, or pin rc2 for the test, and watch the dashboard's cache panels grow turn by turn (Published fix; Assumed cover).
- **Client habits wipe the cache.** A note placed near the top or a reordered tool list re-reads most of the prompt every turn. Cover: keep the prompt start fixed (Tested in simulation).
- **Several dependencies come straight from GitHub commits**, and Trust Remote Code is needed for some models (Qwen4, ERNIE 5.5), which runs model code with the server's rights. Cover: install the DMG, and leave Trust Remote Code off except for a named model (Published).
- **Network exposure.** Cover: keep it on localhost or require an API key before any tunnel (Published).
- **Releases ship several times a week.** Cover: pin a version for each test (Published).

## 08 If adopted

- **What gets built:** oMLX as block 11's server on a set-aside Apple Silicon Mac, headless, with a Claude Code session calling it for routine work (Assumed).
- **Dollars:** none for the software; the Mac is block 11's cost and needs a yes to the figure (Published for the software).
- **Charles's hours:** none beyond the machine decision (Assumed).
- **Proof of done:** a 30-turn tool-calling session on the real server where the wait stays flat after turn 1 and the cache panels grow instead of resetting (Assumed).

## 09 Sources

- Discovery Brief: Fast Local Model Server for Long Agent Sessions on a Mac - oMLX (`omlx`), 2026-12-14.
- [oMLX releases (0.8.5, 0.8.6rc1, 0.8.6rc2)](https://github.com/jundot/omlx/releases), read 2026-12-14.
- [oMLX README](https://github.com/jundot/omlx), read 2026-12-14.
- [oMLX pyproject.toml and LICENSE](https://github.com/jundot/omlx), read 2026-12-14.
- [PyPI: omlx (not found) and mlx 0.32.5](https://pypi.org/project/mlx/0.32.5/), read 2026-12-14.
- Not tested, and why: oMLX itself, real read speeds, model quality and tool calling all need an Apple Silicon Mac, which no run place has; the source was read, not run, as unattended limits require. The hands-on part is a simulation of the published design, so its numbers show the shape of the effect, not a Mac's real timings.
