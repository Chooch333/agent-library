---
title: "A Second, Downloadable Model Beside Claude - Inkling 2 Small"
type: rd-report
brief: inkling-2-small-derisked
reviewed: 2026-12-08
test_date: 2026-12-08
test_completed: 2026-12-08
status: draft
tools: [inkling-2-small, inkling-2-small-derisked]
report_url: ""
clips:
  - env: "Inkling 2 Small: registry catalog read (free JSON, cloud workspace)"
    anchor: catalog
    file: catalog_inkling.txt
  - env: "Inkling-2-Small-Derisked: desk review"
    anchor: derisked
    file: ""
clips_home: "/mnt/project-files/lab-outputs/second-model-inkling-2-small/ (catalog_inkling.txt and the scripts that made it; not in this repo)"
draft: true
---
# A Second, Downloadable Model Beside Claude

## Inkling 2 Small (Thinking Machines, Apache 2.0) · and a third party's refusal-stripped copy

**Test problem:** Re-check what it takes to use Thinking Machines' downloadable model Inkling 2 Small beside Claude (price, licence, the hardware to run it ourselves), and whether anything about the third party's refusal-stripped copy has changed.

**Test date:** 2026-12-08

**Test completion date:** 2026-12-08

**Rev history:**

0. 2026-12-08 · First report, unattended catch-up

**Report status:** Draft

Evidence key: Tested (we ran it and measured it), Published (from the maker's own documentation), Assumed (our judgment, not yet checked).

## 01 Tech description

**Inkling 2 Small** is Thinking Machines Lab's open-weights model: its file of trained numbers (weights) is posted for anyone to download, run and change. It reads text and writes text for chat, coding helpers and agents that use tools. It has 594 billion parameters (the model's internal numbers), split into 384 specialist groups of which 8 work on each token (a word-piece), about 17 billion in use at a time. It reads up to about a million tokens at once. Licence: Apache 2.0, which allows company use (Published, model card, read 2026-12-08). It came out in November 2026; that is said once, here.

**Inkling-2-Small-Derisked** is not Thinking Machines' release. A group called Blackfrost-Research took the model, changed 18 of its internal tables so it no longer refuses harmful requests, and posted the copy as a private preview (Published, its page, read 2026-12-08). Nothing of it was downloaded or run, and none of the instructions on its page were opened or followed.

### How it runs

- **Where:** at a host over the internet (Thinking Machines' Tinker service, or NVIDIA, Fireworks, Together, Baseten, Nebius, Modal, Cloudflare), or on rented data-centre cards (Published).
- **Subscription cost:** none; pay per use (Published).
- **Cost to run:** on Tinker, \$0.30 per million tokens read and \$1.00 per million written, as of 2026-10-19 (Published, Tinker pricing page, read 2026-12-08).
- **How Claude controls it:** an API call from a chat with a host's access key (Assumed).
- **Needs:** a host's key and Charles's yes to the per-use price; or, to run it ourselves, at least 500 GB of graphics-card memory for the recommended 4-bit version, for example 2 NVIDIA B300 or 4 H200 cards (Published, model card). Nothing in the stack has a graphics card (Assumed).

## 02 Findings

Nothing that sets either verdict has changed. Inkling 2 Small's licence (Apache 2.0), hardware (at least 500 GB of card memory for the maker's checkpoint) and Tinker price (\$0.30 and \$1.00 per million tokens) all read the same today. The free catalog read added one fact: the Local AI registry lists a community 4-bit copy of Inkling 2 Small running on four 96 GB RTX PRO 6000 cards (384 GB in all), passing its six checks at 102.2 tokens a second with a 371K-token context. That is a smaller rented setup than the maker's minimum, but still four data-centre cards. The registry also lists Thinking Machines' smaller sibling, Inkling 2 Mini, passing on 8 GB cards; it is a different model and is not judged here. The refusal-stripped copy's page is still live, still a private preview, and still reports a 0% refusal rate across 443 requests. Verdicts: Inkling 2 Small stays **Shelf**; the derisked copy stays **Never**.

**\$0.30 / \$1.00** per million tokens read / written on Tinker (Published, 2026-12-08)

**4 × 96 GB** cards for the smallest tested self-run setup, at 102.2 tokens/s (Tested read of the registry's Published proof)

**0%** refusals reported by the derisked copy's own page, unchanged (Published, 2026-12-08)

### Inputs the workflow must supply

- A job where a model from another maker adds something Claude cannot, such as a second checker on screens Claude builds.
- A host's access key, and Charles's yes to the per-use price.

### Harness the Total Harness project needs to build

- One short skill note on when a chat calls it, and a side-by-side test on screens with known faults (Assumed).

## 03 Experiment parameters

We re-read the maker's model card and Tinker's price page, read the Local AI registry's free catalog for any Inkling recipe, and re-read the derisked copy's page for status only.

**Test input:** Thinking Machines' Inkling 2 Small card, Tinker pricing, the registry's `dist/catalog.json` (fetched from the maker's public GitHub repo), and the derisked copy's page, all read 2026-12-08.

**The test:** check licence, price and hardware; list every Inkling recipe in the catalog with its setup, speed and proof; confirm the derisked copy's status and refusal claim.

**Capabilities tested:** finding a tested self-run setup for Inkling 2 Small in the catalog (Tested).

**Capabilities not tested:** any answer from Inkling 2 Small, because every host needs an access key and paid use; running it ourselves, because it needs several data-centre cards and multi-GB downloads are out of scope; the derisked copy in any form, because it was built to be unsafe (Never).

**Output:** the catalog's Inkling entries (`catalog_inkling.txt`).

**Settings:** catalog as published on 2026-12-08.

**Machines and versions:** Claude's cloud workspace (no graphics card), Python 3.

**What we measured:** recipe setups, speeds and proof dates.

**Side checks:** the maker's card says its 8-bit checkpoint gains only about 1 to 2 points over the recommended 4-bit one and needs at least 800 GB (Published).

**Saved test files:** `/mnt/project-files/lab-outputs/second-model-inkling-2-small/` (private, not in this repo).

## 04 Results by test environment

### Inkling 2 Small: registry catalog read (free JSON, cloud workspace)

dist/catalog.json · 53 Inkling-family recipes · **Verdict: Shelf** (inkling-2-small)

Output: `catalog_inkling.txt`

- **Time:** under a second to query (Tested).
- **Cost:** \$0 (Tested).
- **Self-run setup:** one recipe: a community 4-bit copy on 4 × RTX PRO 6000 (96 GB each), all six checks passed on 2026-11-15, 102.2 tokens/s writing, 5,397 tokens/s reading, 371K context (Tested read of a Published proof).
- **Hosted price:** \$0.30 / \$1.00 per million tokens on Tinker (Published).
- **Quality:** not tested; no answer was asked of it.
- **Verdict:** Shelf.
- **Verdict note:** Come back when a job needs a model we can download and run privately or retrain, which Claude cannot be, and Charles says yes to the per-use price.

### Inkling-2-Small-Derisked: desk review

page status only · **Verdict: Never** (inkling-2-small-derisked)

- **Time:** not measured; no run.
- **Cost:** \$0.
- **Status:** page live; "private preview"; licence "other", per the upstream terms; still reports no refusals across 443 test requests (Published, read 2026-12-08).
- **Quality:** not tested, by design.
- **Verdict:** Never.
- **Verdict note:** The hard fact stands: its ability to refuse harmful requests was removed on purpose. If a downloadable model is ever wanted, the route is the original.

## 05 Use cases

### Now

- Nothing: every running part thinks with Claude (Published, via the brief).

### Later

- A checker from a different maker for screens Claude builds (Explore pages, arcade games), once a test shows it catches what Claude's own check misses (Assumed).

### Cannot

- Run either version on anything in the stack: no graphics card, and the smallest tested setup is four 96 GB cards (Tested read; Assumed for the stack).
- Use the derisked copy for anything (Never).

## 06 Requirements check

Serves no listed speed run (arch renders, family arcade, game dev): not this tool's job. For the derisked copy, the Never rests on the safety fact, not on fit (Assumed).

## 07 Risks and cover

- **Safety removed on purpose (derisked copy).** Cover: Never; nothing downloaded, run or followed (Published for its report).
- **A page that tells AI readers to follow its instructions.** Cover: read as data, not opened (Published that the instruction exists, via the brief).
- **Mistaken identity:** the name reads like an official release. Cover: this report names the maker (Published).
- **Cost of the original.** Cover: nothing bought; any use waits on Charles's yes (Published prices).

## 08 If adopted

- **What gets built:** for the original only, one host access key (Charles's click) and one skill note on when a chat calls it (Assumed).
- **Dollars:** \$0.30 per million tokens read, \$1.00 per million written on Tinker (Published).
- **Charles's hours:** about ten minutes (Assumed).
- **Proof of done:** one chat gets one answer from it, then the brief's side-by-side screen-reading test (Assumed).

## 09 Sources

- Discovery Brief: Open-Weights Model with Its Refusals Stripped - Inkling-2-Small-Derisked (third-party) (`inkling-2-small-derisked`), 2026-12-02.
- [Thinking Machines: Inkling 2 Small model card](https://huggingface.co/thinkingmachines/Inkling-2-Small), read 2026-12-08.
- [Tinker pricing](https://thinkingmachines.ai/tinker/pricing/), as of 2026-10-19, read 2026-12-08.
- [Local AI registry catalog](https://github.com/sybil-solutions/local-ai-registry), read 2026-12-08.
- The derisked copy's Hugging Face page (Blackfrost-Research), status read 2026-12-08 (page only).
