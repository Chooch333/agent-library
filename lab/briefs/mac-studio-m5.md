---
title: "Local Model Machine for Agent Work - Mac Studio (M5 Max / M5 Ultra)"
type: discovery-brief
mode: unattended
discovered: 2026-12-18
tools: [mac-studio-m5]
brief_url: ""
draft: false
---
# Local Model Machine for Agent Work - Mac Studio (M5 Max / M5 Ultra)

Discovery Brief · 2026-12-18 · written unattended by the first look (no chat, no questions)

From a shared YouTube video, "Apple Just Made the Best Local AI Machine. Do Not Buy It Yet." (Manolo Remiddi's channel), read from its transcript only; the video itself was not watched. The talk is about one product: Apple's new Mac Studio with the M5 Max and M5 Ultra chips, judged as a machine for running open AI models at home, against NVIDIA's RTX 5090 graphics card and DGX Spark. That machine is the subject here. Tags: Published = checked at the source today. Assumed = our judgment. Inferred = Claude's own answer to a question it would normally ask Charles. Nothing here is tested.

**Verdict · Shelf.** Come back when: a test run of oMLX on a rented or borrowed M5 Mac shows which memory size block 11 (local model server) needs, since memory cannot be added later. Then Charles says yes to the price of that size: $5,499 for the base M5 Ultra with 96 GB, or $2,499 and up for an M5 Max.

## What it is

The Mac Studio is Apple's small desktop computer. The 2026 model, announced 2026-08-25 and shipping from 2026-09-22, comes with one of two chips. (Published)

- **M5 Max:** 18-core CPU, up to a 40-core GPU (graphics processor), up to 128 GB of unified memory (one pool of memory shared by the CPU and GPU, so a model can use nearly all of it), up to 614 GB/s memory bandwidth. Base model: 32-core GPU, 36 GB, 460 GB/s. (Published)
- **M5 Ultra:** two M5 Max chips joined into one. Up to a 36-core CPU and 80-core GPU, up to 512 GB of unified memory, 1.2 TB/s memory bandwidth (50% more than the M3 Ultra before it). Base model: 30-core CPU, 64-core GPU, 96 GB. (Published)
- **Why it matters for AI:** each GPU core now has a "Neural Accelerator" for the matrix maths models run on. Apple claims up to 4x faster prompt reading in LM Studio than the M3 Ultra. Two numbers set what a model can do on it: memory size decides how big a model (and how long a conversation) fits, and memory bandwidth decides how fast it writes each word. (Published for Apple's figures; the explanation is standard)
- **Also:** Thunderbolt 5 with RDMA (remote direct memory access), so several Mac Studios can be joined into one memory pool; Apple claims four together run a model up to 3x faster than one. 10Gb Ethernet, a faster SSD, 480 W maximum power. Apple's own frameworks for models are MLX (open source) and the new Core AI. (Published)

**What the talk argues** (Manolo Remiddi, from the transcript): on paper the base M5 Ultra with 96 GB is "the best value machine for local AI", because it costs about the same as an RTX 5090 card but has three times its memory. The gain is not speed but room: several agents at once, and longer conversations, where a 32 GB card fits one. He expects it to be somewhat slower per word than a 5090. He would buy the base Ultra, or an M5 Max with 64 GB on a smaller budget, and says to wait for real measurements before buying, hence the title. He also says macOS itself takes about 12 GB. His speed figures are estimates made before launch, not measurements.

## Verdict by tool

| Tool | Verdict | Come back when |
|---|---|---|
| Mac Studio (M5 Max / M5 Ultra) | Shelf | Charles's yes to the price of a block 11 machine ($5,499 base M5 Ultra 96 GB; $2,499 and up M5 Max); then a test run with oMLX |

## Where it fits

- **Harness:** block b11, Local model server, which does not exist yet; this is the machine the block would run on. Step s06 Make on screen, whose stop is "heavy jobs needing a graphics card". Step s10 Iterate alone, because a machine at home can serve long unattended agent loops. Block b06 Planner, builder, checker, if an open model does the builder's routine half. (Published from the stack briefing; Assumed for the fit)
- **Stack parts today:** none runs a local model, and no Mac is among the places things run (cloud tasks, Cowork, Vercel, GitHub Actions, Supabase, the PC, the iPhone). It would sit beside `build-chats` (a Claude Code session on the Mac would be the natural client). The night's readers (`video-reader`, `post-reader`, `collector`) run in the cloud and could reach it only through a tunnel. (Published for the parts; Assumed for the fit)
- **Shelf rows it completes:** `omlx` waits on "an Apple Silicon Mac for block 11"; this is that Mac. `inference-optimisation-skill` and `local-ai-registry` target NVIDIA cards and do not carry over as is. `ods` supports Apple Silicon. (Published from the shelf)
- **It would replace:** nothing. It would fill an empty block. (Assumed)

## What we could use it for

- **Now:** nothing. Nothing in the stack runs a local model, and buying the machine is a money decision. (Assumed)
- **Later:** once block 11 has this machine, its memory lets one home machine run several open-model workers at once, not one: a Claude Code session on the Mac (`build-chats`) plans and hands routine first-pass reading and builder edits to two or three local agents (`pi-coding-agent`) served by `omlx`, `checker` grades their work, and the session is started and steered from the phone through `claude-code-remote-control`'s outbound relay, so no model server is opened to the internet (b11, b06, s10, s01). Needs Charles's yes to the price, and a test showing three agents at 64K context keep a usable speed and pass the checker. A second route, needing the 512 GB tier: run a downloadable model from another maker (`inkling-2-small`) privately as a second checker (s07, b17); whether it fits in 512 GB is not checked, and the price goes to c-stack as a cost line. Its GPU could also take render jobs beside `blender-cycles-pc` (s06), only for a render engine that runs on Metal. (Inferred, Tech Scout)
- **Cannot:** run Claude itself. A local model on it is an open model, weaker than Claude, so it suits routine work only. It cannot run tools built for NVIDIA's CUDA. Memory cannot be added after purchase, so the size is fixed on the order. (Published for memory and CUDA; Assumed for quality)

**Use-case answers, Inferred** (unattended mode asks no one):
1. Who would use it: block 11, as the machine that serves open models to agent clients, mainly a Claude Code session running on it.
2. Which job: routine first-pass reading and routine builder work in long agent loops, kept off the weekly Claude pool. A second use is render jobs on its GPU (Blender through Metal), which today depend on the PC.
3. Worth a test run now: no. No run place has one, and a test needs the machine bought or rented first.

## What we checked

- **The video:** the transcript (auto captions).
- **Pages read:** Apple's press release and technical specifications page, MacRumors' launch story, Tom's Guide's launch story, the MacStories review, 9to5Mac's review roundup, an Implicator summary of the Tom's Hardware benchmark, a Tom's Hardware report on memory options, and a Wccftech report on lead times. 9 pages fetched with TinyFish, none failed. Built-in web search used 4 times. No TinyFish search.
- **Tech Scout:** seated by the night session (Expert Desk mode B, full) after this draft; it filled the Later line and `could_unlock`, from the stack briefing of 2026-12-16 and the `omlx`, `pi-coding-agent`, `claude-code-remote-control`, `ods`, `inkling-2-small` and `blender-cycles-pc` shelf rows.

Ground facts (Published):
- **Who makes it:** Apple.
- **Age:** announced 2026-08-25, shipping since 2026-09-22; the 512 GB M5 Ultra came in late October 2026.
- **Price (US, Apple's specs page, read today):** M5 Max from $2,499; M5 Ultra from $5,499 (30-core CPU, 64-core GPU, 96 GB, 1 TB). The 36-core/80-core Ultra is $1,300 more ($6,799), and only it takes 256 GB or 512 GB. 96 GB to 256 GB adds $4,000; 512 GB adds $15,500. The 128 GB M5 Max needs the 40-core GPU. Prices rose across the line in 2026 because of a memory shortage.
- **Lead times:** 16 to 18 weeks for the M5 Ultra in mid-September 2026 (into late January 2027). Not rechecked today.
- **Whether a company may use it:** yes; ordinary hardware.
- **Runs with no screen:** a Mac can run headless and be reached over SSH. Model servers for it, such as oMLX, run as background services (from the `omlx` brief). (Published)
- **Measured speed (MacStories, 256 GB M5 Ultra, oMLX):** a mid-size open model (Qwen3.8-Flash-Next, 4-bit) wrote about 108 word pieces ("tokens") a second on short prompts and 60 to 85 with 64K to 256K tokens of conversation behind it; it read a 16K prompt at about 2,900 tokens a second, about 2.5x the M3 Ultra. An RTX 5090 still read prompts about 1.8x faster and wrote about 25% faster, but only for models that fit its 32 GB. Tom's Hardware measured the M5 Ultra writing nearly 4x as fast as a DGX Spark on one dense Qwen model.

## What else does this job

- **An RTX 5090 PC** (32 GB card): faster per word, but anything over 32 GB spills to slow system memory; bigger, louder, hotter. (Published, MacStories)
- **NVIDIA DGX Spark** (128 GB, about 273 GB/s): the speaker puts its bandwidth at under half the M5 Max's; measured slower than the M5 Ultra. (Published)
- **An M5 Max Mac Studio** (up to 128 GB, 614 GB/s) or a Mac mini: the cheaper paths. The speaker suggests a 64 GB Mac mini for under $3,000 at about 307 GB/s, "for most people … more than enough" (Manolo Remiddi); 9to5Mac's launch-week roundup names the new Mac mini as M6, not checked further. (Published as the speaker's account; Assumed for fit)
- **Rented cloud graphics cards or a cloud Mac** (b20): pay per hour, no purchase; a cloud Mac with an M5 Ultra was not checked. (Assumed)
- **What Claude does today without it:** all work runs on Claude through the subscription; the PC's own 4 GB card holds no useful model (from the `local-ai-registry` row). (Published from the shelf and stack briefing)

## What others are building with it

- **Federico Viticci, MacStories, 2026-09-21:** on a 256 GB M5 Ultra, Qwen3.8-Flash-Next served by oMLX became the default model for his personal agents (Hermes Agent, Open Minis on iOS), and he ran it as subagents inside Codex, with a cloud model orchestrating and the local ones doing simpler work, reachable from his phone. Shown working, with measured charts (medians of three passes). He also ran a team of local agents around the clock for 99 days on an earlier Mac Studio to organize research for a long article. (Published)
- **Daniel (@ZONEofTECH), X, 2026-09-21:** ran DeepSeek V4 Flash (a 156 GB model) fully on a 256 GB M5 Ultra and had it build a small game in minutes. Shown in a posted clip (read from the post's text, not watched). (Published)

## Requirements check

It serves no listed speed run as a local model machine (arch renders, family arcade, game dev, maker build, Revit model states): none needs an open local model. Not this tool's job. One side path: as a GPU machine it could take render jobs for arch renders and game dev, but graphics quality (arch renders requirement 4) depends on the render engine and scene, not on the machine. A Shelf with a when, never a Never. (Assumed)

## Risks and cover

- **Price and the memory shortage:** prices rose in 2026 and high-memory options were pulled and returned more than once. Cover: decide the size once, from a test on a rented or borrowed machine if possible, since memory cannot be added later. (Published)
- **Lead times:** months for Ultra builds in the autumn. Cover: check the lead time at Charles's yes. (Published)
- **Size choice:** 96 GB minus about 12 GB for macOS (Manolo Remiddi) holds one mid-size model with room for long context; the 256 GB tier needs the $6,799 chip first. (Published as the speaker's account and Apple's configurator)
- **Not NVIDIA:** tools and recipes written for CUDA, such as the `local-ai-registry` catalog, do not run on it; Mac models use MLX formats. (Published)
- **Reach from the cloud:** the night runs are cloud tasks; a home Mac reached through a tunnel exposes a model server. Cover: keep the server on localhost with a Claude Code session on the Mac, or require a key before any tunnel. (Assumed, as in the `omlx` brief)
- **Model quality:** an open model is not Claude; low-stakes work only, checked by the checker. (Assumed)

## If adopted

- **What gets built:** one Mac Studio as block 11's machine, running oMLX headless as a background service, with a Claude Code session on it calling the local model for routine work.
- **Dollars:** $5,499 for the base M5 Ultra with 96 GB, or $2,499 to about $4,000 for an M5 Max (exact 64 GB and 128 GB prices not checked); electricity at up to 480 W. Needs Charles's yes.
- **His hours:** unboxing and first sign-in, about an hour; then none.
- **Proof of done:** an overnight unattended run in which the local model does a fixed batch of routine first-pass reads, the checker passes them, and the wait per turn stays flat.

## Test run, if we do one

- **The one test problem:** on this machine, does an open model served by oMLX do the night's routine first-pass reading well enough that the checker passes it, at a speed that fits the night?
- **Input:** ten saved transcripts and articles already read by Claude, so the two readings can be compared.
- **Variants worth comparing:** M5 Max 64 GB against base M5 Ultra 96 GB; a 27B dense model against a larger mixture model; one agent against three in parallel (the talk's main claim).
- **Questions only a test can settle:** real words per second at 64K context with three agents running; whether 96 GB is enough or 256 GB is needed; whether the checker passes the local reading.
- **Run place:** none on tech-review step 4's list today. The chat workspace and lab-run are Linux, and the PC is not a Mac. It would be "my PC" only once a Mac has a folder connected in that chat; a rented cloud Mac (b20) needs R&D, and its price goes to c-stack as a cost line.

## Sources

- "Apple Just Made the Best Local AI Machine. Do Not Buy It Yet.", Manolo Remiddi, transcript saved by yt-relay, read 2026-12-18
- apple.com newsroom, "Apple introduces new Mac Studio with M5 Max and M5 Ultra", 2026-08-25, read 2026-12-18
- apple.com/mac-studio/specs, read 2026-12-18
- macrumors.com, "Apple Unveils New Mac Studio With M5 Max and M5 Ultra Chips", 2026-08-25, read 2026-12-18
- tomsguide.com, "Apple just announced the new Mac Studio with M5 Ultra", 2026-08-25, read 2026-12-18
- macstories.net, "M5 Ultra Mac Studio Review: The Dream Mac for Local AI Agents", Federico Viticci, 2026-09-21, read 2026-12-18
- 9to5mac.com, "M5 Ultra Mac Studio reviews: local AI powerhouse", 2026-09-21, read 2026-12-18
- implicator.ai, "Apple M5 Ultra vs DGX Spark Qwen test" (summary of Tom's Hardware's review), 2026-09-21, read 2026-12-18
- tomshardware.com, "Apple pulls $4,000 512GB Mac Studio upgrade option", 2026-03-06, read 2026-12-18
- wccftech.com, "The lead times for Apple's M5 Max Mac Studio now extend all the way to January 2027", 2026-09-15, read 2026-12-18
