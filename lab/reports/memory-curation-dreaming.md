---
title: "Memory That Learns Across Sessions - Claude Memory and Dreaming"
type: rd-report
brief: agent-memory-dreaming
reviewed: 2026-12-13
test_date: 2026-12-13
test_completed: 2026-12-13
status: draft
tools: [claude-dreaming]
report_url: ""
clips: []
clips_home: "Test kit (script, run output and the hand review of each candidate) in the private Chooch333/arch-renders repo, lab/memory-curation-dreaming/test-kit.md; not in this repo"
draft: true
---
# Memory That Learns Across Sessions

## Claude memory and dreaming (Managed Agents) · Python SDK `anthropic` 2.20.0 · a hand-built pass in the cloud workspace

**Test problem:** Study whether a dreaming-style pass, run by Claude with no screen and no paid API, finds lessons that repeat across many of the stack's own records and proposes where each should live, and check what the hosted Dreams API would take to drive.

**Test date:** 2026-12-13

**Test completion date:** 2026-12-13

**Rev history:**

0.  **2026-12-13** First report, unattended (night run, backlog)

**Report status:** Draft

Evidence key: Tested (we ran it and measured it), Published (from the maker's own documentation), Assumed (our judgment, not yet checked).

## 01 Tech description

Two things. **The technique:** agents write memory as they work, and a separate scheduled pass ("dreaming") reads many past sessions at once with its own budget, merges duplicates, replaces stale entries, finds patterns across sessions and proposes memory changes with example sessions and counts (Published, via the brief). **The product:** Anthropic's Managed Agents memory stores (text files mounted in an agent's sandbox, every change versioned, edits guarded by a `content_sha256` precondition so two writers cannot overwrite each other) and the Dreams API (an asynchronous job that reads one memory store plus 1 to 100 Managed Agents sessions and writes a reorganised store) (Published, re-read today). Dreams are a research preview with access by request form; memory is a beta (Published, re-read today). The talk the brief came from is about a year of the maker's own context engineering; the hosted dream has been public about seven months.

### How it runs

- **Where:** the hosted API runs on the maker's servers; the technique runs anywhere Claude can read files, here the cloud workspace (Tested).
- **Subscription cost:** none for the technique on the existing subscription (Tested: $0 for this run). The hosted API has no plan; it bills per use (Published).
- **Cost to run:** dreams bill at standard API token rates for the chosen model, roughly in line with the number and length of sessions read (Published, re-read today). The brief's figure of about $8 per 50 long transcripts at list price stands (Published, carried from the brief).
- **How Claude controls it:** the official Python SDK exposes `client.beta.dreams` (create, retrieve, list, cancel, archive) and `client.beta.memory_stores` with `memories` and `memory_versions` (Tested: installed and inspected, no key). No screen needed (Tested). A key, Managed Agents sessions and dream access are needed to make a real call (Published).
- **Needs:** for the hosted path, an API key, access to the research preview, and the sessions to read living on Managed Agents (session ids `sesn_...` only) (Tested: SDK types). For the hand-built path, nothing new (Tested).
- **Licence:** the SDK is Apache-2.0 (Tested: package metadata); the API is under the maker's commercial terms and is not eligible for zero data retention or HIPAA (Published, re-read today).

## 02 Findings

The technique works by hand on the stack's own records at no cost. A 60-line script read all 57 public skill files in 0.03 seconds, pulled 119 written pitfalls from the 17 skills that keep them, and grouped 16 candidate lessons that appear in two or more skills (Tested). Read one by one, 9 were true repeats, 3 partial and 4 noise (Tested). The strongest: one caveat about Project State's tag search (it matches tags loosely, so exact tags must be re-checked) is written 10 times across 6 skills and not once in the shared Project State reference every skill reads (Tested). That is exactly the kind of proposal a dream is for: one lesson, many copies, one place it should live. The hosted Dreams API is drivable from the SDK with no screen, but only over Managed Agents sessions, behind a request form and on paid tokens, so it stays untested (Tested: SDK surface; Published: access and price). One fact moved since the brief: the SDK now offers `output_behavior: update_existing`, which writes a dream's result into the input store instead of a new copy; the default is still a new copy (Tested). Route to adopt: a scheduled hand-built pass that files proposals, first over the stack's correction decisions, lessons and night notes. Verdict: **Shelf**.

**9 of 16** candidate repeats were true repeats on a hand read; 12 of 16 counting partial ones (Tested)

**10 copies in 6 skills** of one Project State caveat that is missing from the shared reference (Tested)

**$0** and 0.03 s for the pass; 5.3 s to install the SDK (Tested)

### Inputs the workflow must supply

- A batch of records to read: correction decisions, lessons, night notes and lens-notes from Project State, plus skill files and session-log closeouts.
- One memory target per pass: the shared references, Project State lessons, or a skill's pitfalls.
- A place to file proposals, labelled Inferred, with the example records and a count.
- For the hosted path only: sessions on Managed Agents, research-preview access, an API key and a yes to the token cost.

### Harness the Total Harness project needs to build

- A scheduled curator task (a Claude Code cloud task) that runs the pass weekly and files proposals, never edits.
- A cheap first sift (like this script) and a model read of each candidate, so noise is dropped before anything is filed.
- A route from each accepted proposal to the fold that already writes into agent-library (expert-ce or inspector-repairer).
- A check that no proposal rewrites a line carrying the person's own words.

## 03 Experiment parameters

We ran variant (a) from the brief's test plan, a single-agent pass, on the stack's own public records, and checked the hosted path's control route without a key. Variants (b) and (c) did not run (reasons below).

**Test input:** the 57 `skills/*/SKILL.md` files in this repo at main on 2026-12-13 (1.1 MB). Public material only. The brief's preferred input (one month of Project State corrections, lessons and night notes) was not used because the findings land in this public repo; that run belongs in a with-you review or a private filing.

**The test:** (1) a throwaway Python environment, `pip install anthropic`, then the dream and memory-store methods and their request types inspected with no key; (2) a script extracts every Pitfalls entry, scores word overlap between entries from different skills, and groups those above a set threshold; Claude then reads each group as the "organizer" and marks it true, partial or noise, and counts the strongest one across the full skill text and the shared reference.

**Capabilities tested:** finding a lesson repeated across many records; counting its copies with file references; proposing where it should live; Claude's control route to the hosted API (SDK surface, input types, output modes).

**Capabilities not tested:** a real hosted dream, its time and token cost (needs a key, access and money); memory versioning and the `content_sha256` guard on a live store (needs an account); the cookbook's analyzer-then-organizer shape with separate model calls (variant (b): a run with sub-agents was out of scope for an unattended run; the hand read stands in for the organizer); a pass over Project State records (private material, see test input); merging and dating stale entries (no dated memory target was used).

**Output:** a list of 16 candidate repeats with the skills they sit in, the hand verdict on each, and one counted proposal, kept in the test kit.

**Settings:** word-overlap threshold 0.12 (Jaccard, common words removed), groups kept only when they span two or more skills.

**Machines and versions:** cloud workspace, Linux, Python 3.13; `anthropic` 2.20.0.

**What we measured:** records read, entries found, candidates, the share of true repeats, copies of the top lesson, run time, cost.

**Side checks:** today's status, price, limits and data terms re-read on the maker's Dreams and Memory pages: research preview, request form, beta headers `managed-agents-2026-04-01`, `dreaming-2026-04-21` and `agent-memory-2026-07-22`; 1 to 100 sessions per dream; 10,000 memories per store, 100 kB per memory, 8 stores per session; versions kept 30 days (recent versions of a live memory always kept); standard token rates (Published). The GitHub write tool this stack already uses needs the current file hash to update a file, the same guard as `content_sha256` (Published, the tool's own description).

**Saved test files:** `Chooch333/arch-renders` (private), `lab/memory-curation-dreaming/test-kit.md`: the script, its output and the hand review.

## 04 Results by test environment

### Cloud workspace, hand-built pass over the stack's skills (variant a)

Python 3.13 · script plus Claude as organizer · **Verdict: Shelf**

- **Time:** 0.03 s for the script over 57 files; the hand read of 16 groups took a few minutes (Tested)
- **Cost:** $0 on the subscription (Tested)
- **Quality:** 9 of 16 groups were true repeats, 3 partial, 4 noise (shared ids or common words only) (Tested). The true repeats cluster in sibling skills written from one another (two app-and-screen skills, two team-and-expert skills, the two lab skills), plus the tag-search caveat, which no group fully counted until the full-text check found 10 copies in 6 skills and none in the shared reference (Tested).
- **Verdict note:** the pattern finds real repeats in the stack's own files; a cheap word sift needs a model read after it, and the proposals still need a place to land.

### Cloud workspace, hosted Dreams API control route (SDK only, no call)

`anthropic` 2.20.0 · no key · **Verdict: Shelf**

- **Time:** 5.3 s to install (Tested)
- **Cost:** $0; no request was sent (Tested)
- **Quality:** the SDK carries every method the docs name. A dream takes exactly one memory store and one list of 1 to 100 session ids from the same workspace, plus up to 4,096 characters of steering instructions; it can write a new store (default) or, new since the brief, write back into the input store (`update_existing`), which returns 409 while another such dream on that store is still running (Tested: SDK types).
- **Verdict note:** drivable with no screen, but it reads only Managed Agents sessions, which no part of the stack produces.

### Cookbook shape and live hosted dream (variants b and c)

Not run · **Verdict: Shelf**

- **Time / Cost / Quality:** untested. Variant (b) needs separate model calls per batch; variant (c) needs a key, research-preview access and paid tokens.
- **Verdict note:** run (b) in a with-you review on Project State records; (c) only after the sessions it reads exist on Managed Agents and there is a yes to its cost.

## 05 Use cases

### Now

- A weekly hand-built pass over skills and shared references that proposes moving a lesson copied into many skills into the one reference they all read; today's first proposal is the tag-search caveat into `references/project-state.md` (Tested finding; proposal Inferred).

### Later

- The same pass over correction decisions, lessons, night notes and lens-notes, proposing each correction that keeps coming back with its count and examples, handed to the folds that already apply fixes (Assumed).
- A short, cleaned start packet for each session built from merged, dated lessons (Assumed).

### Cannot

- Point the hosted Dreams API at the stack's runs as they are: it takes Managed Agents session ids only (Tested: SDK types).
- Keep private session material out of the maker's storage on the hosted path: not eligible for zero data retention (Published).

## 06 Requirements check

| Speed run | Answer | Path |
|---|---|---|
| arch-renders | **Not this tool's job** | It curates agent memory; it makes no renders (Assumed). |
| revit-model-states | **Not this tool's job** | Same (Assumed). |
| family-arcade | **Not this tool's job** | Same (Assumed). |
| game-dev | **Not this tool's job** | Same (Assumed). |
| maker-build | **Not this tool's job** | Same (Assumed). |

It serves no listed speed run, so it waits for its blocks (2, 6, 15, 16) or a test on the stack's own records (Assumed).

## 07 Risks and cover

- **A wrong pattern hardens across every agent.** Cover: proposals only, each with its example records and count; nothing replaces a line in the person's own words (Assumed).
- **Write-back mode.** The new `update_existing` option rewrites the input store. Cover: keep the default new-copy mode, review, then swap (Tested / Assumed).
- **Noise from a cheap sift.** A quarter of today's groups were noise. Cover: a model read of each group before filing (Tested).
- **Private material.** The hosted path keeps transcripts until deleted and is not eligible for zero data retention; the hand-built path on public files avoids it, but a pass on Project State records must file privately (Published / Assumed).
- **Research preview.** Headers and behaviour may change and access is by form. Cover: depend on the pattern, not the endpoint (Published / Assumed).

## 08 If adopted

- **What gets built:** a scheduled Claude Code cloud task that sifts a week of records (skills, shared references, Project State corrections, lessons, night notes), reads each candidate, and files proposals labelled Inferred, each naming the one place the lesson should live; the existing folds apply those that touch a skill.
- **Dollars:** $0 on the subscription for the hand-built path (Tested for one run); the hosted path would be paid tokens, about $35 a month weekly at the brief's figure, after a yes (Assumed).
- **Your hours:** none for the hand-built path (Assumed).
- **Proof of done:** the tag-search caveat lives once in the shared reference, the six skills point to it, and a later pass no longer flags it; one month's correction records produce proposals that are mostly true repeats.

## 09 Sources

- Discovery Brief: Agents That Learn Between Sessions - Claude Memory and Dreaming (agent-memory-dreaming), 2026-12-12.
- https://platform.claude.com/docs/en/managed-agents/dreams (re-read 2026-12-13: status, access, headers, billing, limits, SDK methods)
- https://platform.claude.com/docs/en/managed-agents/memory (re-read 2026-12-13: limits, version retention, `content_sha256`, access modes, data terms)
- PyPI package `anthropic` 2.20.0, installed and inspected 2026-12-13 (methods, request types, licence).
- This repo's `skills/*/SKILL.md` (57 files) and `references/project-state.md`, read at main 2026-12-13.
- Talk transcript, the cookbook recipe and outside write-ups: carried from the brief, not re-read.
- Not tested: a live hosted dream, a live memory store, the cookbook's multi-agent shape and a pass on private Project State records (money, an account, an access form, or a public-repo limit); see section 03.
- Test kit: `Chooch333/arch-renders` (private), `lab/memory-curation-dreaming/test-kit.md`.
