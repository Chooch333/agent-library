---
title: "Night Build Loops and Checks - Claude Code Power-User Tour"
type: rd-report
brief: claude-code-power-user-tour
reviewed: 2026-12-22
test_date: 2026-12-22
test_completed: 2026-12-22
status: draft
tools: [claude-code-power-user-tour]
report_url: ""
clips: []
clips_home: "Private lab outputs, Build Chats project doc lab-outputs/night-build-loops-claude-code-power-user-tour/test-files.md (stop-check.sh, deny.json, run log, read-only CLI checks); not in this repo"
draft: true
---
# Night Build Loops and Checks

## Claude Code power-user features (NDC Oslo 2026 tour) · Claude Code 2.1.354 in the night's cloud session (2.1.355 on npm today)

**Test problem:** Check, for free and without a sign-in or a model call, whether the three features the brief picked for unattended runs (`/goal`, hooks and `permissions.deny`) exist in the Claude Code the night runs on, and whether a check script can work as a Stop hook that refuses a false "done".

**Test date:** 2026-12-22 · **Test completion date:** 2026-12-22

**Rev history:** 0 · 2026-12-22 · First report, unattended

**Report status:** Draft

Evidence key: Tested (we ran it and measured it), Published (from the maker's own documentation), Assumed (our judgment, not yet checked).

## 01 Tech description

A technique tour, not a new product: a conference talk walking through about 40 lesser-used Claude Code commands, settings and habits, in four groups: set up once (a lean CLAUDE.md, `@path` imports, `.claude/rules/`, `permissions.deny`, a status line), daily habits (`/rewind`, `/btw`, `/context`, `/compact`, `/goal`, worktrees), the platform layer (hooks, skills with scripts, `/batch`, `/loop`, a shared `.mcp.json`, headless `claude -p`) and uses beyond code (a notes vault, daily and weekly planning skills). Claude Code is Anthropic's coding agent; it runs in a terminal, an editor, the desktop app and cloud sessions (Published, transcript via the brief). The talk is one snapshot of a fast-changing command list, from NDC Oslo 2026; said once here.

Terms used below: a **hook** is a command Claude Code runs itself at a set moment (before or after a tool call, or when Claude tries to stop), so it runs every time instead of being an instruction Claude may skip. A **Stop hook** runs when Claude is about to end its turn; if it exits with code 2, Claude is told to keep working. **`permissions.deny`** is a list in the settings file of files and commands Claude may never read or run. **Headless** means run by a script with no screen (`claude -p`).

### How it runs

- **Where:** inside Claude Code, which the night already runs in: this run is a Claude Code cloud session, version 2.1.354 (Tested, `claude --version`).
- **Subscription cost:** none beyond the Claude subscription the stack already pays (Published, brief).
- **Cost to run:** $0 for settings and hooks; `/goal` loops spend the weekly usage pool by the turn (Assumed).
- **How Claude controls it:** settings files and slash commands; headless with `claude -p`, `--settings`, `--max-turns`, `--max-budget-usd`, `--permission-mode` and `--include-hook-events` (Tested, flags listed by `claude --help` and the program itself).
- **What it needs:** a settings file the session loads at start; for checks, the code checked out where the hook's commands can run (Tested, see 02).

## 02 Findings

All three features the brief picked are in the Claude Code the night runs on, and two of them are already in use in this very session by the platform: its settings file carries a Stop hook (a git check) and a `permissions.deny` list of ten entries. `/goal` is there as "Set a goal Claude checks before stopping", taking a condition or `clear`, and Claude Code also has a built-in cap on how many times in a row a Stop hook may refuse "done", which the brief asked for as a risk cover. A stand-in Stop hook script that runs fixed check commands refused "done" when its check failed (exit 2, in 9 ms), let it through when the check passed, and stood down on the second try as the program advises. The gap is where the hook would live: night sessions change repos through the GitHub connector, with no local checkout (this session's folder is not a git repository), so a hook placed in a repo's `.claude/settings.json` never loads, and a hook that runs `npm test` has no code on disk to test. The route to adopt is therefore not "add hooks to repos" but a session-level settings file loaded at start, with the checker's commands run against something the session can reach (a lab-run workflow, or the connector's own read-back). Whether hooks fire on connector tool calls, and how `/goal` judges its condition, still needs one real session with model turns, which tonight's rules do not allow. Verdict: **Shelf**, unchanged.

**3 of 3** features the brief picked are present in Claude Code 2.1.354 (`/goal`, hooks with Stop, PreToolUse and PostToolUse events, `permissions.deny`) (Tested)

**2 of 3** already run in the night's own cloud session, set by the platform: one Stop hook, a deny list of 10 entries (Tested)

**0** repos the night changes are checked out on disk, so repo-level hooks and test commands cannot run as things stand (Tested)

### Inputs the workflow must supply

- A stop condition written into each build brief, testable by a command ("the smoke tests pass and the page returns 200").
- The checker's commands as one script a hook can call, with an exit code.
- A place for that script to run against the changed code: a lab-run workflow or a local checkout.

### Harness the Total Harness project needs to build

- A session-level settings file (user settings or `--settings`) that the night's sessions load at start, holding the Stop hook and the deny list; repos alone cannot carry it while edits go through the connector.
- The checker's commands packaged as that script.
- A turn cap: `/goal`'s condition plus the Stop-hook block cap, set on purpose rather than left to the default.

## 03 Experiment parameters

We read the installed Claude Code without signing in or calling a model, and ran a stand-in Stop hook script on hand-made hook inputs.

| | |
|---|---|
| **Test input** | Claude Code 2.1.354 as installed in the night's cloud session; npm's listing of `@anthropic-ai/claude-code`; hand-made Stop hook inputs. |
| **The test** | `claude --version` and `claude --help`; a search of the program for the `/goal` command, hook event names and the Stop-hook cap; a read of the session's settings file; a stand-in Stop hook (`stop-check.sh`) fed four inputs; a stand-in settings file with a deny list checked as valid JSON. |
| **Capabilities tested** | `/goal` present; hook events present; Stop-hook exit-2 refusal and its stand-down; a Stop hook and deny list in a cloud session's settings; headless flags; whether night sessions have the repos on disk. |
| **Capabilities not tested** | Whether `/goal` stops on a real pass or ends early, and how it judges its condition; whether hooks fire on connector (MCP) tool calls; whether a hook can tell a helper's call from the lead session's; whether `permissions.deny` blocks a `.env` read in a live session; usage-pool cost of each variant. All need a session with model turns, which spends usage; tonight's run spends nothing. The maker's docs pages could not be opened (no fetch tool; the host is blocked from the workspace). |
| **Output** | Run log of four hook inputs; the CLI and program reads. |
| **Settings** | Stop hook as a bash script reading the hook input on stdin; check command passed in `CHECK_CMD`. |
| **Machines and versions** | The night's cloud workspace (Linux, Node 22), Claude Code 2.1.354. |
| **What we measured** | Exit code and time of each hook run; presence or absence of each feature. |
| **Side checks** | npm latest version (2.1.355, modified today); licence field ("see licence in README"). |
| **Saved test files** | `stop-check.sh`, `deny.json`, run log and CLI reads, in the Build Chats project doc `lab-outputs/night-build-loops-claude-code-power-user-tour/test-files.md` (private). |

## 04 Results by test environment

### Claude Code 2.1.354, night cloud session (read-only and stand-in hook)

Cloud workspace · no sign-in, no model call · **Verdict: Shelf**

- **Time:** 7 to 9 ms per hook run; about 10 minutes for the whole test (Tested)
- **Cost:** $0 (Tested)
- **Quality:** the hook refused "done" on a failing check (exit 2 with a message back to Claude), passed on success, and stood down when `stop_hook_active` was set; `/goal`, the hook events, the block cap and the headless flags are all present (Tested). Live behaviour in a session not run.
- **Verdict:** Shelf
- **Verdict note:** technique; only `/goal`, hooks and `permissions.deny` bear on unattended runs, and none is in use by the stack yet. Come back for the brief's test run, now with a session-level settings file, since repo-level hooks cannot load without a checkout.

## 05 Use cases

### Now

- Run `/context` once in an empty cloud session per daily task to see what loads at start (Assumed, from the brief).
- Write the checker's commands as one script with an exit code; it serves a hook later and a lab-run job today (Assumed).

### Later

- A session-level Stop hook on night builds that runs that script and refuses "done" until it passes, with the block cap set (Assumed).
- `/goal` with a written stop condition on one queued build (Assumed).
- PreToolUse hooks on connector writes for the shape check and event log three shelf rows wait on, once a test shows hooks fire on MCP calls (Assumed).

### Cannot

- Repo-level hooks or test commands on night builds as they run today: the repos are not on disk (Tested).
- Screen and keyboard features (Ctrl+G, Ctrl+S, `/voice`, `/color`, `/focus`, agent view) do nothing for unattended runs (Assumed, from the brief).

## 06 Requirements check

| Speed run | Answer | Path |
|---|---|---|
| arch-renders | **Not this tool's job** | It is how build sessions run, not a render step (Assumed). |
| family-arcade and game-dev | **Conceptual path** | `/goal` with "the game loads and the smoke test passes" as its stop condition; a Stop hook running the build, once the code is reachable from the session (Assumed). |
| maker-build and revit-model-states | **Not this tool's job** | (Assumed) |

## 07 Risks and cover

- **A Stop hook that keeps refusing burns the usage pool.** Cover: Claude Code's own block cap, and the `stop_hook_active` stand-down (Tested present); set the cap on purpose (Assumed).
- **The stand-down weakens the check:** a hook that steps aside on the second try lets a still-failing build end. Cover: have the hook write its failure into the night's run note, so a false "done" is visible (Assumed).
- **Hooks run shell commands with the session's access.** Cover: hook scripts kept readable in one home, behind the same deny list (Assumed).
- **`--bare` mode skips settings hooks.** Cover: never launch night sessions with `--bare` if hooks carry the checks (Tested, flag text).
- **The platform's own settings file is protected from edits** (its deny list covers it). Cover: put the stack's hooks in a separate settings file, not that one (Tested).

## 08 If adopted

- **What gets built:** the checker's commands as one script; a session-level settings file with a Stop hook running it and a deny list for key and env files; a stop-condition line in build briefs; one test night build run three ways (usual loop, `/goal`, `/goal` plus Stop hook).
- **Dollars:** $0 beyond the subscription.
- **Your hours:** about one, reading the result (Assumed).
- **Proof of done:** one night build whose log shows the hook's command output, `/goal`'s check passing, and no read of a denied file.

------------------------------------------------------------------------

## 09 Sources

- Discovery Brief: Night Build Loops and Checks - Claude Code Power-User Tour (claude-code-power-user-tour), 2026-12-22.
- Talk: "What Claude Code Can Do That You Haven't Tried", NDC Oslo 2026, https://www.youtube.com/watch?v=P3TCZ2xrvbo (transcript, via the brief).
- Claude Code 2.1.354 as installed in the night's cloud session: `claude --version`, `claude --help`, program strings, read today.
- npm listing of `@anthropic-ai/claude-code`, read today (2.1.355).
- Goal command docs: https://code.claude.com/docs/en/goal (title seen in search today; page not opened).
- Hooks reference: https://code.claude.com/docs/en/hooks-reference (title seen in search today; page not opened).
- Goal command changelog entry: https://claude.com/changelog/claude-code-goal-command (title seen today).
- **Not tested, and why:** any live session behaviour (`/goal` judging, hooks on connector calls, deny list blocking a read, usage cost), because each needs model turns and tonight's run spends nothing; the maker's pages could not be opened from the workspace.
