---
title: "Fast Yes/No, Pick-One and Score Calls Inside the Stack's Running Parts - Jev (TypeSafe AI)"
type: rd-report
brief: jev
reviewed: 2026-12-20
test_date: 2026-12-20
test_completed: 2026-12-20
status: draft
tools: [jev]
report_url: ""
clips:
  - env: "Official JavaScript SDK, offline request build (cloud workspace, no key)"
    anchor: sdk-offline
    file: out_test.txt
  - env: "Reach check from the cloud workspace (no key)"
    anchor: reach
    file: out_test.txt
  - env: "Jev answering real questions (needs a capped key)"
    anchor: live
    file: ""
clips_home: "The night run's cloud workspace scratch folder (jev/out_test.txt and the script that made it); not kept after the run and not in this repo"
draft: true
---
# Fast Yes/No, Pick-One and Score Calls Inside the Stack's Running Parts

## Jev 1.16 (`jev-1.16.0`) · official JavaScript SDK `@typesafe-ai/sdk` 0.7.0

**Test problem:** Check, without a key or any spend, whether Claude can build the brief's keep-or-drop test request with Jev's own SDK, whether the cloud workspace can reach Jev's hosts, and what the 40-item test in the brief would cost.

**Test date:** 2026-12-20

**Test completion date:** 2026-12-20

**Rev history:**

0. 2026-12-20 · First report, unattended night review

**Report status:** Draft

Evidence key: Tested (we ran it and measured it), Published (from the maker's own documentation), Assumed (our judgment, not yet checked).

## 01 Tech description

**Jev** is TypeSafe AI's decision model. It never writes text. You send it a **state** (the material to judge: text, a JSON object, a list, or PNG and JPEG images) and a set of named **questions**, and it returns a typed answer to every question in one pass, each with probabilities (Published, docs.typesafe.ai/models, read 2026-12-20). The question types are **Noul** (yes/no, returned as the probability of "yes"), **Choice** (pick one of up to 255 named options), **Score** (a level on a scale you define) and **Box** (where something is in an image, Jev 1.14 or later) (Published). The maker calls it a "System One" model, meaning fast and intuitive rather than step-by-step (Published). It launched in early access in September 2026; that is said once, here.

Terms: a **threshold** is the probability above which code acts on an answer; an **alias** is a moving model name (`jev-latest`), as opposed to a pinned version (`jev-1.16.0`); **Vercel AI Gateway** is Vercel's paid proxy to many AI models.

### How it runs

- **Where:** only on TypeSafe's servers (`api.typesafe.ai`, or `api.us.typesafe.ai` for US-only processing at 1.1× the price), or through Vercel AI Gateway (`ai-gateway.vercel.sh/typesafe`). The weights are not published (Published).
- **Subscription cost:** none; pay as you go. A Custom plan adds higher rate limits and zero data retention (Published, typesafe.ai/pricing, read 2026-12-20).
- **Cost to run:** \$0.042 per million input tokens, output free. `jev-1.16.0` is half price (\$0.021) through 2026-12-31 UTC (Published). The gateway's public model list shows the same prices, with no added surcharge in the list (Tested read of a Published list).
- **How Claude controls it:** an HTTP API, a Python SDK (`typesafe-sdk` 0.7.6 on PyPI) and a JavaScript SDK (`@typesafe-ai/sdk` 0.7.0 on npm, MIT, no dependencies, Node 22 or later), plus an MIT agent skill for Claude Code (Published; npm and PyPI versions Tested by registry read). The JavaScript SDK built a correct request with no key (Tested).
- **Needs:** a TypeSafe key, or an AI Gateway key, with a spending cap; and network permission from wherever it runs. From the night run's cloud workspace both hosts are refused by the workspace's network settings today (Tested).
- **Version today:** `jev-latest` points to 1.14; `jev-preview` to 1.16, the first long-term-support model, supported through at least 2028-12-16 with 12 months' notice before retirement (Published). The gateway lists `typesafe-ai/jev`, `jev-1.13.0`, `jev-1.14.0` and `jev-1.16.0`, US region, marked "no training" for all and "zero data retention" for all but 1.13 (Tested read of a Published list).

## 02 Findings

The brief's test is ready to run except for two things only the owner can give: a capped key and network permission. Claude installed Jev's official JavaScript SDK in a throwaway folder and built the brief's exact keep-or-drop request (one yes/no "does this show a named tool, product or technique" and a four-way pick-one with a "none" option) with no key, capturing the request the SDK would send: the right endpoint, the pinned model `jev-1.16.0`, and the documented typed answers parsed back. The reach check then showed the cloud workspace cannot get to either `api.typesafe.ai` or `ai-gateway.vercel.sh`: the workspace's proxy refuses both hosts (HTTP 403, "this session's network settings don't allow this host"). So a test from here needs those hosts allowed first, as well as the key. On cost, the 40-item test is about one cent: a 23-minute talk is about 6,300 input tokens, which at \$0.042 per million is about \$0.0003 an item. Price, licence terms and versions read the same as the brief. Verdict stays **Shelf**.

**\$0.0003** per shared item judged, for a 23-minute talk's transcript (computed from the Published price; token count Assumed at about 1.33 tokens a word)

**0 of 2** Jev hosts reachable from the night run's cloud workspace (Tested)

**0** dependencies in the official JavaScript SDK; request built offline with no key (Tested)

### Inputs the workflow must supply

- About 40 past shared items with their recorded first-look outcome (filed, or dropped as having no tech), each as saved text with no steer.
- One questions-and-thresholds file (the request built in this test is a starting point).
- A capped key, and the run place's permission to reach `api.typesafe.ai` (or the gateway host).

### Harness the Total Harness project needs to build

- Nothing until the test runs. After it, if Jev wins: one small function inside one running part, called on its own capped key, with the unsure band (about 0.3 to 0.7) falling back to today's path (Assumed).

## 03 Experiment parameters

We built the brief's test request with Jev's own SDK and no key, checked whether the cloud workspace can reach Jev's two hosts, re-read price and versions on the maker's pages and the gateway's public model list, and costed the brief's 40-item test.

**Test input:** a one-line sample state (not a real shared item) and the brief's two questions: a Noul, "Does the `state` show a named tool, product or technique that someone could try?", and a Choice, "What kind of item is the `state`?", with options tool, technique, hardware and none.

**The test:** (1) install `@typesafe-ai/sdk` 0.7.0 by exact name with install scripts off; (2) build the request with the SDK's `noul` and `choice` helpers and a stand-in network function that records the request instead of sending it; (3) parse a documented-shape answer back through the SDK; (4) send the same request three times to each host with a dummy key, expecting an authentication error, and time it; (5) repeat the reach check with curl to see the proxy's answer.

**Capabilities tested:** building typed questions with the SDK; pinning the model; the SDK's endpoint and defaults (base URL `https://api.typesafe.ai`, default model `jev-latest`, 10-second timeout, two retries); reach from the cloud workspace.

**Capabilities not tested:** any real answer, its accuracy against recorded outcomes, its probabilities, its speed and whether reordering options changes it, because every call needs a key (money and a sign-up) and both hosts are blocked from here; Vercel AI Gateway on the stack's Vercel plan, for the same reasons; images and Box, not needed for the use case.

**Output:** the captured request and the reach-check log (`out_test.txt`).

**Settings:** SDK defaults, model pinned to `jev-1.16.0` (direct) and `typesafe-ai/jev` (gateway), retries off for the reach check.

**Machines and versions:** the night run's cloud workspace, Node 22.23.5, `@typesafe-ai/sdk` 0.7.0.

**What we measured:** the exact request body and endpoint; error type and time for each reach attempt; the proxy's reason.

**Side checks:** npm lists the SDK at 0.7.0 (last published 2026-10-14) and PyPI lists `typesafe-sdk` at 0.7.6 (Tested registry read). The SDK's own network calls do not pass through the workspace proxy at all, so even an allowed host would need the proxy set for Node, or curl or Python instead (Tested: the SDK failed in 2 to 20 ms with "fetch failed", before any proxy answer).

**Saved test files:** none worth keeping for a later step; the script and log stayed in the run's scratch folder (see `clips_home`).

## 04 Results by test environment

### Official JavaScript SDK, offline request build (cloud workspace, no key)

`@typesafe-ai/sdk` 0.7.0 · Node 22 · **Verdict: Shelf**

Output: `out_test.txt` (the captured request)

- **Time:** install under 1 second; request build instant (Tested).
- **Cost:** \$0 (Tested).
- **Result:** `POST https://api.typesafe.ai/v1/systemone` with `model: jev-1.16.0`, the Noul and the Choice with its four named options, exactly as the docs describe; the answer parsed back into `has_tool` and `kind` (Tested).
- **Quality:** not measurable without a key.
- **Verdict:** Shelf.
- **Verdict note:** Claude can write and pin the test request today; the questions file is ready for the real run.

### Reach check from the cloud workspace (no key)

`api.typesafe.ai` and `ai-gateway.vercel.sh` · **Verdict: Shelf**

Output: `out_test.txt` (the reach log)

- **Time:** refused in under 0.2 seconds each (Tested).
- **Cost:** \$0 (Tested).
- **Result:** both hosts refused by the workspace's proxy, HTTP 403, "this session's network settings don't allow this host" (Tested).
- **Quality:** not applicable.
- **Verdict:** Shelf.
- **Verdict note:** a run from the cloud workspace needs both a capped key and the host allowed in the account's network settings; a run from a Vercel function or lab-run would need its own reach check.

### Jev answering real questions (needs a capped key)

not run · **Verdict: Shelf**

- **Time:** not measured. The maker says 70 to 500 ms a call (Published).
- **Cost:** about \$0.0003 an item and about one cent for the 40-item test (computed, Assumed token count).
- **Quality:** not tested.
- **Verdict:** Shelf.
- **Verdict note:** what a test needs: a TypeSafe key capped at \$5, the host allowed from the run place, and the 40 labelled items; then Jev, Claude Haiku and a plain keyword rule on the same items, as the brief lays out.

**Comparison image:** none; this test makes no images.

## 05 Use cases

### Now

- None runs on it. The idea is usable without the tool: split a judgment into small typed questions, combine them in code, act only above a threshold, send the unsure middle to Claude (Assumed, carried from the brief).

### Later

- The first look's own keep-or-drop call on shared posts and videos, once the test shows Jev agrees with recorded outcomes at least as well as Haiku (Assumed).
- Meaning checks on night writes and gut checks on night builds' diffs, as the brief's Later lines say (Assumed).

### Cannot

- Write anything, count or do date arithmetic reliably, run locally, or be tuned on our data (Published).
- Be called from the night run's cloud workspace today: both hosts are blocked (Tested).

## 06 Requirements check

Serves no listed speed run today (arch renders, family arcade, game dev, maker build, Revit model states). For arch renders, a yes/no on a rendered still ("is there opening text naming the project") is a conceptual path for requirement 1 only; requirements 2 to 4 are not this tool's job (Assumed, carried from the brief; nothing here proves it).

## 07 Risks and cover

- **Price may change; the maker says it cannot prove its price is not subsidized.** Cover: a hard monthly cap on its own key, and a questions file that also runs on Haiku (Published / Assumed).
- **Answers shift when the alias moves.** Cover: pin `jev-1.16.0`, as the test request does (Tested that the SDK sends the pinned id; Published support date).
- **Words inside shared posts can steer the answer.** Cover: Jev never acts alone on anything that reaches a person; the unsure band goes to Claude (Published / Assumed).
- **Blocked hosts and the SDK ignoring the proxy.** Cover: allow the host for the run place and call it with curl or Python, or set the proxy for Node (Tested).
- **The SDK is young (0.7.x).** Cover: pin the SDK version with the model (Assumed).

## 08 If adopted

- **What gets built:** one questions-and-thresholds file and one small function in one running part, on its own capped key (Assumed).
- **Dollars:** about one cent for the test; under \$5/month for several thousand short decisions a day (computed from the Published price).
- **Owner's hours:** about 15 minutes to create a capped key and allow the host, and about an hour to check 40 labelled examples once (Assumed).
- **Proof of done:** the three-way test on 40 recorded items, then a month of logged calls whose acted-on answers match a weekly spot check (Assumed).

## 09 Sources

- Discovery Brief: Fast Yes/No, Pick-One and Score Calls Inside the Stack's Running Parts - Jev (TypeSafe AI) (`jev`), 2026-12-20.
- Hands-on: the offline request build and reach check in the night run's cloud workspace, 2026-12-20 (log in `clips_home`).
- [TypeSafe docs: Models](https://docs.typesafe.ai/models), read 2026-12-20.
- [TypeSafe pricing](https://typesafe.ai/pricing), read 2026-12-20.
- [TypeSafe docs: Agent skill](https://docs.typesafe.ai/agent-skill), read 2026-12-20.
- [Vercel: TypeSafe API with AI Gateway](https://vercel.com/docs/ai-gateway/sdks-and-apis/typesafe), last updated 2026-12-04, read 2026-12-20.
- Vercel AI Gateway public model list (`ai-gateway.vercel.sh/v1/models`), read 2026-12-20.
- npm registry entry for `@typesafe-ai/sdk` and PyPI entry for `typesafe-sdk`, read 2026-12-20.
- What was not tested and why: every real Jev answer (needs a key, which is a sign-up and spend, and both hosts are blocked from the cloud workspace).
