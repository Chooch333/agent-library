---
title: "Learning Pathways by Prerequisite - Marble Skill Taxonomy"
type: discovery-brief
mode: unattended
discovered: 2026-12-07
tools: [marble-skill-taxonomy, marble-builder]
brief_url: ""
draft: false
---
# Learning Pathways by Prerequisite - Marble Skill Taxonomy

Discovery Brief · 2026-12-07 · written unattended by the first look (no chat, no questions)

From a shared X post by Lionel Mora (Marble): in July his team open-sourced a graph of everything a child learns in primary school, and they are now turning each concept into interactive experiments kids can play, starting with heat and water for age 7. The post links to Marble, an iPad, iPhone and Mac app for ages 6 to 12. The post carries a video; only its caption was read, so nothing here describes it. This brief covers the open pieces: the curriculum graph (the "Marble Skill Taxonomy") and the agent skill that turns a concept into a playable experiment (Marble Builder). It was judged for one use: planning children's learning pathways (what to learn, in what order, and how to tell a skill is mastered) for the family's kids' learning site and its pathway planning. Tags: Published = checked at the source today. Assumed = our judgment. Inferred = Claude's own answer to a question it would normally ask Charles. Nothing here is tested.

**Verdict · Shelf.** Come back when: **test run**. A small pathway built from one branch of the graph, with its prerequisite links checked by hand, settles whether the graph is good enough to plan from. Marble Builder is also Shelf: maybe, when a dean pathway names a step no kids-ed kit fits; then a test run beside explainer-maker.

## What it is

**Marble Skill Taxonomy** (github.com/withmarbleapp/os-taxonomy). This is open data: plain JSON files with no runtime. (Published) It is a "prerequisite graph", meaning each small teachable idea (a "micro-topic") is linked to the ideas that must come before it. Each link is marked hard or soft, and each comes with a one-line reason. (Published) Each topic has:
- a plain description
- mastery **evidence** criteria, which are observable things the child can do once the topic has stuck
- an **assessment prompt**, a natural-language check question
- a type (conceptual, procedural and so on)
- an age range
- links to the official curriculum standards it came from (US Common Core and NGSS, UK National Curriculum, Australian, Ontario, Indian and others) (Published)

A separate file holds **teaching research** per topic: teaching approach, activities, common misconceptions and diagnostic tasks, with sources. (Published) There are also short parent-friendly summaries per subject area and age band. (Published)

Size: the maker's map page says 1,590 concepts and 3,221 links, which is the July release the post quotes. (Published) The repo's own manifest (generated 2026-11-02) counts:
- 1,810 topics and 3,796 prerequisite links
- 12 subjects, with maths and science making up about 60%
- 8,721 curriculum standards from 21 curricula (Published)

The README header gives other figures again (1,861 / 4,003). So the data moves, and any use would pin one version. (Published for the figures; Assumed for the pinning)

**Marble Builder** is an agent skill in the same repo, installable into Claude Code with one command. (Published) Given a child's age and a goal the adult confirms, it:
- reads the topic, its prerequisites and its teaching research
- proposes a concept for the adult to approve
- builds one standalone HTML experience that works offline, using Three.js for spatial ideas
- renders and checks that experience in a browser (Published)

The experience includes a supported practice part and a separate independent check. That check is a fresh "transfer" task (the same idea in a new situation), and the browser scores it. The skill states that finishing, hints or guessing do not count as mastery. (Published) By default nothing about the child is tracked or sent. An AI call while the child plays is opt-in, needs the author's explicit approval, and is only for open-ended reasoning. (Published)

**Also in the repo:** an audio-lesson "player", an Electron desktop app with an adaptive voice tutor, described by the maker as a developer preview. (Published)

**The Marble app** itself is a closed consumer app that picks each child's next quest from how they played and sends parents a short session note. (Published) It is not a piece the stack can join and gets no row. (Assumed)

## Verdict by tool

| Tool | Verdict | Come back when |
|---|---|---|
| Marble Skill Taxonomy (open curriculum graph) | Shelf | test run: one pathway built from one branch, its links checked by hand |
| Marble Builder (agent skill) | Shelf | a dean pathway names a step no kids-ed kit fits; then a test run beside `explainer-maker` |

## Where it fits

- **Stack parts:**
  - `kids-ed` (Explore, the explainers site): the graph's topic ids could tag each explainer, so a pathway knows when to open it. (Assumed)
  - `dean` (the operator in charge of the kids' learning): its Plan a pathway step reads "the subject's skill map" and, until one is stored, has an expert name the skills; a pinned, hand-checked branch of the graph fills that slot with an order and end-of-pathway mastery checks. (Published for the step, dean's moves; Assumed for the fit)
  - `family-players` are who would use what comes out. (Published for the parts, stack briefing; Assumed for the fit)
  - If any of it were stored, it would sit beside the explainers' existing tables, reached through `supabase-mcp`. (Assumed)
  - Marble Builder would run in `chats`, beside the existing explainer-making skill. (Assumed)
- **Harness:**
  - b17 Rubric per domain: each topic's evidence criteria are a ready mastery rubric per concept. (Assumed)
  - b16 One skill per tool pack: Marble Builder is a worked example of a skill packaged for one tool. (Assumed)
  - s07 Check on screen: the Builder's render, inspect and revise loop. (Published for the loop; Assumed for the fit)
- **It would replace:** nothing that runs. Pathways today have no shared prerequisite map; each would be ordered by hand. (Assumed)

## What we could use it for

**Now** (Inferred unless marked):
- **Order a pathway by what must come first.** Pick a goal topic, walk its hard prerequisites backwards, and plan only the ones the child has not shown yet. This matches two rules for the kids' learning work: move on on mastery, not on time, and adapt to what each child already knows. (Published for the graph; Inferred for the use)
- **End each pathway on a mastery check, not a finished lesson.** Use the goal topic's evidence criteria and assessment prompt as the last stop. (Published for the fields; Inferred)
- **Follow what the class covers and find the gaps.** A class unit's standard codes (Common Core, NGSS, UK) map to topic ids, so home practice can serve this week's unit instead of competing with homework. Missing prerequisites show up as gaps. (Published for the standard links; Inferred)
- **Give each explainer a learning goal per stop.** Tag a `kids-ed` explainer with the topic ids it teaches, and use that topic's listed misconceptions to decide what each stop should make the child notice. (Inferred)
- **Floors for productive struggle.** The teaching research lists likely errors and the next teaching move for each, which gives hints a ready source. (Published; Inferred for the use)

**Later:** (Tech Scout, Inferred)
- **Skill Taxonomy as dean's skill map:** dean's Plan a pathway step reads "the subject's skill map" and today falls back to an expert naming the skills. A pinned, hand-checked branch of the graph fills that slot, so each step has a stable topic id, a prerequisite order, and an evidence check that serves as its b17 rubric. It needs one branch's links checked first.
- **Marble Builder for the steps the explainer kit cannot reach:** for a pathway step whose topic no kids-ed kit fits, a Builder page made in a chat (offline HTML, checked in a browser, ending on a transfer task it scores) gives that step a mastery check to play. It joins chats, kids-ed and b17, and needs a side-by-side test against explainer-maker first.
- **Skill Taxonomy topic ids across kids-ed and family-arcade:** tagging both explainers and games with topic ids lets one pathway list every page and game that teaches a step. It waits on the topic-id field and on a private per-player record kept off the public site.

**Cannot:**
- Judge whether a link or a teaching claim is right. The maker says some links are probably wrong, and the research was written by agents and not re-verified. (Published)
- Set values limits. Subjects such as personal and social development, life skills and history carry a point of view. Which branches are used, and how, is the parents' call, made before anything reaches a child. (Published for the subjects; Assumed)
- Track a child's own progress. The dataset holds none and publishes none. (Published)

**Use-case answers, Inferred** (unattended mode asks no one):
1. Which job: giving learning pathways a ready order (prerequisites) and a ready mastery check (evidence criteria), not supplying lessons.
2. Who uses it: the planning side (`dean` and the explainer chats) reading the JSON. A child never sees the graph itself.
3. Worth a test run: yes, a small one on one branch before anything is built on it.

## What we checked

Sources read:
- the saved post text and the maker's linked page
- withmarble.com (home, the curriculum map page, the Marble Builder page)
- the os-taxonomy repo through GitHub: details, top-level files, README, manifest, the Marble Builder skill
- the repo's issue list and issues #16 and #18
- a comparable dependency-map API page (Learning Commons)
- two built-in web searches

The post's video was not seen, only its caption.

Ground facts:
- Maker: Generative Spark, Inc. (Marble). (Published)
- Repo: created 2026-07-08, last push 2026-11-30, about 7,800 stars and 1,270 forks, version v1. (Published)
- Price: free. (Published)
- Company use: allowed, with attribution. (Published, licence below)
- Can Claude use it with no screen: the data is plain JSON, so yes. Marble Builder runs in Claude Code; its maker page asks for the Claude app with a Pro or Max plan. Its browser check needs a browser, which a cloud session can use headless (with no screen). The Electron player needs a desktop. (Published; Assumed for headless)

The learning captain's lens (`experts/learning-design`) was applied to this review by the first look itself; no expert seat was run. Tech Scout was seated by the night session for "could unlock" and the Later line.

Not the same tool as World Labs Marble on the shelf (`world-labs-marble`, a 3D world generator).

## What else does this job

- **By hand, today:** Claude orders a pathway from its own knowledge for each request. There is no shared map, no stable topic ids, and no stated evidence per step. (Assumed)
- **Learning Commons Knowledge Graph:** a REST API with an API key, covering US state standards, "learning components" and a dependency map between units of two curricula (Illustrative Mathematics, open; OpenSciEd, restricted). (Published) It is coarser: units, not single concepts. It covers maths and science curricula only, and it needs a key. (Published; Assumed for the comparison)
- **Marble Builder's job is already done in part by `explainer-maker`** (the skill behind Explore). That skill makes 3D explainers but does not plan a mastery check per experience. (Published for Builder; Assumed for the overlap)

## What others are building with it

- **baditaflorin, GitHub issue #16 and PR #15 on the repo, 2026-07-11:**
  - What: joined the graph to a browser-based progress tracker for his own child.
  - How it works: per-child states (not started, learning, known, assessed against the evidence criteria), the assessment prompts in each concept's panel, and "next concepts" suggested from completed prerequisites.
  - Data: everything stays in the browser's local storage.
  - Shown working? He linked a live demo; it was not opened today, and the PR is still open. (Published)
- **noah-brod, GitHub issue #18, 2026-07-12:** using the graph, he reports many links that make no sense, for example "growth through adversity" depending on "fluent adding and subtracting within 20". A contributor offered to fix them; no fix is linked. (Published)
- Search found a course-resource page on the taxonomy that was not read. Nothing else showed the graph joined to another tool. (Published that it exists)

## Requirements check

It serves no listed speed run (arch renders, family arcade, game dev): not this tool's job. Marble Builder's Three.js output is near the arcade's tech but teaches; it is not a game. Kids' learning has no speed run yet, so this is Shelf with a when, not Never. (Assumed)

## Risks and cover

- **Wrong prerequisite links.** The maker's own warning, plus issue #18. Cover: use only hard links in the branch at hand, read each one before a pathway relies on it, and send fixes upstream if wanted. (Published for the warning; Assumed for the cover)
- **Unverified teaching research.** It was agent-written, its sources were not re-fetched, and its activities are "research-informed proposals, not empirically validated". Cover: treat every activity as a draft for the learning and subject experts to check, never as settled fact. (Published)
- **Values-laden content reaching a child unreviewed.** This applies to personal and social development, history and life-skills topics. Cover: those branches stay out unless the parents' limits allow them. Nothing from them reaches a child unflagged. (Assumed)
- **Share-alike licence.**
  - The database is under ODbL 1.0: use inside an app stays ours, but a changed copy of the database that is published must stay open, with attribution.
  - The topic text is under CC BY-SA 4.0: showing it on the public explainers site needs attribution, and edited text would be share-alike.
  - Curriculum standards text keeps each source's own licence.
  Cover: keep the graph as a planning input, credit it where its text is shown, and do not publish changes to the graph. (Published for the licences; Assumed for the cover)
- **Moving data.** The counts changed between the site, the README and the manifest. Cover: pin one manifest checksum. (Published)
- **Child data on a public site.** Explore has no sign-in. Cover: any per-child mastery record stays off the public site and holds no names. The assessment prompts carry a name placeholder, to be stripped. (Published for the placeholder and for Explore having no sign-in; Assumed for the cover)
- **Marble Builder installs third-party skill code.** It also has an opt-in AI-while-playing mode. Cover: install only in a lab chat for the test, and keep the offline default. (Published for the modes; Assumed)

## If adopted

**What gets built:**
- one pinned copy of `topics.json` and `dependencies.json` as a planning reference for `dean` pathways
- a topic-id field on each `kids-ed` explainer
- a short pathway step: goal topic, its unmet hard prerequisites in order, last stop the goal's evidence check
- no new tables until a per-child record is wanted, and then a private one

**Dollars:** none (free data; Supabase already paid). (Published for free; Assumed)

**His hours:**
- about an hour to set which subject branches are in bounds
- a few minutes per pathway to react (Assumed)

**Proof of done:** for one class unit, a pathway lists its topics in prerequisite order, each with a checked link, and ends on the goal topic's evidence check.

## Test run, if we do one

- **The one test problem:** build one pathway for a single primary science unit from the graph, and check every prerequisite link in that branch by reading it.
- **Input:** the unit's standard codes, and the pinned graph files.
- **Variants worth comparing:**
  - graph links alone
  - graph plus teaching research
  - the same topic made as a Marble Builder experience
  - the same topic made by `explainer-maker`
- **Questions only a test can settle:**
  - What share of links in one branch is wrong?
  - Does the teaching research hold up when its sources are opened?
  - Does a Builder experience meet the explainer kit's quality bar, and does its independent check really show mastery?
  - Does the Builder's browser check run in a cloud session with no screen?
- **Run place:** the chat workspace (JSON and standalone HTML). Lab-run is not needed.

## Sources

- The shared X post (caption and linked page), read 2026-12-07
- withmarble.com, withmarble.com/curriculum, withmarble.com/marble-builder, read 2026-12-07
- github.com/withmarbleapp/os-taxonomy: repo details, README, data/manifest.json, .agents/skills/marble-builder/SKILL.md, read 2026-12-07
- github.com/withmarbleapp/os-taxonomy/issues, issues #16 and #18, read 2026-12-07
- docs.learningcommons.org, "Dependency map for a curriculum", read 2026-12-07
