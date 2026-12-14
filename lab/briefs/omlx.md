---
title: "Fast Local Model Server for Long Agent Sessions on a Mac - oMLX"
type: discovery-brief
mode: unattended
discovered: 2026-12-14
tools: [omlx]
brief_url: ""
draft: false
---
# Fast Local Model Server for Long Agent Sessions on a Mac - oMLX

Discovery Brief · 2026-12-14 · written unattended by the first look (no chat, no questions)

From a shared YouTube video, "oMLX Best Way to Run Local AI on A MAC" (Kai's channel), read from its transcript only; the video itself was not watched. The talk teaches one tool: oMLX, an open-source server that runs AI models on Apple Silicon Macs and is built for coding agents. That tool is the subject here. Tags: Published = checked at the source today. Assumed = our judgment. Inferred = Claude's own answer to a question it would normally ask Charles. Nothing here is tested.

**Verdict · Shelf.** Come back when: an Apple Silicon Mac (32 GB or more of memory) is set aside for block 11 (local model server), or a job needs an open model to run long tool-calling sessions on a Mac. Then a test run.

## What it is

oMLX is a model server for Macs with Apple's own chips (M1 to M5). It runs open-weights models (models anyone can download and run) on Apple's MLX framework. Programs talk to it the same way they talk to OpenAI or Anthropic, through `/v1/chat/completions` and also `/v1/messages`, so Claude Code can point at it without a translation layer. It is managed from a menu-bar app, a web dashboard at `/admin`, or the `omlx` command line. (Published)

- **The problem it solves:** a coding agent sends almost the same long prompt every turn, with only a new tool result at the end. Most local servers treat that near-match as a full mismatch and reread the whole conversation from the start. The speaker describes waiting 20 seconds by about turn 12 and 90 seconds by turn 20 (Kai, from the transcript). (Published as the speaker's account)
- **Its fix, a two-tier cache:** the model's working memory of what it has already read (the "KV cache") is kept in blocks. Recently used blocks stay in RAM (the hot tier). Older ones go to the SSD (the cold tier). A later prompt that starts the same way reloads those blocks instead of recomputing them, even after a server restart. This cuts the wait before the first word appears. It does not make the model write faster once it starts. In the speaker's words, it makes "turn 40 feel like turn one" (Kai). (Published)
- **Also:** it handles several requests at once (continuous batching). It serves several models side by side, unloading the least-used one when memory runs low, and covers text, vision, OCR, embedding, reranking and speech-to-text models. It has tool calling, structured output and MCP tools. It reuses models already downloaded for Hugging Face or LM Studio. A Claude Code mode reports the model's real context window so auto-compact triggers correctly, and sends keep-alives during long prompt reads. There is one-click setup for OpenCode, Codex, Copilot CLI, Pi, Hermes Agent, OpenClaw and others. (Published)
- **Optional extras:** an experimental mode splits one model across two Macs over Thunderbolt. A "Prefill Accelerator" reads long prompts partly on a second Mac, or on a Linux machine with NVIDIA cards, while the model stays on the main Mac. (Published)

## Verdict by tool

| Tool | Verdict | Come back when |
|---|---|---|
| oMLX | Shelf | an Apple Silicon Mac (32 GB or more) is set aside for block 11, or a job needs an open model in long tool-calling sessions on a Mac; then a test run |

## Where it fits

- **Harness:** block b11, Local model server, which does not exist yet. Step s06 Make on screen ("heavy jobs needing a graphics card"), on a Mac instead of a graphics card. Step s10 Iterate alone, because the server can keep serving long unattended agent loops. (Published from the stack briefing; Assumed for the fit)
- **Stack parts today:** none runs a local model, and no Apple Silicon Mac appears among the places things run (cloud tasks, Vercel, GitHub Actions, Supabase, the PC, the iPhone). A Claude Code session (`build-chats`, `night-builds`) would be the client calling its endpoint; claude.ai chats cannot be pointed at a local model. It sits beside the shelf rows that wait for block 11. `local-ai-registry` picks models for NVIDIA cards, which this does not use. `inference-optimisation-skill` tunes a server on a machine with a graphics card; this could be the server it tunes on a Mac (Assumed; whether its method carries over to Apple Silicon is untested). `ods` is a whole-stack installer that also supports Apple Silicon but uses llama.cpp, so it has no SSD-backed prefix cache. (Published for the parts; Assumed for the fit)
- **It would replace:** nothing. It would fill an empty block, on Mac hardware only. (Assumed)

## What we could use it for

- **Now:** nothing. No Mac is in the stack, and nothing runs a local model. (Assumed)
- **Later:** a builder on a Mac under block 11: Claude plans and checks, and an open model on oMLX does the routine edits and test reruns in long unattended loops (s10) without a growing wait each turn and without using the weekly Claude pool. The cloud night runs could reach it only through a tunnel with an API key (see Risks), so it fits best as its own Claude Code session on that Mac. It needs a 32 GB or larger Apple Silicon Mac, bought or rented in the cloud (b20), and a test that its edits pass the checker. (Inferred; Tech Scout)
- **Cannot:** run anywhere Claude runs today. It needs macOS 15 or later on Apple Silicon. The chat workspace, lab-run and the PC are not Macs. It also cannot make a model write faster or smarter. It only shortens the wait before an answer starts. (Published for the requirement; Assumed for the stack)

**Use-case answers, Inferred** (unattended mode asks no one):
1. Who would use it: a Claude Code session on a Mac set aside for block 11, calling it for routine agent work.
2. Which job: long, tool-heavy agent sessions on an open model, the one workload the tool is built for. It is not for one-off chat.
3. Worth a test run now: no. No run place has a Mac. A desk read is all that can be done today.

## What we checked

- **The video:** the transcript (auto captions).
- **Pages read:** the oMLX repo README, release list, security policy and issue search. Two outside write-ups (a GitHub gist and a dev.to post) and one tunnel vendor's blog post. 9 pages fetched with TinyFish, 2 of which failed (one 404, one bot-blocked). Built-in web search used twice. No TinyFish search.
- **Tech Scout:** seated by the night session in full mode; it wrote the Later line and `could_unlock` and corrected the client and tuning lines.

Ground facts (Published):
- **Who makes it:** one developer, Jun Kim (GitHub `jundot`).
- **Age and activity:** launched February 2026 (per the Pinggy post). About 25,700 stars (the video said 18,600), 2,500 forks and 4,253 commits.
- **Version:** latest stable is 0.8.5 (early December 2026). Release candidate 0.8.6rc2 came out 2026-12-13. The project ships several releases a week.
- **Price and licence:** free, Apache-2.0, so a company may use it.
- **Requirements:** macOS 15 Sequoia or later, Apple Silicon M1 to M5, and Python 3.11 to 3.13 for source installs. The fast custom kernels for some model families (GLM, MiniMax, Qwen3.5) come prebuilt only in the DMG app. Homebrew or source installs need full Xcode for them, and without them those models fall back to much slower paths.
- **Runs with no screen:** yes. `omlx serve --headless`, `omlx start` as a background service, and an admin API that works headless with an API key.
- **Safety default:** it refuses to bind to a network address without an API key.

## What else does this job

- Apple's own `mlx-lm` server, which is what oMLX fixes for agent sessions. oMLX itself started from `vllm-mlx`. (Published)
- LM Studio, Ollama or llama.cpp's server on a Mac: general local servers without the SSD-backed prefix cache. (Assumed)
- `ods` on the shelf: a whole local stack (model plus search and tools) on Linux, Windows or Apple Silicon. It is broader but has no cache like this one. (Published from the shelf)
- What Claude does today without it: all work runs on Claude through the subscription; nothing local. (Published from the stack briefing)

## What others are building with it

- **Kevin Sperrine, GitHub gist (no date shown):** Claude Code fully offline against Gemma 4 26B on oMLX's Anthropic endpoint, with an 80-line proxy in between that sets sampling settings and adds tool-use reminders to the system prompt. It auto-starts at boot. Shown as a full config with expected outputs, not a recorded run. (Published)
- **Vilius Vystartas, dev.to, 2026-06-21:** a Mac mini M4 with 24 GB runs the Pi coding agent on oMLX for file edits, tests and deploys, while a cheap cloud model does the planning and hands it work. He swaps between a 9B and a 4B model because both don't fit at once. He lists failures: full chat history crashes the model, and thinking mode must be off. A setup script is given. Shown as a working daily setup, by his account. (Published)
- **Pinggy blog, around August 2026 (dated from the release it names):** oMLX exposed through a Pinggy tunnel so phones and other machines can reach a Mac's model. This is the tunnel vendor's own guide. (Published)

## Requirements check

It serves no listed speed run (arch renders, family arcade, game dev, maker build, Revit model states). This is not this tool's job: none of those needs an open local model, and none runs on a Mac. A Shelf with a when, never a Never. (Assumed)

## Risks and cover

- **Fast-moving releases:** release candidates come out almost daily. A cache bug in Claude Code sessions was fixed only in 0.8.6rc2: a mid-conversation system message made it reread about 137K of 170K tokens every turn. Cover: pin a stable release and confirm in the dashboard that cache blocks build up turn after turn. (Published)
- **Cache resets:** the cache matches on the start of the prompt. A client that reorders its system prompt or tool list between calls gets no reuse. (Published, speaker and README)
- **Network exposure:** a tunnel or LAN bind exposes the model, and "allow inference without API key" lets anyone who can reach it use it. Cover: keep it on localhost, or require a key, before any tunnel. (Published)
- **Security handling:** security reports are reviewed best-effort by one maintainer, with no bounty. The security page lists no published advisories. Turning on `trust_remote_code` runs model code with the server's rights. Cover: leave it off. (Published)
- **Copilot integration:** the speaker could not confirm what the "Copilot" one-click setup targets (Kai). Today's README says it is Copilot CLI. (Published)
- **Model quality:** Claude Code pointed at a local model is no longer Claude. Expect much weaker work, so only for low-stakes jobs. (Assumed)

## If adopted

- **What gets built:** oMLX as block 11's server on a set-aside Apple Silicon Mac, run headless as a background service, with a Claude Code session calling its endpoint for routine work.
- **Dollars:** the software is free. The Mac is block 11's cost and needs Charles's yes.
- **His hours:** none beyond the machine decision.
- **Proof of done:** a 30-turn tool-calling session where the wait before the answer starts stays flat after the first turn, with the dashboard's hot and cold cache panels growing instead of resetting.

## Test run, if we do one

- **The one test problem:** on a Mac, does oMLX keep the wait before an answer starts flat across a 30 to 40 turn tool-calling agent session?
- **Input:** one long agent task (file edits plus tests) on a 9B to 30B coding model sized to the Mac's memory.
- **Variants worth comparing:** oMLX with the SSD cache against the plain `mlx-lm` server; the DMG install (with kernels) against Homebrew without kernels; Claude Code against Pi as the client.
- **Questions only a test can settle:** turn-12 and turn-40 wait times; whether the cache survives a restart mid-task; whether the headless service runs unattended through a night.
- **Run place:** none on tech-review step 4's list today. The chat workspace and lab-run are Linux, and the PC is not a Mac. It would be "my PC" only once an Apple Silicon Mac has a folder connected in that chat. A second route, a rented Apple Silicon Mac in the cloud (b20), needs R&D; its price goes to c-stack as a cost line.

## Sources

- "oMLX Best Way to Run Local AI on A MAC", Kai's channel, transcript saved by yt-relay, read 2026-12-14
- github.com/jundot/omlx (README, releases, security policy, issue search), read 2026-12-14
- gist.github.com/kevinsperrine/0ddcf80d30bf746dad4be60ec78aec9b, "Running Claude Code locally with Gemma 4 on Apple Silicon via oMLX", read 2026-12-14
- dev.to/vystartasv, "Running a local coding agent on a Mac Mini — the actual setup", 2026-06-21, read 2026-12-14
- pinggy.io/blog/omlx_local_llm_server_pinggy, read 2026-12-14
