---
name: maker-build
version: 0.6.1
status: active
triggers: ["New build:" at the start of a message, in any chat, mid-chat included]
dependencies: [expert-desk, tech-discovery, tech-review]
owner: Charles
updated: 2026-12-22
source: The maker lab speed run (infrastructure: Claude Doc "Maker Lab: infrastructure plan", Project State plan b38ca5f6 on total-harness), walked on its first build, the Automated Herb Garden. Charles, 2026-12-09: "Create a skill to run this maker design workflow in the future." and "the speed run was the effort in making the infrastructure decision that allow Maker-Build's design workflows to happen. That workflow ends with a guide."
requires: [references/project-state.md, references/thread-checkin.md]
wiring:
  runs: with-you
  starts: "New build: <name>, usually in a Make Space Project chat"
  runs_in: claude-chat
  reads: [project-state, cbrain, repos, claude-docs, web, google-drive]
  writes: [claude-docs, artifacts, repos, decisions, rd-handoffs, google-drive]
  stack: [kids-ed]
  origin: yours
  label: Maker Build
---

# Maker Build — one physical build, from idea to a guide on the PC

## What
Takes one build from Charles's maker list (cbrain `projects/gemini-builds.md`) or a new idea and carries it to the end: what version one is, how it works, the wiring, the containers, a shopping list of real parts he can order, the board's program, the printed-part files, **the guide**, and last **the cover film**: a finished video of the build turning while it works, made by Claude in Blender from the build's own files and played on the guide's cover. The guide is the product. A build is not done until the guide is published and he can install it on the PC; the workflow ends when the cover film is on the guide.

The builds are for Charles and his sons, built together. Most have electronics. A build can also be software only (Charles, 2026-12-12: "I want just the software ... packaged in the make build container"; kids-ed decision "Family Cookbook: the recipe software is its own maker build"): it keeps the cover, a What you need page written as "Nothing to buy, nothing to print", one folder per build and a `build.json` with `kind: "software"`, `parts: []`, `prints: []`; stages 4-8, Upload to board, Bambu and the shop rules don't apply; a hardware build that serves it is marked `addon_of`. Example: `docs/maker/builds/family-cookbook/`.

**Two scopes, never mixed** (Charles, 2026-12-09). The *speed run* was the one-time work that set up the maker lab: the experts, this skill, the shop rules, the tools to prove, where things are saved. A *maker build* is one run of this skill on one project. A build's doc is titled "Maker build: <name>", never "Speed run". A build that finds a gap in the lab (a tool that fails, a missing rule) fixes it here or in the lab's records, not in the build's doc.

## When
- A message starts `New build:`.
- Not for the explainer site.

## First turn
The first reply, before anything is written:
- reads the build's entry in cbrain if it is on his list, and treats every link in it as unverified;
- opens the Working Doc (a Claude Doc, "Maker build: <name>") with a pending block per stage, and gives him the link;
- drafts the use-case card and the version-one table;
- asks only what no tool can tell: who it is for, where it will sit, what he already owns.

## Stages

| # | Stage | Produces | Exit check | Charles |
|---|---|---|---|---|
| 1 | Use-case card | The build in one sentence; the guide (an app installed on the PC); the parts rule; connectivity and any explainer as optional add-ons, unless telling him something is the build's whole job; and three answers before any part is chosen: what object stands in the room and does it fit the measured space, how it tells its owner it needs something, how it is refilled or serviced (MK-023) | He confirms | Confirm or correct |
| 2 | Version one | A table: in version one / optional add-on or later, one row per part of the build (plants or payload, brain, sensing, action, power, joining wires, containers, connectivity) | Every row has both columns | Edits scope |
| 3 | Comparable builds, then design choices | First the comparable builds (section below): what builds doing the same job chose, what broke for the people who built them, every option they offer. Then for each real design fork: how each option works in two plain sentences, what fails, the cost difference worked from priced parts, growth to more units | The Comparable builds table is filled and each lesson taken names where it lands; he picks; the loser is kept in the doc as the alternate | Picks |
| 4 | Wiring and parts together | The pin plan and the parts, settled as one thing; the Electronics expert reviews it (Expert Desk, mode B) | The review is back and applied | — |
| 5 | Containers and layout | Buy or print per item, a pick, why, what is still unknown; footprint in inches; growth; the Fabrication expert reviews it | Footprint checked against the space he has | Confirms the space |
| 6 | Shopping list | One table: for / product (linked) / store / each / qty / line / how the page was read, with a second store wherever one sells the same part. Totals per store. Doubts, each closed or named. Ordinary bench tools are assumed owned (below) | Every line opened and read; arithmetic re-added | Orders |
| 7 | Tools to prove | Each tool the guide will need: new tech gets an R&D setup with its opening line; ordinary tech Claude tests itself | Each tool has an owner and a fallback | Runs the R&D chats when it suits |
| 8 | Program and print files | The board's program, written to be read, run against a pretend version of the thing it controls and a slow, lumpy internet (pattern: kids-ed `docs/maker/builds/herb-garden/sim`; MK-022, MK-027), and built into a ready-to-load file for the guide's Upload to board button; for each printed part, an existing model from the print sites (Print sites first) or else the part drawn in code, with STL and 3MF files | Program compiled, its pretend-board run passed, and the ready-to-load file built, or marked plainly "not compiled"; each part valid (watertight) and inside the printer's bed | Prints |
| 9 | The guide | An artifact page that installs on the PC as an app: one step per screen, a check after each step, an "it's not working" branch, the program inside it, the step title and its Previous and Next buttons on one row at the top in one color | Published; every wiring line in it matches the reviewed pin plan; its "it's not working" branch carries the faults comparable builds' builders hit; anything untested is labelled in the guide | Installs it |
| 10 | Hand-off | The build record in the kids' repo; the decision logged; the card updated | Below | — |
| 11 | Cover film | In the same build chat, right after the guide and its 3D cover: Claude builds the finished build as a Blender scene from the build's own files, renders a short looping film, the shelf card and, where it helps, a turnable 3D cover in the same light, and puts them on the guide (section below) | The film plays on the live guide's cover, with the 3D model one switch away; the card on the shelf is the film's first frame | Nothing |

Stages 8 and 9 start the moment the list is final. Parts ship while they are made. Stage 11 is not a separate start and has no trigger word: it follows the guide in the same chat, with the build's context still there (Charles, 2026-12-19: "the cover clip won't be a stand alone step ... the workflow should work through the build"). A guide from before this step, with only a drawn cover, gets its 3D cover first (as the card scanner and herb garden did).

## A bought kit
He bought a kit and its book is hard to follow: stages 1 to 8 are the kit's. Re-lay its book as one of our guides: cover, What you need with have-it ticks, an order watch sorted by the first screen that needs each part, one step per screen with the printed parts, screws and bought parts it uses, and what is coming up in the next screens. The maker's pictures stay off the public shelf. (MK-019, the F1 car, 2026-12-20)

## Rules (each from Charles on the first run)

**Parts**
- No doubt on parts. A line goes on the list only after its product page was opened and read: price, stock, the rating that matters. A page that would not load live is marked "stored copy" with its date, and he is told which lines to glance at in the cart.
- When a part is doubtful or hard to buy, search the whole class of part before reporting. Name the type in plain words, find several sellers, then report. Never report on only the one part first named.
- Do not stack assumptions. A figure worked out from another figure is marked as calculated, not as read.
- Buy early: the list goes to him as soon as it is final.
- The list is real parts and a total. No budget cap.

**Design**
- Buy what is easy to come by. Print only where a custom design adds value or a simple model does the job.
- **Print sites first.** Whenever a build has any printed part, search MakerWorld, Printables and Thingiverse before drawing it. The whole-build search is done once, in Comparable builds' Find step (below), which notes any whole-build model worth reusing; here, at stage 8, search for each part (a mount, case, bracket, enclosure). Use a model many people have printed when it fits; link its page on the What you need page and use its files only where its licence allows (never a MakerWorld Exclusive). Draw in code only what no good model covers, and say in the doc which sites were searched. (Charles, 2026-12-15: "if there's going to be any kind of 3D print component ... it looks through 3D print places on the web.") A simple box drawn in code is fine to print. Nothing that holds water is printed.
- Show design forks with the cost difference and how each works. He decides; do not push the option Claude prefers after he has heard it once.
- Keep the design not chosen in the doc under "Alternate design", with its part research, so it is not redone.
- Think about growth (more pots, more units) at stages 3 and 5, and say what changes.
- A physical change can undo an earlier closed doubt (a taller tank reopened siphoning). Re-check closed doubts whenever a container or layout changes.

**Working with him**
- Never call a build finished, or "final", while the guide or the print files do not exist. Say what exists and what does not.
- The guide is the product. Buying, loading the board and testing are steps inside the guide.
- No proof build, no "works" metric: whether it works is his call.
- Do not list the stops back to him. Do not recite the shop rules; apply them (`Chooch333/kids-ed docs/maker/shop-rules.md`). A safety instruction inside a guide step is the rule applied, and belongs there.
- Say plainly what a term means the first time ("on the bench" means physically on the workbench).
- Connectivity is an optional add-on, never a blocker and never ruled out.
- Never put a boy's name, age, grade or school in the doc, the guide, the log or the repo.
- Claude does not order anything. He orders.

## Comparable builds
(Charles, 2026-12-14, after the card scanner was checked against an open card sorter: "There should be a lot of learnings here not just about this build but about hardware design broadly and even more how to gain knowledge about there builds by search comparable builds for trouble shooting/lessons learned. It's hugely important to capture all this for future maker builds.")

Before the design choices, and again as a review of any build already designed, find the builds that already do this job and learn from the people who built them. Other builders have hit the problems first.

**Find.** Two to four builds that do the same job, favouring ones many people have actually built (print and download counts, makes, forks, comments, issues). Look on MakerWorld, Printables, Thingiverse, GitHub, Instructables, Hackaday, the Adafruit and SparkFun learning guides, and the build's own Discord or forum. Search by what the build does, not by our design's parts ("card sorter", "card scanner", "page turner"), and search the whole class, as with parts. This one search on the print sites serves two ends: the lessons below, and (Print sites first) a note of any whole-build model whose files could be reused, with its licence. Don't search the print sites for the whole build a second time.

**Read all of it, not the summary.** For each build open:
- its build guide, parts list, wiring and setup or calibration steps, read live (a page that loads by script gets a real browser fetch, not a summary of a stored copy);
- every option it offers: each print profile, each setup choice, each optional part. Options hide in a profile's title or a toggle on a guide page (the card sorter's document-scanner feeder was only a print-profile title and a setup toggle);
- where builders get stuck: troubleshooting and FAQ pages, GitHub issues, model comments, forum threads, build videos. The complaints are worth more than the instructions;
- the licence of its files.

**Pull out, for each build:** what it chose and why (power, motion and feeding, sensing, mounting, the camera or display); what goes wrong for its builders and the fix; setup and tuning steps we lack; parts it warns against; options we did not have.

**Use it.** Each lesson taken lands in a named place: a design choice, a part, a wiring line, a guide step, or the guide's "it's not working" branch. A lesson rejected says why in a line. A finding from their pages is marked as theirs, not as tested by us.

**Record it.**
- The Working Doc and the build's README get a Comparable builds table: build and link / how many built / what it does differently / lessons taken and where they landed / licence.
- A lesson about this build only: a Project State lesson on `maker`, tagged `maker-lab`, the build's slug and `comparable-builds`.
- A lesson that holds for hardware in general (power, grounds, cameras, feeders, fits): a lens-note on `expert-bench` for the expert whose corner it is (electronics, fabrication or maker), labelled Inferred with the page cited.

**Licence.** Ideas and lessons are free to use. A file is copied into the kids' repo only when its licence allows; a MakerWorld Exclusive model's files never are.

## The guide
**Every guide opens with two pages, in this order** (Charles, 2026-12-12: "two new pages a cover page that has a picture of the final build that's just like a simple graphic that Claude creates ... And then the second page ... all of the hardware that needs to get purchased with a link on where to purchase them. Multiple links if possible ... a list of the tools that are needed ... assume that I have those tools. That's typical. From now on. And then lastly, anything that needs to get 3D printed ... describe what it is and then provide a 3D print file as an option."):
1. **Cover.** A simple picture of the finished build that Claude draws (SVG in the page), the build's name and one line on what it does.
2. **What you need**, in three parts:
   - *Parts to buy*: every part with its product, how many, and buy links, two or more stores wherever the part is sold in more than one; the price and the date the links were checked; a sold-out first store is said, with the in-stock link named. Containers too. A total.
   - *Tools*: ordinary bench tools (screwdrivers, pliers, wire stripper, cutters, multimeter, drill, safety glasses, the 3D printer, a PC with Chrome or Edge) are assumed owned. List them plainly, with no buy links. A tool that is not ordinary bench kit goes under Parts to buy instead.
   - *Parts to 3D print*: each part described in a sentence with its size, how to print it (material, orientation, supports), where the model came from (a print-site page and its maker, or drawn by Claude), and its files on the page: an **Open in Bambu Studio** button and a **Download STL** button. Parts planned but not drawn are listed as "later" with the stopgap.

**Open in Bambu Studio** (Charles, 2026-12-12: "the guide and the Maker app ... can also kind of hot link, quick link to the Bamboo Studio app to commence printing"). The button sends the part's 3MF to Bambu Studio on the PC, ready to slice. Bambu Studio opens a link only to a file at a public web address, and only 3MF: `bambustudio://open?file=<url, encoded>` on Windows, `bambustudioopen://<url, encoded>` on Mac (read from third-party integrations, Dec 12; not yet tried on his PC). Until a build's files have a public address, the button saves the 3MF, which opens in Bambu Studio by double-click. Putting files at a public address is his yes.

**Upload to board** (Charles, 2026-12-12: "let's assume that it's possible, and that we design the guide in that way"). The programming step is a button in the guide, not the Arduino IDE: ESP Web Tools (Web Serial, Chrome or Edge) loads the ready-to-load program the build ships with, in the fewest clicks. A Connect button then shows the board's messages in a box on the page, and every letter command in later steps is a button that sends it. The button shows only when the ready-to-load file is in the guide. The file is built for free on GitHub (Charles, 2026-12-12: "Set up the automatic."): a build opts in with `docs/maker/builds/<slug>/firmware.json` (`name`, `sketch`, `fqbn`, `chipFamily`) in `Chooch333/kids-ed`, and the `maker-firmware` workflow compiles it on every change to its sketch and commits `firmware/` (the merged file, `manifest.json`, and `firmware.json` with the file as base64). Copy that `firmware.json` into the guide artifact at `firmware/firmware.json` and republish; the page turns it into the upload. The Arduino IDE way, with a Copy the program button, stays in the step as the fallback, and the step says plainly whether the upload has been tried on a real board.

**One folder per build, on the Maker shelf.** Everything a guide needs sits with it, self-contained (page, pictures, program file, print files), in `Chooch333/kids-ed public/maker/<slug>/`: `guide.html`, `cover.svg`, `build.json`, `code/`, `firmware/`, `prints/`. The Maker app (kids-ed `/maker`, installed on the PC and iPad as its own app) shows one card per folder that has a `build.json`, wraps the guide with its top bar (step, saved status, Ask Claude) and saves the step online so every screen opens on the same step. For that, `build.json` names `name`, `line`, `status` (a guide nobody has built from says so), `guide`, `cover`, and `progress.key`: the browser-storage key the guide keeps its step in (a number, or JSON with `at`). Steps are `.step` elements. The Maker bar's Ask Claude (`/api/maker/ask`) is on hold and answers nothing. The firmware robot refreshes `public/maker/<slug>/firmware/` when that folder exists. A new folder reaches the shelf when its change is merged and deployed.

- One self-contained HTML page, published as an artifact, with the `desktop` capability (so it installs as an app from the Claude desktop app), `downloads` and `assets` for the print files. Its own install button, its own icon.
- Every step is in the page's HTML, so it reads whole with scripts off; the script shows one step at a time and remembers the step and the ticks on that PC.
- Help fades: full help on the first unit, a comparison table on the second, a few lines on the third.
- **Ask Claude is on hold** (Charles, 2026-12-19, MK-013: "Lets put that feature on hold."): no key is added and no new guide plans on it. A guide says what to do without it. When he lifts the hold: it sends the step on screen, the pin plan and the question, and answers for a parent and children at a bench.
- No outside links in the steps. Name a site in words when a step needs one. The What you need page is the exception: its buy links are the point of it.
- A guide nobody has built from says so at the top.
- Installing it on the PC is the release step for a maker guide. It replaces "Publish" for maker guides only.
- **Read before you write over a live guide.** Before changing a guide that is already published or on the shelf, read the live page as it is now and today's Project State notes and decisions on that build (`maker`, and `kids-ed` for records before 2026-12-14), then build on what is there. If another chat changed it today, add to its version; never publish an older copy over it. (Two chats rebuilt the herb garden guide side by side on 2026-12-10 and one overwrote the other's wiring; Charles, 2026-12-14: "Yes", to adding this step.)

## The cover film (stage 11)
Claude makes the film itself; nothing goes to Gemini. Charles, 2026-12-22, to "Should I finish every build's cover this way instead of using Gemini?": "yes to both"; the same day on the scoreboard: "I don't think I'm going to use the gemini finishing workflow". What it must show is unchanged from 2026-12-19: the build turning about a third of the way around, "showing the build in action as appropriate".

Copy the nearest finished build's `studio/` folder in `Chooch333/kids-ed docs/maker/builds/<slug>/studio/` and change it: `herb-garden` (wood, plants, water; its README lists every command and time) or `live-scoreboard` (a lit screen, dark room). Needs `pip install bpy`.

1. **Scene.** Real sizes, real materials, one believable room and light. Printed parts come from the build's own print files, and any screen shows what the board's program really draws. Test with small stills first; look at each one.
2. **Film.** 7 to 8 seconds, two shots: the turn while it works, then a close look at the best moment. 24 frames a second, 960 x 540 or larger, no sound, last frames dissolving into the first so it loops. Render about six frames across the film and look at them before starting the full run. Send Charles the first good still while it renders.
3. **The long render.** About 90 minutes for 180 frames on the chat's own computer, so stay in the turn until it is done: work left running after a reply gets stopped. The script skips frames already made, so it can pick up again. Never pause it with a stop signal. No rented computer without his yes to the price.
4. **On the cover.** Save `public/maker/<slug>/cover-video.mp4` (H.264, `-an -movflags +faststart`, under about 3 MB) and `cover-video-poster.jpg` (the first frame). It plays muted, looping and inline, with a Video / 3D model switch. Read the live guide first (Read before you write over a live guide). If the film shows something the real build does not do (the herb garden's black box turning clear), the cover says so in one line.
5. **3D cover.** When the live 3D cover looks plain beside the film, bake the film's light into it (herb garden `bake.py`, `pack.py`, `cover3d.js`; about 4.5 MB). Step pictures keep the simpler look, which reads better with numbers on it.
6. **Shelf card.** The film's first frame, rendered again sharp in the card's 19:10 shape (`first.py`), saved as `public/maker/<slug>/card.jpg` (1140 x 600), with `build.json` `"cover"` pointing at it (Charles, 2026-12-19 and 2026-12-22). Keep `cover.svg` where a guide has one; other pages use it as an icon.
7. **Check.** Compare neighbouring frames for flicker, then look at the live guide and the live shelf. Say plainly if the 3D cover was only seen in a test browser.

Gemini is the fallback only if Charles asks for it: `skills/maker-cover-clip/SKILL.md` and `kids-ed docs/maker/tools/cover-clip/README.md`.

The card scanner's first cover video came from Charles directly (2026-12-13). Its gate was redrawn on 2026-12-19, so it went through stage 11 that day like any build. A design change that shows in the 3D cover reruns stage 11.

## Experts
Seat through the Expert Desk, mode B, unasked: `electronics` on the wiring and parts (stage 4) and on the program, `fabrication` on containers, layout and anything printed (stages 5 and 8), `maker` and `maker-learning` on the guide (stage 9). The maker review card is `skills/expert-desk/profiles/maker.md`.

## Where a build is saved
- Design: the Working Doc, "Maker build: <name>".
- Guide: its artifact.
- Cover film: the scene and its commands in `docs/maker/builds/<slug>/studio/`; the finished film in `public/maker/<slug>/cover-video.mp4`; the shelf card in `public/maker/<slug>/card.jpg`.
- Program, the code that draws the printed parts, and a README that links all of it: `Chooch333/kids-ed docs/maker/builds/<slug>/`.
- Decisions, lessons and next moves: Project State, project `maker`, tagged `maker-lab` and the build's slug, from whatever chat the build runs in. Maker records made before 2026-12-14 are on `kids-ed`; read both, write only to `maker`.
- His list: cbrain `projects/gemini-builds.md`. A change there goes through a brief he approves (`references/chat-capture.md`); the chat never writes to cbrain.

## Hand-off
The build is done when:
- the shopping list is final and he has it;
- the alternate design, if any, is written up;
- the Comparable builds table is in the Working Doc and the README, and its lessons are filed;
- each tool has a verdict or an R&D setup;
- the program and the print files (STL and 3MF) exist and he has them;
- the guide is published and he has the link;
- one decision on `maker` records the design he chose, tagged `charles-directed` and `maker-lab`;
- the cover film plays on the live guide and the shelf card shows its first frame (stage 11).

## Progress tracking
Follows `references/thread-checkin.md`.
- kind: chat
- build: "<build name> maker build" (thread_key `maker-build:<slug>`)
- Opens when: the Working Doc exists
- Checks in: end of every turn; a card waiting on him is a closed choice
- Closes when: the cover film plays on the published guide (closed_how "guide published with its cover film"), or he parks the build (closed_how "parked")

## Changelog
- 0.6.1 (2026-12-22) — Three questions before parts are chosen (MK-023); the program runs on a pretend board and a slow internet before the guide goes out (MK-022, MK-027); a bought kit's path (MK-019); Previous and Next on one row at the top (EB-758, EB-759, broken in three guides since because this page never said it); Ask Claude on hold (MK-013). Stack assessment, Charles's yes 2026-12-22 (CB-998).
- 0.6.0 (2026-12-22) — Charles: "yes to both", to Claude finishing every build's cover itself instead of Gemini. Stage 11 is now the cover film: Claude builds a Blender scene from the build's own files and renders the film, the shelf card (its first frame) and, where it helps, a baked 3D cover. He has nothing to carry. The Gemini hand-off stays on file and runs only if he asks. Proven on the herb garden and the live scoreboard.
- 0.5.3 (2026-12-19) — The card scanner's gate was redrawn (rubber edge, fine adjuster) after its cover video was made, so it now goes through stage 11 like any build; a design change that shows in the 3D cover reruns stage 11. Inferred from Charles asking to send the card scanner's model to Gemini after the change.
- 0.5.2 (2026-12-19) — Charles: "take still images from the video and make it the image on the card for the build that's on the make shelf." Stage 11 step 7, Shelf card: a still from the finished clip, cropped to 19:10, saved as `card.jpg` and set as the card's picture in `build.json`. Applied the same day to the herb garden and the card scanner (both have cover videos). Seat: none (his stated decision, applied as said).
- 0.5.1 (2026-12-19) — Charles: the cover clip is not a stand-alone step and has no trigger word. It runs inside the build: the guide comes with its 3D cover, the same turn films the draft, drops it in Drive and gives him the Gemini steps, and when he says the video is done the same chat picks it up. `Cover clip:` trigger removed.
- 0.5.0 (2026-12-19) — Charles: the maker workflow ends with a polished cover clip made by Gemini from the guide's 3D cover. New stage 11 and section "The cover clip": Claude films a plain draft (a third of a turn, the build working; tool `kids-ed docs/maker/tools/cover-clip/capture.mjs`), hands it to Gemini through Drive (Maker Handoffs / <slug> / to-gemini, back in from-gemini) with the new Gemini skill `skills/maker-cover-clip` and a carry prompt, then checks the result and puts it on the cover. Trigger `Cover clip: <slug>` for the pickup. First run: the herb garden, hand-off made 2026-12-19, Gemini not yet run. Seat: none (no helper run in that chat; maker and fabrication not seated). Same day: the hand-off moved to Charles's own Drive at his word ("do all this work in cecourtney10@gmail.com"), and step 4's carry became Video tool + attach + paste after Gemini's first try showed its Drive link reads text only.
- 0.4.3 (2026-12-15) — Charles asked that the new print-sites rule not repeat the comparable-builds check from the night before. They overlapped on one thing, a whole-build search of MakerWorld, Printables and Thingiverse. Now that search happens once, in Comparable builds' Find step, and notes reusable whole-build models; Print sites first keeps the per-part search at stage 8 and the licence rule.
- 0.4.2 (2026-12-15) — Charles, after browsing MakerWorld: any build with a printed part searches MakerWorld, Printables and Thingiverse for an existing model, whole build and each part, before drawing one. New Design rule "Print sites first"; stage 8 and the guide's Parts to 3D print name each model's source.
- 0.4.1 (2026-12-14) — Maker is its own division (maker decision "Maker is its own division with its own Project and record book; the experts and the build skill stay shared; no Operator until a build is active"; Charles: "Yes, let's work towards creating that whole project domain."). Decisions, lessons and the hand-off decision are filed on Project State project `maker`, from any chat; records before today stay on `kids-ed`. New guide rule: read the live guide and the day's notes before changing a published guide, after two chats collided on the herb garden guide on 2026-12-10. Build files and the Maker shelf stay in `Chooch333/kids-ed`.
- 0.4.0 (2026-12-14) — Charles's direction after the card scanner was checked against the open Mault card sorter (kids-ed decision "Maker builds learn from comparable builds"): new Comparable builds section; stage 3 starts with it, the guide's "it's not working" branch carries what comparable builders hit, and the hand-off includes its table and filed lessons. First run: the card scanner, which gained a separate motor and servo power supply, locked camera settings and gate and feed checks.
- 0.3.2 (2026-12-12) — The Maker app is built (kids-ed `/maker`, pull request "Maker app: one installable shelf for every build guide"), from Charles's design doc "Maker app: design" and his "execute on the maker build app PC container". A guide's folder is `public/maker/<slug>/` with `build.json` naming `progress.key`; the shelf, synced step and Ask Claude come from the app. The herb garden moved in.
- 0.3.1 (2026-12-12) — Charles's direction on the Kindle cookbook: a maker build can be software only, packaged in the same container (cover, What you need as "Nothing to buy, nothing to print", `kind: "software"` in build.json; hardware stages don't apply; a serving hardware build is `addon_of`). First one: Family Cookbook.
- 0.3.0 (2026-12-12) — Charles's decisions on the herb garden guide: every guide opens with a Claude-drawn cover and a What you need page (parts with buy links from several stores, tools assumed owned with no buy links, 3D prints described with their files); the programming step is an in-guide Upload to board button with the Arduino IDE as fallback; each print gets an Open in Bambu Studio button (3MF), download as fallback; one self-contained folder per build for a future Maker app. Stage 6 no longer lists bench tools to buy; stage 8 adds the ready-to-load program and 3MF files.
- 0.2.0 (2026-12-09) — Charles's correction (kids-ed decision "Maker lab: the speed run is the infrastructure; a maker build is its own thing and ends with a guide"): the workflow ends with the guide, not the shopping list. Added stages 8 (program and print files) and 9 (the guide), the guide's shape, where a build is saved, the two-scopes rule, and "never call a build finished without the guide". Not yet reviewed by an expert or run cold on a second build.
- 0.1.0 (2026-12-09) — First version, written from the Automated Herb Garden run at Charles's ask.
