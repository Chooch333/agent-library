---
title: "Builds That Match What Was Asked - intent.md"
type: rd-report
brief: intent-md
reviewed: 2027-01-02
test_date: 2027-01-02
test_completed: 2027-01-02
status: draft
tools: [intent-md]
report_url: ""
clips: []
clips_home: "Private lab outputs, Build Chats project doc lab-outputs/builds-match-the-request-intent-md/test-files.md (the 13 builds, every judgment and the count script); not in this repo"
draft: true
---
# Builds That Match What Was Asked

## intent.md · a way of working, no version · tested on 13 of our own finished builds, read only

**Test problem:** Study whether finished builds miss things that were asked for, even though their own checks passed.

**Test date:** 2027-01-02

**Test completion date:** 2027-01-02

**Rev history:**

0.  **2027-01-02** First report, unattended (night run)

**Report status:** Draft

Evidence key: Tested (we ran it and measured it), Published (from the maker's own pages, or our own files where named), Assumed (our judgment, not yet checked). Every Tested judgment here was made by one reader, the Claude session writing this report. It did not build any of the 13, but it had read the Discovery Brief and knew which build was the known miss. It is not the fresh checker the brief asked for.

## 01 Tech description

**intent.md** is a short text file that records a request before anyone designs or builds it: the problem, the outcome wanted, who it affects, the limits and the open questions (Published). It comes from Anthropic's "AI-native SDLC playbook". SDLC, the software development life cycle, is the path from an idea to running software. The file leads to a spec, then a plan, then the code and its review, and each step reads the one before (Published).

Our build briefs already carry the core of it: a frozen **"Asked for" block**, the request as it was made, which nobody rewords later (Published, our brief template). An **acceptance check** is a line in the brief that says how the build proves it is done.

### How it runs

- **Where:** anywhere Claude can read and write text files (Assumed).
- **Subscription cost:** none found for the method or the playbook page (Assumed).
- **Cost to run:** normal Claude usage. For 13 builds the "Asked for" blocks came to about 5,000 characters and the full briefs to about 97,000 (Tested). That is roughly 1,300 and 24,000 tokens (Assumed, at four characters each), before reading any finished work. A token is about three-quarters of a word.
- **How Claude controls it:** plain files; no screen needed (Assumed).
- **Needs:** the request in words that can be checked, and a way to see the finished work as it stood when the build closed (Tested).
- **Licence:** no licence terms seen in the page text (Published). The method means writing our own files (Assumed).
- **Not a Claude Code feature:** Claude Code's page on memory and instruction files does not mention intent.md (Published, read today).

## 02 Findings

Reading finished builds against the words of the request does find something, but the words are often too thin to check against. All 13 builds closed as done, with 50 of their acceptance checks passed, 8 not checked and none failed (Published, their records). Read against the request, 8 were met, 1 was a real miss, 1 is a possible miss and 3 could not be judged (Tested). The real miss was the build already on record as closed with its request unmet: its brief allowed it to finish with nothing added. The possible miss is new. A search meant to cover every record covers eight kinds of record and leaves out at least two others, and the build's own checks passed because they only asked about those eight. Two lessons matter more than the count. First, the cheap comparison, request against acceptance checks before the build starts, would have caught the known miss but not the possible new one. Second, judging by today's files hides misses: the known miss reads as met today, because a second build fixed it nine days later. Verdict: **Shelf**, unchanged. A separate intent file would still repeat what we have, and the comparison needs a fresh reader and clearer requests before it joins the night run.

**1 real and 1 possible** miss in 13 builds that had closed as done (Tested)

**3 of 13** requests too vague or too indirect to judge (Tested)

**18 of 88** "Asked for" blocks counted are under 30 words (Tested)

### Inputs the workflow must supply

- The request in words that can be checked. Three of the 13 blocks hold only an item's title and an approval (Tested). The title was enough here, but it was Claude's wording, not the asker's (Assumed).
- Any dated changes and the scope list, so agreed trims are not called misses.
- The finished files as they stood when the build closed, not only today's.

### Harness the Total Harness project needs to build

All Assumed; none needed today.

- One question in the read before a build: which part of the request has no acceptance check, and can any check pass with the request unmet?
- One question in the read after a build: for each request, met, missed, agreed change, or can't tell.
- A rule that an approval-only block also carries the full text of what was approved.

## 03 Experiment parameters

We ran the brief's test in a smaller form: the same 13 builds read four ways, plus one planted miss and a count across many more briefs.

| | |
|---|---|
| **Test input** | 13 finished builds from one project, created 2026-12-16 to 2026-12-29, each with a headed "Asked for" block and a result readable in our own files or tools. Chosen by hand; builds that were mainly site launches, private apps or small repairs were left out. |
| **The test** | (a) the build's own recorded checks; (a2) the request against the acceptance checks alone; (b) the request against the finished work; (c) the same, plus the brief's dated changes and scope. |
| **Order** | Requests and acceptance checks were read first, then the finished work, then the rest of each brief and its record. |
| **Planted fault** | A copy of one request with an extra sentence asking for a feature the build never had. |
| **Side count** | A script found the "Asked for" block in 149 finished build briefs from two projects, created since 2026-10-02, and counted its words. |
| **Capabilities tested** | Finding misses, false alarms, vague requests, where a miss began, reading size. |
| **Capabilities not tested** | A fresh checker's judgment, two readers agreeing, full usage per check, and the intent-to-spec-to-plan chain itself. Reasons are in section 09. |
| **Output** | One judgment per build and way of reading. |
| **Settings** | "Can't tell" was allowed and counted. |
| **Machines and versions** | The night's cloud workspace and the connectors already in use. Nothing was changed in any plan, record or build. |
| **What we measured** | Misses, false alarms, can't-tells, words per block, characters read. |
| **Saved test files** | The private project doc named above. |

Most judgments came from reading files and tool descriptions. Two finished tools were also used live. No screen was opened (Tested).

## 04 Results by test environment

### (a) The builds' own checks

Recorded when each build closed · **Verdict: Shelf** (the baseline, not a new tool)

- **Time:** not measured
- **Cost:** $0
- **Quality:** no failed check among 58 recorded results (Published). The known miss shows as two passes and three not checked; its written report does say plainly that nothing was added (Published).
- **Verdict note:** the checks are honest about what they ask. They don't ask whether the request was met.

### (a2) Request against acceptance checks, before any work

Claude, one reader · **Verdict: Shelf** (the cheapest useful piece)

- **Time:** not measured
- **Cost:** $0 beyond normal usage
- **Quality:** it flagged 4 of 13: the known miss; one request the build met anyway, though no check covered it; one agreed trim; and one line too vague to check. It did not flag the possible new miss (Tested).
- **Verdict note:** it finds gaps in the brief, not in the work. Only one of its four flags was a miss in the finished work.

### (b) Request against the finished work

Claude, one reader · **Verdict: Shelf**

- **Time:** not measured
- **Cost:** $0 beyond normal usage
- **Quality:** with files from the day the build closed: 7 met, the known miss found, 2 possible misses, 3 can't tell. One of the two possible misses was a false alarm, an order-only change read against a wider request. With today's files the known miss reads as met (Tested).
- **Verdict note:** needs the files from closing day.

### (c) Request, finished work, dated changes and scope

Claude, one reader · **Verdict: Shelf** (the shape to use)

- **Time:** not measured
- **Cost:** $0 beyond normal usage
- **Quality:** 8 met, the known miss found, 1 possible miss, 3 can't tell. The false alarm cleared (Tested).
- **Verdict note:** the planned "stop if it doesn't work" in the known miss's brief explains the miss but does not make the request met. A checker needs to be told that.

**Comparison:** no image.

| | (a) Own checks | (a2) Against checks | (b) Against the work | (c) With changes and scope |
|---|---|---|---|---|
| Known miss found | No | Yes | Yes, on closing-day files only | Yes |
| Possible new miss found | No | No | Yes | Yes |
| False alarms | 0 | 2 | 1 | 0 |
| Can't tell | Not asked | 1 | 3 | 3 |
| Planted miss found | Not tried | Yes | Yes | Not tried |

Tested, apart from column (a), which is Published from the records. The planted miss proves little: the same session wrote it and looked for it.

**Where each miss began**

- **Known miss:** in the brief. A check could pass with nothing added (Tested). A later build met the request (Published, its record).
- **Possible new miss:** in the brief. Its build steps fixed the search to eight kinds of record. The tool's own description lists the same eight, and punch-list items and build questions are not among them (Tested). Whether "every record" was meant to include those is the asker's call, so it stays "possible".

**The side count**

- Of 149 finished briefs, 88 have a headed "Asked for" block. Another 36 show the words only as a bold label, and those were not opened. Since 2026-12-01 it is 29 of 30 (Tested).
- The middle block is 89 words long. 18 of the 88 are under 30 words, and 12 hold no quoted words at all (Tested).

## 05 Use cases

### Now

- When writing a brief, ask of each acceptance check: could this pass with the request unmet? (Assumed, from the known miss.)
- When a request is only a yes to a proposal, paste the proposal into the block (Assumed).

### Later

- Hold a night build to its request from both ends, in the expert reads that already happen before and after a build. First a fresh reader has to repeat this result (Assumed).
- Record where each miss began, and fix the step that loses them. Two cases are too few to show a pattern (Assumed).

### Cannot

- Judge a request that was never written in words that can be checked (Tested: 3 of 13).
- Prove the work runs. This compares words with results; the builds' own tests still have to show they work (Assumed).

## 06 Requirements check

| Speed run | Answer | Path |
|---|---|---|
| arch-renders | **Not this tool's job** | It makes no image or clip (Assumed). |
| family-arcade | **Conceptual path** | A finished game change could be read against its request (Assumed). |
| game-dev | **Conceptual path** | Same (Assumed). |
| maker-build | **Conceptual path** | A build guide could be read against its request (Assumed). |
| revit-model-states | **Not this tool's job** | It reads requests, not models (Assumed). |

## 07 Risks and cover

- **Judging by today's files.** A later fix hides the miss. Shown once (Tested). Cover: read the files at the commit where the build closed (Assumed).
- **A planned stop read as success.** The brief's own fail branch passed its checks (Published). Cover: "stopped as planned, request still open" as its own answer (Assumed).
- **Agreed trims called misses.** Shown once (Tested). Cover: give the reader the dated changes and scope (Tested on that one case).
- **Too literal on wide words.** "Every" and "all" in a request invite findings nobody wants (Assumed). Cover: report such cases as possible, and let the asker settle them.
- **The reader was not independent.** It knew the known miss before it looked (Tested). Cover: repeat with a helper that gets only the request and the result (Assumed).
- **Two records of one request,** if a separate intent file were added. Cover: keep the block as the only copy (Assumed).

## 08 If adopted

- **What gets built:** one question added to the expert read before a build and one to the read after it. No new file type, no new job (Assumed).
- **Dollars:** $0 beyond normal Claude usage (Assumed).
- **Your hours:** none to build; a few minutes to settle any possible miss (Assumed).
- **Proof of done:** a fresh reader, not told which build is which, finds the known miss from closing-day files and a miss planted by someone else, with no more than one false alarm in ten builds (Assumed).

## 09 Sources

- Discovery Brief: Builds That Match What Was Asked - intent.md (intent-md), 2027-01-02. The talk and the outside examples are carried from it, not re-read.
- The test described in section 03, run 2027-01-02, on our own build records and files.
- https://claude.com/resources/articles/the-ai-native-sdlc-playbook (read 2027-01-02): still dated 2026-08-21. Its example review checks finished code against the spec and the plan; `intent.md` is not on that list.
- https://code.claude.com/docs/en/memory (read 2027-01-02): no mention of intent.md.
- This repo: `lab/speed-run.md`, `lab/README.md`, `lab/reports/checkable-agent-contracts-openprose.md` (read 2027-01-02).
- **Not tested, and why:** a fresh checker, and two readers agreeing (this run had no second helper to hand the work to); full usage per check (not metered); the intent-to-spec-to-plan chain on a new build (it would mean running a build); builds from other projects beyond the side count (kept out to protect private details).
