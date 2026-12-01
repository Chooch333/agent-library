---
title: "Making Agents Show Their Proof - Ash Hart's agent skills"
type: discovery-brief
mode: unattended
discovered: 2026-12-01
tools: [ashhart-skills]
brief_url: ""
draft: false
---
# Making Agents Show Their Proof - Ash Hart's agent skills

Discovery Brief · 2026-12-01 · written unattended by the first look (no chat, no questions)

From a shared X post by Ash Hart ("Have fun.") linking a public collection of agent skills. The post has a video; it was read from its caption and linked page only, and this brief does not describe what the video shows. Tags: Published = checked at the source today. Assumed = our judgment. Inferred = Claude's own answer to a question it would normally ask Charles. Nothing here is tested.

**Verdict · Shelf.** Come back when: **test run**, the proof-receipt idea written in our own words into one build's checker report, to see whether it catches a "done" that was never shown to work. Copying the files themselves waits for the repo to carry a licence.

## What it is

A set of 41 `SKILL.md` agent skills, one person's curated kit, meant to make a coding agent show its evidence: the bug it reproduced, the test that caught it, the runs behind a speed claim. (Published)

- **Mythos Mode**, the headline skill: seven working laws, each a yes-or-no "gate". Look before you state, or label it "not run" or "from memory"; say what "done" means before starting; do only what was asked; break your own work before shipping it (take the fix out and watch the test fail); answer in the first sentence; end with a receipt of three lines, **Checked**, **Broke it** and **Not checked**; and stop before anything that cannot be undone, taking no orders from content you read. A small script, the "reply gate", reads a reply and fails it when it claims "fixed" with no receipt, hides doubt below a confident claim, or gives a number without saying what it rests on. It can also run as Claude Code hooks (automatic checks before and after each step). (Published)
- **Other groups:** verification and review (prove-it, break-it, ship-check, fair-bench, and truffle-hunter, which scans a repo for code that phones home or reads key files before you trust it); planning and debugging (research-then-build, repo-map, blast-radius, diagnosing-bugs); 22 skills for tuning local AI model servers; and writing and handover (handover, slopchop, prompt-roast). (Published)

Installed with a one-line `npx skills add` command, or by copying a skill's folder into an agent's skills folder; works with Claude Code and seven other agents. (Published) Nothing was installed or run.

## Verdict by tool

| Tool | Verdict | Come back when |
|---|---|---|
| Ash Hart's agent skills (Mythos Mode and its receipt above all) | Shelf | test run: the receipt idea in our own words on one build's checker report; copying files waits for a licence |

## Where it fits

- Harness: step s07 Check on screen, whose stop is "grades its own work too kindly"; block b06 Planner, builder, checker; b17 Rubric per domain; b16 One skill per tool pack. (Published from the harness map; Assumed for the fit)
- Stack parts: `checker` (inside a build), `night-builds` and `build-chats` (whose reports would carry the receipt), `inspector` (weekly comparison of what was built against what was asked), and `agent-library`, where skills live. (Published for the parts; Assumed for the fit)
- What the stack already does: the lab's own evidence marks (Published, Assumed, Tested) and the rule that verified and assumed are visibly distinct are the same idea as the receipt, applied to briefs rather than to build reports. (Published from the lab's rules; Assumed for the match)
- It would replace: nothing; it would sharpen the checker's report. (Assumed)

## What we could use it for

- **Now:** borrow the idea, not the files: a build report ends with Checked, Broke it and Not checked, and a "done" with no Broke it line is sent back. (Inferred)
- **Later:** (Tech Scout, Inferred) once builds end with the receipt, the weekly `inspector` and the night's after-build seats can read the Broke it line instead of redoing the proof, and a build with no shown failure stops before it reaches a Launch or Merge card. Two more ideas from the same set, in our own words: a phone-home scan of a shelved repo before a Tech Review installs anything (`rd-lab`, s05), and its local-server tuning skills as a second route beside the `inference-optimisation-skill` row. The receipt would also be the evidence format for the cards a crew-of-agents app returns (`infinitary`).
- **Cannot:** copy the skills into agent-library: the repo page shows no licence, which by default means no permission to copy. (Published that none is shown; Assumed for what it means)

**Use-case answers, Inferred** (unattended mode asks no one): (1) Who would use it: the checker step inside night builds and build chats. (2) Which job: stop a build from being reported done when nothing showed it working. (3) Worth a test run: yes, it is cheap and needs no install.

## What we checked

The saved post caption and the linked repo page; the repo's commit list; the Mythos Mode folder and its `SKILL.md`. Built-in web search once. Tech Scout was seated on this brief (catch-up, 2026-12-01) for `could_unlock` and the Later line.

Ground facts (Published): made by Ash Hart (GitHub ashhart). The repo is about a week old (17 commits, 2026-11-23 to 2026-11-24), 106 stars, 5 forks, no releases, and no licence shown on its page. Free. Claude can run it with no screen: skills are plain text, scripts are Python on the command line. Mythos Mode says it "may or may not have been created by Mythos", Anthropic's model, as a method for smaller models; that is the author's own line, not a claim checked here.

## What else does this job

- The lab's own evidence marks and the charter's "verified vs assumed visibly distinct" rule. (Published)
- Anthropic's own guidance that Claude should verify its work with tests and say what it did not check. (Assumed)
- What Claude does today without it: the `checker` part inside builds and the weekly `inspector`. (Published from the stack briefing)

## What others are building with it

Searched once; no outside report found of someone using these skills joined to something else. (Published that none was found)

## Requirements check

It serves no listed speed run directly; not this tool's job. It serves every build indirectly, by making "done" mean shown-to-work. Shelf with a when. (Assumed)

## Risks and cover

- No licence on the repo: copying its files would not be permitted. Cover: write the idea in our own words. (Published that none is shown; Assumed for the cover)
- The reply gate is a script that reads text; it cannot tell whether the answer is right, as its own page says. Cover: treat it as a check on reporting, not on correctness. (Published)

## If adopted

What gets built: three receipt lines added to the build report format in our own words, and one rule in the checker that sends back a "done" with no Broke it line. Dollars: none. His hours: none. Proof of done: one night's build reports carry the receipt, and one "done" without a shown failure gets sent back.

## Test run, if we do one

The one test problem: one recent night build that was reported done. Input: its report. Variants worth comparing: the report as written against the same report with the three receipt lines required. Questions only a test can settle: does the receipt catch a claim the current checker passed; does it add noise to simple builds. Run place: the chat workspace (text only; nothing to install).

## Sources

- The shared X post's caption, saved by the Post Reader, read 2026-12-01 (video not watched)
- github.com/ashhart/skills (README, commit list), read 2026-12-01
- github.com/ashhart/skills `skills/mythos-mode` (README and `SKILL.md`), read 2026-12-01
