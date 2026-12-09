---
title: "Checked Agent Records - Ontology Guardrails for Agents"
type: discovery-brief
discovered: 2026-12-08
tools: [ontology-guardrails]
brief_url: ""
draft: false
mode: unattended
scout: pending
---

# Checked Agent Records - Ontology Guardrails for Agents

Discovery Brief · 2026-12-08 · unattended first look (catch-up)

Judged for the harness's own records: the knowledge pages, the knowledge graph, the lab shelf and the plan files that agents write without anyone watching, and whether agreed terms and machine-checked rules would catch bad writes before they land. Read from the talk's transcript (AI Engineer channel, about 27 minutes) and the speaker's public pages.

Evidence marks: **Published** = from the talk's transcript or the maker's own pages, checked today. **Assumed** = our judgment. **Inferred** = Claude's own answer to a use-case question, given unattended. Nothing here is Tested.

## What it is

A technique, not a product. Frank Coyle (teaches generative AI at UC Berkeley, earlier 31 years a computer science professor at SMU) argues that a language model "doesn't store facts", so an agent's loop needs logical rules around it: "probabilistic reasoning on the inside, logical constraints on the outside". He calls the mix **neurosymbolic AI**. *Published.*

His ladder, bottom to top: *Published.*
1. **Taxonomy:** agree on the words first, with synonyms ("is a hot dog a sandwich?").
2. **Ontology:** classes and properties that allow reasoning. A property can say what kind of thing sits on each end (RDFS domain and range), that it passes down a chain (transitive: Denver in Colorado, Colorado in USA), that it has a reverse (orders / ordered by), or that two names are one thing (sameAs). In a knowledge graph the link itself can carry its own source and date.
3. **Knowledge graph:** the actual facts, as subject–link–object triples.
4. **Guardrails:** checks that enforce the rules: **Pydantic** (is the data well formed), **SHACL** (does a graph fit its shape: required fields, counts, allowed values), **SPARQL** (ask the graph whether a claim is true), **SWRL** (if-then rules). For policy and provenance: **ODRL** and **PROV-O** (who or what made a fact, from what).

Where the checks go: split the agent's loop into steps and check between them, on the tool's input before it runs and on its output after. Claude Code's **hooks** (events such as before and after each tool call) give that place without editing the agent itself. Start from existing vocabularies (schema.org, FOAF, SKOS, PROV-O) rather than inventing terms; his Ontology Explorer (a claude.ai page linked from codesupreme.ai) suggests which ones fit a domain. *Published.*

## Verdict by tool

| Tool | Verdict | Come back when |
|---|---|---|
| Ontology guardrails for agents | Shelf | test run: a shape check over one set of the harness's own agent-written records, with planted errors to prove it catches them |

Not Never: free, open standards with free tools (Pydantic, pySHACL, rdflib), nothing unsafe. *Published / Assumed.*

## Where it fits

**Harness:** s07 (check: "grades its own work too kindly"), s11 (deliver and record); b17 (rubric per domain), b15 (health check), b06 (checker), and the guardrails layer. *Assumed.*

**Stack parts, by id:** cbrain-pages, cbrain-index, world-graph, auditor, rd-lab, project-state, archivist, email-watcher, night-builds, checker. *Assumed.*

## What we could use it for

**Now** (Inferred):
- A shape check on the lab's shelf rows and briefs before the R&D tab reads them.
- Domain and range for the knowledge pages' link words (for example, a "member of" link must run from a person to an organization), checked when pages sync.

**Later** (Inferred, from the Tech Scout seat):
- Every unattended write into the harness's records passes one cheap shape script before it lands: the email watcher and archivist filing into the knowledge pages, the night's first-look shelf rows and briefs, and plan writes in Project State. A record with an unknown word, a wrong kind of link target or a missing source is sent back, and the Inspector's weekly walk reads what was refused.
- The same script is the run point the context-as-code row waits on, so its cross-record plan rules ("done but not really done") ride along instead of needing a second checker.
- Its refusals mark which failures are a check doing its job, the evaluator the adaptive-mcp row needs before learned failure rates can steer retries or approvals.

**Cannot:**
- Make the model itself factual: the checks catch what breaks a rule, not a wrong fact that fits every rule. *Assumed.*
- Get reasoning for free: SHACL checks shape; inferences such as chains need a reasoner or rules, and slow the loop. *Published* (outside study, below) / *Assumed.*

## What we checked

| Fact | Finding | Mark |
|---|---|---|
| Speaker | Frank Coyle, UC Berkeley; site frank-coyle.ai; teaching site codesupreme.ai ("The AI Edge"), which offers a course on guardrails and ontologies | Published |
| Talk | "Ontologies as Guardrails for Agents", AI Engineer channel, late Nov 2026; an earlier version at the World's Fair (July 2026) | Published |
| Licence and price | W3C standards (RDF, OWL, SHACL, SPARQL, PROV-O), free. Python tools on PyPI: pydantic, pyshacl, rdflib, all free and widely used | Published |
| Runs with no screen | Yes: libraries and scripts | Published / Assumed |
| Ontology Explorer | A claude.ai page linked from codesupreme.ai/ontologies; what it returns is not described on the page | Published |
| Newness | An old field (expert systems, the semantic web) revived for agents in 2026 | Published |
| Tech Scout | Seated 2026-12-09 night (scout-pending catch-up, run in the night session itself): `could_unlock` and the Later line are from the seat, Inferred | — |

## What else does this job

- **What Claude does today:** cbrain's page contract fixes entity types, aliases, typed link words and sources; its sync rejects unknown link words. The world-graph auditor checks each fact against its source. The lab's R&D tab reader skips a file with bad front matter. *Published* (our files).
- **JSON Schema / Zod**: shape checks without the graph layer. *Assumed.*

## What others are building with it

1. **G-SPEC** (Divya Vijay and Vignesh Ethiraj, NetoAI, arXiv, Dec 2025): a small model proposes network repairs; a Neo4j graph and 88 SHACL rules reject unsafe plans before they run. On 500 simulated cases, reported safety violations fell from 8.2% (GPT-4) to 0 in their test set, at about 142 ms a check. Shown with numbers, in simulation. https://arxiv.org/html/2512.20275v1 *Published.*
2. **SHACL-in-the-Loop** (Snytko, Jakhar, Celebi, Maastricht, ISWC 2026 workshop): an agent building a knowledge graph calls a SHACL check at any step; inconsistent graphs fell from 24 to 5, at about five times the tokens. Open-source pipeline. https://ceur-ws.org/Vol-4335/paper3.pdf *Published.*

## Requirements check

No listed speed run needs it today: arch-renders, family-arcade and game-dev are about making things, not checking records. **Not this tool's job** for each. Serving none is a Shelf with a "maybe, when". *Assumed.*

## Risks and cover

- **Rules drift from the files they guard.** Cover: keep the shape next to the contract it enforces, as cbrain already keeps the link-word list in code beside its contract. *Assumed.*
- **Too much ontology too early** (the speaker notes expert systems faded because they did not scale). Cover: start with the few rules a past failure shows are needed. *Published / Assumed.*
- **Checks cost time and tokens in the loop** (about five times the tokens in the Maastricht study). Cover: check at write time with a script, not with a model. *Published / Assumed.*

## If adopted

- **What gets built:** one small shape file per record kind (shelf row, knowledge page, plan), run by a script where the record is written; link words given domain and range.
- **Dollars:** $0.
- **Your hours:** none.
- **Proof of done:** a planted bad record is caught every time; real records pass; the run takes well under a second.

All *Assumed.*

## Test run, if we do one

- **Test problem:** can a taxonomy, a Pydantic shape and SHACL rules check one set of the harness's own agent-written records, and catch planted errors?
- **Input:** the lab's shelf rows (front matter and history lines) and the stack briefing's ids as the agreed word list.
- **Variants:** Pydantic alone; rows as a graph checked by SHACL; both, on the real rows and on a copy with planted errors.
- **Questions only a test can settle:** how fast; whether every planted error is caught; whether the real rows hide errors nobody saw.
- **Run place:** the chat workspace.

## Sources

- Talk transcript: "Ontologies as Guardrails for Agents — Frank Coyle, UC Berkeley", https://www.youtube.com/watch?v=438fSpJ-FjE (read 2026-12-08)
- https://latent.space/wiki/frank-coyle/ · https://www.frank-coyle.ai/ · https://codesupreme.ai · https://www.codesupreme.ai/ontologies
- https://www.latent.space/p/ontologies-agentic-systems (Richard MacManus, 2026-07-30)
- https://arxiv.org/html/2512.20275v1 · https://ceur-ws.org/Vol-4335/paper3.pdf
- cbrain `contracts/SCHEMA.md`, `services/lib/extract.ts`, `docs/advisor/stack-briefing.md`, `concepts/harness-map.md`; agent-library `lab/README.md` (read 2026-12-08)
