---
name: ship
description: 'Takes a finished change from review to checked live: Claude tests it, reviews it, updates the docs, puts it live, looks at the live page, and goes back if it is broken. Use for "ship it", "land it", "deploy the PR", "open the PR" (stops at the open request) and "update the docs" after a change shipped (docs only).'
version: 1.0.1
status: active
requires: [references/charter.md, references/thread-checkin.md]
triggers:
  - "ship it / ship this / ready to ship (review to checked live)"
  - "land it / land this / land and deploy / merge and deploy / deploy the PR (same; starts at Go live when a request is already open)"
  - "open the PR (stops at the open request) / ship pre-flight (stops after the review)"
  - "document this release / update the docs / update docs for what shipped / documentation sweep / doc sync (docs sweep, then stops)"
dependencies: [pr-reviewer, investigate]
owner: Charles
updated: 2026-12-28
source: Merges ship, land-and-deploy and document-release, each adapted from Garry Tan's gstack (https://github.com/garrytan/gstack, MIT). His originals are listed in imports/tan-gstack/_AGENTS.md.
wiring:
  runs: with-you
  starts: "\"ship it\", \"land it\", \"open the PR\" or \"update the docs\""
  runs_in: claude-chat
  reads: [pr-diff, repo docs, vercel deployments]
  writes: [code, docs, changelog, pr, live site]
  stack: []
  origin: imported
  label: Ship
---

# Ship

## What

One path from a finished change to a page Claude has checked live. To Charles "ship" means live, so this ends at the live page, not at an open request. Claude does the testing, the review, the fixes and the look at the live page itself.

**It asks nothing on the normal path.** The only stops are the charter's (`references/charter.md`, "Gates Claude works within" and "Talk with him first"); read them there. Every other fork: decide it, log it (a Project State decision on the work's project, tagged `judgment-call`), keep going.

## When

| He says | Run |
|---|---|
| ship it · ship this · ready to ship | steps 1 to 9 |
| land it · land this · land and deploy · merge and deploy · deploy the PR | a request is open: step 1, then steps 6 to 9 (run 2 and 3 first if its newest commit was never reviewed). None open: steps 1 to 9 |
| open the PR | steps 1 to 5, then stop |
| ship pre-flight, or a question ("is this ready to ship?") | steps 1 to 3, say what was found, then stop |
| document this release · update the docs · update docs for what shipped · documentation sweep · doc sync | step 1, step 4, commit by the route in step 6 (onto the request's branch while one is open), then stop |

**Don't fire when:**
- **An App Build run is in this chat.** "Ship it" there answers App Build's own Ship stop. App Build's launch step then runs step 1 here and goes on from step 6; its testing, review and stop are already done, and its checker does the live check.
- **"The docs" are not a repo's docs.** The docs phrases mean this page only when this chat changed a repo, or he names a repo or a release. A document he is writing (a Claude doc, a Google Doc, a report) is ordinary work: just edit it.
- A maker's page is on screen and he says `Publish`: that maker's.
- A build from a Build Brief, or the night run: it closes by its own page (`skills/orchestrate-build`).
- The change is known to be broken: `skills/investigate` first.

## How

Tools: GitHub reads and one-file commits are the Custom GitHub connector; deployments are the Vercel connector. **Attached chat only** marks git and `gh`, which work only in a chat with the repo in its code workspace, never in an unattended run. The connector can't open, merge or close a request, or create or delete a branch.

### 1. Know what is shipping
- Name the repo, the branch and what changed. The diff: `list_pr_files` for a request, `git diff` (attached chat only), else the changed files read with `get_file_contents` at both refs.
- **The live branch is read, never assumed `main`:** `get_repo` gives the default branch, and the newest production deployment names the branch pushes go live from (`list_deployments` with `target: production`; step 7 finds the project). Use it for the branch only.
- Write down two things for the way back, both from what the live address serves now: `get_deployment` with the live hostname as `idOrUrl` gives the deployment's id and `githubCommitSha`. Never use the live branch's head (the change may already be on it) or the newest production deployment (after a rollback it isn't the live one). No Vercel project: the last commit on the live branch before this change. If the live deployment is older than the newest READY production one, the site may be rolled back and pushes may not go live: find out why, and promote the new build in step 7 once it is READY. If the change is already in the live deployment, keep that id for step 7, and for the way back use the newest READY production deployment built before this change's first commit.
- Write down a third: the commit just before this change's first commit on the branch it was made on (once a request is merged, the merge commit's parent). Step 8 takes the old files from it.
- A database change in the diff is named in the report: the way back does not undo it.

### 2. Test it yourself
Run the repo's own build, type-check and tests (attached chat only), and open the changed screen. With no workspace: read the newest `list_workflow_runs` result for the branch, open the branch's preview deployment (never push a `[deploy]` to get one when that branch is the live one), and trace the changed code by reading it. Say in the report what could not be run. Never ask Charles to test, and never add a browser test to the repo.

### 3. Review (the gate)
Run `skills/pr-reviewer/SKILL.md` on the diff as it stands now, in a fresh helper when the chat can start one, because whoever wrote the change shouldn't be its only reviewer. Called from here, four things differ from that page:
- The diff is already confirmed (step 1): it asks nobody what is being reviewed.
- Scope drift is Claude's to settle: keep it when the work needed it and say so in the request; otherwise take it out.
- This page's card is the only card. The review opens none.
- Claude applies the fixes.

A **critical** finding is fixed, retested and reviewed again until none is left; three rounds on the same one means it isn't ready: stop, say so, and run `skills/investigate`. An **informational** one is decided and logged: fix it if it is cheap and in these files, else carry it and name it in the request.

### 4. Docs sweep
Read the README, the changelog, `docs/`, ARCHITECTURE, CONTRIBUTING, CLAUDE.md and TODOS where they exist, each against the diff.
- **Fix facts the diff made untrue:** a feature list, a path, a count, a command, a setup step, a name on screen. Check that names and numbers agree across the docs.
- **Never auto-update** (leave it, and name it in the report with what looks out of date):
  - README introduction or project positioning
  - ARCHITECTURE philosophy or design rationale
  - Security model descriptions
  - Do not remove entire sections from any document
- **Changelog,** if the repo keeps one: one entry in its own style (Added, Changed, Fixed, Removed; skip empty ones), in words Charles would use: what someone using it will notice, not how it was coded.
- **Version,** only if the repo keeps one: patch for a fix, minor for something new, major when something that worked needs changing by its user. Decide it.
- **TODOS,** if there is one: take out what this finished, add what the review left.

### 5. Open the request
Commits on the branch stay as they are; the merge squashes them. Attached chat only: `git push`, then `gh pr create --base <live branch> --title … --body-file …`. No git but Chrome is there: open it on GitHub's site under `references/browser-use.md`. A repo whose own rule is branch pushes (cbrain-ui), or a chat with neither route, has no request: say so and go to step 6 (for "open the PR": say it can't be opened here, and that the change is reviewed and waiting on its branch).

Body, six headings: **Summary** · **Changes** · **Test plan** (what Claude ran and saw) · **Pre-Landing Review** (findings and what was done) · **Scope drift** · **Documentation** (what changed, what was left).

### 6. Go live
Before merging: the head is still the commit that was reviewed, and its checks are green (`list_workflow_runs`; `gh pr checks --watch`, attached chat only). A red check is read (`get_workflow_run`, then `get_job_logs`) and fixed, never merged over. A conflict is resolved on the branch, then steps 2 and 3 again.

**Take the first route that applies.** An unattended run uses only 1 or 4.

1. **The repo's own rule wins.** cbrain-ui: commits go to `review`, `[wip]` on each and `[deploy]` on the last (`skills/checkpoint-deploy`). Never squash, never press a merge button, never commit to `main`. Then read which branch production was last built from:
   - `main`: going live is the guarded fast-forward, `run_workflow` on `branch-ops.yml` with ref `review` and inputs op `ff_merge`, source `review`, target `main`. It carries everything on `review`, so read `list_commits` first and name what else goes with it. Read its result (`list_workflow_runs`, then `get_workflow_run`). If it refuses, it stays refused: say the change is on the review address and not live.
   - `review`: the `[deploy]` commit is the go-live, and it carries everything on `review`. So steps 2 to 4 come first, on `[wip]` commits, and `list_commits` is read to name what else goes with it. If the change is already in the live deployment, make no new commit: go to step 7. If the deployment comes back as a preview, Charles's one Vercel click (Production, Branch Tracking, `main` to `review`) isn't made yet: say the change is on the review address, not live, and point to the open Next steps card that asks for that click. Never open a second card for it.
   - The docs phrases alone: `[wip]` on every commit, never `[deploy]`.
2. **Git in the workspace** (attached chat only): `gh pr merge <number> --squash --match-head-commit <reviewed sha>`. Use `--merge` instead when the repo's history keeps each commit.
3. **GitHub in Chrome,** under `references/browser-use.md`: merge the request there, squash.
4. **Commits straight to the live branch** through the connector, where the repo allows it: `create_or_update_file`, `replace_in_file` or `delete_file`, always passing `branch`, each one read back. On a Vercel repo every commit is its own live build, so only for a change that is safe one file at a time, with the file that uses a new thing going last.

No route fits: the change stays on its branch. Say plainly that it isn't live and why, and leave the card open.

**Marks.** `[skip ci]` skips GitHub workflows only and does not reliably stop a Vercel build. In a repo with workflows that run on a push, put it on every commit but the last. Never quote a check's cleared-by text in a commit message.

### 7. Check it live, by commit
1. Find the Vercel project from the repo, since the names can differ: `list_projects` with `repoUrl`, and the team id from `list_teams`.
2. Change already live before this ship: use the live deployment from step 1 and go to 3. Otherwise: `list_deployments` with that `projectId`, `target: production` and the `sha` now at the head of the live branch (after a squash that is the merge commit, not the branch's last one). None listed: look again without `target`; only a preview means it is not live. READY goes on. BUILDING or QUEUED: look again every 30 seconds, for up to 15 minutes. ERROR: read `list_deployment_events` with `builds: 1`. CANCELED: a skip rule stopped the build, so the live page is still the old one. The rule may have looked only at the last commit: if earlier commits in the push changed the site, it is not live; send one more commit that changes a site file by the same route. BLOCKED: Vercel refused the commit's author.
3. `get_deployment`: its target is production and the live address is in its `alias` list. READY alone is not live.
4. Open the live address (`web_fetch_vercel_url`, and in a browser when the change is how something looks) and find the thing that changed. Prefer the public address: fetching a protected one makes a share link that lasts up to 23 hours.
5. Then read `get_runtime_errors` for the project since the deploy, and `get_runtime_logs` for that deployment at error level. An error that was there before is named, not blamed on this change.

A new error, a build error or a missing change: diagnose it (`skills/investigate`, answering its questions yourself). The live page is broken for whoever uses it: step 8 first, diagnose after. Otherwise fix forward through steps 2 to 7.

No Vercel project behind the repo: live means the files read back from the live branch match what was sent. Say that is what was checked.

### 8. The way back
1. **Put the last good deployment back:** `request_rollback` with the deployment id from step 1. `get_deployment` shows the live address on it again.
2. **Put the old files back with forward commits,** by the same route: `git revert` (attached chat only), or by hand: each file this change touched goes back to how it was just before this change's first commit on that branch (the third thing from step 1; for a merged request, the merge commit's parent), new files deleted, each read back. Keep any later edit to those files that isn't this change. Never copy from the live branch when the work sits on a branch ahead of it (cbrain-ui's `review`): that wipes newer work. Never a reset or a force push.
3. **Turn normal deploys back on.** After a rollback Vercel stops giving the live address to new pushes until a deployment is promoted ([Vercel, Instant Rollback](https://vercel.com/docs/instant-rollback), read 2026-12-28). When the restoring build is READY, `request_promote` it. Skip this and every later ship looks READY and never goes live.
4. Run step 7 again on that build, then say it is rolled back.

None of this undoes a database change. Data that would have to be deleted to go back is a talk-first item in the charter.

### 9. Report
In plain words: what is live and its address · what Claude tested and saw · docs changed, and docs left alone and why · anything carried from the review. No ids. If it was rolled back, say that first. Log the ship on the work's Project State project with the commit, the deployment and the decisions.

## Progress tracking
Follows `references/thread-checkin.md` (naming convention and when to check in).
- kind: build-chat
- build: what is shipping + "ship", e.g. "Slide dedup fix ship" (thread_key "build-chat:<build in lowercase words joined by hyphens>"). One card for the whole path; the review and an App Build run add none of their own here.
- Opens when: step 1 has named the change, on the ship, land and "open the PR" ways in
- Checks in: end of every turn
- Closes when: checked live, or confirmed rolled back (`close_thread`, closed_how "live and checked" or "rolled back"); on "open the PR", at the open request (closed_how "request opened"). "Ship pre-flight" and the docs phrases open no card.

## Examples

### Example 1: "Ship it", on a static site's branch (replayed 2026-12-28 from a real release, read only)
Ten files, five commits, no version file, no workflows. Review: no critical finding. Docs sweep: the README still named the fifth tab "Open Questions" where the page now says "Red Flags", so that one name is fixed. Squash merge. The Vercel project has a different name from the repo; it is found by `repoUrl`, and its deployment by the merge commit: READY, production, live address attached. The live page matches the merged file and shows the new tab; no runtime errors. Nothing asked. (The live check was run for real; the review was a targeted read; the request, merge and way back were traced, not run.)

### Example 2: "Update the docs", after a change shipped
Steps 1 and 4 only. A count and a path are fixed. The README's opening line describes the app the old way: left, and named in the report.

## Pitfalls
- A step that names a tool nobody has. The three pages this replaced opened and merged requests through a connector that has no such tool, and read build logs with a Vercel tool that was gone. [seats and build, 2026-12-28]
- "Documentation: updated" taken as true. The replayed release said so, and its README still carried the old name of a tab. [replay, 2026-12-28]
- An open request reported as shipped, when Charles meant live. [RR-015]

## Changelog
- **1.0.2** (2026-12-28): a change that is already live before the ship is checked on the live deployment, and its way back is the last good production build from before the change (BB-2026-12-22-one-shipping-skill, night revision 2; seat c-stack).
- **1.0.1** (2026-12-28): the way back starts from what the live address serves and undoes only this change; the cbrain site's go-live commit comes after test, review and docs, and docs alone never go live; the live check looks up the production deployment; App Build runs step 1 first (BB-2026-12-22-one-shipping-skill, night revision; seats c-stack and github-integrations, CB-1093).
- **1.0.0** (2026-12-28): one path from review to checked live. Takes in `land-and-deploy` 0.1.1 and `document-release` 0.1.1, both deleted (their text is in git history). Claude tests, fixes and decides; nothing is asked on the normal path; routes that exist today; live check by commit; a way back that turns deploys on again; guards for App Build and for documents that aren't a repo's. Charles, 2026-12-22: "Approve" (CB-998); seats c-stack and github-integrations (CB-1086); BB-2026-12-22-one-shipping-skill.
- **0.1.1** (2026-10-23): Progress tracking section.
- **0.1.0** (2026-05-13): first version, from Tan's gstack /ship.
