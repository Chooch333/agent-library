---
title: "Builds That Match What Was Asked - intent.md"
type: discovery-brief
discovered: 2027-01-02
tools: [intent-md]
brief_url: ""
draft: false
mode: unattended
---

# Builds That Match What Was Asked - intent.md

Discovery Brief · 2027-01-02 · unattended first look

Judged as a way to keep an agent's finished build true to the original request, compared with how the harness writes and checks build briefs today. The starting point was a YouTube talk, "Claude Codes New INTENT.MD, What is It?" (Rob Shocks), read from its transcript only. The facts come from Anthropic's own playbook and course pages, read today.

Evidence marks: **Published** = from the maker's pages, the talk or another source checked today, including the harness's own files. **Assumed** = our judgment. **Inferred** = Claude's own answer to a use-case question, given unattended. Nothing here is Tested.

## What it is

**intent.md** is a short text file that records a request before anyone designs or builds it: the problem, the outcome wanted, who and what it affects, the limits, and the questions still open. Anthropic describes it in "The AI-native SDLC playbook". SDLC, the software development life cycle, is the path from an idea to running software. *Published.*

- **It is a way of working, not a Claude Code feature.** The talk's title suggests a new feature, but the playbook describes a file a team agrees to write, with its own template and folder. *Published.* We found no sign that Claude Code treats the file name specially. *Assumed* (a search of its documentation returned no page about it; those pages were not opened).
- **How it is written.** The person with the idea explains it in plain words, Claude asks questions until it is concrete, Claude writes the file, and the person corrects it. An alert or a scheduled agent can also write one; a person reviews it before it is saved. *Published.*
- **It starts a chain of files.** `intent.md` leads to `spec.md` (requirements and design), then `plan.md` (files to change, order, risks, proof), then the code, its review and any incident record. Each stage reads the file before it. *Published.*
- **The end state is a loop.** Each step is prompted by hand at first. Later, an accepted file starts the next step by itself, and a problem seen in the running software writes the next `intent.md`. A person still decides whether a spec goes to build. *Published.*
- **The review checks back along the chain.** The playbook's example review compares a code change with `spec.md` and `plan.md`. It also counts how often the intent changes after the spec exists, as a sign of rework. *Published.*

## Verdict by tool

| Tool | Verdict | Come back when |
|---|---|---|
| intent.md (the intent-to-spec-to-plan file chain) | Shelf | test run: a fresh checker compares the frozen "Asked for" words of about ten finished builds first with the brief's acceptance checks, then with the finished work, and we see whether it finds real misses that the build's own checks passed, and where each began |

The harness adopted the useful core on 2026-10-02: the build brief template now opens with a frozen "Asked for" block in the originator's own words (a few filed briefs since then lack it). That was a deliberate narrower choice, with no separate intent file. *Published.* A second file would repeat it. The part worth testing is the other end of the chain: checking the finished work against those words. *Assumed.*

## Where it fits

**Harness:** s04 (plan pieces), s07 (check on screen: "grades its own work too kindly"), s11 (deliver and record); b02 (standard project folder), b06 (planner, builder, checker), b17 (rubric per domain). In the blueprint it replaces nothing; it would add one comparison to the reads a build already gets. *Assumed.*

**Stack parts, by id:** *Assumed.*
- da-chats: captures the request and freezes it.
- shelf and project-state: hold the brief that carries it.
- build-chats, night-builds and overnight-runner: build from it.
- checker: the model for a fresh, independent reader. Today it grades only project-folder features against a rubric, so most builds never reach it; the night run's expert reads before and after a build are the nearer place.
- inspector: could read the recorded misses for a pattern.
- stack-repairer and stack-advisor: agents that raise work, the playbook's "an alert writes the next intent".
- agent-library: holds the brief template and the build rules.

## What we could use it for

**Now** (Inferred):
- Read finished builds against their "Asked for" blocks to learn whether builds pass their own checks and still miss part of the request.
- Use the playbook's five headings (problem, outcome, affected, limits, open questions) as a quick read of whether an agent-raised brief says enough.

**Later** (Inferred; Tech Scout):
- **Hold a night build to the request from both ends.** Afterward you could have anything asked for that no acceptance check covers added to the brief before the build starts, and anything still missing from the finished work fixed in the same night's revision round.
  - **Joins:** da-chats, shelf, overnight-runner, night-builds, checker, s04, s07 and b06.
  - **What must change first:** the test run finds real misses with few false alarms, and the night run's expert reads before and after a build are told to make this comparison.
  - **Limits:** it also reads the dated changes and the scope list, so agreed changes are not called misses. It revises a build and never blocks one. It uses the reads the night run already makes, because those are capped.
- **See where requests get lost.** Afterward you could tell whether a miss never reached the brief, was in the brief but not built, or came from a later change, and fix the step that loses them.
  - **Joins:** checker, project-state, inspector, da-chats, agent-library and s11.
  - **What must change first:** each miss is recorded with where it began, and there are enough of them to show a pattern.
- **Left out:** counting how often a request changes, because a change after seeing a concept is not rework; and a second maker's model making the comparison, which the `agent-plugins-standard`, `pi-coding-agent` and `inkling-2-small` rows already carry.

**Cannot:**
- Prove a build works. It records what was wanted; tests still have to show the result. *Assumed.*
- Enforce itself. The playbook calls written guidance "advisory" and uses hooks (scripts that can block an action) where a rule must always hold. *Published.*

## What we checked

| Fact | Finding | Mark |
|---|---|---|
| Maker | Anthropic; the playbook says it collects its Applied AI team's practices | Published |
| Age | Playbook dated 2026-08-21; also a Claude Academy course. An Anthropic follow-up on where to start is dated 2026-12-17 (title and summary seen, page not opened) | Published |
| Version | None; it is a file convention | Published |
| Price | No charge found for the method or the playbook page; the work uses normal Claude usage | Assumed |
| Company use | Written for large companies. No licence terms were seen in the text read; using the method means writing our own files | Published / Assumed |
| Runs with no screen | Yes: plain text files that Claude can read and write | Assumed |
| Evidence that it works | The playbook names measures to track; we found no measured results in it | Published |
| The harness today | The "Asked for" block is in the brief template, is never reworded, and wins over the brief's own summary when they disagree | Published |
| The gap | The build lead checks the brief's acceptance checks. The checker reads a rubric and feature list, in project-folder builds only. The night run's experts read a build after it lands, but each judges its own field and takes the "Asked for" block as settled. None of these pages asks for a comparison of the finished work with the block | Published |
| Tech Scout | Seated 2027-01-02; it wrote `could_unlock` and the Later lines | n/a |

## What else does this job

- **The harness today:** da-chats interviews, freezes the request and turns it into a brief with scope, steps and acceptance checks. One brief does the work of the intent, spec and plan files. *Published.*
- **Context as code** (on the shelf): typed plan files and a script that catches plans contradicting themselves. It checks plans against plans, not results against requests. *Published* (shelf row).
- **OpenProse** (on the shelf): writes a job as a result a separate checker can confirm. The closest relative of the gap named here. *Published* (shelf row).
- **Claude Code plan mode:** produces a plan before any edit; in the playbook it is the step after the spec. *Published.*
- **Intents Plugin** (a separate maker, MIT licence): brainstorm, research, plan and build commands for Claude Code, with pauses for a person. It writes `PLAN.md` and `MEMORY.md`, not an `intent.md`. *Published.*

## What others are building with it

- **Vidya Krishnan, 2026-11-15** (https://dev.to/anavidya/ai-native-sdlc-3nge): used the playbook on a hobby project that maps likely lost fishing gear, joined with approval gates, written change requests and a tracker spreadsheet. She reports that code was built before any file was approved, so she froze it as a prototype. The diary shows its decisions and gate status; only the first gate was approved at the time of writing. *Published.*
- **The Intent project, events dated 2026-03-29** (https://theparlor.github.io/intent-site/walkthrough.html): a similar method that predates the playbook, not a use of it. It joins an intent record with a spec of pass-or-fail checks, Claude Code and an event log. Its makers report one run of 3 minutes 44 seconds with all three checks passing, and that the agent used the checks but ignored the "why" text. An event log is shown; this is the makers' own account. *Published.*

## Requirements check

- **arch-renders:** not this tool's job. It does not make or improve an image or a clip. *Assumed.*
- **family-arcade and game-dev:** not a game tool. It could help check that a finished game change matches the request. *Assumed.*
- **maker-build:** a conceptual path only: the same request-to-result check could apply to a build guide. *Assumed.*
- **revit-model-states:** not this tool's job. *Assumed.*

## Risks and cover

- **Two records of one request.** A separate intent file could drift from the brief. Cover: keep the "Asked for" block as the only copy. *Assumed.*
- **A checker that is too literal.** A request often changes during design, so a strict comparison could report agreed changes as misses. Cover: the checker also reads the dated changes under the block and the brief's "out of scope" list. *Assumed.*
- **Unclear old requests.** Some blocks may be too short to check against. Cover: allow "can't tell" as an answer and count it. *Assumed.*
- **Extra usage on every build.** Cover: test on past builds first, then use it only where it finds real misses. *Assumed.*

## If adopted

- **What gets built:** one comparison added to the night run's expert reads before and after a build. A fresh reader gets the "Asked for" block, its dated changes, the scope list and the finished thing, and returns met, missed, added or can't tell for each request. No new file type.
- **Dollars:** $0 beyond normal Claude usage.
- **Your hours:** none to build; a few minutes to read what the first test found.
- **Proof of done:** the check finds the known miss, the planted one and at least one more that the builds' own checks passed, with few false alarms.

All *Assumed*.

## Test run, if we do one

- **Test problem:** do finished builds miss things that were asked for, even though their own acceptance checks passed?
- **Input:** about ten finished build briefs that carry an "Asked for" block, with the files each build changed, including one build already on record as closed with its request unmet. Private details stay out of the report.
- **Variants:** (a) the build's own recorded checks; (a2) the "Asked for" words against the brief's acceptance checks alone, without the finished work; (b) a fresh checker given only the "Asked for" words and the result; (c) the same checker, also given the dated changes and the scope list.
- **Planted fault:** one copy of a brief with an extra request the build never met, to show that the checker can catch a miss.
- **Questions only a test can settle:** how many real misses it finds, how many false alarms it raises, how many blocks are too vague to check, and what each check costs in usage.
- **Run place:** the chat workspace (reading records and files; nothing is changed).

## Sources

- Talk transcript: "Claude Codes New INTENT.MD, What is It?", Rob Shocks, https://www.youtube.com/watch?v=LoMOPj-lO8U
- The AI-native SDLC playbook, Anthropic: https://claude.com/resources/articles/the-ai-native-sdlc-playbook (read 2027-01-02)
- Claude Academy course (read 2027-01-02): https://academy.claude.com/courses/ai-native-sdlc-playbook and its pages `/introduction`, `/capture-intent` and `/requirements-and-design`
- https://dev.to/anavidya/ai-native-sdlc-3nge (read 2027-01-02)
- https://theparlor.github.io/intent-site/walkthrough.html (read 2027-01-02)
- https://github.com/iammattq/intents-plugin (read 2027-01-02)
- agent-library: `skills/design-assist` with its brief template and completeness framework, `skills/orchestrate-build`, `skills/checker` (read 2027-01-02)
- Shelf rows context-as-code and openprose; cbrain `docs/advisor/stack-briefing.md` (generated 2026-12-28) and `concepts/harness-map.md` (read 2027-01-02)
