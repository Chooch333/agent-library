---
title: "Proving a Skill Change Helps - Tessl (skill tests, registry and factory loops)"
type: discovery-brief
mode: unattended
discovered: 2026-12-30
tools: [tessl-software-factory]
brief_url: ""
draft: false
---

# Proving a Skill Change Helps - Tessl

Discovery Brief · 2026-12-30 · unattended first look

Judged for one kind of work: improving the harness's own skills and unattended builds, and knowing whether each change helped. From the talk "Harness Engineering: How to Build a Software Factory" by Dru Knox, head of product and design at Tessl (AI Engineer channel). It is a shared YouTube video, read from its transcript only.

Evidence marks: **Published** = from the talk, the maker's pages, another source or our own files, read today. **Assumed** = our judgment. **Inferred** = Claude's own answer to a use-case question, given unattended. Nothing here is Tested.

## What it is

The talk teaches a method, then shows the product that packages it.

**The method.** A software factory is a setup where agents make everything that ships and people work on the setup itself. Harness engineering is that work: improving the instructions, tools and checks around the agent. Knox splits it into three loops. *Published.*

| Loop | When it runs | What it does |
|---|---|---|
| Inner | while the agent works | cheap, fast checks, so the agent corrects itself |
| Outer | once, when the change is proposed | slower checks that replace human review, such as an agent testing the product, or mutation testing (breaking the code on purpose to see if the tests notice) |
| Meta (the captions say "metal") | outside the build, on a schedule | reads agent logs, reviews and feedback, finds repeated mistakes, and fixes the inner and outer loops |

His order of work: put all work where it leaves a record, give agents the access and tools they need, then build the improvement loops. His measures: fewer manual takeovers, fewer human review comments, more changes started without a person, with quality held steady first. *Published.*

**The product.** Tessl is a paid service with a free plan. *Published.*
- **Registry:** a versioned store for skills (written instructions an agent follows), with quality and security scores.
- **Evals:** scored tests. An agent does the same tasks with and without a skill, and Tessl reports the difference.
- **Loops:** jobs in Tessl's cloud, started by a schedule, by hand, or by an event such as a new GitHub issue.
- **Learn from past work:** reads code reviews and past agent runs, records each repeated problem with its evidence, and can file tickets.
- **`tessl launch`:** runs a skill with no one present, through Claude Code, Codex, Cursor or Tessl's own agent.

## Verdict by tool

| Tool | Verdict | Come back when |
|---|---|---|
| Tessl | Shelf | test run: one real skill change scored three ways (no skill, old text, new text) on fixed tasks, by hand on the subscription. Tessl itself only if that shows the scoring is useful but too slow by hand, and there is a yes to an account and $100 a month |

Not Never: it runs from a command line and nothing found rules it out. The method can be copied without buying the product. *Published / Assumed.*

## Where it fits

**Harness:** s04 (plan pieces), s07 (check on screen), s10 (iterate alone), s11 (deliver: lessons vanish with the session). Blocks: b03 (wake-up set: event triggers), b06 (planner, builder, checker), b16 (one skill per tool pack), b17 (rubric per domain). *Assumed.*

**Stack parts, by id** (*Assumed*):
- **Would test:** agent-library and chat-protocol, which hold the shared skills and rules.
- **Would stand beside:** inspector, inspector-repairer and expert-ce (today's meta loop), and checker (today's outer check).
- **Overlaps:** night-builds and overnight-runner, which already run work with no one present.
- **Would read little from:** project-state. Our corrections are kept there, while Tessl's learning loops read code reviews and agent runs.

It would replace nothing in the blueprint.

## What we could use it for

**Now** (*Inferred*):
- Copy the with-and-without test by hand for one skill change, using fresh helpers and a separate grader.
- Use the three loops as a checklist: for each repeated mistake, ask whether a cheap check during the build, a slower check at the end, or a changed skill should have caught it.
- Read the record of runs that succeeded, not only those that failed. Knox's own example is an agent that kept failing at an issue-tracker request, got there in the end, and so looked healthy.

**Later** (*Inferred*; Tech Scout):
- Retire or merge skills a newer Claude no longer needs, using the with-and-without score (agent-library, `workshop-before-factory`, b16).
- Hold a weekly skill fix that scores worse than the old text before it lands (inspector-repairer, b17).
- Use one hand-run test to move three shelf rows: this one, `harness-prompt-audit` and `agent-enablement`.

**Cannot:**
- Test skills on Claude for free, going by the pricing page. The free plan uses Tessl's default models, and in the US the default test runs Claude Code on a DeepSeek model. Choosing the model starts at Team. *Published.*
- Keep run records away from Tessl. Transcripts reach it even when the work runs on your own machines. *Published.*
- Learn from corrections made in chat, unless they are first turned into something its loops read. *Assumed.*

**Use-case answers, Inferred** (unattended mode asks no one): (1) Which job: proving a skill change helps, ahead of running builds, which the stack already does. (2) Product or method first: method. (3) Worth a test run: yes, by hand, at no added cost.

## What we checked

| Fact | Finding | Mark |
|---|---|---|
| Who | Tessl, founded by Guy Podjarny, who also founded Snyk | Published (independent profile) |
| Age | Out of stealth November 2024; registry in open beta since September 2025. The loops and event triggers are recent, and an independent profile from June 2026 still said Tessl runs no agents itself | Published |
| Version | The docs mention command-line version 0.126.0; the latest release was not looked up | Published |
| Price | Free: $0, 1,000 credits a month, one workspace, no card. Team: $100 a month, 5,000 credits, choice of agent and model. Enterprise: custom. Tests, reviews and agent runs use credits; publishing and installing are free | Published |
| Credits per test | Not found. The tool prints an estimate before a large run | Published |
| Runs with no screen | Yes: a command-line tool with a key for unattended use | Published |
| Company use | Sold to companies. The terms of service were not read | Published / not checked |
| Data | On Tessl's machines the repo copy, model requests and transcripts all reach Tessl. Session logs are deleted within about a year | Published |
| Maker's results | 94% task success, up from 67%, for a Fastify skill; 74% of review findings real, up from 50%. How these were measured was not read | Published (maker's claim) |
| Our own files | The fixed test set has six tasks. A replay compares a plain chat with a seated expert; it does not compare a skill's old text with its new text | Published |
| Reading | Transcript, plus 12 web pages, the limit. The video was read from its transcript; the on-screen demo was not seen | — |
| Tech Scout | Judged by the Tech Scout expert on 2026-12-30: keep Shelf, and ask about the price only if hand scoring proves useful but too slow | n/a |

## What else does this job

- **What the stack does today:** the step-in scorer counts corrections and replays fixed tasks after a file changes, with a blind grader. inspector looks weekly for what went wrong and inspector-repairer applies fixes. This covers much of the meta loop. A blind test on 2026-12-22 did compare old and new text once, for the front-door page and for expert pages; none was found for a skill file, and it is not routine. The gap is a routine score for one skill's text before and after a change. *Published (our files) / Assumed.*
- **Anthropic's Skill Creator:** also tests a skill against no skill, or one version against another, with a grader that does not know which is which. It is available as a skill in Claude sessions, which makes it the first thing to try before paying for Tessl. *Published / Assumed.*
- **Harbor:** the open-source test framework an independent article says sits under Tessl's evals. *Published.*
- **Shelf rows on the same ground:** `agent-enablement` (fix the system, not the code; it waits for this kind of test), `anti-slop-factory-practices` (checks before a person looks), `harness-prompt-audit` (finds outdated instructions and needs a before-and-after score), `claude-dreaming` (finds patterns across many sessions), `factory-workstreams` (another company's hosted agent runs). *Published (our shelf).*

## What others are building with it

Searched. These are public code changes seen as search-result titles only. None was opened, so dates, results and whether they were accepted are unknown.

- **Adobe's skills repo:** a change by "catalan-adobe" that aligns skills with good practice and adds Tessl evals. https://github.com/adobe/skills/pull/407
- **LogBrew's skills repo:** a change by "furkanerday" that runs its existing skill tests as Tessl scenarios. https://github.com/LogBrewCo/skills/pull/31
- **VilnaCRM's user service:** a change by "Kravalg" that tunes a code-review skill using Tessl evals. https://github.com/VilnaCRM-Org/user-service/pull/341

All three join Tessl's tests to a team's own skills. *Published (titles only).*

## Requirements check

arch-renders, family-arcade, game-dev, maker-build and revit-model-states: **not this tool's job**. It improves the instructions behind all of them and serves no step of any one. *Assumed.*

## Risks and cover

- **Private code and transcripts would leave the stack.** Cover: if Tessl is ever tried, connect only a public repo and give it no secrets. *Published / Assumed.*
- **A test on the wrong model misleads.** A skill that helps DeepSeek may do nothing for Claude. Cover: score on the model that will use the skill. *Assumed.*
- **The "without" side can leak.** In that December test, most runs meant to go without the front-door page opened it on their own. Cover: block the file for those runs. *Published (our records) / Assumed.*
- **One run proves little.** Tessl's own docs say to repeat runs when the difference is small. Cover: repeat each version and compare the spread. *Published.*
- **Tests written from the skill can flatter it.** Tessl can generate tasks from the skill itself. Cover: use tasks drawn from real past mistakes. *Published / Assumed.*
- **Improvement work crowds out finished work.** Knox says it is unplanned and competes with shipping. Cover: test only changes to skills used often. *Published / Assumed.*

## If adopted

- **What gets built:** for the method, a small step that scores a changed skill against its old text on a few fixed tasks and files the result beside the change. For the product, an account, one public repo connected, and the skill repackaged in Tessl's format.
- **Dollars:** $0 added for the method, using the subscription's allowance. $100 a month for Tessl with a choice of model, plus any extra credits.
- **Your hours:** none for the method. For Tessl, the sign-up, the GitHub connection and a yes to the price.
- **Proof of done:** a skill change known to be good scores better than its old text, one known to be bad scores worse, and the result repeats.

All *Assumed*, except the price (*Published*).

## Test run, if we do one

- **Test problem:** can a small with-and-without test tell a helpful skill change from a harmless or harmful one?
- **Input:** one skill from the public agent-library with a real past fix, its text before and after that fix, and three to five tasks taken from the mistake it fixed. Answers are written only, with nothing changed in live systems.
- **Variants:** no skill, old text, new text, and new text with one deliberate fault; at least three runs each, marked by a separate grader that does not know which is which. If Skill Creator loads in that session, run the same tasks through it.
- **Questions only a test can settle:** whether the scores separate the versions; how many runs that takes; how much allowance one test uses; whether Skill Creator already does the job.
- **Run place:** the chat workspace.

## Sources

- Talk transcript: "Harness Engineering: How to Build a Software Factory — Dru Knox, Tessl", https://www.youtube.com/watch?v=X6l4lpA0_NY
- https://tessl.io/ · https://tessl.io/pricing · https://docs.tessl.io/
- https://docs.tessl.io/automations/overview · https://docs.tessl.io/automations/learn-from-past-work · https://docs.tessl.io/tutorials/automating-repetitive-tasks
- https://docs.tessl.io/introduction-to-tessl/improve-your-first-skill · https://docs.tessl.io/improving-your-skills/evaluate-skill-quality-using-scenarios (read in part)
- https://docs.tessl.io/administrators/what-data-reaches-tessl
- https://tessl.io/blog/the-engineering-loops-that-make-a-software-factory-trustworthy (Dru Knox, 2026-12-15)
- https://rywalker.com/research/tessl (2026-06-11; its "no public pricing" is out of date)
- https://codex.danielvaughan.com/2026/04/08/tessl-skill-evaluation-framework/ (2026-04-08)
- agent-library `lab/README.md`, `lab/speed-run.md`, `tests/fixed-set.md`, `skills/step-in-scorer/SKILL.md`, the `agent-enablement` brief and report, and the shelf rows named above; cbrain `docs/advisor/stack-briefing.md` (generated 2026-12-28), `concepts/harness-map.md`

All read 2026-12-30.
