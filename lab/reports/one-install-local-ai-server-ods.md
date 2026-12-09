---
title: "A Whole Local AI Server in One Install - ODS (Osmantic Deployment System)"
type: rd-report
brief: ods
reviewed: 2026-12-09
test_date: 2026-12-09
test_completed: 2026-12-09
status: draft
tools: [ods]
report_url: ""
clips:
  - env: "Installer read for an unattended run (main branch, static read)"
    anchor: installer
    file: installer_unattended_read.txt
  - env: "Model catalog read (free JSON, cloud workspace)"
    anchor: catalog
    file: catalog_summary.txt
clips_home: "The night run's own cloud scratch folder (installer_unattended_read.txt, catalog_summary.txt); not kept after the run and not in this repo. Both are re-made in under a minute from the maker's public repo."
draft: true
---
# A Whole Local AI Server in One Install

## ODS (Osmantic Deployment System) · main branch, source version 3.0.0, read at commit 84dd3f1 (2026-12-06)

**Test problem:** Find out, for free and without running it, whether ODS's installer can finish with no screen and no answers typed in, how much disk it would want on a CPU-only test machine, and whether the model it would pick there is fit to answer through its OpenAI-style endpoint.

**Test date:** 2026-12-09

**Test completion date:** 2026-12-09

**Rev history:**

0. 2026-12-09 · First report, unattended (night run)

**Report status:** Draft

Evidence key: Tested (we ran it and measured it), Published (from the maker's own documentation), Assumed (our judgment, not yet checked).

## 01 Tech description

ODS is a free installer from Osmantic that turns one Linux machine, Apple Silicon Mac, or Windows PC (through WSL2, a Linux inside Windows) into a private AI server. One command detects the hardware, picks an open-weights model that fits (a model whose files anyone can download and run), makes passwords, and starts a model server (llama.cpp's `llama-server`, or vLLM on some NVIDIA cards), a dashboard and a chat page. Add-ons cover local web search (SearXNG), document search (Qdrant), n8n workflows, voice, image generation (ComfyUI), agents and monitors (Published, README, read 2026-12-09). Original ODS code is Apache-2.0, so a company may use it; the bundled chat agent (Portal, code name Pixel) may be used only inside ODS; models and bundled services keep their own licences (Published, LICENSING.md, read 2026-12-09). The source reports version 3.0.0 on a "development" channel; the maker removed its pre-release label on 2026-11-29, but there is still no signed release (Published, manifest.json, README and commit list, read 2026-12-09). It is young and fast-moving; that is said once, here.

### How it runs

- **Where:** on the machine it installs onto, with Docker; Linux with NVIDIA or AMD Strix Halo is the main target, Apple Silicon and WSL2 are supported, CPU-only Linux falls back to a small "Tier 0" setup (Published, README and installer).
- **Subscription cost:** none for local mode (Published).
- **Cost to run:** free software; the machine is the cost. Cloud and hybrid modes call paid model providers (Published).
- **How Claude controls it:** a command line (`ods status`, `ods enable`, `ods model`) and an installer with a `--non-interactive` switch, so no screen is needed after install (Published, installer help text, read 2026-12-09). The install needs `sudo` (Published).
- **Needs:** Docker and Compose, about 15 to 150 GB of disk by tier, NVIDIA driver 570 or newer on NVIDIA (Published).

## 02 Findings

The installer is built to run unattended: it has `--non-interactive`, `--dry-run`, `--preflight-only` and `--summary-json` (a machine-readable install report), and in non-interactive mode a shortfall in disk, memory or ports only warns and carries on, it never stops (Tested read of the installer). That corrects the brief's worry that a lab-run machine's small disk would stop it at a 30 GB check: it would warn and continue, and the real risk is running out of disk mid-download. On a CPU-only machine with 12 GB of memory or more it picks Tier 1 (30 GB disk wanted); under 12 GB it picks Tier 0 (15 GB) (Tested read). The model side is weaker than the brief assumed for a small test: the maker's own catalog marks the 2-billion-parameter starting model "not agent viable" and its use through the OpenAI-style chat route "unsupported until revalidated", and only 3 of its 61 models carry an explicit tool-calling setting, all vLLM models for large NVIDIA cards; the llama.cpp entries a small machine gets do not say either way (Tested read of the catalog). So a CPU-only test would prove the install path, not that a Claude Code session gets a useful tool-calling endpoint. ODS stays **Shelf**: nothing in the stack runs a local model and block 11 has no machine.

**4** installer switches for running with no one there: non-interactive, dry run, checks only, and a JSON summary (Tested read)

**3 of 61** catalog models carry an explicit tool-calling setting, none for a small machine; the small starting model is marked "not agent viable" (Tested read)

**15 / 30 GB** disk the installer wants on a CPU-only machine (under / over 12 GB of memory); a shortfall warns, it does not stop (Tested read)

### Inputs the workflow must supply

- A machine set aside for block 11 with Docker, and enough disk for its tier (Published).
- The install switches: `--non-interactive`, the add-ons wanted (`--recommended` adds SearXNG and the LiteLLM gateway), and `--summary-json` to read the result (Published).
- A pinned ODS commit after the 2026-09-24 security fix (Published).

### Harness the Total Harness project needs to build

- Block 11's first server, installed by ODS with search (Assumed).
- A check after install that sends one tool-calling request and one search-backed question, since the installer's own health phase checks that the model answers, not that it calls tools (Tested read of the health phase; Assumed for the need).

## 03 Experiment parameters

We read ODS's installer and model catalog as data in the night run's cloud workspace and wrote small scripts to summarise them. Nothing from the repo was run.

**Test input:** ODS `main` at commit 84dd3f1 (2026-12-06): `ods/install.sh`, `ods/install-core.sh`, `ods/installers/phases/02-detection.sh`, `04-requirements.sh`, `12-health.sh`, `ods/docker-compose.cpu.yml`, `ods/config/model-library.json` (187 KB), `manifest.json`, `LICENSING.md`, `SECURITY.md`, `CHANGELOG.md`, fetched from the maker's public repo (Tested for the fetch).

**The test:** (1) list the installer's switches and follow what an unmet requirement does when `--non-interactive` is set; (2) find how a CPU-only machine is given a tier and how much disk each tier wants; (3) count catalog models with a pinned file checksum, a tool-calling setting and a licence field, and read the app-fitness notes on the two models a small machine would get.

**Capabilities tested:** the unattended install path as written; the disk and tier rules; the catalog's model picks and its own fitness evidence; licence and release status re-checked today.

**Capabilities not tested:** running the installer, because it asks for `sudo`, installs system pieces and comes from a branch with no signed release (unattended mode never runs such code); the endpoint answering a tool call and local search answering through it, because both need a running install; a graphics-card machine, because none is in reach; a lab-run install, because unattended mode starts no workflow runs; the security advisory page itself, because this workspace's network refused it (the security policy was read instead).

**Output:** `installer_unattended_read.txt` (the switches and rules quoted with line numbers) and `catalog_summary.txt` (61 models by size, memory and context).

**Settings:** none; static read.

**Machines and versions:** the night run's cloud workspace (no graphics card, no Docker), Python 3, curl; ODS source version 3.0.0 at commit 84dd3f1.

**What we measured:** fetch time; switch and rule presence; model counts.

**Side checks:** 55 of 61 catalog models pin their file by SHA-256 checksum; licence is filled for only 5 (Tested). The pinned CPU model server image is a llama.cpp build fixed by digest (Tested read).

**Saved test files:** the night run's scratch folder only (see `clips_home`); not kept.

## 04 Results by test environment

### Installer read for an unattended run (main branch, static read)

install-core.sh + phases 02, 04, 12 · **Verdict: Shelf**

Output: `installer_unattended_read.txt`

- **Time:** under 1 s to fetch each file (Tested).
- **Cost:** \$0 (Tested).
- **Unattended switches:** `--non-interactive`, `--dry-run`, `--preflight-only`, `--summary-json`, `--no-bootstrap`, `--recommended` (SearXNG, LiteLLM, Token Spy) (Tested read).
- **Unmet requirements:** disk, memory and port shortfalls set a flag and print "Installation may have limited functionality"; only an interactive run asks to continue (Tested read).
- **Tiers on CPU only:** under 4 GB of graphics memory and under 12 GB of system memory → Tier 0, 15 GB disk; otherwise Tier 1, 30 GB (Tested read).
- **Health phase:** waits for the model server's health check and sends a warm-up chat request; no tool-call check found (Tested read).
- **Quality:** a careful, well-commented installer with a checks-only mode, which makes a later lab-run test cheap to attempt (Assumed).
- **Verdict:** Shelf.
- **Verdict note:** The install path looks ready for an unattended run; nothing needs it until block 11 has a machine.

### Model catalog read (free JSON, cloud workspace)

config/model-library.json · 61 models · **Verdict: Shelf**

Output: `catalog_summary.txt`

- **Time:** 0.4 s to fetch, under 0.1 s to query (Tested).
- **Cost:** \$0 (Tested).
- **Small machines:** the 2B starting model (1.3 GB) passed the maker's own agent chat test on six hosts, but is marked "not agent viable" and "unsupported until revalidated" for OpenAI-style app chat and for its deep-research tool (Tested read of Published fleet results, 2026-07-27).
- **Next size up:** Qwen3.5 9B (5.8 GB) was verified for its chat page on one host; that record expired 2026-10-21 (Tested read).
- **Tool calling:** 3 of 61 models carry an explicit tool-calling setting, all on the vLLM engine for large NVIDIA cards (Qwen3.8 Flash Next, Qwen3.6 35B-A3B, GLM 5.3 Flash, 23 to 205 GB); the llama.cpp entries do not say either way, so tool calls on them stay a test question (Tested read).
- **Quality:** every model entry carries dated, host-named test evidence, which is better than most bundles (Assumed).
- **Verdict:** Shelf.
- **Verdict note:** A small machine gets a model the maker itself does not call fit for agent work; a real test needs a graphics card that holds a mid-size model.

No comparison image: both environments are reads, not outputs to look at.

## 05 Use cases

### Now

- Nothing in the stack runs a local model, so nothing to install it for (Assumed).
- Its catalog's per-model fitness notes can be read for free when picking a model for block 11 (Tested).

### Later

- Stand up block 11 in one unattended step on a machine set aside for it, with local search beside the model, and read the result from `--summary-json` (Published switches; Assumed fit).
- A lab-run checks-only install (`--preflight-only`, then `--non-interactive --no-bootstrap`) to prove the install path before any machine is bought (Assumed).

### Cannot

- Give a useful tool-calling endpoint on a CPU-only or small machine: the small models are marked unfit by the maker (Tested read).
- Run without Docker and `sudo` on the target machine (Published).

## 06 Requirements check

It serves no listed speed run (arch renders, family arcade, game dev): not this tool's job. Its ComfyUI add-on needs a graphics-card machine the arch renders chain does not have. Shelf with a when (Assumed).

## 07 Risks and cover

- **Security advisory GHSA-vqpg-pvjj-4cmq:** releases up to the v3.0.0 tag let a page from another site take over the dashboard's admin interface; fixed on `main` 2026-09-24, and the security policy now rejects cross-site requests and non-local host names. Cover: install from a pinned `main` commit after the fix, keep it bound to the machine itself, no `--lan` (Published).
- **No signed release:** the one-line installer pulls `main`. Cover: pin a commit with `ODS_REF`; note the bootstrap script itself still comes from `main`, so use the manual clone at a pinned commit (Published).
- **Disk shortfall does not stop it:** unattended, it warns and continues, so it can fail mid-download. Cover: check free disk against the tier first, or run `--preflight-only` (Tested read).
- **Installs system pieces with `sudo`:** Cover: only on a machine set aside for block 11 (Published that it does; Assumed cover).
- **Cloud and hybrid modes spend money:** Cover: local mode only (Published).

## 08 If adopted

- **What gets built:** block 11's first server, installed by ODS with `--non-interactive --recommended`, plus a check that sends one tool call and one search-backed question (Assumed).
- **Dollars:** none for the software; the machine is block 11's cost and needs Charles's yes (Published for the software).
- **Charles's hours:** none beyond deciding on the machine (Assumed).
- **Proof of done:** `ods status` all healthy, `--summary-json` saved, and the endpoint answers a tool-calling request and a search-backed question (Assumed).

## 09 Sources

- Discovery Brief: A Whole Local AI Server in One Install - ODS (Osmantic Deployment System) (`ods`), 2026-12-09.
- [ODS README, manifest.json, LICENSING.md, SECURITY.md, CHANGELOG.md](https://github.com/Osmantic/ODS), read 2026-12-09.
- [ODS installer: install.sh, install-core.sh, installers/phases/02-detection.sh, 04-requirements.sh, 12-health.sh](https://github.com/Osmantic/ODS/tree/main/ods/installers/phases), read 2026-12-09.
- [ODS model catalog, config/model-library.json](https://github.com/Osmantic/ODS/blob/main/ods/config/model-library.json), read 2026-12-09.
- ODS commit list (newest 84dd3f1, 2026-12-06; pre-release label removed 2026-11-29), read 2026-12-09.
- Not reached: the advisory page GHSA-vqpg-pvjj-4cmq (network refused); its content is carried from the brief and the security policy.
