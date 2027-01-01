---
tool: fx (Vercel Labs' small coding agent)
does: "Free, open-source coding agent (Apache-2.0) in one small program for macOS and Linux: type to it in a terminal, call it once from a script and get the result as data, connect it to a code editor, or put the same agent inside a JavaScript app with only the tools the app hands it"
verdict: shelf
verdict_note: "free, and its command-line program has the permission checks Pi lacks (the library has none); no part needs it today, it is pre-1.0, and it lists no Claude-plan sign-in, so model use is metered or on another maker's plan"
come_back_when: "an app screen needs an agent that looks things up over several steps, which one plain model call cannot do, or a scripted job needs its own small agent; then a test run beside that plain call and Pi, on the same jobs"
blocks: [6, 11, 16, 19]
brief: vercel-fx
report: agent-inside-an-app-fx
reviewed: 2027-01-01
draft: false
gives: [an agent that can sit inside a JavaScript app, one-shot script runs with the answer and each tool call as data, allow and deny rules for commands, a second-model safety review of risky actions]
needs_beside: ["a model (a metered key, a ChatGPT, Grok or Google AI Ultra plan, or a local model address)", a step limit or outside timer set by hand, "macOS or Linux, or Node.js 20 or newer for the library", a closed container for unattended runs]
waits_on: ["an app screen or scripted job that needs its own agent", "a capped model key or plan the library accepts"]
stack_parts: [cbrain-ui-app, vercel, checker, night-builds, overnight-runner, build-chats, agent-library, cbrain-mcp, project-state-mcp, project-state, github-mcp, s03, s06, s07, s10, b06, b11, b16, b19]
reusable_idea: "Take the agent part off the shelf and spend the effort on the few tools it is handed: an agent inside an app gets only those named tools, never a general shell, and after each job it is asked to explain in plain words what changed"
could_unlock: "Afterward you could open a stop waiting in the app and ask it follow-up questions there (why it stopped, what a yes changes, what a no costs), with each answer drawn only from that stop's own plan, decisions and build record, and linked to them. It joins fx's library with cbrain-ui-app (where stops are listed), project-state and github-mcp (the records), and the standard-agents row's rule of giving an agent only the tools its job needs (s03, s07). First it needs two or three read-only lookups, a yes to a capped monthly model cost, and a side-by-side showing it beats the plain model call the app already makes. It does not alert anyone or resume the job; those stay with b04 and the vercel-eve row. Inferred."
inferred: [verdict, verdict_note, come_back_when, blocks, gives, needs_beside, waits_on, stack_parts, reusable_idea, could_unlock]
---
## Verdict history
- 2027-01-01 · Shelf (the library keeps to the tools it is given; a blank answer comes back as "Done.", and nothing in it stops a loop) · Tested: about 75 scripted runs of fx's library, libfx 0.0.21, with a stand-in model (tool limits, forced failures, loops, crash recovery, two of our skills); the command-line program and a real model not run (agent-inside-an-app-fx report)
- 2027-01-01 · Shelf · Discovery, unattended (vercel-fx)
