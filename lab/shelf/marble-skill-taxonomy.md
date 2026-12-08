---
tool: Marble Skill Taxonomy
does: "Open prerequisite graph of primary-school learning (about 1,800 concepts) with mastery evidence, check questions, curriculum-standard links and teaching research per concept, as plain JSON"
verdict: shelf
verdict_note: "math: the Coherence Map beats it (34 of 53 referee links found); science: hard links usable with a hand check (32 of 40 sound); teaching research is a draft (5 of 20 claims backed)"
come_back_when: "the Dean scopes its science skill map, or a math skill has no Common Core standard; its evidence lists serve as mastery-check drafts now"
blocks: [17]
brief: marble-skill-taxonomy
report: learning-pathway-marble
reviewed: 2026-12-08
draft: false
gives: [concept prerequisite order, per-concept mastery evidence, check questions, standard-to-concept links, misconceptions and teaching activities]
needs_beside: [the Coherence Map for math (lab/data/coherence-map-k5.csv), a hand review of each science branch used, the parents' limits on values-laden subjects]
waits_on: [dean]
stack_parts: [dean, kids-ed, family-players, supabase-mcp, chats, b17]
reusable_idea: "Plan learning backwards from a goal concept through its unmet prerequisites, and end every pathway on that concept's observable evidence instead of on a finished lesson"
could_unlock: "Afterward you could have every dean pathway draft read a stored skill map instead of a subject expert naming the skills from memory: the steps come in hard-prerequisite order from a pinned copy of the graph, each step ends on that topic's evidence criteria as its b17 rubric, each step links to a live kids-ed explainer by topic id, and any step with no explainer becomes a ready New explainer line for explainer-maker (dean, kids-ed, family-players, s02, s07, b17); and, with marble-builder, end a pathway on a fresh transfer task that the page scores, not a finished lesson (s07, b17). This needs a few things first: one branch's hard links checked by hand, a topic-id field on each kids-ed explainer, the graph pinned to one manifest checksum, and, for scores to be kept, a private per-player record off the public site (Inferred)"
inferred: [blocks, gives, stack_parts, reusable_idea, could_unlock]
---
## Verdict history
- 2026-12-08 · Shelf (report complete: math order from the Coherence Map instead, science hard links usable with a hand check; next steps handed to the Dean, no harness work, Charles) · Tested: grade 3–5 math vs the Coherence Map, three science branches hand-checked, teaching sources opened (learning-pathway-marble report)
- 2026-12-08 · Shelf (17 of 20 hard links sound, 3 overstated, 2 missing; usable as a starting order with a hand read) · Tested: built an 11-step pathway from the pinned graph with a script and hand-checked every hard link in two branches (learning-pathway-marble report)
- 2026-12-07 · Shelf · Discovery, unattended (marble-skill-taxonomy)
