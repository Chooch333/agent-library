# Build Brief — BB-2026-12-28-adv-148-builder-checks-objection-facts

**Plan id:** 53bd2fad-4d23-40b2-9016-23796b45936a (Project State, project cbrain)
**Build:** unnumbered (Stack Advisor)
**Seated:** revision 1, report CB-1099, seats ai-system-design
**Overnight:** yes · **target_repo:** Chooch333/agent-library · **after:** none

**What this is:** three short text additions to the night run's revision step, so a builder checks the fact behind an expert's instruction before applying it.
**What I'll do:** edit one skill page, read it back, mark the idea done.
**What you'll do:** Nothing — click Declined on the Stack screen to stop it

## Current state going in
### Asked for
- Stack Advisor idea ADV-148, "Let night builds turn down an expert's mistaken instruction". Anthropic says Opus 5.6 sometimes stops or gives way when another agent objects, even if the objection is not valid. Night builds run on Opus 5.6 since 2026-12-22 (CB-999).
- Checked live 2026-12-28: `skills/night-run/SKILL.md` v0.14.4 step 5a tells the revision builder "Change only what the instructions name" and gives it no way to say an instruction rests on a wrong fact. The 14 night-revision notes of Dec 22-28 report none refused as mistaken. Near case, Dec 7 (WG-331 to WG-333): an instruction was applied, the builder's own check then showed a problem with it, and round two took it out.
- Trimmed to text in one file: no new job, count, card or email. TH-198 stands: an objection is a revision instruction, applied the same night, and nothing reaches Charles.

## Receiving chat
The night runner.

## Scope
In: `skills/night-run/SKILL.md`, step 5a only, plus its version and changelog. Out: every other step, skill, expert brief and dot.
**Stack Flow:** no change, because no running part is added or moved.
**Cost:** $0; a few more lines read per night on the Claude plan.

## Directive
Find each anchor by its words; each occurs exactly once in v0.14.4.
1. Step 5a, Revision loop, inside the quoted builder prompt, right after "Change only what the instructions name." add:
   "Before applying each one, open what it is about and check the fact it rests on. If that fact is wrong, leave that part as it is; if a check you run afterwards proves it wrong, put that part back by a forward commit. Either way list it in the note under 'Not applied': the instruction, the fact that is wrong, and what you opened or ran that shows it. Only a wrong fact counts: disagreeing with a judgment or a preference, or finding the work hard, is not a reason. An instruction marked 'restated' has been through this once: apply it."
2. Step 5a, Round two, right after "(its `night-revision` note and commits)." add:
   "Where the note lists a part under 'Not applied', the seat opens what the builder cites, then drops that part or restates it, saying what it read. A restated part goes to the round-two builder marked 'restated'. A part not applied is not counted as applied or reverted in the Log line."
3. Step 5a, Leftovers, right after "An objection still standing after round two," add: "a part the round-two builder did not apply,"
4. Version 0.14.5, `updated` date, and one changelog line naming ADV-148, TH-198 and report CB-1099.
5. Last step: in Chooch333/cbrain `docs/advisor/LEDGER.md`, mark the ADV-148 row `addressed` ("done for you — built YYYY-MM-DD, BB-2026-12-28-adv-148-builder-checks-objection-facts").

## Acceptance
1. The file read back on main holds each of the three passages exactly once.
2. Nothing else in step 5a changed (the page with the additions removed equals the version before, apart from version, date and changelog).
3. The LEDGER row reads `addressed`.

## Pasteable prompt
> Execute Build Brief BB-2026-12-28-adv-148-builder-checks-objection-facts. Fetch the plan from Project State (project cbrain) by its title. Read Chooch333/agent-library AGENT.md, references/charter.md and skills/orchestrate-build/SKILL.md and follow them. Answer forks yourself; stop only at the charter's gates.