---
title: "Crash Recovery for a Running Linux Machine - Ring -1 Kernel Surgeon"
type: discovery-brief
mode: unattended
discovered: 2026-12-02
tools: [ring1-kernel-surgeon]
brief_url: ""
draft: false
---
# Crash Recovery for a Running Linux Machine - Ring -1 Kernel Surgeon

Discovery Brief · 2026-12-02 · written unattended (no chat, no questions)

From a shared X post that quotes the maker's own post. It is a video post, read from its caption only, and this brief never describes what the video shows. The caption claims a 74 KB bare-metal hypervisor that runs a 2-billion-parameter AI model below Linux, catches a fatal kernel crash, patches the broken machine code in memory and keeps Linux running with no reboot. The maker's post and repo were found on this pass through the links on the post's page. Tags: Published = from the maker's own documentation or another source checked today. Assumed = our judgment. Inferred = Claude's own answer to a question it would normally ask Charles. Nothing here is tested.

**Verdict · Shelf.** Come back when: **a machine the stack owns runs Linux on an AMD processor with KVM (block 11 or block 20) and a job on it has to survive crashes with nobody watching; then a test run in an emulated machine through lab-run**. The idea inside it (a small model proposes a fix, a separate check approves it, and the model may answer "fix", "hand back" or "stop, this is unsafe") is worth keeping now, apart from the tool. Nothing in the tech itself stops Claude using it: it is MIT-licensed, free, and builds and runs from the command line.

## What it is

**In everyday words** (Assumed: our summary of the maker's README)

- Every computer runs an **operating system** (Windows, macOS, Linux). Its heart is the **kernel**, the part that runs everything else. When the kernel itself makes a fatal mistake, for example trying to read memory that does not exist, it gives up and the whole machine stops. That is a **kernel panic** (Linux's version of the Windows "blue screen"). Whatever was running is lost and the machine must restart.
- A **hypervisor** is a thin layer of software that sits underneath the operating system and can watch it, pause it and change its memory. It is the same kind of layer cloud companies use to run many virtual computers on one physical machine. Computer chips rank software by how much control it has, in "rings": ordinary programs are ring 3, the kernel is ring 0, and a hypervisor sits below that, nicknamed **ring -1**.
- This project is a very small hypervisor (about 75 KB, smaller than a typical photo) with a small AI model built into it. When Linux is about to crash, the processor hands control to the hypervisor first. The hypervisor freezes Linux, shows the AI the exact instruction that failed, and the AI must give one of three answers: **patch it** (overwrite the bad instruction with harmless "do nothing" steps or a safe substitute), **hand it back** to Linux to deal with in the normal way, or **stop** and freeze the machine for inspection when a patch would be unsafe. A separate checker reads the proposed patch before anything is written. Then Linux carries on, never knowing it nearly died; its uptime clock does not reset.
- **A picture to hold on to:** a co-pilot who grabs the controls in the instant before a crash, tapes over the faulty switch, and hands the controls back.
- **The honest catch:** the patch does not repair the mistake, it skips it. In the maker's divide-by-zero case the answer simply becomes zero. The machine keeps running, but the program that made the mistake may now be quietly doing the wrong thing. The demo's crashes are caused on purpose by a test module, inside an emulated machine. (Published for the examples; Assumed for the reading)
- It is part 04 of six in the maker's **llm.asm** collection, billed as "AI where it doesn't belong": tiny AI engines hand-written in assembly, the lowest-level programming language, that run on bare hardware or inside the kernel. (Published)

**For the record, the technical detail** (Published: the part's README)

- A Type-1 hypervisor for AMD processors (AMD SVM with nested page tables, NPT), written in NASM assembly plus C with no standard library; the binary is 75,424 bytes. Linux 5.15 runs unmodified as the guest.
- On a fatal page fault (`#PF`), divide error (`#DE`) or invalid instruction (`#UD`) in the kernel, the hardware traps into the hypervisor before Linux's own crash handler runs. The hypervisor walks the guest's page tables, reads the faulting bytes and registers, runs **MiniCPM5-2B** (4-bit, `Q4_K_M`) across up to 24 processor cores it starts itself, checks the proposed bytes with its own instruction decoder, writes them into guest memory and resumes Linux.
- Linux is kept to one processor (`nr_cpus=1`); the other cores, a 64 MiB working area and the 2 GiB model file are hidden from Linux.
- The model's answer is three fixed lines (diagnosis, action, patch). It must choose `HALT_FOR_DUMP` when, for example, a lock is held.
- Training: 600 crash scenarios whose example answers were drafted by an outside AI service, then fine-tuning (LoRA) and reinforcement learning (GRPO) scored by a verifier that runs each patch in a real Linux kernel under QEMU/KVM.
- Maker's results: on 122 unseen scenarios the trained model passes 97.54% (119 of 122), with no dangerous "carry on" answers; the untrained model passes 16.39%. In the full emulated run, three deliberate crashes were patched, one was handed back and one was frozen as unsafe; the post says a decision took 11.1 seconds on 24 cores.

## Verdict by tool

| Tool | Verdict | Come back when |
|---|---|---|
| ring1-kernel-surgeon | Shelf | A stack-owned Linux machine on an AMD CPU with KVM (b11 or b20) runs a job that must survive crashes unattended; then a test run in QEMU through lab-run |

## Where it fits

- Harness steps: s10 Iterate alone ("runs only when called"): a machine that heals itself keeps a long unattended run alive. (Assumed)
- Blocks: b15 Health check, b11 Local model server and b20 Virtual PC in the cloud, the only places the stack might ever own a Linux machine it controls down to the hypervisor. (Assumed)
- Stack parts: `stack-repairer`, `stack-inspector` and `checker`, as the parts whose job (notice a failure, decide, fix or hand back) this tool does at machine level. (Assumed)
- It would replace: nothing. Every part that runs today sits on hosted platforms (Vercel, GitHub Actions, Supabase, Claude Code cloud), where nobody can slide a hypervisor under the operating system. When those parts fail, the platform restarts them and stack-repairer fixes the cause the next day. (Assumed)

## What we could use it for

- **Now (Inferred):** nothing. No part of the stack runs on a machine it controls at this level.
- **Later:** The three-answer rule (fix, hand back, stop when unsafe), with a separate check before any fix is applied and the fix first tried on a throwaway machine, could shape how stack-repairer decides what to do with a failure, so it stops more often when a fix would be risky instead of guessing (Inferred). If block 11 or 20 ever gives the stack a Linux machine of its own on an AMD processor, the tool itself could keep a long night job alive through a driver crash, logging every patch for review the next morning (Inferred). Separately, the same maker's tiny model engine (part 01) has already been carried by others into a web page and into an experimental operating system; that is a different tool and would need its own look.
- **Cannot:** run on Intel processors (it uses AMD's virtualisation features), on hosted platforms, or under Linux kernels other than 5.15 as published; it cannot let Linux use more than one processor while it holds the others; it cannot fix the root cause of a crash, only skip the faulting instruction; it cannot decide in less than seconds on the maker's hardware. (Published for the requirements; Assumed for the rest)

**Use-case answers, Inferred** (unattended mode asks no one): (1) Who would use it: nobody today; Claude, if the stack ever runs its own Linux machine. (2) Which job: keeping a running Linux machine alive through a kernel crash without a person, and, as an idea, how an automatic repairer chooses between fixing, handing back and stopping. (3) Worth a test now: no; a test only when such a machine exists.

## What we checked

Read today: the saved post (the quoted caption), the post's own page on X with its links, the maker's original post, the maker's reply under the share, the maker's X profile, the four short links on those pages (each resolved by opening it: one to the part's folder in the repo, one to the maker's GitHub profile, and two in replies under the share, to other projects' pages), the llm.asm repo's front page and the part's README, the repo's issue list, and one outside project built on the same engine. Two built-in web searches looked for outside work on the hypervisor and found none. The video was not watched. Eleven pages were fetched in all.

Ground facts: made by Alexey Fateev (`alesha-pro` on GitHub, `@superalesha` on X), a single developer whose profile gives the day job as infrastructure lead and describes a home rig of four consumer graphics cards. The repo `alesha-pro/llm.asm` is MIT-licensed and free; its front page showed 62 commits, 4.1k stars and 625 forks, and the maker's profile showed 4.9k stars (Published: both pages, read the same day). Its oldest open issue is from 2026-11-26 and this part's folder was last changed 2026-11-27, so it has been public for about a week. Claude can drive it with no screen: `make hv`, a verifier self-test, and scripted QEMU runs (Published). It needs an x86-64 AMD processor with SVM and nested page tables, `/dev/kvm` with nested virtualisation turned on, a set of build tools and the target kernel's headers (Published). Whether the trained model file is published for download was not found in the pages read: the README points at a local model file, and retraining would call a paid outside AI service and need graphics cards (Published for the steps; Assumed that the file is not on the pages read). The post's poster is a commentator, not the maker. Tech Scout was seated (Claude in the Tech Scout role) and filled "Later" and could_unlock.

## What else does this job

- **Linux live patching** (kpatch, kGraft, Ksplice, the kernel's livepatch): fixes a running kernel with no reboot, but with a patch a person wrote and tested in advance, not one chosen in the moment. (Assumed: general knowledge, not fetched today)
- **Crash dumps and automatic restart** (kdump, watchdog timers, a platform restarting a failed service): the usual answer; the machine restarts and someone reads the dump later. This is what the hosted platforms under the stack do today. (Assumed)
- **stack-repairer**: what Claude does today; a daily run that fixes the cause of whatever broke, after the fact. (Assumed)
- **Research on AI inside the kernel**: ProbeLogits / Anima OS (a 2026 paper, a Rust kernel that reads a model's next-word scores to judge agent actions), named in the related work of the outside project below. Not read. (Published: the citation only)

## What others are building with it

- **Tesseracted Labs (Konark Modi), LLM.OS**: a page that runs small Qwen models in a browser tab on the device's own processor. Its engine, written in Zig and compiled to WebAssembly, "started as a port of the pure-assembly llm.asm"; joined with a Python sandbox, an optional web search the user must approve, and a small game the model plays at 60 decisions a second. Shown working, with their own measurements dated 27 to 29 Nov 2026 (about 65 to 75 percent of native llama.cpp on the processor). Uses the engine, not the hypervisor. (Published: their page, reached from a reply under the post)
- **tcsenpai, ringzero**: an experimental operating system with a language model and a memory model running inside its own kernel, using llm.asm's engine extended for Qwen3.5, with Python, SQLite and other programs in a sandbox. Beta 0.1.2, runs in QEMU/KVM, 12 stars; shown working by its own test numbers (a sealed test of 722 requests). Uses the engine, not the hypervisor. (Published: its repo README)
- Nobody was found building on the crash-recovery hypervisor itself; two web searches found nothing.

## Requirements check

- **arch-renders:** not this tool's job. (Assumed)
- **family-arcade:** not this tool's job. (Assumed)
- **game-dev:** not this tool's job. (Assumed)

## Risks and cover

- **An AI choosing what to write into a running kernel's memory.** A wrong patch can let a machine carry on with corrupted data instead of stopping. The maker's own test set shows 3 failures in 122, with none dangerous, on crashes made by the maker's own test module. Cover: only ever run it inside a throwaway emulated machine; never on a machine holding anything that matters. (Published for the numbers; Assumed for the cover)
- **Skipping a fault hides a bug.** The machine stays up but the faulting code is now silently skipped. Cover: treat every patch as an alarm to fix the real cause, and log each one. (Assumed)
- **Code that runs below the operating system** has full control of the machine; that is also how the worst malware works. Cover: build it from source, read what is built, run it only in an emulated machine. (Assumed)
- **Retraining costs money** (an outside AI service for training data, graphics cards for training). Cover: stop at the money line; only the published steps that need no account are in scope. (Published for the steps)
- **Narrow fit:** AMD processors only, one Linux version, Linux held to one processor. (Published)

## If adopted

What gets built: nothing for the stack today. If a stack-owned AMD Linux machine appears: the hypervisor built from a pinned commit, run under that machine's long jobs, with every patch logged to Project State for the next morning's review. Dollars: $0 for the software; the machine is block 11's or block 20's cost, not this tool's (Assumed). Charles's hours: none. Proof of done: a deliberate test crash on that machine is patched or safely stopped, the job carries on, and the log shows the decision. (Assumed)

## Test run, if we do one

- The one test problem: build the hypervisor and run its verifier self-test, then boot the emulated demo and trigger each of the five test crashes.
- Input: `make hv`, `python3 verifier/kvm_verifier.py --selftest`, then the maker's QEMU demo script with the test module.
- Variants worth comparing: the three-answer rule as published vs. a stricter one that stops on every kernel crash; one processor vs. several given to the model.
- Questions only a test can settle: does a run place have an AMD processor with nested KVM at all; can the trained model file be had without retraining; how long a decision takes on modest hardware; does it hold on a crash it was not trained on.
- Run place: lab-run in `Chooch333/arch-renders` (a Linux runner, if it offers nested KVM on AMD); the chat workspace probably lacks `/dev/kvm`.

## Sources

- The shared X post's caption (quoting the maker's post), saved by the Post Reader
- x.com/DavidOndrej1/status/2126450586875031837 (the post page and its links) — read 2026-12-02
- x.com/superalesha/status/2126420450737610808 (the maker's original post) — read 2026-12-02
- x.com/superalesha/status/2126451375722614918 (the maker's reply) — read 2026-12-02
- x.com/superalesha (the maker's profile) — read 2026-12-02
- github.com/alesha-pro (reached through the profile's short link) — read 2026-12-02
- github.com/alesha-pro/llm.asm/tree/main/04-ring1-kernel-surgeon (reached through the original post's short link) — read 2026-12-02
- github.com/alesha-pro/llm.asm — read 2026-12-02
- github.com/alesha-pro/llm.asm/issues — read 2026-12-02
- tesseracted.com/experiments-llm-os (reached through a short link in a reply) — read 2026-12-02
- github.com/tcsenpai/ringzero — read 2026-12-02
- unkernel.dev (reached through a short link in a reply; not about this tool) — read 2026-12-02
- Two built-in web searches, 2026-12-02 (nothing found on the hypervisor)
