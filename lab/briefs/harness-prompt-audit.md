---
title: "Clearing Out Instructions the Model Has Outgrown - Claude's prompt-audit and harness-audit"
type: discovery-brief
mode: unattended
discovered: 2026-12-17
tools: [harness-prompt-audit]
brief_url: ""
draft: false
---

# Clearing Out Instructions the Model Has Outgrown - Claude's prompt-audit and harness-audit

Discovery Brief · 2026-12-17 · unattended first look

Judged for one kind of work: keeping the harness's own skills, rules and unattended runs fitted to the model that runs them today. From a ClaudeDevs X post of 2026-12-08 and the Anthropic article it links, "Unhobbling agent harnesses" by Lance Martin.

Evidence marks: **Published** = from the maker's pages, another source or our own files, read today. **Assumed** = our judgment. **Inferred** = Claude's own answer to a use-case question, given unattended. Nothing here is Tested.

## What it is

A harness is everything around the model: its instructions, tools, helpers, checks and limits. Much of it was added to cover something an older model did badly. Anthropic's point is that newer models no longer need many of those patches, and the leftovers cost money without improving the work. *Published.*

Two commands look for the leftovers. Both are part of Anthropic's `claude-api` skill, a set of written instructions that comes with Claude Code. *Published.*

- **prompt-audit** reads the words: prompts, skills, rule files and tool descriptions. It looks for text written for older models, files or commands that no longer exist, and instructions that contradict each other. Typed as `/doctor prompt-audit` for Claude Code's own instruction files, or `/claude-api prompt-audit` for a custom agent.
- **harness-audit** reads the code around the model: the loop, limits, tools, helpers and review steps. Typed as `/claude-api harness-audit`.

Both return a report, with file, line, reason and confidence for each finding, plus proposed edits. Neither changes a file unless asked, and neither runs your code. *Published.*

**The patterns they look for, with Anthropic's own figures** (*Published*; all from its "toy" support-desk test on Claude Opus 5.5):

| Leftover | What it did in the test |
|---|---|
| "Check it again" instructions | about 23% more cost, no better result |
| A reviewer on every step | about 89% more cost, no more accurate |
| Work that must go to a specialist helper | about 55% more cost than leaving the helper optional |
| "Be extra careful" style pressure | about 11% more cost |
| A work budget shown to the model that is too small | 41% of the late tickets solved, against 100% with a larger budget |

Anthropic also names written-out reasoning, fixed step lists, narrow single-use tools, and time limits the model cannot see. It planted eight of these patterns one at a time, and the audits cut cost by about 23% on average. It calls that result illustrative, because it planted the patterns itself. *Published.*

## Verdict by tool

| Tool | Verdict | Come back when |
|---|---|---|
| prompt-audit and harness-audit (one skill) | Shelf | test run: prompt-audit's public guide followed on a full-history clone, on three of the harness's own skills, proposals only, each marked right or wrong by hand; then harness-audit on one part that calls Claude from code |

Not Never. It comes with Claude Code, has been run with no screen, and only proposes. *Published.*

## Where it fits

**Harness:** s04 (plan pieces: how work is split and instructed), s07 (check: which checks earn their cost), s10 (iterate alone: unattended runs carry these instructions every night), s11 (deliver: the skill is updated). Blocks: b06 (planner, builder, checker), b15 (health check), b16 (one skill per tool pack), b17 (rubric per domain). *Assumed.*

**Stack parts, by id** (*Assumed*):
- **prompt-audit would read:** agent-library and chat-protocol, which hold the instructions behind overnight-runner, night-builds, checker, build-chats and da-chats. It could also read the tool descriptions in cbrain-mcp, project-state-mcp and github-mcp.
- **harness-audit would read:** code that calls Claude directly. The stack briefing lists world-graph, email-watcher, email-approval-gate, archivist, cbrain-ui-app and smoke-tests as using the Anthropic API.
- **Would feed:** inspector, which files drafted fixes, and inspector-repairer, which applies them.

It would replace nothing.

**The two commands do not fit equally.** The night run is mostly a written skill, not code that calls the model. By its own rules, harness-audit stops when it finds no code route that calls Claude. prompt-audit is therefore the one to try first. *Published for the rule; Assumed for the fit.*

## What we could use it for

**Now** (Inferred):
- Run prompt-audit over a few of the longest and most used skills and read what it proposes.
- Use its list by hand on one known question: where does the harness order a helper, a second look or a fixed sequence, and does each still earn its place?
- Run it again whenever the default model changes. Anthropic says to re-audit at every model release.

**Later:**
- **A clean-up at each new model (Inferred).** When a new Claude model arrives, prompt-audit lists the outdated or contradictory lines in agent-library and chat-protocol. Each fix is tried alone against the same fixed tasks, and only those that score no worse go to inspector-repairer (b15, b17, s11). Needs: a passed test run, more than today's six tasks, and something that starts it on a release.
- **The missing check for agent-enablement (Inferred).** Scoring one fix at a time, before and after, is the with-and-without check that shelf row waits for. Once it works here, any skill change could use it (agent-library, b16, b17).
- **Finding paid steps that add nothing (Inferred).** harness-audit could read the parts that call Claude from code and pay per use (world-graph, email-watcher, email-approval-gate, archivist) and name repeat checks or limits that newer models may not need. Needs: a first test on one part, and sample tasks for each part before anything is removed.
- **What it should not decide (Inferred).** Neither audit should remove an expert seat, an approval gate or a separate checker on its own word. The stack's own fixed-task run of 2026-12-03 had 14 misses without seats and 0 with them. Test any such cut with the failure it guards against in the task set.

**Cannot:**
- Prove that a change helps. Each report must say it has not measured anything and that every change needs testing. *Published.*
- Know why a rule exists when the file does not say. A rule with no recorded reason is suspect by default. *Published.*
- Read secrets, settings files or connection details. It is told to skip them. *Published.*

**Use-case answers, Inferred** (unattended mode asks no one): (1) Who would use it: the weekly inspection, and a chat after a model change. (2) Which job: finding instructions that are out of date, contradictory or no longer needed. (3) Worth a test run: yes, because it is cheap and changes nothing by itself.

## What we checked

| Fact | Finding | Mark |
|---|---|---|
| Who | Anthropic; article by Lance Martin, 2026-12-08 | Published |
| Age | `/doctor prompt-audit` needs Claude Code 2.1.283 or later, released 2026-09-25. The public skill folder was last changed on 2026-12-04. The date harness-audit was added was not found | Published |
| Price | No separate price found. A run uses the plan's normal allowance. One outside tester measured about $0.75 a run on Opus 5.5 and $0.41 on Sonnet 5.5, at API prices, on a very small project | Published |
| Runs with no screen | Yes for prompt-audit: the same tester ran it nine times from a script. For harness-audit, no example was found | Published |
| Company use and licence | The skill's licence file reads as Apache, which allows company use (opened by Tech Scout, not by the discovery) | Published |
| Availability here | `claude-api` was not in the skill list of the cloud session that wrote this brief. The skill can also be switched off in settings. Both audit guides are public files, so a session can follow the text without the command; not tried | Published (docs and session list) |
| A mismatch | The copy of the main skill file we read lists prompt-audit in its command table but not harness-audit, though harness-audit's own file is in the folder. The copy may have been out of date | Published / Assumed |
| Independent results | One outside test of prompt-audit found. None found for harness-audit | Published |
| Our own files | The night-run skill, not counting its changelog, has none of the capital-letter pressure words the audit looks for (IMPORTANT, MUST, CRITICAL, NEVER, ALWAYS). Its changelog is about a quarter of the file | Published (read today) |
| Reading | 12 pages read, the limit. The two audit files were read in large part, not word for word. Built-in web search tried five times; four worked | — |
| Tech Scout | Seated 2026-12-17: the Later lines, the shelf row's `could_unlock`, and a sharper test run | — |

## What else does this job

- **What the stack does today:** inspector walks weekly, comparing lessons, failed plans and corrections with the written rules, and drafts fixes. It starts from things that went wrong. It does not ask whether a working rule is still needed. *Published (our inspector skill) / Assumed.*
- **`claude-dreaming` (shelf):** a hand-built pass over the public skill files found 16 possible repeats across skills, 9 of them real. It finds duplicates, not instructions a newer model has outgrown. *Published (our shelf).*
- **`agent-enablement` (shelf):** turns each mistake into a better shared rule, so rules pile up. This is the opposite force: it asks which rules can go. *Published (our shelf) / Assumed.*
- **`agent-usage-habits` (shelf):** also saves weekly allowance, by changing when and how runs start, not what they are told. *Published (our shelf) / Assumed.*
- **Plain `/doctor`:** Claude Code's general checkup covers unused skills, connectors and slow start-up steps. Addy Osmani describes running it every few weeks, reviewing memory separately and testing what happens when a skill is removed. *Published.*

## What others are building with it

One finding. Other search results were how-to articles, or different tools with similar names.

- **bestagent.dev** (author "nvwalj", https://bestagent.dev/claude-code-prompt-audit-tested-2026/, 2026-10-04, updated 2026-10-07) joined prompt-audit to a script and a small project with nine planted problems and six correct instructions. They report the results, costs and method. Opus 5.5 and Sonnet 5.5 found all nine in every run; Haiku 4.5 found five to seven; the newer Haiku 5.5 found all nine. No files changed. On the site's own instruction file it listed nine findings: three were confirmed as real problems and the rest were judgment calls. They did not test whether acting on the findings improves the work. *Published.*

## Requirements check

arch-renders, family-arcade, game-dev, maker-build and revit-model-states: **not this tool's job**. It improves the instructions behind all of them and serves no step of any one. *Assumed.*

## Risks and cover

- **It could cut the record of why.** prompt-audit can treat dates, incident numbers and past-tense history inside a skill as clutter, though its keep list protects reasons and safety checks. Our skills keep changelogs and decision numbers on purpose, and an earlier lab report used those numbers to check that corrections had landed. Cover: tell the audit that changelogs and decision references stay. *Published for both facts; Assumed for the cover.*
- **It could argue against checks the harness chose.** Both audits question fixed helper roles and required delegation. The night run seats experts on every build by rule. Both audits keep safety checks and checks against written criteria, and prompt-audit only flags, never edits, a conflict that touches an approval gate. Cover: read any proposal about a seat or a gate as a question, not a fix. *Published / Assumed.*
- **A cheaper run can be a worse one.** Anthropic warns that a small sample can show the saving and miss the loss. Cover: change one thing at a time, and put the failure a check was written for into the test before removing that check. *Published.*
- **The main figures come from the maker's own small test.** Cover: use them to choose where to look, not to predict savings. *Published / Assumed.*
- **A weaker model gives a weaker audit.** Haiku 4.5 missed two commands that do not exist in every run. Cover: run it on Opus or Sonnet. *Published.*

## If adopted

- **What gets built:** a short "what must stay" note for the audit (changelogs, decision references, approval gates, expert seats), and a step that runs prompt-audit when the default model changes and files accepted proposals as inspector items. Each accepted change is then replayed on the harness's fixed set of test tasks before and after.
- **Dollars:** $0 beyond the plan's normal allowance. The instructions for one audit alone run to 76,000 to 96,000 characters, so it suits an occasional job, not a nightly one.
- **Hours from the owner:** none for wording fixes. A few minutes if a proposal touches a standing rule or a gate.
- **Proof of done:** one audit's accepted changes are in place, the fixed set scores no worse, and the changed skill costs less or reads shorter.

Character counts are Published (files read today); the rest is *Assumed.*

## Test run, if we do one

- **Test problem:** on the harness's own skills, how many of prompt-audit's proposals are right?
- **Input:** a full-history clone (the audit reads each line's age from git) with night-run, stack-repairer and video-reader, the skills the fixed set of test tasks already covers, plus two or three planted faults such as a missing file and a contradiction. Proposals only; the real files are not touched.
- **Variants:** with and without the "what must stay" note; Opus against Sonnet; the command against a plain request to find outdated instructions. A smaller second test: harness-audit on one part that calls the Anthropic API.
- **Questions only a test can settle:** whether the skill is available in a cloud session; what share of proposals is right; whether it tries to remove changelogs, seats or gates; how much allowance one run uses on files this long.
- **Run place:** the chat workspace.

## Sources

- The shared X post and linked article, saved copy (ClaudeDevs, 2026-12-08)
- https://claude.dev/blog/unhobbling-agent-harnesses/ (2026-12-08)
- https://github.com/anthropics/skills/tree/main/skills/claude-api · its `shared` folder · `SKILL.md`, `shared/harness-audit.md` and `shared/prompt-audit.md` · its commit history · the repo's issue search for both commands (12 results, titles not shown, none opened)
- https://code.claude.com/docs/en/memory ("Audit your instruction files")
- https://bestagent.dev/claude-code-prompt-audit-tested-2026/ (2026-10-04)
- https://addyosmani.com/blog/audit-your-agent-files/ (2026-08-27)
- https://www.infoq.com/news/2026/12/anthropic-agent-harnesses/ (2026-12-10; repeats the maker's figures)
- cbrain `docs/advisor/stack-briefing.md` (generated 2026-12-16), `concepts/harness-map.md`; agent-library `AGENT.md`, `lab/README.md`, `lab/speed-run.md`, `skills/night-run/SKILL.md`, `skills/inspector/SKILL.md`, `lab/reports/fixing-the-system-agent-enablement.md`, shelf rows `claude-dreaming`, `agent-enablement`, `agent-usage-habits`

All read 2026-12-17.
