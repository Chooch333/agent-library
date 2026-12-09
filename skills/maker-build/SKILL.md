---
name: maker-build
version: 0.1.0
status: draft
triggers: ["New build:" at the start of a message, in any chat, mid-chat included]
dependencies: [expert-desk, speed-run, tech-discovery, tech-review]
owner: Charles
updated: 2026-12-09
source: Written from the first maker lab run, the Automated Herb Garden (Claude Doc "Speed run: Automated Herb Garden", kids-ed decisions of 2026-12-09 on the maker lab, the herb garden and its valve alternate). Charles, 2026-12-09: "Create a skill to run this maker design workflow in the future."
requires: [references/project-state.md, references/thread-checkin.md]
wiring:
  runs: with-you
  starts: "New build: <name>, usually in an Ed App chat"
  runs_in: claude-chat
  reads: [project-state, cbrain, repos, claude-docs, web]
  writes: [claude-docs, decisions, rd-handoffs]
  stack: [kids-ed]
  origin: yours
  label: Maker Build
---

# Maker Build — design one physical build, from idea to an order-ready parts list

## What
Takes one build from Charles's maker list (cbrain `projects/gemini-builds.md`) or a new idea and designs it: what version one is, how it works, the wiring, the containers, and a shopping list of real parts he can order today. It ends when the list is final and the tools the guide needs are proven or handed to the R&D lab. It does not write the guide; the guide is the next step and the product (see Hand-off).

The builds are for Charles and his sons, built together. All have electronics.

## When
- A message starts `New build:`.
- Not for a change to a finished build's guide, and not for the explainer site.

## First turn
The first reply, before anything is written:
- reads the build's entry in cbrain if it is on his list, and treats every link in it as unverified;
- opens the Working Doc (a Claude Doc, "Maker build: <name>") with a pending block per stage, and gives him the link;
- drafts the use-case card and the version-one table;
- asks only what no tool can tell: who it is for, where it will sit, what he already owns.

## Stages

| # | Stage | Produces | Exit check | Charles |
|---|---|---|---|---|
| 1 | Use-case card | The build in one sentence; the guide (an app installed on the PC with a Claude line); the parts rule; connectivity and any explainer as optional add-ons | He confirms | Confirm or correct |
| 2 | Version one | A table: in version one / optional add-on or later, one row per part of the build (plants or payload, brain, sensing, action, power, joining wires, containers, connectivity) | Every row has both columns | Edits scope |
| 3 | Design choices | For each real design fork: how each option works in two plain sentences, what fails, the cost difference worked from priced parts, growth to more units | He picks; the loser is kept in the doc as the alternate | Picks |
| 4 | Wiring and parts together | The pin plan and the parts, settled as one thing; the Electronics expert reviews it (Expert Desk, mode B) | The review is back and applied | — |
| 5 | Containers and layout | Buy or print per item, a pick, why, what is still unknown; footprint in inches; growth; the Fabrication expert reviews it | Footprint checked against the space he has | Confirms the space |
| 6 | Shopping list | One table: for / product (linked) / store / each / qty / line / how the page was read. Totals per store. Bench tools he lacks. Doubts, each closed or named | Every line opened and read; arithmetic re-added | Orders |
| 7 | Tools to prove | Each tool the guide will need: new tech gets an R&D setup with its opening line; ordinary tech Claude tests itself | Each tool has an owner and a fallback | Runs the R&D chats when it suits |
| 8 | Hand-off | The final doc, the decision logged, the card updated | Below | — |

## Rules (each from Charles on the first run)

**Parts**
- No doubt on parts. A line goes on the list only after its product page was opened and read: price, stock, the rating that matters. A page that would not load live is marked "stored copy" with its date, and he is told which lines to glance at in the cart.
- When a part is doubtful or hard to buy, search the whole class of part before reporting. Name the type in plain words, find several sellers, then report. Never report on only the one part first named.
- Do not stack assumptions. A figure worked out from another figure is marked as calculated, not as read.
- Buy early: the list goes to him as soon as it is final, so parts ship while the guide is written.
- The list is real parts and a total. No budget cap.

**Design**
- Buy what is easy to come by. Print only where a custom design adds value or a simple model does the job. A simple box drawn in code is fine to print. Nothing that holds water is printed.
- Show design forks with the cost difference and how each works. He decides; do not push the option Claude prefers after he has heard it once.
- Keep the design not chosen in the doc under "Alternate design", with its part research, so it is not redone.
- Think about growth (more pots, more units) at stage 3 and 5, and say what changes.
- A physical change can undo an earlier closed doubt (a taller tank reopened siphoning). Re-check closed doubts whenever a container or layout changes.

**Working with him**
- The guide is the product and is made first once parts are ordered. Buying, loading the board and testing are steps inside the guide.
- No proof build, no "works" metric: whether it works is his call.
- Do not list the stops back to him. Do not recite the shop rules; apply them (`Chooch333/kids-ed docs/maker/shop-rules.md`).
- Say plainly what a term means the first time ("on the bench" means physically on the workbench).
- Connectivity is an optional add-on, never a blocker and never ruled out.
- Never put a boy's name, age, grade or school in the doc, the log or the repo.
- Claude does not order anything. He orders.

## Experts
Seat through the Expert Desk, mode B, unasked: `electronics` on the wiring and parts (stage 4), `fabrication` on containers, layout and anything printed (stage 5), `maker` and `maker-learning` on the guide's shape when the hand-off is written. The maker review card is `skills/expert-desk/profiles/maker.md`.

## Hand-off
The build is designed when:
- the shopping list is final and he has it;
- the alternate design, if any, is written up;
- each tool has a verdict or an R&D setup;
- one decision on `kids-ed` records the design he chose, tagged `charles-directed` and `maker-lab`.

Next is the guide: an artifact installed on the PC as an app, with a Claude line in it. Installing it on the PC is the release step for a maker guide (it replaces "Publish" for maker guides only). The Guide Maker skill is not written yet; until it is, the chat that ran this skill writes the guide and notes what it learned for that skill.

## Progress tracking
Follows `references/thread-checkin.md`.
- kind: chat
- build: "<build name> maker build" (thread_key `maker-build:<slug>`)
- Opens when: the Working Doc exists
- Checks in: end of every turn; a card waiting on him is a closed choice
- Closes when: the list is final and handed over (closed_how "designed"), or he parks the build (closed_how "parked")

## Changelog
- 0.1.0 (2026-12-09) — First version, written from the Automated Herb Garden run at Charles's ask. Not yet reviewed by an expert or run cold on a second build.
