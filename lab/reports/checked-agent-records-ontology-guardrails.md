---
title: "Checked Agent Records - Ontology Guardrails for Agents"
type: rd-report
brief: ontology-guardrails-agents
reviewed: 2026-12-08
test_date: 2026-12-08
test_completed: 2026-12-08
status: draft
tools: [ontology-guardrails]
report_url: ""
clips: []
clips_home: "Private lab outputs folder, lab-outputs/checked-agent-records-ontology-guardrails/ (guard.py, result.json on the real shelf rows, planted-result.json on the copy with six planted errors); not in this repo"
draft: true
---
# Checked Agent Records

## Ontology guardrails for agents · pydantic 2.14.4, pyshacl 0.40.2, rdflib 7.6.0 · checked against agent-library and cbrain as of 2026-12-08

**Test problem:** Check whether the talk's ladder (agreed words, a shape, a graph checked by rules) can guard one set of the harness's own agent-written records, the lab's shelf rows, and catch planted errors; and read which rungs of the ladder the harness already climbs.

**Rev history:** 0 · 2026-12-08 · First report, unattended catch-up

**Report status:** Draft

Evidence key: Tested (we ran it and measured it), Published (from the maker's own documentation), Assumed (our judgment, not yet checked).

## 01 Tech description

A technique from Frank Coyle (UC Berkeley): because a language model does not store facts, wrap the agent's loop in logical rules. Build up from agreed words (a **taxonomy**), to classes and link rules (an **ontology**: what kind of thing sits on each end of a link, links that chain or reverse), to the facts themselves (a **knowledge graph** of subject–link–object triples), to **guardrails** that check them: **Pydantic** for well-formed data, **SHACL** for whether a graph fits its shape, **SPARQL** to ask whether a claim holds, and provenance terms (**PROV-O**) for where a fact came from. Put the checks between the loop's steps, before and after each tool call; Claude Code's hooks are the ready-made place (Published, talk transcript via the brief). The field is old (expert systems, the semantic web) and was revived for agents in 2026, said once here.

### How it runs

- **Where:** as a Python script wherever records are written; here, the chat workspace (Tested).
- **Subscription cost:** none. pydantic (MIT), pyshacl (Apache 2.0) and rdflib (BSD-3) are free from PyPI (Published, package metadata read today).
- **Cost to run:** $0; 0.17 s to check all 67 shelf rows (Tested).
- **How Claude controls it:** a script Claude writes and runs; no model calls inside the check (Tested).
- **What it needs:** a Python environment and the record files; no account or key (Tested).

## 02 Findings

It works, fast, on our own records. A 110-line script read the 67 shelf rows, checked their fields with a Pydantic shape and their history lines by pattern, checked every `stack_parts` id against the agreed word list (99 ids from the stack briefing plus the harness steps and blocks), turned the rows into 367 triples with schema.org and PROV-O terms, and checked the graph with four SHACL rules. On the real rows it ran in 0.17 s and found two genuine misses: the oldest history lines of two rows (from October) do not follow today's history-line format. On a copy with six planted errors, it caught all six. The harness already climbs most of the ladder in its knowledge pages: cbrain's page contract fixes entity types, synonyms (aliases), typed link words and sources, and its sync rejects unknown link words. What it lacks is the rule that says what kind of thing each link word may join: the contract writes "person → organization" in prose, and the code checks only whether a link is two-way. Verdict: **Shelf**, unchanged; the method is proven on one record kind, and nothing yet runs it where records are written.

**6 of 6** planted errors caught (wrong verdict word, unknown map id, missing come-back-when, brief naming a missing file, block number out of range, misdated history line) (Tested)

**0.17 s** to check 67 rows, 367 triples, 4 SHACL rules (Tested)

**2** real rows with an off-format history line, found on the first run (Tested)

### The ladder, checked against the harness today

| Rung | Followed? | What the files show |
|---|---|---|
| 1 Agreed words, with synonyms | Yes | cbrain page contract: fixed entity types and an `aliases` field that resolves free-text mentions (cbrain `contracts/SCHEMA.md`). The stack briefing's ids are the lab's word list for `stack_parts` (`lab/README.md`). The charter asks that an existing thing be called by its existing name (`references/charter.md` item 17). |
| 2 Ontology: link rules | Partly | A registry of link words, each marked one-way or two-way; unknown link words are rejected on sync (cbrain `services/lib/extract.ts`). Which kinds of thing a link may join is written in prose only; no reverse links (a "son of" has no stored "parent of"), and "twin of" does not imply "sibling of" in code (Tested, registry read). |
| 3 Knowledge graph | Yes | Links become subject–link–object rows on sync (cbrain contract, "Graph relationships"); world-graph holds facts from articles. |
| 4 Guardrails between steps | Partly | Checks run as separate steps and scripts: the checker, `check_folder.py`, the arcade's `check-game`, the R&D tab reader that skips bad front matter, the world-graph auditor. No Claude Code hooks are used anywhere in agent-library (search: none) (Tested). |
| Provenance | Yes, informally | Every page has `sources`; Claude-made data is labelled Inferred (charter item 20); evidence marks in lab files. Not in PROV-O form (Tested, files read). |
| Reuse existing vocabularies | No | Our own words throughout; no schema.org, FOAF or SKOS terms (Tested, search). For a private harness this costs little (Assumed). |

### Inputs the workflow must supply

- The agreed word list for each record kind (it exists for the lab and for cbrain link words).
- One shape per record kind, kept next to the contract that defines it.

### Harness the Total Harness project needs to build

- A run point: the script run where records are written (the lab's filing step, cbrain sync), not only in a test.
- Domain and range for cbrain's link words, checked on sync.

## 03 Experiment parameters

We checked the lab's 67 shelf rows three ways (shape, word list, graph rules), first as they are, then on a copy with six planted errors.

**Test input:** `lab/shelf/*.md` (67 rows on the test date) and cbrain `docs/advisor/stack-briefing.md` as the word list (Tested).

**The test:** Pydantic model of the shelf row from `lab/README.md` (verdict one of three words, blocks 1–21, reviewed a date); history lines matched against the README's line pattern; `stack_parts` matched against the word list; rows turned into an RDF graph (schema.org name, PROV-O "derived from" for brief and report, a lab class) and checked with SHACL: a name present, verdict in the three words, brief and report pointing at files that exist, and come-back-when present unless the verdict is adopt-now.

**Capabilities tested:** taxonomy check, Pydantic shape, SHACL shapes including an either-or rule, provenance links checked against real files, speed.

**Not tested:** SPARQL questions and if-then rules (not needed for this record kind); a reasoner for chains and reverse links; running the check as a Claude Code hook (no hooks in this workspace's settings to change, and changing them is outside a lab test); cbrain pages (their link words hold people's names, kept out of this public test).

**Output:** two JSON results and the script.

**Settings:** Python 3 in a fresh virtual environment; pydantic 2.14.4, pyshacl 0.40.2, rdflib 7.6.0 from PyPI.

**Machines:** the chat workspace (Ubuntu).

**What we measured:** errors found on the real rows; planted errors caught; seconds per run; triples built.

**Side checks:** the cbrain link-word registry and page contract read to place the harness on the ladder.

**Saved test files:** lab-outputs/checked-agent-records-ontology-guardrails/ (guard.py, result.json, planted-result.json), private, not in this repo.

## 04 Results by test environment

### Real shelf rows

67 rows · Pydantic + SHACL · **Verdict: Shelf**

- **Time:** 0.17 s for the whole shelf (Tested)
- **Cost:** \$0
- **Quality:** Every row passes the shape, word-list and SHACL rules. Two rows (effectcraft, vectorcraft) have an October history line in an older format ("Adopt now, as a trial (…)"), which a strict reader of the line would mis-split (Tested).
- **Verdict:** Shelf
- **Verdict note:** The check works on real records; it is not yet wired where records are written.

### Copy with six planted errors

67 rows, 6 changed · same script · **Verdict: Shelf**

- **Time:** 0.26 s (Tested)
- **Cost:** \$0
- **Quality:** 6 of 6 caught. The wrong verdict word was caught by both Pydantic and SHACL; the out-of-range block by Pydantic; the unknown map id by the word list; the missing come-back-when and the brief naming a missing file by SHACL; the misdated history line by the line pattern (Tested).
- **Verdict:** Shelf
- **Verdict note:** Each layer caught something the others did not check, which is the talk's case for the ladder.

## 05 Use cases

### Now

- Run the script in the lab's filing step and in the R&D tab's tests, so a bad row is refused before it shows (Tested on the rows; Assumed for the run point).

### Later

- Domain and range for cbrain link words, checked at sync (Assumed).
- A check after each agent write in the night builds and the email watcher, sending back a record with an unknown word or a missing source (Assumed).

### Cannot

- Catch a wrong fact that fits every rule (Assumed).
- Reason over chains or reverse links with SHACL alone (Published, outside study via the brief).

## 06 Requirements check

No listed speed run needs it: arch-renders, family-arcade and game-dev make things rather than check records. **Not this tool's job** for each.

## 07 Risks and cover

- **Shapes drift from the contract they guard.** Cover: keep the shape beside the contract and test both together (Assumed).
- **Over-building the ontology.** Cover: add a rule only when a real miss shows it is needed, as cbrain already does for link words (Published, cbrain contract).
- **A strict check blocks a legitimate older line.** Cover: warn on old lines, block only new ones (Tested: the two old lines would block today).

## 08 If adopted

- **What gets built:** one shape file per record kind (shelf row, brief, knowledge page), run by a script where each is written; domain and range for the link words.
- **Dollars:** \$0.
- **Your hours:** none (Assumed).
- **Proof of done:** planted bad records refused every time; real records pass; under a second a run.

------------------------------------------------------------------------

## 09 Sources

- Discovery Brief: Checked Agent Records - Ontology Guardrails for Agents (ontology-guardrails-agents), 2026-12-08.
- Talk: "Ontologies as Guardrails for Agents — Frank Coyle, UC Berkeley", https://www.youtube.com/watch?v=438fSpJ-FjE (transcript).
- [pySHACL](https://pypi.org/project/pyshacl/) 0.40.2, [rdflib](https://pypi.org/project/rdflib/) 7.6.0, [pydantic](https://pypi.org/project/pydantic/) 2.14.4, installed today.
- cbrain `contracts/SCHEMA.md` and `services/lib/extract.ts`; agent-library `lab/README.md`, `references/charter.md` (read 2026-12-08).
