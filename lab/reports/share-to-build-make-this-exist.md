---
title: "Share to Build - Make-this-exist Pipeline"
type: rd-report
brief: make-this-exist-pipeline
reviewed: 2026-12-08
test_date: 2026-12-08
test_completed: 2026-12-08
status: draft
tools: [make-this-exist-pipeline]
report_url: ""
clips:
  - env: "Trace through agent-library's night run (skills/night-run 0.11.2, skills/tech-discovery 0.8.0)"
    anchor: trace
    file: trace.txt
clips_home: "/mnt/project-files/lab-outputs/share-to-build-make-this-exist/ (trace.txt; not in this repo)"
draft: true
---
# Share to Build

## Make-this-exist pipeline · a five-step technique (no version)

**Test problem:** Walk one shared post that asks for a small build through the stack's own night run, step by step, and see which of the technique's five steps already run and which are still missing.

**Test date:** 2026-12-08

**Test completion date:** 2026-12-08

**Rev history:**

0. 2026-12-08 · First report, unattended catch-up

**Report status:** Draft

Evidence key: Tested (we ran it and measured it), Published (from the maker's own documentation), Assumed (our judgment, not yet checked).

## 01 Tech description

The make-this-exist pipeline is a technique, not a product. It comes from a short X post that lists five steps: copy a post you like to one lead agent (a "Chief of Staff"), the lead agent hands the work to a swarm of agents (several agents working at once) that build it, you get updates and give feedback on your phone, the thing exists, then you review and loop (Published, the post, via the brief). The post names Grok Bot's @bot tag on X as one route; that route picks its own AI model, so Claude cannot be the model behind it (Published, via the brief). The technique is new and shows nothing working in the post itself; that is said once, here.

### How it runs

- **Where:** as a pattern laid over the stack's own parts: the phone share sheet, the relay of shared posts, the night's first look and the night build loop (Tested, by tracing the skills that run them).
- **Subscription cost:** none beyond today's subscriptions (Assumed).
- **Cost to run:** \$0 for the trace; a build started this way costs what any night build costs (Assumed).
- **How Claude controls it:** through the night run (`skills/night-run`), which already picks shared posts for a first look and builds queued Build Briefs (Tested).
- **Needs:** two missing pieces: a first look that can queue a small Build Brief, and block 4, a stop inbox that asks one question by phone mid-build (Tested).

## 02 Findings

The trace confirms the brief's map. Three of the five steps run today: a shared post with a note reaches the night's first look, which reads the note as its direction; the night build loop builds queued briefs with experts seated before and after and a revision loop; and the morning re-check and lens-notes close the loop. The two missing steps are still missing. The first look writes a brief and a verdict but cannot put a Build Brief on the night line: tech-discovery says the lab never builds, and a steer that asks for something the lab never does is set aside. And nothing asks a question by phone while a build runs: the night run's only way to stop is to post the question, mark the plan blocked and stop, and its one email goes out at the end. One new fact from the trace: the first look runs after the build loop each night, so even once a first look could queue a brief, its build would land the next night at the earliest. Verdict stays **Shelf**.

**3 of 5** steps of the technique already run in the stack (Tested)

**0** places in the first-look skill that write a plan or set one on the night line (Tested)

**≥ 1 night** between a post's first look and its build, because the first look runs after the build loop (Tested)

### Inputs the workflow must supply

- A shared post whose note asks for a small build.
- A size limit for a build started this way (one small brief).
- Who answers the phone question, and what the build does when nobody answers.

### Harness the Total Harness project needs to build

- A build lane in the first look: when the note asks for a build and the verdict allows it, write one small Build Brief and queue it under the rules the Stack Advisor's briefs follow (Assumed).
- Block 4: one question sent to the phone mid-build, with the answer taken back into the build (Assumed).
- Proof back: a build that came from a post reports with a screenshot or live link (Assumed).

## 03 Experiment parameters

We traced one imagined shared post, whose note asks for a small build, through agent-library's own night-run and tech-discovery skills, and compared each of the technique's five steps with what those skills do today.

**Test input:** `skills/night-run/SKILL.md` 0.11.2 and `skills/tech-discovery/SKILL.md` 0.8.0, as they stand in agent-library today (Tested).

**The test:** For each of the five steps, find the line in the skills that does it, or show that none does (text search plus reading the steps around each hit).

**Capabilities tested:** post intake and the note as direction; whether a first look can queue a build; mid-build phone questions; the build and its checks; the review loop; the order of steps inside one night.

**Capabilities not tested:** a real night run on a real post, because it would write to the private relay and the night line, which this catch-up does not do; Grok Bot's @bot route, because it needs a paid X or Cursor plan and picks its own model; how many days the new lane would save, because the lane does not exist yet.

**Output:** a step-by-step trace with the matching skill lines (`trace.txt`).

**Settings:** text search over the two skills, then reading each matched step.

**Machines and versions:** Claude's cloud workspace; agent-library working tree on 2026-12-08.

**What we measured:** steps present or missing; the order of the first look against the build loop.

**Side checks:** a search of agent-library outside `lab/` for anything that sends a stop to a phone: only an old design note (which says the stop list "does not send them") and an unrelated expert brief match (Tested).

**Saved test files:** `/mnt/project-files/lab-outputs/share-to-build-make-this-exist/trace.txt` (private, not in this repo).

## 04 Results by test environment

### Trace through agent-library's night run

night-run 0.11.2 · tech-discovery 0.8.0 · **Verdict: Shelf**

Output: `trace.txt`

- **Time:** about 5 minutes of reading and search (Tested).
- **Cost:** \$0 (Tested).
- **Step 1, post to one lead agent:** runs. Step 6d picks waiting shared posts oldest first, and the note on a post directs the review like a first chat message (Tested).
- **Step 2, lead agent starts a build:** missing. The first-look skill has no step that writes or queues a plan, and it says the lab never builds; the night line is filled by other parts (Tested).
- **Step 3, phone updates and feedback:** missing. A hard stop posts the question, marks the plan blocked and stops; the one email goes at the end of the night (Tested).
- **Step 4, it exists, checked:** runs, more fully than the post's own list: experts sit before and after each build, with up to two revision rounds (Tested).
- **Step 5, review and loop:** runs: the nightly card re-check, lens-notes to experts, the weekly inspector (Tested for the first two; Published, via the brief, for the inspector).
- **Quality:** the brief's step map holds line for line; nothing in it was out of date (Tested).
- **Verdict note:** Shelf until a first look can queue one small Build Brief and block 4 can ask one question by phone mid-build; then a real test run on one post.

## 05 Use cases

### Now

- A yardstick for the share-to-build loop: three of five steps run (Tested).

### Later

- Share a post from the phone with a note asking for a small build, answer one question on the phone while it runs, and open the working result the next night (Assumed).
- A shelf row whose come-back-when is met queues its own small build without a chat (Assumed).

### Cannot

- Run the Grok Bot route with Claude: it picks its own model (Published, via the brief).
- Build the same night as the first look, while the first look runs after the build loop (Tested).

## 06 Requirements check

It serves no listed speed run (arch renders, family arcade, game dev) directly: not this tool's job. It is a shape for how any speed run's work could start from a shared post (Assumed).

## 07 Risks and cover

- **Builds nobody weighed.** Cover: the lane starts only from a first look, queues only small briefs and keeps every Build Brief's money and approval gates (Assumed).
- **A queue filled by every shared post.** Cover: only a post whose note asks for a build, at most one a night (Assumed).
- **A phone question nobody answers stalls a build.** Cover: park the question and move to the next brief (Assumed).

## 08 If adopted

- **What gets built:** the first-look build lane, block 4's phone question, and proof posted back (Assumed).
- **Dollars:** none expected beyond today's subscriptions; any phone-alert service gets its own brief and price (Assumed).
- **Charles's hours:** about 30 minutes to approve the two Build Briefs (Assumed, from the brief).
- **Proof of done:** one post shared with a note asking for a small build reaches a working result by the next night, with one phone question answered mid-build and the proof posted back (Assumed).

## 09 Sources

- Discovery Brief: Turning a Shared Post into a Build - the make-this-exist pipeline (`make-this-exist-pipeline`), 2026-12-02.
- agent-library `skills/night-run/SKILL.md` 0.11.2 and `skills/tech-discovery/SKILL.md` 0.8.0, read 2026-12-08.
- Trace output `trace.txt`, 2026-12-08 (private).
