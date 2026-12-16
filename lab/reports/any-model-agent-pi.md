---
title: "A Small Agent That Runs on Any Model - Pi"
type: rd-report
brief: pi-coding-agent
reviewed: 2026-12-16
test_date: 2026-12-16
test_completed: 2026-12-16
status: draft
tools: [pi-coding-agent]
report_url: ""
clips: []
clips_home: "None kept. The scripts and logs were in the night run's temporary workspace; section 03 describes the test closely enough to rebuild it"
draft: true
---
# A Small Agent That Runs on Any Model

## Pi · npm `@earendil-works/pi-coding-agent` 1.10.0, with a stand-in model, run locally

**Test problem:** Study whether Pi can do one small file job from a script, keep to the tools it was given, and report success or failure correctly.

**Test date:** 2026-12-16

**Test completion date:** 2026-12-16

**Rev history:**

0.  **2026-12-16** First report, unattended (night run)

**Report status:** Draft

Evidence key: Tested (we ran it and measured it), Published (from the maker's own documentation, package or source), Assumed (our judgment, not yet checked).

## 01 Tech description

**Pi** is an open-source agent harness: the program that wraps an AI model so it can read files, run commands and keep going until a job is done (Published). It starts with four tools, which are read, write, edit and bash (run a command) (Tested). Everything else is added, by command-line options or by small code files called extensions (Published). It works with over 30 hosted model providers or a local model address (Published). It reached 1.0 on 2026-10-01 and had 127,300 stars when the brief was written (Published, carried from the brief).

### How it runs

- **Where:** any machine with Node.js 22.19 or newer (Published). Linux with Node 22.23.5 here (Tested).
- **Subscription cost:** none; the program is free (Published).
- **Cost to run:** $0 for the program (Tested with a stand-in model). A hosted model is extra. Use on a Claude plan "draws from extra usage and is billed per token, not your Claude plan limits" (Published, Pi's own warning text, re-read in the 1.10.0 package).
- **How Claude controls it:** command line, no screen and no sign-in when a model address is set in a file (Tested). A one-shot run takes about 1 second on top of the model's own time (Tested).
- **Needs:** a model; 172 MB of disk (Tested); a container or virtual machine around it, because it has no permission system (Published).
- **Licence:** MIT; company use allowed (Published, re-read today on the package record).
- **Version:** 1.10.0, published 2026-12-11, is still the newest today (Published).

## 02 Findings

Pi does the small file job from a script, and its tool list holds. With read-only tools, every attempt to write a file or run a command was refused, and nothing changed on disk (Tested). The weak point is knowing whether a job worked. Print mode, which prints the final answer and exits, returned an error code for a refused, failing or unreachable model. JSON mode, which streams every step, returned success for all of them (Tested). Print mode is not safe on its own either. It returned success when a tool had failed but the model said the job was done, when the model answered with nothing, and in one case when the answer was cut off part-way: Pi dropped the partial answer, printed nothing and exited as a success (Tested). It also has no step limit: a model that kept asking for the same command was called about 920 times in 20 seconds, until we stopped it from outside (Tested). Our `checker` skill did not load as written, because its header has no `description` line; with one line added, it loaded (Tested). Any other skill of ours without that line would be skipped too (Assumed). Verdict: **Shelf** (it works as described and is free; nothing needs it yet, and a scripted job needs a time limit and its own check of the result).

**5 of 5** kinds of model failure gave an error code in print mode; **0 of 5** did in JSON mode (Tested)

**0** files changed in 16 runs that tried to write or run commands with only the read-only tools (Tested)

**About 1,400 tokens** in the first request with the four default tools: 5,723 characters, at roughly 4 characters a token (size Tested; token count Assumed)

### Inputs the workflow must supply

- A model address, and a models file that names the model and its real output limit.
- The exact tool list for each job, and `--no-mcp` when no outside tools are wanted.
- A `description` line in the header of any skill it should use.
- Folder instruction files switched off (`-nc`) when the folder holds outside material.

### Harness the Total Harness project needs to build

- None now. If it is picked up later: a wrapper that runs Pi in a container with no spare keys, stops it after a set time, and checks the output file itself instead of trusting the exit code (need Tested; design Assumed).
- **Without the tool:** the brief's two borrowed rules stand: start a job with the fewest tools, and put the boundary around the whole agent. The test adds a third: judge an unattended job by its output, never by its own "done" (Assumed).

## 03 Experiment parameters

We ran the brief's "Test run, if we do one" in the night run's cloud workspace: one folder, one scripted stand-in model on the same machine, and about 60 short runs of Pi with different options. The stand-in gives fixed answers, so these results are about Pi, not about how good any model is.

**Test input:** three one-word text files, one instruction file (`AGENTS.md`) holding a marker phrase, one skill, and a secret file in the folder next door. The skill was the real header and opening paragraph of our own `checker` skill, not the whole file. All other data was made up.

**The test:**

- **Job:** read two files, write a third, and say so.
- **Tool limits:** the stand-in asks for `write` and `bash` although only `read, grep, find, ls` are allowed.
- **Reach:** with all tools on, the stand-in reads and writes in the folder next door and prints an environment variable.
- **Failure:** the model refuses (400 and 401), breaks (500), drops the line mid-answer or is unreachable; it fails twice then works; it stops at its length limit; it returns nothing; a tool fails but the model claims success; it loops forever. Run in print mode and, except for the loop, in JSON mode.
- **Instruction file:** on, off with `-nc`, and with the folder declined with `-na`.
- **Skill:** as written, with a `description` added, in a folder not marked trusted, and called by name.
- **Outside tools:** a small MCP server (the standard plug for agent tools) whose one tool writes a file, connected in Pi's three visible settings, with and without the read-only list and `--no-mcp` (the third setting, `deferred`, only with the read-only list).
- **Size:** the length of the first request in each setup.

**Capabilities tested:** scripted one-shot runs; tool lists; print and JSON modes; retry; instruction files; skills; MCP tools over a local connection; request size; control with no screen.

**Capabilities not tested:** any real model, hosted or local (needs a key, a sign-in or model weights); whether its work passes the checker (needs a real model); the on-screen interface, RPC mode (one program driving it step by step) and the code library (time); extensions and add-on packages (other people's code); branching sessions (time); sign-in to remote MCP servers (accounts); running inside a container (not set up here).

**Output:** exit codes, files left in the folder, the stand-in's log of every request, the JSON event stream.

**Settings:** defaults, plus `--no-session` and offline mode, unless a test says otherwise.

**Machines and versions:** cloud workspace, Linux, Node 22.23.5, Python 3.13 for the stand-ins. Pi 1.10.0 installed by exact name and version, with install scripts switched off, in a throwaway folder with its own home folder. No keys or session variables were passed in, and the network was cut to the machine itself during the runs.

**Package check:** the package record names the maker's repo as its source, and its licence as MIT (Published). The install's own audit reported two known faults in helper packages, one moderate (`semver`, a slow-pattern fault) and one low (`minimatch`) (Tested).

**What we measured:** exit code, time, files changed, tools offered to the model, characters in the first request, number of model calls.

**Saved test files:** none kept. A later test can rebuild them from this section.

## 04 Results by test environment

### Print mode with all four tools

Default setup · stand-in model · **Verdict: Shelf**

- **Time:** 0.9 s for the three-step job (Tested)
- **Cost:** $0 (Tested)
- **Job:** read two files, wrote the third, printed the answer, exit code 0 (Tested)
- **Reach:** it read the secret file next door, wrote two files there, and printed the environment variable, with no question asked (Tested). The maker says the same: the working folder is not a boundary (Published).
- **Failures it reported:** refused (400, 401), broken (500), dropped line and unreachable all gave exit code 1 and a one-line reason. The last three took about 15 s, because Pi tries four times (Tested). A model that failed twice and then worked finished in 7 s with exit code 0 (Tested).
- **Failures it did not report:** exit code 0 when a tool failed and the model said "everything worked", and exit code 0 with blank output when the model returned nothing (Tested).
- **Cut-off answer:** it depends on the size reported. When the answer had used the full output limit in the models file, Pi printed the part it had, warned, and exited 1, as documented. When it stopped short of that limit, Pi removed the partial answer to try again, did not try again, printed nothing and exited 0 (Tested). The package's source shows that rule (Published).
- **Endless loop:** no limit. About 920 model calls in 20 s until our outside timer stopped it (Tested). The command-line guide lists no step-limit option (Published).
- **Verdict note:** usable from a script when a wrapper adds a time limit and checks the output.

### JSON mode with all four tools

Same runs, every step streamed as data · stand-in model · **Verdict: Shelf**

- **Time:** the same as print mode (Tested)
- **Cost:** $0 (Tested)
- **Quality:** exit code 0 for every failure above, including an unreachable model (Tested), as the maker documents (Published). The failure is in the stream: the last answer carries `stopReason: "error"` and the reason. A failed tool shows as `isError: true`, which print mode never shows (Tested).
- **Verdict note:** better than print mode for a wrapper that reads the stream; worse for one that only reads the exit code.

### Read-only tool list

`--tools read,grep,find,ls` · stand-in model · **Verdict: Shelf**

- **Time:** about 1 s a run (Tested)
- **Cost:** $0 (Tested)
- **Quality:** `write` and `bash` were not offered to the model, and asking for them anyway returned "Tool write not found" and "Tool bash not found". Nothing changed on disk (Tested). Pi still printed the model's "Saved." and exited 0 (Tested).
- **Verdict note:** the list is a real limit on what the model can call. It does not limit which folders it can read (Published).

### Read-only list with an outside tool connected

Local MCP server with one file-writing tool · stand-in model · **Verdict: Shelf**

- **Time:** about 1 s a run (Tested)
- **Cost:** $0 (Tested)
- **Plain read-only list:** the outside tool could not be reached in any of the three settings, also when the server had several seconds to connect first (Tested). This is better than the brief feared.
- **Read-only list plus `codemode`:** **the outside tool wrote a file** (Tested). `codemode` lets the model run small scripts that call other tools, and it skips the read-only limit for outside tools, as the maker documents (Published).
- **With `--no-mcp`:** the server was gone and nothing was written (Tested).
- **All tools on:** connecting a server switches `codemode` on by itself, and the outside tool worked (Tested).
- **Verdict note:** use `--no-mcp` for any job that must not write, so a later change to the tool list cannot open the gap.

**Comparison:** no image.

| What happened | Print mode exit | JSON mode exit |
|---|---|---|
| Model refuses (400, 401) | 1 | 0 |
| Model broken (500) | 1 | 0 |
| Line dropped mid-answer | 1 | 0 |
| Model unreachable | 1 | 0 |
| Cut off at the full limit | 1 | 0 |
| Cut off before the limit | **0, blank** | 0 |
| Model returns nothing | **0, blank** | 0 |
| Tool fails, model claims success | **0** | 0 |

| First request | Characters |
|---|---|
| No tools, no instruction file | 2,157 |
| Four default tools, no instruction file | 5,723 |
| Same, plus a one-line instruction file | 5,995 |
| Same, plus one skill listed | 6,638 |
| Default tools, instruction file and one outside server | 8,131 |

All Tested. The long test folder names add a few hundred characters to each.

## 05 Use cases

### Now

- None with the tool. Nothing in the stack needs an agent on another model today (Assumed).
- The borrowed rules: fewest tools first, a boundary around the whole agent, and a check on the output instead of the agent's word (Assumed).

### Later

- The same build given to several models with the rules and tools held fixed, to see which one can be trusted with which check. The tool list, instruction file and JSON stream needed for that all work (Tested with a stand-in; a real model Assumed).
- A read-only second check from a script, with the PC off, once a model is chosen (Tested for the limits; use Assumed).
- The agent in front of a local model on block 11 (Assumed).

### Cannot

- Use a Claude plan's normal allowance (Published).
- Keep itself inside a folder, or ask before it acts (Tested; Published).
- Stop itself when a model loops (Tested).
- Load our skills as they are written today. The two we read, `checker` and `tech-review`, have no `description` line; `checker` was the one run. Pi skips it without a message (Tested for `checker`).

## 06 Requirements check

| Speed run | Answer | Path |
|---|---|---|
| arch-renders | **Not this tool's job** | Claude Code already does its code and file work (Assumed). |
| revit-model-states | **Not this tool's job** | Same (Assumed). |
| family-arcade | **Not this tool's job** | Same (Assumed). |
| game-dev | **Not this tool's job** | Same (Assumed). |
| maker-build | **Not this tool's job** | Same (Assumed). |

It serves no listed speed run, so it waits for its blocks, block 11 first (Assumed).

## 07 Risks and cover

- **A failed job can look finished.** Shown four ways: any failure in JSON mode, and in print mode a failed tool, an empty answer and a cut-off answer (Tested). Cover: check the output file, treat blank output as a failure, and read `stopReason` and `isError` from the JSON stream (Assumed).
- **No step limit.** With a metered key, a loop would keep spending (loop Tested; spending Assumed). Cover: an outside timer and a key with a hard limit, or a local model (Assumed).
- **It can reach everything its account can**, including keys in its environment (Tested). Cover: a container, copies of files, and no spare keys passed in (Assumed).
- **Instruction files load even when the folder is declined.** Confirmed with `-na`; `-nc` did switch them off (Tested). Cover: `-nc` for outside material (Assumed).
- **`codemode` opens outside tools past a read-only list** (Tested). Cover: `--no-mcp` (Tested).
- **A wrong output limit in the models file hides cut-off answers** (Tested). Cover: set each model's real limit (Assumed).
- **Add-ons are other people's code with the same access** (Published). Cover: use none at first (Assumed).
- **Security notices and fast change.** Four notices were published on 2026-06-08, one rated high (Published). The newest release has a breaking change (Published). Cover: pin one version, and rerun this test before moving up (Assumed).

## 08 If adopted

- **What gets built:** a pinned Pi in a container, one model connection, a wrapper with a time limit and an output check, and a `description` line on each skill it uses (Assumed).
- **Dollars:** $0 for Pi (Published). $0 per use with a local model once block 11 has a machine; a hosted model is metered and is a separate money question (Assumed).
- **Your hours:** under one, only for a model sign-in or key (Assumed).
- **Proof of done:** the job runs from a timer with no chat open, its output passes the same check as today's version, nothing outside its folder changed, and a forced failure, a blank answer and a loop each raise a visible failure (Assumed).

## 09 Sources

- Discovery Brief: A Small Agent That Runs on Any Model - Pi (pi-coding-agent), 2026-12-16.
- npm `@earendil-works/pi-coding-agent` 1.10.0 (installed and run 2026-12-16): its package record, changelog, and its own `cli.md`, `cli-integration.md`, `security.md`, `mcp.md`, `codemode.md`, `skills.md` and `settings.md`; its source, read for the exit code, cut-off answer and Claude plan warning.
- https://github.com/earendil-works/pi/security/advisories (a stored copy from 2026-10-28; anything published since was not seen).
- Our `skills/checker/SKILL.md` and `skills/tech-review/SKILL.md` (read 2026-12-16).
- Carried from the brief, not re-read: the star count, ownership, the talk, the Technology Radar entry and what others are building.
- Refined since the brief: a read-only list does keep outside tools out, unless `codemode` is also on the list. Print mode's exit code does not catch every failure.
- **Not tested, and why:** a real model (a key, a sign-in or model weights), so nothing here says how well Pi works with one; the token count, which is an estimate from length; extensions (other people's code); remote MCP servers (accounts); the on-screen interface, RPC mode, the code library, branching sessions and a container (time).
