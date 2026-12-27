---
title: "Rules and Long Jobs Delivered by the Stack's Own Connections - MCP 2026-07-28 (Skills over MCP and Tasks)"
type: rd-report
brief: mcp-skills-and-tasks
reviewed: 2026-12-27
test_date: 2026-12-27
test_completed: 2026-12-27
status: draft
tools: [mcp-skills-and-tasks]
report_url: ""
clips: []
clips_home: "Scripts and results in the project files folder, lab-outputs/served-rules-and-long-jobs-mcp/test-files.md; not in this repo"
draft: true
---
# Rules and Long Jobs Delivered by the Stack's Own Connections

## MCP 2026-07-28 with Skills over MCP and Tasks · official TypeScript library 2.6.0

**Test problem:** Study whether one small server on the 2026-07-28 version of MCP can deliver a skill and carry a three-minute job that stops to ask a question, while an older client still works, using only free libraries in the cloud workspace.

**Test date:** 2026-12-27

**Test completion date:** 2026-12-27

**Rev history:**

0.  **2026-12-27** First report, unattended (night run)

**Report status:** Draft

Evidence key: Tested (we ran it and measured it), Published (from the maker's own documentation), Assumed (our judgment, not yet checked). The use case and the verdict are Claude's own, so both are Inferred.

## 01 Tech description

**MCP** (Model Context Protocol) is the open standard Claude's connectors use to reach outside tools; an **MCP server** is the small service on the other end (Published). In the 2026-07-28 version each request stands alone, with no opening handshake (Published). Two extensions sit on top. **Skills over MCP** lets a server hand Claude skills, meaning written instructions plus supporting files, beside its tools; every file carries a checksum that Claude checks before use (Published). **Tasks** lets a server answer a call with a job number, which Claude follows until the result is ready; a job can stop partway to ask a question (Published). In Claude, Tasks became generally available on 2026-11-24 and Skills over MCP on 2026-12-18 (Published, re-read today).

### How it runs

- **Where:** the server runs wherever the stack's own servers run. For Claude chats it must be reachable over the web as a connector; Claude Code can also use a local one (Published).
- **Subscription cost:** none for the standard or library. Skills are on by default for Pro, Max and Ultra; Team and Enterprise are off until 2027-01-21 unless switched on (Published, re-read today).
- **Cost to run:** $0 in the test (Tested); $0 beyond existing hosting once deployed (Assumed).
- **How Claude controls it:** plain code and a command line, no screen (Tested). Adding the connector is the owner's click (Published).
- **Needs:** Node and the library, version 2.5.0 or later for skills in Claude (Published). For Tasks on hosting that starts fresh for each request, a store of our own for job state (Published).
- **Licence:** Apache-2.0, company use allowed; 2.6.0 is still the newest release (Tested: npm registry).

## 02 Findings

The server side works. One small server delivered a skill and its 16.8 KB rules file with every checksum matching, and an independent checker, the maker's own MCP Inspector, passed it with no errors (Tested). A three-minute job returned its number in 8 ms, survived the server being killed and restarted and the client being replaced, stopped at the halfway point to ask a question, took the answer and finished (Tested). That worked because the job's state sat in a file outside the server; the library's built-in store is memory only (Tested / Published). An older client on the same address listed and called both tools, and Claude Code 2.1.358 connected on the new version (Tested). The main obstacle is on our side: of the library's 57 skill files, 52 would be left out with only a warning in the server's log, because their headers lack a name and description or do not parse. A mechanical rewrite of the headers got all 57 through (Tested). What stays open is Claude's half: whether it loads a served skill unprompted at the right moment, and whether a job's result comes back into a chat by itself. Both need a deployed copy added as a connector. Route to adopt: put a separate copy of one server on the new version, serve one skill made from the library, and keep job state in the database. Verdict: **Shelf** (Inferred).

**5 of 57** library skills can be served as written; **57 of 57** after a header rewrite (Tested)

**8 ms** to hand back a job number for a 180-second job, which then finished across a server restart (Tested)

**1 address** served the new version and a 2025-11-25 client at the same time (Tested)

### Inputs the workflow must supply

- One skill with a header of `name` (same as its folder) and a one-line `description` saying when to use it.
- A database table for job state: job number, status, open question, answer, result.
- For each long tool, the plain answer to give a client that cannot follow jobs.

### Harness the Total Harness project needs to build

- A step that makes the served copy from the library, rewrites the header, and fails loudly when a skill is left out (the library's `strict` setting does this) (Published / Assumed).
- A separate deployed copy of project-state-mcp on library 2.6.0, answering older clients too.
- A job-state store in the database with the library's four calls: create, get, update, cancel.

## 03 Experiment parameters

We built one server with one skill, one quick tool and one long-job tool, then compared how a new client, an older client, an independent checker and Claude Code's connection check each saw it.

**Test input:** the library's own public check-in rule, wrapped as a skill; a made-up job of 180 seconds with one yes-or-no question at the halfway point.

**The test:** (A) list and read the skill, then change a file behind the server's back; (B) start the job, make another call while it runs, kill the server, restart it, connect a new client, answer the question, collect the result, and cancel a second job; (C) the same address from the older library; (D) the MCP Inspector's `--verify`; (E) all 57 library skills through the strict loader, before and after a header rewrite; (F) a new client against a stand-in for the stack's hand-written servers; (G) Claude Code's connection check with an empty settings folder and no sign-in.

**Capabilities tested:** skill listing, reading and checksums; jobs, questions, answers, cancelling and restart; older-client support; readiness of our own skills.

**Capabilities not tested:** Claude loading the skill unprompted, and the comparison with rule files or a line of standing instructions (needs a signed-in chat); a job's result returning to a chat or a scheduled run (needs a deployed connector and a sign-in); reading cost in a real chat (same); the stack's real servers (nothing deployed was touched).

**Output:** text results.

**Settings:** job checked once a second; job state in one local file; no sign-in on the local server.

**Machines and versions:** cloud workspace, Node 22.24.0; `@modelcontextprotocol/server` and `client` 2.6.0, `node` 2.1.3; older client `@modelcontextprotocol/sdk` 1.32.3; Inspector 2.21.0; Claude Code 2.1.358.

**What we measured:** pass or fail per step, milliseconds, bytes, skills served and left out.

**Side checks:** Claude's skills and MCP docs, the general-availability notice, the Tasks and Skills pages and the client list, all re-read today; project-state-mcp and cbrain-mcp code still answer as version 2024-11-05 with tools only.

**Saved test files:** project files folder, `lab-outputs/served-rules-and-long-jobs-mcp/test-files.md`.

## 04 Results by test environment

### Skills half, new client and Inspector

Library 2.6.0 · local server · **Verdict: Shelf**

- **Time:** 18 ms to list, 29 ms to read both files; Inspector check 0.42 s (Tested)
- **Cost:** $0 (Tested)
- **Quality:** both files matched their checksums in both checkers. After a file was changed on disk, the server refused to serve it until reloaded (Tested). The skill's entry file was 323 bytes, with the 16,820-byte rules file read only on request (Tested).
- **Verdict note:** sound on the server side; Claude's own loading is untested.

### Tasks half, new client

Library 2.6.0 · job state in a file · **Verdict: Shelf**

- **Time:** 8 ms to return the job number; the 180-second job finished on schedule (Tested)
- **Cost:** $0; about 180 status checks at one a second, so a hosted copy should ask for fewer (Tested / Assumed)
- **Quality:** another call answered in 9 ms while the job ran. After the server was killed and restarted, a new client picked the job up by its number, saw working, question, working, completed, and got the answer back in the result. Cancel worked (Tested). The job here was a timer read from the clock; real work still needs something that keeps running (Tested / Assumed).
- **Verdict note:** the job number and question survive a restart only with our own store.

### Older client on the same address

`@modelcontextprotocol/sdk` 1.32.3 · **Verdict: Shelf**

- **Time:** not timed
- **Cost:** $0 (Tested)
- **Quality:** connected on 2025-11-25, listed both tools and called both. The long tool gave its plain answer, because the test server was written to check first (Tested); without that check the call fails (Published, not tried).
- **Verdict note:** an upgrade need not break current connections.

### Claude Code connection check

2.1.358 · no sign-in · **Verdict: Shelf**

- **Time:** not timed
- **Cost:** $0; no model was called (Tested)
- **Quality:** "Connected", using the 2026-07-28 version. The check asks only for the tool list, so it says nothing about skills (Tested). The outside report that a skill on library 2.4.0 never appeared is not settled here.
- **Verdict note:** needs a signed-in session to see and load the skill.

### The stack as it is today

Library skills and a stand-in for the hand-written servers · **Verdict: Shelf**

- **Time:** not timed
- **Cost:** $0 (Tested)
- **Quality:** 5 of 57 skill files load; 46 lack the name and description pair and 6 have header text the strict reader refuses (Tested). A new client meeting a server of today's kind falls back to the 2024-11-05 version, still gets its tools, and sees no skills or jobs (Tested).
- **Verdict note:** nothing breaks by waiting; both halves need the upgrade.

No comparison image: the outputs are text.

## 05 Use cases

### Now

- Nothing running. First candidate: project-state-mcp carrying its own check-in rule as a served skill (Assumed).

### Later

- A tool that starts a workflow run returns a job number, and the chat picks up the result (Assumed).
- A long scripted job started from a chat parks on a question and resumes on the answer, with its state in the database (parking and resuming Tested on a stand-in job; the rest Assumed).

### Cannot

- Deliver skills to scheduled tasks, `claude -p`, GitHub Actions or the Agent SDK; the night jobs must keep reading files (Published, re-read today).
- Ask a question in a cloud scheduled task; nobody can answer, and the question can cancel the job (Published).
- Load skills in most chats set to Auto in the model picker (Published).
- Use the library's built-in job store on hosting that starts fresh for each request (Published).

## 06 Requirements check

| Speed run | Answer | Path |
|---|---|---|
| arch-renders | **Not this tool's job** | A long render could report back as a job, but it makes no renders (Assumed). |
| family-arcade | **Not this tool's job** | It makes no games (Assumed). |
| game-dev | **Not this tool's job** | Same (Assumed). |
| maker-build | **Not this tool's job** | It carries rules and jobs, not builds (Assumed). |
| revit-model-states | **Not this tool's job** | Same as arch-renders (Assumed). |

## 07 Risks and cover

- **Skills left out quietly.** 52 of 57 would be skipped with only a log warning (Tested). Cover: load with `strict` so a bad header stops the deploy (Published).
- **The library calls these parts experimental.** Its Tasks code and the way extensions attach may change in a minor release (Published). Cover: pin the exact version (Assumed).
- **Anyone with a job number can read or answer it when callers are not told apart.** The library ties jobs to a signed-in caller; a shared secret handled outside it gives none (Published / Assumed). Cover: keep the server's existing secret check in front, and set the caller identity if users ever differ (Assumed).
- **Two copies of the rules.** Cover: generate the served copy, never edit it by hand (Assumed).
- **A connection every chat depends on.** Cover: a separate copy first; older clients keep working on the new one (Tested on the stand-in; Assumed for the real server).

## 08 If adopted

- **What gets built:** a separate copy of project-state-mcp on library 2.6.0 with one served skill; then one long tool answering as a job, with its state in the database.
- **Dollars:** $0 beyond existing hosting (Assumed).
- **Your hours:** about 15 minutes to add the connector and approve the skill if asked (Assumed).
- **Proof of done:** a new chat told nothing about the rules loads the skill and checks in correctly; a three-minute job reports back unprompted; an older client still lists every tool.

## 09 Sources

- Discovery Brief: Rules and Long Jobs Delivered by the Stack's Own Connections - MCP's 2026 Version (mcp-skills-and-tasks), 2026-12-26.
- https://claude.com/docs/connectors/building/skills.md · https://code.claude.com/docs/en/mcp (re-read 2026-12-27: where skills and tasks work, limits, questions)
- https://claude.com/changelog/skills-from-mcp-servers-are-generally-available · https://claude.com/resources/articles/skills-over-mcp-tasks-and-more (read 2026-12-27)
- https://modelcontextprotocol.io/extensions/skills/overview.md · https://modelcontextprotocol.io/extensions/tasks/overview.md · https://modelcontextprotocol.io/extensions/client-matrix.md (re-read 2026-12-27; the client list has no Tasks column)
- https://ts.sdk.modelcontextprotocol.io/v2/servers/skills and the library's `docs/servers/tasks.md` and `docs/clients/tasks.md` (read 2026-12-27)
- npm registry and installed packages: `@modelcontextprotocol/server`, `client`, `node`, `sdk`, `inspector` (2026-12-27)
- project-state-mcp and cbrain-mcp server code; agent-library `skills/` and `references/thread-checkin.md` (read 2026-12-27)
- The talk and the outside AgentsRoom write-up: carried from the brief, not re-read.
- Not tested, and why: anything inside a real Claude chat or scheduled run, because it needs a deployed connector and a sign-in, neither allowed unattended; see section 03.
- Test files: project files folder, `lab-outputs/served-rules-and-long-jobs-mcp/test-files.md`.
