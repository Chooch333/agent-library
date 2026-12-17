---
title: "Turning Years of Files into a Record Agents Can Query - Files-to-Database Pipeline (Soal Labs)"
type: discovery-brief
discovered: 2026-12-08
tools: [files-to-database-pipeline]
brief_url: ""
draft: false
mode: unattended
---

# Turning Years of Files into a Record Agents Can Query - Files-to-Database Pipeline (Soal Labs)

Discovery Brief · 2026-12-08 · unattended first look (catch-up)

Judged as a method for the harness's knowledge layer: how files, mail and notes become one checked record that chats query through MCP. Read from the talk's transcript ("From Filesystems to Databases", Joe Zein of Soal Labs, AI Engineer channel, about 27 minutes) and one public article about the company; the company publishes no code.

Evidence marks: **Published** = from the talk's transcript or a page checked today. **Assumed** = our judgment. **Inferred** = Claude's own answer to a use-case question, given unattended. Nothing here is Tested.

## What it is

A practice, not a product. Soal Labs, a consultancy that builds data systems for private-capital firms, argues that models, tools and skills are rented and keep getting cheaper, so a firm's edge is its own records. Their pipeline turns 20 years of folders, mail and transcripts into a **system of record**: one Postgres database (a long-standing open-source database) that agents read through MCP and write to only through human review. *Published.*

Terms used below:
- **Entity resolution**: working out which mentions ("GS", "Goldman Sachs Group") are the same company or person.
- **Provenance**: the source document, page, confidence and run behind each stored fact.
- **Blocking**: comparing only plausible pairs instead of every record with every other.

The eight stages, cheapest method first, with a model used only where a cheaper method can't do the job: *Published.*
1. **Crawl** file metadata only; read each file's real type from its first bytes (libmagic).
2. **Dedupe**: exact copies by SHA-256 fingerprint (25–35% of files); near-copies by MinHash and LSH (datasketch), ordered into version chains (another 25–40%), old versions sent to review rather than deleted.
3. **Classify** by rules first (extension, folder, file and sheet names); a cheap model reads one page of the leftovers. About ten classes.
4. **Parse**: real text read directly (PyMuPDF, pdfplumber); scans to OCR (Tesseract, PaddleOCR); tables and charts to a stronger vision model as markdown; spreadsheets cell by cell (openpyxl).
5. **Extract** as a cascade: data already in other systems mapped by API; spaCy and GLiNER for names; only empty fields go to an LLM forced to fill a typed schema. Every row must carry its source (a database rule: not null, and the document must exist).
6. **Resolve**: links inside each document, name cleaning (cleanco, nameparser, libpostal), blocking on exact keys then fuzzy text (pg_trgm, pgvector), a "who appears together" graph score, and **Splink** (a free MIT-licensed record-matching library) for a match probability. Above 0.95 merges by itself with spot checks; 0.5–0.95 goes to a person; below 0.5 stays apart. Every merge is logged and reversible.
7. **Load** into tables, not a graph database. Graphs are built only as a compute step (NetworkX) and written back as rows; "who do we know within two hops" is one recursive SQL query.
8. **Serve** through a few thin MCP servers split by who may see what; each tool is one typed SQL query, so the same question gives the same rows every time.

Keeping it current: a nightly batch of new files, structure captured when a document arrives, and corrections written back from chats through review. *Published.*

## Verdict by tool

| Tool | Verdict | Come back when |
|---|---|---|
| Files-to-database pipeline (technique) | Shelf | test run: Splink on the knowledge pages' real names, compared with today's exact-key matching, in the chat workspace; or when a large backlog of files or mail is to be loaded at once |

Not Never: every tool it names is free and open source, Claude can run all of it with no screen, and nothing is unsafe. *Published / Assumed.*

## Where it fits

**Harness:** s02 (pick lane: past records load at start), s11 (deliver and record: lessons and facts written back), b15 (health check: a review queue is a checkable signal). *Assumed.*

**Stack parts, by id:**
- **cbrain-pages, cbrain-index, cbrain-mcp**: the knowledge pages, their Postgres copy and the door chats use. *Assumed.*
- **email-watcher, email-approval-gate, archivist**: intake, review and filing, the talk's review screen. *Assumed.*
- **world-graph, graph-mirror**: the article graph; the talk's view is that a graph should be a compute step, not a second record. *Assumed.*
- **gmail-in, intake-extractors**: the sources a backfill would read. *Assumed.*

## What we could use it for

**Now** (Inferred):
- Compare the knowledge pages' exact alias matching with Splink's match probability on the same names, to see what each misses.
- Adopt the three-band rule (merge by itself, ask, keep apart) for the intake gate's "who is it?" questions.
- Check that every stored fact names its source.

**Later:**
- **One answer per name, across both stores** (Inferred; Tech Scout). Afterward you could ask about one person, company or tool and get what the knowledge pages and the graph both hold, with sources. Joins this pipeline's matching step with auditor (which already flags look-alike names), world-graph, cbrain-pages and cbrain-mcp (s02, s11, b15).
  - **What has to change first:** a private test on the graph's real names, using type, role and shared connections as well as the name; then one shared name list that both stores point to.
  - **Unsure pairs:** they stay apart, labelled, and hold nothing up.
- **Years of files loaded once, then questions that add up across them** (Inferred; Tech Scout). Joins this pipeline's dedupe, classify and extract stages with dbos (a long load resumes where it stopped), ontology-guardrails (a fact with no source is refused) and cbrain-index.
  - **What has to change first:** a real backlog to load, a place the stack can reach it, and a yes to any paid reading.
- **What could go wrong** (Inferred): a wrong merge would spread to both stores, so matching is rehearsed on a copy and every merge can be undone. Two things can share a name, and versions of one product look alike but must stay apart.
- **Left out** (Inferred): merging repeated lessons in project-state, which the claude-dreaming row already covers.

**Cannot:**
- Take a ready-made system: Soal Labs sells custom builds, and no code is public. *Published.*
- Copy their tables as-is: their five entities are for private-capital firms. *Published.*

## What we checked

| Fact | Finding | Mark |
|---|---|---|
| Maker | Soal Labs, co-founded by Joe Zein and Osman Ghandour; about 30 engineers and operators working inside client firms | Published |
| What they sell | Custom data and AI systems, "service-first", not a software product | Published |
| Code | None public; the method is the talk | Published |
| Licence and price | The named tools are free and open source; Splink is MIT | Published |
| Runs with no screen | Every stage is a Python library or a database extension | Published |
| Age | Talk published on the AI Engineer channel in late 2026; Splink is a long-running UK Ministry of Justice project | Published |
| Tech Scout | Seated 2026-12-17: the Later lines, the shelf row's `could_unlock` and its when | — |

## What else does this job

- **Today's knowledge layer**: markdown pages are the record, a Postgres and pgvector copy is the search index, and organization matching uses exact keys (cleaned names, aliases, mail domains). *Published* (cbrain README and code, read today).
- **Plain retrieval (RAG)**: the talk's first wave; it finds passages but cannot add up across files. *Published.*
- **A graph database** (world-graph's graphiti): the talk's argument against it as the record. *Published / Assumed.*

## What others are building with it

Not searched.

## Requirements check

- **family-arcade, game-dev, arch-renders:** not this tool's job. It is about records, not making things. *Assumed.*
- No listed speed run needs it today; a Shelf with a "maybe, when…". *Assumed.*

## Risks and cover

- **Building too much:** eight stages for a small record is heavy. Cover: take single pieces (Splink, the bands, provenance rules), not the whole pipeline. *Assumed.*
- **A wrong merge spreads:** a bad match ties two people's facts together. Cover: the 0.95 bar with spot checks, and reversible merges. *Published.*
- **Private material in tests:** real names must never enter this public repo. Cover: test outputs stay in private storage. *Assumed.*

## If adopted

- **What gets built:** a Splink matching step beside today's exact-key matching, feeding the existing review gate with a probability and a band.
- **Dollars:** $0.
- **Your hours:** answering the middle-band questions it raises, a few a week. *Assumed.*
- **Proof of done:** a month of intake with no duplicate people or companies and no wrong merges.

All *Assumed.*

## Test run, if we do one

- **Test problem:** does probabilistic matching find duplicates that exact keys miss, without wrong merges?
- **Input:** made-up company records first; then the knowledge pages' own names, in private storage only.
- **Variants:** exact name; cleaned name or same mail domain (today's approach); Splink with bands.
- **Questions only a test can settle:** precision and recall of each; how many pairs land in the ask band; whether two different companies with one name stay apart.
- **Run place:** the chat workspace (Python, DuckDB).

## Sources

- Talk transcript: "From Filesystems to Databases", Joe Zein (Soal Labs), AI Engineer channel, https://www.youtube.com/watch?v=EQHbmhPT4oY
- https://www.ibtimes.co.uk/inside-soal-labs-mission-modernise-private-capital-ai-1752751
- PyPI entry for `splink` (5.0.0, MIT, read 2026-12-08)
- cbrain `README.md`, `services/lib/org-match.ts`, `docs/advisor/stack-briefing.md`, `concepts/harness-map.md` (read 2026-12-08)
