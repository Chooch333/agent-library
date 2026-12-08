---
tool: Ash Hart's agent skills (Mythos Mode and 40 others)
does: "Collection of 41 agent skills that make a coding agent show its evidence; the headline, Mythos Mode, ends every work report with Checked, Broke it and Not checked lines and has a script that fails a 'fixed' claim with no shown failure"
verdict: shelf
verdict_note: "idea worth borrowing; repo shows no licence"
come_back_when: "test run: the receipt idea written in our own words into one build's checker report; copying files waits for the repo to add a licence"
blocks: [6, 16, 17]
brief: ashhart-skills
report: evidence-receipt-ashhart-skills
reviewed: 2026-12-08
draft: false
gives: [a three-line evidence receipt for work reports, a reply check that flags unsupported done claims, a repo phone-home scan]
needs_beside: [a build report format to carry the receipt, a checker step that reads it]
waits_on: ["a licence on the repo (for copying files only)"]
stack_parts: [checker, night-builds, build-chats, inspector, agent-library, s07, b06, b16, b17]
reusable_idea: "A check counts only if you have seen it fail: end every 'done' with what was checked, how it was broken, and what was not checked"
could_unlock: "Afterward you could have the night builds' checker send back any 'done' that shows no failing check, so a build reaches a Launch or Merge card only with Checked, Broke it and Not checked lines that the inspector and the after-build seats can read instead of redoing the proof (checker, night-builds, overnight-runner, inspector, s07, b06, b17), once one test run shows the receipt catches a claim the current checker passed (Inferred)"
inferred: [verdict, verdict_note, come_back_when, blocks, gives, needs_beside, waits_on, stack_parts, reusable_idea, could_unlock]
---
## Verdict history
- 2026-12-08 · Shelf (idea worth borrowing; repo still shows no licence) · Tested: own receipt check on one night build's done receipt, 3 of 4 passes had no shown failure (evidence-receipt-ashhart-skills report)
- 2026-12-01 · Shelf · Discovery, unattended (ashhart-skills)
