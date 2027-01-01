---
title: "An Agent Inside an App - fx (Vercel Labs)"
type: rd-report
brief: vercel-fx
reviewed: 2027-01-01
test_date: 2027-01-01
test_completed: 2027-01-01
status: draft
tools: [vercel-fx]
report_url: ""
clips: []
clips_home: "Scripts and result log in the project files folder, lab-outputs/agent-inside-an-app-fx/test-files.md; not in this repo"
draft: true
---
# An Agent Inside an App

## fx's library · npm `libfx` 0.0.21, with a stand-in model, run locally

**Test problem:** Study whether fx's library can do one small file job inside an app, keep to the tools it was given, and report success or failure correctly.

**Test date:** 2027-01-01

**Test completion date:** 2027-01-01

**Rev history:**

0.  **2027-01-01** First report, unattended (night run)

**Report status:** Draft

Evidence key: Tested (we ran it and measured it), Published (from the maker's own pages or package), Assumed (our judgment, not yet checked). The use case and the verdict are Claude's own, so both are Inferred. The model was a script with fixed answers, so nothing here says how well fx works with a real one.

**Only half of fx was run.** The library is on npm, so it could be tested. The command-line program, including `fx ask`, is not, so it was read about and not run. Section 09 says why.

## 01 Tech description

**fx** is a free, open-source coding agent from Vercel Labs: a program that wraps an AI model so it can use tools and keep going until a job is done (Published). **libfx** is the same agent as a JavaScript library. An app gives it a model, instructions and its own tools, and the library runs the conversation (Published). The maker labels fx experimental, and it was first published on npm on 2026-08-17 (Published).

### How it runs

- **Where:** inside a Node.js program on macOS or Linux, or in a browser through a second build the maker calls experimental (Published). Linux with Node 22.24.0 here (Tested).
- **Version:** 0.0.21, released 2026-12-18, still the newest today (Published).
- **Subscription cost:** none; the library is free (Published).
- **Cost to run:** $0 for the library (Tested with a stand-in model). Model use is extra (Published).
- **How Claude controls it:** a few lines of JavaScript, with no screen, account or key when the model is at a local address (Tested).
- **Needs:** a model; 16 MB of disk, in two packages (Tested).
- **Licence:** Apache-2.0; company use allowed (Published, re-read today on the package record).

## 02 Findings

**The library keeps to the tools it is given.** With only a "read a file" tool, the stand-in asked for 15 others by name, including a shell, file editing, web fetch and a helper agent. All 15 were refused and nothing changed on disk (Tested). It also adds nothing of its own to what the model is sent: no hidden instructions, and no instruction file or skill found in the folder (Tested).

**A blank answer is turned into "Done."** When the model returned nothing, the library wrote the word "Done." itself and reported a normal finish. It did this 12 times out of 12, once straight after a tool had failed (Tested). We found no mention of it in the library's guide. An app that trusts the answer would show a success that never happened.

**Nothing stops a loop.** A model that kept asking for the same file was called about 1,700 times in 20 seconds, until our own timer stopped it (Tested). The command line's step limit has no effect on the library, and the library's time setting did not stop the loop either (Tested). A counter in our own code did, at exactly 10 calls (Tested).

**Most other failures are reported clearly,** better than Pi's JSON mode, which always exits as a success. A busy or broken model is the exception: the library was still retrying after 8 minutes, and the app's answer stream showed nothing (Tested).

Route: none today. Verdict: **Shelf**, unchanged (Inferred). If an app ever needs it, hand it narrow read-only tools, and wrap it in a call limit, a timer and a check of the result.

**15 of 15** requests for tools it was not given were refused (Tested)

**12 of 12** blank answers came back as "Done." (Tested)

**About 1,700** model calls in 20 seconds of looping, with nothing in the library to stop it (Tested)

### Inputs the workflow must supply

- A model address, and its real output limit.
- Each tool as a small function that checks its own inputs, and a yes or no on whether it is safe to run twice.
- The instructions, and the exact file of any skill it should use.

### Harness the Total Harness project needs to build

- None now. If it is picked up: a limit on model calls, a timer, and a check that an answer names what it used, so a bare "Done." counts as a failure (need Tested; design Assumed).

## 03 Experiment parameters

We ran the library part of the brief's "Test run, if we do one": one scripted stand-in model on the same machine, and about 75 short runs.

**Test input:** the same kind of made-up files as the Pi test: small one-word text files and a secret file in the folder next door. Also two of our real skills, `checker` and `tech-review`, whole.

**The test:**

- **Job:** read two files, write a third, and say so.
- **Tool limits:** only a read tool is given, and the model asks for 15 others.
- **Reach:** the model asks our read tool for the file next door.
- **Failure:** the model refuses, breaks, is busy, hangs, drops the line, is unreachable, is cut off, is filtered, returns nothing, or sends broken tool requests; a tool fails but the model claims success.
- **Loop:** the same request for ever, with and without each limit we could find.
- **Crash:** the program is killed while a tool is running, and a new one picks the job up.
- **Skills, outside tools and saved files:** what loads, what is offered, and what is left on disk.

**Capabilities tested:** tool limits, failure reports, retries, looping, time setting, crash recovery, loading a skill by file, the outside-tool adapter (MCP, the standard plug for agent tools) with a pretend server, saved sessions.

**Capabilities not tested:**
- `fx ask`, its safety reviews, its allow and deny rules, its step limit, and loading skills from `.agents/skills`: these belong to the command-line program.
- Any real model: it needs a key, a sign-in or model files.
- Running on Vercel: it needs an account.
- A real MCP server, images and steering: time.
- The browser build: it did not start in this version of Node, with or without the setting its error message asks for (Tested).

**Output:** the finish reason, the answer, each tool result, the files left behind, and the stand-in's log of every request.

**Settings:** sessions kept in memory unless a test says otherwise.

**Machines and versions:** cloud workspace, 2 processor cores, Node 22.24.0. `libfx` 0.0.21 installed by exact name and version with install scripts off, in a throwaway folder. The runs had no keys, an empty home folder, and no network beyond the machine itself.

**Package check:** the maker's own page says `npm install libfx`, and the package record names the maker's repo (Published). npm's audit found no known faults (Tested). Its signature check could not finish, because the workspace blocks the address it needs.

**What we measured:** finish reason, time, model calls, tools offered, files changed.

**Saved test files:** project files folder, `lab-outputs/agent-inside-an-app-fx/test-files.md`.

## 04 Results by test environment

### Library with two tools

Read and write · stand-in model · **Verdict: Shelf**

- **Time:** 16 to 44 thousandths of a second for the three-step job (Tested). Pi took 0.9 s, but that includes starting a program, so the two are not like for like.
- **Cost:** $0 (Tested)
- **Quality:** the third file was correct every time, in 3 of 3 runs (Tested). The first request was 598 characters. Pi's, with four built-in tools, was 5,723 (Tested, both).
- **Verdict note:** light and clean when the model behaves.

### Library with one read-only tool

Read only · stand-in model · **Verdict: Shelf**

- **Time:** under 0.1 s a run (Tested)
- **Cost:** $0 (Tested)
- **Quality:** 15 of 15 other tools refused, folder unchanged (Tested). The answer still said "Saved.", because the stand-in said so; each refusal was marked as an error in the event stream (Tested).
- **Reach:** our read tool had no check on its path, and it handed over the secret file next door (Tested). The library limits which tools run, not what a tool does. The maker says the same (Published).
- **Outside tools:** the adapter offers everything the server has. After we passed on only one of two tools, the other was refused (Tested with a pretend server).
- **Verdict note:** the boundary is real, and it is only as good as each tool behind it.

### Library when things fail

Same setup · stand-in model · **Verdict: Shelf**

| What happened | What the app is told | Pi, print mode exit (2026-12-16) |
|---|---|---|
| Model refuses (400, 401) | `refused`; the error arrives as if it were the answer | 1 |
| Model broken (500) | nothing yet after 500 s and 23 calls | 1, after about 15 s |
| Model busy (429) | nothing yet after 500 s and 23 calls | not tested |
| Fails twice, then works | `end_turn`, in 2.7 s | 0, in 7 s |
| Line dropped mid-answer | `error` | 1 |
| Model unreachable | `error`, at once | 1, after about 15 s |
| Cut off at the output limit | `max_output_tokens`, after 3 tries | 1 |
| Blocked by a content filter | `error` | not tested |
| Model never replies | nothing until our 5-second timer | not tested |
| Model returns nothing | **`end_turn`, and the word "Done."** | **0, blank** |
| Tool fails, model claims success | **`end_turn`**; the failure is only in the event stream | **0** |

All Tested. `end_turn` is the library's word for a normal finish.

- **Verdict note:** usable when the app reads the finish reason and every tool result, and never the answer alone.

### Library in an endless loop

Same setup · stand-in model · **Verdict: Shelf**

| Limit tried | Result |
|---|---|
| None | about 1,700 calls in 20 s; stopped by our timer |
| The command line's step setting (`FX_MAX_AGENT_STEPS=5`) | no effect |
| Made-up option names such as `maxSteps` | accepted without a warning, no effect |
| The library's `maxDurationMs`, set to 3 s | still going at 11 s |
| Our own timer or stop signal | stopped; no calls in the next second |
| Our own count of 10 calls | stopped at 10 |

All Tested.

- **Verdict note:** `maxDurationMs` copies a server's time limit: it pauses the job and carries on. It is not a spending stop.

### Library after a crash

Sessions saved to files · stand-in model · **Verdict: Shelf**

- **Cost:** $0 (Tested)
- **Quality:** in 4 of 4 runs a new program finished the job. A tool marked safe to repeat ran again. One marked unsafe did not, and the model was told it may have partly run (Tested).
- **What is left on disk:** the prompt and the text of the files read, in readable form. The model key was not there (Tested with a made-up key).
- **Verdict note:** the strongest part of the library, and more than Pi was tested for.

No comparison image: the outputs are text.

## 05 Use cases

### Now

- None with the tool (Inferred).
- Two rules to borrow for any agent: treat a blank or bare "Done." as a failure, and count model calls in your own code (Inferred, from the tests above).

### Later

- Questions about a waiting stop, answered inside an app from two or three read-only lookups. The tool limits this needs hold (Tested); whether the answers are good needs a real model.
- The agent in front of a local model, once block 11 has a machine. A local address works with no key (Tested with a stand-in).

### Cannot

- Stop itself when a model loops (Tested).
- Ask permission before a tool runs: the command line's permission prompts do not apply to the library (Published).
- Run on a Claude subscription: no such sign-in is listed (Published).
- Hold many of our skills at once: instructions stop at 64 KB. `checker` and `tech-review` fit together; twice that was refused (Tested).

## 06 Requirements check

| Speed run | Answer | Path |
|---|---|---|
| arch-renders | **Not this tool's job** | No step asks for an agent inside the product (Assumed). |
| family-arcade | **Not this tool's job** | Same (Assumed). |
| game-dev | **Not this tool's job** | Same (Assumed). |
| maker-build | **Not this tool's job** | Same (Assumed). |
| revit-model-states | **Not this tool's job** | Same (Assumed). |

## 07 Risks and cover

- **A false "Done."** (Tested). Cover: require the answer to name what it used, and check every tool result.
- **Spending with no stop** (loop Tested; spending Assumed). Cover: a call counter, a timer, and a key with a spending cap. Do not rely on `maxDurationMs`.
- **Long silent retries** (Tested). Cover: the same timer, and a "still trying" message from the library's separate diagnostics feed (Published).
- **Error text shown as an answer** (Tested). Cover: read the finish reason before showing anything.
- **A careless tool opens the door** (Tested). Cover: each tool checks its own inputs and the user's rights.
- **Misspelled settings are ignored without a warning** (Tested). Cover: test each limit by forcing it.
- **Saved sessions hold private text** (Tested). By default they go in the system's temporary folder (Published). Cover: choose the folder and clear it.
- **Breaking changes.** Any release may change the library or its saved files (Published). Cover: pin one version and rerun these tests before moving up.

## 08 If adopted

- **What gets built:** one server route with two or three read-only tools, a call limit, a timer, and a check on the answer (Assumed).
- **Dollars:** $0 for the library (Published). Model use is metered and needs a yes to a monthly figure first (Assumed).
- **Your hours:** under one, for a model key (Assumed).
- **Proof of done:** the tests above pass against the finished route, with a blank answer, a loop and a dead model each showing as a failure (Assumed).

## 09 Sources

- Discovery Brief: An Agent You Can Put Inside an App or a Script - fx (vercel-fx), 2027-01-01. The talk was not re-read.
- Lab report: A Small Agent That Runs on Any Model - Pi (any-model-agent-pi), 2026-12-16, for the comparison.
- npm `libfx` 0.0.21 and `@libfx/libfx-linux-x64-gnu` 0.0.21: package records, guide, type files and source, installed and run today.
- https://github.com/vercel-labs/fx (front page) · https://github.com/vercel-labs/fx/releases · https://github.com/vercel-labs/fx/security/advisories (showed no notices) · https://raw.githubusercontent.com/vercel-labs/fx/main/sdk/README.md
- https://fx.sh/docs/configure-fx/permissions.md and its reference page · https://fx.sh/docs/configure-fx/custom-model-connections.md · https://fx.sh/docs/using-fx/fx-ask/reference.md · https://fx.sh/docs/lib/tools.md · https://fx.sh/docs/stability.md · https://fx.sh/llms.txt
- **Refined since the brief:**
  - `maxDurationMs` is not a cover for a runaway.
  - The permission checks belong to the command line only.
  - The library reads a skill from a file you name, not from `.agents/skills`, and needs no `description` line.
  - The maker's pages still disagree on whether tests and builds are reviewed first. The permissions and stability pages, now marked 0.0.21, say they run directly; the project's front page says they are reviewed (Published).
- **Not tested, and why:** the command-line program. It is not on npm; the npm package named `fx` is a different tool, a viewer for JSON files. Its installer and release files come from the maker's site and GitHub, which this unattended review does not download from. So the brief's questions about held actions, the step limit and reviewed commands stay open. The maker's page says `fx ask` exits with 1 when a request fails and has a step setting, `max_agent_steps` (Published). Everything else left out is listed in section 03.
- Test files: project files folder, `lab-outputs/agent-inside-an-app-fx/test-files.md`.

All read 2027-01-01.
