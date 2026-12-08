---
tool: Marble Builder (agent skill)
does: "Agent skill that turns a child's age and a confirmed learning goal into one standalone offline HTML experience grounded in the Marble taxonomy, with a browser-scored independent check"
verdict: shelf
verdict_note: "overlaps explainer-maker"
come_back_when: "maybe, when a dean pathway names a step no kids-ed kit fits; then a test run beside explainer-maker"
blocks: [16]
brief: marble-skill-taxonomy
report: learning-pathway-marble
reviewed: 2026-12-08
draft: false
gives: [standalone HTML learning experiences, an adult note with topic ids and mastery evidence]
needs_beside: [marble-skill-taxonomy, a browser to render and check, Claude Code]
waits_on: [marble-skill-taxonomy, a pathway step no kids-ed kit fits]
stack_parts: [kids-ed, dean, chats, b16, s07]
reusable_idea: "Keep supported practice apart from an independent transfer check the screen can score, and never count completion, hints or guesses as mastery"
could_unlock: "Afterward you could fill a pathway step that no kids-ed kit fits, where explainer-maker stops today, with an offline single-page experiment built in a chat from marble-skill-taxonomy's topic, prerequisites and teaching research, rendered and checked in a headless browser, ending on a separate transfer task that the page scores, so the step's mastery check is something to play and not a question (chats, dean, kids-ed, family-players, marble-skill-taxonomy, s06, s07, b16, b17). This needs a side-by-side test showing a Builder page passes the kids-ed kit's own check and its look checks, the headless browser check working in a cloud session, and a place to keep the score that is not one browser. It stays a chat job because each concept needs an adult's approval, so night-builds cannot run it alone (Inferred)"
inferred: [verdict, verdict_note, come_back_when, blocks, gives, needs_beside, waits_on, stack_parts, reusable_idea, could_unlock]
---
## Verdict history
- 2026-12-08 · Shelf (overlaps explainer-maker) · Desk review, no hands-on test: skill file read, not run (learning-pathway-marble report)
- 2026-12-07 · Shelf · Discovery, unattended (marble-skill-taxonomy)
