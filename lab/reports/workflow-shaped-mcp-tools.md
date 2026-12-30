---
title: "Connections That Do a Whole Job in One Call - Workflow-Shaped MCP Tools"
type: rd-report
brief: workflow-shaped-mcp-tools
reviewed: 2026-12-30
test_date: 2026-12-30
test_completed: 2026-12-30
status: draft
tools: [workflow-shaped-mcp-tools]
report_url: ""
clips: []
clips_home: "Scripts and results in the project files folder, lab-outputs/workflow-shaped-mcp-tools/test-files.md; not in this repo"
draft: true
---
# Connections That Do a Whole Job in One Call

## Workflow-shaped MCP tools · official TypeScript library 2.6.0 · local stand-in server

**Test problem:** Study whether one "save these files and read them back" tool does a filing job in fewer calls and less text than today's small tools, and whether it recovers cleanly when a step fails.

**Test date:** 2026-12-30

**Test completion date:** 2026-12-30

**Rev history:**

0.  **2026-12-30** First report, unattended (night run)

**Report status:** Draft

Evidence key: Tested (we ran it and measured it), Published (from the maker's own documentation or our own code), Assumed (our judgment, not yet checked). The use case and the verdict are Claude's own, so both are Inferred.

## 01 Tech description

**MCP** (Model Context Protocol) is the open standard Claude's connectors use to reach outside tools. An **MCP server** is the small service on the other end, and each thing it can do is a **tool** (Published). A **workflow-shaped tool** does a common multi-step job in one call and sits beside the small tools (Published). It is a design practice, not a product. Neon, a database company, publishes a worked example, `@neon/tools`, launched 2026-09-03 (Published, date carried from the brief).

### How it runs

- **Where:** inside a server whose code we control. The test ran one in the cloud workspace (Tested).
- **Subscription cost:** none; it is a way of writing tools (Published).
- **Cost to run:** $0 in the test (Tested); $0 beyond existing hosting once deployed (Assumed).
- **How Claude controls it:** an ordinary tool call, no screen. A script made the calls here, not a model (Tested).
- **Needs:** Node and the official MCP library, 2.6.0, Apache-2.0 (Tested: npm registry). GitHub offers the pieces for one commit holding several files: create a tree, commit it, then move the branch (Published).
- **Licence:** company use allowed. `@neon/tools` is still 4.0.2, Apache-2.0 (Tested: npm registry); Neon's server repository is MIT (Published, re-read today).

## 02 Findings

On a stand-in server, one whole-job tool saved and checked two made-up files in **1 call instead of 4**, with one commit instead of two and identical files at the end (Tested). Total text passed (tool descriptions, requests and results) fell from 35,982 to 20,707 bytes, 42% less (Tested). Almost all of that came from one choice: the server checks the saved file itself and reports "saved" instead of sending the whole file back. When the same tool also returned the text, it used 53,665 bytes, more than the small tools, because the test server sent the result in two forms (Tested). The saving also disappears on tiny files: with 343 bytes of files, the extra tool description made the whole-job route 17% larger (Tested). Recovery worked in all four planned failures: the tool said what landed, or the connection dropped and a rerun sorted it out, and every rerun finished with no duplicate files or commits (Tested). That came from checks written into the tool, not from the shape itself. Still open is the model's half: whether Claude picks this tool without being told, and real token use. Route to adopt: add one tool like this to a copy of the GitHub server and run the same job with a model. Verdict: **Shelf** (Inferred).

**1 call, not 4** for two files in one repository; **1, not 6** for three files in two (Tested)

**42% less text** with a 14 KB and a 2 KB file; **17% more** with 343 bytes of files (Tested)

**4 of 4** planned failures finished on one rerun, with no duplicates (Tested)

### Inputs the workflow must supply

- The full text of each file, its repository and path, and one commit message.
- For a file that already exists, its current version id (sha), so an older copy cannot overwrite newer work.

### Harness the Total Harness project needs to build

- A `save_files` tool on the GitHub server, with every existing tool kept: one commit per repository, a read-back check on the server, a state for each file, and a skip when the same content is already there.
- A setting to return the text, off by default.
- One line in each filing skill naming the new tool (Assumed).

## 03 Experiment parameters

We ran one filing job through three shapes of the same local server and counted what passed between client and server, then broke the job on purpose and ran it again.

**Test input:** a made-up 14,050-byte report and a 2,046-byte shelf row; for the two-repository job, also a 30-byte queue entry. Practice repositories were created fresh for each run.

**The test:** (A) today's three small file tools, with names, descriptions and inputs copied from the stack's own GitHub server; (B) the same three plus `save_files`; (C) one merged tool with an action choice. Then planned failures, each followed by the identical request again. A fixed script chose every call.

**Capabilities tested:** saving and reading back several files in one call, two repositories in one job, partial failure, rerun, a lost connection, and refusing to overwrite a different file.

**Capabilities not tested:** whether a model picks the tool unprompted, and real token use (no AI calls were made); the live GitHub service and its limits (no live connector touched); editing existing files in the same job; which chains really repeat in our run history (not read); starting a workflow and getting its run number (needs a workflow run).

**Output:** text results.

**Settings:** text-only read-back report by default; a second variant also returned the file text.

**Machines and versions:** cloud workspace, Node 22.24.0, git 2.43.0, `@modelcontextprotocol/server` and `client` 2.6.0.

**What we measured:** calls, bytes of tool descriptions, requests and results, commits, files present, and whether saved files matched the input exactly. Bytes are a rough guide to tokens, not a count of them. Descriptions were counted for the tools in the test only, not the real server's 23.

**Side checks:** smaller file sizes, to find where the saving stops; four runs gave the same results apart from times and commit ids (Tested).

**Saved test files:** project files folder, `lab-outputs/workflow-shaped-mcp-tools/test-files.md`.

## 04 Results by test environment

### Today's small tools

Three tools, copied definitions · **Verdict: baseline**

- **Time:** 0.15 s on local files; says nothing about GitHub's speed (Tested)
- **Calls:** 4 for two files; 6 for three files in two repositories (Tested)
- **Text passed:** 35,982 bytes: 1,965 descriptions, 16,808 requests, 17,209 results (Tested)
- **Cost:** $0 (Tested)
- **Quality:** both files exact, two commits (Tested). When the second file was refused, the first stayed saved on its own. Running the same steps again gave an error on the first file, because it now existed, and saved the second. No duplicates, but someone must read that error correctly (Tested on the stand-in).
- **Verdict note:** works, with the model left to piece together what landed.

### Small tools plus one whole-job tool

`save_files` beside the same three · **Verdict: Shelf**

- **Time:** 0.13 s on local files (Tested)
- **Calls:** 1 for either job (Tested)
- **Text passed:** 20,707 bytes: 3,501 descriptions, 16,524 requests, 682 results. With the text also returned: 53,665 (Tested)
- **Cost:** $0 (Tested)
- **Quality:** both files exact, one commit (Tested).
- **Second file refused:** nothing landed; the result named the refused file. Rerun: both saved, one commit (Tested).
- **Second repository refused:** the result named the two files saved and the one refused. Rerun: two "already there", one saved (Tested).
- **Read-back failed after saving:** the result said "saved, not checked". Rerun: both "already there", no new commit (Tested).
- **Server killed after saving:** the client saw only "Connection closed", so nothing named what landed. Rerun: both "already there", no new commit (Tested).
- **Different file already in place:** refused, nothing changed (Tested).
- **Verdict note:** the server half holds up; the model half is untested.

### One merged tool with an action choice

`repo_file` with read, save and replace · **Verdict: Shelf**

- **Time:** 0.15 s on local files (Tested)
- **Calls:** 4 and 6, the same as the small tools (Tested)
- **Text passed:** 34,803 bytes, 3% less than the small tools; descriptions fell to 758 bytes (Tested)
- **Cost:** $0 (Tested)
- **Quality:** both files exact, two commits (Tested). Failures were not run; it saves one file at a time, as the small tools do.
- **Verdict note:** trims descriptions, not steps. Little gain where the chat app already loads descriptions on demand (Assumed).

No comparison image: the outputs are text.

## 05 Use cases

### Now

- Nothing running. First candidate: the night run's own filing, which saves a report and a shelf row in one repository and a queue entry in another (Assumed; the same shape was Tested on made-up files).

### Later

- A night helper that holds only this one tool and files its own result (Assumed; needs proof that a helper can be limited to one tool).
- Starting a workflow and returning its run number, as a fix to the existing tool (Assumed).

### Cannot

- Make one commit across two repositories. The job can stop between them; it can only say so and finish on a rerun (Tested).
- Report what landed when the connection drops. Only a rerun or a look at the repository can tell (Tested).
- Replace steps that need judgment in between (Assumed).
- Count on code mode, where Claude chains tools in a script, for scheduled runs. It is still experimental, off by default and limited to an interactive terminal session (Published, re-read today).

## 06 Requirements check

| Speed run | Answer | Path |
|---|---|---|
| arch-renders | **Not this tool's job** | It files results; it makes no renders (Assumed). |
| family-arcade | **Not this tool's job** | Filing could get shorter; no requirement depends on it (Assumed). |
| game-dev | **Not this tool's job** | Same (Assumed). |
| maker-build | **Not this tool's job** | Same (Assumed). |
| revit-model-states | **Not this tool's job** | Same (Assumed). |

## 07 Risks and cover

- **The safety is in the details, not the shape.** A whole-job tool without the "already there" check or per-file states could hide a half-finished job (Assumed). Cover: keep the four planned failures as the tool's standing test.
- **"Saved" is the server's word.** The model no longer sees the file come back. Cover: the server compares the saved text with what was sent, as the test tool did (Tested), and returns the text on request.
- **Returning text twice.** Sending results as both plain text and structured data doubled them here (Tested). Cover: keep returned text off by default.
- **The live service may behave differently.** The stand-in used local git, not GitHub. Cover: repeat the failures against a practice repository before any skill points at the tool (Assumed).
- **One approval covers several writes.** Cover: never bundle a delete (Assumed).

## 08 If adopted

- **What gets built:** `save_files` on a copy of the GitHub server, then on the real one, with the old tools unchanged; then the filing skills name it.
- **Dollars:** $0 beyond existing hosting (Assumed).
- **Your hours:** none expected; possibly a few minutes to refresh the connector (Assumed).
- **Proof of done:** in a run with a model that is not told about the tool, it picks `save_files`, the files match, real token use is lower than with the small tools, and a planned failure finishes on a rerun with no duplicates.

## 09 Sources

- Discovery Brief: Connections That Do a Whole Job in One Call - Workflow-Shaped MCP Tools (workflow-shaped-mcp-tools), 2026-12-30.
- https://ts.sdk.modelcontextprotocol.io/v2/servers/tools · https://ts.sdk.modelcontextprotocol.io/v2/serving/stdio (read 2026-12-30: how to write and serve the test tools)
- https://docs.github.com/en/rest/git/trees · https://docs.github.com/en/rest/repos/contents (read 2026-12-30: several files in one commit; the version id needed to update a file)
- https://code.claude.com/docs/en/code-mode (re-read 2026-12-30)
- https://www.anthropic.com/engineering/writing-tools-for-agents (re-read 2026-12-30: tools can handle frequently chained steps in one call)
- https://github.com/neondatabase/mcp-server-neon (re-read 2026-12-30: licence)
- npm registry: `@neon/tools`, `@modelcontextprotocol/server` (2026-12-30)
- The stack's GitHub server code, read 2026-12-30: 23 tools, and the three definitions copied.
- The video, and the Amplitude and Doriku write-ups: carried from the brief, not re-read.
- Not tested, and why: model choice and real tokens, because no AI calls were made; the live service, because no live connector may be touched unattended. See section 03.
- Test files: project files folder, `lab-outputs/workflow-shaped-mcp-tools/test-files.md`.
