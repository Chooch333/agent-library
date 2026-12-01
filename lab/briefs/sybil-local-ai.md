---
title: "Running Open Models Fast on Your Own Graphics Card - Sybil inference skill and Local AI registry"
type: discovery-brief
mode: unattended
discovered: 2026-12-01
tools: [inference-optimisation-skill, local-ai-registry]
brief_url: ""
draft: false
---
# Running Open Models Fast on Your Own Graphics Card - Sybil inference skill and Local AI registry

Discovery Brief · 2026-12-01 · written unattended by the first look (no chat, no questions)

From two shared X posts by the same account, 0xSero, both text only. The first points to an agent skill that makes a local AI model server run faster; the second, two days later, points to the same maker's registry of tested recipes for running a model on a given graphics card, and tells the reader to have an agent submit one. Same maker, same subject (running open models on your own hardware), two different tools, so one brief covers both. Tags: Published = checked at the source today. Assumed = our judgment. Inferred = Claude's own answer to a question it would normally ask Charles. Nothing here is tested.

**Verdicts · both Shelf.** Come back when: a local model server (block 11) exists on a machine with a graphics card, and a job needs an open model that Claude cannot do.

## What it is

Two pieces from Sybil Solutions for running open-weights AI models (models whose files anyone can download and run) on your own machine instead of at a provider. (Published)

- **Inference optimisation skill.** A `SKILL.md`-style agent skill that teaches a coding agent such as Claude Code to "hill-climb" a local model server: make it faster one measured step at a time. The agent first computes the theoretical ceiling (the fastest the hardware could possibly go, from memory bandwidth and compute), then changes one setting at a time, runs each candidate between two control runs to beat run-to-run noise (typically 5 to 10%), logs every result including failures, and only calls a setting "best" after long-context checks (finding exact "needles" planted in a long document) and a load test pass. It ships small Python and bash scripts: a benchmark for any server that speaks the common OpenAI-style interface, a ceiling calculator, a run queue and a memory watchdog. Works with any engine (vLLM, SGLang, llama.cpp, ExLlama). (Published)
- **Local AI registry** (local.sybilsolutions.ai). For each graphics card, which model to run and exactly how: pinned model files, pinned engine image, settings. A recipe is only listed after a run on that card passes six checks: it loads, chats, reasons, calls tools, holds its context window, and writes at 15 tokens a second or more (a token is a word-piece). Recipes are never hand-written; a script rents the card, runs the checks, writes the recipe only if all pass, and destroys the machine. The catalog is a free JSON file anyone can read; small SDKs print the launch command for a card. (Published)

The skill's own results table claims, for example, a laptop chip going from 43.6 to 53 tokens a second for one user and a crashing four-card server going to 229 tokens a second, each measured by the maker on named hardware. (Published as the maker's claims)

## Verdict by tool

| Tool | Verdict | Come back when |
|---|---|---|
| Inference optimisation skill | Shelf | a local model server (block 11) runs on a machine with a graphics card and a job needs it faster |
| Local AI registry | Shelf | its free catalog shows a recipe that passes on a card the stack already has, or block 11 gets a machine with a bigger card; then a test run |

## Where it fits

- Harness: block b11 Local model server, the piece that does not exist yet. Step s06 Make on screen, whose stop is "heavy jobs needing a graphics card". (Published from the harness map; Assumed for the fit)
- Stack parts today: none runs a local model. The nearest neighbour is the open-weights model row on the shelf (`inkling-2-small`), which waits for a job that needs an open model. These two tools would sit underneath that row: the registry picks the model and launch for a card, the skill tunes it. `chats` would be the client that calls the server. (Published for the parts; Assumed for the fit)
- It would replace: nothing; it fills an empty block. (Assumed)

## What we could use it for

- **Now:** nothing runs a local model, so nothing to tune. The registry's catalog could be read today to answer "which open model runs on card X, and how fast", at no cost. (Assumed)
- **Later:** (Tech Scout, Inferred) two steps on, an open model tuned on a graphics card the stack owns could take routine first-pass reading in the night's runs off the weekly Claude pool (`post-reader`, `video-reader`, `collector`; the habit the `agent-usage-habits` row measures), or serve as a second checker from a different maker beside Claude (`checker`, s07), the job the hosted `inkling-2-small` row names at a per-token price. The PC's graphics card (the one `blender-cycles-pc` renders on) has 4 GB, so the first free step is reading the registry's catalog for any recipe that passes on a card that small; if none does, block 11 needs a bigger card before either tool matters. Ash Hart's collection (`ashhart-skills`) carries 22 more skills for tuning local model servers, a second route for the same tuning step.
- **Cannot:** run anything without a machine that has a graphics card; the skill expects shell access to the machine that serves the model. (Published)

**Use-case answers, Inferred** (unattended mode asks no one): (1) Who would use it: a Claude Code session on the machine that would host block 11. (2) Which job: pick and tune the first open model the harness runs locally. (3) Worth a test run now: no, not before block 11 has a machine.

## What we checked

The two saved post texts and linked repo pages; the skill's `SKILL.md`; the registry's site; both repos' issue lists; one news write-up (AlphaSignal, 2026-11-17). Built-in web search three times. Tech Scout was seated on this brief (catch-up, 2026-12-01) for `could_unlock` and the Later line.

Ground facts (Published): both MIT-licensed. The skill is about two weeks old (write-up 2026-11-17, first issue the same day), 643 stars, 61 forks, no releases, contributors listed as Claude and 0xSero. The registry is older (open issues back to 2026-10-14), 254 stars, 82 forks, 32 open issues. The registry pays a $50 bounty per missing recipe to whoever submits it. Claude can run both with no screen: the skill is plain instructions plus command-line scripts; the registry is JSON plus scripts.

## What else does this job

- Each engine's own tuning guides (vLLM, SGLang, llama.cpp), read by hand. (Assumed)
- Ready-made local runners such as Ollama or LM Studio that pick defaults for you, without the measured hill-climb. (Assumed)
- What Claude does today without it: nothing local; every model call goes to Claude on the subscription. (Published from the stack briefing)

## What others are building with it

Searched; found no independent user report. The posts themselves are the maker replying to two people who benchmarked or ran a model with the skill; the results are not shown in the posts. The AlphaSignal write-up restates the maker's claims and notes that a "$100,000 in value" figure from the author is not documented. The registry is read by the Omarchy Local AI plugin (a Linux desktop add-on), but that plugin's contract is described in the registry's own repo, so it is not an outside report. (Published)

## Requirements check

It serves no listed speed run (arch renders, family arcade, game dev); not this tool's job. That is a Shelf with a when, never Never. (Assumed)

## Risks and cover

- The registry's `lab.py try` rents a graphics card on Vast or RunPod: that costs money. Cover: reading the catalog is free; any run on a rented card waits for Charles's yes to the figure. (Published that it rents; Assumed for the cover)
- The skill's scripts run long jobs and kill processes on the host. Cover: only on a machine set aside for block 11. (Published that it does; Assumed for the cover)

## If adopted

What gets built: block 11's first server, with its model and launch taken from the registry and tuned with the skill. Dollars: none for the software; the machine is block 11's cost. His hours: none beyond block 11. Proof of done: a ledger showing the tuned server against its own ceiling, with the long-context check passed.

## Test run, if we do one

The one test problem: the first open model block 11 needs, on its card. Input: the card's name. Variants worth comparing: the registry's recipe as-is against the same recipe after one hill-climb pass. Questions only a test can settle: how far below the ceiling the recipe starts; whether the gain survives the long-context check. Run place: none on tech-review step 4's list has a graphics card today; only the ceiling arithmetic could run in the chat workspace.

## Sources

- The two shared X posts' text, saved by the Post Reader, read 2026-12-01
- github.com/sybil-solutions/inference-optimisation-skill (README, `skills/inference-optimisation/SKILL.md`, issues), read 2026-12-01
- github.com/sybil-solutions/local-ai-registry (README, issues), read 2026-12-01
- local.sybilsolutions.ai, read 2026-12-01
- alphasignal.ai news item, 2026-11-17, read 2026-12-01
