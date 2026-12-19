---
title: "Always-On Cloud Machine for Agents - Abacus AI SuperComputer"
type: discovery-brief
mode: unattended
discovered: 2026-12-19
tools: [abacus-ai-supercomputer]
brief_url: ""
draft: false
---
# Always-On Cloud Machine for Agents - Abacus AI SuperComputer

Discovery Brief · 2026-12-19 · written unattended by the first look (no chat, no questions)

From a shared YouTube video, "I Gave Local AI and the Cloud the Exact Same Job" (Alex Ziskind's channel), read from its transcript only; the video itself was not watched. The talk gives one long front-end build prompt to two contenders: a 2.8-trillion-parameter open model (Kimi K3) spread across four Mac Studios at home, and Abacus AI's SuperComputer, an always-on cloud machine with an agent built in. The video is sponsored by Abacus. The cloud machine is the subject here. The local half is already on the shelf (`mac-studio-m5`, `omlx`). Tags: Published = checked at the source today. Assumed = our judgment. Inferred = Claude's own answer to a question it would normally ask Charles. Nothing here is tested.

**Verdict · Shelf.** Come back when: Charles says yes to $10 a month ($7 for the first month), then a test run. The test: one long Claude Code build and one GPU render on the machine, with the PC off.

## What it is

Abacus AI SuperComputer (sold on a newer page as "Abacus AI Cloud") is a personal cloud computer that stays on around the clock. You can drive it by typing requests in plain words or work in it directly. (Published)

- **The machine:** a full Ubuntu Linux virtual machine (a computer rented inside the maker's data centre) with 2 vCPU, 8 GB of memory and a disk that keeps its files across restarts. It comes with root access (full control), SSH (logging in from your own terminal), Docker, and any network port. (Published)
- **Around it:** one-click databases (Postgres, Redis), S3-style file storage, a public HTTPS address with a free custom domain, GitHub and AWS/Azure/Google Cloud connections, and scheduled tasks and workflows that run while nobody is watching. (Published)
- **A GPU on demand:** an NVIDIA graphics card with 24 GB of memory, attached by a prompt or one command, for 5 hours a month on Basic or 10 on Pro. (Published)
- **Agents on it:** the maker's own agent and command-line agent, with 100+ models behind one router. Its newer pitch is "bring your own agent": Claude Code, Codex, Antigravity and others are signed in once with the plan you already pay for, and then run on the machine. One-click installs of two always-on agents (Hermes, OpenClaw/"Claw"). (Published)
- **Privacy claims:** each machine is a dedicated, isolated instance, encrypted at rest and in transit, and the company holds SOC 2 (an outside security audit). (Published, maker's claim)

**What the talk shows** (Alex Ziskind, from the transcript): the SuperComputer agent built and served a working Next.js app from the prompt in about 15 minutes. The local four-Mac cluster (2 TB of memory, model split across the four over Thunderbolt 5 with MLX distributed, driven by the OpenCode agent) wrote about 14.7 tokens a second and took about 4 hours for the same app. Ziskind put each Mac at about $16,000 against "10 bucks a month" for the cloud. His verdict: the cloud wins on speed and hosting, and local wins "if your data can't leave the building". He also showed Hermes running on the machine with a model picked from a list.

## Verdict by tool

| Tool | Verdict | Come back when |
|---|---|---|
| Abacus AI SuperComputer | Shelf | Charles's yes to $10 a month (first month $7); then a test run |

## Where it fits

- **Harness:** block b20, Virtual PC in the cloud ("always-on sealed desktop for web work", a subscription). No part of the stack fills it today, and this product matches its description almost word for word. Step s10 Iterate alone: a machine that stays on can run hours-long jobs and schedules with the PC off. Step s06 Make on screen, whose stop includes "heavy jobs needing a graphics card": the GPU hours reach that. Block b03 Wake-up set: its schedules are one more timed-wake place. (Published from the harness map; Assumed for the fit)
- **Stack parts today:** it would stand beside `build-chats`, `night-builds` and `overnight-runner`, which run as Claude Code cloud tasks today. Those tasks start fresh and end, while this machine keeps its disk, services and logs between runs. Its GPU could take render jobs that today need the PC (the `blender-cycles-pc` row). It would not replace `vercel`, where the short serverless parts live. (Published for the parts; Assumed for the fit)
- **Shelf rows it touches:** `rex` names b20 as the "Linux box in the cloud" whose sessions it would show on the phone. `omlx` mentions renting a cloud Mac under b20, which this is not (it is Linux). `vercel-eve` covers always-on agents on serverless, a different route to the same end. (Published from the shelf)
- **It would replace:** nothing. It would fill an empty block. (Assumed)

## What we could use it for

- **Now:** nothing without a purchase. Every job it would take runs today as a cloud task or on the PC. (Assumed)
- **Later:** (1) Afterward a night build that outgrows one cloud task could run to the end with the PC off: Claude Code on the machine keeps the build's files, log and test server on its disk between nights, parks at the step where it stops on a question (a `dbos` workflow in the Supabase the stack already runs) and resumes there once the answer is recorded, with `rex` showing from the phone which session is blocked and the `checker` grading as today (b20, b03, b04, s03, s10, `night-builds`, `overnight-runner`, `build-chats`, `project-state`). It joins the always-on worker that the `dbos` row assumes and nothing in today's stack supplies. First: Charles's yes to $10 a month, then a test that a subscription Claude Code login holds for days on the machine and that it can pull its work from Project State with no door opened in. (2) Afterward a few white-box Blender stills or preview clips a month could render overnight on its 24 GB GPU with the PC off, leaving `blender-cycles-pc` for final frames (s06, b07). First: a test that times one render against the 5 or 10 monthly hours. Left out: its one-click always-on agents (Hermes, OpenClaw), whose models bill outside the subscription and which `vercel-eve` already covers; a home for the Gemini and ChatGPT review route, which Charles chose to keep free on the PC over a paid always-on route (2026-11-25); and any local-model use, which 8 GB cannot hold. The cost side: one more monthly meter, GPU hours that run out, a signed-in session on someone else's server, and one more part for the health check (b15). (Inferred)
- **Cannot:** keep the YouTube intake off the PC. `yt-relay` runs on the PC, and YouTube blocks data-centre addresses more often than home ones (Assumed). It cannot do heavy GPU work past the monthly hours (5 or 10). It cannot hold a big local model in 8 GB of memory. And it does not let Claude itself run anywhere new: Claude Code on it still uses Charles's plan. (Published for hours and memory; Assumed for the rest)

**Use-case answers, Inferred** (unattended mode asks no one; no steer on this item):
1. What it would be: block b20's always-on cloud computer, where long Claude Code builds and scheduled jobs live with the PC off and keep their files between nights.
2. Which job: builds that outlast a single cloud task, a place for small services that need a real machine (a disk, a port, a database), and a few GPU hours a month for render or 3D jobs.
3. Worth a test run now: yes, it is cheap and quick to check. But it costs money, so the test waits on Charles's yes to the monthly figure.

## What we checked

- **The video:** the transcript (auto captions). Sponsored by the maker.
- **Pages read:** the maker's SuperComputer help page, the SuperComputer FAQ (two versions), the Abacus AI Cloud home and pricing pages, the ChatLLM billing FAQ, a Towards AI launch analysis, a MindStudio write-up and an AI Insights News review. 10 pages fetched with TinyFish, none failed (one FAQ address redirected to the home page). Built-in web search used twice. No TinyFish search. The Terms of Service were not read.
- **Tech Scout:** seated in the night run of 2026-12-19 (mode B) for `could_unlock` and the Later line; it read its brief, its four waiting notebook notes, the charter, the lab README, the shelf list and the rows `rex`, `omlx`, `mac-studio-m5`, `vercel-eve`, `blender-cycles-pc`, `claude-code-remote-control` and `dbos`, the stack briefing (generated 2026-12-18) and the harness map's block b20, and searched Project State decisions and lessons.

Ground facts (Published unless marked):
- **Who makes it:** Abacus.AI, an AI company whose enterprise plans start at $5,000.
- **Age:** launched around the start of June 2026 (Towards AI, dated 2026-06-01 on the page). No version number. A young product; how many people use it is not known.
- **Price (cloud.abacus.ai/pricing, read today):** Basic $10 a month (5 GPU hours), Pro $20 (10 GPU hours), $7 for the first month on either plan. Both include 2,000 credits a month for the built-in agent. Cancel any time, and the disk is kept 30 days. The older help and billing pages still say the SuperComputer needs the $20 Pro tier of ChatLLM and costs 1 credit per 5 minutes while running, with auto-shutdown when idle. The two pages disagree; the pricing page is taken as current (Assumed).
- **Whether a company may use it:** sold to businesses, with SOC 2 claimed. Terms not checked.
- **Runs with no screen:** yes. SSH and a terminal are its main ways in, and Claude Code is signed in once and stays signed in.

## What else does this job

- **Claude Code cloud tasks (today):** the night's builds already run this way, on the subscription. They start clean each time and stop at the end, with no lasting disk or port. (Published from the stack briefing)
- **A plain cloud server** (DigitalOcean, Hetzner and the like): the same Linux box with no agent layer. The maker's own comparison puts a similar always-on DigitalOcean machine at $63 a month; cheaper hosts were not checked. (Published as the maker's comparison; Assumed beyond)
- **Rented GPU machines by the hour:** more GPU, no always-on box. (Assumed)
- **A home model machine:** the talk's other contender, already shelved as `mac-studio-m5` with `omlx`. Private and owned outright, but slow on giant models and a large purchase. (Published from the shelf)
- **Vercel:** serverless functions only, with no machine, disk or long runs (the maker's comparison, and today's stack). (Published)

## What others are building with it

- **Alex Ziskind, YouTube, about 2026-09 (this video, sponsored):** used its built-in agent to build and serve a Next.js app from one long prompt in about 15 minutes. He also ran Hermes on it with a chosen model, and paired it with the maker's desktop app. Shown working on screen. (Published)
- Two other write-ups found (Towards AI, 2026-06; MindStudio, 2026-07-31) describe the maker's launch demos, not their own use, so they are not counted. A review summary (AI Insights News, 2026-07-06) reports mixed reviews of the maker on review sites: credits draining faster than expected on the metered products, and slow, email-only support. (Published)

## Requirements check

- **arch-renders:** for requirement 4, graphics quality, there is a path for the render step only. A headless Blender render on the attached 24 GB NVIDIA card, inside 5 or 10 hours a month. Not this tool's job for conventions, storyboard or the motion menu. (Assumed)
- **game-dev:** a path for jobs that need a GPU (3D asset generation, playtests in a browser on the machine), within the monthly hours. (Assumed)
- **family-arcade, maker-build, revit-model-states:** not this tool's job.
- Serving a step rather than a whole speed run is no reason for Never. Shelf with a when.

## Risks and cover

- **Billing pages disagree:** a flat monthly fee on one page, metered credits on another. Cover: confirm the real charge on the first month's invoice, and check that "always on" is not quietly metered. (Published)
- **A login on someone else's machine:** a signed-in Claude Code session (and any GitHub token) sits on a third-party server. Cover: a dedicated account (b21), scoped tokens, and no client files on it. (Assumed)
- **One-click public addresses:** a service can be exposed to the internet by mistake. Cover: keep services private unless a build needs a public page. (Assumed)
- **Small machine:** 2 vCPU and 8 GB of memory suits builds and small services, not big models or heavy traffic. (Published)
- **Support:** reviews say support is email-only and slow. Cover: keep everything in GitHub so the machine can be thrown away. (Published as reviewers' account)
- **Sponsored source:** the talk's 15-minute result came from the maker's own agent on its chosen models, not from Claude Code on the box. (Published from the transcript)

## If adopted

- **What gets built:** one Abacus AI Cloud machine on a dedicated account, with Claude Code signed in. It would be reached by SSH from a build session or a scheduled job, given a place in the stack map as b20, and given a health check like other parts.
- **Dollars:** $10 a month on Basic ($7 the first month), or $20 for 10 GPU hours. Needs Charles's yes.
- **His hours:** about half an hour of his clicks: the sign-up and payment, and the Claude Code sign-in on the machine.
- **Proof of done:** a build that runs on the machine for hours with the PC off, leaves its files and log on the disk, and passes the checker. Plus one render finished on its GPU.

## Test run, if we do one

- **The one test problem:** can a Claude Code session on this machine, started over SSH, carry a long build to the end with the PC off, and can the same machine render a Blender still on its attached GPU inside the plan's hours?
- **Input:** one queued small build brief, and one saved white-box Blender scene with no client details.
- **Variants worth comparing:** Basic against Pro (GPU hours only); Claude Code against the built-in agent on the same brief; the machine against a Claude Code cloud task on the same brief.
- **Questions only a test can settle:** whether "always on" is really flat-priced; whether a subscription Claude Code login holds for days on the box; how long the GPU takes to attach and how fast it renders; whether a cloud task can reach the machine by SSH.
- **Run place:** none on tech-review step 4's list until the machine is bought. Then lab-run in `Chooch333/arch-renders`, or the chat workspace, would reach it by SSH, if their network rules allow it (Assumed).

## Sources

- "I Gave Local AI and the Cloud the Exact Same Job", Alex Ziskind, transcript saved by yt-relay, read 2026-12-19
- abacus.ai/help/chatllm-ai-super-assistant/supercomputer, read 2026-12-19
- supercomputer.abacus.ai/faq and supercomputer.abacus.ai/supercomputer_faq, read 2026-12-19
- cloud.abacus.ai and cloud.abacus.ai/pricing, read 2026-12-19
- abacus.ai/help/chatllm-ai-super-assistant/faqs/billing, read 2026-12-19
- pub.towardsai.net, "Abacus Just Did the Opposite of What Everyone Else in AI Coding Is Doing", Siddhant Nitin Patil, 2026-06, read 2026-12-19
- mindstudio.ai/blog/abacus-ai-supercomputer-always-on-agents, Luis Chavez-Mattos, 2026-07-31, read 2026-12-19
- aiinsightsnews.net/abacus-ai-supercomputer-review, Sara Hayes, 2026-07-06, read 2026-12-19
