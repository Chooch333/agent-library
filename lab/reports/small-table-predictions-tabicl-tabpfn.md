---
title: "Predictions from Small Tables - TabICL and TabPFN"
type: rd-report
brief: tabular-foundation-models
reviewed: 2026-12-21
test_date: 2026-12-21
test_completed: 2026-12-21
status: draft
tools: [tabicl, tabpfn]
report_url: ""
clips: []
clips_home: "Test kit (scripts, run commands, timing table and the blocked-download log) in the private Chooch333/arch-renders repo, lab/small-table-predictions-tabicl-tabpfn/test-kit.md; not in this repo"
draft: true
---
# Predictions from Small Tables

## TabICL 2.2.1 (TabICLv2 checkpoint 2026-02-12) · TabPFN package 10.5.0 (local) and hosted API (TabPFN-4-Plus)

**Test problem:** Study whether TabICL and TabPFN can be installed and driven by Claude in the night run's cloud workspace, how long a prediction takes on its CPU, and what still stands between them and a test on the stack's own run history.

**Test date:** 2026-12-21

**Test completion date:** 2026-12-21

**Rev history:**

0.  **2026-12-21** First report, unattended (night run)

**Report status:** Draft

Evidence key: Tested (we ran it and measured it), Published (from the maker's own documentation), Assumed (our judgment, not yet checked).

## 01 Tech description

A **tabular foundation model** is a model pre-trained on a very large number of made-up tables so that it has learned how to learn from a table. You hand it the known rows and the rows to fill in, and it predicts the missing column (a category or a number) in one pass, with no training or tuning per table. This is called in-context learning (Published, from the brief).

- **TabICL** (INRIA, soda-inria team): a Python package, `pip install tabicl`, with scikit-learn-style `fit` / `predict` (scikit-learn is the standard Python machine-learning library). Version 2.2.1, released 2026-12-04, runs the TabICLv2 checkpoint dated 2026-02-12 (Published, re-read today; Tested: installed and its default checkpoint name read from the package). BSD-3 licence; one folder (`forecast`) is Apache 2.0 code taken from Prior Labs (Tested: package metadata). The model has 27.6 million parameters, a 110 MB checkpoint (Tested: built from the package's default architecture). Its weights download only from Hugging Face (`jingang/TabICL`), with no sign-in (Tested: package source; Published).
- **TabPFN** (Prior Labs): a Python package, `pip install tabpfn`, version 10.5.0, code under Apache 2.0 (Tested: package metadata). Its default model is TabPFN-3.5, whose weights sit in a gated Hugging Face repo that needs a sign-in and acceptance of a non-commercial licence; the older TabPFN-2 weights have a public fallback download on Google Cloud Storage (Tested: package source and the error it raised). Prior Labs also runs a hosted API, a Python client and a remote MCP connector (the standard plug for agent tools), signed in with OAuth, now serving TabPFN-4-Plus (Published, pricing page re-read today).

The line goes back to 2022 for TabPFN and to 2025 for TabICL (Published, from the brief).

### How it runs

- **Where:** TabICL and local TabPFN run inside a Python process on any machine; a GPU is optional for small tables and TabICL falls back to CPU by itself (Published; Tested: `device="cpu"` ran). Hosted TabPFN runs on Prior Labs' servers (Published).
- **Subscription cost:** TabICL $0. TabPFN local weights: free for non-commercial use only; a commercial licence is "book a demo". Hosted TabPFN: a free tier with daily and monthly limits, including the MCP connector and TabPFN-4-Plus; the pricing FAQ says the API allows commercial use "within our Terms of Service" (Published, re-read today). Paid Pro and Max plans have no listed price (Published).
- **Cost to run:** $0 on the workspace CPU (Tested for the package; the real weights did not load, see section 04).
- **How Claude controls it:** a Python script, no screen, no sign-in for TabICL (Tested: install and the full `fit` / `predict_proba` path ran with a stand-in checkpoint). Hosted TabPFN needs an OAuth sign-in or an API key (Published); not tried, as unattended runs use no accounts.
- **Needs:** Python 3.10 or newer, PyTorch, about 1.3 to 4 GB of memory for 200 to 5,000 rows on CPU (Tested), and a run place that can reach `huggingface.co` once to fetch the weights (Tested: the night workspace cannot).
- **Install size:** 5.7 GB, because the default PyTorch wheel from PyPI brings GPU (CUDA) libraries; the smaller CPU-only wheel comes from PyTorch's own download site, which the night workspace cannot reach (Tested).

## 02 Findings

Both packages install from PyPI and are driven by plain Python with no screen, but **neither model could predict anything in the night workspace**, because their weights download from hosts it cannot reach: TabICL's from Hugging Face (blocked), TabPFN's default from a gated Hugging Face repo that also needs a sign-in, and TabPFN-2's public fallback from Google Cloud Storage (blocked) (Tested). So accuracy against a trees baseline, the brief's main question, is still untested. To answer the second question, how long TabICL takes on this CPU, the run built the package's default TabICL architecture with random weights and timed it through the normal interface: with the default 8-way ensemble, 200 known rows took 2 s and 1,000 rows took 6 s to 18 s (10 to 50 columns), against well under a second for gradient-boosted trees; a single pass is 3 to 10 times faster (Tested, timing only; real weights are the same size, Assumed). Today's re-check settles one fact the brief left open: Prior Labs' FAQ now says the free hosted API allows commercial use within its terms (Published). The stack's own first-look history holds about 60 filed items (Tested, repo search, approximate), well short of the brief's 200 labelled outcomes. Route to adopt: rerun the kept accuracy script where Hugging Face is reachable, then the brief's time-split test once a stack table is big enough. Verdicts: **Shelf** for both (unchanged; nothing needs them yet).

**0 of 3** weight downloads reached from the night workspace (TabICL, TabPFN-3.5, TabPFN-2 fallback) (Tested)

**2 s / 6 s / 62 s** TabICL on 2 CPU cores, 8-way ensemble, for 200 / 1,000 / 5,000 known rows, 200 rows predicted (Tested, random weights)

**About 60** filed first looks in the stack's own history, against about 200 needed (Tested, approximate)

### Inputs the workflow must supply

- A table with a known history: one row per past item, the outcome column, and a date column so the split can follow time.
- At least about 200 labelled rows with about 30 of the rarer outcome (from the brief, Assumed).
- A run place that reaches `huggingface.co` once, or a weights file placed by hand at the path the package names (Tested: `model_path` with `allow_auto_download=False` loads a local file).

### Harness the Total Harness project needs to build

- A one-time copy of the TabICL checkpoint (110 MB, BSD-3) to private storage the run places can reach, loaded through `model_path`, so no run depends on Hugging Face (Assumed; the local-file route Tested).
- The CPU-only PyTorch wheel, or a cached environment, so each run does not pull 5.7 GB (Assumed).
- An export of first-look and night-run outcomes with consistent columns, from project-state or the yt-relay queue (Assumed).
- The short "predict from a table" skill from the brief: time split, trees baseline always shown beside the model (Assumed).

## 03 Experiment parameters

We tried the brief's "Test run, if we do one" in the night run's cloud workspace: install both packages, run TabICL against a trees baseline on scikit-learn's bundled sample tables, and try TabPFN's local route; when the weights would not download, we timed TabICL's own architecture with random weights instead.

**Test input:** scikit-learn's bundled breast-cancer table (569 rows, 30 columns, two classes) and diabetes table (442 rows, 10 columns, a number) for accuracy; made-up random tables (200 to 5,000 rows, 10 to 50 columns) for timing. No stack data, no accounts.

**The test:** `run_test.py`: trees against TabICL at 16, 50 and 200 known rows (three seeds each) and a 300-row regression; stopped at the weights download. `timing_proxy.py`: builds TabICL's default architecture with random weights, saves it as a checkpoint, loads it through `model_path`, and times `fit` plus `predict_proba` on 200 rows with 1 and 8 ensemble members. TabPFN: default model, then `ModelVersion.V2` through its public fallback.

**Capabilities tested:** install from PyPI; licence from package metadata; CPU-only run; the scikit-learn control route end to end; loading a local checkpoint with downloads off; time and memory by table size; where each package fetches its weights and whether that needs a sign-in.

**Capabilities not tested:** accuracy of either model (weights unreachable); a time-ordered split (same); the TabPFN hosted API and MCP connector (needs a sign-in, not allowed unattended); the community `tabicl-mcp` server (also needs the weights); regression, SHAP explanations and forecasting add-ons (no weights); a GPU (none here).

**Output:** timing table and blocked-download log, kept in the test kit.

**Settings:** TabICL defaults except `device="cpu"` and `n_estimators` 1 or 8 (8 is the default); trees: scikit-learn `HistGradientBoostingClassifier` defaults.

**Machines and versions:** night run cloud workspace, Linux, 2 CPU cores, 7 GB memory, Python 3.13.18, PyTorch 2.16.0 (PyPI wheel, run on CPU), scikit-learn 1.10.0, NumPy 2.5.5, `tabicl` 2.2.1, `tabpfn` 10.5.0.

**What we measured:** install time and size, seconds for `fit` plus prediction of 200 rows, peak process memory, and the outcome of each weights download.

**Side checks:** Prior Labs pricing page and TabICL's releases page and Hugging Face card re-read today. The stack's own history sized by a repo search of the yt-relay queue and posts for filed first looks (about 25 videos and 34 posts; approximate, search index).

**Saved test files:** `Chooch333/arch-renders` (private), `lab/small-table-predictions-tabicl-tabpfn/test-kit.md`: both scripts, commands, the timing table and the download errors. The random-weights checkpoint was not kept (it predicts nothing).

## 04 Results by test environment

### TabICLv2, local package on the workspace CPU

`tabicl` 2.2.1 · PyTorch 2.16.0 on 2 CPU cores · **Verdict: Shelf**

- **Time:** install 59 s. With random weights, 8-way ensemble: 2.0 s for 200 rows by 10 columns, 6.3 s for 1,000 by 10, 18.1 s for 1,000 by 50, 62.4 s for 5,000 by 20; single pass 0.6 s, 0.9 s, 1.9 s, 6.5 s. Trees on the same tables: 0.04 s to 0.24 s (Tested).
- **Cost:** $0; 5.7 GB installed; peak memory 1.3 GB at 200 rows, 4.1 GB at 5,000 rows (Tested).
- **Quality:** not measured. The real checkpoint did not download (`huggingface.co` refused by the workspace's network settings), so no prediction from the trained model was made (Tested).
- **Verdict note:** the control route and CPU speed fit a nightly job on a few hundred rows; accuracy waits on a run place that reaches Hugging Face, and on a big enough stack table.

### TabPFN, local package on the workspace CPU

`tabpfn` 10.5.0 · default TabPFN-3.5, fallback TabPFN-2 · Not run · **Verdict: Shelf**

- **Time:** install 4 s on top of PyTorch (Tested).
- **Cost:** $0 (Tested).
- **Quality:** untested. The default TabPFN-3.5 weights raised a "gated repo" error (they need a Hugging Face sign-in and acceptance of a non-commercial licence); the TabPFN-2 fallback from Google Cloud Storage was refused by the workspace's network settings (Tested).
- **Verdict note:** locally, only TabPFN-2 weights are both downloadable without a sign-in and usable by a company (with attribution); the newer local weights are non-commercial (Published).

### TabPFN, hosted API and MCP connector

TabPFN-4-Plus on Prior Labs' servers · Not run · **Verdict: Shelf**

- **Time / Cost / Quality:** untested; it needs an OAuth sign-in or API key, which an unattended run does not use. Free tier with daily and monthly limits; commercial use allowed within the terms of service (Published, re-read today).
- **Verdict note:** the easiest route from a chat, once Charles signs in once; data leaves the workspace.

**Comparison:** no image; the timing table lives in section 04 and the test kit.

## 05 Use cases

### Now

- None needed today. Nothing in the stack asks a prediction question of a table yet (Assumed, from the brief).

### Later

- Score queued first looks or night-run jobs for likely failure from their own history, once that history reaches about 200 labelled rows (Assumed; the CPU time for that size Tested at about 2 s).
- One-off "given this history, what next?" questions from a CSV in a chat, with a held-out score beside a trees baseline (Assumed).
- Pass or fail for a new printer or bench setting from a small table of past runs (blocks 18 and 10) (Assumed).

### Cannot

- Run in the night workspace as it is today: the weights cannot be fetched there (Tested).
- Predict from text, images or very large tables (above about 100,000 rows trees win) (Published, from the brief).
- Explain why something happened; it predicts, and explanations come from add-ons (Assumed).

## 06 Requirements check

| Speed run | Answer | Path |
|---|---|---|
| arch-renders | **Not this tool's job** | It predicts table values; it makes no renders (Assumed). |
| revit-model-states | **Not this tool's job** | Same (Assumed). |
| family-arcade | **Not this tool's job** | Same (Assumed). |
| game-dev | **Not this tool's job** | Same (Assumed). |
| maker-build | **Not this tool's job today** | A later build that logs print or sensor results could predict the next outcome; conceptual path only (Assumed, from the brief). |

It serves no listed speed run, so it waits for its blocks (10, 16, 18) and for a stack table with a prediction question (Assumed).

## 07 Risks and cover

- **Weights live on hosts the night workspace cannot reach.** Shown for all three downloads (Tested). Cover: keep a private copy of the TabICL checkpoint and load it with `model_path` (Tested route), or run on lab-run (Assumed).
- **Heavy install.** 5.7 GB per fresh environment from the default PyTorch wheel (Tested). Cover: the CPU-only wheel or a cached environment (Assumed).
- **Licence split at Prior Labs.** Local TabPFN-3.5 and later are non-commercial; the hosted API allows commercial use within its terms (Published). Cover: TabICL (BSD-3) for anything connected to work (Published).
- **Data leaves the workspace** with the hosted TabPFN connector (Published). Cover: local TabICL for anything that is not the stack's own operating data (Assumed).
- **Misleading accuracy on time-ordered data** (Published, from the brief). Cover: always split by time and show a trees baseline (Assumed).
- **Slow growth with wide tables.** Time rose about threefold from 10 to 50 columns at 1,000 rows (Tested, random weights). Cover: keep the default ensemble only where a few seconds per run is fine; use 1 member for quick checks (Assumed).
- **Version churn at Prior Labs.** The hosted model is now TabPFN-4-Plus while the open weights are 3.5 (Published). Cover: pin the version in any test (Assumed).

## 08 If adopted

- **What gets built:** a private copy of the TabICL checkpoint; a cached CPU-only Python environment; the "predict from a table" skill (time split, trees baseline, short report); an export of first-look and night-run outcomes.
- **Dollars:** $0 (BSD-3 weights on CPU; Prior Labs' free tier only if the connector is wanted) (Published; Assumed for the export).
- **Your hours:** none for TabICL; about 10 minutes to sign in to Prior Labs if the connector is wanted (Assumed, from the brief).
- **Proof of done:** on one stack table of at least about 200 labelled rows, a time-split held-out score that beats the trees baseline, filed with the report (Assumed).

## 09 Sources

- Discovery Brief: Predictions from Small Tables - Tabular Foundation Models (TabPFN, TabICL) (tabular-foundation-models), 2026-12-21.
- priorlabs.ai/pricing (re-read 2026-12-21: free tier, TabPFN-4-Plus hosted, TabPFN-3.5 open weights non-commercial, API commercial use within terms)
- github.com/soda-inria/tabicl/releases (re-read 2026-12-21: 2.2.1 latest, 2026-12-04)
- huggingface.co/jingang/TabICL (re-read 2026-12-21: TabICLv2 card)
- PyPI `tabicl` 2.2.1 and `tabpfn` 10.5.0 (installed 2026-12-21); the packages' own source for weight hosts, the gated-model error and the public fallback
- yt-relay queue and posts, searched 2026-12-21 for filed first looks (approximate count)
- The talk, TabArena, the MCP docs and the outside write-ups: carried from the brief, not re-read.
- Not tested: accuracy of either model, a time-ordered split, the hosted TabPFN API and MCP connector, `tabicl-mcp`, add-ons and a GPU; see section 03.
- Test kit: `Chooch333/arch-renders` (private), `lab/small-table-predictions-tabicl-tabpfn/test-kit.md`.
