---
title: "Agents That Wake on Events and Hand Work On - Zeta"
type: rd-report
brief: zeta
reviewed: 2026-12-15
test_date: 2026-12-15
test_completed: 2026-12-15
status: draft
tools: [zeta]
report_url: ""
clips: []
clips_home: "None kept. The scripts and logs were in the night run's temporary workspace; section 03 describes the test closely enough to rebuild it"
draft: true
---
# Agents That Wake on Events and Hand Work On

## Zeta · Python `zeta-os` 0.10.1 and 0.9.0 (PyPI), with a stand-in model, run locally

**Test problem:** Study whether two small Zeta agents can hand work to each other through checked events, survive a hard kill, and leave a record good enough to replay.

**Test date:** 2026-12-15

**Test completion date:** 2026-12-15

**Rev history:**

0.  **2026-12-15** First report, unattended (night run)

**Report status:** Draft

Evidence key: Tested (we ran it and measured it), Published (from the maker's own documentation, package or source), Assumed (our judgment, not yet checked).

## 01 Tech description

**Zeta** is an open-source runtime (the program that starts, feeds and records agents). Each agent is one Markdown file that lists the events it accepts, the tools it may use and the events it returns (Published; Tested). An **event** is a saved record that something happened, such as a new file or another agent finishing. A **handoff** is an event one agent returns and another accepts, checked against a written shape (a JSON schema) (Published; Tested). Everything goes into one local SQLite database file: events, the work queue, each attempt, and the exact pieces of each prompt, stored under a fingerprint of their content (Published; Tested). It is an alpha release with 135 stars (Published).

### How it runs

- **Where:** any Linux or Mac machine with Python 3.11 or newer (Published). Linux with Python 3.13 here (Tested). `zeta run` clears waiting work and exits; `zeta serve` stays on and watches for files and schedules (Tested for files; schedules Published).
- **Subscription cost:** none; the code is free (Published).
- **Cost to run:** $0 for the runtime (Tested with a stand-in model). Real model use is extra, through a Codex login or your own model address (Published).
- **How Claude controls it:** command line and text files, no screen, no sign-in when a model address is set (Tested).
- **Needs:** a model that speaks the OpenAI chat format or a Codex login (Published); a machine or timer to start it; about 160 KB of disk per two-agent run (Tested).
- **Licence:** Apache-2.0; company use allowed (Published, re-read today on the repo and the package page).
- **Version:** newest on PyPI is 0.10.1, uploaded 2026-07-31. The repo's newest commits are dated 2026-08-14 and describe features that release does not have (Published).

## 02 Findings

The design works, but the newest release you can install does not hand work from one agent to another. In `zeta-os` 0.10.1 every agent that returns an event fails with a programming error inside the package, on its third and final try as on its first, so the second agent never wakes (Tested). The release before the 0.10 line, 0.9.0, hands work on correctly, but there the replay command crashes instead (Tested). So neither release tested does both jobs as installed. With a few lines of our own correcting the faulty call in 0.10.1, the rest behaved as described: a dropped file led to a filed result in under 4 seconds; a badly shaped handoff was refused and the second agent never started; all eight hard kills across the two versions recovered with nothing lost; and a stored prompt replayed as "payload verified" (Tested). Three limits matter for unattended work. A killed run waits about 60 seconds before anything picks it up. The killed agent then starts over, so a real model that words its answer differently can leave two files. And `zeta run` reports success even when every attempt failed (Tested). Verdict: **Shelf** (the ideas hold up; the installable release needs a fix first, and nothing needs it yet).

**0 of 2** releases tested do both handoff and replay as installed (Tested)

**8 of 8** hard kills recovered with nothing lost, after about 60 s; finished agents did not run again (Tested)

**$0 and about 160 KB** of database per two-agent run (Tested)

### Inputs the workflow must supply

- One Markdown file per agent, with the tools line always written out, and one shape file per event type.
- A model address that speaks the OpenAI chat format, or a Codex login.
- File names and other outputs fixed by the instructions or the event, not chosen by the model, so a repeat overwrites instead of adding.
- A timer for `zeta run`, or an always-on machine for `zeta serve`.

### Harness the Total Harness project needs to build

- None now. If it is picked up later: a check that reads the attempts list after every run, because the exit code cannot be trusted (Tested need).
- A step that copies results and failures into project-state (Assumed).
- A retention rule for the database file (Assumed).
- **Without the tool:** the two borrowed habits from the brief. Refuse a job's result when its shape is wrong, and record which version of each instruction a night job loaded (Assumed).

## 03 Experiment parameters

We ran the brief's "Test run, if we do one" in the night run's cloud workspace: a reader agent and a filer agent, one checked handoff between them, and a stand-in model on the same machine that gives fixed answers. The same scenarios ran on three setups: 0.10.1 as installed, 0.9.0 as installed, and 0.10.1 with our correction.

**Test input:** one made-up text file, `a.txt`. No real accounts or data.

**The test:** the reader accepts `file.created`, writes one file, and returns `note.read` (a name and a summary, both text). The filer accepts `note.read`, writes one file, and returns `note.filed`. The scenarios:

- a correct handoff, and the same event sent twice;
- a malformed handoff (the summary is a number);
- a hard kill (SIGKILL, no clean shutdown) before the reader's write, after the reader's write, after that write with a model that names its file differently the second time, and during the filer;
- a file dropped in a watched folder, with Zeta on and with Zeta off;
- a stored prompt replayed, a comparison after one edited word, and a replay from a tampered copy of the database;
- a retry over a file someone had changed by hand;
- 50 runs in a row for database growth.

**Our correction to 0.10.1:** a short start-up script that passes the structured-answer call the model details it expects. It changes nothing in the installed package and is not a fix from the maker.

**Capabilities tested:** waking on an event and on a dropped file; checked handoffs; retry and giving up; recovery after a kill; tracing a result to its cause; prompt record, comparison and replay; database growth; install and control with no screen.

**Capabilities not tested:** a real model, local or Codex (needs model weights or a sign-in); schedules (time); Slack, Telegram and phone alerts (each needs an account); the newer code in the repo (it is not on PyPI, and code straight from a repo is outside the unattended limits); releases 0.10.0 and 0.7.0 (not run; 0.10.0's code has the same faulty call as 0.10.1, Published).

**Output:** queue states, attempt lists, files written, the stand-in model's call log, database sizes.

**Settings:** defaults throughout (three attempts, waits of 5 then 10 seconds, a 60-second claim on each job). Tool lists written in both agent files: `read` and `write` for the reader, `write` for the filer. No shell tool.

**Machines and versions:** cloud workspace, Linux, Python 3.13.18. `zeta-os` 0.10.1 and 0.9.0, installed as ready-built packages in separate throwaway folders. Clean environment with no session variables, and no network beyond the machine itself.

**Package check:** the repo's own install line names `zeta-os`, and the PyPI page lists the maker as owner and that repo as its home page (Published).

**What we measured:** times each agent called the model, files left at the end, queue and attempt states, time to recover, database size before and after 50 runs.

**Saved test files:** none kept. A later test can rebuild them from this section.

## 04 Results by test environment

### Zeta 0.10.1 as installed

Newest PyPI release · stand-in model · **Verdict: Shelf**

- **Time:** install under 1 s from downloaded packages, 32 MB in its own folder (Tested)
- **Cost:** $0 (Tested)
- **Quality:** the reader wrote its file, then its handoff failed with `TypeError: chat_structured_output() missing 1 required positional argument: 'request'`. It tried three times, then the job was set aside as `dead_lettered`. The filer never ran. `zeta run` still printed "processed 1" and exited as a success (Tested). Replay of a stored prompt worked: "payload verified" (Tested).
- **Verdict note:** one agent on its own can work; a chain of agents cannot. This changes when a newer release completes a handoff as installed.

### Zeta 0.9.0 as installed

Earlier PyPI release · stand-in model · **Verdict: Shelf**

- **Time:** 1.2 s for a two-agent run, start to exit; 3.5 s from dropped file to filed result, including a 2-second wait for the file to settle (Tested)
- **Cost:** $0; about 159 KB of database per run (Tested)
- **Quality:** handoff, refusal of the malformed handoff, and all four kills behaved as in the corrected 0.10.1 below. The prompt comparison worked. **Replay crashed** with a `TypeError` and sent nothing (Tested).
- **Verdict note:** the version to study for handoffs, but it is the older line.

### Zeta 0.10.1 with our correction

Same release, one faulty call corrected at start-up · stand-in model · **Verdict: Shelf**

- **Time:** 1.1 s for a two-agent run; 3.7 s from dropped file to filed result; 50 runs in 23.6 s (Tested)
- **Cost:** $0; about 159 KB and 28 events per run (8.0 MB over 50 runs) (Tested)
- **Correct handoff:** the filer woke on the reader's event and filed it. The same event sent twice was stored once. The filed result traced back to the dropped file in one command (Tested).
- **Malformed handoff:** refused all three times, the filer never started, and the attempts list showed the exact bad value (`'summary': 42`) (Tested). It is easy to see if you look, but the run itself reports success.
- **Killed before the reader's write:** nothing lost. The job restarted and finished, with one file (Tested).
- **Killed after the reader's write:** the reader started over and wrote again. With the same answer, one file. With a different file name on the second try, **two files** (Tested).
- **Killed during the filer:** only the filer ran again; the reader did not (Tested).
- **Recovery wait:** `zeta run` reported "processed 0" for about 60 s after each kill, then finished the work. The killed attempt stays listed as "running" for good (Tested).
- **Prompt record:** one edited word in an instruction showed as one changed piece and two unchanged, with the old and new lines side by side (Tested). A replay from the tampered copy said "payload differs from the recorded hash" but was **sent to the model anyway** (Tested). The model call that writes the handoff itself is not in the prompt record: six calls were made and four prompts were stored (Tested).
- **Verdict note:** this is what the tool would do once the release is fixed.

**Comparison:** no image.

| Check | 0.10.1 as installed | 0.9.0 as installed | 0.10.1 corrected |
|---|---|---|---|
| Handoff between agents | Fails | Works | Works |
| Malformed handoff refused | Not reached | Yes | Yes |
| Hard kills recovered | Not run | 4 of 4 | 4 of 4 |
| Prompt comparison | Not run | Works | Works |
| Prompt replay | Works | Crashes | Works |

All Tested.

## 05 Use cases

### Now

- None with the tool. Nothing in the stack needs it, and the newest release cannot chain agents as installed (Tested; need Assumed).
- The two borrowed habits: refuse a wrongly shaped result before the next job reads it, and record the version of every instruction a night job loaded (Assumed).

### Later

- A file dropped in a folder wakes a reader, and its checked result wakes a filer, on an always-on machine with an open model (block 11), so neither the file nor the prompt leaves the machine (Tested with a stand-in model; a real model Assumed).
- `zeta run` on a timer for small chains, as long as something else reads the attempts list (Tested locally; use Assumed).

### Cannot

- Use the Claude subscription as it comes: the installed release has two model routes, the OpenAI chat format and Codex (Published).
- Notice a file dropped while it is off. A file that was there before `zeta serve` started was never picked up (Tested).
- Check the shape of an event published by hand. One with the wrong fields was accepted and woke the reader (Tested, 0.10.1).
- Make a repeated model answer come out the same (Assumed).

## 06 Requirements check

| Speed run | Answer | Path |
|---|---|---|
| arch-renders | **Not this tool's job** | It runs background agents; it makes no renders (Assumed). |
| revit-model-states | **Not this tool's job** | Same (Assumed). |
| family-arcade | **Not this tool's job** | Same (Assumed). |
| game-dev | **Not this tool's job** | Same (Assumed). |
| maker-build | **Not this tool's job** | Same (Assumed). |

It serves no listed speed run, so it waits for its blocks, block 11 first (Assumed).

## 07 Risks and cover

- **The newest release breaks handoffs, and the one tested before it breaks replay** (Tested). Cover: rerun this two-agent test on any new release before using it, and pin the version that passes (Assumed).
- **A failed run looks like a success.** Confirmed: exit code 0 and "processed 1" with every attempt failed (Tested; the maker's open issue 30, Published). Cover: read the attempts list after each run (Assumed).
- **A crash can repeat a write.** Shown: two files when the second answer used another name (Tested). Cover: fix output names in the instructions or the event (Assumed).
- **A retry overwrites changes made by hand.** Shown: a hand-edited file was replaced on the next try (Tested). Cover: write to a folder nobody edits (Assumed).
- **The tools line changes meaning between versions.** In 0.10.1 leaving it out gives an agent no tools (Tested on the package's own function and Published in its source; no such agent was run). The repo's newer guide says leaving it out grants every tool, including the shell (Published). Cover: write the tools line in every agent file (Assumed).
- **With no model set, it uses the Codex route and sends prompts to OpenAI** (Published). Cover: set a default model address before the first run (Assumed).
- **Newer code does not open older saved state** (Published). Cover: keep project-state as the lasting record (Assumed).
- **The database grows about 160 KB a run**, even with one-line files and answers (Tested). At 100 runs a day that is about 16 MB a day (Assumed). Cover: a retention rule; no clean-up command short of wiping the store was found (Assumed).
- **No commits since 2026-08-14 and no release since 2026-07-31** (Published, re-read today). Cover: treat it as code to learn from, not a service to lean on (Assumed).

## 08 If adopted

- **What gets built:** one reader-and-filer pair on an always-on machine with an open model, a check that reads the attempts list and raises failures, and a step that copies results into project-state (Assumed).
- **Dollars:** $0 for the code (Published). Model and hosting depend on block 11 (Assumed).
- **Your hours:** under one, only if a Codex or phone-alert sign-in is wanted (Assumed).
- **Proof of done:** on an uncorrected release, a dropped file leads to a filed result with no chat open, a malformed handoff raises a visible failure, a kill leaves one file rather than two, and the result traces back to its prompt (Assumed).

## 09 Sources

- Discovery Brief: Agents That Wake on Events and Hand Work On - Zeta (zeta), 2026-12-15.
- PyPI `zeta-os` 0.10.1 and 0.9.0 (installed and run 2026-12-15); its package record (owner, licence, upload dates, project links); 0.10.0 and 0.7.0 code searched, not run.
- https://github.com/rlouf/zeta, its licence, commits, issues and issue 30, `docs/concepts.md`, `docs/demos/trace-replay.md`, `docs/native-cli.md` (read 2026-12-15).
- The installed package's own source, read for the handoff, retry, recovery, tool and replay behaviour (2026-12-15).
- The talk and the maker's blog post: carried from the brief, not re-read.
- Corrected since the brief: the version is now known (0.10.1). The phone-alert connector (Pushover) is not in the installable release, which carries folder watch, Slack and Telegram; the separate `zeta-connectors` package the guide names is not on PyPI (Published).
- **Not tested, and why:** a real model (weights or a sign-in), Slack, Telegram and phone alerts (accounts), schedules (time), and the newer repo code (not on PyPI; unattended runs do not install from a repo).
