---
title: "Predictions from Small Tables - Tabular Foundation Models (TabPFN, TabICL)"
type: discovery-brief
mode: unattended
discovered: 2026-12-21
tools: [tabpfn, tabicl]
brief_url: ""
draft: false
---
# Predictions from Small Tables - Tabular Foundation Models (TabPFN, TabICL)

Discovery Brief · 2026-12-21 · written unattended by the first look (no chat, no questions)

From a shared YouTube video: a podcast interview (The Information Bottleneck) with David Holzmüller, a researcher at INRIA, on which model to use for predictions from a table. Read from the video's transcript (automatic captions), not from watching it. The talk teaches one technique: tabular foundation models, and choosing among them with the TabArena leaderboard. Holzmüller's short answer to "which model should I try first" is to "go to tabarena.ai and look at the current leaderboard". This brief covers the two open models Claude could run or call today: TabPFN (Prior Labs) and TabICL (INRIA). Tags: Published = checked at the source today. Assumed = our judgment. Inferred = Claude's own answer to a question it would normally ask the owner. Nothing here is tested.

**Verdict · Shelf (both).** Come back when: **a stack table needs a prediction** (for example, which night runs or first looks will fail, from their own history) and that table holds **at least about 200 labelled outcomes with about 30 failures**, since today's night-run and first-look tables are likely only a few dozen rows, too small to separate these models from trees on a time split. Then **a test run** compares TabICL run locally and TabPFN called through its connector with a plain gradient-boosted-trees baseline on that table.

## What it is

A tabular foundation model is a model pre-trained on hundreds of millions of made-up (synthetic) tables so that it has learned *how to learn* from a table. You give it the known rows (the "context") and the rows to fill in, and it predicts the missing column (a category or a number) in one pass, with no training or tuning per dataset. This is called in-context learning, the same idea as giving a chat model examples in the prompt. (Published, the talk and the makers' pages)

- **TabPFN** (Prior Labs, Freiburg): `pip install tabpfn`, a scikit-learn-style `fit` / `predict` in Python. The default model in the repo is TabPFN-3.5, with a faster -Fast variant. A GPU is recommended. On a CPU only "moderate" tables are feasible: up to 5,000 rows for the 3.x models, 1,000 for older ones. It is also offered as a hosted API, a Python client and a **remote MCP server** at `api.priorlabs.ai/mcp/server`, signed in with OAuth. MCP (Model Context Protocol) is the standard plug for agent tools. The server works from Claude and has tools to upload a CSV, fit and predict, and predict inline on small tables. Extensions add explanations (SHAP), outlier detection and synthetic data. (Published)
- **TabICL** (INRIA, soda-inria team): `pip install tabicl`, the same scikit-learn-style calls. TabICLv2 (ICML 2026, checkpoint dated 2026-02-12) does classification and regression. The maker reports that, without tuning, it beats heavily tuned XGBoost, CatBoost or LightGBM on about 80% of TabArena datasets, works best from 300 to 100,000 rows and up to 2,000 columns, and auto-selects CPU when there is no GPU. Extras add time-series forecasting, SHAP explanations and fine-tuning. Open source including pre-training, under a permissive licence (BSD-3). (Published)
- **TabArena** (the leaderboard the talk recommends): a "living" benchmark from the AutoGluon team, which Holzmüller helped build. It has 51 curated datasets and 27+ methods including 10+ tabular foundation models. Its successor, BeyondArena, adds 142 datasets with time-ordered and grouped splits, so a model cannot look up near-duplicate rows. It is a reference to read, not a tool to run. (Published)

The talk's main points (the speaker's views, not checked):
- Tabular foundation models are the biggest change in the field in recent years.
- On tables much larger than about 100,000 rows, classic gradient-boosted trees or tuned neural networks (MLPs) still win.
- Splitting time-ordered data at random flatters some methods.
- In his team's own trial, a frontier chat model beat TabICLv2 with 8 example rows, and TabICLv2 won with 16.

(Published, the talk)

## Verdict by tool

| Tool | Verdict | Come back when |
|---|---|---|
| TabPFN (local package, hosted API and MCP connector) | Shelf | a stack table needs a prediction and holds at least about 200 labelled outcomes with about 30 failures, and a test run shows the free connector beats a trees baseline on a time split; local use of the 2.5+ weights only for non-commercial tables |
| TabICL (local package) | Shelf | a stack table needs a prediction and holds at least about 200 labelled outcomes with about 30 failures; test run first, running it locally in the chat workspace |

Not given rows: Google's TabFM (top of TabArena in the talk, but its weights are non-commercial and its supported route is paid BigQuery) and TabArena itself (a leaderboard to read, not a tool).

## Where it fits

- **Harness steps:** s09 Check for real (turning a small table of measurements into a prediction for the next try) and s10 Iterate alone (a run that predicts which of its own jobs will fail before it starts them). (Assumed)
- **Blocks:**
  - b18 Measured printer profile: predict a print's outcome from a small table of past settings and results.
  - b10 Electronics bench: predict from logged sensor readings.
  - b16 One skill per tool pack: a short "hand off to the table predictor" skill.

  (Assumed)
- **Stack parts:**
  - `project-state` and `graph-mirror` hold the stack's own tables. Examples are night runs, punch items and first-look outcomes in `rd-lab`. These are the obvious first inputs, read through `supabase-mcp`.
  - A predictor would sit beside `night-builds` / `overnight-runner` and `stack-advisor` as a "which of these is likely to fail or be worth it" signal.

  (Published from the stack briefing for the parts; Assumed for the fit)
- **It would replace:** nothing that runs today. No part of the stack makes statistical predictions from tables now. (Assumed)

## What we could use it for

- **Now:** nothing needs it today. It could answer one-off "given this history, what is likely next?" questions from a CSV in a chat, with honest held-out accuracy instead of Claude's own guess. (Assumed)
- **Later:**
  - Score the shelf before `night-builds` runs: predict from `project-state` rows which queued briefs or first looks will fail or come back thin, and run the risky ones first or flag them; gives `tabicl-mcp` a place next to `supabase-mcp` in a chat. (Inferred)
  - Rank `stack-advisor`'s ideas by how likely they are to be accepted, using past dispositions as the label, only above a trees baseline on a time split. (Inferred)
  - Measured printer profile (b18) and electronics bench (b10): predict pass or fail for a new setting from a small table of past runs; waits on b09/b10 and s09 measurements. (Assumed)
  - A forecast column in `graph-mirror` tables filled by a nightly job and read by the app; needs R&D (no nightly writer exists). (Assumed)
- **Cannot:** predict from text, images or very large tables (above roughly 100,000 rows; trees win there, Published, the talk). It cannot give more than 10 classes on some models without workarounds (Published). It cannot replace Claude's judgment on why something happened; it predicts, and its explanations come from add-ons. (Assumed)

**Use-case answers, Inferred** (unattended mode asks no one):
1. Which job: predictions from the stack's own small tables (run history, outcomes), not from outside data.
2. Hosted or local: local TabICL first, because nothing leaves the workspace and the licence is permissive. TabPFN's connector is second, for convenience from a chat.
3. Worth a test now: not until a table with a real question exists. Then one test run at $0.

## What we checked

What we read:
- the talk's transcript;
- the TabPFN, TabICL and TabArena GitHub pages;
- Prior Labs' MCP docs, pricing page and API rate-limit page;
- Google Research's TabFM post (2026-06-30) and its Hugging Face model card;
- the `tabicl-mcp` PyPI page;
- a DeepLearning.AI lesson page;
- the Haystack integration page.

The live TabArena leaderboard did not load through the page reader; its current ranking comes from the talk and Google's post.

Ground facts:
- **Age and activity:** TabPFN's line goes back to 2022, with a Nature paper in 2025. Its repo has 1,186 commits and three 2026 technical reports (3 and 3.5). TabICL dates from ICML 2025 (v1) and ICML 2026 (v2), with 147 commits. (Published)
- **Price:** TabPFN's hosted free tier comes with daily and monthly limits and includes the MCP. The default request limits are 60 predictions a minute and 1,500 an hour. TabICL is free. (Published)
- **Version:** Prior Labs' pages disagree on the hosted model (TabPFN-3.5-Plus on the MCP page, TabPFN-4-Plus on the pricing page). (Published)
- **Company use:**
  - TabPFN's code is Apache 2.0. The local 2.5, 2.6, 3, 3.5 and 3.5-Fast weights are under non-commercial licences, and commercial use needs a paid licence. The older TabPFN-2 weights are Apache 2.0 plus an attribution clause. Whether the hosted free tier covers commercial use is not stated on the pricing page. (Published; Assumed for the free tier)
  - TabICL is BSD-3 and allowed. (Published)
- **Runs with no screen:** yes for both. They are Python packages with no screen to drive, and the connector is remote. (Published)

Tech Scout seated by the night session (could_unlock and Later filled).

## What else does this job

- **Gradient-boosted trees** (XGBoost, LightGBM, CatBoost, or scikit-learn's own): the long-standing default. They are free and fast on a CPU, and they still lead on large tables, but they need tuning to do well. (Published, the talk and TabArena)
- **AutoGluon:** an automatic-ML tool that tunes and blends many models, now including foundation models. The talk calls it the way to squeeze out the most accuracy. (Published, the talk)
- **Google TabFM:** a 1.5-billion-parameter model that tops TabArena in the talk. Its weights are non-commercial. In BigQuery it runs as a SQL `AI.PREDICT` call, which is paid Google Cloud. (Published)
- **Claude alone:** reading a table and guessing. It is fine for a handful of rows, but it gives a plausible answer with no measured accuracy. (Assumed; the talk's trial puts the cross-over near 16 rows)

## What others are building with it

- **Gioia Blayer, `tabicl-mcp` 0.2.2, PyPI, 2026-07-31:** joined TabICL to Claude and ChatGPT as an MCP server, with tools to load a CSV, evaluate on held-out rows, predict, explain the main drivers and write an HTML report. It can run locally (`uvx tabicl-mcp`) or as a public or self-hosted Hugging Face Space. The README shows a worked churn example and links a sample report. (Published)
- **DeepLearning.AI course "Tabular Foundation Models for Data Science Agents", lesson "Building a Data Science Agent", 2026-11-11:** Claude Code joined to the TabPFN MCP server and a hand-off skill (when to call the predictor, never fit on the test set). It was shown working on a customer-churn table, including a top-10 list and a report against an XGBoost baseline. Prior Labs co-made the course. (Published)
- **Holzmüller and colleagues, in the talk (2026):** compared a frontier chat model with TabICLv2 on tiny tables. The chat model won at 8 rows and TabICL won at 16. It was a test in their own paper review, reported in words, not shown. (Published, the talk)

## Requirements check

It serves no listed speed run (arch renders, family arcade, game dev, maker build, Revit model states): not this tool's job today. A later maker build that logs sensor or print results could use it to predict the next outcome (conceptual path only). Shelf with a when, never Never. (Assumed)

## Risks and cover

- **Data leaves the workspace** with TabPFN's hosted API or connector, and with the public `tabicl-mcp` Space. Cover: use local TabICL (or a self-hosted `tabicl-mcp`) for anything that is not the stack's own operating data. (Published for where data goes; Assumed for the cover)
- **Licence:** the newer TabPFN weights forbid commercial use when run locally. Cover: TabICL for anything connected to work; read Prior Labs' terms before using the hosted free tier on such data. (Published)
- **Misleading accuracy on time-ordered data:** splitting history at random lets a model peek at near-identical rows, which the talk and TabArena both warn about. Cover: the hand-off skill always splits by time, and always reports a trees baseline beside the foundation model. (Published for the warning; Assumed for the cover)
- **Version churn at Prior Labs:** the docs name different current models on different pages. Cover: pin the model version in any test. (Published)

## If adopted

- **What gets built:** one short skill, "predict from a table". It tells Claude when a question is a prediction (new rows, a known history), runs TabICL locally (or through `tabicl-mcp`), splits by time, always compares against a trees baseline, and files a short report. It could optionally add the TabPFN connector in claude.ai.
- **Dollars:** $0 (open weights on a CPU for small tables; TabPFN's free tier).
- **His hours:** none for TabICL; about 10 minutes to sign in to Prior Labs if the connector is wanted.
- **Proof of done:** on one stack table, a held-out, time-split result that beats the baseline, filed with the report.

## Test run, if we do one

- **The one test problem:** from the stack's own history, predict whether a night run's first look will end filed or failed. The inputs are the item's kind (post, video or nomination), source, reading attempts, page count and day of week.
- **Input:** a CSV export of past first looks and night runs from `project-state`, split by date (at least about 200 labelled outcomes with about 30 failures).
- **Variants worth comparing:**
  - TabICLv2 run locally on CPU;
  - TabPFN through its MCP connector (free tier);
  - scikit-learn's gradient-boosted trees;
  - Claude reading the table alone.
- **Questions only a test can settle:**
  - Are a few hundred rows enough to beat the baseline on a time split?
  - How long does TabICL take on CPU in the chat workspace?
  - Does the TabPFN connector sign in and accept a CSV from a cloud session?
  - Are the free limits enough?
- **Run place:** the chat workspace (pip packages, CPU only, no PC needed).

## Sources

- The shared YouTube video's transcript (automatic captions), "Which Tabular Model Should You Actually Use? | David Holzmüller (INRIA)", read 2026-12-21
- github.com/PriorLabs/TabPFN, read 2026-12-21
- github.com/soda-inria/tabicl, read 2026-12-21
- github.com/autogluon/tabarena, read 2026-12-21
- tabarena.ai (leaderboard did not load), read 2026-12-21
- docs.priorlabs.ai/agentic/mcp, read 2026-12-21
- priorlabs.ai/pricing, read 2026-12-21
- docs.priorlabs.ai/api/rate-limits, read 2026-12-21
- research.google/blog/introducing-tabfm-a-zero-shot-foundation-model-for-tabular-data (2026-06-30), read 2026-12-21
- huggingface.co/google/tabfm-1.0.0-pytorch, read 2026-12-21
- pypi.org/project/tabicl-mcp (0.2.2, 2026-07-31), read 2026-12-21
- learn.deeplearning.ai course "Tabular Foundation Models for Data Science Agents", lesson "Building a Data Science Agent" (2026-11-11), read 2026-12-21
- haystack.deepset.ai/integrations/prior-labs, read 2026-12-21
