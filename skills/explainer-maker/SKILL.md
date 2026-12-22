---
name: explainer-maker
description: 'Use when Charles (or a boy with him) says "New explainer: <topic>" or "Upgrade explainer: <name>" (also "refine" or "update" an explainer by name) in a Claude chat: build or rebuild a kids'' 3D explainer page from the kids-ed kits at the standard he approved on 2026-12-21, run its checks, show it as an artifact, and on "Publish" put it on the boys'' Explore site after a robot check. "Hide: <explainer>" takes one off Explore; "Show: <explainer>" puts it back.'
version: 0.2.0
status: active
triggers: ["New explainer: <topic>", "Upgrade explainer: <name>", "Refine or update an explainer named by Charles", "Publish (after an Explainer Maker page is on screen)", "Hide: <explainer>", "Show: <explainer>"]
owner: Charles
source: Design Assist chat DA-1111-ed-explainer-home (2026-11-11); R&D lab cell build (2026-11-10/11); the Dean's new-look chat (2026-12-21/22)
requires: [references/thread-checkin.md]
wiring:
  runs: in-chat
  reads: [Chooch333/kids-ed kit/README.md, kit/journey/PLAYBOOK.md, kit/journey/pages/, kit/<kit>/PLAYBOOK.md, tools/publish.md]
  writes: [Chooch333/kids-ed kit/journey/pages/<slug>/, public/explainers/<slug>/, cbrain db ed_explainers, runs/<slug>/]
  stack: [kids-ed]
  origin: yours
  label: Explainer Maker
---

# Explainer Maker

Turns a topic, or an older explainer, into a 3D page the boys open on **Explore**, their explainers site. The know-how
lives in the kits (rulebook, engine, finished examples). This skill only sets the order and the stops. Charles decides
when a page is published.

**The bar.** Inside a Nerve Cell, Inside a Red Blood Cell and Inside an Artery (kit `journey`). Charles: "This is the new
standard!" Anything below them is a draft, not a delivery.

## 1. Read the kit (every time, before writing a line)
- **Get a working copy of the repo** `Chooch333/kids-ed` in the code workspace (attach it with push access, clone it, then
  `npm ci --prefix tools`). The journey kit needs one: pages are built, looked at and checked there. No code workspace in
  this chat: say so and stop.
- Read `kit/README.md` first. It says which kit fits. **Cells, tissue and living parts use `journey`.** If no kit fits, say so in
  one line and stop. Never stretch a kit to a topic it wasn't made for, and never build from memory of the kit.
- Then read `kit/journey/PLAYBOOK.md` whole, and **look at the three finished pages** with `kit/journey/look/look.mjs` before planning.
- Check what exists (Supabase `execute_sql`, project `lpeswznkxzeeyiqaewma`: `select slug, title, kit, version, status from
  public.ed_explainers;`). A topic that is already there is an upgrade or an edit, never a copy.

## 2. Which job is it?
- **New explainer.** Plan it from the playbook's section 1, then build.
- **Upgrade** (an older page, kit `cell`): the playbook's section 9. Same slug, version up by one, planned again from the
  start. Keep the checked facts; do not port the old drawing or its stop order.
- **Refine** (already kit `journey`): edit `kit/journey/pages/<slug>/`, rebuild, check. Never edit the built page. A fix that belongs
  to every page goes in `engine.js` or `bio.js`; then rebuild and re-check every journey page.

## 3. Build (one answer, whole)
- Say the plan in a few lines first: the story, the stops in order, the real data found. Then build without waiting.
- Real measured data before drawing by eye. Every card line and every "How the Model is Different" note is checked against a
  source as it is written, into `science.md` by stop name. A line no source supports is rewritten or cut.
- Look, fix and look again, many rounds, with the playbook's six questions. The first draft is never the standard.

## 4. Check before showing
- `node tools/check-explainer.mjs --slug <slug> --source files`. Fix what fails. Three failed rounds on the same check: stop and
  tell Charles in plain words what failed, what was tried and what you think is wrong.
- Then look at `sheet.png`, `corners.png` and `phone.png` yourself. An end in view, a dull stop or a covered subject is a fail,
  whatever the robot says.
- Show the page as a private artifact (its title ends "new look" while Explore still runs an older version), what was
  checked in plain words, and any old stops that were dropped.

## 5. Feedback rounds
Each round: one plain line of what changed, then the updated artifact. When feedback slows, one line:
"Ready to publish." or "One thing to fix first: …" (and fix it). Then exactly:
**"If it looks right, tell me Publish and I'll put it in Explore."**

## 6. Publish (only when Charles says so)
Follow `tools/publish.md` step by step. In short: commit the page's source and built files with `[wip]`,
`check-explainer.yml` on the files (all true), the `ed_explainers` row, the poster commit with `[deploy]`,
Vercel READY, `check-explainer.yml` against the live site (all true). Only after a pass, report one line:
`In Explore: <title> · <address>/?e=<slug>` and show `poster.png`. A re-publish bumps `version`.
Several at once: the workflow holds one running and one waiting; a third start cancels the waiting one.

## 7. Hide and Show
"Hide: <explainer>": Supabase `execute_sql`, project `lpeswznkxzeeyiqaewma`, `ed_*` tables only:
`update public.ed_explainers set status = 'hidden' where slug = '<slug>';` Files stay.
"Show: <explainer>" sets it back to `'live'`. Unclear which explainer: ask once. Report one line.

## 8. Lessons
After a Publish: one Project State note on total-harness (`add_note`, tags `explainer-maker`, `kids-ed`):
topic, rounds, what the check caught, what the boys said, any kit rule that should change. When Charles gives a broad note
that would hold for every explainer, write it into `kit/journey/PLAYBOOK.md` the same day, in his words.

## Progress tracking
Follows `references/thread-checkin.md`.
- kind: chat
- build: the explainer's title + "explainer", e.g. "Plant cell explainer" (thread_key `explainer-maker:<slug>`)
- Opens when: the first turn, once the page is on screen
- Checks in: end of every turn
- Closes when: the page is published and its live check passed (`close_thread`, closed_how "published");
  a standalone Hide or Show when its report is sent (closed_how "hidden" / "shown")

## Changelog
- 0.2.0 (draft, 2026-12-22) — The journey kit becomes the standard for cells and tissue (Charles, 2026-12-21). New jobs:
  upgrade an older page, refine a journey page. A working copy of the repo is now required, the finished examples are
  looked at before planning, and broad notes go into the playbook.
- 0.1.1 (draft, 2026-11-11) — Build 81.1, from Build 81's cold test: step 1 settles whether a kit fits from
  `kit/README.md` before reading the rest; the template is starting code, not a topic, so a topic already
  published (or the template's own subject) offers an edit instead of a copy.
- 0.1.0 (draft) — first version, Build 81.
