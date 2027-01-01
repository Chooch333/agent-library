---
title: "An Agent You Can Put Inside an App or a Script - fx (Vercel Labs)"
type: discovery-brief
mode: unattended
discovered: 2027-01-01
tools: [vercel-fx]
brief_url: ""
draft: false
---

# An Agent You Can Put Inside an App or a Script - fx

Discovery Brief · 2027-01-01 · unattended first look

Judged for one kind of work: putting a small AI agent inside an app, or calling one from a script, without building the agent from scratch. From the interview "Vercel CEO reveals his Agentic Engineering Workflow" with Guillermo Rauch (David Ondrej's channel). It is a shared YouTube video, read from its transcript only.

Evidence marks: **Published** = from the talk, the maker's pages, another source or our own files, read today. **Assumed** = our judgment. **Inferred** = Claude's own answer to a use-case question, given unattended. Nothing here is Tested.

## What it is

fx is a free, open-source coding agent: a program that wraps an AI model so it can read and change files, run commands, search the web and keep going until a job is done. Vercel Labs makes it, and Rauch says it is the one he uses himself. *Published.*

The same agent can be used four ways: *Published.*

| Way in | What it is for |
|---|---|
| `fx` | Typing to it in a terminal |
| `fx ask` | One request from a script; `--json` returns the answer, token counts and each tool call as data |
| `fx acp` | A code editor that speaks the Agent Client Protocol, a shared plug between editors and agents |
| `libfx` | A code library that puts the agent inside a JavaScript app, with only the tools the app hands it |

**What the talk adds.** *Published, his claims.*
- Rauch wants a small program that stays small: about 6 MB to download and 11 MB installed. He says other agents start fast and grow slow.
- He shows "fx0", a demo that builds web pages, full apps or agents from a prompt. He puts it at roughly 100 lines of code on top of the library. When Vercel first built v0, its own app builder, he says about 90% of the engineering time went into the agent part.
- He keeps a research folder whose instruction file tells the agent where to save each answer, so the answers pile up as files.
- His habit after a job is to ask the agent to explain what just happened, without reading every line of code. He calls it "agentic inquiry".

The talk also covers deepsec, Vercel's separate open-source tool that has agents hunt for security holes in a whole codebase. This brief does not judge it.

The library also saves each step and picks a job up again after a crash, which overlaps the `dbos` and `vercel-eve` rows. *Published.*

## Verdict by tool

| Tool | Verdict | Come back when |
|---|---|---|
| fx | Shelf | an app screen needs an agent that looks things up over several steps, which one plain model call cannot do, or a scripted job needs its own small agent; then a test run beside that plain call and Pi, on the same jobs |

Not Never: it runs on Linux from a script, its licence allows company use, and nothing found rules it out. It is a Shelf because no part needs it today, and the Pi row already covers much of the same job. *Published / Assumed.*

## Where it fits

**Harness:** s06 (make on screen), s07 (check on screen), s10 (iterate alone). Blocks: b06 (planner, builder, checker), b11 (local model server), b16 (one skill per tool pack), b19 (pre-approved command lists, which its permission rules resemble). *Assumed.*

**Stack parts, by id** (*Assumed*):
- **Could sit inside:** cbrain-ui-app, as the agent behind one screen, running on vercel.
- **Could stand beside:** checker, as a second opinion from another model; night-builds and overnight-runner, for one small scripted step.
- **Could use:** cbrain-mcp, project-state-mcp and github-mcp, because it accepts outside tools over MCP (the standard plug for agent tools); and the skills in agent-library, once copied to a folder it reads.
- **Overlaps:** build-chats, which already do this work with Claude Code.

It would replace nothing in the blueprint.

## What we could use it for

**Now** (*Inferred*):
- Nothing with the tool itself.
- Borrow the closing question: after a build, have the agent say in plain words what changed and what now behaves differently.
- Borrow the design rule: an agent placed inside an app gets only the few tools that app hands it, never a general shell.

**Later** (*Inferred*, judged by Tech Scout):
- Ask a waiting stop questions inside cbrain-ui-app: the agent reads only that stop's plan, decisions and build record through two or three read-only lookups, and links what it used. The person still gives the answer.
- A second read of finished work by another maker's model, called from a script, with the result returned as data. The pi-coding-agent and agent-plugins-standard rows already hold this idea; fx is one more route, to be compared on the same builds.
- The agent in front of a local model, once b11 has a machine. Pi is the other route; keep both until a test separates them.

**Cannot:**
- Run on a Claude subscription: no such sign-in is listed. Claude models work only through a metered key or Vercel's AI Gateway (its paid door to many models). *Published / Assumed.*
- Run its command-line program natively on Windows. macOS and Linux only. *Published.*
- Drive a logged-in website by itself. Its web tools only search and fetch pages. *Published.*

**Use-case answers, Inferred** (unattended mode asks no one): (1) Which job: an agent inside an app or script, ahead of a new daily coding tool. (2) Replace Claude Code: no. (3) Worth a test run: yes, when a real job for it exists, side by side with Pi.

## What we checked

| Fact | Finding | Mark |
|---|---|---|
| Who | Vercel Labs, the experimental group inside Vercel | Published |
| Age and use | Announced August 2026; about 4,500 stars; labelled "Experimental. Use at your own risk." | Published |
| Version | 0.0.21, released 2026-12-18 | Published |
| Price | The program is free. Model use is extra, through Vercel's AI Gateway, a ChatGPT, Grok or Google AI Ultra plan, a Gemini key, or another compatible address, including a local model | Published |
| Optional plan | Vercel Pro with "Token Pass": $25 a month together at the normal rate, plus overages and tax, covering up to $100 a month of use on supported models | Published |
| Licence | Apache-2.0 (free to use, including at a company) | Published |
| Runs with no screen | Yes: `fx ask` answers once and exits, with an error code when the request fails | Published |
| Claude models | The command-line program: through the AI Gateway, or Anthropic's own address with a metered key. The library's page shows Claude only through the AI Gateway, so don't assume an existing Anthropic key works there | Published |
| Safety | By default, routine work runs directly and other actions go to a second model that looks for planted instructions or harm. Rules can allow or deny commands | Published |
| Skills | Reads `.fx/skills` and `.agents/skills`, not a plain `skills/` folder or `.claude/skills` | Published |
| Step limit | The command line has one, off by default. The library has none; the app must stop a long run itself | Published |
| Speed claims | 10-microsecond start and single-digit megabytes of memory are Vercel's figures, which InfoQ notes were not independently checked | Published |
| Security notices | One web search found none for fx. The repo's own notices page was not opened | Not checked in full |
| Reading | Transcript, plus 12 web pages, the limit, and built-in web search. The talk's date was not found; its transcript was fetched 2026-10-04 | n/a |
| Tech Scout | Seated on this brief; wrote "Later" above and the row's "could unlock" | n/a |

**Two of the maker's pages disagree.** The permissions page (written for 0.0.20) says tests, builds and package installs run directly. The project's front page says they are reviewed first. Which one 0.0.21 follows is a test question. *Published.*

## What else does this job

- **What the stack does today:** Claude Code does the scripted and overnight work on the subscription. *Published (our files).*
- **`pi-coding-agent` (shelf, tested):** the closest match. Pi is past 1.0, works with more model providers and runs on Windows. It has no permission checks, and our test found no step limit. fx has both built in, plus helpers and outside tools, but is pre-1.0. *Published.*
- **`vercel-eve` (shelf, tested):** Vercel's framework for an always-on agent that remembers and waits for approvals. fx is the smaller piece: one agent, run when called. *Published (our shelf) / Assumed.*
- **`standard-agents` (shelf):** the same idea of handing each agent only the tools its job needs. **`prime-agent` (shelf):** a rewrite of Pi built for runs that last for days. *Published (our shelf).*
- **Claude Code, Codex, OpenCode, Cursor and Cline:** Vercel's own developer kit offers fx beside them as one choice behind a shared interface. *Published.*

## What others are building with it

Searched. Little was found from people who joined it to something else.

- **Flavio Copes** (2026-09-21, updated 2026-12-27) ran fx 0.0.10 in his website's repo on his ChatGPT plan, with screenshots. He would use `fx ask` to check the commands in draft posts, but keeps his editor for daily coding. https://flaviocopes.com/fx/
- **mager** (2026-08-23) planned to put `fx acp` behind his chat bridge, with his notes connected over MCP. He says plainly that he had read the docs and moved nothing yet, so it is not shown working. https://mager.co/blog/2026-08-23-fx-agent-runtime/

T3 Code, a coding app, now lists fx as a built-in choice. Copes says Vercel added it, so it is the maker's own work and not counted here. *Published.*

## Requirements check

arch-renders, family-arcade, game-dev, maker-build and revit-model-states: **not this tool's job**. Claude Code already does the code and file work behind them, and no step of any one asks for an agent inside the product. *Assumed.*

## Risks and cover

- **Breaking changes.** Version 0.0.21 alone lists five, including which skill folders load. Cover: pin one version and rerun the test before moving up. Automatic updates are on by default, so switch them off. *Published / Assumed.*
- **A model decides what is safe.** The maker's page for 0.0.20 lets the default mode push branches and open pull requests; 0.0.21 says only a chat request or the user's own instruction file can permit that. Cover: a deny rule for pushing, no spare keys, and a closed container. Never use full access, which switches off the rules too. *Published / Assumed.*
- **Spending with no stop.** Neither form stops a long run by default, and safety reviews are extra model calls. On Vercel the library pauses near the server's time limit and the next call carries on, so that limit is not a spending stop. Cover: the command line's step limit, the library's `maxDurationMs` setting, an outside timer, and a key with a spending cap. *Published / Assumed.*
- **Private material goes to the model provider.** Each request carries the conversation, instructions and tool output. Cover: public test files until a provider is chosen. *Published / Assumed.*
- **The installer does not check its download,** by Copes' reading of 0.0.10. Cover: fetch the release file and compare its published checksum. *Published / Assumed.*
- **Name clash.** An older tool that shows JSON files is also called `fx`. Cover: call it by its full path. *Published / Assumed.*

## If adopted

- **What gets built:** one server route in an app that runs the library with two or three read-only tools, a time limit and a spending cap; or one script around `fx ask --json` that checks the result itself.
- **Dollars:** $0 for fx. Model use is metered and outside the Claude subscription, so it needs a yes to a monthly figure first.
- **Your hours:** under one, for a model key or sign-in.
- **Proof of done:** the agent answers from its named tools only, a forced failure shows as a failure, a runaway is stopped, and the month's cost stays under the cap.

All *Assumed*, except the price of fx (*Published*).

## Test run, if we do one

- **Test problem:** can fx do one small file job from a script, keep to its rules, and report success or failure correctly?
- **Input:** the made-up files and scripted stand-in model described in the Pi report, so the two can be compared at no cost.
- **Variants:** `fx ask --json` with the default safety mode; the same with deny rules; and the library with two read-only tools. Pi's existing results are the comparison.
- **Questions only a test can settle:** whether a held or failed action still looks like success; whether the step limit works; whether tests and builds are reviewed or run directly; whether the library can reach anything beyond its given tools; whether one of our skills loads from `.agents/skills`.
- **Run place:** the chat workspace, with a local stand-in model. Our Jev test on 2026-12-20 found the AI Gateway blocked from the cloud workspace, so a real model needs that address allowed first.

## Sources

- Talk transcript: "Vercel CEO reveals his Agentic Engineering Workflow", https://www.youtube.com/watch?v=WeiB_gLOdQE
- https://github.com/vercel-labs/fx · its README · https://github.com/vercel-labs/fx/releases (newest releases read) · https://github.com/vercel-labs/fx/issues (list only) · https://raw.githubusercontent.com/vercel-labs/fx/main/sdk/README.md
- https://fx.sh/docs/configure-fx/permissions.md · https://fx.sh/docs/configure-fx/custom-model-connections.md
- https://www.infoq.com/news/2026/10/vercel-zig-fx-agent/ (2026-10-22)
- https://flaviocopes.com/fx.md · https://mager.co/blog/2026-08-23-fx-agent-runtime/ · https://news.ycombinator.com/item?id=49353339 (read in part)
- https://vercel.com/oss/deepsec
- Search title only: https://github.com/vercel-labs/fx0/wiki (the demo from the talk appears to have a public repo; not opened)
- agent-library `lab/README.md`, `lab/speed-run.md`, the `pi-coding-agent` row and report, and the `vercel-eve`, `jev`, `standard-agents` and `prime-agent` rows; cbrain `docs/advisor/stack-briefing.md` (generated 2026-12-28), `concepts/harness-map.md`

All read 2027-01-01.
