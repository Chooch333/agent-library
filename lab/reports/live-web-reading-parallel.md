---
title: "Live Web Reading and Watching for Agents - Parallel"
type: rd-report
brief: parallel-web-search
reviewed: 2026-12-11
test_date: 2026-12-11
test_completed: 2026-12-11
status: draft
tools: [parallel-web-search]
report_url: ""
clips: []
clips_home: "None kept: the only outputs were a throwaway Python folder in the night run's cloud workspace (the installed SDK and two short check scripts), deleted with the workspace; nothing a later workflow step could use"
draft: true
---
# Live Web Reading and Watching for Agents

## Parallel (Search, Extract, Monitor, free MCP connector) · MCP server 2.0 · Python SDK `parallel-web` 1.8.0 · API v1

**Test problem:** Check whether Parallel's free, keyless search connector can be reached and used by an unattended night run, and re-check its price, terms and the shape of its paid Monitor half, without an account, a key or any spend.

**Test date:** 2026-12-11 · **Test completion date:** 2026-12-11

**Rev history:** 0 · 2026-12-11 · First report, unattended (night run)

**Report status:** Draft

Evidence key: Tested (we ran it and measured it), Published (from the maker's own documentation), Assumed (our judgment, not yet checked). Inferred marks an answer Claude gave where the owner would normally be asked.

## 01 Tech description

Parallel Web Systems sells web search and page reading built for AI agents rather than people. A search takes a plain-words goal (the "objective") plus two or three short keyword queries and returns ranked, compressed excerpts from each page, sized to go straight into a model's working memory (Published). The services: **Search** (four speed modes, turbo to advanced), **Extract** (clean text from given pages, including script-heavy pages and PDFs), **Task** (multi-step research with citations), **Decisions** (typed answers such as a probability or a choice), **Monitor** (a standing question checked on a schedule) and, since 2026-12-10, live structured results for products, flights, hotels and places (Published). The **MCP server** at `https://mcp.parallel.ai/mcp` (MCP, Model Context Protocol, is the standard plug for agent tools) gives any MCP client `web_search`, `web_fetch`, `web_decisions` and `image_search` with no account or key, in fast mode only, at "variable limits, enough for personal use"; signing in or adding a key adds `web_research`, higher limits and billing (Published). The company is about three years old; that is said once here (Published, the talk via the brief).

### How it runs

- **Where:** the maker's servers; nothing to install for the connector (Published). The Python SDK is MIT-licensed and installs in about two seconds (Tested).
- **Subscription cost:** free connector, no account (Published, pricing page today). The paid "Build" plan is pay-as-you-go with a card on file: $5 of free use a month, up to $80 at signup, up to 5,000 free requests a month (Published, pricing page today).
- **Cost to run:** keyless connector calls are free and report no usage. Paid rates unchanged from the brief: Search from $1 per 1,000 requests (10 results included), Extract $1 per 1,000 pages, Decisions $1 per 1,000, Task from $5 per 1,000 runs, Monitor from $3 per 1,000 checks (Published, pricing page and MCP docs today).
- **How Claude controls it:** as a remote MCP connector (keyless) or through the REST API and SDK (a key is needed for every call: the SDK refuses to start without `PARALLEL_API_KEY`) (Tested). From this night run's cloud workspace the connector host could not be reached at all: the workspace's network rules refused both the current and the old connector address (Tested). Added as a custom connector on claude.ai, the connection would come from Anthropic's side instead and should work (Assumed).
- **What it needs:** an MCP-capable session that can reach `mcp.parallel.ai`; for paid use, an account, a key and a card (Published / Tested).
- **Licence and company use:** SDK MIT (Tested); service under the standard customer terms, effective 2026-11-10, unchanged today (Published).

## 02 Findings

The free half could not be tried tonight: the night run's cloud workspace blocks the connector's host, so the head-to-head the brief asked for (Parallel against TinyFish fetch and built-in search on one reading list) did not run. That block is about this workspace's network rules, not the tech, and it is the first thing to fix or route around before any test: add the connector in a claude.ai session, or allow the host for cloud runs. Everything else was re-checked and holds: the connector is still free and keyless, prices are unchanged, the terms are unchanged, and the SDK is current (1.8.0, MIT). One fact found in the SDK changes the plan for the paid half: a Monitor's events can be read back on request (`/v1/monitors/{id}/events`), so the night run could poll for changes at its own start instead of standing up a webhook receiver first; webhooks stay optional. Monitor runs from every hour to every 30 days and defaults to its cheapest "lite" setting. Verdict: **Shelf**, unchanged (Inferred).

**0** Parallel calls made: the connector host is blocked from this workspace (Tested)

**$0** spent; no account, key or card (Tested)

**$3 per 1,000** Monitor checks, so one daily watch costs about $1.10 a year, inside the $5 free monthly allowance once a card is on file (Published price; Assumed arithmetic)

### Inputs the workflow must supply

- A session that can reach `mcp.parallel.ai`: a claude.ai connector, or the host allowed for cloud runs (Tested that the cloud workspace cannot today).
- For each search, a one-line goal plus two or three short keyword queries, never the same text in both (Published).
- For Monitor (paid): the standing question, a frequency, and either a webhook address or a step that polls events (Tested, read from the SDK).

### Harness the Total Harness project needs to build

- The free connector added to the sessions that read the web unattended, and a short skill on calling it well (goal plus short queries) (Assumed).
- Later, only on the owner's yes to a card: one Monitor per watched topic, polled by the night run at its start, the new items dropped into the existing queue (Assumed).

## 03 Experiment parameters

A desk review with two hands-on checks: reaching the free connector from the night run's workspace, and installing the maker's SDK by its exact PyPI name to read what the paid API offers. No comparison ran.

| Item | Detail |
|---|---|
| Test input | The connector addresses `mcp.parallel.ai/mcp` and the old `search-mcp.parallel.ai/mcp`; PyPI package `parallel-web`; the maker's pricing, MCP quickstart, free-search post, newest post (2026-12-10) and customer terms |
| The test | (1) An MCP "initialize" request to both connector addresses with no key. (2) `pip install parallel-web` in a throwaway folder; list its endpoints; start the client with no key; read the Monitor and Search parameters. (3) Price, terms and status re-read on the maker's pages through TinyFish fetch |
| Capabilities tested | Reachability of the keyless connector from a cloud night run; SDK install, licence and version; key requirement; Monitor's polling and schedule options (from the SDK) |
| Capabilities not tested | Search and page-reading quality, speed and free rate limits (connector host blocked from this workspace); the comparison with TinyFish fetch and built-in search (same reason); Monitor itself, Task and Extract over the API (need a key and a card, which unattended mode never adds) |
| Output | None kept: two short scripts and their printed results |
| Settings | No key, no account; MCP protocol version 2025-06-18 in the initialize request |
| Machines and versions | The night run's cloud workspace (Linux, Python 3.13); `parallel-web` 1.8.0; MCP server 2.0 (Published) |
| What was measured | Whether each address answered; install time; the SDK's endpoint list; prices and terms dates |
| Side checks | One built-in web search for outside reviews: results were the maker's own pages plus one paywalled third-party comparison, not read |
| Saved test files | None |

## 04 Results by test environment

### Free MCP connector, from the night run's cloud workspace

Keyless · not reached · **Verdict: Shelf**

- **Result:** both addresses refused by the workspace's network rules before reaching Parallel (HTTP 403 from the workspace's own proxy, about 0.2 s) (Tested).
- **Time per output:** none produced.
- **Cost:** $0.
- **Quality:** not measured.
- **Verdict:** Shelf (Inferred)
- **Verdict note:** Come back when the connector is reachable from where the test runs (a claude.ai connector, or the host allowed for cloud runs), then run the brief's comparison on one first look's reading list.

### Paid API through the Python SDK

`parallel-web` 1.8.0 · installed, not called · **Verdict: Shelf**

- **Result:** installed in 2.3 s, MIT, 37 API paths across Search, Extract, Decisions, Task, Monitor, Responses, images, places, shopping, flights, hotels and beta FindAll and memory. Without a key the client will not start (Tested).
- **Monitor shape (Tested, read from the SDK):** two kinds, `event_stream` (a search query watched for material changes) and `snapshot` (a research run's output watched); frequency from 1 hour to 30 days; processor `lite` (default, cheapest), `base` or `core`; webhook optional; events readable on request.
- **Cost:** $0 (no call made).
- **Verdict:** Shelf (Inferred)
- **Verdict note:** Come back on the owner's yes to a card on file with auto-reload off and a spend limit, after the free connector passes its test.

No comparison image: nothing was rendered or returned.

## 05 Use cases

### Now

- None in unattended cloud runs until the host is reachable (Tested).
- In a claude.ai chat with the connector added: a free second search source and page reader beside TinyFish fetch and built-in search (Assumed).

### Later

- The first look's "What others are building with it" filled from a real search in sessions with no built-in search (Assumed).
- One daily Monitor per feed-less site or topic, polled by the night run, so the collector and first look find new items waiting (Assumed; Monitor polling Tested from the SDK).

### Cannot

- Search private sources; it reads the public web only (Published).
- Look back in time with Monitor; changes are tracked from creation (Published).
- Use advanced search modes or `web_research` without signing in (Published).

## 06 Requirements check

| Speed run | Answer |
|---|---|
| Arch renders | Not this tool's job (Assumed, from the brief) |
| Family arcade | Not this tool's job (Assumed, from the brief) |
| Game dev | Not this tool's job (Assumed, from the brief) |
| Maker build | Not this tool's job (Assumed, from the brief) |
| Revit model states | Not this tool's job (Assumed, from the brief) |

It feeds the stack's intake and research side, not a speed run; nothing tonight changed the brief's answers.

## 07 Risks and cover

- **The free half is unreachable from cloud night runs** (Tested). Cover: test from a claude.ai session with the connector added first; keep TinyFish fetch as the reader night runs use.
- **Free limits are unpublished ("variable") and pitched at personal and hobby use** (Published). A night's reading could be cut off. Cover: TinyFish stays the fallback; the test counts how far one night gets.
- **Terms on stored output** (Published, terms effective 2026-11-10, re-read today): output may not be used to "create databases" or train models, and Parallel may use inputs to train its own models. Cover: file our own summaries with source links, not raw excerpts; no private names or documents in queries.
- **Money** (Published): the paid plan takes a card with auto-reload. Cover: the owner's yes first, auto-reload off, a spend limit set.
- **Fast-moving product** (Published): a new product post on 2026-12-10 and a v1beta-to-v1 change in request shapes. Cover: the short calling skill names the v1 shapes and is re-checked at adoption.

## 08 If adopted

- **What gets built:** the connector added to the reading sessions (or the host allowed for cloud runs), a short calling skill, and later, if approved, Monitors polled at the night run's start.
- **Dollars:** $0 for the connector; Monitor inside the $5 free monthly allowance for a few daily watches once a card is on file (Published / Assumed).
- **The owner's hours:** a few minutes to add the connector on claude.ai or allow the host for cloud runs; about ten minutes for an account and key if the paid half is approved (Assumed).
- **Proof of done:** one night's first look reads its pages through Parallel and the run note says how many calls it made before any limit.

------------------------------------------------------------------------

## 09 Sources

- Discovery Brief: Live Web Reading and Watching for Agents - Parallel (`parallel-web-search`), 2026-12-11.
- parallel.ai/pricing, read 2026-12-11.
- docs.parallel.ai/integrations/mcp/quickstart, read 2026-12-11.
- parallel.ai/blog/free-web-search-mcp (2026-04-23, updated for MCP 2.0), read 2026-12-11.
- parallel.ai/blog/personal-agents (2026-12-10), read 2026-12-11.
- parallel.ai/customer-terms (effective 2026-11-10), read 2026-12-11.
- PyPI `parallel-web` 1.8.0 and its source (github.com/parallel-web/parallel-sdk-python), installed and read 2026-12-11.
- Not tested, and why: search quality, speed, free rate limits and the comparison with TinyFish fetch and built-in search, because the night run's cloud workspace cannot reach `mcp.parallel.ai`; Monitor, Task and Extract over the API, because they need a key and a card, which unattended mode never adds.
