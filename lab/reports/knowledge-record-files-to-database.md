---
title: "Knowledge Record from Files - Files-to-Database Pipeline (Splink matching)"
type: rd-report
brief: files-to-database-pipeline
reviewed: 2026-12-08
test_date: 2026-12-08
test_completed: 2026-12-08
status: draft
tools: [files-to-database-pipeline]
report_url: ""
clips: []
clips_home: "Test script and results in the project files folder, lab-outputs/knowledge-record-files-to-database/ (splink_test.py, splink_result.json); not in this repo"
draft: true
---
# Knowledge Record from Files

## Files-to-database pipeline · Splink 5.0.0 on DuckDB 2.0.1

**Test problem:** Study what the talk's matching step (probabilistic entity resolution with review bands) adds over the exact-key matching the knowledge layer uses today, and which of the talk's other rules the harness already follows.

**Test date:** 2026-12-08

**Test completion date:** 2026-12-08

**Rev history:**

0.  **2026-12-08** First report, unattended catch-up

**Report status:** Draft

Evidence key: Tested (we ran it and measured it), Published (from the maker's own documentation), Assumed (our judgment, not yet checked).

## 01 Tech description

A method from Soal Labs for turning years of files, mail and transcripts into one database that agents query: eight stages (crawl, dedupe, classify, parse, extract, resolve, load, serve), each trying the cheapest method first, every fact carrying its source, merges decided by probability bands with a person in the middle band, and thin MCP tools that each run one SQL query (Published). It is a talk, not a product; no code is public.

The resolve stage names **Splink**, a free MIT-licensed library from the UK Ministry of Justice that scores how likely two records are the same thing, learning its settings from the data itself without labelled examples (Published).

### How it runs

- **Where:** Python on any machine; Splink runs on DuckDB (an in-process database) on a laptop, or on Spark at scale (Published).
- **Subscription cost:** none. **Cost to run:** $0 (Tested).
- **How Claude controls it:** Python scripts Claude writes (Tested).
- **Needs:** Python, `splink` and `pandas` from PyPI (Tested).

## 02 Findings

On 268 made-up company records (82 real companies, written with suffixes, typos, capitals, initials and missing fields), Splink found duplicates with **no wrong merges**, including keeping apart two different companies that share one name, which the exact-key approach merged. Its recall (share of true duplicate pairs found) matched exact keys only when the 0.5–0.95 "ask a person" band is counted: 117 pairs, every one a true match. It ran in under a second (Tested). The harness's knowledge layer already follows several of the talk's rules: a review gate before filing, reversible relationship rows, and exact-key organization matching that refuses a key naming two organizations (Tested, read in the code). It differs in two ways the talk cares about: the markdown pages, not the database, are the record, and there is no fuzzy or probability step. Verdict: **Shelf**, until a run on the knowledge pages' real names shows misses worth fixing.

**0** wrong merges by Splink at 0.95, against 3 for cleaned name or domain (Tested)

**0.785** recall with Splink plus the ask band, against 0.776 for exact keys (Tested)

**0.8 s** to train and score all pairs (Tested)

### Inputs the workflow must supply

- More than a name per record: mail domain, city, sector or role. Splink is weak on a single name column (Published).
- A person to answer the middle band.

### Harness the Total Harness project needs to build

- If adopted: one Splink step beside today's exact-key matching at the intake gate, sending middle-band pairs as "is this the same?" questions.

## 03 Experiment parameters

We generated a made-up company list with known duplicates and compared three ways of finding them, then read the knowledge layer's code against the talk's rules.

**Test input:** 268 records of 82 made-up companies (random seed 7): each written 1–6 times, with legal suffixes, letter swaps, all-capitals, initials, and domain (60%), city (70%) and sector (80%) sometimes missing; plus two unrelated companies both called "Vertex". No real names.

**The test:** (A) exact name; (B) cleaned name or same mail domain, close to today's exact-key matching; (C) Splink: name similarity (Jaro-Winkler at 0.95 and 0.85), exact domain, city and sector; trained by random sampling and two rounds of expectation maximisation; scored at 0.95 (merge) and 0.5 (ask).

**Capabilities tested:** match probability, review bands, same-name different-company case, clustering at 0.95, speed.

**Capabilities not tested:** the other seven stages (no file archive to run them on, and the knowledge pages are private); real names from the knowledge pages (would leave private storage; saved for a run with outputs kept private); the talk's "appears together" graph score and Leiden splitting.

**Output:** one JSON result file.

**Settings:** blocking on the first three letters of the cleaned name, on domain, or on city.

**Machines and versions:** cloud workspace, Python 3.13, Splink 5.0.0, DuckDB 2.0.1, pandas.

**What we measured:** pairs found, precision (share of found pairs that are true), recall (share of true pairs found), pairs in the ask band, wrong merges of the two Vertexes, seconds.

**Side checks:** harness check, read in the knowledge layer's repo today: its README (pages are the source of truth; Postgres and pgvector are a derived index), its organization matcher (exact keys from slug, name, aliases and mail domains; an ambiguous key never binds), its relationship rows (retired with a timestamp, never deleted), and its brief gate (drafts sealed only after review).

**Saved test files:** project files folder, `lab-outputs/knowledge-record-files-to-database/`.

## 04 Results by test environment

### Cloud workspace, made-up company list

Python 3.13 · DuckDB · **Verdict: Shelf**

- **Time:** 0.8 s for training, scoring and clustering (Tested)
- **Cost:** $0 (Tested)
- **Quality:**
  - Exact name: precision 1.0, recall 0.208.
  - Cleaned name or domain: precision 0.991, recall 0.776; it merged the two Vertexes.
  - Splink at 0.95: precision 1.0, recall 0.512.
  - Splink at 0.5 (with the ask band): precision 1.0, recall 0.785; 117 pairs to ask about, all true; Vertexes kept apart.

  (Tested)
- **Verdict note:** Splink is safer and as complete once a person answers the middle band. Exact keys did nearly as well on this easy data. Come back with the knowledge pages' real names.

### Harness check (knowledge layer code, read today)

Desk read · **Verdict: Shelf**

- **Follows:**
  - A review gate before anything is filed (the talk's review screen).
  - Relationship rows retired, not deleted (reversible).
  - Exact-key blocking on aliases and domains, with ambiguous keys never binding.
  - A Postgres and pgvector store.
  - Typed MCP tools (search, get entity, list, graph query).

  (Tested)
- **Differs:**
  - The pages are the record and the database is a copy; the talk makes the database the record.
  - Provenance (`sources`) is recommended, not required.
  - No fuzzy or probability matching.
  - A separate graph store (world-graph) holds article facts.

  (Tested)
- **Verdict note:** At today's size the page-first design is simpler to review by hand (Assumed). The pieces worth borrowing are the ask band and a required source on every fact.

## 05 Use cases

### Now

- A required `sources` line on every new fact the intake files (Assumed).

### Later

- A Splink step at the intake gate, if duplicates or "who is it?" questions grow (Assumed).
- The talk's dedupe and classify stages, if a large backlog of files or mail is loaded at once (Assumed).

### Cannot

- Buy or download their pipeline; it is not public (Published).
- Match well on a name alone; Splink needs other fields (Published).

## 06 Requirements check

| Speed run | Answer | Path |
|---|---|---|
| family-arcade | **Not this tool's job** | Records, not games (Assumed). |
| game-dev | **Not this tool's job** | Same (Assumed). |
| arch-renders | **Not this tool's job** | Same (Assumed). |

## 07 Risks and cover

- **Made-up data was easy.** Real names are messier. Cover: run on the real names before deciding, outputs in private storage (Assumed).
- **A wrong merge mixes two people's facts.** Cover: 0.95 bar, spot checks, reversible merges (Published).
- **Private names in a public repo.** Cover: no real names in tests or reports here (Assumed).

## 08 If adopted

- **What gets built:** a Splink matching step and its ask band at the intake gate; a required source on each filed fact.
- **Dollars:** $0.
- **Your hours:** a few "same or not?" answers a week (Assumed).
- **Proof of done:** a month of intake with no duplicate people or companies and no wrong merge.

## 09 Sources

- Discovery Brief: Turning Years of Files into a Record Agents Can Query - Files-to-Database Pipeline (files-to-database-pipeline), 2026-12-08.
- Talk transcript: Joe Zein (Soal Labs), https://www.youtube.com/watch?v=EQHbmhPT4oY
- Splink 5.0.0 package description (PyPI, installed copy read 2026-12-08), https://github.com/moj-analytical-services/splink
- Knowledge layer repo, read 2026-12-08: README, organization matcher, relationship extractor, brief gate.
- Test files: project files folder, `lab-outputs/knowledge-record-files-to-database/`.
