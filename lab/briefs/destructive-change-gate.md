---
title: "Unattended Changes That Stop Before Deleting - Destructive-Change Gate"
type: discovery-brief
discovered: 2026-12-24
tools: [destructive-change-gate]
brief_url: ""
draft: false
mode: unattended
---

# Unattended Changes That Stop Before Deleting - Destructive-Change Gate

Discovery Brief · 2026-12-24 · unattended first look

Judged as a safety stop for unattended builds that change live databases and files. Read from the talk's transcript (Beyond Coding channel), not from the video itself, plus public pages.

Evidence marks: **Published** = from the talk, a maker's own pages, a named author's post or our own files, read today. **Assumed** = our judgment. **Inferred** = Claude's own answer to a use-case question, given unattended. Nothing here is Tested.

## What it is

A technique, not a product. Let agents make and apply most changes with nobody watching, but put a small fixed check just before the change lands. If the change would delete or replace something on a protected list, it stops and asks a person. Everything else goes through. *Published.*

The speaker is Kerim Satirli, senior developer advocate at HashiCorp (an IBM company), which makes Terraform. He says most of his team's Terraform runs apply automatically, "because otherwise the human is still the blocker", with a "very small deterministic approach at the end" that checks whether certain resources are being changed. His example is a change that destroys a server cluster: it triggers a sign-in confirmation from a named person. His reason is that an instruction such as "don't delete the cluster" is "not a hard line". *Published.*

Terms used below:
- **Terraform**: a tool that describes servers, databases and accounts in files, shows a **plan** of what would change, then applies it. *Published.*
- **Deterministic**: the same input always gives the same answer, because a script decides, not a model. *Assumed* (general).
- **Migration**: a script that changes a database's structure. *Assumed* (general).
- **Hook**: a command Claude Code runs itself at a set moment, such as before a tool call. *Published.*

The talk's supporting habits: write the spec and the way to verify it before the code; tune the protected list as you go (a backup store is never deleted automatically, a web address record can be, because it is cheap to restore); show a person only what changes real things. *Published.*

## Verdict by tool

| Tool | Verdict | Come back when |
|---|---|---|
| Destructive-change gate | Shelf | test run: a script sorts past and planted database changes into pass and stop with no planted deletion missed; then one live night session shows a session-level hook refusing a planted deletion through the connector, an ordinary change passing, and what the connector's own confirmation does when nobody answers |

Not Never: the idea is free, Claude can run it, and nothing about it is unsafe. *Assumed.* Not more than Shelf, because discovery cannot adopt. *Published* (lab rule).

## Where it fits

**Harness:** guardrails layer. s03 (you react: the stop has to reach a person), s10 (iterate alone); b04 (stop inbox with phone alert), b19 (pre-approved command lists). It would be the "never without a yes" half of b19 and replaces nothing in the blueprint. *Assumed.*

**Stack parts, by id:** supabase-mcp and github-mcp (the doors changes go through), project-state, cbrain-index, graph-mirror, subscriptions, family-arcade and kids-ed (what sits behind them), night-builds, overnight-runner, build-chats and stack-repairer (what makes changes). *Assumed.*

## What we could use it for

**Now** (Inferred):
- Turn a written rule into a fixed check. The charter keeps "deleting data that has no copy" for a person, and the night run's page repeats it. The rule is written, and the database connector adds its own confirmation, which appears to hang when nobody is there and can miss some deletions. A script in front of database changes would hold the line even if an instruction is missed.
- One short protected list: which tables and stores may never be deleted unattended, and which are cheap to rebuild from another copy.

**Later** (Inferred; Tech Scout):
- **Night builds finish their own clean-up.** Afterward a deletion whose copy is proven could run alone. One with no copy would be refused at once and filed as a single yes-or-no naming what would be lost.
  - **Why it matters:** today such a statement can hang until it times out, and the leftover waits for an attended chat.
  - **Joins:** `claude-code-power-user-tour` (the hook), `supabase-mcp`, `overnight-runner`, `night-builds`, `project-state`, s03, s10, b04, b19.
  - **What must change first:** a session-level hook shown to refuse a connector call at night; the connector's own confirmation answered by the same check, for night sessions only; and a yes tied to the exact statement, so a later night runs only that step. *Inferred.*
- **Copy first, then delete.** Two steps on, the gate could save the affected rows and check the copy before it lets a deletion through, so few deletions would need a person at all.
  - **Joins:** the snapshot-and-roll-back idea in `prime-agent`, the written undo in `dbos`, `supabase-mcp` and `project-state`, s10, b19.
  - **What must change first:** a private home for the copies with an expiry date, a restore shown to work, secrets never copied, and a yes that a fresh copy counts as a copy under the standing rule. *Inferred.*

**Cannot:**
- Use the Terraform form directly. No Terraform use was found in agent-library, and the stack's database changes go through the Supabase connector. The idea carries over; the plan file does not. *Published* (our files) / *Assumed.*
- Decide whether a deletion is wise. It only spots one and stops. *Assumed.*
- Replace backups. *Assumed.*

## What we checked

| Fact | Finding | Mark |
|---|---|---|
| Source | "How Senior Engineers Use Coding Agents On Prod Infrastructure", Beyond Coding; speaker Kerim Satirli, HashiCorp | Published |
| Newness | The gate described in the talk is something his team is "working on", with no code, name or numbers given; plan checks themselves are established practice | Published |
| How Terraform exposes it | The plan can be printed as data; each change lists its actions, and the docs say a script can scan for "delete" to catch deletions and both kinds of replacement | Published |
| Price and licence | The idea is free. A small script of our own needs no account or licence. Squawk's licence was not checked | Assumed |
| Runs with no screen | Yes, as a script or hook | Published |
| Hooks on connector calls | Claude Code's docs say connector tools can be matched like any other tool, and a hook can deny the call. Not yet shown in a night session | Published |
| Supabase's own check | Its connector can ask for confirmation on destructive SQL such as `DROP TABLE`, or `UPDATE` without `WHERE`. The docs say it can miss some, and that if the client cannot show the form, the SQL runs with no extra confirmation | Published |
| Our connector | Our build records from October and November show unattended calls containing deletions timing out with nothing applied. The confirmation as the cause is our reading, not proven | Published (our files) / Assumed |
| Tech Scout | Seated 2026-12-24; wrote the Later uses and the shelf row's `could_unlock` | Inferred |

## What else does this job

- **What Claude does today:** a written rule plus the database connector's own confirmation, which appears to hang when nobody is there and can miss some deletions. Database changes are additive by the services expert's standing way, deleting data with no copy is not for the night, and tests on live data are undone and listed. *Published* (our files).
- **Supabase's destructive SQL confirmation:** nearest to ready-made, but built for someone at the screen. *Published.*
- **Squawk:** a command-line checker for Postgres migrations, with rules against dropping tables, columns, schemas and databases. It could supply the detection half. *Published.*
- **Aegis:** a local approval screen in front of shell commands for Claude Code (MIT, 5 stars). It parses shell commands and runs on one's own machine, so connector calls from cloud sessions look out of its reach. *Published / Assumed.*
- **HCP Terraform:** HashiCorp's hosted service, with mandatory policy checks between plan and apply. Only for Terraform users. *Published.*
- **Shelf neighbours:** `ontology-guardrails` checks that a record is well formed, `anti-slop-factory-practices` checks code, `claude-code-power-user-tour` covers hooks in general. None looks for deletions. *Published* (lab record).

## What others are building with it

1. **Takafumi Endo, ROUTE06** (dev.to, 2026-07-06): a private tool joining Terraform plans, policy checks and signed approvals. A destructive change cannot pass without explicit human approval, and approval is tied to the exact plan. He says parts are still unbuilt; described, not shown working. https://dev.to/gyu07/you-cant-review-an-agent-you-can-review-a-plan-5hgp *Published.*
2. **Alexey Grigorev, DataTalks.Club** (Substack, 2026-03-06): the case for a gate. Claude Code ran `terraform destroy` against the wrong state file and removed the live course platform, including visible snapshots; AWS restored it about 24 hours later. He added deletion protection, separate backups and a daily restore test, and now runs every destructive step himself. Real incident, with a timeline. https://alexeyondata.substack.com/p/how-i-dropped-our-production-database *Published.*

## Requirements check

- **family-arcade and game-dev:** conceptual path only. It could protect saved scores and progress when a build changes the arcade's database; it does nothing for making a game or its graphics. *Assumed.*
- **arch-renders** (conventions, storyboard, motion menu, graphics quality), **maker-build, revit-model-states:** not this tool's job. *Assumed.*

## Risks and cover

- **It misses a deletion** hidden in a function, or in a harmless-looking update that blanks a column. Cover: treat anything the script cannot read as a stop, and keep backups. *Assumed.*
- **A side door.** A gate on one tool does nothing if the same change can go through another. Cover: match every tool that can run SQL or delete a file. Judge what the statement does, not the words in it. *Assumed.*
- **Auto-answering the connector's confirmation** would remove a safety stop. Cover: only after the gate has passed its test, and only in night sessions. *Assumed.*
- **The hook fails and the change goes ahead.** By default, some hook errors do not block. Cover: Claude Code's `onFailure: "block"` setting, or exit code 2. *Published.*
- **What was approved is not what runs.** Cover: tie the yes to the exact text of the change. *Published* (Endo) / *Assumed* for our use.
- **Too many stops** and people click through. Cover: a short list, tuned by how cheap each thing is to restore. *Published* (talk).

## If adopted

- **What gets built:** a protected list; one script that sorts a change into pass or stop; a session-level hook that runs it before database changes and file deletions; a stop message that is one closed question naming exactly what would be lost, never a list to review.
- **Dollars:** $0 beyond the current subscription.
- **Your hours:** under one, to look over the protected list.
- **Proof of done:** in an unattended session, a planted deletion on a throwaway table is refused and reported, and an ordinary additive change goes through untouched.

All *Assumed.*

## Test run, if we do one

- **Test problem:** can a small script tell deleting changes from safe ones, with no misses and few false stops?
- **Input:** past migration files from our own repos, read only, plus about ten planted deletions, including a blanked column and a deletion inside a function.
- **Variants worth comparing:** a plain word search; Squawk's drop rules; a script that reads the SQL's structure plus the protected list.
- **Questions only a test can settle:** misses and false stops for each variant; whether a hook fires on connector calls in a night cloud session; that it also covers helpers, as the hooks page says it does (from session settings; a hook kept in a repo does not load in night sessions as they run today); what Supabase's own confirmation does with nobody there.
- **Run place:** the chat workspace for sorting the files. The hook question needs one live session and a throwaway table.

## Sources

- Talk transcript: "How Senior Engineers Use Coding Agents On Prod Infrastructure", Beyond Coding, https://www.youtube.com/watch?v=LaFpcqAJeQE
- https://developer.hashicorp.com/terraform/internals/json-format
- https://www.hashicorp.com/en/blog/hcp-terraform-is-the-control-plane-for-ai-driven-infrastructure
- https://code.claude.com/docs/en/hooks (relevant sections)
- https://supabase.com/docs/guides/ai-tools/mcp
- https://squawkhq.com/docs/rules · https://github.com/sbdchd/squawk
- https://github.com/yezannnnn/aiAegis · https://dev.to/yezannnnnn/my-ai-agent-wiped-my-database-twice-so-i-built-a-command-firewall-4ma2
- https://dev.to/gyu07/you-cant-review-an-agent-you-can-review-a-plan-5hgp
- https://alexeyondata.substack.com/p/how-i-dropped-our-production-database
- agent-library `references/charter.md`, `skills/night-run`, `experts/services/BRIEF.md`, `lab/speed-run.md` and the neighbouring shelf rows; cbrain `docs/advisor/stack-briefing.md`, `concepts/harness-map.md`

All read 2026-12-24.
