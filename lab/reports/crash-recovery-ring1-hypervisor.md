---
title: "Crash Recovery for a Running Linux Machine - Ring -1 Kernel Surgeon"
type: rd-report
brief: ring1-kernel-surgeon
reviewed: 2026-12-08
test_date: 2026-12-08
test_completed: 2026-12-08
status: draft
tools: [ring1-kernel-surgeon]
report_url: ""
clips: []
clips_home: "No test outputs"
draft: true
---
# Crash Recovery for a Running Linux Machine

## Ring -1 Kernel Surgeon · llm.asm part 04, main branch read 2026-12-08

**Test problem:** Study whether the Ring -1 Kernel Surgeon could keep a stack-owned Linux machine alive through kernel crashes, and what a test would need.

**Test date:** 2026-12-08

**Test completion date:** 2026-12-08

**Rev history:**

0.  **2026-12-08** First report, unattended catch-up

**Report status:** Draft

Evidence key: Tested (we ran it and measured it), Published (from the maker's own documentation), Assumed (our judgment, not yet checked).

## 01 Tech description

A **hypervisor** is a thin layer under the operating system that can pause it and change its memory; chips call that level "ring -1" (Assumed: plain-words summary). This one is 75,424 bytes, built for AMD processors, and runs an unchanged Linux 5.15 on top (Published). When Linux hits a fatal fault in its **kernel** (its core: a bad memory read, a divide by zero, an invalid instruction), the processor hands control to the hypervisor before Linux crashes. A built-in 2-billion-parameter AI model (MiniCPM5-2B, 4-bit) then gives one of three answers: patch the faulting bytes, hand the fault back to Linux, or freeze the machine because a patch would be unsafe. A separate decoder checks any patch before it is written (Published). It is part 04 of one developer's llm.asm collection and about two weeks public (Published).

### How it runs

- **Where:** only on an x86-64 AMD processor with SVM and nested page tables, with `/dev/kvm` and nested virtualisation on; the demo runs in QEMU with 24 virtual processors (Published).
- **Subscription cost:** none; MIT licence (Published). **Cost to run:** the machine's own; retraining would call a paid outside AI service and need graphics cards (Published).
- **How Claude controls it:** `make hv`, a verifier self-test, and scripted QEMU runs from the command line (Published).
- **Needs:** gcc, nasm, grub tools, OVMF firmware, Linux 5.15 headers, and the trained model file (Published). The part's README names the model file but links no download; only part 06 of the collection links weights (Published).

## 02 Findings

The maker's own numbers are strong for a narrow case: 119 of 122 unseen crash scenarios handled correctly and none dangerously, against 20 of 122 for the untrained model, and a full emulated run where three deliberate crashes were patched, one handed back and one frozen safely, with Linux's uptime unbroken (Published). But the tool needs an AMD machine with nested virtualisation and a trained model file that isn't offered for download; this workspace runs on Intel with no `/dev/kvm`, so it could not run here even if that were allowed (Tested). No part of the stack runs on a machine it controls below the operating system. The idea is the keeper: three allowed answers (fix, hand back, stop because unsafe), a separate check before any fix, and training against a verifier that really runs the fix on a throwaway machine. Verdict: **Shelf**, unchanged.

**97.54%** · held-out scenarios passed, 119 of 122, 0 dangerous (Published)

**75,424 B** · hypervisor size (Published)

**No** · AMD SVM or `/dev/kvm` in this workspace (Tested)

### Inputs the workflow must supply

- An AMD Linux machine the stack owns, with nested KVM (Published for the need).
- The trained model file, or a retraining budget (Published).
- A log destination for every decision (Assumed).

### Harness the Total Harness project needs to build

- Nothing for the tool today.
- For the idea: stack-repairer sorts each failure into fix, hand back or stop, with a separate check reading each fix (Assumed).

## 03 Experiment parameters

A desk review: we read the part's README and the repo's front page and licence at the source, and checked this workspace's processor for the hardware the tool needs.

**Test input:** none run.

**The test:** re-check requirements, results, licence and model availability; check whether any run place we have meets the hardware need.

**Capabilities tested:** this workspace's processor and virtualisation support (Tested).

**Capabilities not tested:**

- Building or running the hypervisor, because the lead set this as source-reading only: it is code that runs below the operating system.
- The verifier self-test and QEMU demo, because they need an AMD processor with nested KVM, which this workspace lacks (Tested), and a model file that is not offered for download.

**Output:** none.

**Settings:** none.

**Machines:** this cloud workspace: Intel processor, no SVM or VMX flag visible, no `/dev/kvm` (Tested).

**What we measured:** nothing beyond the hardware check.

**Side checks:** the repo's LICENSE is MIT, dated 2026, in the maker's name (Published). The GitHub page itself refused the fetcher; the raw files were read instead (Tested).

**Saved test files:** none.

## 04 Results by test environment

### Desk review (no hands-on test)

**Verdict: Shelf**

- **Time:** 11.1 s per decision on 24 cores, per the maker's post (Published, from the brief)
- **Cost:** \$0 for the software (Published)
- **Quality:** maker's results: 97.54% test, 98.36% validation, 0 dangerous carry-ons; per kind: memory faults 29 of 32, divide errors 30 of 30, invalid instructions 30 of 30, hand-backs 15 of 15, freezes 15 of 15 (Published)
- **Verdict note:** Not tested: privileged code, read only by rule, and no AMD nested-KVM run place or downloadable model. Come back when the stack owns such a machine with a job that must survive crashes.

## 05 Use cases

### Now

- Nothing for the tool. The three-answer rule can shape stack-repairer's choices today (Assumed).

### Later

- Keep a long night job alive through a driver crash on a stack-owned AMD Linux machine, logging each patch for morning review (Assumed).

### Cannot

- Run on Intel processors, on hosted platforms, or under other kernels than 5.15 as published (Published).
- Repair the cause: the patch skips the faulting instruction (in the divide case the answer just becomes zero) (Published).
- Let Linux use more than one processor while it holds the others (Published).

## 06 Requirements check

- **arch-renders, family-arcade, game-dev:** not this tool's job (Assumed).

## 07 Risks and cover

- **An AI writing into a running kernel's memory:** a wrong patch can leave a machine running on bad data. Cover: throwaway emulated machines only (Assumed).
- **Skipping a fault hides a bug:** cover: treat every patch as an alarm and log it (Assumed).
- **Code below the operating system has full control:** cover: build from source, read it, run only emulated (Assumed).
- **Retraining costs money:** cover: stop at the money line (Published for the paid step).

## 08 If adopted

- **What gets built:** nothing today; on a stack-owned AMD machine, the hypervisor from a pinned commit under its long jobs, with every decision logged.
- **Dollars:** \$0 for the software; the machine belongs to block 11 or 20 (Assumed).
- **Charles's hours:** none (Assumed).
- **Proof of done:** a deliberate test crash is patched or safely frozen, the job carries on, and the log shows the decision.

------------------------------------------------------------------------

## 09 Sources

- Discovery Brief: Crash Recovery for a Running Linux Machine - Ring -1 Kernel Surgeon (ring1-kernel-surgeon), 2026-12-02.
- alesha-pro/llm.asm, `04-ring1-kernel-surgeon/README.md`, `README.md` and `LICENSE`, main branch, read 2026-12-08 through GitHub's raw file host.
- This workspace's processor information, checked 2026-12-08.
