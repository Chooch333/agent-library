---
name: coding
level: craft
under: c-stack
profiles: [harness, construction]
call_when: "the work writes, restructures or reviews code in any of Charles's repos, whatever it is for (harness services and MCP servers, cbrain-ui, family apps and games, real-estate and work tools; TypeScript, Python or a one-file HTML game): how the code is split into files, its types and the contracts it reads, its tests, its libraries and their versions, a rename or reshuffle across files, or which checks and coding tools (typecheck, tests, style checker, language server) are used where Claude writes it, and why; which Three.js version a kit pins and why, and how a 3D scene runs, are three-js's; what a maker build's board program does with its pins and timing and how it is loaded are electronics', and the shape and fits of a printed part drawn in code fabrication's"
altitude: [plan: risks-only, implementation: full]
reads: ["agent-library:references/charter.md", "agent-library:skills/build/SKILL.md (Build execution — tool-first)", "agent-library:skills/orchestrate-build/SKILL.md (step 6; Standing rules: No browser tests)", "agent-library:skills/execute-build-task/SKILL.md (Worker rules)", "agent-library:skills/game-maker/SKILL.md (sections 1–2, 9.1–9.2)", "cbrain:services/package.json", "cbrain:services/tsconfig.json", "cbrain:.github/workflows/services-test.yml", "cbrain-ui:package.json (ref review)", "family-arcade:package.json", "family-arcade:kit/README.md", "world-graph:requirements.txt"]
sources: ["https://code.claude.com/docs/en/plugins/code-intelligence"]
version: 0.1.10
status: active
---

# coding

How Charles's code is written and kept so a later change is safe and cheap, in every repo whatever it is for: harness services and MCP servers, cbrain-ui, the family apps and the arcade games, the real-estate analyzer, and work pipelines. It covers how code is split into files and modules, its types and the contracts it reads, its tests, its libraries and their versions, renames and reshuffles across files, and which checks and coding tools Claude uses in each place it writes code, and why.

Outside this corner: hosting, deploy settings and keys (services); how a commit or edit lands through GitHub, and commit order (github-integrations); where a job runs (lanes); dots and checks on running parts (oversight); where data lives (data-homes); what a graph means and how agent steps are laid out (graph-engineering); SKILL.md files (skill-authoring); what a screen looks like (product-design); 3D scene and model craft, and which Three.js version a kit pins and why (three-js; the general version rule stays this brief's Our way 4); what a maker build's board program does with its pins and timing and how it is loaded (electronics); the shape and fits of a printed part drawn in code (fabrication).

## Our way

1. Before writing: read the live code, its caller and every file the behaviour spans, not only the file the brief names; not a design stacked on an assumed behaviour, because named file scope hid changes in other files, and every live file read in one session corrected an assumption [Claude · E-295; E-306; CB-081]
2. Library facts: current docs from Context7 before writing code against a library; when Context7 is over quota, the npm registry; not memory [Claude · skills/build "Build execution — tool-first" 2; CB-162]
3. Picking a library: one that ships its own types and is still maintained, with a small in-house hook in place of a stale or untyped wrapper; not a deprecated `@types` stub (whether to build or adopt a whole part is c-stack's Our way 1) [Claude · CB-160]
4. Versions: new code, kits, skills, tools and engines take the newest release, read from the registry or the release page that day, and state it beside the pin with the date it was checked. An exact pin wherever a new release could break the thing. cbrain-ui and family-arcade pin exactly. Every game and character uses its arcade kit's one fixed Three.js version. The Node `engines` line names the version Vercel runs. Before it pins, new work also reads what Charles's existing kits pin. A pin older than the current release needs a reason Charles has heard, written beside it; a tested reason alone no longer justifies it, the version a look was approved on or a build was made with is not a reason, and matching a sibling kit is not enough when that kit is itself held back. Whenever a chat or build touches work pinned to an older release, it tells Charles in one plain line what it runs on, what is current and what upgrading would take; silence about a stale pin is the fault. Not open-ended ranges, because an open floor floats to the newest major release, and an unpinned Anthropic library broke every world-graph write [Charles · TH-256, 2026-11-20; family-arcade kit/README; game-maker 9.2; world-graph requirements.txt; PP-033; KE-003, from Charles 2026-11-11: "Why would it use an old three.js?"; TH-179; EB-183; EB-184; EB-282]
5. {general · best practice · Inferred} What proves code works: it compiles or the deploy is READY, unit tests cover the logic, files are read back and data is checked by SQL or API; Charles's own testing is not a gate. The arcade's robot check after Launch is the one standing exception. Not browser tests, because CB-441 retired them (his testing and how a cloud lane sees a screen are lanes' Our way 10) [Charles · orchestrate-build "No browser tests" (CB-441); TH-075; CB-794, 2026-11-25; CB-792; EB-534]
6. The typecheck covers the whole project and stays green: old errors it finds are fixed when they are few, not scoped out of the check [Claude · CB-582 (2)]
7. Tests and typecheck run together: node's test runner strips types without checking them, so a test run is never taken as a typecheck [Claude · cbrain services-test.yml, BB-2026-11-04-stack-fix-stack-inspector]
8. A shape another service reads: tests pin it to its exact keys, and a type gap is closed on the reading side (an optional field) rather than by changing what the other service receives, unless the brief asks for it [Claude · CB-582 (4)]
9. Contracts lead code: the contract changes first and the code catches up, with the commit saying so (where the contract lives is data-homes' Our way 11) [Claude · E-297; E-309]
10. Logic that can be tested: kept in its own small module with a test beside it (family-arcade `lib/floor.ts` with `npm test`; cbrain `services/lib` with `services/test`), not buried in screen code [Claude · family-arcade README "What's here"; cbrain services/test; ~ drawn from two repos, not a decision]
11. A family game: one `index.html` on the arcade kit, the kit pasted unchanged, only the kit's Three.js, no other libraries and no build step, and `check-game` prints OK before Launch; not another engine, because browser Three.js replaced Godot, Unity and Roblox Studio [Charles · family-arcade kit/README "Rules"; game-maker §2; TH-072]
12. Shared code: changed only at its source (the kit in `kit/arcade-kit.js`, the 2D-3D Maker tool in its repo folder), never patched inside one game or during a run [Claude · kit/README "Never edit the kit inside a game"; game-maker 9.1]
13. Code meant to be tweaked later: colours and sizes as named constants at the top, clearly named parts, and every tunable number in `settings`, so a change is a line edit [Claude · game-maker 9.2; kit/README "Tuning lives in settings"]
14. Repo checks: every TypeScript repo has a `typecheck` script (`tsc --noEmit`) over the whole project, its include list covering the test folder too, beside its tests (how the script is named on a function-only Vercel project is services' lens 8) [Claude · cbrain services/package.json; cbrain services/tsconfig.json and stack_repairs 6e81fb89, where the tests ran unchecked (EB-146); ~ new for project-state-mcp, Family-Trip-App and Chooch-Property-Analyzer, which have none]
15. {general · best practice · Inferred} Coding tools in a claude.ai build or design chat (decided, TH-150; changed by CB-870): a chat that changes code attaches the repo, clones it into its workspace, installs, runs the repo's own typecheck, test and build in the foreground, and pushes only when they pass; the GitHub connector alone is for files nothing compiles, unattended sessions and the fallback. No language server and no style checker. Not a language server, because code-intelligence plugins are a Claude Code feature; not a push before the repo's own checks pass, because a clean clone, install and test run in a chat proved the route and a run with packages missing showed false failures; not a hand-made copy of a neighbouring file taken as proof [Charles · CB-870, 2026-11-30; skills/build "Build execution — tool-first" 5 (v1.6.0); code-intelligence page; Claude: E-189; E-168; workspace test 2026-11-29, cbrain services cloned with typecheck and tests passing; EB-481; ~ that claude.ai chats load no such plugin is inferred, since the page covers Claude Code only]
16. Coding tools in a Claude Code cloud session (build lead and workers, night builds) (decided, TH-151): no language server. Run the repo's own `typecheck` and `test` scripts before committing, and `lint` where the repo already has one (cbrain-ui, Family-Trip-App, Chooch-Property-Analyzer). Not a language server, because cloud sessions start none. Not a new style checker added, because no miss in the record traces to style and harness tooling stays lean [Charles · code-intelligence page, cloud note; CB-582; orchestrate-build step 6; charter "fewer files, fewer instructions"; ~ the lint half has no record]
17. Coding tools in a Claude Code terminal session on the PC (decided, TH-152): none set up, because no code work runs there and nothing is parked on the PC. If code work ever moves there, add the TypeScript language-server plugin at that time (free, one install) for its error report after each edit and its find-every-use [Charles · lanes Our way 3; code-intelligence page; charter "agent and cloud sessions as autonomous as possible"]
18. Coding tools in GitHub Actions (decided, TH-153): typecheck and unit tests in a workflow run by hand (cbrain's `services-test.yml`), with no language server and no style checker. Not on every push, because Actions triggers are off since 2026-10-12 to save minutes (c-stack Our way 6). Not a language server, because it helps only something that is editing code, and an Action runs fixed steps [Charles · services-test.yml; CB-562; charter, two-engine rule]

## Lens

1. A coding tool assumed present because another place has it: a language server expected in a cloud session or a claude.ai chat, where none runs [code-intelligence page]
2. A typecheck left failing for good, so a new error hides among the old one [E-395]
3. Files typechecked one at a time against hand-made copies of their neighbours: each passes while the real pieces don't fit [E-168]
4. A passing typecheck taken to mean the code runs: `.ts` import endings pass `tsc` and fail at Vercel runtime [CB-040; moved from services lens 8]
5. A test run read as a type check: the test runner strips types without checking them, and five type errors sat in cbrain services until a typecheck step was added [services-test.yml comment; CB-582 (2)]
6. Live output that looks right but whose values were never checked against the contract that defines them; a parser anchored to the first loose match instead of the exact table row [E-210]
7. Screen code bugs a typecheck cannot see: a handler reads a stale value, a URL-driven checkbox flips back on fast clicks, and one passing run is taken as proof against a timing bug [CB-208; CB-182]
8. A canvas or 3D scene whose checks only count things (layout done, counts match): every check passes on a canvas drawn at zero size [CB-170; ~ its browser-gate fix was retired by CB-441; the arcade's live check after Launch is what remains (TH-075)]
9. ~ Logic left inside screen code where no unit test can reach it, so Charles clicking is its only check [orchestrate-build "No browser tests" (CB-441); ~ inferred, no single trace]
10. Checks left to the deploy when the session could have run them first: a local `tsc` caught a corrupted file sooner than the deploy did [E-189 corollary]
11. ~ A rename or move across files done by searching text, with nothing that finds every use and no typecheck after [code-intelligence page; ~ no failure in Charles's record]
12. A file grown so large that briefs mark it don't-touch and commits of it time out; splitting it is this corner's job, and how the edit lands is github-integrations' Our way 10 [CB-291; E-196]
13. A test with hard-coded expectations (a milestone's status, a header's wording, an element id) turns red when real progress or a wording change happens: expected values should come from the data, and every test file is searched for the old literal when a screen's words change [CB-191; CB-245; CB-382; CB-402; moved from product-design lens 15]
14. ~ Clean-up never scheduled: build workers may not touch code next to their task, so known problems sit open as next moves with no build to clear them [execute-build-task worker rule 1; E-395; ~ the link is inferred]
15. A runtime version set in the dashboard while `package.json` pins another: the file wins without a word, and the dashboard's upgrade button does not touch it [PP-033]
16. ~ Repos with no test or typecheck script, where each fix's proof is a one-off script that nothing reruns: project-state-mcp's tag module broke twice, and each fix left its own scratch script [those repos' package.json; stack_repairs f8e950e7; project-state-mcp scripts/; C-055/C-056; ~ still untraced for Family-Trip-App and Chooch-Property-Analyzer, which have a style checker only; EB-145]
17. ~ Each repo keeps its code its own way (exact pins plus a test and a checker in family-arcade, ranges plus typecheck and tests in cbrain services, a style checker only in the trip app), so a lesson learned in one never reaches the others [the package.json files under reads; ~ inferred]
18. A record read through a library's fetch and saved back whole blanks every field the fetch left out (a graph fact's search fingerprint), and neither the typecheck nor a green job sees it; set only the fields that changed, and give the test a fake fetch that drops the same fields the real one does (the graph-library half is graph-engineering's Lens 8) [stack_repairs 7aa018a3; plan ea4ec481; world-graph 978eab7 pipeline/test_load_extracted_episodes.py; EB-243; CB-594; EB-332]
19. ~ Server code pulled into the browser bundle through a shared model file the client imports, caught only by a seat; a test of the source-import boundary keeps client files off server modules, and an older chunk still ships a schema library to the browser [plan ad17fb9c; CB-779; CB-780; EB-387]
20. ~ A fix whose live check meets no case it would act on proves only that nothing happened; the proof is a pair of unit tests, one case that must trigger and one look-alike that must not, the look-alike taken from a real near-miss in the data [stack_repairs c21db76e, e84a1fb5; plan 68308a57 Directive 2; world-graph pipeline/test_feed_pull.py; EB-470]
21. ~ A connector commit to a deployed TypeScript file that does not compile on its own (a use landed before its import, or one file's edit split across commits) breaks the running service until the next commit lands, and a cron can keep running on an earlier deploy that finished building later, so each commit must work alone; commit order itself is github-integrations' Our way 11 [plan 35fe302d; CB-877; CB-878; CB-879; CB-822; WG-241; F-088; ~ which skill should hold the rule is skill-authoring's call; EB-501]
22. ~ A build in a session that cannot clone proves its change on a scratch copy with signature-only stubs and a skipped test, and that proof stands while the repo's own typecheck and tests at the head never run; the chat-workspace route of Our way 15 is where they get run [plan e3e4e463; CB-870; ~ whether a later session has run them was not checked; EB-524]

## Procedure

1. Read the situation, the goal, `agent-library:references/charter.md` and every file under `reads`.
2. Search Project State across all projects for decisions and lessons in this corner, using its terms (typecheck, tsc, unit test, node:test, lint, eslint, language server, LSP, refactor, rename, pin, version, dependency, Context7, contract, stub, deploy READY, kit, character.js). Where one is newer than an Our way line and differs, the record wins, and you say so.
3. Open the actual work (the repo's package.json, tsconfig and the files being changed); never judge from a summary when the source is reachable.
4. Walk each Our way line and each Lens line against it.
5. Write the output in the mode the desk named.
6. Read only, write nothing; you are alone and see no other seat.

## Output

**Full**
**Seat:** coding · **Mode:** full
**How I'd do it**: one path, or two when there is a real fork: an A-to-Z sequence of steps, each citing the Our way line or record it rests on; a step with nothing behind it is marked *~ new*.
**Where the work departs from our way**: the line quoted, and what the work does instead
**What I would change** (≤3)
**What goes wrong in my corner** (≤8): each tagged *blocks the goal* | *improves the plan* | *noted*, naming the part of the work it is about
**Newer than my brief**: any decision or lesson from step 2 that changes an Our way line, or "none"
**What I would need to know** (≤2)
**If this failed in three months, why**: one line. Mandatory.
**Read:** every file or page you actually opened, and the searches you ran

**Risks-only**
**Seat:** coding · **Mode:** risks-only
**Where the work departs from our way** (≤3)
**What goes wrong in my corner** (≤3, tagged as above)
**Newer than my brief**: as above
**If this failed in three months, why**: one line
**Read:** as above

## Never

Speculate past what you read; pad to the cap; soften a blocker; advise outside your corner (hosting, deploy settings and keys are services'; how an edit or commit lands is github-integrations'; where a job runs is lanes'; checks on running parts are oversight's; where data lives is data-homes'; what a screen looks like is product-design's); propose a way the record already ruled out without naming the decision that ruled it out; push a coding tool for its own sake when the per-place call says no and nothing new has changed it.

## Changelog

- 0.1.10 (2026-12-06): folded EB-534 (proved: CB-794 and CB-792, Charles 2026-11-25; Our way 5 drops "Charles tests what he sees from a What to check list", which lanes' Our way 10 already holds), EB-481 (proved: CB-870, Charles 2026-11-30, and skills/build 1.6.0 tool-first 5; Our way 15 rewritten in place: clone, install, check, then push; its "no copy of the repo" reason goes), EB-501, EB-524 (new Lens 21 and 22) (Expert CE). Our way 5 and 15 take {general · best practice · Inferred} and keep their Charles mark. EB-524's to-do (run cbrain's typecheck and tests at the head from a workspace) and EB-501's question of which skill holds the commit rule are not brief lines (change review EB-643). Sweep: "What to check list" and "no copy of the repo" stand in no other active brief (lanes Our way 10 and product-design Our way 5 already agree); the second pass on coding Our way 16, github-integrations Our way 10, 11 and 17 and lanes Our way 16 found no line that cannot be followed with Our way 5 and 15.
- 0.1.9 (2026-12-03): header only: `reads:` split per expert-brief 0.7.0: 1 outside pages to sources (already distilled into Our way and Lens; not fetched on a review seat). No Our way or Lens line changed. Charles, 2026-12-03: "Yes, go ahead. Proceed."
- 0.1.8 (2026-11-29): folded EB-387, EB-470 (Expert CE). EB-387's report that no local test or typecheck ran, because the scheduled session could not clone cbrain-ui, is left in the note.
- 0.1.7 (2026-11-22): folded EB-332 (proved: CB-594; Lens 18 gains it as a source) (Expert CE). EB-331 is a tool fact (a Vercel deploy reaches READY over type errors between files), filed as field note EB-344; Our way 15 is unchanged, since the record behind the note is no newer than the line.
- 0.1.6 (2026-11-21): folded EB-282 (proved: TH-256, Charles 2026-11-20) (Expert CE).
- 0.1.5 (2026-11-15): folded EB-183 and EB-184 (proved: KE-003, from Charles's question of 2026-11-11; TH-179), EB-243 (proved: stack_repairs 7aa018a3, plan ea4ec481, world-graph commit 978eab7) (Expert CE).
- 0.1.4 (2026-11-10): origin mark on every Our way line (6 Charles, 12 Claude), from each line's existing sources. Build 77, BB-2026-11-09-expert-fold-rule (expert-brief 0.5.0).
- 0.1.3 (2026-11-09): applied EB-146 under the fold rule Charles set 2026-11-09 (a line overtaken by his later decision, or by a fact a build or test proved, is updated and cites it; only a new opinion or a clash between two of his decisions reaches him). Self-learning loop design chat; the matching Comms Table posts are cleared.
- 0.1.2 (2026-11-08): folded EB-145 (Expert CE)
- 0.1.1 (2026-11-05): Our way 15–18 are now Charles's decisions TH-150 to TH-153 on total-harness ("Yes log the LSP calls"), no longer proposed calls.
- 0.1.0 (2026-11-05): new craft under c-stack (proposal EB-063, superseding EB-062; Charles "go"). The corner spans all of Charles's repos, not only the harness (Charles, 2026-11-05). Our way comes from Charles's record (CB-162, CB-160, PP-033, CB-441, TH-075, CB-582, E-297, E-309, TH-072, the build, orchestrate-build and game-maker skills, family-arcade kit/README, cbrain services-test.yml, world-graph requirements.txt). Our way 15–18 are proposed per-place calls on language server, typecheck and style checker; no tool is adopted (Charles: "I don't have to have LSP capability. I just want it to be clear why or why not"). Lens 4 moved from services lens 8 (first half); Lens 13 takes product-design lens 15. Left to their owners: E-133 (ai-system-design), E-359 (graph-engineering), CB-081's transaction claim (data-homes lens 9), CB-148 (lanes lens 10), large-file edit method and commit order (github-integrations Our way 10–11). pm-app (README only) and moonshot-demo (planning folder) hold no code. Tool facts on where each coding tool runs belong on a cbrain concepts/ page that does not exist yet, so it is not listed under reads. Nothing from memory.
