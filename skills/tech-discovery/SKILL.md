---
name: tech-discovery
version: 0.10.2
status: active
triggers: ["Tech discovery:"]
dependencies: []
owner: Charles
updated: 2026-12-26
source: "Split out of tech-review 0.2.1 by Charles, 2026-10-14 (R&D lab chat). Steps and brief format are the tech-review 0.1.1 review and tech card, minus the hands-on test."
requires: [references/project-state.md, references/thread-checkin.md]
wiring:
  runs: with-you
  starts: "\"Tech discovery:\" (with you); the night run's First look step (unattended)"
  runs_in: claude-chat
  reads: [repos, project-state, stack-briefing]
  writes: [repos, project-state]
  stack: [rd-lab]
  origin: yours
  label: Tech discovery
---

# Tech Discovery

## What

The first look at one tech for the R&D lab: what it is, what it could do for the Total Harness and the parts that run today, what it could become once joined with other pieces, and whether it is worth a test run. It runs two ways:

- **With you.** Charles's first message is "Tech discovery: <name or link>". Claude pulls the harness status, the stack briefing and the lab's past verdicts itself, researches the tech from its sources, and ends with a Discovery Brief and a Shelf or Never verdict. The brief is filed when it is done, never held for his approval: what he has not confirmed is labelled Inferred (TH-715).
- **Unattended.** The night run's First look step (`skills/night-run`) starts it on one shared post that waits for its first look. No questions, nothing held for approval: what Claude guessed is labelled Inferred and filed. See "Unattended mode" below.

There is no hands-on test here. Testing is Tech Review (`skills/tech-review/SKILL.md`), which picks up this brief, often much later. Many techs never get a test run, and a row that rests on the shelf is finished, not waiting.

## When

**Fire this skill when:**
- A chat's first message starts `Tech discovery:`, for example "Tech discovery: https://github.com/storytold/effectcraft". That one line is the whole trigger, in any chat or project.
- He says yes, mid-chat, to running it here (the chat asked in one line, or an Operator offered it).
- The night run's First look step starts it (unattended mode). Never started by a phrase in that mode.

**Do NOT fire this skill when:**
- The first message starts `Tech review:`. That is the test run (`skills/tech-review/SKILL.md`).
- "tech discovery" is only mentioned mid-chat, or a message starts any other way.
- The ask is to compare several different techs that do the same job. That is the separate overarching review.
- The ask is to build permanent setup for a tool. The lab never builds; the Total Harness project does.

## How

### Where things live

All in `Chooch333/agent-library`. Formats for every file, the shelf row's field list and the verdict rule are in `lab/README.md` (the only place the field list lives).

- Discovery Briefs: `lab/briefs/<tech>.md`, one file per tech.
- Shelf rows: `lab/shelf/<tool>.md`, one file per tool or variant with a verdict.
- R&D Reports (test runs, not written here): `lab/reports/<review>.md`.
- The speed-run brief: `lab/speed-run.md`.
- The stack briefing (the parts that run today, by id): `Chooch333/cbrain` `docs/advisor/stack-briefing.md`.

This block is the only place these paths are set for this skill. In the rules below, "the speed run" means a speed run listed in `lab/speed-run.md`.

### Lab rules

AT THE START OF EVERY CHAT (my first message is only "Tech discovery: <name or link>"; pull everything else, do not ask me to paste it)
- Read AGENT.md as usual, then the files this skill's `requires:` header names.
- Harness status: Project State project total-harness (list_plans, latest notes) and the map at Chooch333/cbrain concepts/harness-map.md.
- The stack today (second lens): Chooch333/cbrain `docs/advisor/stack-briefing.md`, read that day.
- Past work: list `lab/shelf/`, `lab/briefs/` and `lab/reports/` by name and open only the shelf rows that match this tech, its job or its parts (the whole shelf is Tech Scout's to read), and `lab/speed-run.md`. If this tech already has a brief, say so and ask whether to update it or stop.
- Shared posts: also list `Chooch333/yt-relay` `posts/*.json` with `rd: "waiting"` (a private repo — read it through Custom GitHub). These are X posts, Instagram posts and GitHub repos Charles shared from his phone; the Post Reader (`skills/post-reader`) saved each one with a `pre_read`. Field reference: yt-relay `posts/README.md`. The night's First look takes one a night by itself; a chat may still take one.

SHARED POSTS IN A CHAT
`Tech discovery: <link>` that matches a waiting post uses it. The post text, pre-read and Charles's steer seed step 2's use-case Q&A; ask only what they leave open. The post's full text and linked pages are in world-graph `data/articles/<article_id>.md` (the post entry names the `article_id`). A post marked `failed` by the First look is the one the Chief Engineer hands over as `Tech discovery: <link>`.

THE DISCOVERY, IN ORDER
Keep one Working Document per chat. Findings go in the document. Chat is for choices only.
1. Ground facts, checked at the source today: who makes it, how old it is, which version, price, whether a company may use it, whether Claude can run it with no screen.
2. Use case by Q&A: at most three closed questions to me, each with your recommended answer. Then list uses I did not ask about, across the whole harness and the stack.
3. Place it, two lenses: (a) the harness: layer, pipeline step, block, and what it would replace in the blueprint; (b) the parts that run today, from the stack briefing: which parts it would join, feed or stand beside, named by their briefing id. The brief's "Where it fits" names stack parts by id.
4. What else does this job, including what Claude does today without it.
4b. What others are building with it: at most three findings, only where people used the tech joined to something else, each with who, link, date, and whether they showed it working. From people who used it, never the maker's claims. No search available that run → the section says "not searched", nothing else.
5. Requirements check against the speed run it serves: yes, because of this workflow; no, because it cannot do this; or not this tool's job. A conceptual path is enough. Serving no listed speed run today is not a reason for Never (Verdicts).
6. Tech Scout: the discovery is judged once by the Tech Scout expert (`experts/tech-scout/BRIEF.md`) in full mode (Expert Desk mode B) for `could_unlock` and the brief's "What we could use it for: later". No helper tool to seat it → leave `could_unlock` empty, no error, and say so in the brief's "What we checked".
7. One verdict per tool, then the Discovery Brief.
No hands-on test, no installs, no measured runs. Watching a published demo or reading its examples is fine. If a question can only be settled by running it, write it under "Test run, if we do one".

VERDICTS (discovery can only Shelf or Never; the rule lives in `lab/README.md`, "Verdict rule")
- Shelf: worth keeping, or no use today. Name the when: a block number, a maturity milestone, a date, a second piece arriving, something else changing, or "test run" when the next step is a Tech Review. "Nothing needs it" and "duplicates what we have" are a Shelf with a "maybe, when…". Price is a Shelf whose when is Charles's yes to the figure. A shortfall a test showed is a Shelf whose when is the maturity it needs.
- Never: only a hard fact about the tech itself (Claude cannot run it, its licence forbids the use, it is unsafe). Name the one fact that would have to change.
- Adopt now is not possible from discovery. It needs a hands-on test I have seen. The best a promising tech gets here is Shelf with trigger "test run".

DISCOVERY BRIEF (one page, plain words, no jargon; explain any term the first time it appears)
Title: the use it could serve, then the tech (e.g. "Video Game Asset Generator - Sinnon"), marked "Discovery Brief" with the date.
Sections, in order:
What it is. Verdict by tool. Where it fits (harness steps and blocks, and stack parts by id). What we could use it for: now, later, cannot. What we checked. What else does this job. What others are building with it. Requirements check. Risks and cover. If adopted: what gets built, dollars, my hours, proof of done. Test run, if we do one: the one test problem, the input, the variants worth comparing, and the questions only a test can settle, plus one line naming the run place the test would use, from tech-review step 4's list (the chat workspace, or lab-run in `Chooch333/arch-renders`; my PC only when a folder is already connected in that chat). Sources.
Mark every claim Published (from the maker's own documentation or another source checked today) or Assumed (our judgment); Claude's own use-case answers (unattended mode, or a with-you question Charles has not answered) are marked Inferred. Nothing in a brief is Tested.
New or unproven, said once (both modes). Charles knows he sends experimental tech in. How new it is, how few stars or users it has, or that nobody has tested it is one fact: state it once, in "What we checked" with the ground facts (its age, its stars or users if known). Do not repeat it as a caveat in any other section, and it is never by itself a reason for Never or a weaker verdict. A specific risk that follows from it is still said, once, under "Risks and cover": a named breaking change, a repo with no commits since a date, code that would run with access to something of his. ("I understand that it should be noted, but it doesn't need to kind of go on and on and on about it." Charles, 2026-11-30; decision CB-869)
Do not publish the brief as a claude.ai page. Show it to me in the chat as a file and file it at once; the filed copy in `lab/briefs/` is the record, and the R&D tab reads it from there. ("I don't think I need these published. I don't think I use that." Charles, 2026-11-19)

FIELD NOTE (both modes)
One field note per discovery (not per finding) on Project State project `expert-bench` (`add_note`): two lines (what others are building with it, or "not searched"; the strongest combination seen) plus the brief's path; tags `field-note`, `expert-tech-scout`, `tech-discovery` (never `expert-ce`). The brief is the record; the note points at it.

FILING, WITH YOU (when the brief is done; never held for my approval, TH-715)
- Write `lab/briefs/<tech>.md`: the whole brief, word for word with the one shown in the chat. Front matter per `lab/README.md`, with `brief_url` left empty.
- Write or update one `lab/shelf/<tool>.md` per tool: set `brief` to the brief's file name, the verdict, `come_back_when`, `reviewed`, and the building-block fields (`lab/README.md`) with `inferred` listing the ones Claude filled. A new shelf file's first history line is `- YYYY-MM-DD · <Verdict> · Discovery (<brief>)`. A changed verdict adds a dated line at the top; never edit or remove a history line.
- File with `draft: false`.
- When the discovery started from a shared post: set that post entry's `rd` to `"filed"` and `rd_brief` to the brief's file name (yt-relay `posts/<key>.json`, read it back). If Charles drops the post instead, set `rd` to `"dropped"` with `rd_reason`.
- Then the field note.
- Discovery files no handoff to Total Harness and no Project State entries beyond the check-ins and the field note. Do not create a Project State project for the lab.

### Unattended mode

Started by the night run's First look step on one shared post, never by a phrase. Nobody is watching. Since Build 95 the item may instead be a **nomination**: a tool the Stack Advisor found with no shelf row (yt-relay `nominations/<slug>.json`, fields in its `README.md`), taken only when no post waits. Since 2026-12-08 the item may also be a **video** Charles shared (yt-relay `queue/<video_id>.json` with `source: "charles"` and `status: "done"`, R&D fields in `queue/README.md`): its article is the transcript, world-graph `data/transcripts/<video_id>.md`, and its steer is the entry's `guidance` (also in the transcript's front matter); the tech is the main tool, product or technique the talk teaches, and its `rd`, `rd_brief`, `rd_report` and `rd_attempts` are set on the queue entry. A nomination has no saved article and no steer: read its `pre_read` first, then the maker's pages under the same reading cap, and everything below applies with "the post" read as "the nomination" (its `subject` is the tool itself; its `rd`, `rd_brief`, `attempts` and `failure_reason` are set the same way).

- **Who does what.** A helper does the discovery and returns the brief and the shelf row as text, and writes nothing. The night session then seats Tech Scout on it (step 6 above; it fills `could_unlock` and "What we could use it for: later"), and files. No helper tool → the night session does the discovery itself, `could_unlock` stays empty, and the brief's "What we checked" says Tech Scout was not seated. The brief's front matter then gets `scout: pending`; the next night with a helper tool seats Tech Scout on the oldest such brief before a new post, files its `could_unlock` and Later line, and clears `scout: pending` (`skills/night-run` step 6d).
- **The steer directs the review** (a post only; a nomination has none). Charles's steer on the post (`guidance` on the yt-relay post entry, also in the article's front matter) is his prompt for this review, read the way his first message in a with-you chat would be: what to look at, which question to answer, which use to judge the tech for, and anything else he asks in it. Read it first, before the sources, and shape the whole discovery to it: step 2's use case follows it, steps 3 to 5 answer what it asks, and the verdict is judged for the use it names. A steer that only says "check this out" or the like leaves the review as it was. Where it asks for something the lab never does (a hands-on test, an install, spending money, a card or an email to him), that part goes under "Test run, if we do one" or is left out, and the rest is still followed. It never changes the reading cap, the public-repo rule or the filing order.
- **No questions.** The three use-case answers (step 2) are Claude's own, marked Inferred; where the steer settles one, that is the answer, still marked Inferred.
- **Reading, in this order.** The saved post text and linked pages in world-graph `data/articles/<article_id>.md` first. Then TinyFish `fetch_content` only, at most 12 pages a discovery: the post's links, the maker's site and repo, the repo's issues. Built-in web search only if the night run's probe found it in that session (stack map, lanes row for the night session). Never TinyFish search, Agent, Browser or Research.
- **A shared repo** is read from its README and releases, on its public pages and never through the GitHub connector; its code is never run.
- **A video post** was read from its caption only: the brief says so and never describes what the video shows. A shared YouTube video is read from its transcript: the brief says so, and quotes a speaker only briefly and by name.
- **No tech in it.** When the post or talk shows no tool, product or technique worth a shelf row, set its `rd: "dropped"`, `rd_reason: "no tech in it"`, and the run note says so; never invent a subject.
- **The tech already on the shelf.** If the post's `subject` already has a shelf row, update that row (a new dated history line, the building-block fields) and write a brief only if it has none; never a second row for the same tool.
- **Public-repo rule.** agent-library is public. Every public field (brief, shelf row) is built from the tech's own sources and the post's public text. The steer shapes what the review looks at and answers, but its wording, and why Charles wants the tech, never appear: the brief states the use it was judged for in plain, neutral words (a kind of work, parts by map id), never quotes or closely paraphrases the steer, and never says a use came from him. `stack_parts` and `could_unlock` name parts by map id only: no client, job, person or investing names. Before commit, check that no public field contains the steer's wording.
- **Filing order.** (1) `lab/briefs/<tech>.md`, front matter `mode: unattended`, `draft: false`; (2) the shelf row, `draft: false`, `inferred` listing every guessed field, history line `- YYYY-MM-DD · <Verdict> · Discovery, unattended (<brief>)`; (3) read both back; (4) the field note; (5) last, the post's `rd: "filed"` and `rd_brief` (read it back). An item that has a brief but still reads `waiting` is finished: set the post's `rd` and `rd_brief`, never redo it.
- **Unreadable or thin sources** (no maker page, only a caption and a sales pitch, every fetch a wall): bump the post's `attempts` (the Post Reader is done with the post by then, so the count is the first look's); after the third, `rd: "failed"` with `failure_reason` in plain words. Never guess a brief.
- **Then the report.** The night run follows a filed first look with an R&D Report in `skills/tech-review` Unattended mode, so no row sits at "No report yet".
- **No card, no email** to Charles. The night's run note carries the one line.

STANDING RULES
Pick one lane and name what you ruled out. Money always stops. Do not stack assumptions: verify the bottom one first. Push back when I am wrong. Skills fire only when I name them, or when the night run starts unattended mode.

THE SPEED RUN
Judge every tool against the requirements of the speed run it serves (`lab/speed-run.md`), and say which steps of that speed run it would serve. A tool that serves no listed speed run today is a Shelf with a "maybe, when…" naming the block or piece it waits for, never a Never.

CHECK IN
Check in per Progress tracking (with-you mode only).

## Progress tracking
Follows `references/thread-checkin.md` (naming convention and when to check in).
- kind: tech-discovery
- build: the use it could serve + the tech + "discovery", e.g. "Pascal Editor discovery" (thread_key "tech-discovery:<tech slug>")
- Opens when: the first turn, once the tech is named (with-you mode; unattended mode opens no card)
- Checks in: end of every turn
- Closes when: the Discovery Brief is filed (labelled Inferred where I have not confirmed it, never held for my approval) (`close_thread`, closed_how "Discovery Brief filed"). The card never waits on Charles (TH-715).

## Examples

### Example 1: a discovery that ends at Shelf, test run next

"Tech discovery: https://github.com/pascalorg/editor" → read the shelf, briefs, stack briefing and speed-run brief (nothing on Pascal) → ground facts (free, open source, runs in a browser) → two closed questions → place it (arch-renders steps 2–3, plans to model; beside `cbrain-ui-app`) → what else does this job (2D-to-3D route already handed to Total Harness) → what others are building with it → requirements check (graphics quality: path exists, not proven) → Tech Scout seat → Shelf, trigger "test run" → brief. Filed at once: `lab/briefs/pascal-editor.md` and `lab/shelf/pascal-editor.md` with `brief: pascal-editor`. A later "Tech review: Pascal Editor" picks up the brief from the shelf row.

### Example 2: a discovery that ends at Never

"Tech discovery: <tool>" → a desktop-only app for another operating system with no API, connector, command line or web version, so Claude has no route to drive it at all → Never, "<tool> opens an API, a connector or a web version". A screen-only web app is not a Never: Claude can drive it in Chrome on his PC, so it is a Shelf whose when is a test run through Claude in Chrome. The row's `reusable_idea` keeps the pipeline worth copying.

### Example 3: a discovery that ends at Shelf, "maybe, when…"

A tool that does what a part already does: not Never. Shelf, "maybe, when <the part it duplicates> stops doing the job, or <a second piece> arrives that only this tool can feed".

## Pitfalls

- **Client material in this public repo** (Pascal Editor review, 2026-10-11). Briefs are public. Never put a client building's details in one.
- **A steer is private.** Paraphrase it in a with-you brief; never quote it. An unattended brief follows it as direction but never quotes or closely paraphrases it, and never says why he wants the tech. (Steers on shared posts live only in the private yt-relay and world-graph repos.)

## Changelog

- **0.10.2** (2026-12-26): a GitHub repo Charles shares from his phone is a shared post too; it is read from its README and releases and its code is never run. BB-2026-12-22-share-anything (CB-998).
- **0.10.1** (2026-12-22): reads the lab shelf by name and opens only the matching rows, not all of them. Stack assessment, Charles's yes 2026-12-22 (CB-998).
- **0.10.0** (2026-12-08) — With-you mode files the brief when it is done, never held for Charles's approval: a use-case answer he has not given is labelled Inferred, the brief is filed `draft: false`, and the card closes on filing, so a lab review never waits on him on the Next steps list (What, brief marks, Filing, Progress tracking, Example 1; `references/thread-checkin.md` 0.6.0). Charles, 2026-12-08: "Remove finished games from the list. That should be standard. That is not what that list is for. Lab reviews should also not be on that list." Decision TH-715. Applied as his stated words; no seat.

- **0.9.0** (2026-12-08) — Unattended mode also runs on a YouTube video Charles shared (yt-relay `queue/`, read from its transcript, steer from its `guidance`), and drops an item with no tech in it (`rd_reason: "no tech in it"`) instead of guessing one. A filed first look is followed by an R&D Report (`skills/tech-review` 0.7.0 Unattended mode). Charles, 2026-12-08 voice call: "I want everything I sent in from X.com or YouTube or Instagram to go through a review" (decision TH-692). Applied as his stated words; no seat.

- **0.8.0** (2026-12-02) — Unattended mode: Charles's steer on a shared post now directs the review like a chat prompt (what to look at, which question to answer, which use to judge for); before, it only decided whether the post got a review. Lab limits still win over a steer (no hands-on test, money stops, no card or email). Public-repo rule kept: the brief follows the steer but never quotes it, closely paraphrases it or says why he wants the tech. Pitfall reworded to match. Now in line with the email watcher, whose steer is a prompt to its later pass. Charles, 2026-12-02: "I want the nightly run to look at my text as a prompt, like direction, as if it was a chat prompt" (decision TH-645). Applied as his stated correction; no seat.
- **0.7.1** (2026-11-30) — New or unproven is said once: a tech's age, star count or lack of testing is one fact in "What we checked", never repeated as a caveat in other sections and never by itself a reason for Never or a weaker verdict; a specific risk that follows from it is still said once under "Risks and cover". Both modes. Charles, 2026-11-30: "it doesn't need to kind of go on and on and on about it" (decision CB-869). Applied as his stated correction; no seat.
- **0.7.0** (2026-11-30) — Unattended mode also runs on a Stack Advisor nomination (yt-relay `nominations/`, taken by the night run's First look only when no post waits, `skills/night-run` 0.11.0 step 6d): read from its `pre_read` and the maker's pages, filed the same as a post (`rd: "filed"`, `rd_brief`). The Advisor never writes shelf rows; this skill stays the only writer. Build 95 (BB-2026-11-29-advisor-combinations; CB-842, CB-843; Expert Desk report CB-845).
- **0.6.1** (2026-11-30) — Unattended mode: no helper tool → the brief's front matter gets `scout: pending`, and the next night with a helper seats Tech Scout on it first and clears the mark (`skills/night-run` 0.10.1 step 6d). Night seat after Build 94, report CB-855.
- **0.6.0** (2026-11-30) — Unattended mode (started by the night run's First look step: no questions, Claude's use-case answers marked Inferred, a helper returns the brief and row as text, the night session seats Tech Scout and files; reading capped at the saved article then at most 12 `fetch_content` pages, built-in search only where the probe found it; public-repo rule; filing order with the post's `rd: "filed"` last; three thin tries then `failed`). Two lenses: the stack briefing is read at the start and step 3 places the tech against the parts that run today by id. New brief section "What others are building with it" and one field note per discovery on `expert-bench`. Tech Scout judges each discovery for `could_unlock`. Verdicts follow the 2026-11-29 rule in `lab/README.md`: "nothing needs it", "duplicates what we have" and price are no longer Never facts. The R&D inbox card is gone (the Post Reader no longer opens it). Decisions CB-842 and CB-843; Expert Desk report CB-845. Build 94 (BB-2026-11-29-first-look-runs-itself).
- **0.5.0** (2026-11-19) — Briefs are no longer published as claude.ai pages: the chat shows the brief as a file, and the filed copy in `lab/briefs/` is the record (the R&D tab already reads it there); `brief_url` is left empty. Charles, 2026-11-19 (coolLabs discovery chat): "I don't think I need these published. I don't think I use that." Applied as his stated correction; no seat.
- **0.4.0** (2026-11-13) — The brief's "Test run, if we do one" adds one line naming the run place the test would use, from tech-review step 4's list (chat workspace, lab-run, or the PC only with a folder already connected), so the later Tech Review starts from a place Claude can already run. No seat. Build 84 (BB-2026-11-12-funnel-rd-paths).
- **0.3.0** (2026-10-29) — R&D inbox: at the start, also list yt-relay `posts/*.json` with `rd: "waiting"` (shared X and Instagram posts with an R&D steer, saved by the Post Reader). `Tech discovery: inbox` lists them and starts on the one Charles picks; a matching link uses its post too. Filing marks the post `filed` (or `dropped`) and closes the inbox card when it empties. New pitfall: a steer is private. Per BB-2026-10-28-social-post-share (Build 60).
- **0.2.1** (2026-10-23) — The Check in step becomes the Progress tracking section (build naming per thread-checkin 0.3.1; no project_label; no 5 am sweep); one-line pointer in the lab rules. Per BB-2026-10-21-next-steps-panel.
- **0.2.0** (2026-10-21) — Build 44 (BB-2026-10-20-next-steps-dev-tab): new Check in step — every turn, Project State `checkin` per `references/thread-checkin.md` (kind `tech-discovery`); `close_thread` when the Discovery Brief is filed. Feeds the Next steps list on cbrain's Dev tab. New `requires` entry.
- **0.1.0** (2026-10-14) — New skill (Charles, R&D lab). Discovery split out of tech-review: ground facts, use case Q&A, place it, what else does this job, requirements check, Shelf or Never. Output is a Discovery Brief filed in `lab/briefs/`, in the old tech card format plus a "Test run, if we do one" section. Tech Review is now the test run only.
