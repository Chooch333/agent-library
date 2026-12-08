---
title: "Learning Pathway by Prerequisite - Marble Skill Taxonomy"
type: rd-report
brief: marble-skill-taxonomy
reviewed: 2026-12-08
test_date: 2026-12-08
test_completed: 2026-12-08
status: draft
tools: [marble-skill-taxonomy, marble-builder]
report_url: ""
clips: []
clips_home: "Private project files, lab-outputs/learning-pathway-marble/ (two built pathways, every link with its reason, the hand-check sheet, the pinned manifest and the script; not in this repo)"
draft: true
---
# Learning Pathway by Prerequisite

## Marble Skill Taxonomy v1 (manifest 2026-11-02) · Marble Builder skill (read only)

**Test problem:** Study whether one branch of the Marble graph gives a learning pathway in a sound order, with a usable mastery check at the end, by building one with a small script and checking every link by hand.

**Test date:** 2026-12-08

**Test completion date:** 2026-12-08

**Rev history:**

0.  **2026-12-08** First report, unattended catch-up

**Report status:** Draft

Evidence key: Tested (we ran it and measured it), Published (from the maker's own documentation), Assumed (our judgment, not yet checked).

## 01 Tech description

The **Marble Skill Taxonomy** is open data: plain JSON files describing what children learn in primary school, cut into small teachable ideas ("topics"). Each topic links to the topics that must come first (its **prerequisites**), each link marked hard or soft with a one-line reason. Each topic also carries observable **evidence** of mastery, a check question, an age range and the curriculum standards it came from (Published). A separate file holds teaching research per topic, written by an AI agent (Published). **Marble Builder** is an agent skill in the same repo that turns one topic into a standalone offline HTML experiment ending on a check the browser scores (Published). Both come from Generative Spark, Inc. (Marble); the repo is about five months old and its data still moves, which is the one new-and-unproven fact here (Published).

### How it runs

- **Where:** the graph is files; any script reads them. Builder runs inside Claude Code (Published).
- **Subscription cost:** none; free data (Published). **Cost to run:** \$0 (Tested).
- **How Claude controls it:** reads `topics.json` and `dependencies.json` directly; no account, no key (Tested).
- **Licence:** the database under ODbL 1.0 (attribution; a published changed copy of the database must stay open), topic text under CC BY-SA 4.0, curriculum text under each source's own licence (Published).
- **Needs:** nothing beyond a download of about 3.6 MB for the two core files (Tested).

## 02 Findings

The graph is usable as a starting order, not as a finished one. The pinned copy downloaded in about a second, matched the maker's checksums, and holds 1,810 topics and 3,796 links, with no dangling links, no topic linked to itself and no loops (Tested). A 67-line script built a pathway backwards from one goal, "Circulation & Breathing Together" (ages 9 to 11), in under 0.04 s: 11 topics in a sound order, ending on the goal's three mastery evidence items and its check question (Tested). Reading every hard link in that branch and in a second one (heat transfer, 8 topics) by hand: of 20 links, **17 are sound, 3 are real but overstated as hard, none point the wrong way**; 2 links that should exist are missing (Tested). The goal's teaching research cited two sources; both open and support it (Tested). The bad link the brief quoted from the maker's issue #18 is gone from this copy (Tested). Marble Builder was read, not run. Verdict: **Shelf** for both, unchanged; the taxonomy's "test run" is now done, and its next when is a dean pathway that wants a stored skill map.

**17 of 20** hard links sound on a hand check; 0 backwards (Tested)

**11 steps** in the built pathway, from ages 4 to 11, in 0.04 s (Tested)

**2 missing links** found in two branches (Tested)

### The built pathway (body branch)

Prerequisites first; topic names from the Marble Skill Taxonomy (attribution in 09).

1. Basic Body Needs (4 to 7)
2. How Breathing Works (5 to 7)
3. The Heart & Blood (5 to 7)
4. What Living Things Need (5 to 7)
5. Animal Nutrition (7 to 8)
6. Cells, Tissues & Organs (7 to 9)
7. The Digestive System (8 to 10)
8. How the Lungs Work (9 to 11)
9. Organ Systems Vocabulary (9 to 11)
10. The Circulatory System (9 to 11)
11. Circulation & Breathing Together (9 to 11): last stop is its mastery check: describe the oxygen and carbon dioxide loop, explain why heart and breathing rates rise in exercise, and measure one's own pulse before and after (Tested, from the goal's evidence)

### Inputs the workflow must supply

- A goal topic per pathway, chosen by a person or by dean (Assumed).
- One pinned copy of the graph, by manifest checksum (Published that the data moves).
- A hand read of each hard link in the branch before a child uses the pathway (Tested that a few need fixing).
- The parents' limits on values-laden subjects (Assumed).

### Harness the Total Harness project needs to build

- The pathway script as a dean step: goal in, ordered topics and the final evidence check out.
- A topic-id field on each kids-ed explainer, so a step can point at the page that teaches it (Explore's cell explainers fit "Cells, Tissues & Organs" and "Plant & Animal Cell Structure") (Assumed).
- A small local fixes file for links found overstated or missing, kept apart from the graph so the licence's share-alike only bites if the graph itself is republished (Assumed).

## 03 Experiment parameters

We built two pathways from the pinned graph with our own script and read every hard link in both by hand; we read Marble Builder's skill file without running it.

**Test input:** `topics.json`, `dependencies.json`, `clusters.json` and `teaching-research.json` from the repo's main branch, manifest dated 2026-11-02, all checksums matching (Tested).

**The test:** goal "Circulation & Breathing Together"; walk hard prerequisites backwards; order prerequisites first (ties by starting age); end on the goal's evidence. Repeat for "Conduction, convection, and radiation". Read each of the 20 hard links and its reason and mark it sound, overstated or wrong; look for links that should exist; open the goal's teaching-research sources.

**Capabilities tested:** download and checksum; graph soundness (dangling links, self links, loops, age order); pathway ordering; mastery evidence and check question as the last stop; link quality; teaching-research sources.

**Capabilities not tested:**

- Marble Builder building an experiment, because the skill needs an adult to confirm a goal and approve a concept before it builds (Published), and judging it against explainer-maker needs Charles's eye on both.
- Matching a real class unit's standard codes, because no unit was given; the body goal links only to two Ontario Grade 5 codes (Tested).
- Whether children reach mastery, because that needs a child.

**Output:** two pathways as JSON and a readable list, every link with its reason, a hand-check sheet, the pinned manifest.

**Settings:** hard links only for the order; soft links counted but not followed (following them grows the heat branch from 8 to 95 topics) (Tested).

**Machines:** this cloud workspace, Python 3.13 (Tested).

**What we measured:** download time, script time, branch size, links sound / overstated / wrong / missing, sources that open and agree.

**Side checks:** graph-wide, 50 topics have no links at all, and no hard link asks for a topic that starts after the later topic ends (Tested). A separate same-day check on a five-skill maths chain, against an outside map of the maths standards, reported 3 of 5 expected links found and 2 missing (Assumed: reported, not re-run here).

**Saved test files:** private project files, `lab-outputs/learning-pathway-marble/`: `pathway_body.md`, `pathway_body_circulation-breathing.json`, `pathway_heat_conduction.json`, `links_body.json`, `links_heat.json`, `link-check.md`, `summary_*.json`, `manifest_pinned.json`, `pathway.py`.

## 04 Results by test environment

### Graph files, body branch (circulation and breathing)

Python script · hard links · 11 topics · **Verdict: Shelf**

- **Time:** download about 1 s for all files; pathway built in 0.024 s (Tested)
- **Cost:** \$0
- **Links:** 11 hard: 10 sound, 1 overstated (The Digestive System as a hard need for The Circulatory System; it can come first or second) (Tested)
- **Missing:** "Cells, Tissues & Organs" (ages 7 to 9) is not linked to the cell-structure topics (ages 11 to 12), whose own branch has only two topics (Tested)
- **Quality:** The order reads as a sensible plan, and the last stop is a real, observable check, not a finished lesson (Tested).
- **Verdict note:** Good enough to draft from, with a hand read per branch.

### Graph files, heat branch (conduction, convection, radiation)

Python script · hard links · 8 topics · **Verdict: Shelf**

- **Time:** 0.023 s (Tested)
- **Cost:** \$0
- **Links:** 9 hard: 7 sound, 2 overstated (simple circuits as a hard need for "How energy travels around", and "What uses electricity at home" as a hard need for building a circuit) (Tested)
- **Missing:** "Heat sources and temperature change" is needed by no topic, and the particle model is only a soft need of conduction and convection (Tested)
- **Teaching research (body goal):** 2 of 2 cited sources opened (the English national curriculum page and the NGSS MS-LS1-3 page) and support their claims in substance; the file itself says its research is agent-written and not validated (Tested; Published)
- **Verdict note:** Same as the body branch.

### Marble Builder (agent skill)

Desk review (no hands-on test) · **Verdict: Shelf**

- **Result:** Skill file read today: it builds one offline HTML experience, keeps practice apart from an independent transfer check, uses Three.js for spatial ideas, and asks for a browser check before calling anything validated (Published).
- **Cost:** \$0
- **Verdict note:** Not run, because the skill waits for an adult's goal and concept approval and a fair comparison with explainer-maker needs Charles's look; come back when a dean pathway names a step no kids-ed kit fits.

No comparison image: the outputs are text.

## 05 Use cases

### Now

- Nothing running; a pathway can be drafted from the graph on request with the script saved here (Tested for the script).

### Later

- dean's Plan a pathway step reads a pinned graph instead of an expert naming skills from memory, each step ending on its topic's evidence (Assumed).
- Topic ids on kids-ed explainers, so a pathway lists the pages that teach each step (Assumed).
- Marble Builder for a step no kids-ed kit fits, after a side-by-side with explainer-maker (Assumed).

### Cannot

- Be trusted link by link without a read: 3 of 20 overstated and 2 missing in our sample (Tested).
- Track a child's progress; it holds none (Published).
- Settle values-laden subjects; that stays the parents' call (Assumed).

## 06 Requirements check

- **arch-renders, family-arcade, game-dev:** not this tool's job; kids' learning has no speed run yet (Assumed).

## 07 Risks and cover

- **Wrong or missing links:** cover: hand-read each hard link in the branch used, keep fixes in a local file (Tested for the need).
- **Moving data:** the README header (1,861 topics, 4,003 links) disagrees with the manifest (1,810 and 3,796) (Tested). Cover: pin by manifest checksum.
- **Share-alike licence:** cover: credit Marble wherever its text shows, and do not republish a changed graph (Published for the terms).
- **Agent-written teaching research:** cover: treat it as a draft for the learning expert (Published).
- **Child data:** the check questions carry a name placeholder; cover: keep any per-child record off the public site (Published for the placeholder).

## 08 If adopted

- **What gets built:** the pathway script as a dean step, a local link-fixes file, a topic-id field on kids-ed explainers.
- **Dollars:** \$0 (Tested).
- **Charles's hours:** about an hour to set which subjects are in bounds, then a few minutes per pathway (Assumed).
- **Proof of done:** for one goal, a pathway lists its topics in a hand-checked order and ends on the goal's evidence check, with each step linked to an explainer where one exists.

------------------------------------------------------------------------

## 09 Sources

- Discovery Brief: Learning Pathways by Prerequisite - Marble Skill Taxonomy (marble-skill-taxonomy), 2026-12-07.
- Marble Skill Taxonomy (v1) · © Generative Spark, Inc. (Marble) · withmarble.com · ODbL 1.0 (database) and CC BY-SA 4.0 (content). Files read from the os-taxonomy repo's main branch 2026-12-08: README, `data/manifest.json`, `topics.json`, `dependencies.json`, `clusters.json`, `teaching-research.json`, and `.agents/skills/marble-builder/SKILL.md`.
- National curriculum in England: science programmes of study (gov.uk), opened 2026-12-08.
- NGSS MS-LS1-3 (nextgenscience.org), opened 2026-12-08.
- Test outputs: private project files, `lab-outputs/learning-pathway-marble/`, 2026-12-08.
