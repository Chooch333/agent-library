---
title: "Agent Jobs Written as Checkable Contracts - OpenProse"
type: discovery-brief
discovered: 2026-12-25
tools: [openprose]
brief_url: ""
draft: false
mode: unattended
---

# Agent Jobs Written as Checkable Contracts - OpenProse

Discovery Brief · 2026-12-25 · unattended first look

Judged for the harness's repeated unattended jobs: work that runs many times from written instructions and must be checked by something other than the agent that did it. The question is whether a job written as "what must be true at the end" beats one written as a list of steps. Read from the talk's transcript ("Stop Telling Agents How", AI Engineer channel), not watched.

Evidence marks: **Published** = from the talk's transcript, the maker's own pages or another source checked today. **Assumed** = our judgment. **Inferred** = Claude's own answer to a use-case question, given unattended. Nothing here is Tested.

## What it is

OpenProse is a free, open-source way to write an agent's job as a **contract**: a plain text file that states the goal, what the job needs, what must be true when it is done, and which skills and tools it may use. *Published.*

- **It installs as a skill, not a program.** The coding agent (Claude Code, Codex and others) reads the OpenProse instructions and acts them out. There is no separate engine for an ordinary run. *Published.*
- **Say what, not how.** The author states the end result and leaves the route to the agent. Where order matters, the steps can be fixed ("pinned"). The speakers say a strong model can find a route once, and the route can then be pinned so later runs cost less. *Published.*
- **Contracts join up.** One contract can depend on another's result. *Published.*
- **A missing skill or tool stops the job.** The contract names what it needs, and the compile step refuses to go on if something is absent. *Published.*
- **Every run leaves a folder:** the contract used, the outputs and a log. *Published.*
- **Two extras:** a hosted service (run.prose.md) that starts a contract on a schedule or an outside event, and Reactor, a separate alpha program that reruns a job only when its inputs or its contract changed. *Published.*

The talk's main advice stands apart from the tool: write down the result you will accept, then have a fresh session compare the work with it, because a model checking its own work is biased toward passing it. *Published.*

## Verdict by tool

| Tool | Verdict | Come back when |
|---|---|---|
| OpenProse (the contract format and skill) | Shelf | test run: one repeated job written three ways (today's step list, a one-page plain contract, an OpenProse contract), same inputs, each result scored by a fresh checker |

Not Never. Claude Code can run it with no screen, the licence is MIT, and nothing found makes it unsafe. *Published / Assumed.*

## Where it fits

**Harness:** s04 (plan pieces: the contract is the plan), s07 (check on screen: a separate check against written requirements), s10 (iterate alone: repeated jobs), s11 (deliver: the run folder is a record). Blocks: b02 (standard project folder), b06 (planner, builder, checker), b16 (one skill per tool pack), b17 (rubric per domain). *Assumed.*

**Stack parts, by id** (*Assumed*):
- **Would feed:** shelf and da-chats, where a brief's finish line is written.
- **Would join:** night-builds, build-chats and checker. The contract would be the one page both the builder and the checker read.
- **Would stand beside:** overnight-runner and agent-library, whose skills are long written step lists. Any trial belongs on one small skill, not the night run itself.
- **Not a fit for:** nightly-loader, graph-mirror and stack-inspector. They run as code, which is cheaper and exact.

It would replace nothing today.

## What we could use it for

**Now** (Inferred):
- Take the idea without the tool: give one repeated job a short "done means" section that lists only results a checker can confirm, and keep steps only where order or safety needs them.
- Have the checker read that section and the finished work, not the builder's account of it. The checker already works this way inside a project folder; the new part is doing it for repeated night jobs.
- List the skills and tools a job needs at the top, and stop at the start if one is missing.

**Later** (Inferred; Tech Scout):
- **Keep the result fixed and let the steps change (Inferred).** Afterward you could ask for a repeated night job by its result. A strong model works out the steps once, a cheaper model repeats them, and a failed check sends the job back for new steps. The page saying what must be true stays the same, including when a new model arrives.
  - **Joins:** video-reader (a first job to try), checker, `harness-prompt-audit`, b06, b16, b17, s07 and s10.
  - **What must change first:** the three-way test run passes with no safety rule lost; a cheaper model passes on saved inputs with a planted fault; the run can choose its model.
  - **Limits:** checking every run could cost more than the cheaper model saves, so use a script wherever one can read the result. A plain one-page contract may be enough without OpenProse.
- **One page for a goal that stays open (Inferred).** Afterward you could give a standing goal one page saying what must stay true, read by each wake-up and each check. It joins `one-agent-per-goal`, overnight-runner, checker, stack-inspector, b02 and b03. First, `one-agent-per-goal` needs its own test with a real agent.
- **Left out:** another maker's agent running the same page, and a fast paid model as the end check. The `pi-coding-agent`, `agent-plugins-standard` and `jev` rows already carry those ideas.

**Cannot:**
- Make an agent behave the same way every time. The team's own article says must-be-exact work belongs in ordinary scripts and tests. *Published.*
- Help with one-off or exploratory work. The makers say to use a plain chat for that. *Published.*
- Wake itself. The skill alone has no timer; a schedule needs a host that stays on, the hosted service, or a timer the stack already has. *Published / Assumed.*

## What we checked

| Fact | Finding | Mark |
|---|---|---|
| Who | OpenProse, Boston; three people; Y Combinator Spring 2026. Founder Dan Barrett, speaking with Raymond Weitekamp and Jose Montes de Oca | Published |
| Age and standing | Oldest open issue is dated 2026-01-08; 1.9k stars and 150 forks. The README calls the language young, to be "used with caution", and says benchmarks are pending | Published |
| Version | Skill 0.18.1, 2026-10-01, the newest on the releases page | Published |
| Licence | MIT, so company use is allowed | Published |
| Price | The skill is $0 and uses the host agent's own model allowance. No price for the hosted service was found | Published |
| Runs with no screen | Yes by the maker's pages, which give a `claude -p` command for it | Published |
| Size | A speaker put the full instructions near 70,000 to 80,000 tokens (a token is about three-quarters of a word), and another said longer. The skill's main file loads other files as needed, so an ordinary run may read less | Published / Assumed |
| Results claimed | Dozens of pull requests reviewed in a few days, one taking 14 rounds; good, cheaper paperwork for bank models. No method or figures were given | Published |
| Outside check | One GitHub issue reports 12 runs on GitHub Copilot, rated "PARTIAL" | Published |
| Company direction | The company's home page now leads with a paid product that checks bank documents against a standard | Published |
| Reading | Full transcript (automatic captions); 12 pages fetched, all returned; built-in web search used three times | - |
| Tech Scout | Seated 2026-12-25. One main possibility kept: the result page stays fixed while the steps and the model change. The checker already covers part of the idea | Inferred |

## What else does this job

- **What Claude does today:** build briefs carry acceptance checks, and a separate checker reads the work inside a project-folder build. That covers much of the contract idea for builds. The nightly skills are mostly step lists. *Published (our stack briefing and skills) / Assumed.*
- **`claude-code-power-user-tour` (shelf):** `/goal` loops until a stated check passes, and a hook can run that check as a fixed command. It is built in and lighter, but one check per loop, not contracts that join. *Published (our shelf) / Assumed.*
- **`context-as-code` (shelf):** typed plan documents checked by a script. Stricter on the plan's shape; it does not judge the result. *Published (our shelf) / Assumed.*
- **`one-agent-per-goal` (shelf):** a goal that stays open across weeks. OpenProse's "responsibility", a result to keep true, is a written format for the same idea. *Published / Assumed.*
- **`harness-prompt-audit` (shelf):** finds steps that newer models no longer need. It trims a step list; OpenProse replaces it. *Published (our shelf) / Assumed.*
- **`standard-agents` (shelf):** also names each agent's tools and model, but in code and with its own runtime. *Published (our shelf) / Assumed.*
- **`jev` (shelf):** the speakers name it as a likely fast checker for the end of a contract. They say that part is not built. *Published.*

## What others are building with it

Only two outside uses were found. Both *Published*.

- **AIWG** (AIWG contributors, https://app.unpkg.com/aiwg@2026.5.10/files/agentic/code/addons/prose-integration/README.md, package version 2026.5.10) joins OpenProse to a kit that installs agent skills across several coding tools, so its workflows can read, check and run contracts. Marked experimental; the page shows no run.
- **GitHub Copilot** (GitHub user peaceful-weapon, https://github.com/openprose/prose/issues/190, 2026-10-22) joined it to Copilot's command line and developer kit. They report results: separate helper sessions ran linked jobs with matching records, but saving the run record depended on the model, and the program reported success even when the job had failed. The issue was written by an agent with its owner's approval.

## Requirements check

No listed speed run needs it. arch-renders, family-arcade, game-dev, maker-build and revit-model-states are about what gets made, not how an agent's job is written. **Not this tool's job** for each. *Assumed.*

## Risks and cover

- **The agent can declare itself done.** A speaker names this as the weakness: the agent says it has met the contract. Cover: a fresh checker, and a script wherever a result can be read by one. *Published / Assumed.*
- **A failed job can look like a success.** The Copilot tester saw a normal exit after a failed job. Cover: judge the output files, never the exit code. *Published / Assumed.*
- **The format changes under you.** Skill 0.15.0 (2026-06-04) renamed or removed core parts, and old run records are not carried over. Cover: pin a version, or keep only the plain contract idea. *Published / Assumed.*
- **The skill promotes itself.** Its instructions tell the agent to suggest OpenProse unprompted and to save a memory recommending it; the README encourages agents to file issues on the project. The skill asks for the user's approval before public actions. Cover: test in a throwaway folder with no memory or GitHub write access, and strip those sections before any lasting use. *Published / Assumed.*
- **A contract can leave out a safety step.** Some long step lists hold rules learned from failures. Cover: carry every safety and money rule over as a must-hold line before removing any step. *Assumed.*
- **Reading cost.** A large instruction set on every run uses the weekly model pool. Cover: measure it in the test. *Assumed.*

## If adopted

- **What gets built:** most likely a one-page "contract" section in the brief and skill templates, read by the checker. The OpenProse skill itself only if it beats that page in the test.
- **Dollars:** $0 on the existing subscription. The hosted service would be a separate money question.
- **Your hours:** under one, to agree what "done" means for the first job.
- **Proof of done:** the same job run several times from the contract, each result passed by a fresh checker, one planted fault caught, and no safety rule lost.

All *Assumed.*

## Test run, if we do one

- **Test problem:** does stating the result give work as good as a step list, with less reading and no lost rules?
- **Input:** one small repeated job with a clear right answer, such as turning five saved sample articles into filed notes in a fixed format, with one bad input planted.
- **Variants:** today's style of step list; a one-page plain contract; the same contract run through the OpenProse skill. Then each on a strong and a cheaper model, and the OpenProse route once pinned.
- **Questions only a test can settle:** how many tokens each variant reads; whether results vary more between runs without steps; whether the planted fault is caught or reported as done; whether a separate checker agrees with the agent's own "done"; whether pinning lowers the cost.
- **Run place:** the chat workspace (local files, no sign-in, no money).

## Sources

- Talk transcript: "Stop Telling Agents How", Dan Barrett, Raymond Weitekamp and Jose Montes de Oca, OpenProse, AI Engineer, https://www.youtube.com/watch?v=7T-gldvgfpo (read 2026-12-25)
- https://github.com/openprose/prose · https://github.com/openprose/prose/releases · https://github.com/openprose/prose/issues · https://github.com/openprose/prose/issues/190
- https://cdn.jsdelivr.net/gh/openprose/prose@main/skills/open-prose/SKILL.md (skill 0.18.1)
- https://openprose.ai · https://run.prose.md (sign-in page only) · https://www.ycombinator.com/companies/openprose
- https://turingpost.com/p/openprose-a-language-for-reliable-agents (2026-06-04; a guest post by one of the speakers, so counted as the maker's own)
- https://app.unpkg.com/aiwg@2026.5.10/files/agentic/code/addons/prose-integration/README.md
- https://www.startuphub.ai/ai-news/artificial-intelligence/2026/openprose-bets-contracts-beat-prompts-for-agents.md (2026-10-18; a summary of the talk, not used as separate evidence)
- https://news.ycombinator.com/item?id=50412596 (opened; not about OpenProse, not used)
- cbrain `docs/advisor/stack-briefing.md` (generated 2026-12-22), `concepts/harness-map.md`; agent-library `lab/README.md`, `lab/speed-run.md`, shelf rows `claude-code-power-user-tour`, `context-as-code`, `one-agent-per-goal`, `harness-prompt-audit`, `standard-agents`, `jev` (read 2026-12-25)
