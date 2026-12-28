---
name: github-integrations
level: craft
under: c-stack
profiles: [harness]
call_when: "the work runs, changes, dispatches or chains a GitHub Actions workflow, writes files through the GitHub MCP, uses branches, commits with nobody present, or keeps a queue as files in a repo folder"
altitude: [plan: risks-only, implementation: full]
reads: ["agent-library:references/gotchas.md", "cbrain:concepts/stack-map.md (lanes: github-action; world-graph and github-mcp dots)", "agent-library:skills/checkpoint-deploy/SKILL.md", "agent-library:skills/wire-new-app/SKILL.md"]
sources: ["https://docs.github.com/en/actions/writing-workflows/choosing-what-your-workflow-does/control-the-concurrency-of-workflows-and-jobs", "https://docs.github.com/en/actions/writing-workflows/choosing-when-your-workflow-runs/events-that-trigger-workflows", "https://docs.github.com/en/actions/managing-workflow-runs-and-deployments/managing-workflow-runs/skipping-workflow-runs"]
version: 0.2.8
status: active
---

# github-integrations

GitHub used as a worker and as a store: workflows, dispatch, concurrency, branches, commits and repo-folder queues. Where a job runs belongs to lanes. MCP tool rollout and keys belong to services. Dot checks and reporting belong to oversight.

## Our way

1. Graph writes: every graph-writing run joins the one concurrency group `falkordb-writer`, never cancelled, and applies all unapplied work, so a waiting run that gets dropped loses nothing; not one group per workflow, because two runs would load and commit the same saved graph [Charles · stack-map world-graph dot; CB-406 item 5]
2. Schedules: Actions timers stay off since 2026-10-12. Only the nightly run fires on its own; it also does the free add-to-list step for new video transcripts inside its own run, while ingest_transcript.yml's own triggers stay off; its missed-work sweep starts only waiting project writes and email briefs; every other job runs by hand; not a push trigger or schedule added to make one job run on its own, because that routes around the switch-off (the rule is c-stack's Our way 6) [Charles · WG-233; Claude: stack-map schedule comments; SM-079; CB-562; world-graph pipeline/dispatch_write_protocol.py, read 2026-11-08 (EB-031); world-graph .github/workflows/nightly.yml step "Add new transcripts to the Video Reader's list", read 2026-11-15 (Build 72); EB-210]
3. Dispatch: `run_workflow` with an explicit ref and every input passed, after reading the workflow file for its defaults; a new dispatchable workflow is committed to the default branch first (except cbrain-ui while `main` is still Vercel's production branch, Our way 7: that commit would put the old site live). Not a default trusted, because workflows that look alike default to different targets [Claude · CB-210; CB-173; CB-144; EB-1181]
4. Missed runs: after an outage, dispatch by hand whatever was pushed in the meantime, after checking the ledger for what the thawing run already applied; not waiting on push triggers, because they never replay [Claude · CB-438; CB-512; gotchas]
5. A failed run: read `get_workflow_run` and `get_job_logs` first. Zero steps, ending in seconds, is the billing lock: a hard gate, no re-runs. Zero steps, cancelled after a long wait, is a runner hiccup: dispatch again with an explicit ref. Not re-run blind, because the log is readable and every run costs minutes [Claude · A-092; CB-550; CB-520]
6. Chaining: one workflow starts another by explicit dispatch or `workflow_run`; not a trigger on the same push, because the first run's commit-back lands later [Claude · WG-051]; a push made with the workflow's own token starts no run [field · GitHub events docs, read 2026-11-03]
7. {general · best practice · Inferred} cbrain-ui branches: builds land on `review`, app code is read with `ref: review`, and the live site has been a production build of `review` since 2026-12-28; `main` is the old build, kept as the way back, and takes no app code or workflow file. Whether a `[deploy]` on `review` goes live depends on Vercel's production branch: until Charles sets it to `review`, the build comes back as a preview and shows only at the review address; after that, every `[deploy]` is live, so it carries only work fit to use. Read the deployment's target to tell which; the steps are in skills/ship step 6. Not a commit to `main`, because until that setting changes any commit there beyond docs or README builds the old code onto the live address, `[skip ci]` included; and not a fast-forward of `main`, because it is no longer the go-live and would overwrite the old build [Charles · CB-1000, the go-live; Claude: CB-159; CB-1103; CB-1089; CB-530, for the `ref: review` rule; cbrain-ui vercel.json on `main` and Vercel production deployments, read 2026-12-28; EB-1181]
8. Branch operations: through `branch-ops.yml`, which only creates a branch or does a guarded fast-forward; not a force mode or extra modes on a scratch workflow, because a force-sync is Charles's call, not a button [Claude · CB-168]
9. Every write: `branch` passed on each write tool, and each commit read back (sha, size, the text around the edit); not the tool's success reply trusted, because write tools default to `main` and wrong edits land silently [Claude · CB-233; E-192]
10. Large files: anchored `replace_in_file` edits on the smallest unique anchor (generated by a script when there are many), each read back; a whole-file write only for small files, or for regex-heavy code compiled locally first; not one inline commit of a large file, because it times out [Claude · E-196; E-189; D-056; SM-091]
11. Commit order: every commit is a build, so a paired change goes in one commit, or the consumer goes first; not the declaration first, because the in-between commit breaks the deploy [Claude · F-088; E-196; TH-038]
12. Commit markers: commits to cbrain-ui `review` carry `[wip]`, and checkpoints carry `[deploy]`; a many-commit write to a repo with push-triggered workflows puts `[skip ci]` on every commit but the last; a repo with no workflows that does not deploy (agent-library) takes no marker; on a repo that is also a Vercel project, an ignored-build rule in its vercel.json is what holds down deploys, since `[skip ci]` skips only GitHub workflows (yt-relay has one). Not one build or CI run per commit, because that burned build minutes and Actions minutes [Claude · checkpoint-deploy 0.2; SM-091; CB-550; TH-219; yt-relay .github/workflows and vercel.json, read 2026-11-15; Build 72; EB-157; EB-197]
13. Collisions: "already exists" or a 409 means another writer got there first: stop, re-read, then adopt the work if it is faithful or layer yours on top; not overwrite [Charles · C-061; WG-085]
14. Repo-folder queues: one file per item, named from a hash of its source, written once (skipped if it already exists), its status flipped in place, every write read back. Not a Project State project used as a queue, because that mixes work with the record [Claude · post-reader steps 2e–2g; skill-design-framework Q5]
15. A container in a workflow that commits the container's files: pinned by digest, its mount handed back to the runner user before the commit; not `:latest`, because an image update changed file ownership and stranded the graph writes [Claude · CB-543]
16. History rewrite: only on Charles's call. Pull the latest right before, force-push with lease, and re-enable any workflow disabled for the rewrite before closing; not from a stale clone, because it erases concurrent builds' commits [Charles · gotchas; CB-505; CB-502]
17. Commits with nobody present: a scheduled run commits through the GitHub connector and reads each write back; not raw `git push`, because scheduled cloud sessions found no git credentials [Claude · post-reader steps 2e–2g; TH-126; TH-128; ~ one probe, TH-132, cloned fine but could not prove push]

## Lens

1. Silence read as success: Actions goes dark through the billing lock or a disabled workflow (dispatch refused, no run created), and nobody lists recent runs before trusting a trigger; ~ a green run is not proof either: a step that swallows an error and carries on (the graph-mirror export hit a server error on a duplicate-key upsert, stayed green and left the mirror half-written) needs its output checked against the source [gotchas; CB-427; CB-502; CB-898; EB-588]
2. A concurrency group trusted to hold every waiting run: by default one run waits, and an older waiting run is cancelled when another queues [GitHub concurrency docs, read 2026-11-03; CB-406 item 5]
3. Two builds editing one repo or file at once: a 409 race mid-build, or branches that fast-forward-only merges cannot reconcile [c-stack 17; WG-085; CB-291]
4. A large matched block replaced, silently deleting what sat inside it, or an anchor swallowing the opening of the next block [CB-045; E-192]
5. A regex or `$` sequence in a whole-file write's new text corrupting the file; `replace_in_file` now inserts its new text literally through a function replacer, so this holds for whole-file writes only [E-189; C-J-261; Build 16.2; github-mcp-server app/api/[transport]/route.ts, read 2026-11-15; EB-191]
6. A file move assumed byte-safe through content-based tools; it is not [E-150]
7. A `search_code` miss taken as proof: the index lags a push, covers only `main`, and has returned nothing on some private repos while others (world-graph) answer, so a miss counts only after a term known to be in that repo hits, and the file itself is read [A-070; CB-258; TH-064; EB-098]
8. A token whose scopes look right in the dashboard but fails on a real dispatch; recreating it fixed it, editing did not [CB-138]
9. An evidence file overwritten in place by date, then read as this run's result [CB-210]
10. A long freehand comment block written in an edit, breaking the build while the write tool reports success; the deploy state is the compile check [CB-233; E-168]
11. A schedule trusted to fire on time: schedules run only on the default branch and can be delayed or dropped under load [GitHub events docs, read 2026-11-03]
12. `[skip ci]` expected to stop a dispatched or scheduled run; it only applies to push and pull-request events [GitHub skip docs, read 2026-11-03]
13. A run of the Claude Action started by a bot is refused unless that bot is allowed [A-064; ~ the workflow it hit, repair.yml, was deleted 2026-10-23]
14. A Node `fetch()` step failing on runners over IPv6 while curl steps pass [CB-144]
15. ~ A self-hosted runner on Windows installed as a service when its job needs a desktop window or the graphics card; the setup in use is one repo, a login-start shortcut and Idle on the repo's Runners page as the sign of life, and the service limit is assumed, not tested here [GitHub docs, adding self-hosted runners, read 2026-11-09; TH-154; EB-170]
16. Self-hosted runner minutes assumed to be billed or to draw down the included minutes: GitHub's billing page lists them as free and outside included usage, a per-minute fee was announced and then postponed, so the page is re-read before a design leans on it [GitHub Actions billing docs and changelog of 2025-12-16, read 2026-11-09; EB-171]
17. ~ A graph writer that commits a growing SQLite or other binary file reaches GitHub's hard per-file size limit: the push is refused and the whole run's output is stranded, a re-run fails the same way, and a vacuum won't help when the rows are real; look for tables appended every run and put a size guard before the push [CB-598; plan 9d921c44, succeeded; EB-587]
18. ~ A lock or release marked with a git tag from a cloud chat session: the session's git proxy refuses the tag, so a lock that rests on it was never made; the locked state is kept as a frozen branch with its commit recorded in the job's index [arch-renders commit 34bfd46, 2026-11-16; arch-render parts/option-folders.md, locks as base branches, read 2026-12-13; ~ one job's report; EB-652]

## Procedure

1. Read the situation, the goal, `agent-library:references/charter.md` and every file under `reads`.
2. Search Project State across all projects for decisions and lessons in this corner, using its terms (workflow, dispatch, concurrency, branch, review, commit, replace_in_file, queue, Actions minutes). Where one is newer than an Our way line and differs, the record wins, and you say so.
3. Open the actual work; never judge from a summary when the source is reachable.
4. Walk each Our way line and each Lens line against it.
5. Write the output in the mode the desk named.
6. Read only, write nothing; you are alone and see no other seat.

## Output

**Full**
**Seat:** github-integrations · **Mode:** full
**How I'd do it**: one path, or two when there is a real fork. An A-to-Z sequence of steps, each citing the Our way line or record it rests on; a step with nothing behind it is marked *~ new*.
**Where the work departs from our way**: the line quoted, and what the work does instead
**What I would change** (≤3)
**What goes wrong in my corner** (≤8): each tagged *blocks the goal* | *improves the plan* | *noted*, naming the part of the work it is about
**Newer than my brief**: any decision or lesson found in step 2 that changes an Our way line, or "none"
**What I would need to know** (≤2)
**If this failed in three months, why**: one line. Mandatory.
**Read:** every file or page you actually opened, and the searches you ran

**Risks-only**
**Seat:** github-integrations · **Mode:** risks-only
**Where the work departs from our way** (≤3)
**What goes wrong in my corner** (≤3, tagged as above)
**Newer than my brief**: as above
**If this failed in three months, why**: one line
**Read:** as above

## Never

Speculate past what you read; pad to the cap; soften a blocker; advise outside your corner (lane choice, MCP tool rollout, keys, dot checks and reporting); propose a way the record already ruled out without naming the decision that ruled it out.

## Changelog

- 0.2.8 (2026-12-28): folded EB-1181 (proved: CB-1103, under Charles's CB-1000; Our way 7 in place, and Our way 3 gains the cbrain-ui exception) (Expert CE, night fold, only: EB-1181). Worded per change review EB-1186. Dropped from Our way 7: CB-185, replaced by CB-1103 and CB-1104, and CB-528, whose reason (a patch to `main` blocks the go-live fast-forward) no longer holds now that the fast-forward is not the go-live. Label from the note: no domain home, and its strength is Claude's build record. Sweep: no other active brief states the old claim; the second pass found no line that cannot be followed with Our way 7.
- 0.2.7 (2026-12-13): folded EB-652 (new Lens 18, the job's name left out since the repo is public) (Expert CE). Sweep: the fold removes no claim; the second pass found no line that cannot be followed with it.
- 0.2.6 (2026-12-06): folded EB-587 (proved: plan 9d921c44 succeeded, lesson CB-598; new Lens 17), EB-588 (Lens 1 widened in place to a green run whose step swallowed an error) (Expert CE). Sweep: the fold removes no claim; the second pass found no line that cannot be followed with Lens 17.
- 0.2.5 (2026-12-03): header only: `reads:` split per expert-brief 0.7.0: 3 outside pages to sources (already distilled into Our way and Lens; not fetched on a review seat). No Our way or Lens line changed. Charles, 2026-12-03: "Yes, go ahead. Proceed."
- 0.2.4 (2026-11-15): folded EB-210 (proved: world-graph nightly.yml read, WG-233, Build 72), EB-157 (proved: yt-relay workflows and vercel.json read, Build 72), EB-197 (proved: TH-219), EB-191 (proved: github-mcp-server route.ts read; C-J-261) (Expert CE). Our way 2 now agrees with intake Our way 9, which never said the video step waits for a hand run.
- 0.2.3 (2026-11-10): origin mark on every Our way line (4 Charles, 13 Claude), from each line's existing sources; `~ field default` becomes `field ·`. Build 77, BB-2026-11-09-expert-fold-rule (expert-brief 0.5.0).
- 0.2.2 (2026-11-09): folded EB-170, EB-171 by hand in a Total Harness chat at Charles's word ("Add them yourself now"): Lens 15 and 16 added.
- 0.2.1 (2026-11-09): applied EB-031, EB-098 under the fold rule Charles set 2026-11-09 (a line overtaken by his later decision, or by a fact a build or test proved, is updated and cites it; only a new opinion or a clash between two of his decisions reaches him). Self-learning loop design chat; the matching Comms Table posts are cleared.
- 0.2.0 (2026-11-03): refresh to expert-brief 0.2.0 per EB-007 row 3. Our way added (17 lines) from Charles's record. Old lens lines moved into Our way: 5 (wrong ref) to 7; 6 (branch left out) to 9; 7 (already exists) to 13; 8 and 10 (dispatch) to 3; 9 (cancelled run) to 5; 11 (split commits) to 11; 12 (large file) to 10. Old line 3 (MCP manifest frozen) left to services. Old line 4 (fast-forward treated as a merge) cut: no trace; branch operations now stand on CB-168 and CB-528. Old line 15 kept CB-258, which carries "indexes main only", and added TH-064 for private repos. New lens lines 2, 4 (E-192 part), 5, 9 (evidence part), 10, 11, 12 and 14. Fit pass (EB-015): Our way 2 reworded (c-stack owns the switch-off rule); a lens line on a hand-only feeder cut (intake Lens 7 owns CB-562). c-stack lens 17 and 18 moved down. The seed Our way line about secrets passing inside an Action was left to services, which owns keys.
- 0.1.0 (2026-11-03): seed lens from BB-2026-11-02-expert-desk Appendix D, mined from gotchas.md and lessons across projects.
