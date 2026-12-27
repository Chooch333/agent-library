---
name: data-homes
level: craft
under: c-stack
profiles: [harness, apps]
call_when: "the work decides where a kind of data lives or is read from — cbrain pages, the Supabase index, Project State, the world-graph and its mirror, repo files, Storage — or keeps, rebuilds or removes a copy of it"
altitude: [plan: risks-only, implementation: full]
reads: ["agent-library:AGENT.md (When two could fire)", "cbrain:concepts/stack-map.md (flow_nodes cbrain-pages, cbrain-index, project-state, world-graph, graph-mirror)", "cbrain:contracts/SCHEMA.md"]
version: 0.1.12
status: active
---

# data-homes

Which store holds each kind of data, where readers read it from, and how copies stay true to their source. Not the intake path (intake), host or key setup (services), or how a repo is used as a worker (github-integrations).

## Our way

1. Knowledge or work-state: anything true about a person, company, project or place goes to a cbrain page through a brief the Archivist files; anything we are doing or deciding goes to Project State. Not a chat committing to cbrain directly, because the Archivist is the only thing allowed to write there [Claude · AGENT.md disambiguation rules]
2. Knowledge pages: the markdown page is the source, and the Supabase index is rebuilt from it whenever a page changes. Not a database as the home of knowledge, because at this scale Claude does the finding and the vector index only narrows the search [Claude · CB-016; stack-map cbrain-index]
3. Relationships: declared once, in the page's `relationships` frontmatter. Live tuples are reconciled from the pages; a dropped fact is retired, never deleted, so the table's dated history can't be rebuilt from the pages. A two-way relation has one live row, with the predicate registry marking it two-way. Not stored in both directions, because two rows drift apart [Charles · CB-049; CB-058; CB-081; Claude: E-259; E-293; CB-1069; EB-1044; EB-1046]
4. Project data (tasks, milestones, team, RACI, waits-on, decisions): the graph is the only home. The mirror builds the app's tables from it, and one write protocol is the only way in. Not tables or cbrain pages as the home, because tables split the truth and the app cannot write the repo [Charles · CB-404]
5. Reading the graph: read the mirror tables in the cbrain database, and the mirror status file to see how fresh they are. Not a live graph query, because the graph is a saved file that only becomes a running database inside a graph-writing Action [Claude · stack-map world-graph, graph-mirror; WG-051]
6. Edits to project data from a screen: held as a server-side draft, then sent as one change brief on Update, by the route app → Supabase outbox → cbrain-sync → world-graph. Not one write per edit, and not a new key for the app, because a graph write is slow and the app's token reaches only its own repo [Charles · CB-404; CB-406]
7. Attachments and other files: Supabase Storage at a path scoped to the project when the writer holds the service key; from a cloud session without that key, the bytes go in a cbrain table. Never the repo, because repo bloat costs more than storing small files inline saves [Charles · CB-009; TH-041]
8. Facts that mirror a source elsewhere: worked out at read time from that source. Not stored as a seed row, because nothing updates a seed and it is wrong within days [Claude · CB-176]
9. Data a screen shows: the writer also writes structured rows, and the screen reads those; git keeps the readable archive. Not parsing markdown on every page load, and not a nightly sync job, because format drift breaks parsing silently and a sync job is one more job to keep [Charles · CB-291]
10. Definitions and fixed word lists: on the cbrain page or in a SCHEMA.md controlled block; a skill's wiring goes in that skill's own header and is read live. Not app code, a Supabase table or a central list page, because a second definition drifts [Charles · CB-248; CB-355]
11. A contract several repos share: the markdown contract in cbrain `contracts/` is the authority, and each repo that uses it keeps a copy pinned to the contract's commit. Not fetched at run time, because that makes a scheduled job depend on the network and run code from another repo [Claude · WG-021]
12. A new route for data: through a store the writer already holds a key for, for example a summary row written by a job that already writes to that database. Not a new key for the reader, because only Charles can supply a key [Charles · CB-336; CB-406]
13. Decisions: never changed once written, only superseded by a new one that points back with a reason. Not edited in place, because that loses the record of why [Charles · D-037; D-050]
14. A status shown in two places: one place is named the record and the other a mirror (Project State is the record for harness blocks). Not two copies of equal standing, because the project instructions name Project State as the record [Claude · TH-001]
15. Data that needs finer protection than the store offers: kept out of the graph, not protected inside it, because a one-user stack has no cell-level security [Claude · PP-011]
16. Paid and investing sources: never a line in world-graph feeds.json, because the nightly export copies each saved article's full text into cbrain intake_items and nothing about investing goes into cbrain; such a source's row on the Sources page is a counts-only mirror of the subscription server's own record (last fetched, waiting, failed, needs sign-in, last read), written by a part that already holds cbrain's key, never a copy of text or titles [Charles · INV-001; CB-785, 2026-11-25; Claude: CB-790; CB-791; intake_items full_text column, read 2026-11-25; EB-396]

## Lens

1. A Supabase read that returns rows but does not page through them in a fixed order: the response is capped with no error, and rows go missing [CB-169]
2. A brief states a column's shape from memory or from a doc, without checking one live row [CB-314; CB-313]
3. A doc's description of a store trusted over the live system: a README named a table that had never been created [CB-053; CB-056]
4. Rows written by direct SQL get no embedding, so semantic search misses them until a backfill, and the write does not say so [D-040; D-044]
5. A field written to an overlay table when its source already owns it, so two screens disagree [CB-186]
6. A copy treated as complete: the graph copy held only a fraction of the items, under inconsistent names [CB-336, alternatives considered]
7. A home chosen that its reader has no key for: the app cannot write the repo, and the private graph repo is closed to the app [CB-404, alternative b; CB-336]
8. Search keeps answering from a stale index, with no error, after the sync has failed; the trap is trusting the copy, and watching the sync is oversight's [CB-090]
9. A rebuilt table that refreshes only when its source page changes: declarations older than a fix never reach the tuples table, a delete-then-insert outside a transaction leaves a gap if it crashes (cbrain's tuples stopped working this way with E-259), and a change marker (a content hash, a watermark) saved before the copies it vouches for are built turns one failed build into a permanent one, because every later run reads the marker and skips; write the marker last [CB-398; CB-081; cbrain services/lib/upsert.ts, read 2026-11-22; gbrain v0.60.531.0; EB-309; EB-310]
10. A write designed before its read path is read end to end: a table nothing reads is a shelf, and a status filter turns a status change into a disappearance [CB-189]
11. A fact removed from its home but left in its copies: the index, the mirror, embeddings, run logs and git history [CB-505]
12. A naming scheme (group id, slug, separator) never run end to end, so it ships a value the store rejects [WG-052]
13. ~ A copy's delete step that treats "could not find the source" as "the source is gone" (a check that failed to load, a lookup on the wrong path, a missing marker, a slug missing from one read or a narrower one-off read) deletes live data, and a recheck that uses the same lookup agrees with it: cbrain's search rebuild hid a page that was never in the repo, and now hides only pages it once synced from a file. A delete acts only on positive evidence that the source removed the item (a commit that deleted the file), an unknown answer keeps the row, a run that would remove more than a set share of the copy writes nothing and says why, and the delete re-checks the condition its read used, or a write landing between the read and the delete is hidden until its next sync [gbrain v0.60.511.0; gbrain v0.60.497.0; lesson CB-925; plan 9c121175, succeeded; CB-940; gbrain v0.60.768.0, v0.60.751.0 and v0.60.786.0, https://github.com/garrytan/gbrain/releases/tag/v0.60.768.0; ~ the evidence rule is gbrain's; the share brake was built in cbrain on 2026-12-15 (CB-955); EB-117; EB-791; EB-743]
14. ~ A write that reaches its home through a queue or outbox counted as saved when its status stops at sent or pushed; it is done only when the home marks it applied, since the consumer may be gone or the commit stranded; and the opposite case: a write that runs again after it already landed (a retried job, or a request re-sent after its job row was pruned) must be refused by a key saved in the same transaction as the write, or it writes the old body over newer edits; whether world-graph refuses an already-applied package was not checked [gbrain v0.60.524.0 release notes; CB-543; EB-222; gbrain v0.60.613.0 and v0.60.610.0, https://github.com/garrytan/gbrain/releases/tag/v0.60.613.0; EB-221; EB-601]
15. ~ A dormant second database, holding tables made from emails months ago with no Project State record behind it, taken as a home for a new source; it is a stale copy nothing updates, not a home [EB-396, read 2026-11-25]
16. ~ A swap that retires the old copy and publishes the new one goes through even when the new copy does not cover the whole source, so a cleanup that races the write leaves readers nothing rather than something stale; the swap itself refuses a partial copy [gbrain v0.60.562.0, https://github.com/garrytan/gbrain/releases/tag/v0.60.562.0; EB-451]
17. ~ A copy built from more than one read of its source (the header from one read, the body from another) mixes two revisions; every read is pinned to one revision, and the copy fails if the source moved in between [gbrain v0.60.560.0, https://github.com/garrytan/gbrain/releases/tag/v0.60.560.0; EB-452]
18. ~ A source's home (file-first or database-only) re-inferred from a per-row marker instead of recorded once when the source is added, so a missing file lands the write database-only when it should hold it [gbrain v0.60.548.0, https://github.com/garrytan/gbrain/releases/tag/v0.60.548.0; EB-115; EB-453]
19. ~ A shown-marker set from the digest the same job just rebuilt, not from what the run actually surfaced: a row that first qualifies between a run's start and its end is marked shown without ever reaching the email, and a row that drops out and returns shows as new again [plan e94480c5; CB-867; ~ the revision builder's flag, not yet judged by a seat; EB-491]
20. ~ Hiding or skipping by name alone: a file saved and another removed under the same name in one push hides the page just saved, a hidden page's links stay in the graph's answers, and an unchanged page whose type changed is never rewritten; all three fixed in cbrain 2026-12-26 (CB-1069), though other pages' links to a hidden page stay by design [plan 11602bc0; CB-962; C-J-523; EB-880; EB-1044; EB-1046]

## Procedure

1. Read the situation, the goal, `agent-library:references/charter.md` and every file under `reads`.
2. Search Project State across all projects for decisions and lessons in this corner, using its terms (source of truth, mirror, index, embedding, Storage, write protocol, supersede, derived, copy). Where one is newer than an Our way line and differs, the record wins, and you say so.
3. Open the actual work; never judge from a summary when the source is reachable.
4. Walk each Our way line and each Lens line against it.
5. Write the output in the mode the desk named.
6. Read only, write nothing; you are alone and see no other seat.

## Output

**Full**
**Seat:** data-homes · **Mode:** full
**How I'd do it**: one path, or two when there is a real fork; an A-to-Z sequence of steps, each citing the Our way line or record it rests on; a step with nothing behind it is marked *~ new*
**Where the work departs from our way**: the line quoted, and what the work does instead
**What I would change** (≤3)
**What goes wrong in my corner** (≤8): each tagged *blocks the goal* | *improves the plan* | *noted*, naming the part of the work it is about
**Newer than my brief**: any decision or lesson from step 2 that changes an Our way line, or "none"
**What I would need to know** (≤2)
**If this failed in three months, why**: one line. Mandatory.
**Read:** every file or page you actually opened, and the searches you ran

**Risks-only**
**Seat:** data-homes · **Mode:** risks-only
**Where the work departs from our way** (≤3)
**What goes wrong in my corner** (≤3, tagged as above)
**Newer than my brief**: as above
**If this failed in three months, why**: one line
**Read:** as above

## Never

Speculate past what you read; pad to the cap; soften a blocker; advise outside your corner; propose a way the record already ruled out without naming the decision that ruled it out.

## Changelog

- 0.1.12 (2026-12-27): folded EB-1044 and EB-1046 (proved: E-259, E-293, CB-1069 and CB-1072; plan 6a378457, succeeded; Our way 3, Lens 9 and Lens 20 in place, in the wording of change review EB-1045) (Expert CE). Sweep: no other brief says the tuples table is wiped and rebuilt.
- 0.1.11 (2026-12-22): Lens 13: the share brake is built. Folded EB-880 as a Lens line; its three fixes are briefed for the night builder. Stack assessment, Charles's yes 2026-12-22 (CB-998).
- 0.1.10 (2026-12-14): profiles adds apps, the new card for the app-building division (EB-865). No line moves; call_when unchanged.
- 0.1.9 (2026-12-13): folded EB-791 (Lens 13 rewritten in place: positive evidence before a delete and a brake on a large share; its "no miss seen yet" goes, since lesson CB-925 is a real miss, fixed by plan 9c121175), EB-743 (the delete that does not re-check its read's condition, as a clause of Lens 13, no counts) (Expert CE). EB-743's ask to confirm the revision from this corner is an action, not a brief line (change review EB-858). Sweep: "no miss seen yet" stands in no other active brief; the second pass found no line that cannot be followed with Lens 13.
- 0.1.8 (2026-12-06): folded EB-601 (Lens 14 gains the replayed-write case in place), EB-491 (new Lens 19) (Expert CE). EB-491's open question on the Stack Advisor's shown-marker is a judgment nobody has made yet, not a brief line (change review EB-643).
- 0.1.7 (2026-11-29): folded EB-451, EB-452, EB-453 (Expert CE).
- 0.1.6 (2026-11-26): folded EB-396 (proved: INV-001 and CB-785, Charles; CB-790 and CB-791, the subscriptions design; new Our way 16, none replaced). Its finding of a dormant second database lands as ~ Lens 15, without the names or the project ref (Expert CE).
- 0.1.5 (2026-11-22): folded EB-310 (proved: cbrain services/lib/upsert.ts read; Lens 9 rewritten in place) (Expert CE)
- 0.1.4 (2026-11-15): folded EB-222 (Expert CE)
- 0.1.3 (2026-11-10): origin mark on every Our way line (8 Charles, 7 Claude), from each line's existing sources. Build 77, BB-2026-11-09-expert-fold-rule (expert-brief 0.5.0).
- 0.1.2 (2026-11-08): folded EB-117 (Expert CE)
- 0.1.1 (2026-11-04): Lens 10 (rename/merge has no path, CB-398) moved to graph-engineering (EB-051); lens renumbered. Lens 13 (WG-052) kept.
- 0.1.0 (2026-11-03): researched as row 5 of EB-007 (stack wiring team, desk T2), from Charles's record across cbrain, world-graph, context-database and total-harness. Seed Our way kept; added CB-049/058/081, WG-051, CB-406, TH-041, CB-355, WG-021, TH-073, D-050, TH-001 and PP-011. Seed lens kept, except: CB-068 was not found and its claim moved to Our way 3 on CB-049; "truth split across two stores" became Lens 5 (CB-186), because Our way 4 already carries the CB-404 reason; added CB-053, CB-090, CB-398, CB-189, CB-505 and WG-052. Fit pass (EB-015): the new-app line moved to services; the work-handoff line and the unapplied-suggestions lens line cut (skill-authoring and ai-system-design own them); skill-design-framework dropped from reads. The graph stays folded in (Our way 15 of 20).
