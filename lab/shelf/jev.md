---
tool: Jev (TypeSafe AI)
does: "A paid API model that never writes text: you send material and named questions, and it returns typed yes/no, pick-one, score and image-box answers with calibrated probabilities, all questions in one pass in about 70 to 500 ms, priced per input token with output free"
verdict: shelf
verdict_note: "could take the stack's many narrow repeated judgments; no part needs it today, and it is a paid meter outside the subscription"
come_back_when: "test run: Jev, Claude Haiku and a plain rule on the same labelled examples of one narrow repeated judgment (the first look's own keep-or-drop call on shared items); then Charles's yes to a capped $5/month only if Jev wins"
blocks: [6, 15, 16, 17]
brief: jev
report: fast-typed-judgments-jev
reviewed: 2026-12-20
draft: false
gives: [typed yes/no pick-one and score answers with probabilities, many judgments per call in under a second, image boxes on a preview flag, a per-call model and probability log]
needs_beside: [a TypeSafe or Vercel AI Gateway key with a spending cap, network permission for api.typesafe.ai or ai-gateway.vercel.sh from the run place (both blocked from the cloud workspace on 2026-12-20), application code holding one questions-and-thresholds file, a labelled example set to tune thresholds, a generative model for any step that writes]
waits_on: ["a labelled example set from one running part", "a run point in the night run where events are written", "price: $5/month"]
stack_parts: [post-reader, video-reader, rd-lab, collector, nightly-loader, auditor, world-graph, cbrain-index, expert-ce, stack-advisor, checker, night-builds, overnight-runner, smoke-tests, cbrain-ui-app, email-watcher, vercel, s07, s10, b06, b15, b16, b17]
reusable_idea: "Split a judgment into many small typed questions answered with probabilities, let plain code combine them and act only above a threshold set per risk, and send the unsure middle to a slower model or a person"
could_unlock: "Afterward you could check every unattended write for meaning as well as shape before it lands, sort shared posts into piles as they arrive, and gut-check every night build's diff in under a second, joining Jev with ontology-guardrails and agent-event-ledger (auditor, world-graph, overnight-runner), x-bookmarks-pull (shared-posts, post-reader, rd-lab) and anti-slop-factory-practices (checker, night-builds), b06, b15, b17; first the night run's event run point, labelled examples from one part, and a yes to a capped key (Inferred)"
inferred: [could_unlock, verdict, verdict_note, come_back_when, blocks, gives, needs_beside, waits_on, stack_parts, reusable_idea]
---
## Verdict history
- 2026-12-20 · Shelf (test request ready; needs a capped key and the host allowed) · Tested: built the brief's keep-or-drop request offline with the official SDK and checked reach (both Jev hosts blocked from the cloud workspace) (fast-typed-judgments-jev report)
- 2026-12-20 · Shelf · Discovery, unattended (jev)
