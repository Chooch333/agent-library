---
title: "Short AI Video Clips from a Written Shot Plan - MAGI-2"
type: rd-report
brief: magi-2
reviewed: 2026-12-08
test_date: 2026-12-08
test_completed: 2026-12-08
status: draft
tools: [magi-2]
report_url: ""
clips: []
clips_home: "No test outputs"
draft: true
---
# Short AI Video Clips from a Written Shot Plan

## MAGI-2 · via Higgsfield (web app and API), with its Claude prompt skill

**Test problem:** Re-check what a 20 to 30 second MAGI-2 mood clip costs today on Higgsfield, and whether Claude can reach it, so the price question to Charles carries today's figure.

**Test date:** 2026-12-08

**Test completion date:** 2026-12-08

**Rev history:**

0. 2026-12-08 · First report, unattended catch-up

**Report status:** Draft

Evidence key: Tested (we ran it and measured it), Published (from the maker's own documentation), Assumed (our judgment, not yet checked).

## 01 Tech description

MAGI-2 is Sand.ai's text-and-picture-to-video model. On Higgsfield, a paid video service, it makes clips of 4 to 30 seconds at 1080p only, in six shapes from wide (21:9) to tall (9:16) (Published, Higgsfield MAGI-2 page dated 2026-11-25). A separate Claude skill, one Markdown file published by a user, teaches Claude to turn a plain request into a MAGI-2 shot plan (subject, camera, timing, references); its author says nothing was generated to test it (Published, via the brief). An open "preview" version is on Hugging Face under the Apache 2.0 licence: 114 billion parameters (the model's internal numbers), 6 billion used per step, 10-second clips only, about 307 GB of files and 8 data-centre graphics cards to run (Published, model card, read 2026-12-08). The model and skill are new; that is said once, here.

### How it runs

- **Where:** in Higgsfield's or Sand.ai's cloud; nothing here can run the open version (Published).
- **Subscription cost:** Higgsfield Starter \$19 a month for 270 credits, Plus \$59 for 1,200, Ultra \$129 for 3,000 (Published, Higgsfield page dated 2026-11-25). An older Higgsfield page, "verified October 2026", still shows Starter \$15 for 200 and Plus \$49 for 1,000 (Published); the newer figures are used here.
- **Cost to run:** 2.5 credits a second in the web app (a 30-second clip is 75 credits); through the Higgsfield or Sand.ai API, \$0.08 a second, so \$2.40 for 30 seconds (Published, 2026-11-25).
- **How Claude controls it:** Higgsfield's connector submits jobs against plan credits (Published, via the brief). Higgsfield's MAGI-2 pages do not say whether MAGI-2 is offered through that connector (Published that they don't say).
- **Needs:** a Higgsfield plan or API balance, a capped card, and reference images that may leave the company (Assumed).

## 02 Findings

The price moved up since the brief. Higgsfield's newest pricing (checked by Higgsfield on 2026-11-25) puts the smallest plan at \$19 a month for 270 credits, against the \$15 for 200 the brief used, and one 30-second MAGI-2 clip at 75 credits, or \$2.40 through the API. At 2.5 credits a second, 270 credits would cover about three 30-second clips a month, if Starter includes MAGI-2, which the page does not say (Assumed). Higgsfield also runs one MAGI-2 job at a time on credit plans (Published). No hands-on test fits: every clip costs money and needs an account. Verdict stays **Shelf**, gated on Charles's yes to the cost and a motion piece or Explore clip that wants generated footage. The shelf row's price line still reads \$15 a month; the figure to put to Charles is now \$19 a month (or about \$2.40 a clip through the API).

**\$19** a month, Higgsfield Starter, 270 credits (Published, 2026-11-25)

**\$2.40** per 30-second clip through the API, \$0.08 a second (Published, 2026-11-25)

**75** credits per 30-second clip in the web app (Published, 2026-11-25)

### Inputs the workflow must supply

- A short written request for the clip, turned into a shot plan by the skill.
- Two or three reference images cleared to leave the company.
- A monthly cap on the card.

### Harness the Total Harness project needs to build

- The prompt skill in Claude's skill pack, checked against MAGI-2's own documentation (Assumed).
- The Higgsfield connector in one chat with a spending cap (block 5) (Assumed).

## 03 Experiment parameters

A desk review: Higgsfield's own MAGI-2 and pricing pages and Sand.ai's model card were re-read today and compared with the brief.

**Test input:** Higgsfield's MAGI-2 page and "best ways to access MAGI-2" page (both dated 2026-11-25), Higgsfield's pricing explainer, and the MAGI-2 Preview model card, read 2026-12-08.

**The test:** re-check plan prices, per-clip cost, clip lengths, how Claude reaches it, and the open version's licence and hardware.

**Capabilities tested:** none hands-on.

**Capabilities not tested:** a real clip, credits per usable clip, tries per usable clip and whether the skill's shot plan beats a plain prompt, because each costs money and needs a Higgsfield account; running the open version, because it needs about 307 GB of files and eight data-centre cards, and multi-GB downloads are out of scope.

**Output:** none.

**Settings:** not applicable.

**Machines and versions:** Claude's cloud workspace, web reading only.

**What we measured:** today's published prices and limits.

**Side checks:** Higgsfield's two pricing pages disagree (October against 2026-11-25); the newer one is used (Published for both).

**Saved test files:** none.

## 04 Results by test environment

### Desk review (no hands-on test)

MAGI-2 on Higgsfield · read 2026-12-08 · **Verdict: Shelf**

- **Time:** not measured; no run.
- **Cost:** \$19 a month for the smallest plan, or \$2.40 per 30-second clip through the API (Published).
- **Quality:** not tested here; high by its maker's ranking (Published, via the brief).
- **Verdict:** Shelf.
- **Verdict note:** No free test fits: every clip costs money. Shelf until Charles says yes to about \$19 a month (or about \$2.40 a clip) and a motion piece or Explore clip wants generated footage; then the brief's test run.

## 05 Use cases

### Now

- Nothing without the cost approved (Assumed).

### Later

- A 20 to 30 second trailer or intro clip for an arcade game from a character picture, the skill writing the shot plan first (Assumed).
- Mood shots cut beside exact Blender flythroughs in one motion piece (Assumed).

### Cannot

- Show a real design faithfully: generated video drifts from the drawings (Assumed).
- Run on any machine here (Published for the hardware).
- Anything for free (Published).

## 06 Requirements check

- **arch-renders:** conventions, no (generated buildings drift); storyboard, the skill's shot plan helps; motion menu, yes as one mood option; graphics quality, high by ranking, untested here; the finish line's 20 to 30 second piece fits in one 30-second clip (Published for length; Assumed for the rest).
- **family-arcade / game-dev:** a trailer clip, in concept, at a per-clip cost (Assumed).

## 07 Risks and cover

- **Money.** Cover: a capped plan on the capped card, only after Charles's yes (Assumed).
- **Drift from the real thing.** Cover: mood clips only (Assumed).
- **Inputs leave for an outside service.** Cover: send only material meant to go outside (Assumed).
- **The skill is untested and partly missing.** Cover: check its advice against MAGI-2's own documentation in the test (Published for the gaps, via the brief).

## 08 If adopted

- **What gets built:** the prompt skill plus the Higgsfield connector in one chat, with a monthly cap (Assumed).
- **Dollars:** about \$19 a month for the smallest plan (Published).
- **Charles's hours:** approving the spend and judging the clips (Assumed).
- **Proof of done:** one 20 to 30 second mood clip from a written shot plan, picked over a Blender or browser version for its job (Assumed).

## 09 Sources

- Discovery Brief: Short AI Video Clips from a Written Shot Plan - MAGI-2 with its Claude Prompt Skill (`magi-2`), 2026-12-01.
- [Higgsfield: MAGI-2](https://higgsfield.ai/blog/higgsfield-magi-2), dated 2026-11-25, read 2026-12-08.
- [Higgsfield: best ways to access MAGI-2](https://higgsfield.ai/blog/best-ways-to-access-magi-2), dated 2026-11-25, read 2026-12-08.
- [Higgsfield pricing explained](https://higgsfield.ai/blog/higgsfield-pricing-explained), "verified October 2026", read 2026-12-08.
- [MAGI-2 Preview model card](https://huggingface.co/sand-ai/MAGI-2-preview), read 2026-12-08.
