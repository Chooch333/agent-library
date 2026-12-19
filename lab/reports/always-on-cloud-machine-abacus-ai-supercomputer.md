---
title: "Always-On Cloud Machine for Agents - Abacus AI SuperComputer"
type: rd-report
brief: abacus-ai-supercomputer
reviewed: 2026-12-19
test_date: 2026-12-19
test_completed: 2026-12-19
status: draft
tools: [abacus-ai-supercomputer]
report_url: ""
clips:
  - env: "SSH reach probe (own script, night run's cloud workspace)"
    anchor: ssh-reach
    file: probe_results.txt
  - env: "Desk re-check (maker's pricing, help and terms pages)"
    anchor: desk
    file: ""
clips_home: "the night run's own cloud workspace only (probe.py, sshprobe.py and probe_results.txt); not kept, and not in this repo. Both scripts are described in full under 03 so they can be rewritten."
draft: true
---
# Always-On Cloud Machine for Agents

## Abacus AI SuperComputer (sold as Abacus AI Cloud) · no version number · Basic $10 / Pro $20 a month

**Test problem:** Find out, for free and without buying the machine, whether the place tonight's builds run (a Claude Code cloud task) could reach an always-on Abacus machine by SSH, and whether today's price and terms still match the Discovery Brief.

**Test date:** 2026-12-19

**Test completion date:** 2026-12-19

**Rev history:**

0. 2026-12-19 · First report, unattended (night run)

**Report status:** Draft

Evidence key: Tested (we ran it and measured it), Published (from the maker's own documentation), Assumed (our judgment, not yet checked).

## 01 Tech description

Abacus AI SuperComputer, now sold on a newer site as "Abacus AI Cloud", is a personal cloud computer that stays on around the clock. It is a full Ubuntu Linux virtual machine (a computer rented inside the maker's data centre) with root access (full control), SSH (logging in from another computer's terminal), Docker, any network port, and a disk that keeps its files across restarts. Around it: one-click databases (Postgres, Redis), S3-style file storage, a public HTTPS address with a free custom domain, GitHub and AWS/Azure/Google Cloud connections, and scheduled tasks and workflows. An NVIDIA graphics card (GPU) with 24 GB of memory can be attached by a prompt or one command, for 5 hours a month on Basic or 10 on Pro. Claude Code, Codex, Antigravity and other agents are signed in once with the plan the owner already pays for; a built-in agent (DeepSeek, per today's pricing page) gets 2,000 credits a month (Published, read 2026-12-19). The brief gives the machine as 2 vCPU and 8 GB of memory (Published, via the brief). The maker, Abacus.AI, launched the product around June 2026; there is no version number and its user count is not known (Published, via the brief).

### How it runs

- **Where:** the maker's servers; reached by SSH, a browser terminal and desktop, or the maker's chat box (Published).
- **Subscription cost:** Basic $10 a month (5 GPU hours), Pro $20 (10 GPU hours), $7 for the first month once per person; cancel any time, disk kept 30 days (Published, pricing page read today). The older help page still says the SuperComputer needs the $20 Pro tier of the maker's chat product and costs 1 credit per 5 minutes while running (Published, read today). The two still disagree.
- **Cost to run:** "$10 a month flat" on the new home page; LLM calls made on the machine with its built-in Abacus key, and the built-in agent past its 2,000 credits, are billed separately (Published).
- **How Claude controls it:** a Claude Code session signed in on the machine, or SSH into it from somewhere else (Published). From tonight's cloud workspace, SSH does not connect at all (Tested, see 04).
- **Needs:** an Abacus account and payment; an agent plan to sign in on the machine; a place to SSH from that allows it (Published for the first two; Tested for the third).

## 02 Findings

Nothing about the machine itself could be run without paying, so the hands-on part of this review tested the other end of the brief's main question: could a Claude Code cloud task, like the ones that run tonight's builds, reach the machine by SSH? It cannot today. The workspace has no SSH client; with one installed from PyPI (`paramiko`), an SSH handshake through the workspace's only way out (an HTTPS proxy, a go-between that every outbound connection passes through) was cut off before the server's greeting, even to github.com, and plain HTTPS to the maker's hosts was refused by the session's network settings. So the brief's "Later" route, where a cloud task hands a build to the machine, needs the machine to pull its own work (from GitHub or Project State) instead of being driven in from a cloud task; or a run place whose network allows outbound SSH. The machine's own pull route was not tested. Price is unchanged today: $10 or $20 a month, $7 the first month. The billing pages still disagree on flat against metered. The terms of service let a company use it and leave what the customer makes with the customer. The verdict stays **Shelf**: the route to adopt is Charles's yes to $10 a month, then the brief's test run with the machine pulling its work, not a cloud task pushing it.

**0 of 4** · SSH greetings received through tonight's workspace proxy, port 22, including github.com (Tested)

**$10 / month** · Basic, unchanged from the brief; $7 the first month (Published)

**5 h / month** · GPU time on Basic (10 on Pro), unchanged (Published)

### Inputs the workflow must supply

- Charles's yes to $10 a month (Published price; Assumed rule).
- A way for the machine to get its work that needs no door opened in: a scheduled job on the machine that pulls queued briefs from GitHub or Project State (Tested that pushing in by SSH from a cloud task fails; Assumed for the pull route).
- A dedicated account and scoped GitHub token for the machine (Assumed, carried from the brief).

### Harness the Total Harness project needs to build

- A pull loop on the machine: a schedule that checks for a queued brief, runs Claude Code on it, pushes the result to GitHub and records it in Project State (Assumed).
- A health check for the machine like other stack parts (b15) (Assumed).
- If anything must reach the machine from a cloud task, a run place whose network allows outbound SSH to the maker's hosts, checked first (Tested that tonight's workspace does not; Assumed for the fix).

## 03 Experiment parameters

We probed, from the night run's own cloud workspace, whether an SSH session can be opened to any host through the workspace's network, and whether the maker's hosts are reachable over HTTPS; then re-checked today's price, billing and terms on the maker's pages.

**Test input:** four hosts on port 22: github.com (a public SSH server known to answer), supercomputer.abacus.ai, cloud.abacus.ai, example.com; and HTTPS to cloud.abacus.ai and the sample machine address shown on the maker's home page. No Abacus account, no sign-in, nothing bought.

**The test:** `probe.py` opens a tunnel request (HTTP CONNECT) to each host's port 22 through the workspace proxy and waits 10 seconds for the SSH greeting (the line an SSH server sends first). `sshprobe.py` installs `paramiko` (a Python SSH library, by exact name from PyPI, in a throwaway folder) and tries a full SSH handshake to github.com and example.com through the same tunnel. `curl` tries HTTPS to the two Abacus hosts.

**Capabilities tested:** whether a cloud task like tonight's can reach an SSH server at all; whether it can reach the maker's hosts over HTTPS; today's price, plans, GPU hours, cancellation and terms.

**Capabilities not tested:** the machine itself, its speed, the GPU and how long it takes to attach, whether a subscription Claude Code login holds for days on it, whether "always on" is really flat-priced, and whether the machine can pull work from GitHub or Project State, because all of them need the machine, which is a paid subscription; whether lab-run (GitHub Actions) can reach it by SSH, because unattended mode runs no workflow.

**Output:** `probe_results.txt` (one line per host and probe).

**Settings:** 10-second wait for the greeting; 15-second banner timeout for the handshake.

**Machines and versions:** the night run's cloud workspace (Linux, Python 3.13, `paramiko` latest from PyPI on 2026-12-19); the maker's pages as read on 2026-12-19.

**What we measured:** proxy answer, bytes received, handshake result and time per host; HTTP result per Abacus host.

**Side checks:** the workspace has no `ssh` command installed (Tested); the proxy answers "Connection Established" to any port-22 request, then sends nothing, so the answer alone does not prove reach (Tested).

**Saved test files:** none kept; they lived only in the night run's workspace (not in this repo).

## 04 Results by test environment

### SSH reach probe (own script, night run's cloud workspace)

probe.py + sshprobe.py · 4 hosts on port 22, 2 Abacus hosts on HTTPS · **Verdict: Shelf**

Output: `probe_results.txt`

- **Time:** about 1 minute in all, including the `paramiko` install (Tested).
- **Cost:** $0 (Tested).
- **Port 22 tunnel, greeting wait:** github.com, supercomputer.abacus.ai, cloud.abacus.ai and example.com each got "200 Connection Established" from the proxy, then no bytes in 10 seconds (Tested).
- **Full SSH handshake:** github.com and example.com both failed, "Error reading SSH protocol banner, connection reset by peer", after about 4.7 seconds (Tested).
- **HTTPS to cloud.abacus.ai and the sample machine address:** refused by the session's network settings (HTTP 403, "this session's network settings don't allow this host") (Tested).
- **Quality:** a clear no for SSH from this run place to any host, not only to Abacus; whether a different run place allows it was not checked (Tested for this place; Assumed beyond).
- **Verdict:** Shelf.
- **Verdict note:** The machine has to pull its own work; a cloud task cannot drive it by SSH today.

### Desk re-check (maker's pricing, help and terms pages)

cloud.abacus.ai, cloud.abacus.ai/pricing, abacus.ai help page, abacus.ai customer terms · **Verdict: Shelf**

Output: none

- **Price:** Basic $10, Pro $20 a month, $7 the first month once per person, upgrade any time with the difference charged at once; unchanged from the brief (Published).
- **GPU:** NVIDIA, 24 GB, 5 or 10 hours a month; the card model is not named (Published).
- **Billing:** the new pages say "$10 a month flat"; the older help page still says Pro tier only and 1 credit per 5 minutes while running, with auto-shutdown unless an "Always On" switch is set. Still unresolved; only the first invoice will settle it (Published).
- **Built-in agent:** DeepSeek, 2,000 credits a month; LLM calls through the machine's own Abacus key bill separately (Published).
- **Licence:** the customer terms give the customer all rights in its data and in what it builds on the platform; the maker may end the service "for its convenience at any time without liability"; data is deleted when the agreement ends (Published).
- **Verdict:** Shelf.
- **Verdict note:** Nothing found today changes it.

No comparison image: nothing was drawn.

## 05 Use cases

### Now

- None without a purchase. Every job it would take runs today as a cloud task or on the PC (Assumed).
- The reach result is usable now: any plan that has a cloud task drive the machine by SSH fails on tonight's run place (Tested).

### Later

- A night build that outgrows one cloud task runs to the end on the machine with the PC off: a schedule on the machine pulls the queued brief from GitHub or Project State, Claude Code keeps the files, log and test server on its disk between nights, parks where it stops on a question, and pushes the result for the checker (b20, b03, s10, `night-builds`, `overnight-runner`, `project-state`, `checker`) (Tested that the push-in route fails; Assumed for the pull route).
- A few white-box Blender stills or preview clips a month on its 24 GB GPU, inside 5 or 10 hours (s06) (Published hours; Assumed for render time).
- A home for small services that need a real machine: a disk, a port, a database (Published).

### Cannot

- Be driven by SSH from tonight's cloud workspace (Tested).
- Hold a big local model in 8 GB of memory (Published, via the brief).
- Heavy GPU work past the monthly hours (Published).
- Let Claude run anywhere new: Claude Code on it still uses Charles's plan (Published).

## 06 Requirements check

- **arch-renders:** requirement 4, graphics quality, has a path for the render step only, a headless Blender render on the 24 GB card inside the monthly hours; not this tool's job for conventions, storyboard or the motion menu (Assumed, carried from the brief; not proven by today's test).
- **game-dev:** a path for jobs that need a GPU, within the monthly hours (Assumed, carried from the brief).
- **family-arcade, maker-build, revit-model-states:** not this tool's job (Assumed, carried from the brief).

## 07 Risks and cover

- **No way in from a cloud task.** SSH from tonight's run place fails for every host. Cover: design the machine to pull its work and push results; open nothing inward (Tested).
- **Billing pages disagree.** Flat on the new pages, metered credits on the old help page. Cover: confirm the charge on the first invoice and set a spending check (Published).
- **The maker can end the service at will** and deletes data when the agreement ends. Cover: keep all work in GitHub so the machine can be thrown away (Published terms; Assumed cover).
- **A signed-in session on someone else's server.** Cover: a dedicated account (b21), scoped tokens, no client files on it (Assumed, carried from the brief).
- **One-click public addresses.** Cover: keep services private unless a build needs a public page (Assumed, carried from the brief).
- **A young product with no version number and slow, email-only support by reviewers' account.** Cover: same as above, everything in GitHub (Published, via the brief).

## 08 If adopted

- **What gets built:** one Abacus AI Cloud machine on a dedicated account with Claude Code signed in, a schedule on it that pulls queued briefs from GitHub or Project State and pushes results back, a place in the stack map as b20, and a health check (Assumed).
- **Dollars:** $10 a month on Basic ($7 the first month), or $20 for 10 GPU hours. Needs Charles's yes (Published).
- **Charles's hours:** about half an hour: sign-up, payment, and the Claude Code sign-in on the machine (Assumed, carried from the brief).
- **Proof of done:** a build the machine pulled on its own schedule, ran for hours with the PC off, left its files and log on the disk, pushed to GitHub and passed the checker; plus one render finished on its GPU (Assumed).
- **What a test would need (money stops):** Charles's yes to $7 for the first month on Basic; his sign-up and Claude Code sign-in on the machine (about half an hour); then the brief's test run, done from the machine itself: one queued small build brief pulled and finished with the PC off, one white-box Blender still rendered on the GPU and timed against the monthly hours, the login checked again after several days, and the first invoice read for flat against metered charges (Assumed).

## 09 Sources

- Discovery Brief: Always-On Cloud Machine for Agents - Abacus AI SuperComputer (`abacus-ai-supercomputer`), 2026-12-19.
- [Abacus AI Cloud, pricing](https://cloud.abacus.ai/pricing), read 2026-12-19.
- [Abacus AI Cloud, home page](https://cloud.abacus.ai), read 2026-12-19 (the FAQ address redirects here).
- [Abacus.AI help, Abacus AI SuperComputer](https://abacus.ai/help/chatllm-ai-super-assistant/supercomputer), read 2026-12-19.
- [Abacus.AI, Customer Terms of Service](https://abacus.ai/customer-terms-of-service), read 2026-12-19.
- [MindStudio, "Abacus AI Supercomputer: Pricing, Access, and What You Actually Get"](https://www.mindstudio.ai/blog/abacus-ai-supercomputer-pricing/), 2026-09-01, read 2026-12-19 (an outside summary of the shared video; adds nothing beyond the brief).
- Built-in web search, once, 2026-12-19. TinyFish fetch only, 6 pages, none failed.
- Not tested, and why: the machine, its GPU, its login, its billing and its pull route all need a paid subscription, and money stops; lab-run's reach needs a workflow run, which unattended mode does not start. The hands-on part tested only whether tonight's cloud workspace can reach an SSH server, which settles the push-in route, not the machine.
