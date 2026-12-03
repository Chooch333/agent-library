---
title: Expert Desk & Expert Bench — External Review
reviewer: Gemini (external model)
status: Inferred
date: 2026-12-02
scope:
  - skills/expert-desk/SKILL.md (v0.7.0)
  - skills/expert-desk/references/seat-template.md (v0.2.1)
  - skills/expert-desk/references/report-shape.md
  - skills/expert-desk/profiles/*.md
  - experts/INDEX.md
  - experts/*/BRIEF.md (35 active experts)
---

# Expert Desk & Expert Bench — Concept & Execution Review

> **Provenance note:** External model review (Gemini, 2026-12-02). All findings are **Inferred** and rest on a read-only inspection of `Chooch333/agent-library` on `main`. Per `ai-system-design` Lens 21, verify cited file lines before acting on any recommendation.

The Expert Desk concept is one of the better-engineered solutions to the "stateless chat amnesia" problem in personal AI workflows. Most attempts at this stop at persona prompts ("Act as a senior architect..."), which still hallucinate constraints and contradict past decisions. This architecture succeeds because it replaces generic personas with **context-isolated, read-only seats backed by sourced decision records and a living feedback loop**.

The main risk is no longer whether the concept works—it clearly does—but **institutional weight**: the system is starting to accumulate enough file size, rule density, and schema drift that it threatens to trip over its own charter rule of *"fewer files, fewer instructions."*

---

## 1. High-Level Concept Analysis

### What Is Genuinely Strong
* **The `Our way` vs. `Lens` split:** Separating *settled local preferences and architecture* (`Our way`) from *domain failure modes* (`Lens`) directly solves the two core problems: reinventing the wheel and proposing things that violate local constraints.
* **Epistemic provenance (`Charles ·` / `Claude ·` / `field ·` + `~`):** Tagging who actually decided a rule—and distinguishing settled decisions from Claude's inferences—prevents AI assumptions from calcifying into fake laws over time.
* **Isolated parallel fan-out + read-only seats:** Running seats in parallel without letting them see each other avoids multi-agent sycophancy and the self-correction illusion. Keeping seats strictly read-only while `skills/team-builder` handles file writes and Step 5 audits unexpected writes is clean separation of concerns.
* **Closing the loop (Continuing Education + `lens-note` folding):** Static prompt libraries rot in weeks. Having seats emit `Newer than my brief` notes during reviews, plus weekly CE reading feeds, subscriptions, and `stack_repairs` logs, turns the bench into a self-maintaining knowledge layer.
* **Captain vs. Craft altitude with `max_seats: 6`:** Separating high-level trade-offs (Mode A) from technical execution risks (Mode A.1) keeps token spend and report noise bounded while still allowing deep checks when needed.

### Structural Tensions & Risks
* **Attention dilution from uncapped brief growth:** Removing the upper line limit (`roster-builder` 0.4.1) prevented premature merging, and `roster-builder` Lens 16 explicitly flags that **there is no retirement or pruning path**. Several briefs now exceed 20–30 KB (`graph-engineering` at 30.6 KB, `investing` at 28.2 KB, `lanes` at 22.5 KB, `c-stack` at 21.4 KB). When a single seat loads a 25 KB brief (50+ rules), `charter.md`, 10 `field-notes`, waiting `lens-notes`, Project State search results, and external `reads`, the model hits attention dilution ("lost in the middle") and starts missing the one critical rule buried at Lens #24.
* **Routing friction on `INDEX.md`:** Automatic Mode B seating relies on any chat reading `INDEX.md` (already 16 KB of dense `call_when` prose with long exclusion clauses) and deciding whether to fire the desk. At 35 active experts (plus 5 stubs), `INDEX.md` is approaching the ceiling of what a chat can scan reliably on every message without false negatives or routing ambiguity.
* **Unrealistic `reads:` lists:** Several domain briefs (`investing`, `ae-practice`, `design-build-delivery`, `nonprofit-development`, `jev`) list **12 to 18 external web URLs and PDFs** in their `reads:` header, while `seat-template.md` instructs seats to read *"every file under its `reads`."* Fetching 15 external PDFs on every review run is slow, token-heavy, and vulnerable to link rot or cloud allowlist blocks—especially when the distilled claims are already captured in the brief.
* **Incident logs creeping into briefs:** In the harness crafts (`c-stack`, `lanes`, `oversight`, `services`), weekly CE is folding hyper-specific one-off build bugs into `Lens` lines. Useful as short-term memory, but over months this turns crisp judgment lenses into sprawling postmortem encyclopedias.

---

## 2. Execution Analysis (`expert-desk` & Repo Hygiene)

### What Is Executed Well
* **`seat-template.md`:** Tight, unambiguous, and includes a standout rule: *"A value nobody chose (a habitual default, the version a build happened to use) is not a decision."* Capping `field-note` reads to the newest 10 (v0.2.0) was a smart catch against unbounded context growth.
* **`report-shape.md`:** Forces synthesis rather than a dump of parallel essays. Combining paths into one A-to-Z **"How the room would do it"** while explicitly surfacing **"Where seats disagree"** (without silently resolving them) gives high-leverage decision support.
* **Grow-a-team with the Fit Pass (T3):** Researching teammates in parallel and running a dedicated Fit pass afterward to catch overlapping corners and conflicting captain revisions is sharp engineering.
* **Profile cards (`harness`, `construction`, `civic`, `invest`, `kids-learning`):** Good domain-specific definitions of `Done means` and `Severity` (`blocks the goal` vs. `improves the plan`).

### Concrete Execution Bugs & Drift Found in the Repo
1. **Two incompatible brief schemas coexist:** Six active experts (`product-design`, `design-build-delivery`, `skill-authoring`, `premortem`, `roster-builder`, and partially `ai-system-design`) are still on the older v0.1.0 critic-only schema—missing `Our way`, missing Project State search in `Procedure`, and using the old `Options I would add` output shape instead of `How I'd do it` / `Where the work departs from our way` / `Newer than my brief`.
2. **Live contradiction between active crafts:** `coding` Our way 5 still says *"Charles tests what he sees from a What to check list,"* while `lanes` Our way 10 (CB-794, 2026-11-25) explicitly retired What-to-check lists (*"a brief carries no What to check list for him"*) and `c-stack` Our way 8 enforces *"built means done."*
3. **Internal drift inside `operator-design`:** `Our way 9` and `10` were updated on 2026-11-26 to drop draft status and the six-run proof count, but `Lens 1`, `Lens 8`, and `Lens 9` in the same file still enforce the dropped six-run proof count.
4. **Header vs. `INDEX.md` drift:** `services/BRIEF.md` has a narrower `call_when` in its YAML header than `INDEX.md` (which adds paid outside vendors and rented machines) because Team Builder's update mode refuses to edit frontmatter.
5. **Cross-profile mismatch on `premortem`:** All five profile cards list `premortem` under `optional_seats`, yet `premortem/BRIEF.md` declares `profiles: [harness]` and contains only harness-specific lens lines.

---

## 3. Expert-by-Expert Analysis (All 35 Active Experts)

Ratings: **Strong** (high-signal, well-scoped, ready to rely on) · **Good** (solid core, minor cleanup needed) · **Needs Refresh** (good domain, outdated schema or bloated) · **Weak** (under-built or mismatched to its role).

### Harness & AI Captains (3)

| Expert | Rating | Assessment |
|---|---|---|
| **c-stack** | **Strong** *(heavy)* | Clear captain boundary (cost, meters, hard gates, build-vs-adopt, locked terms). Well-maintained through 14 versions. At 21.4 KB (27 Lens lines), recent CE folds (e.g., Lens 20, 25, 26) are starting to bleed into `oversight` and `skill-authoring` territory—needs periodic pruning back to captain altitude. |
| **ai-system-design** | **Needs Refresh** | High-value Lens (25 sharp lines on self-correction, debate drift, seam review), but stuck on the old v0.1.0 output shape (`Options I would add`), has only 2 `Our way` lines, and omits Project State search from `Procedure`. Deserves a full refresh to match `c-stack`. |
| **product-design** | **Weak** *(needs refresh)* | The most under-built captain on the bench (2.9 KB, 0 `Our way` lines, 14 terse Lens lines, old output shape, no Project State search). Now that it also co-captains `kids-learning` for the Ed app's screens, it lacks the depth to carry that weight. |

### Stack Crafts under `c-stack` (9)

| Expert | Rating | Assessment |
|---|---|---|
| **github-integrations** | **Strong** | Concrete, battle-tested operational playbook (17 `Our way`, 16 `Lens`). Directly prevents painful Actions/MCP mistakes (billing lock vs. runner hiccup, `falkordb-writer` concurrency, `[skip ci]` vs. Vercel). |
| **lanes** | **Strong** *(heavy)* | Possibly the highest-ROI craft—LLMs constantly hallucinate what cloud tasks, PC links, or chats can reach or approve. At 22.5 KB (29 Lens lines), some older platform quirks can be compacted once superseded so active constraints stand out. |
| **services** | **Strong** | Sharp, practical operational rules (22 `Our way`, 21 `Lens`). Making `Our way 21` the single source of truth for Vercel/Supabase plans is a great pattern. Fix the frontmatter `call_when` drift against `INDEX.md`. |
| **data-homes** | **Strong** | Cleanest architectural boundary in the stack team (16 `Our way`, 18 `Lens`). Directly prevents split truth, stale copies, and `INV-001` leaks. |
| **intake** | **Strong** | Thorough and cohesive (20 `Our way`, 21 `Lens`). Handles the tricky boundary between world-graph intake and the isolated subscription-content store cleanly. |
| **oversight** | **Good** *(sprawling)* | High practical value for Stack Flow dots, repair ladders, and "built means done," but at 21.2 KB (29 Lens lines), Lens 16–29 read like a Stack Repairer changelog. Several of those belong in `stack-repairer`'s `Pitfalls` rather than this brief. |
| **graph-engineering** | **Needs Refresh** *(split candidate)* | Heaviest file on the bench at **30.6 KB** (29 `Our way`, 29 `Lens`, 15 `reads`). It is actually two distinct crafts bolted together: **knowledge graph schema/Graphiti** (`Our way 1–19`) and **agent execution/procedural graphs** (`Our way 20–29`). Splitting them—or at least partitioning the brief so a seat only walks the relevant half—would cut noise significantly. |
| **coding** | **Good** *(has bug)* | Strong pragmatic engineering guardrails (exact pins, typecheck + tests together, per-surface tooling calls). **Fix:** `Our way 5` contradicts `lanes` Our way 10 on "What to check" lists. Also, `reads:` pulls `package.json` from 5 repos on every call—better to read only the target repo's config. |
| **jev** | **Good** | Disciplined, anti-hype framing of TypeSafe's System One model. Smart emphasis on composing small typed calls with classical code and benchmarking against Haiku/plain rules first. Trim the 18 external `reads:` URLs down to core docs. |

### AI & Meta Crafts under `ai-system-design` (6)

| Expert | Rating | Assessment |
|---|---|---|
| **roster-builder** | **Strong** | Well-engineered meta-expert with crisp 4-mode outputs (`Proposal`, `Research`, `Team proposal`, `Fit`) and solid research backing. Its `Four outputs` section effectively covers `Our way`. Adding a real retirement/pruning protocol (solving its own Lens 16) is the logical next upgrade. |
| **skill-authoring** | **Needs Refresh** | Lens 11–18 (Anthropic native skill discovery, compaction lifecycle, subagent tool inheritance) are gold. Needs a refresh to the current brief schema (`Our way`, `How I'd do it`, Project State search). |
| **scoring-and-testing** | **Good** *(heavy)* | Rigorous eval design (24.8 KB, 23 `Our way`, 23 `Lens`), strong on blind grading and avoiding self-grading. Still carries "queued" caveats from Builds 74–76; needs a cleanup pass to drop unbuilt assumptions and tighten length. |
| **operator-design** | **Good** *(premature)* | Thoughtful walk-through tests (`Our way 1–17`), but as its own Lens 1 warns, it was codified from a single Operator before real runs existed. Fix the internal contradiction where `Lens 1, 8, 9` still enforce the dropped six-run proof count. |
| **tech-scout** | **Strong** | One of the most original seats on the bench—actively counters LLM tunnel vision via combinatorial building-block thinking and `"maybe, when..."` shelf hygiene. Watch scalability: `Procedure 1` asks it to read *every* file in `lab/shelf/` on every run, which will eventually blow up context. |
| **premortem** | **Weak** | At 2.1 KB, this is a relic of v0.1.0. Its 10 one-line Lens items are harness-specific ("map suggestions," "which chat owns it"), yet it is listed as an optional seat on `construction`, `civic`, `invest`, and `kids-learning`. Rebuild as a true cross-domain premortem craft (failure-mode categories that work on any domain). |

### Construction & A/E Domain (3)

| Expert | Rating | Assessment |
|---|---|---|
| **design-build-delivery** | **Needs Refresh** | Sharp, well-sourced DBIA/ConsensusDocs/AIA Lens (16 lines; strong on PDB vs. single-phase DB, off-ramps, and Spearin risk). Missing `Our way` and Project State search (still on v0.1.0 output shape), and `reads:` lists 13 external PDFs/URLs. |
| **ae-practice** | **Strong** | Standout domain expert. Grounded in official Indiana Code (`IC 25-31`, `IC 25-4`, `IC 25-21.5`), CGL vs. CPrL insurance traps, and AIA net-multiplier math, cleanly paired with the civil/structural-first thesis. Trim the 14 external `reads:` URLs to references used only when needed. |
| **architecture** | **Strong** | Crisp boundary between judging architecture as Design Manager vs. supplying design. Strong NCARB programming rigor (`Lens 1–23`), Indiana code-edition discipline, and clean handoffs to its two captains. |

### Civic & Investing Domains (2)

| Expert | Rating | Assessment |
|---|---|---|
| **nonprofit-development** | **Strong** | Impressively tailored to a *volunteer advisory board member* rather than a full-time development office. Grounding in IRS Pub 1771, qualified sponsorship vs. taxable advertising (`Treas. Reg. 1.513-4`), and Indiana charity gaming (`IC 4-32.3`) makes it genuinely protective. Trim the 17 external `reads:` URLs. |
| **investing** | **Strong** *(heavy)* | Arguably the best-encoded personal framework on the bench (6 sleeves, cluster caps, Marks/Lee/bottleneck schools, Sleeve 6 four-gate rubric, 13F share-count rules, strict `INV-001` isolation, live Capital Wars check). At **28.2 KB** and **42 `Our way` lines**, it would perform much better if `Our way` were grouped under 4–5 scannable subheadings (*Sleeves & Sizing*, *Sleeve 6 Dislocations*, *13F & Reviews*, *Data & Hygiene*). |

### Kids' Learning Domain (12: 1 Captain + 11 Crafts)

*Domain-level note:* This team was built with impressive consistency and real learning-science grounding. The main structural risk is **fragmentation**: 12 experts for one domain means a single feature easily triggers more than `max_seats: 6`, and the newer subject briefs (`history-geography`, `money-entrepreneurship`, `art-music`) repeat shared Dean rules (test-outs, weekly floors, cross-subject scoring) that should live once in `learning-design` or `mastery-assessment`.

| Expert | Rating | Assessment |
|---|---|---|
| **learning-design** | **Strong** | Clean captain scope (pathways, Socratic tactics, crossover, worldview placeholder, mastery pillar). Properly defers subject truth and age fit to its crafts. |
| **child-development** | **Good** | Smartly narrowed away from generic stage theory to practical tailoring per boy, middle/high-school sophistication, iPad touch targets, and step-by-step real-tool scaffolding. Crisp at 7.7 KB. |
| **mastery-assessment** | **Strong** | Very well-calibrated (3-tier ladder, hint ladder, cold passes on separate days, Bloom/Alpha School 90% bar paired with healthy skepticism of Alpha School's unproven claims in `Lens 12–15`). |
| **motivation** | **Good** | Concise (6.9 KB) and sharp—keeps curiosity and "math as the weapon" ahead of gamification crutches. |
| **visual-teaching** | **Strong** | Great blend of Mayer's multimedia principles with concrete cell-explainer feedback (washout focus, consistent colors, inches-based scale cues). Clean boundaries vs. `three-js` and `product-design`. |
| **science-accuracy** | **Strong** | High-signal guardrails ("follow the science over the request," admit simplifications, 3+ reference images, home experiment safety). Clean at 7.2 KB. |
| **mathematics** | **Good** | Smart architecture: stays concise (7.2 KB) by offloading discipline depth into `references/disciplines.md` on demand. Strong misconception Lens. |
| **philosophy** | **Good** | Crisp (7.5 KB) and faithful to the dual goal (Socratic questioning + frameworks as lenses) with hard guardrails against preaching and hidden transcripts. |
| **history-geography** | **Good** *(a bit heavy)* | Strong parallel-civilization timeline and sourced battle-reconstruction rules (16.2 KB). Trimming shared Dean rules (weekly floors, test-outs, cross-subject writing) that duplicate `learning-design` and `mastery-assessment` would make it sharper. |
| **storytelling-writing** | **Strong** | Thoughtful execution of Story Theater (oral-first, tutor never co-writes, structure over taste, sentence-combining over grammar drills, safety guardrails for worrying disclosures). |
| **money-entrepreneurship** | **Good** *(a bit heavy)* | Solid "just-in-time decision" pedagogy (CFPB, EntreComp, Fernandes et al.) and a smart wall keeping personal investing out of lesson material (16.5 KB). Same minor duplication of shared Dean rules as `history-geography`. |
| **art-music** | **Needs Tightening** | Good content (anchored in history, public-domain licensing discipline), but it violates its own premise: it repeatedly notes that art and music are *"not a significant part of the app"* and must stay light, yet it is **16.9 KB**—more than twice the size of `mathematics` or `science-accuracy`. Cut it in half to match its priority. |

---

## 4. Highest-Leverage Next Moves

1. **Refresh the 5 v0.1.0 holdouts:** Upgrade `product-design` (highest urgency, since it co-captains two profiles), `ai-system-design`, `design-build-delivery`, `skill-authoring`, and `premortem` (making `premortem` genuinely cross-domain) so every active expert uses the same schema and searches Project State.
2. **Split `reads:` into *Always read* vs. *Reference on demand*:** Keep internal contracts and `charter.md` in `reads:`, and move external PDFs/research papers into a `sources:` or `references/` block so seats don't waste context or fail trying to fetch 15 web pages per review.
3. **Add a quarterly compaction/pruning pass to `roster-builder`:** Keep the uncapped line policy for active growth, but periodically graduate/archive resolved one-off incident lines in `c-stack`, `lanes`, `oversight`, and `services`, and consider splitting `graph-engineering` into knowledge-graph vs. agent-workflow crafts.
4. **Fix the three live text bugs:** Update `coding` Our way 5 (drop "What to check" list), reconcile `operator-design` Lens 1/8/9 with its dropped six-run proof count, and sync `services` frontmatter `call_when` with `INDEX.md`.
5. **Pause bench expansion and focus on reliability and selectivity:** At 35 active experts (12 in `kids-learning` alone), adding more seats will not meaningfully improve chat quality. Shift focus to refreshing outdated briefs, tightening `INDEX.md` into a shorter scannable routing table, and proving consultation value before growing the bench further.
6. **Add a 3-way A/B/C ablation test to `tests/fixed-set.md`:** Today's fixed-set replay (`scoring-and-testing` Our way 10) compares **A (Plain chat)** against **C (Full Expert Desk)**. Add **B (Preflight: plain chat + lightweight Project State decision retrieval without seating an expert)**. This requires zero new infrastructure and isolates whether a seat's value comes from its `Lens` and judgment or simply from looking up standing decisions—showing which experts deliver real judgment leverage versus which act as expensive retrieval wrappers.
7. **Separate Knowledge, Decision, and Judgment at the front door:** Treat three recurring needs differently: *what do we know?* (cbrain), *what did we decide?* (Project State), and *what should we do here?* (Expert Desk). Add a lightweight front-door rule so chats check Project State directly when a settled rule answers the question, rather than burning a full expert seat (e.g., loading a 22.5 KB brief, charter, and 10 field notes just to confirm a settled timer rule). Reserve full seating for genuine judgment, trade-offs, or multi-domain forks.
8. **Add a `Reconsider when` trigger to standing decisions and enforce single-owner `Our way` lines:** Project State already acts as the immutable, versioned decision record—no separate registry is needed. Instead, add a `Reconsider when` field to standing decisions (mirroring `tech-scout`'s `come_back_when`) so experts know when a settled rule is fair game to reopen, and keep each standing decision in one owning brief's `Our way` (with other briefs citing rather than paraphrasing it) to prevent cross-brief contradictions.
