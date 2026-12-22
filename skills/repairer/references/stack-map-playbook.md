# Stack-map edit playbook

*Copied verbatim from the old Stack Manager skill (deleted 2026-12-22, in git history) v0.1.0 (steps 5 and 8, and the full Rules section), per BB-2026-09-21-inspector-repairer step 6 — the Repairer's target-editing job (when the target is the stack-map) is the split-off half of what Stack Manager used to do alone. Stack Manager itself is now a deprecated pointer (the old Stack Manager skill (deleted 2026-12-22, in git history)); this is the surviving copy of its editing procedure and rules.*

## Editing the map (step 5, verbatim)

**5. If accepting or modifying:** edit `concepts/stack-map.md` via `replace_in_file` (exact-anchor discipline — the old string must be unique in the file), touching both the frontmatter `components` entry and its mirror row in the `## Components` table so the two stay in sync. Then `rebuild_index` (incremental) on cbrain.

## Verifying the edit (step 8, verbatim)

**8. Batch close.** If anything was committed to the map this run, verify `get_entity('stack-map')` still parses (frontmatter loads, `components` is a valid list). End the run with a one-line summary note on `stack-map` (suggestions seen / accepted / modified / rejected) so a run's shape is visible without re-deriving it from individual decisions.

## Rules (verbatim)

- **Never edit the map without a decision row.** The decision *is* the audit trail; an edit with no decision breaks the reconstruction chain the whole design exists to guarantee.
- **Never dispose without completing the move.** A suggestion that was reasoned about but left open is indistinguishable from one that was never reviewed — always `complete_next_move`, including on reject.
- **Frontmatter field names are a contract.** `id`, `layer`, `status`, `job`, `competes_with`, `depends_on` are consumed by skills (`get_entity`) and the cbrain UI's graph view. Extend with new fields if a suggestion genuinely needs one; never rename or repurpose an existing field.
- **Conflicts between the map and live state resolve toward live state**, and the resolution is logged — the map is a description, not the source of truth about the stack itself.
- **Rejections leave the same trail shape as acceptances.** A reject still gets a decision with rationale and a completed move; there is no lighter-weight path for "no."
- **This role never files suggestions, only disposes them.** Noticing an unrelated stack drift while reviewing the queue is not licence to edit the map outside the suggestion it was invoked to resolve — file that observation as its own `MAP-EDIT` suggestion for a future pass instead.

*(The Repairer adapts "never edit the map without a decision row" to its own equivalent: never apply a Punch List item without writing back via `set_punch_status applied` — the Punch List item + note is the Repairer's audit trail, playing the role the decision row played for Stack Manager. "Never dispose without completing the move" maps to "never leave an item picked up without a terminal write" — `applied`, `held`, or `failed`, never silently abandoned mid-run.)*

## Stack Flow part facts and stories (added 2026-10-05, Build 11.7.11 (BB-2026-10-04-stack-flow-part-stories))

- **Four facts on every `made_of` part.** Each part in a flow dot's `made_of` carries `runs_on` (the exact thing that runs it, named the way the product names it — e.g. "Vercel Cron Job → function in Vercel project email-watcher, every 15 min", "Claude Code scheduled task (cloud)", "Nothing — it's a folder"), `thinks_with` (AI model + how it's paid, or exactly "No AI"; never guess a model name), `instructions` ("Its own code in the <repo> repo" and/or "Skill: <path> in agent-library"), and `saves_to` (repo + folder, Supabase project + table, Gmail label, or "Nothing"). A fact that can't be confirmed says "not confirmed — <why>". Check each fact against the code/config the part's `ref` points to before writing it.
- **Story and overview.** Each part carries `story` (2–4 plain sentences written only from the four facts plus `does`/`lives`; no file paths or code names). Each dot carries `overview` (2–4 sentences, end to end, saying where results land). The Stack Flow side panel shows `overview` and `story`, never `ref` or the four facts.
- **Rewrite rule.** Whenever any of the four facts (or `does`/`lives`) changes, `story` — and the dot's `overview` if affected — must be rewritten from the updated facts in the same change. When fixing a fact, rewrite the story/overview in the same commit; never commit a fact change alone.
