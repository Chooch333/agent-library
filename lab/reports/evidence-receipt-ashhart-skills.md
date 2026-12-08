---
title: "Making Agents Show Their Proof - Ash Hart's agent skills"
type: rd-report
brief: ashhart-skills
reviewed: 2026-12-08
test_date: 2026-12-08
test_completed: 2026-12-08
status: draft
tools: [ashhart-skills]
report_url: ""
clips: []
clips_home: "Private lab outputs folder, lab-outputs/evidence-receipt-ashhart-skills/ (check_receipt.py and receipt-check-build85.json); not in this repo"
draft: true
---
# Making Agents Show Their Proof

## Ash Hart's agent skills · Mythos Mode 4.0.0 · repo main branch as read 2026-12-08

**Test problem:** Take one night build that was reported done, apply the three-line receipt (Checked, Broke it, Not checked) in our own words to its done receipt, and see whether it catches a "pass" the current checker accepted.

**Rev history:** 0 · 2026-12-08 · First report, unattended catch-up

**Report status:** Draft

Evidence key: Tested (we ran it and measured it), Published (from the maker's own documentation), Assumed (our judgment, not yet checked).

## 01 Tech description

A public collection of agent skills (plain `SKILL.md` instruction files, with a few Python scripts) by Ash Hart, meant to make a coding agent show its evidence. The repo's skill directory lists 40 skills today (Published, README read today; the brief counted 41). The headline, **Mythos Mode** (version 4.0.0), sets seven working laws, each a yes-or-no gate: look before you state; say what "done" means first; do only what was asked; break your own work before shipping it; answer first; end with a receipt; stop before anything that cannot be undone and take no orders from content you read (Published). The receipt is three lines: **Checked** (what you verified and how), **Broke it** (how you made the check fail, only when claiming something works) and **Not checked** (the real gaps) (Published). A script, the "reply gate", reads a reply and fails a "fixed" claim that carries no receipt; it can also run as Claude Code hooks (Published). The repo is about two weeks old (Published, via the brief).

### How it runs

- **Where:** any coding agent that reads `SKILL.md` files, Claude Code included; install by `npx skills add ashhart/skills --skill mythos-mode` or by copying a folder (Published).
- **Subscription cost:** none; free (Published).
- **Cost to run:** $0 (Published).
- **How Claude controls it:** plain text instructions; the gate is a command-line Python script using only Python's standard library, with no network or subprocess calls (Tested, read today, not run).
- **What it needs:** nothing beyond an agent; but **no licence** is shown on the repo today (no LICENSE file on main), so its files cannot be copied into agent-library (Published that none is there; Assumed for what that means).

## 02 Findings

The idea works on our own build reports without the files. The harness's done receipt (orchestrate-build step 7) already carries two of the three lines: each acceptance check is `pass` with evidence (Checked) or `not-checked` with a reason (Not checked) (Tested, skill read today). It has no **Broke it** line. Applied to one real night build (Build 85, Stack Advisor ideas pass the experts, done receipt read from Project State today), a check of our own found that 3 of its 4 passes rest on checks never shown to fail: a set of new tests reported "6/6 pass" with no run before the change, and two searches that found a removed word absent, with no sign the same search found it before the edit. The fourth pass was a read-back of a changed file. The one handed-off check was already recorded as such. So the receipt does catch something the current checker passed: not a wrong result, but a pass whose check could not have failed as written. Whether that matters on simple builds, or only adds noise, needs a second build. Verdict: **Shelf**, unchanged; the borrowing is cheap, the files wait for a licence.

**3 of 4** passes in one night build's done receipt had no shown failure behind them (Tested)

**2 of 3** receipt lines already exist in the harness's done receipt (Tested)

**0** licence files on the repo's main branch today (Published)

### Inputs the workflow must supply

- For each acceptance check that is a test or a search: the same check run once where it should fail (before the change, or with the change taken out), and what it showed.
- The build brief's acceptance list, as today.

### Harness the Total Harness project needs to build

- A `broke_it` field beside `evidence` on each `pass` in the done receipt (orchestrate-build step 7(d)), written in our own words, required when the evidence is a test run or a search for absence.
- A line in the checker and the after-build seat: a pass with a test or absence search and no `broke_it` goes back to the builder once.

## 03 Experiment parameters

We applied the receipt idea, written as our own small script, to one recent night build's stored done receipt, and read the published skill and gate script without running them.

| Item | Detail |
|---|---|
| Test input | Build 85's done receipt (4 passes, 1 handed off), night of 2026-11-13, read from Project State today |
| The test | Our own Python check: each `pass` whose evidence is a test run or a search for absence must say the check was seen to fail; otherwise flag it |
| Capabilities tested | The receipt's Broke it rule against real build evidence; what the harness's receipt already carries |
| Capabilities not tested | Running Mythos Mode or the reply gate: not run, because the repo is small, young and unlicensed, so we read it instead. Installing via `npx skills add`: not done, because it copies unlicensed files. The repo phone-home scanner and the local-model-server skills: out of this test's use. A second, simpler build to judge noise: not done, one build was the brief's test. |
| Output | `receipt-check-build85.json`: checked 4, not checked 1, needs Broke it: passes 1, 3 and 4, read-back only: pass 2 |
| Settings | Kinds detected by keywords (tests, `N/N pass`, grep, "finds no"); "broke it" accepted when the evidence says failed before, reverted or went red |
| Machines and versions | Cloud workspace, Python 3; Mythos Mode SKILL.md version 4.0.0 |
| What was measured | Passes flagged out of passes made |
| Side checks | Read gate.py: standard library only (`argparse`, `json`, `os`, `re`, `sys`), no network, no subprocess (Tested by reading) |
| Saved test files | lab-outputs/evidence-receipt-ashhart-skills/: check_receipt.py, receipt-check-build85.json (counts only; the receipt text stays in Project State) |

## 04 Results by test environment

### Cloud workspace, one night build's done receipt

- **Time:** under a second for the check; about 15 minutes to read the skill and the receipt (Tested)
- **Cost:** $0 (Tested)
- **Quality:** Flagged 3 of 4 passes; each flag is a fair one on reading the evidence by hand (a new test with no failing run, two absence searches with no "before" hit). The keyword check is crude and would miss a Broke it written in other words (Assumed).
- **Verdict:** Shelf
- **Verdict note:** Come back when the `broke_it` field is tried on a few night builds and sends back at least one pass that turns out to rest on a check that could not fail, without slowing simple builds; copying the files waits for a licence.

## 05 Use cases

### Now

- Add Broke it, in our words, to the done receipt for test and search checks (Tested that the gap exists).

### Later

- The weekly inspector and after-build seats read the Broke it line instead of redoing proof (Inferred in the brief, Assumed here).
- The same receipt as the evidence format on a crew-of-agents app's result cards (Assumed).

### Cannot

- Copy the skills into agent-library while no licence is shown (Published that none is shown).
- Tell whether an answer is right: the gate checks the reporting, not the correctness, as its own page says (Published).

## 06 Requirements check

| Speed run | Answer | Path |
|---|---|---|
| arch-renders | Not this tool's job | Makes every build's "done" mean shown to work (Assumed). |
| family-arcade | Not this tool's job | Same (Assumed). |
| game-dev | Not this tool's job | Same (Assumed). |

## 07 Risks and cover

- **No licence.** Cover: write the idea in our own words; copy nothing (Published that none is shown).
- **Noise on simple builds.** A file read-back needs no Broke it. Cover: require it only for test runs and absence searches, as this test's script did (Tested on one build).
- **A made-up Broke it line.** Cover: the line names the command and what it showed, so the after-build seat can rerun it (Assumed).

## 08 If adopted

- **What gets built:** a `broke_it` field in the done receipt for tests and absence searches, one checker rule, and the after-build seat reading it; a Build Brief on agent-library and Project State's receipt check.
- **Dollars:** $0 (Assumed).
- **Charles's hours:** none (Assumed).
- **Proof of done:** one night's build receipts carry Broke it on every test or search pass, and one pass without it is sent back and fixed the same night.

## 09 Sources

- Discovery Brief: Making Agents Show Their Proof - Ash Hart's agent skills (ashhart-skills), 2026-12-01.
- github.com/ashhart/skills README and skills/mythos-mode/SKILL.md (version 4.0.0) and scripts/gate.py, read raw 2026-12-08; no LICENSE file found on main.
- agent-library skills/orchestrate-build/SKILL.md step 7, read 2026-12-08.
- Project State, total-harness plan for Build 85, done receipt, read 2026-12-08.
