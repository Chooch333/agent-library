---
name: app-build
description: 'Walks one of Charles''s web apps from idea to a live release, start to finish, with four stops for him. Use when a message starts "Build app:" (any chat, mid-chat included), or when a chat continues an App Build run. Reads the app''s PLAN.md first and picks up at the next open step. The app''s domain team (its captain and content experts, its Operator''s record read) says what the app is and proposes its shape; product and engineering experts decide layout, look and build; Screen Maker makes the prototype and screens; the checker grades acceptance checks. Not for one screen (New screen:), whether to build at all (office hours), or shaping one build (Design Assist).'
version: 0.1.5
status: active
triggers: ["Build app: <app> (a message that starts with it, any chat, mid-chat included; new or existing app, e.g. Build app: Ed App)", "no phrase: a chat that continues an App Build run (the run's card or PLAN.md is already in the chat) keeps going under this skill"]
dependencies: [screen-maker, expert-desk, checker]
owner: Charles
updated: 2026-12-28
requires: [references/thread-checkin.md, references/project-state.md]
source: 'Stack Work chat "Grow experts on the spot", 2026-12-08. Approved spec "App Build workflow — draft 3" (Charles, 2026-12-08: "1) yes"; decisions EB-683, EB-680, EB-692, EB-694; seat reports EB-685 product-design, EB-686 ai-system-design). Written by the skill-authoring seat.'
wiring:
  runs: with-you
  starts: "\"Build app: <app>\" at the start of a message, in any chat, mid-chat included; any chat can pick a run up from the app's PLAN.md"
  runs_in: claude-chat
  reads: [the app's repo (PLAN.md, DESIGN.md, docs/, code), the app's live site, the domain's Operator mandate and its Project State project, agent-library experts]
  writes: ["the app's repo: PLAN.md, docs/plan/, docs/acceptance/ (rubric.md, features.json), docs/design/ build briefs; a grey-box sketch on a branch", "an artifact page: the plan page", "project-state on the app's project: decisions, judgment calls, build-brief plans, one lessons note per release", "the Next steps card", "cbrain workflows row app-build (its card)"]
  stack: []
  origin: yours
  label: App Build
---

# App Build

**Rules (always; these hold on every turn of the run):**
1. **PLAN.md first.** Every turn of the run, in every chat, starts by reading the app's `PLAN.md` status block (resume rule, How step 0). Nothing is built that the plan doesn't name; a screen the plan doesn't name is a change (rule 5), never a quiet addition. [EB-685 risk 2; EB-686 item 5]
2. **Four stops, no more.** Charles is asked only at the four stops (release 1), or two (later releases), plus a money stop for anything paid and the one-yes grow of a missing domain captain inside stop 1. Everything else Claude drafts, decides, files labelled Inferred and logs. He corrects; he never fills a form. [EB-686 item 2; charter 1, 3, 20; EB-669 item 4]
3. **The domain team says what the app is.** Its captain and content experts are seated before anyone drafts; its Operator's mandate and project decisions are read as the record, never seated, never sign off. End users are never asked. The app's scope and the measures that judge a release are the domain team's, set in the domain brief and carried forward; App Build and the product experts write them down and shape them, never choose them. [EB-683; EB-686 item 4; EB-694]
4. **Traced.** requirement → flow → screen → build item → acceptance check, by id, in PLAN.md. A requirement with no check, or a screen with no requirement, is a defect found before the stop that shows it. [spec, Rules]
5. **Change control, two tiers.** Claude picks and names the tier in PLAN.md's change log. *Patch* (words, styling, a bug fix): fixed and noted, no rewind. *Structural* (a requirement, a flow, data or privacy, scope): back to the earliest step it touches, then forward again; a stop already passed is shown again only for what changed. In doubt: structural. [EB-692]
6. **Private stays private.** No boy's name, age, school or words (or any end user's personal details) in the repo, PLAN.md, the plan page, a card or a log; the app's decisions go on its Project State project. Repo visibility is checked at intake and written in the status block. [spec, domain rules; EB-686 item 5]
7. **What already works keeps working.** Live addresses, existing pages and links (Ed App: Explore's pages, the math check's arcade link) are mapped at intake and before anything moves. [EB-685 risk 4]
8. **Done means looked at.** A screen, prototype or release is done when it has been rendered and clicked, never from code alone. No committed browser tests. [CB-142; CB-148; CB-441]
9. **Three skills loaded at most:** this one, Screen Maker, Expert Desk. Design Assist is not loaded (this skill writes its own build briefs from DA's template). eng-reviewer, pr-reviewer, ship and wire-new-app are used as hand-off lines in the build chats that need them. [CONVENTIONS hard rules; EB-686 item 6]
10. What Charles reads has no ids or codes; one name per thing, from the glossary. [charter 16; EB-685 risk 3]

## What

App Build is the workflow for building any of Charles's web apps start to finish. Charles says `Build app: <app>`; Claude drives every step; the app's own domain team decides what the app is and proposes its shape; product and engineering experts decide how it is laid out, looks and is built; Screen Maker makes the prototype and the screens; the checker grades every acceptance check. One front door: `PLAN.md` beside `DESIGN.md` and `docs/` in the app's repo, plus one plan page Charles reads (an artifact page, republished in place; each stop is one section of it).

- **Finish line:** a release live where its users reach it, every acceptance check passed, an up-to-date plan the next release starts from.
- **Works means:** the domain captain's review says the release does what the domain brief asked; the checker passes every acceptance check; Charles uses it and says ship.
- **Touch budget:** four stops for a first release; two for later ones (prototype with its scope, ship). Each stop is a plan-page section plus one closed choice.
- **Money:** $0 on the subscription; anything paid is a money stop.
- **Kind:** chat workflow; any chat picks the run up from PLAN.md.
- **Who owns the app:** the domain's Operator if one exists (Ed App: the Dean), else the domain captain. App Build never creates an Operator. The Studio Director (the App Dev Project's Operator, `operators/studio-director/MANDATE.md`) tracks every run on Charles's App Dev list and starts the next skill in the chat he is in, but never owns an app, signs off or ships; its bench page is `references/studio-moves.md`.

Ed App (one app, two components: math and Explore) is the first job and the rehearsal that canonizes this workflow; each later app (travel, project management) gets its own look. [EB-683; EB-692]

## When

**Fire when:**
- A message starts `Build app: <app>`, in any chat, mid-chat included: a new app or an existing one, a first release or a later one.
- A chat continues a run (its card or PLAN.md is already in the chat), or Charles answers a stop's closed choice in a chat.
- In an Ed App chat, `Build app:` fires this skill and the Dean's wake-up is skipped, as for a maker's opener. In an App Dev chat the same holds for the Studio Director's wake-up.

**Do NOT fire when:**
- A message starts `Dean:` or `Studio:` (that Operator, even if later words say "build app"), or `Check in` in an Operator's Project.
- The ask is one screen with no run behind it (`New screen:` / `Restyle:` → Screen Maker). Mid-run, `New screen:` loads Screen Maker for that one screen inside the run, and the screen must be one PLAN.md names (else it is a change, rule 5).
- The question is whether to build the app at all (`office hours`, `business concept`), or shaping one build of an existing system (`Design Assist`).
- An explainer page or a game (`New explainer:`, `New game:`): their makers own them; App Build may plan where they sit in the app.

## How

**Seats.** Every seat here is a step of this skill, run through the Expert Desk (`skills/expert-desk/SKILL.md`); AGENT.md's "don't seat while carrying out a skill's steps" does not apply to them [EB-660 item 4]. *Domain team:* the domain captain (Ed App: learning-design, profile kids-learning) and its content crafts (Ed App: mathematics, visual-teaching, mastery-assessment and the rest whose call_when matches). *Product:* product-design, interface-design, app-product-management (on the bench since 2026-12-08). *Engineering:* c-stack with coding, services, data-homes, lanes, oversight. A missing craft is grown on the spot (expert-desk, How — grow) and seated; a missing domain captain is grown with Charles's one yes, asked inside stop 1 (step 1). No Agent tool in the chat: say in one line which seats could not be seated, draft the step from the record, mark it Inferred, and seat it in the next chat that can.

**Homes.** `PLAN.md` (the template below) at the repo root: summaries, ids, status. Full step outputs in `docs/plan/<step-key>.md`. Acceptance in `docs/acceptance/` (`rubric.md`, `features.json`, `checks/`, from agent-library `templates/project-folder/`; `check_folder.py` is not run, since it expects a whole project folder, but the checker's pass rules hold). Build briefs in `docs/design/`. The plan page: one artifact page (claude-artifacts, `guide` pages topic before the first publish), republished in place; its link in the status block. Decisions, judgment calls, brief plans and the lessons note on the app's Project State project (Ed App: kids-ed); none exists: create one at intake.

| Step | Precondition | Action (who is seated) | Evidence (lands in PLAN.md / plan page) | Recovery |
|---|---|---|---|---|
| 0 Resume | any turn of a run | Read PLAN.md's status block (`get_file_contents`). Check it against the real thing: the repo's branches and newest commits, the card, the plan page. Reality wins; fix PLAN.md as a patch note. Waiting at a stop: if Charles's message answers it, record his answer (Stops) and go on; if not, restate the stop's closed choice in one line and do any step not blocked by it. Else pick the next open step: the first not done, in order, whose precondition holds. | One line in the reply: where the run stands and what this turn does | No PLAN.md: a new run, step 1. Repo not found: ask the one question "which repo is <app>?" unless one clearly matches. A write conflict on PLAN.md (another chat wrote it): re-read, merge, write again. |
| 1 Intake `intake` | `Build app: <app>`, no PLAN.md | Find the repo (Custom GitHub `list_repos`); a new app with none: create it private (`create_repo`) holding PLAN.md and docs/ only. Check and record its visibility. Find the app's Project State project; create one if none. Name the domain team: the Operator (read its mandate and every decision on its project), the captain, the content crafts. No captain on the index for the domain: run expert-desk G1 now and open the stop 1 card early with its one question ("Grow a <field> captain: yes or no"); steps 2–3 wait on it, step 4 and reading go on. Read the code and the live site; render every current screen at computer size (Screen Maker's render routes and `shoot.mjs`); map every live address and link that must keep working. Start the glossary. Write PLAN.md from the template, publish the plan page, open the card. | PLAN.md with status block, team, glossary start, live map; plan page link; card open | Can't render: list the screens as not rendered (rule 8) and carry on reading. Operator or captain unclear: owner = the domain captain; log the call. |
| 2 Domain brief `domain-brief` | team named; captain on the bench | Expert Desk mode A.1, `carry:` the domain captain + product-design, `craft: full` for the content crafts; context = the Operator's record, the app's code and screens, Charles's words. Each seat answers in its own words: who the app serves and their jobs, components and how they connect, the content model, rules to enforce, a good session, what must never happen, the proposed shape (main areas, the path through them), what release 1 must hold, and the measures that will show a release works for its users (Ed App: the Dean's team's). Claude writes the domain brief quoting the seats, not translating them. | `docs/plan/domain-brief.md`; domain rules, proposed shape, release 1 scope and measures in PLAN.md; report note on the app's project | Seats disagree: keep both views side by side; it goes to stop 1 as one closed choice. |
| 3 App brief `app-brief` | domain brief | Claude drafts from the domain brief: purpose in Charles's words, components, who it serves, target scope for release 1 and success measures (both as the domain brief set them, quoted), constraints, risks. Mode B, seats: the domain captain, product-design. Apply *blocks*; a seat that wants a different scope or measure says so, and only the domain captain's seat can change it. | App brief section in PLAN.md | The captain and product-design disagree on the purpose or a component: both go side by side to stop 1 as one closed choice. |
| 4 Reference scan `reference-scan` | intake done | Mode B, seats: product-design, interface-design: 5–10 comparable apps; patterns to adopt, to avoid, and where this app breaks the category's habits on purpose. | `docs/plan/reference-scan.md`; three lines on the plan page | A seat can't reach the web: it works from what it knows, marked so. |
| 5 Requirements `requirements` | app brief | Seat app-product-management, mode B. It drafts: roles and jobs by priority; functional requirements (ids R-01…, must / should / could); accessibility (WCAG 2.2 AA, full keyboard), speed, devices (computer first); data inventory (what is stored about each person, who reads it, how long it is kept); content needs; measurement plan (the domain brief's measures, written down with how and where each is counted; the craft writes them, it does not choose them); glossary settled; out of scope. Then mode B, the domain captain checks every must and every measure. Filed Inferred. **No stop.** | Requirements table in PLAN.md; full text in `docs/plan/requirements.md`; glossary settled | A must the captain rejects: fixed in place, noted. |
| 6 Site map `site-map` | requirements; glossary settled | Mode B, product-design, starting from the domain's proposed shape: content model, a drawn site map (every page a box, existing vs New, live addresses kept, arrows; an inline diagram on the plan page), navigation, page names from the glossary; differences from the domain shape listed side by side, each with why. | Site map in PLAN.md and on the plan page | → **Stop 1.** |
| 7 Content plan `content-plan` | stop 1 passed | Mode A.1, `carry:` the domain captain + product-design (product-design for words on screen): content inventory, fields per kind, the launch set per component, who makes each piece (Explainer Maker, Game Maker, a person), reading level and voice, how content is added after launch. | `docs/plan/content-plan.md`; summary in PLAN.md | A launch piece nobody can make in time: it moves out of release 1, a structural change the domain captain's seat decides. |
| 8 Flows `flows` | stop 1 passed | Mode B, product-design drafts each task end to end (first visit with no data, errors, empty, edge cases; ids FL-01…); then mode B, the domain captain walks each flow as each role the domain brief names. Every must traced to a flow. | Flows in PLAN.md with traces; drawn on the plan page | A must with no flow: add the flow, or the must moves to out of scope as a structural change. |
| 9 Tech plan `tech-plan` | stop 1 passed; runs beside 7–8 | Mode A.1, `carry:` c-stack (coding, services, data-homes, lanes, oversight): data model, sign-in model, privacy locks from the data inventory, where data lives and its backup, hosting, how live pieces keep working, what is measured, build vs adopt, risks. Only money, keys and his-only clicks reach Charles (`references/his-only-clicks.md` when one comes up). | Tech plan summary in PLAN.md; `docs/plan/tech-plan.md` | A paid part: a money stop, with its monthly cost. |
| 10 Prototype `prototype` | 7–9 done | Screen Maker, Sketch mode (`skills/screen-maker` 0.2.0, S1–S4; ~ first live use): every release 1 screen and state as grey boxes, computer first, its flows clickable on a preview; later pages stay boxes on the site map, never prototyped. Screen ids S-01… traced to flows. The preview link (Charles is signed in) plus the contact sheet on the plan page. | Preview link; contact sheet; screen list with traces in PLAN.md | Can't render: rule 8; the stop does not open. |
| 11 Prototype review `proto-review` | prototype rendered | Mode A.1, `carry:` the domain captain + product-design, plus coding as the one engineering seat: a walkthrough as each user the domain describes, a usability and accessibility pass, a feasibility read. Apply the fixes, re-render. Lock the release 1 cut line: trimmed from the domain's target scope, never widened; the domain captain's seat decides each trim, the others advise. | Cut line in PLAN.md; fixes noted | → **Stop 2.** |
| 12 Look `look` | stop 2 passed (first release only) | Screen Maker, Look mode (L1–L4): Claude's own look and layout suggestions rendered on the key screens, each with why; interface-design seated once by Screen Maker on them (never re-seated here). After stop 3: tokens and components with every state (Screen Maker L4). Each app its own look. | Suggestions sheet on the plan page; after the stop, `DESIGN.md` and tokens in the repo | → **Stop 3.** |
| 13 Release plan `release-plan` | stop 3 passed (later releases: start here or at 5) | Mode B, seats: app-product-management, c-stack. Release items from the cut line, shared parts first; each with acceptance checks (ids AC-01…) traced to requirements, written to `docs/acceptance/rubric.md` and `features.json` (each feature adds `"release"` and `"traces"`; never edit or delete one, add at the end; a cut item gets a new feature recording the cut). Screens → Screen Maker. Other work → build briefs written here from Design Assist's template (`skills/design-assist/references/build-brief-template.md`: What this is, Asked for, Scope, Directive, Inputs, Acceptance criteria = the item's check ids, Pasteable prompt), shelved per `skills/build` "Shelving a brief" (git home in `docs/design/`, `write_plan` on the app's project, `queued`, overnight tag). A new app's hosting is the first brief: its build wires the repo to Vercel and Supabase by `wire up <app>` (skills/wire-new-app). | Release plan in PLAN.md; acceptance files; brief plans queued | A brief that fails its completeness gate stays draft; fix it in the same turn. |
| 14 Build `build` | release plan | In plan order, shared parts first. Screens: load Screen Maker in Build mode per PLAN.md screen (it stops at its step 8 and leaves publishing to this run). Briefs: built by the night run or a build chat; read each one's done receipt back. Code on branches; each screen rendered and checked; code review by `review the diff` (pr-reviewer) in the build chat. | Each item marked built in PLAN.md with its branch or plan | A build stuck or red: read its log; fix in a new brief or here; three failed tries → a plain diagnosis in PLAN.md and one closed choice to Charles. |
| 15 Testing `testing` | every release item built | Checker per acceptance check, a fresh helper with only its inputs (`skills/checker` Dispatch), driving a headless browser. Then Screen Maker's measured checks on built screens vs the approved look at every size; keyboard, contrast, text size; privacy against the data inventory; old addresses still work. Content experts (mode B) on content accuracy; the domain captain's review (mode B): does the release do what the domain brief asked. | Test report on the plan page; `checks/` verdicts; review note | A FAIL: back to step 14 for that item; a third FAIL stops it (checker Three strikes) and goes to Charles as one closed choice. |
| 16 Launch `launch` | **stop 4 passed** | Put the release live by `skills/ship/SKILL.md`: its step 1, then from its step 6 (merge route, marks, READY by commit, way back; no second review and no question, since stop 4 is the yes), then the live check: the checker re-runs the release's checks on the live address. Link it where users reach it; monitoring on (Vercel runtime errors and analytics); the domain team's measures (the measurement plan) switched on and named in PLAN.md for the owner to watch. Ed App release 1: draft the Dean's mandate change that settles putting a pathway live and run the Expert Desk's change review (operator-design). Close the release in PLAN.md; one lessons note. First full run of the Ed App: canonize per `skills/workflow` §5 (the card goes Live). | READY deployment; live checks PASS; PLAN.md release closed; lessons note id | Not READY or a live check fails: read the log, fix, redeploy; still failing after one retry: tell Charles what the log says. |

**Later releases** skip steps 1–4 and the look: step 0, then requirements (new needs) or the release plan (cut from requirements already there); stop only at the prototype (with its scope) and at ship.

**Card.** The cbrain `workflows` row `app-build` (kind chat) carries these sixteen step keys plus the four stops as steps (`shape-stop`, `prototype-stop`, `look-stop`, `ship-stop`) and the four gates; a change to a step or a stop here changes the row in the same edit (skills/workflow, parts list items 2 and 11).

**Lessons.** One Project State note per release on the app's project, tagged `app-build` and the app: steps run, stops and what Charles said, changes and their tier, what the seats caught, what to change in this skill.

### Stops

Each stop: one section on the plan page, the card waiting on Charles (`checkin`, waiting_on `you`, next_step the closed choice with a recommendation), the same words under **Needs from you** in the reply. An expert disagreement reaches him as one closed choice with a recommendation, never as a list. His answer: a decision on the app's project tagged `charles-directed` (the stop named in words); a rule about how something in a field should be done also goes to that expert's notebook the same turn (AGENT.md, "Charles's corrections and decisions"). Then the stop is marked passed in PLAN.md and the run goes on in the same turn.

| Stop | He sees | He decides | No goes back to |
|---|---|---|---|
| 1 The app's shape | the app brief; the domain's shape and the drawn site map side by side; each role's jobs; target scope for release 1 (and the captain grow question, if any) | is this the app, organised right, the right first release | domain brief, app brief or site map (the earliest his note touches) |
| 2 Click through the prototype | the clickable grey-box prototype of release 1, the flows beside it, the locked cut line; open requirement choices | does it work the way it will be used; what to trim (shrink only). Pins per Screen Maker's Pins (Vercel toolbar comments on the preview, ~ untested; comments on the contact-sheet page; or in the chat) | site map, flows or prototype |
| 3 The look | Claude's look and layout suggestions rendered on the key screens, each with why; the parts in their states | a discussion, not a pick: keep, change, combine; Claude answers with re-rendered options in the same chat until he settles | the look step |
| 4 Ship | the release on a preview, the test report, the domain captain's review | ship | build, with his notes as fixes (each tiered by rule 5) |

### Speed-run slots (honest status)

| Slot | Status | Works today |
|---|---|---|
| Grey-box clickable prototype | Screen Maker 0.2.0 Sketch mode; first live use in the Ed App run | the same render script and contact sheet; a failure there is said plainly (rule 8) |
| Drawing the site map and flows | known | inline diagram on the plan page, or a Whiteboard |
| Pins on the prototype | needs testing | Charles names the screen and the change in the chat |
| Testing beyond the checker (speed, accessibility tools in a browser) | needs testing | checker's headless walk + Screen Maker's measured checks + a keyboard walk (step 15) |

### PLAN.md template

```markdown
# <App> — plan
*Front door for App Build (agent-library skills/app-build). Every chat on this app reads the Status block first. No personal details of any user in this file or this repo.*

## Status
- Release: <n> · Current step: <step-key> · Stop: <none | 1 The app's shape | 2 Click through the prototype | 3 The look | 4 Ship> — <waiting on Charles since YYYY-MM-DD | passed YYYY-MM-DD>
- Next open step: <step-key> · Blocked by: <nothing | the stop | a money stop | a grow question>
- Steps: intake <done|open> · domain-brief · app-brief · reference-scan · requirements · site-map · content-plan · flows · tech-plan · prototype · proto-review · look · release-plan · build · testing · launch
- Plan page: <link> · Card: app-build:<app-slug> · Project State: <project slug> · Repo visibility: <private|public>, checked YYYY-MM-DD
- Owner: <Operator (read, never seated) | domain captain> · Domain captain: <expert> · Content experts: <experts> · Product: product-design, interface-design, app-product-management · Engineering: c-stack + crafts

## App brief
Purpose (Charles's words, quoted) · Components and how they connect · Who it serves · Target scope for release 1 and success measures (as the domain brief set them) · Constraints · Risks

## Domain rules
Filled by the domain team, in its words (Ed App: PC first; no PIN for the boys; Charles's yes before anything reaches a boy; no boy's name or words stored in the code).

## Glossary
| Term | Means | Not to be called |
|---|---|---|

## Requirements
| Id | Requirement | Priority (must/should/could) | Role | Traces to (flows) | Checks (AC) | Label |
|---|---|---|---|---|---|---|
Also: accessibility target, speed, devices · data inventory (what about each person, who reads it, how long kept) → docs/plan/requirements.md · content needs · measurement plan (the domain team's measures, set in the domain brief; how and where each is counted) · out of scope.

## Site map
Pages (existing | New), live addresses kept, navigation; differences from the domain's shape, each with why. Drawing: plan page.

## Flows
| Id | Task, end to end | Role | States covered (first visit, empty, error, edge) | Requirements | Screens |
|---|---|---|---|---|---|

## Tech plan (summary)
Data model · sign-in · privacy locks · where data lives and backup · hosting · live pieces kept working · what is measured · build vs adopt · risks. Full: docs/plan/tech-plan.md

## Release plan
Release <n> cut line (locked YYYY-MM-DD): <what is in; what was trimmed>
| Item | Kind (screen | brief) | Screens / requirements | Acceptance checks | Branch or plan | State |
|---|---|---|---|---|---|---|
Acceptance checks: docs/acceptance/features.json (graded by the checker; rubric in docs/acceptance/rubric.md).

## Change log
| Date | Change | Tier (patch | structural) | Rewound to | Why |
|---|---|---|---|---|---|

## Decisions
Links to the decisions on the app's Project State project, one line each, newest first (stops passed, Charles's answers, judgment calls).
```

## Progress tracking

Follows `references/thread-checkin.md` (naming convention and when to check in).
- kind: chat (one card per release run, shared by every chat that works on it; a chat that comes back to a closed card reopens it, per thread-checkin)
- build: the app + release, e.g. "Ed App first release" (thread_key `app-build:<app-slug>`, e.g. `app-build:ed-app`; a later release adds `-r2`, `-r3`)
- Opens when: intake writes PLAN.md (step 1)
- Checks in: end of every turn, in every chat on the run; each chat passes its own `chats` entry (in an Ed App chat the label is left out when that line names a boy or reads as a boy's words). At a stop: waiting_on `you`, next_step the stop's closed choice; otherwise waiting_on `claude` or `a-build`, next_step the next open step in words. Screen Maker loaded inside the run adds no card of its own.
- Closes when: the release is live and its live checks pass (`close_thread`, closed_how "release <n> live"); or Charles stops the run (closed_how "stopped by Charles").

## Examples

No live run yet (0.1.0). These are the expected paths; the Ed App's first run replaces them.

### Example 1: Ed App, first release (the rehearsal)

**Input:** `Build app: Ed App`, in an Ed App chat.

**Output:** No PLAN.md, so intake: the repo is kids-ed (private, recorded); the team is the Dean (mandate and kids-ed decisions read), learning-design as captain, mathematics, visual-teaching and mastery-assessment as content crafts. Learn, Explore and the math check are rendered; Explore's addresses and the arcade link are mapped; the glossary starts with "Ed App, not the Dean app or the boys' app" and "the math check, not Learn or the hidden page". PLAN.md, the plan page and the card follow. Domain brief (mode A.1) → app brief → reference scan → requirements → site map → stop 1 card: "Is this the Ed App's shape and first release? Recommended: yes, as drawn." The chat ends; next day a new chat says `Build app: Ed App`, reads the status block, sees stop 1 waiting, and Charles's "yes, but call it Math, not Learn" is a patch (words; the glossary updated), noted, and content plan, flows and tech plan run.

### Example 2: a structural change after stop 2

**Input:** at stop 4 Charles says "the boys should be able to pick their own tutor's name".

**Output:** It adds stored data about a boy, so structural; rewound to requirements (data inventory), then flows, prototype for the one screen, stop 2 shown again for that change only, release plan, build, testing, stop 4. The change log names the tier and the step it rewound to.

### Example 3: a new app with no domain captain

**Input:** `Build app: family travel`.

**Output:** No repo: one is created private with PLAN.md only. No captain covers travel planning: G1 proposes one and the stop 1 card opens early with "Grow a travel-planning captain: yes or no"; the reference scan runs meanwhile; on his yes the captain is grown and seated and the domain brief starts.

## Pitfalls

- A six-step planner draft that skipped the domain team and asked the end users: "This is a pretty simplistic idea, and I'm surprised you went for it." [EB-683]
- Screens built one at a time with no plan behind them: "Its not just taking down little chunks at a time right?" [EB-680; EB-681]
- The Dean's chats built the Ed App's screens with no skill behind their look ("it is NOT good"). [skills/screen-maker, What; EB-672]
- Where a page lives was guessed instead of decided from the domain's shape, twice before this workflow. [EB-682]
- One thing under several names: Ed App / Dean app / boys' app; Learn / Math Check / the hidden page. [EB-682; EB-685 risk 3]
- System words shown to a boy ("Clean check · 1 of 5", "test out", "practice bar"). [EB-670]
- A skill's own seat step read as breaking AGENT.md's "don't seat while carrying out a skill's steps". [EB-660 item 4]
- A draft that had the Operator sign off: an Operator has no acceptance authority and never says its goal is met. [EB-686 item 4]
- A workflow question asked of Charles that was really the app's own scope (what to measure from the boys' use): app-specific scope is the domain team's. [EB-694]
- The screen runner (retired 2026-12-27) woke once a night and was wired to arch renders by name, so a screen-kind run would have crawled. [EB-686 item 1; skills/workflow 0.4.0]
- A UI build reported done by a session with no browser; every defect it missed was obvious in seconds of clicking. [CB-142; CB-148]
- Browser tests kept as a standing gate went stale and cost Actions time. [CB-441]
- A workflow established while its card still said In design. [skills/workflow 0.3.0]

## Changelog

- **0.1.5** (2026-12-28): the launch step runs `ship`'s step 1 before its step 6, so the way back is written down first (BB-2026-12-22-one-shipping-skill, night revision).
- **0.1.4** (2026-12-28): guard 9 and the launch step point at `skills/ship`, which replaced land-and-deploy; App Build keeps its own Ship stop and checker (BB-2026-12-22-one-shipping-skill).
- **0.1.3** (2026-12-27): the screen runner is retired, so the Kind line no longer offers a screen job page and the pitfall about it reads as past (BB-2026-12-22-retire-render-runner, night revision).
- **0.1.2** (2026-12-22): the Studio Director starts the next skill in the chat he is in, it no longer hands him an opening line (AB-007).
- **0.1.1** (2026-12-15) — The Studio Director, the App Dev Project's Operator, is named beside "Who owns the app": it tracks runs and never owns an app; its bench page `references/studio-moves.md` lands here. An App Dev chat's `Build app:` skips the Studio Director's wake-up; a `Studio:` opener never fires this skill. Charles, 2026-12-15: "each chat in that project knows to wake up with the Studio Director Persona" (AB-004).
- **0.1.0** (2026-12-08) — First version, from the approved spec "App Build workflow — draft 3" (Charles, 2026-12-08: "1) yes"; decisions EB-683, EB-680, EB-692; seat reports EB-685, EB-686). Sixteen steps, four stops, the resume rule, the PLAN.md template, two-tier change control, the speed-run slots with today's fallbacks. The app's scope and the measures that judge a release are set by its domain team in the domain brief and carried into the measurement plan; app-product-management writes them down, never chooses them (EB-694). Prototype and look steps use Screen Maker 0.2.0's Sketch and Look modes. Written by the skill-authoring seat.
