---
tool: Greploop (Greptile's review-until-clean loop)
does: "A free skill that makes a coding agent fix its change and send it back to a separate reviewer, Greptile, until the reviewer scores it 5 out of 5 with no open comments, or five rounds pass"
verdict: shelf
verdict_note: "today's two-round night review covers most of the job, but no expert reads its last fix; a Claude reviewer can be tried with no new bill; Greptile itself is $1 a credit"
come_back_when: "test run: a fresh Claude reader reads the last version of about ten finished night builds whose final fix no expert read, plus copies with a serious fault planted in that fix, and finds serious faults with few false alarms, using no more extra reads than a night has room for; Greptile itself only if that reader falls short and there is a yes to $1 a credit"
blocks: [6, 17]
brief: greploop
report: ""
reviewed: 2027-01-02
draft: false
gives: [a 0 to 5 score on each code change, comments ranked by severity, a fix-and-recheck loop with a round limit]
needs_beside: [a reviewer separate from the builder, a written definition of clean, a check for going in circles, a pull request or branch to review]
waits_on: ["test run"]
stack_parts: [night-builds, overnight-runner, checker, build-chats, stack-repairer, github-mcp, cbrain-ui-app, family-arcade, kids-ed, s04, s07, s10, b06, b17]
reusable_idea: "Work is done when a separate reviewer has nothing serious left to say about the latest version, not when the builder says so, and the builder never closes the reviewer's comments"
could_unlock: "Afterward you could open any night build knowing a fresh reader has read the exact version you are opening, last fix included, both for serious faults and for anything asked for that is still missing. Today the last round of fixes lands with no expert reading it, and a busy night can skip the second read. It joins this loop's finish line with intent-md (the check against the words of the request), overnight-runner and night-builds (the expert read after a build), checker's fresh-reader rule, s07, s10 and b06. First the test run must show such a read finds real faults with few false alarms, and the night's limits on expert reads and fix helpers must leave room for it. Inferred."
inferred: [verdict, verdict_note, come_back_when, blocks, gives, needs_beside, waits_on, stack_parts, reusable_idea, could_unlock]
---
## Verdict history
- 2027-01-02 · Shelf · Discovery, unattended (greploop)
