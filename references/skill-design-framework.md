# Skill Design Framework (draft v0.2)
*agent-library reference — the method for designing a new skill or agent before its SKILL.md is written.*
*Status: **draft** — designed 2026-09-21 in a Design Assist session, dogfooded on the Inspector and Repairer (BB-2026-09-21-inspector-repairer). Owner: Charles.*

## Terms (locked 2026-09-21, CB-354)

- **Skill** — any written instruction file for one kind of job (every entry in agent-library).
- **Agent** — a skill that runs on its own: a trigger, tools, and nobody steering. A badge on a skill, not a separate category.
- "Role" is retired from Charles-facing text; the old role folder was folded into `skills/` (Build 38, 2026-10-15).

## How to use this

Answer all twelve questions, in writing, before the SKILL.md is drafted. Questions marked **(Agent)** apply only to skills that run on their own. The answers travel in the Build Brief that creates the skill. `SKILL_TEMPLATE.md` and `CONVENTIONS.md` still govern the file's *format*; this framework governs the skill's *design*.

Same three-state rule as the brief-completeness framework: each question is **Answered**, **Defaulted** (standing convention named), or **N/A** (one line why). Silence is a defect.

## The twelve questions

1. **Job and "never."** One sentence for what it does; one sentence for what it must never do.

2. **Split test.** A new skill is justified only if at least one holds: (a) it needs write permission no existing skill has; (b) it must independently check another skill's work; (c) its trigger or cadence cannot share an existing run. File size, comfort, and naming are not reasons — use `references/` or extend an existing skill instead. The reverse also holds: an existing skill that both judges and fixes the same thing gets split (trace: Stack Manager, split into Inspector + Repairer 2026-09-21). Source: ADV-016 (Kavak simple-harness / Sierra don't-over-split).

3. **Write rights.** The exact list of what it may write, recorded in CONVENTIONS.md's exclusive-writes table. It never verifies anything it wrote.

4. **Trigger and runtime (Agent).** Must exist today: invoked by name, a Cowork scheduled task, or a GitHub Actions event. A trigger that depends on something not yet built is a defect (trace: SM-049 — Stack Manager waited two months on the never-built heartbeat-orchestrator).

5. **Where it leaves and picks up work.** Use an existing place — the build shelf (queued plans), the Comms Table (build questions and disclosures), or the Punch List (fixes to the system itself). Never use a Project State project as a queue (trace: the `stack-map` project mixing a suggestion queue with decisions and to-dos). Also answer: when can this skill leave work unfinished, what names one thread of it, and what closes it? Those answers fill its required **Progress tracking** section (`references/thread-checkin.md`), so the Next steps list shows it.

6. **Derived, never copied.** If the skill keeps a picture of something current, it checks the real thing rather than relying on others to report changes (trace: map suggestions — 22 filed, one ever applied, retired 2026-09-21).

7. **Step contract (ADV-017).** Every SOP step states four things: **precondition** (what must be true first), **action** (tool + parameters), **success evidence** (what proves the step worked), **recovery** (what to do when it didn't).

8. **Tool fit (ADV-031).** A fixed multi-call tool sequence the skill repeats every run becomes one bundled tool. Name it in the brief; don't hand-roll it forever.

9. **Safety (Agent).** A receipt so running twice does no harm; an attempt cap; a scope check (the change touched only what it claimed — ADV-019); hold back when unsure rather than act on a plausible guess (ADV-029); a protected list of things it never touches.

10. **Authority tiers.** Auto / needs a brief / what the charter keeps for Charles (money; his keys, sign-ins and clicks; deleting data with no copy or sending in his name; changing his rules). Charles reads a trail, never a queue he must work.

11. **Proof and lifecycle.** One known-answer test in the acceptance run, shown by the build that creates the skill; cost per run and per week (real money flagged). A new skill lands `status: active` (same as experts); pitfalls come only from real traces and are folded into Examples as they happen. If the skill runs on its own, its status light is set on the stack map in the same build.

12. **Registration and naming.** An AGENT.md routing row and a CONVENTIONS.md exclusive-writes row. The name must not collide with a locked term (trace: "auditor" is world-graph's fact-accuracy check, so the finder agent is the Inspector).

## Changelog

- **0.2** (2026-11-27) — Q11: a new skill lands `status: active`; "draft until the first live run" is dropped, and a self-running skill gets its status light in the same build. Charles: "draft until proven" on new skills and Operators, "drop" (decision CB-784; Build 93, BB-2026-11-25-built-means-done). Existing skills marked draft are not flipped.
- **0.1** (2026-09-21) — Initial draft, designed in the Design Assist session that scoped the Inspector and Repairer; each question traces to a real incident or Stack Advisor idea (ADV-016, 017, 019, 029, 031). To be exercised and refined by BB-2026-09-21-inspector-repairer.
