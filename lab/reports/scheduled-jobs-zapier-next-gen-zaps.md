---
title: "Scheduled Jobs That Keep Running After the Chat Closes - Zapier MCP and Next Gen Zaps"
type: rd-report
brief: zapier-next-gen-zaps
reviewed: 2026-12-13
test_date: 2026-12-13
test_completed: 2026-12-13
status: draft
tools: [zapier-next-gen-zaps]
report_url: ""
clips: []
clips_home: "Test kit (scripts, run logs and the package and price checks) in the private Chooch333/arch-renders repo, lab/scheduled-jobs-zapier-next-gen-zaps/test-kit.md; not in this repo"
draft: true
---
# Scheduled Jobs That Keep Running After the Chat Closes

## Zapier MCP and Next Gen Zaps · Zapier SDK 0.135.1 and SDK CLI 0.98.1 (npm) · durable library `@zapier/zapier-durable` 0.19.0, run locally

**Test problem:** Study whether the job shape behind Next Gen Zaps (fixed code steps, one judgment step, retries and an approval stop) works and can be driven by Claude with no screen, and settle what a hosted Zap would cost to run.

**Test date:** 2026-12-13

**Test completion date:** 2026-12-13

**Rev history:**

0.  **2026-12-13** First report, unattended (night run)

**Report status:** Draft

Evidence key: Tested (we ran it and measured it), Published (from the maker's own documentation), Assumed (our judgment, not yet checked).

## 01 Tech description

Zapier connects web apps to each other and now offers a layer built for AI agents (Published). **Zapier MCP** is a hosted MCP server (MCP, Model Context Protocol, is the standard Claude uses to call outside tools) that reaches more than 10,000 apps and 90,000 triggers and actions, with Zapier holding the app logins; it speaks Streamable HTTP only (Published, re-read today). **Next Gen Zaps** (open beta) are workflows an agent writes as code and Zapier runs on its own servers on a schedule, a webhook or an app event, with step-level run history, versions and **agentic management**, which diagnoses a failed run and prepares a fix that you approve or let it apply (Published, re-read today). A Next Gen Zap's code is a `defineDurable` workflow from Zapier's `@zapier/zapier-durable` library: named steps that run once each and are replayed from a journal, retries with back-off, waits, and callbacks that pause the run until someone answers (Published: the library's README). The **Zapier SDK** and its CLI drive all of this from code (Published). The SDK and every package under it are in open beta at version 0.x, where a minor release can break things; the durable library is pre-1.0 and has been on npm since 2026-02-13 (Published).

### How it runs

- **Where:** hosted Zaps run on Zapier's servers (Published). The durable library also runs fully on your own machine with no Zapier account, keeping its journal on local disk (Tested), or on your own servers with Zapier keeping the journal ("push mode") (Published).
- **Subscription cost:** Free plan $0 with 100 tasks, Zapier MCP, the SDK and Next Gen Zaps limited to 1 action per Zap; Professional from $19.99/month (750 tasks, multi-step Zaps, webhooks, agentic management); Team from $69/month (Published, re-read today).
- **Cost to run:** a **task** is Zapier's billing unit. Next Gen Zap runs use tasks from the same plan as other Zaps: 1 task per app action and 1 per outside call made from code; building, testing, publishing and draft test runs use none (Published, re-read today). MCP tool calls are free until 2027-01-05 12 pm ET, then 1 task per successful call; each successful SDK call is 1 task, failed calls and setup requests are free (Published). The local durable run cost $0 (Tested).
- **How Claude controls it:** the SDK CLI installs from npm and runs with no screen (Tested: `zapier-sdk --help` with no sign-in). Its beta surface carries the whole Next Gen Zap lifecycle: create, validate, publish with a trigger, run, read runs and versions, and agentic management settings (Tested: SDK README and CLI help). The CLI command is `npx zapier-sdk`, from the `@zapier/zapier-sdk-cli` package; the unscoped npm package `zapier` is an unrelated 2022 placeholder, so `npx zapier` is not it (Tested). Any real call needs a one-time sign-in (`zapier-sdk login`, or a token or client credentials) (Published); without one, `list-apps` failed (Tested).
- **Needs:** a Zapier account signed in once by a person, and each app connected once in Zapier, for anything hosted (Published). Node.js for the SDK and the library (Tested).
- **Licence:** the SDK, CLI and SDK MCP packages are not open source; using them means accepting Zapier's Terms of Service (Tested: the packages' LICENSE file). The durable library is MIT (Tested: package metadata). Company use is on Zapier's commercial plans; Zapier is SOC 2 Type II (Published).

## 02 Findings

The job shape behind Next Gen Zaps works, and Claude can drive it with no screen. A made-up daily digest written with Zapier's own durable library (three fixed steps, one judgment step standing in for a model call, an approval stop, a send step) ran fully in the cloud workspace with no account: each step ran once across six separate processes, a failed judgment step retried and passed, the run paused at the approval and finished when it was answered, and a step broken on purpose (a renamed field) carried on in the same run once the code was fixed, without re-running the step before it (Tested). Each process took under 0.3 s (Tested). On the hosted side, the maker's pages settle the brief's billing question: Next Gen Zap runs use tasks like any Zap; only building, testing and publishing are free (Published, re-read today). So a hosted job's price is the plan, $0 for a one-action Zap and $19.99/month once it needs more steps or agentic management, and nothing hosted was run because it needs a sign-in. Two smaller corrections to the brief: the CLI is `npx zapier-sdk`, and the SDK is under Zapier's terms, not an open licence (Tested). One new route: the SDK's **trigger inboxes** (stable tier) let code pull a queue of app events and acknowledge each one, so a night job could read an outside event without Zapier holding any key to the stack's own stores (Published; fit Assumed). Route to adopt: copy the shape into the stack's own timed jobs now, and use a hosted Zap only for an app the stack has no door for, after a sign-in and a yes to the price. Verdict: **Shelf**.

**6 of 6** step and replay checks passed on the local run: no step re-ran after it finished, across separate processes (Tested)

**$0 and under 0.3 s** per run step on the local durable run; 17.2 s to install the SDK and CLI, 1.1 s for the durable library (Tested)

**1 task** per app action or outside call on a hosted Next Gen Zap run; building and draft tests free (Published)

### Inputs the workflow must supply

- The job written as named steps: fixed code for reading and shaping, one step for the judgment a model makes, one approval stop before anything is sent.
- For a hosted Zap: a Zapier sign-in, each app connected once in Zapier, a trigger (schedule, webhook or app event) and a plan that covers its tasks.
- For the local shape: a place to keep the journal (a folder, or a small database for more than one worker) and a scheduler that resumes waiting runs.

### Harness the Total Harness project needs to build

- A step journal for the stack's own timed jobs (a GitHub Actions or Vercel job), so a job that fails partway resumes at the failed step instead of starting over; the durable library's local mode shows the pattern (Assumed).
- One approval stop that pauses a job and resumes it from the answer, sitting with the stop-alert routes already on the picture (Assumed).
- If a hosted Zap is ever adopted: a free-plan test from a chat with agentic management set to suggest fixes, not apply them (Assumed).

## 03 Experiment parameters

We tested the code shape a Next Gen Zap is made of, run locally with Zapier's own library, and inspected Claude's control route to the hosted service with no sign-in. The brief's three-way comparison (a hosted Zap against a GitHub Actions script and a Claude Code cloud task) did not run, because the hosted variant needs a Zapier sign-in.

**Test input:** a made-up three-line digest (an overdue item, a newsletter, a failed build). No real accounts or data.

**The test:** (1) `npm install --ignore-scripts` of `@zapier/zapier-sdk` 0.135.1 and `@zapier/zapier-sdk-cli` 0.98.1 in a throwaway folder, then their README, licence and CLI help read with no sign-in; (2) `@zapier/zapier-durable` 0.19.0 installed the same way, and a 40-line script written for this test that defines the digest with `defineDurable` and the local `FilesystemClient`, then driven from separate processes: start, resume, answer the approval, resume, resume again; (3) the same with the "shape" step broken, then fixed mid-run; (4) the same with the step left broken.

**Capabilities tested:** steps run once and are replayed from the journal; retry of a failed step; an approval stop that survives process restarts; a fix to the code carried into a run already under way; Claude's control route (package names, CLI, method list, licence).

**Capabilities not tested:** a hosted Next Gen Zap, its tasks per run, agentic management's diagnosis and proposed fix, Zapier MCP from a chat, trigger inboxes, and a real model in the judgment step (each needs a Zapier sign-in, an app connection or an API key; none is allowed in an unattended run). The brief's comparison against a GitHub Actions script and a cloud task (needs the hosted variant to compare against).

**Output:** run logs and step counts, kept in the test kit.

**Settings:** judgment step `maxAttempts: 3`, `retryDelaySeconds: 1`; approval callback `timeoutSeconds: 3600`; journal on local disk.

**Machines and versions:** cloud workspace, Linux, Node.js 22.23.5, npm 10.9.9; `@zapier/zapier-sdk` 0.135.1 (published 2026-12-11), `@zapier/zapier-sdk-cli` 0.98.1, `@zapier/zapier-sdk-mcp` 0.34.1, `@zapier/zapier-durable` 0.19.0.

**What we measured:** times each step ran, time per process, install time and size, whether the run finished with the right output.

**Side checks:** pricing, the Next Gen Zaps page and the Zapier MCP docs re-read today (prices, task rules, limits, status). The Next Gen Zaps page now also says Zapier can suggest swapping an AI step that keeps making the same decision for a fixed step (Published).

**Saved test files:** `Chooch333/arch-renders` (private), `lab/scheduled-jobs-zapier-next-gen-zaps/test-kit.md`: both scripts, the run logs and the desk checks.

## 04 Results by test environment

### Durable library run locally in the cloud workspace (the Next Gen Zap code shape)

`@zapier/zapier-durable` 0.19.0 · local journal · no account · **Verdict: Shelf**

- **Time:** 161 to 282 ms per process (start or resume); the whole digest finished in five processes plus the approval (Tested)
- **Cost:** $0 (Tested)
- **Quality:** every check held. The first two steps ran once each across all processes; the judgment step failed once, retried and passed; the run waited at the approval through two resumes and finished with the right two lines once it was answered; a further resume returned the same result with nothing re-run. With the shape step broken, the run retried it with growing back-off and did not re-run the step before it; once the code was fixed, the same run carried on (Tested). Left broken, it was still retrying after four attempts in about 5 s; it was not run to the end (Tested).
- **Verdict note:** the pattern works and is MIT. It has no scheduler of its own, so the stack would still resume waiting runs itself (Published); worth copying into the stack's own jobs, no Zapier needed.

### Zapier SDK and CLI, no sign-in (Claude's control route to hosted Zaps)

SDK 0.135.1 · CLI 0.98.1 · **Verdict: Shelf**

- **Time:** 17.2 s to install, 105 MB on disk (Tested)
- **Cost:** $0; nothing ran on Zapier (Tested)
- **Quality:** the CLI runs with no screen and lists the full Next Gen Zap lifecycle under its beta tier; agentic management is in the experimental tier, with a switch for applying fixes without approval (Tested: CLI help and README). Every real call needs a sign-in (Published); `list-apps` with none failed (Tested).
- **Verdict note:** drivable by Claude once a person signs in once; the licence is Zapier's terms.

### Hosted Next Gen Zap built from a chat through Zapier MCP (brief variants a to c)

Not run · **Verdict: Shelf**

- **Time / Cost / Quality:** untested; needs a Zapier sign-in and app connections. Price per run is now settled from the maker's pages: 1 task per app action or outside call; building and draft tests free (Published).
- **Verdict note:** run in a with-you review on the free plan, with fixes set to wait for approval, when a job needs an app the stack has no door for.

## 05 Use cases

### Now

- Write the stack's own repeating jobs in this shape: named steps that run once, one judgment step, an approval stop, resume from the failed step (Tested shape; use Assumed).

### Later

- A hosted Zap as the door to an app the stack cannot reach, after a sign-in and a yes to the plan (Assumed).
- An outside event waking a parked night job by reading a trigger inbox: the night job pulls and acknowledges the events itself, so Zapier holds no key to the stack's stores (Published method; fit Assumed). Each inbox message's task cost is not stated on the pages read (Assumed: unknown).

### Cannot

- Run a hosted Zap without a Zapier sign-in and app logins held by Zapier (Published).
- Share one Zapier MCP server with others below the Team plan (Published).
- Use agentic management or more than one action per Next Gen Zap on the free plan (Published).

## 06 Requirements check

| Speed run | Answer | Path |
|---|---|---|
| arch-renders | **Not this tool's job** | It moves data between business apps; it makes no renders (Assumed). |
| revit-model-states | **Not this tool's job** | Same (Assumed). |
| family-arcade | **Not this tool's job** | Same (Assumed). |
| game-dev | **Not this tool's job** | Same (Assumed). |
| maker-build | **Not this tool's job** | Same (Assumed). |

It serves no listed speed run, so it waits for its blocks (5, 15, 19) or for an app the stack has no door for (Assumed).

## 07 Risks and cover

- **Fixes applied with no one checking.** Agentic management can apply fixes without approval (Published). Cover: keep the approval setting on (Assumed).
- **Breaking changes.** The SDK is at 0.x with a published rule that a minor release can break; the durable library is pre-1.0 (Published). Cover: pin exact versions (Assumed).
- **Costs start later.** MCP calls use tasks from 2027-01-05, and every hosted run action uses tasks now (Published). Cover: stay on the free plan for any test; spend waits for a yes to the monthly figure (Assumed).
- **A third party holds the app logins and sees the data that passes through.** Cover: test only with made-up or low-risk accounts; keep personal mail on the existing door (Assumed).
- **Terms, not an open licence, for the SDK.** Installing it means accepting Zapier's Terms of Service (Tested). Cover: the durable library (MIT) is enough for copying the pattern (Tested).

## 08 If adopted

- **What gets built:** now, the step-journal pattern in one of the stack's own timed jobs; later, one Zapier MCP connection and one hosted Zap for an app the stack cannot reach, fixes set to wait for approval.
- **Dollars:** $0 for the pattern (Tested for the local run); $0 for a one-action hosted Zap on the free plan; $19.99/month once a job needs more steps or agentic management (Published).
- **Your hours:** none for the pattern; the one-time Zapier sign-in and app connections for a hosted Zap, then answering proposed fixes now and then (Assumed).
- **Proof of done:** a stack job that fails partway resumes at the failed step without redoing earlier ones; for a hosted Zap, a month of runs with no missed or doubled run and every failure fixed or turned into a proposed fix (Assumed).

## 09 Sources

- Discovery Brief: Scheduled Jobs That Keep Running After the Chat Closes - Zapier MCP and Next Gen Zaps (zapier-next-gen-zaps), 2026-12-13.
- https://zapier.com/pricing (re-read 2026-12-13: plans, task pool, Next Gen Zaps and MCP and SDK billing)
- https://zapier.com/workflows (re-read 2026-12-13: build and test free, per-action and per-call tasks, fix approval, AI-step swap)
- https://docs.zapier.com/mcp/home (re-read 2026-12-13, last modified 2026-12-09: limits, modes, SOC 2)
- npm packages `@zapier/zapier-sdk` 0.135.1, `@zapier/zapier-sdk-cli` 0.98.1, `@zapier/zapier-sdk-mcp` 0.34.1, `@zapier/zapier-durable` 0.19.0, installed and inspected 2026-12-13 (README, licence, CLI help); `zapier` 0.0.1 checked on the registry.
- The talk, the outside write-ups and the plugin repo: carried from the brief, not re-read.
- Billing disagreement in the brief: settled by the maker's pricing and Next Gen Zaps pages above (runs use tasks; building, testing and publishing do not). The third-party start date for run billing was not re-checked.
- Not tested: a hosted Next Gen Zap, agentic management, Zapier MCP from a chat, trigger inboxes and a real model call (a sign-in, app connection or API key would be needed); see section 03.
- Test kit: `Chooch333/arch-renders` (private), `lab/scheduled-jobs-zapier-next-gen-zaps/test-kit.md`.
