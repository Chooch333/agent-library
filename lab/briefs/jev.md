---
title: "Fast Yes/No, Pick-One and Score Calls Inside the Stack's Running Parts - Jev (TypeSafe AI)"
type: discovery-brief
discovered: 2026-12-20
tools: [jev]
brief_url: ""
draft: false
mode: unattended
---

# Fast Yes/No, Pick-One and Score Calls Inside the Stack's Running Parts - Jev (TypeSafe AI)

Discovery Brief · 2026-12-20 · unattended first look

Judged as a decision step that could sit inside the stack's running parts. The parts it could serve are the ones where a model or a person answers the same narrow question many times. Examples: keep or drop a shared item, is this a duplicate, does this fact match its source, which expert seat fits, is this change risky. Read from the transcript of a shared YouTube video: AI Engineer, "I love you so jevving much", a 23-minute talk by Diogo Almeida, founder of TypeSafe AI. The auto-captions spell his name "Diego". The video was read from its transcript only. Three other saved transcripts about Jev were read as extra sources: Mixture of Experts, Ray Amjad and Matthew Berman. After those came TypeSafe's own blog, docs and skill repo, Vercel's AI Gateway docs, and the community catalogue madewithjev.com.

Evidence marks: **Published** = from a transcript or a page checked today. **Assumed** = our judgment. **Inferred** = Claude's own answer to a use-case question, given unattended. Nothing here is Tested.

## What it is

Jev is an AI model that never writes text. You send it a **state** and a set of named **questions**. The state is the material to judge: a string, a JSON object or a list, and on newer versions PNG or JPEG images. It returns a typed answer to every question at once, each with probabilities. *Published.*

The question types (TypeSafe calls them primitives): *Published.*
- **Noul**: a yes/no. Returns the probability that the statement is true.
- **Choice**: pick one of up to 255 options you name. Returns a probability for each.
- **Score**: a position on a scale of up to 11 levels you define (for example 0 = routine, 3 = outage).
- **Box**: where something is in an image, as four edges. Needs Jev 1.14 or later.

TypeSafe calls this a **System One model**, after Kahneman's fast, intuitive "System 1" thinking. It contrasts that with chat models, which are slow, deliberate "System 2" thinkers. It trains with a method it calls **RLCD** (Reinforcement Learning for Calibrated Decisions): the probabilities are tuned so that higher confidence means higher accuracy across many answers. It answers every question in one pass rather than token by token, which TypeSafe says makes a call take 70 to 500 ms. *Published.*

The talk itself is mostly argument rather than a product demo. Almeida says chat models are tuned to please a person in the loop, which is why they rarely get trusted with background work. He puts it as "Einstein 95% of the time, but Mr. Bean 5% of the time", and says you cannot automate if you cannot tell which is which. He pitches Jev as "a fourth semantic logic gate" for ordinary software, meant to be composed many times in code. His idea list includes agents sharing memory via a map-reduce over past runs, semantic type checks inside a linter, real-time security screening, and filtering out AI slop. *Published (transcript).*

Terms used below:
- **Threshold**: the probability above which code acts on an answer. Below it, the case goes to a slower model or a person.
- **Alias**: a moving model name (`jev-latest`), as opposed to a pinned version (`jev-1.16.0`).
- **Vercel AI Gateway**: Vercel's paid proxy to many AI models, billed through a Vercel account.

## Verdict by tool

| Tool | Verdict | Come back when |
|---|---|---|
| Jev (TypeSafe AI) | Shelf | test run: Jev, Claude Haiku and a plain rule on the same labelled examples of one narrow repeated judgment (the first look's own keep-or-drop call on shared items). After that, Charles's yes to a capped $5/month, only if Jev wins |

Not Never. Claude can drive it with no screen (HTTP API, Python and JavaScript SDKs, an MIT agent skill). Company use is allowed under a commercial API with a data processing agreement. Nothing about it is unsafe. It is a paid meter outside the Claude subscription, and no running part needs it today. Under the verdict rule both of those make a Shelf. *Published / Assumed.*

## Where it fits

**Harness:** *Assumed.*
- s07 (check on screen) and b06 (planner, builder, checker): a cheap first pass of many narrow checks on a build's output or diff. Anything flagged goes to Claude.
- s10 (iterate alone): decisions fast and cheap enough to run on every item, every night, unattended.
- b17 (rubric per domain): a Score question is a written rubric with levels.
- b16 (one skill per tool pack): picking one skill or tool from a long list, as in TypeSafe's skill-suggestion cookbook.
- b15 (health check): scoring log lines or check results for severity.

**Stack parts, by id:**
- **post-reader, video-reader, rd-lab:** the keep-or-drop call on shared posts and videos (is there a tool worth a shelf row?) is a Noul plus a Choice. *Inferred.*
- **collector, nightly-loader:** choosing which waiting articles to read each day. *Inferred.*
- **auditor, world-graph:** "does this fact follow from its source passage" (TypeSafe's verifying-answers cookbook), and "are these two records the same entity" (its entity-alignment cookbook). *Inferred.*
- **cbrain-index:** re-ranking search results before Claude reads them. *Inferred.*
- **expert-ce, stack-advisor:** choosing which expert seats or shelf rows a piece of work touches, picked from the full list. *Inferred.*
- **checker, night-builds, overnight-runner:** a gut-check list of yes/no questions on each night build's diff, with only the flagged items going to Claude. *Inferred.*
- **smoke-tests, cbrain-ui-app:** a Jev-driven browser agent clicking through the app's flows after a deploy. *Inferred.*
- **email-watcher:** mail screening is the vendor's own showcase use. It would need a decision on where that step runs before anything else. *Assumed.*
- **vercel:** Jev is reachable through Vercel AI Gateway (`typesafe-ai/jev`), billed with the rest of the Vercel account. *Published.*

The expert bench already has a Jev craft seat (`experts/jev/BRIEF.md`). That seat covers how questions, thresholds and caps are written. This brief gives the tool its first shelf row. *Published.*

## What we could use it for

**Now** (Inferred):
- No part needs it today. Each narrow judgment above is handled now by Claude, by a plain rule, or by a person. Using Jev would add a separate paid key.
- The idea is usable at once without the tool. Split a judgment into small typed questions, combine the answers in code, act only above a threshold set per risk, and send the unsure middle to Claude.

**Later** (Tech Scout, Inferred; each is a possibility, not a forecast):
- **Meaning checks on night writes.** Next to the ontology-guardrails shape script, Jev answers "does this fact follow from its source passage" and "is this the same entity as an existing record" before an auditor, world-graph or first-look write lands. Agent-event-ledger keeps every answer and its probabilities, so thresholds can be re-tuned by replaying past nights rather than guessed. First: the run point in the night run where events are written, which both of those rows already wait on.
- **Shared posts arrive sorted.** A Jev pick-one puts each shared post into a fixed pile at intake, the missing half of the x-bookmarks-pull "come back when". First: a short pile list and about 40 labelled posts. A wrong pile is cheap to undo.
- **Gut checks on every night build.** A long list of literal yes/no questions runs on each diff in under a second, after the typed checks from anti-slop-factory-practices; only flagged items go to Claude. The questions file can be scored against Claude Haiku and open models with the pi-coding-agent fixed comparison. First: a small set of finished builds with known faults.
- **Watched pages that only wake for changes that matter.** A parallel-web-search Monitor alert passes one Jev yes/no before the collector queues it. First: the Monitor half's card on file.
- **Cost of all of these:** one more paid meter on its own capped key. Words inside shared posts and pages can steer the answer, so none of these lets Jev alone decide anything that reaches a person.

**Cannot:**
- Write anything: replies, code, summaries or explanations of its answers. *Published.*
- Count, do arithmetic, or compare dates reliably. TypeSafe's docs say to do these in code. *Published.*
- Run locally. The weights are not published, and it is served only from TypeSafe's API or gateways. *Published.*
- Be tuned on our own data. The same weights serve every account, and you shape it only through the state, the instructions and the criteria. *Published.*

## What we checked

| Fact | Finding | Mark |
|---|---|---|
| Maker | TypeSafe AI. Founder Diogo Almeida (formerly OpenAI, where he worked on the instruction-following research behind ChatGPT, per his launch post) | Published |
| Age and version | Launched in early access 2026-09-15. Jev 1.14 on 2026-10-14 (images, Box, long context as preview features). Jev 1.16 launched 2026-12-16 as the first "LTSafe" model, supported through at least 2028-12-16 with 12 months' notice before retirement. Today `jev-latest` points to 1.14 and `jev-preview` to 1.16. About three months old; the agent-skill repo has 2.9k stars; madewithjev.com lists 855 builds (updated 2026-10-23) | Published |
| Price | $0.042 per million input tokens, output free. 1.16 is half price through 2026-12-31. A US-only endpoint costs 1.1×. A Sept video reports $5 of starter credit. Builders report 500 emails for 3.5 cents and 1,000 yes/no calls for about $0.04 | Published |
| Limits | 64k tokens per request and 32k per question. Up to 262k with an opt-in "Danger Zone" header. Rate limits are set per organization | Published |
| Company use | Commercial API with a data processing agreement. Not trained on customer requests. Zero data retention for enterprise only. Default routing may process requests in other regions | Published |
| Runs with no screen | Yes: HTTP API, Python and JavaScript SDKs, a Claude Code plugin skill (`typesafe-ai/skills`, MIT), and Vercel AI Gateway | Published |
| Access | A waitlist was mentioned in a September video. Whether sign-up is open today was not checked | Assumed |
| Vercel AI Gateway | Supported. Billed through the gateway, with "decision fallbacks" that rerun an unsure answer on another model. One community thread title reports a 403 "no providers available" on a Hobby team | Published |
| Tech Scout | Seated by the night session after the helper (the Later lines and `could_unlock`); no hard error found, verdict stands | — |

## What else does this job

- **Claude Haiku on the existing capped key:** writes and reasons as well as deciding. Slower and costlier per call, but already paid for and in use on the anthropic-api parts. *Published / Assumed.*
- **Plain rules and regular expressions:** free and exact whenever the answer already sits in a field or a pattern. TypeSafe's own docs say to use code first when code can compute the answer. *Published.*
- **Structured outputs from any chat model:** typed JSON, but generated token by token, with no calibrated probabilities. *Published.*
- **Open small decision models** (Cloudflare's clef-flash under Apache 2.0, and others listed on madewithjev.com): can run locally (b11). Not checked today. *Published / Assumed.*
- **What Claude does today without it:** answers each judgment inside its own run, reading the item in full. *Assumed.*

## What others are building with it

- **Gregor Zunic (Browser Use):** a small open-source browser agent. Jev picks the next action from the page structure at every step, and a small LLM steps in only to type. Flight search took about 7 s and $0.004, shown on video at 1× speed. Listed on https://madewithjev.com (page updated 2026-10-23). *Published.*
- **Ronak Malde:** Jev joined to an LLM planner (GPT Astra) beat Minecraft's Ender Dragon in 8 m 43 s for under $1. Jev makes the instant moves and the LLM keeps skills and strategy. The code is open-sourced and shown in one recorded run. Also listed on https://madewithjev.com. Ray Amjad rebuilt the same split in his video of 2026-09-18 (https://www.youtube.com/watch?v=ScvXFi4MUSc), with the planner reviewing Jev every two minutes, and showed it reaching a diamond pickaxe. *Published.*
- **Ray Amjad, same video:** Claude Code with TypeSafe's skill used Jev to grade every code comment in a project, 150 comments in 9.3 s for about one cent. Rewrites of the flagged ones were then fanned out to Haiku agents, and he showed it running. He also showed sketches of plain-language linters and code-smell passes, costed but not shown finished. *Published.*

## Requirements check

- **arch-renders:** Jev can read PNG and JPEG images. A conceptual path exists for checking a rendered still against the conventions list (requirement 1, for example "is there opening text naming the project"). It cannot make or improve graphics (requirement 4), and the storyboard and motion menu are not its job. *Assumed.*
- **family-arcade, game-dev:** builders have shown Jev as the quick decision-maker in games (Mario, Minecraft). A conceptual path exists for a computer player that asks Jev on a timer from a server. The arcade's games run in the browser on the family's devices, so every call would need a server holding the key and a running meter. Not needed for "looks like a real game". *Assumed.*
- **maker-build, revit-model-states:** not this tool's job. *Assumed.*
- It serves no listed speed run today. That makes it a Shelf with a "maybe, when…", not a Never. *Assumed.*

## Risks and cover

- **Price may change:** TypeSafe says it cannot prove its pricing is not subsidized. Cover: a hard monthly cap on its own key, and a questions file that also runs on Haiku. *Published / Assumed.*
- **Answers shift when the alias moves:** `jev-latest` changes on each release. Cover: pin `jev-1.16.0` (supported to 2028-12-16), log the model field on every call, and re-check thresholds before switching. *Published.*
- **Words inside the state can steer the answer:** the docs say injected or slanted text can move the result. Shared posts, transcripts and mail are exactly that kind of input. Cover: Jev's answer never acts alone on anything reaching a person, and the unsure band goes to Claude. *Published / Assumed.*
- **Confidence read as correctness:** calibration holds across many answers, not for each one, and the `confidence` field measures spread, not the chance of being right. Cover: thresholds tuned on our own labelled examples, with the band between 0.3 and 0.7 given its own outcome. *Published.*
- **Known weak spots:** literal reading, a lean toward the first option in a Choice, falling accuracy on a long noisy state. Cover: one literal question per idea, shuffled option order in tests, and state filtered in code first. *Published.*
- **Preview features:** images, Box and long context are marked preview ("Danger Zone") and may change. Cover: text-only questions for anything relied on. *Published.*
- **Data leaves the stack:** requests go to a third party and may be processed in other regions. Cover: harness data only in any test, and the US endpoint if needed. *Published / Assumed.*
- **Gateway plan limits:** a community thread title reports Jev unavailable on a Vercel Hobby team. Cover: a direct TypeSafe key for the test. *Published (thread title only).*

## If adopted

- **What gets built:** one questions-and-thresholds file and a small function inside one running part, called from application code on its own capped key. The unsure band falls back to today's path.
- **Dollars:** at $0.042 per million input tokens, several thousand short decisions a day stays under $5/month. Capped at that figure.
- **Your hours:** creating the key and setting the cap (about 15 minutes), and reviewing about 40 labelled examples once (about an hour).
- **Proof of done:** a month of logged calls where Jev's acted-on answers match a weekly spot check at least as well as the path it replaced, at the logged cost.

All *Assumed.*

## Test run, if we do one

- **Test problem:** on a narrow judgment the stack already makes, does Jev agree with the recorded outcome as often as Claude Haiku, and faster and cheaper per item?
- **Input:** about 40 past shared posts and videos whose first look is already recorded (filed, or dropped as having no tech in it), each as its saved text with no steer.
- **Variants:** (a) Jev 1.16 pinned, one Noul ("does this show a named tool, product or technique") plus a Choice for the kind of item, and a companion "none" option; (b) Claude Haiku on the existing capped key with the same questions; (c) a plain keyword rule.
- **Questions only a test can settle:** agreement with the recorded outcomes; whether Jev's unsure band holds the cases the other two get wrong; round-trip time from a Claude Code cloud task and from a Vercel function; cost per item; whether answers change when options are reordered; whether Vercel AI Gateway serves Jev on the stack's Vercel plan.
- **Run place:** the chat workspace (a script calling the HTTP API), after Charles creates a TypeSafe key with a spending cap. The starter credit should cover it. Check first that the cloud workspace can reach TypeSafe's API host; it blocks some outside hosts.

## Sources

- Transcript: "I love you so jevving much", Diogo Almeida, TypeSafe AI, AI Engineer, https://www.youtube.com/watch?v=Cyt3LU8TyNc
- Transcript: "Jev in under 10 min", Mixture of Experts, https://www.youtube.com/watch?v=r_3WJJulP3Q
- Transcript: "Jev Gives Your Coding Agents GUT INSTINCT", Ray Amjad, https://www.youtube.com/watch?v=ScvXFi4MUSc
- Transcript: "8 Jev Use Cases That Feel Like Cheating", Matthew Berman, https://www.youtube.com/watch?v=jGD_UR4wMJc
- https://typesafe.ai/blog/introducing-system-one-models-and-jev
- https://typesafe.ai
- https://docs.typesafe.ai/models
- https://docs.typesafe.ai/concepts/system-one
- https://docs.typesafe.ai/model-jaggedness
- https://docs.typesafe.ai/confidence
- https://docs.typesafe.ai/agent-skill
- https://docs.typesafe.ai/patterns
- https://docs.typesafe.ai/cookbooks
- https://github.com/typesafe-ai/skills
- https://madewithjev.com
- https://vercel.com/docs/ai-gateway/sdks-and-apis/typesafe
- https://vercel.com/changelog/typesafe-ai-jev-now-available-on-ai-gateway (search result)
- https://community.vercel.com/t/ai-gateway-jev-returns-403-no-providers-available-on-hobby-team/49885 (search result title only)
- cbrain `docs/advisor/stack-briefing.md` (generated 2026-12-18, read 2026-12-20)
