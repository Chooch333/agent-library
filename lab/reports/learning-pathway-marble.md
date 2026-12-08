---
title: "Learning Pathways by Prerequisite - Marble Skill Taxonomy"
type: rd-report
brief: marble-skill-taxonomy
reviewed: 2026-12-08
test_date: 2026-12-07
test_completed: 2026-12-07
status: complete
tools: [marble-skill-taxonomy, marble-builder]
report_url: "https://claude.ai/artifact/3MndHNbaUNvXaVJq2MmffB"
clips: []
anchors: [graph-math, graph-science, teaching-research, builder]
image: ""
clips_home: "Private: Chooch333/arch-renders lab/2026-12-07-marble-referee, -2, -3 (run logs, Coherence Map CSV, saved/scoring-sheets.md). Overnight run's files: private project files, lab-outputs/learning-pathway-marble/ (as that run recorded). Public reference copy: lab/data/coherence-map-k5.csv in this repo."
draft: false
---
# Learning Pathways by Prerequisite

## Marble Skill Taxonomy v1 · Marble Builder (repo snapshot 2026-11-30)

**Test problem:** Study whether Marble's open map of "what must come before what" is good enough to order the boys' learning pathways, and whether its page-building skill produces a mastery check worth using.

**Test date:** 2026-12-07 · **Test completion date:** 2026-12-07

**Rev history:**
0. **2026-12-07** First draft
1. **2026-12-08** Added from Gemini's second review: NGSS codes-only notice; Builder's one-sitting score and approval stop
2. **2026-12-08** Complete. Next steps handed to the Dean, no harness work; overnight run's two science branches folded in

**Report status:** Complete

Evidence key: Tested (we ran it and measured it), Published (from the maker's own documentation), Assumed (our judgment, not yet checked).

## 01 Tech description

**Marble Skill Taxonomy** is free, open data from Marble, a kids' learning app company. It breaks primary-school learning (about ages 5 to 12) into 1,810 small ideas, called **topics**, and links each topic to the topics that must come first: 3,796 links, each marked **hard** (must come first) or **soft** (helps), with a one-line reason (Tested). Each topic also carries "what mastery looks like" (the **evidence** list), a check question, its age range and the school standards it came from (US Common Core and NGSS science, UK, Australian, Canadian, Indian and others) (Published). A separate file holds **teaching research** per topic: how to teach it, common mistakes, and sources (Published). The research was written by an AI model, and the file itself says it is "not empirically validated" (Tested).

**Marble Builder** is a skill, in the same repo, that Claude follows to turn one topic into a single offline web page for a child: a hands-on activity, then a separate scored check on a fresh problem, where hints and guessing never count as mastery (Published).

The repo is five months old, with about 7,800 stars; it is new and moves fast (the topic count differs between its website, README and data files) (Published).

### How it runs

- **Where it runs:** the data is plain files; Claude reads them in its cloud workspace with no setup (Tested). The Builder's pages open in any browser, offline (Tested).
- **Subscription cost:** none (Published).
- **Cost to run:** $0. Every test here ran on the chat workspace and the lab's GitHub runner (about a minute per run) (Tested).
- **How Claude controls it:** reads the files directly; follows the Builder skill as instructions; checks pages in a headless browser (a browser with no screen) in the cloud workspace (Tested).
- **Licence:** the data is under ODbL, a share-alike licence: free to use inside the family's apps, but a changed copy that is published must stay open and credit Marble. The topic text is CC BY-SA (credit, share-alike) (Published). NGSS science standards ship as codes only, without their text, and the repo's provenance file names the notice NGSS's owner asks for where NGSS is cited publicly (Tested).

## 02 Findings

Marble is not the best map for math. Against the standard Common Core progression map (the **Coherence Map** by Student Achievement Partners, the referee the Dean's plan already names), Marble finds **64%** of the grade 3–5 multiplication, division and place-value links. Five of the 19 it misses are place-value links (each place is ten times the next, before multi-digit work); it seems to follow the UK teaching order instead (Assumed). Claude ordering the same standards from its own knowledge found **75%**. The bigger result: this test pulled the whole Coherence Map down as data (757 links, Kindergarten to high school, free to use with credit), so the math skill map can be built from the referee itself. For science, where no such map is in hand, Marble's hard links are usable: in the branch for the grade 5 "matter" unit, 15 of 20 hold up, 2 are wrong (one points backwards), 3 should only be soft. Its teaching research is a draft: only **5 of 20** teaching claims are backed by the page they cite. The Builder's scored check is sound (guessing never passed in 20,000 robot runs) and its pages run offline in the cloud, but its fixed rounded, cartoon house style and no-labels rule clash with Explore's rules. Verdict: Shelf on all four, each with a "come back when".

- **34 of 53** · Coherence Map math links Marble finds (Claude alone: 40) (Tested)
- **2 of 20** · hard links wrong in the grade 5 matter branch; 3 more should be soft (Tested)
- **5 of 20** · teaching claims backed by the page they cite (Tested)

### Inputs the workflow must supply

- For math: the Coherence Map links (saved from this test) and the Common Core codes for each skill.
- For science: one pinned copy of Marble's topic and link files, and a hand check of every hard link in the branch used.
- The parents' limits on value-laden subjects before any of those branches are used.

### Harness the Total Harness project needs to build

- None. Next steps go to the Dean, which scopes them in a Design Assist chat (Charles, 2026-12-08).
- For the Dean: build the math skill map from the saved Coherence Map file, not from Marble.
- For the Dean, when science starts: walk Marble's hard links only from a unit's goals, read each link and its reason, fix the few that are wrong; drop soft links (they drift into maps, seasons and counting).
- For the Dean: use Marble's evidence lists and check questions as drafts for each skill's mastery check, credited per its licence.

## 03 Experiment parameters

We tested Marble's map on a math branch against a published referee and against Claude alone, hand-checked a science branch, checked the teaching research's sources, and ran the Builder's shipped examples in the cloud. The first look's math test on the Dean's five-skill chain (3 of 5 links found) was not repeated; this test widened it to the full grade 3–5 domain.

**Test inputs:**
- **Math:** all 33 Common Core standards in grades 3–5 Operations & Algebraic Thinking and Number & Operations in Base Ten. All 33 matched Marble topics by code (Tested).
- **Science:** NGSS grade 5 "Matter and its interactions" (matter is made of particles, conservation of mass, material properties, irreversible change): 4 goal topics.
- **Builder:** two of its five shipped examples, "The hidden cubes" (volume) and "The Moon's daytime visit".

**The tests:**
- **A. Math links vs the referee.** For each of the 53 Coherence Map links inside that domain, does Marble have a chain of links from the earlier standard to the later one? Then the reverse: which of Marble's own 49 links in the domain the referee doesn't back.
- **Baseline.** Before seeing either map, Claude wrote its own 47 links for the same 33 standards (saved with a time stamp), scored the same way.
- **B. Science hand check.** Walk every link back from the 4 goals; read each link and its reason; mark it sound, should-be-soft, or wrong.
- **C. Teaching research.** For the 16 topics in the science branch, open the pages its 20 teaching claims cite and check whether each page says what is claimed.
- **D. Builder.** Open the pages offline in a headless browser in the cloud; robot-play its scoring rule 20,000 times with four strategies.

**Capabilities tested:** Prerequisite order (math and science), hard vs soft links, link reasons, standard codes, teaching research sources, the Builder's scored check, offline pages, headless checking in the cloud.

**Not tested:**
- **Claude building a new Builder page end to end.** Not a new capability (Claude already builds Explore pages); the shipped examples are the Builder's best output and settle the style question.
- **A child using a page.** Needs the boys; nothing reaches them from the lab.
- **The audio tutor app** in the same repo. A desktop developer preview, outside this use.
- **NGSS's own progression appendix** as a science referee: its download link is dead (404 on three addresses) (Tested). The science check is Claude's reading instead.

**Versions:** Marble repo at its 2026-11-30 commit: 1,810 topics, 3,796 links (data file fingerprints checked against the repo's manifest: match) (Tested). Coherence Map from the Learning Commons Knowledge Graph export, version 1.11.0 (Tested).

**Machines:** Claude's cloud workspace (reading, scoring, headless Chrome) and the lab's GitHub runner (to download the Coherence Map, which the workspace can't reach).

**What we measured:** Share of referee links found; links pointing the wrong way; share of hand-checked links sound; share of cited pages that back their claim; pass rate of each robot strategy; page load and console errors; time and cost.

**Saved test files:** Private, in the lab runner's repo (arch-renders), folders `lab/2026-12-07-marble-referee`, `-2` and `-3`: the full Coherence Map link list as a small CSV (reusable for the Dean's math map) and the run logs. The scoring sheets (Claude-alone links, math comparison, science link verdicts, source checks) are in the same place, in `-3/saved/`.

## 04 Results by test environment

### Prerequisite map: math, grades 3–5

33 standards · 53 referee links · Coherence Map as referee · **Verdict: Shelf** · anchor `graph-math`

| Referee links found | Count |
|---|---|
| Marble, any link | 34 of 53 |
| Marble, hard links only | 26 of 53 |
| Claude alone | 40 of 53 |
| Marble or Claude | 43 of 53 |

Missed by Marble include place value before multi-digit multiplying and dividing (4.NBT.A.1 → 4.NBT.B.5, B.6), properties of operations before times facts (3.OA.B.5 → 3.OA.C.7), and adding/subtracting before the written methods.

- **Time:** Download and extract about 1 min on the runner; scoring seconds (Tested)
- **Cost:** $0
- **Quality:** Of Marble's own 49 links in this domain, 2 point the wrong way for Common Core (it puts "place value of each digit" before "each place is ten times the next", and a grade 4 skill before grade 3 rounding), 3 split one standard into steps, and 13 are sensible links the referee simply doesn't draw (Tested). The gap is what it misses, not what it gets wrong.
- **Verdict note:** Duplicates a better source: the Coherence Map is Common Core's own progression, now on file, and free with credit, not share-alike. Maybe, when a math skill has no Common Core standard to place it, or when writing each skill's mastery check (Marble's evidence lists are good drafts).

### Prerequisite map: science, grade 5 matter

4 goals · hard links only: 16 topics, 20 links · all links: 39 topics, 60 links · **Verdict: Shelf** · anchor `graph-science`

| Hard links a pathway would use | Count |
|---|---|
| Sound | 15 |
| Should be soft | 3 |
| Wrong (one backwards) | 2 |

Wrong: "heating and cooling changes" set before "solids, liquids and gases", while its own reason says the reverse; "drawing particle diagrams" made a must-have for sorting solids, liquids and gases. Following soft links too pulls in 23 more topics, 11 of them maps, seasons, turns and counting.

- **Time:** Walk seconds; hand check of 60 links about 15 min of Claude's reading (Tested)
- **Cost:** $0
- **Quality:** A sensible order for the unit once the 2 wrong links are fixed (Tested). One gap: conservation of mass asks the child to weigh before and after, but no link to measuring weight exists (Assumed).
- **Second sample:** An overnight run of the same review built two more science pathways (body systems, 11 topics; heat, 8 topics) and hand-read their 20 hard links: 17 sound, 3 overstated, none backwards, 2 links missing (Tested). Across the three branches: 32 of 40 hard links sound, 2 wrong.
- **Verdict note:** Usable with the hand check, hard links only. Come back when the Dean starts the science skill map; nothing needs it today.

### Teaching research

15 of 16 branch topics have a record · 48 citations, 21 pages · **Verdict: Shelf** · anchor `teaching-research`

| 20 teaching claims, by what the cited page shows | Count |
|---|---|
| Backed | 5 |
| Partly backed | 2 |
| Not on the page | 5 |
| Cites only a site's front page | 6 |
| Page would not open | 2 |

The other 28 citations are school standards, which show what is taught, not how well a method works. The file's own "verified" flag was set on one claim that failed and two that only partly hold.

- **Time:** 8 page reads (Tested)
- **Cost:** $0
- **Quality:** The mistakes it lists read as familiar and plausible (Assumed), but the sources don't carry them. Example: four claims cite one STEM Learning page that mentions none of the listed materials mistakes (Tested).
- **Verdict note:** A draft for the learning experts, never evidence. Come back when a pathway step needs a list of likely mistakes to plan hints from.

### Marble Builder: scored check, headless in the cloud

Shipped examples · Chrome headless · offline · **Verdict: Shelf** · anchor `builder`

Output: "The hidden cubes", opened offline in the cloud workspace's headless browser (no screen), after the start button (screenshot on the published page).

- **Load:** 10–13 s to open and start; 0 errors; 0 network requests; its font loaded (Tested)
- **Guessing:** Pure guessing: 0 passes in 20,000 runs. Right total, made-up layer numbers: 1 to 3 passes in 20,000 (two runs). Using help every time: 0. Honest layer plan: all pass (Tested)
- **Cost:** $0
- **Quality:** Polished and calm, but in a fixed house style: rounded font, cartoon 3D, one title and one instruction on screen, no labels on the model. Explore's rules call for a friendly name beside every technical name and middle-school sophistication (Tested) (screenshots read).
- **Verdict note:** Overlaps Explore's own kit. Maybe, when a Dean pathway step needs a playable scored check that no Explore page gives. Its rule (practice kept apart from a fresh scored check; hints and guesses never count) matches the Dean's own mastery rule and is the part worth reusing. Two limits: it scores one sitting only and says so, so the Dean's separate-days rule stays the app's job; and it stops for an adult to approve each concept before building, unless the request arrives with the concept already approved (Published).

**Comparison:** Share of the same 53 Coherence Map links found (grades 3–5 multiplication, division and place value): Claude alone 75%, Marble any link 64%, Marble hard links only 49%, Marble or Claude 81%. Claude's own links were written before either map was opened; 36 of its 47 links are backed by the referee, against 31 of Marble's 49.

## 05 Use cases

### Now
- Use Marble's evidence lists and check questions as first drafts of each math skill's mastery check, credited (Assumed).
- For math order, use the Coherence Map file this test saved, not Marble (Tested).

### Later
- Science skill maps: walk Marble's hard links back from a unit's goals, hand-check each one, fix about 1 in 10 (Tested) (one branch).
- Tag each Explore explainer with the topics it teaches, so a pathway knows when to open it (Assumed).
- A Builder-style scored check for a step no Explore page covers, restyled to Explore's look (Assumed).

### Cannot
- Be trusted link by link without a check (Tested).
- Serve as evidence for a teaching method (Tested).
- Track a child's progress; it holds no per-child data (Published).

## 06 Requirements check

| Speed run | Answer | Why |
|---|---|---|
| Arch renders | Not this tool's job | Learning data; no rendering or motion role. |
| Family arcade | Not this tool's job | Builder pages use the same 3D library as the games but teach; they are not games. |
| Game dev | Not this tool's job | No game graphics or screens. |

No listed speed run covers kids' learning, so this waits for the Dean's own build order.

## 07 Risks and cover

- **Wrong or missing links.** Tested at about 1 in 10 wrong in science and a third of math links missing. Cover: Coherence Map for math; hard links only and a hand check for science.
- **Share-alike licence.** A changed copy of Marble's data that is published must stay open. Cover: use it as a planning input; don't publish an edited copy; credit it where its text shows.
- **Moving data.** Counts differ across the maker's own pages. Cover: pin the repo version used (2026-11-30 here).
- **Value-laden subjects** (personal and social development, history, life skills). Cover: off unless the parents' limits allow them.
- **Builder installs outside skill code** and has an opt-in AI-while-playing mode. Cover: lab use only; keep it offline.

## 08 If adopted

- **What gets built:** nothing new for math beyond pointing the Dean's math map at the saved Coherence Map file. For science, later: the hard-links walk and hand-check step.
- **Dollars:** $0.
- **Charles's hours:** none for math; about an hour to set which subjects are in bounds before science (Assumed).
- **Proof of done:** one science unit's pathway in prerequisite order, every link checked, ending on its goal topic's evidence check.

---

## 09 Sources

- Discovery Brief: "Learning Pathways by Prerequisite - Marble Skill Taxonomy", 2026-12-07 (the lab's briefs folder).
- The Dean's math chain test, 2026-12-08, in the kids-ed repo (skill-maps).
- [withmarbleapp/os-taxonomy](https://github.com/withmarbleapp/os-taxonomy): data files, manifest, licences, Marble Builder skill and examples.
- [Learning Commons: Math Coherence Map dataset](https://docs.learningcommons.org/knowledge-graph/datasets/math-coherence-map) (progressions from Student Achievement Partners) and the v1.11.0 export.
- Pages checked for the teaching research: [STEM Learning](https://www.stem.org.uk/news-and-views/news/primary-science-subject-knowledge-and-misconceptions), [Beyond Penguins](https://beyondpenguins.ehe.osu.edu/issue/water-ice-and-snow/common-misconceptions-about-states-and-changes-of-matter-and-the-water-cycle), [Primary Connections](https://primaryconnections.org.au/science-content/chemical-science-big-ideas/changing-substances), [Victoria Education](https://www.education.vic.gov.au/school/teachers/teachingresources/discipline/science/continuum/Pages/gasmatter.aspx), [Frontiers in Psychology (2020)](https://www.frontiersin.org/journals/psychology/articles/10.3389/fpsyg.2020.531503/full).
- Run logs: the lab runner's three runs of 2026-12-07.
