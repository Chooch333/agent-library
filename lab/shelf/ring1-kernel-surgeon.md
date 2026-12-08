---
tool: Ring -1 Kernel Surgeon (llm.asm part 04)
does: "A 75 KB hypervisor for AMD processors that sits under an unmodified Linux, catches a fatal kernel crash before Linux dies, has a built-in 2B AI model choose to patch the faulting instruction, hand it back or stop safely, checks the patch, writes it into memory and lets Linux carry on with no reboot"
verdict: shelf
verdict_note: "no part of the stack runs on a machine it controls below the operating system"
come_back_when: "a stack-owned Linux machine on an AMD processor with KVM (b11 or b20) runs a job that must survive crashes with nobody watching; then a test run in QEMU through lab-run"
blocks: [11, 15, 20]
brief: ring1-kernel-surgeon
report: crash-recovery-ring1-hypervisor
reviewed: 2026-12-08
draft: false
gives: [a running Linux machine that survives some kernel crashes without a reboot, a logged fix-hand-back-or-stop decision per crash]
needs_beside: [an x86-64 AMD processor with SVM and nested page tables, KVM with nested virtualisation, Linux 5.15 as the guest, the trained model file]
waits_on: ["a stack-owned AMD Linux machine with KVM", b11, b20]
stack_parts: [stack-repairer, stack-inspector, checker, s10, b11, b15, b20]
reusable_idea: "Let a small model propose a fix but give it three allowed answers (fix, hand back, stop because unsafe), check every fix with a separate tool before applying it, and train or tune it against a verifier that really runs the fix on a throwaway machine"
could_unlock: "Afterward you could have stack-repairer sort each failure into fix, hand back or stop-as-unsafe, with a separate check reading each fix and the fix first run on a throwaway Linux machine before it touches the live part (stack-repairer, checker, unkernel, b15, s10), once a run place can start throwaway Linux machines on demand and a test shows the three-way sort stops the risky cases it should (Inferred)"
inferred: [verdict, verdict_note, come_back_when, blocks, gives, needs_beside, waits_on, stack_parts, reusable_idea, could_unlock]
---
## Verdict history
- 2026-12-08 · Shelf (needs an AMD nested-KVM machine and an unpublished model file) · Desk review, no hands-on test (crash-recovery-ring1-hypervisor report)
- 2026-12-02 · Shelf · Discovery, unattended (ring1-kernel-surgeon)
