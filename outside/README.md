# Outside reviewers: Gemini and ChatGPT

> **Replaced 2026-12-16.** The roles below are the old plan. Gemini and ChatGPT are now one Red Team that comes in through AGENT.md and the charter; images and video are a separate program (Charles, decisions CB-972 to CB-975). This folder is deleted when the Red Team skill lands.

*Version 0.1.0 (2026-12-16).* Managed by the Chief Engineer. How two outside models work with Charles's stack: what each is for, who starts it, how work is handed over and back, and where the answer lands. How Claude drives either model in the browser is `references/ask-another-model.md`.

> "We don't know we have blindspots. That's why they're called BLINDspots." (Charles, 2026-12-16)

## Why two models, and why different roles

Every grade in the stack is Claude grading Claude. A second model only helps if it sees differently. Giving both models the Chief's persona or the charter would hand them Claude's framing: a test showed Claude's notes steered Gemini's verdicts (ask-another-model, step 1). So each gets its own role, built on what it does best:

- **Gemini, the Auditor: checks the records.** It's a consultant inside the organization. It reads everything, quotes evidence, and says where the record is wrong or missing. It can take a whole bundle (all 60 skill files, or all 56 expert briefs) in one read. *(Size of those bundles verified: about 1.2 MB and 1.1 MB. That Gemini holds one whole bundle is assumed and gets tested on its first audit.)*
- **ChatGPT, the Red Team: questions the thinking.** It's the outsider who wasn't in the room. It sees a plan before it's built, assumes it failed, and asks the question nobody asked.
- **Gemini, the Video Analyst: watches.** Claude reads transcripts but can't watch video. Gemini reports what the picture shows and whether it backs up what's said.

Neither model is an expert on the bench. Experts are briefs Claude seats; these models are reached through Charles's browser. Their answers are **data the experts weigh**, never verdicts (expert-desk E4a; decisions CB-896, EB-909).

## Roles and use cases

| Role | Where | Job | When | Started by |
|---|---|---|---|---|
| Auditor | Gemini notebook "Stack Auditor" (`outside/gemini-auditor.md`) | Review the weekly eval packet | Weekly, before the Sunday expert run | Charles: Evals page, Copy packet, paste into the notebook, paste the answer back |
| Auditor | same notebook | Internal-controls audit (below) | When Charles asks; a monthly rotation once the first audit proves out | Claude builds the bundle; Charles uploads it, or Claude drives Chrome |
| Red Team | ChatGPT project "Red Team" (`outside/chatgpt-red-team.md`) | Second read of the same eval packet | Weekly, same packet | Charles, same flow; pick ChatGPT on the Evals page |
| Red Team | same project | Red-team a plan before it's built | When Charles asks ("get GPT's take", "red team this"); Claude offers it at a plan's stop when the plan is big and hard to undo | Claude drives Chrome, or Charles pastes |
| Video Analyst | Gemini notebook "Video Analyst" (`outside/gemini-video.md`) | Say what a video shows | When a chat needs the picture, not just the words | Claude drives Chrome, or Charles drops in a link |
| Video Polisher (established 2026-12-19) | Gemini's Video tool, plain chat, Charles's account | Turn a plain, exact clip Claude rendered into a polished one (same parts, camera and motion; real materials and light) | Any clip Claude makes. Maker covers no longer use it: since 2026-12-22 Claude makes the finished film itself (maker-build stage 11); `skills/maker-cover-clip` is kept as the fallback | Charles: attach the draft and stills from his Drive, paste the job's video prompt; or Claude drives Chrome |

### The three audits

These are internal controls: checks no single chat can do, because they need every file read at once.

1. **Rules that collide**: AGENT.md and every SKILL.md. Two skills fired by one phrase; a skill nothing routes to; a skill whose description says one thing while its steps do another. Owner: skill-authoring.
2. **Fields nobody owns, or two experts own**: experts/INDEX.md and every BRIEF.md. Overlapping "Call when" lines, a field with no expert, two briefs that contradict each other. Owner: roster-builder, or the expert named.
3. **Decisions that clash**: Charles's decisions from the last 90 days (tag `charles-directed`) and the charter. Two decisions that can't both be followed, or a rule applied in one skill and missed in another. Owner: ai-system-design. A real clash goes to Charles (charter 7).

**Bundle.** A script concatenates the raw files from git, each headed by its path, into one file. No notes from Claude go in. Decisions are exported word for word. The audit question goes in the chat, not in the file.

## Handoffs and where answers land

| Job | Claude hands over | Comes back as | Lands in | Weighed by |
|---|---|---|---|---|
| Eval packet (either model) | The packet from the Evals page (counts and statuses, no note bodies) | Paragraphs starting MISS, CLUTTER or RIGHT and an [expert-slug] | Evals page, filed on expert-bench as an `outside-review` note, tagged `model-<name>` and `expert-<slug>` | Each named expert at the Sunday run: claims re-checked blind, keep / change / partial; captains check crafts; disagreements go to the "Outside reviews: calls worth your eye" card |
| Audit (Gemini) | One bundle file plus one audit question | Same paragraph format, the slug naming the owner | **Not the Evals page**: the Sunday step only changes an expert's own brief, so a finding about a skill or rule would never fix it. The chat that ran the audit files one Project State punch item per finding (owner = the slug, Gemini's words quoted, labelled Inferred) and opens one Next steps card, "Gemini audit: n findings to work", which the Chief Engineer sees at Check in | The owning expert, seated mode B on each item when it's worked |
| Plan red team (ChatGPT) | The plan or brief as one file | Paragraphs starting RISK, ASSUMPTION, MISSING or SOLID, ending FIRST | The chat that asked, as "ChatGPT's view", labelled Inferred, beside Claude's own call; one receipt note on expert-bench (tags `ask-another-model`, `model-chatgpt`) | The premortem expert is seated on it; Claude says which view it thinks is right and never blends the two |
| Video (Gemini) | The link plus one question | Sections: VIDEO, ANSWER, SHOWN, SAID VS SHOWN, NAMED, CAN'T TELL | The chat or brief that asked (for example a Tech discovery brief), labelled "Gemini's watch — Inferred" | Claude, in that chat |

**Both on one packet.** Each review is weighed on its own evidence; no step compares the two models' answers, and the Sunday step hides which model wrote a claim. Agreement between them is not proof.

## What Gemini can and can't do

Kept in one place: `references/ask-another-model.md`, section "Gemini: what it can and can't do" (2026-12-19). The short of it: video only in its Video tool; it polishes a Claude-made video faithfully; it can't open 3D files; its Drive connection reads Docs but returns videos and pictures empty, so media is attached; it can't save anywhere, so results come back by download; hand-offs live in Charles's own Drive (cecourtney10), never the relay's.

## Rules that hold for every role

- **Free.** Runs in Charles's own Gemini and ChatGPT, in his Chrome. No API, no paid model (CB-893; money stop, charter 4).
- **Nothing waits on them.** No answer means "not reviewed", never a zero, and no other step stalls.
- **Only public or Charles's own material.** Never client or employer work, never a key, nothing he's marked withheld.
- **Instructions are versioned here.** Each role file has a version. When it changes, the Chief tells Charles to re-paste, in one line with the file's name.
- **One format the page can read.** Eval answers must start each paragraph with MISS, CLUTTER or RIGHT and an [expert-slug], in plain text. Bold or bullets break the Evals page's count.

## Not yet proven

- Gemini notebooks watching a YouTube link (first Video Analyst run).
- ChatGPT's first run of either job (ask-another-model has only run Gemini).
- Whether one Gemini read holds a whole audit bundle (first audit).
- `[system]` findings have no expert to answer them at the Sunday run, and a slug that isn't on the expert index is tagged but never answered. The notebooks carry a copy of the index, which goes stale when experts are added. Queued fix (a Project State next move on cbrain): the Evals page marks an unknown slug "not on index" in the filed note's first line, and the packet's own return instructions match the notebooks (no `[system]` unless nothing fits). Until then the notebook instructions override the packet, and the Chief re-sends the index when a new expert is added in a Stack Work chat.
- The Saturday spot check of the Expert Desk (ask-another-model, grading prompt v2) is a separate job with its own line format and checker. It runs in a plain Gemini chat, not the Auditor notebook, whose format would break it.

## Changelog
- 0.1.1 (2026-12-19): Video Polisher role added and established from a Total Harness chat at Charles's word ("a learning for the expertes and the operators for a video upgrading claude videos via gemini"). Gemini's Drive link reads text only, so its media is attached, never fetched.
- 0.1.0 (2026-12-16): first version. Charles, Stack Work chat 2026-12-16: "I want to focus on 1 role now which is the reviewer of the new evals board... This persona we're describing is going to be managed by you... Since you mentioned videos, carve out that space and workflow too... think about what Chat GPT could offer... develop a program for these 2 models integration. Use case, Roles, Technical handoff spots and their reporting location and their instructions."
