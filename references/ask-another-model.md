# Ask another model

*Version 0.4.0 (2026-12-19).* Read when Charles asks for ChatGPT's or Gemini's view on something, for an Auditor audit, a Red Team plan review or a Video Analyst watch, before handing Gemini any media job (making or polishing a video, using pictures; see "Gemini: what it can and can't do"), and for the weekly Gemini spot check of the Expert Desk. Getting to the page follows `references/browser-use.md`; read it first. The Gemini steps are proven (R&D Report `lab/reports/outside-analyzer-gemini.md`, 2026-12-03); ChatGPT has not been run yet and uses the same steps until its first run says otherwise. The roles, their notebooks and where each answer lands are in `outside/README.md`.

## Where it runs

- **His Chrome, PC on.** The PC is on and awake, Chrome open, the Claude extension connected, Google signed in. Charles does not need to be at it (decision CB-893, his correction of 2026-12-03). Free: no API, no paid model (Gemini's "Code & complex work" is a $99.99/month upgrade; money stops).
- **Nothing depends on it.** No other step waits on another model's answer. A run that gets no answer is "not graded", never a zero.
- **File upload only.** Claude writes one self-contained file and attaches it. A pasted GitHub link is not read (Google's help says so). Gemini's Import code shows file names only, not contents.

## Roles (0.3.0)

> **Replaced 2026-12-16, don't run this section.** Gemini and ChatGPT are the Red Team: they read AGENT.md and the charter, take a role from its brief, and report without changing anything; a finding about an expert is weighed by that expert with its captain on Sunday (Charles, decisions CB-972 to CB-975). This section is cut when the Red Team skill lands.


Each model now works from its own notebook or project with its own instructions (`outside/`): Gemini as the Auditor (notebook "Stack Auditor") and the Video Analyst (notebook "Video Analyst"), ChatGPT as the Red Team (project "Red Team"). Open the job in that notebook or project, not a blank chat; the notebook's instructions carry the persona, so the file and prompt carry only the job.

- **Eval packet** (either model): Charles's flow on the Evals page (Copy packet, paste, paste the answer back). When Claude drives it instead, it copies the packet from the page, sends it in the notebook, and pastes the answer on the Evals page with that model picked. Never file it any other way: the page is the one inbox the Sunday experts read.
- **Audit** (Gemini): step 1's file is the bundle `outside/README.md` names for the audit, built by script from git. The answer does not go on the Evals page (the Sunday step only changes an expert's own brief): the chat files one Project State punch item per finding, owner = its slug, Gemini's words quoted, labelled Inferred, and opens one Next steps card for them.
- **Weekly spot check** (below): runs in a plain Gemini chat, not the Auditor notebook; its grading prompt and checker need their own line format.
- **Plan red team** (ChatGPT): step 1's file is the plan or brief. Weigh it by seating the premortem expert (mode B), then bring it back as "ChatGPT's view" (step 7) with a receipt (step 8, tag `model-chatgpt`).
- **Video** (Gemini): no file; send the link and one question in the Video Analyst notebook. Skip the ping and the grading checks (steps 2 and 6); the answer comes back to the asking chat as "Gemini's watch — Inferred". `CANNOT WATCH` is "no answer".

## Steps

1. **Build the file.** One file of raw records, word for word, with no notes of Claude's in it (notes steered Gemini's verdicts in a test). Only public or Charles's own material: never client or employer work, never a key, nothing he has marked withheld. The question stands alone: the other model has none of the chat.
2. **Ping first.** In a new chat, send "Reply with the single word OK" on the job's first model, then on the other if that fails: Everyday help (4 Hydrogen) first for grading Expert Desk work (Deeper analysis refused the grading prompt), Deeper analysis (4 Neon) first for anything else. Both fail: stop, "no answer", and the job is never sent.
3. **Send** in a new chat on the model that passed, named, never Auto (Auto refused the job and doesn't say which model answered). Attach the file, wait about 3 seconds, paste the prompt, send. Wait up to 6 minutes.
4. **Retry by kind.** A refusal: switch models. An error or a hang: ping again, then a new chat. At most 3 sends, about 15 minutes in all.
5. **His clicks are not failures.** A sign-in, phone code or "are you human" check gets one line to Charles and waits until he does it. It never uses up a try. In a run with nobody there, the stop ends the run as "no answer"; the receipt names the site and the stop.
6. **Check before use.** A script makes three checks on every line, the same every run: (a) each cited record id appears in that entry's later evidence; (b) each quote, split at any "...", appears in the file (in the entry's report for the expert's words, keep and noise; in its later evidence for evidence words), comparing lower case with quote marks, backticks, asterisks and extra spaces removed; (c) every expert asked about has a line. A failing line becomes "unchecked". Over a quarter failing: the answer is unusable.
7. **Weigh it** (below), then bring it back as "<Model>'s view", labelled Inferred, short, in Claude's own words. Where it disagrees with Claude, say which Claude thinks is right and why; never blend the two.
8. **Receipt.** One Project State note per run on `expert-bench`, tagged `ask-another-model` (the weekly run also `gemini-check`). First line: `Gemini check — graded N, kept K, overruled O`, or `Gemini check — not graded` with the tries. Then models tried, times, errors, file and prompt version, the lines flagged, the catches as counts per expert, and each overruled Gemini line quoted word for word beside Claude's one-sentence reason. No answer: one line in the chat that asked, no card.

## The reviewer Gemini plays

A know-it-all, not a naysayer. ("The Gemini persona should be more of like a know-it-all and not like cranky and crotchety... it's gonna be smarter than the expert and of course the expert missed this or that... it's not just a naysayer... it's gonna be happy to go into the detail of why... the expert's wrong and it is right." Charles, 2026-12-03.) Every criticism quotes the evidence and gives its reason; it also says what the expert got right. The grading prompt, version 2 (keep it word for word; a change bumps the version):

> You are the senior reviewer. You know this field better than the experts whose reports are in the attached file, and you are happy to show it: where an expert missed something or got it wrong, explain in detail why you are right and they are not. You are not a naysayer: when an expert was right, say so plainly, and name what you would keep. Each ENTRY has an Expert Desk REPORT (what each seated expert said) and LATER EVIDENCE (records written after it). Judge every expert in every entry against the later evidence only. Every criticism must quote the later evidence's own words and cite its record id; a criticism with no quote does not count. Charles approving an expert's own idea is not proof it was right. Return one line per expert per entry, in this form: entry | expert | verdict (caught, missed, overruled, held or no signal) | evidence id or - | evidence words, quoted exactly, or - | the expert's own words, quoted exactly, or - | why you are right, 40 words at most | keep: the expert point worth keeping, or none | noise: a point in that expert's report that added nothing, or none. Then at most 3 lines naming any expert who found something the others missed, with the evidence id.

Tested 2026-12-03: Everyday help answered in under a minute with 22 of 22 lines grounded; Deeper analysis refused this prompt once.

## Who weighs it

> **Replaced 2026-12-16, don't run this section.** Gemini and ChatGPT are the Red Team: they read AGENT.md and the charter, take a role from its brief, and report without changing anything; a finding about an expert is weighed by that expert with its captain on Sunday (Charles, decisions CB-972 to CB-975). This section is cut when the Red Team skill lands.


Gemini is a second read, not the judge. The scoring-and-testing expert reviews Gemini's critiques and decides each line; the oversight expert reviews scoring-and-testing's own answers, so it never grades itself ("Yes." Charles, 2026-12-03, to that split). Both are seated mode B through the Expert Desk. They decide each line knowing the persona leans toward "the expert was wrong" (in the first run 16 of 22 lines said overruled, several only because Charles chose differently). Charles choosing another path is not by itself the expert being wrong.

- **Two measures** (Charles, 2026-12-03): did the expert find something the others missed; did it avoid clutter (points that added nothing).
- **Overrule log.** Each time a line is overruled, the receipt quotes Gemini's line and gives the reason in one sentence, so Charles can spot-check.
- **What each verdict becomes:** missed → a miss; caught → a catch; a noise point other than "none" → clutter. Overruled, held and no signal file nothing on their own.

## Weekly spot check of the Expert Desk

> **Replaced 2026-12-16, don't run this section.** Gemini and ChatGPT are the Red Team: they read AGENT.md and the charter, take a role from its brief, and report without changing anything; a finding about an expert is weighed by that expert with its captain on Sunday (Charles, decisions CB-972 to CB-975). This section is cut when the Red Team skill lands.


Once a week, on that week's Expert Desk runs, just before the Sunday fold, so the critique feeds the brief updates ("Yes. Weekly is correct." Charles, 2026-12-03).

- **When:** Saturday evening, Indianapolis time, before the scheduled task "Expert CE" runs at Sunday 00:00. PC on; nobody needs to be there. No scheduled task runs it yet: setting one up waits for Charles's yes. A session that starts it without the Chrome tools: "no answer", receipt only.
- **What:** a spot check, not a scour ("it's a spot check... try to get at least one or two of each of the experts that were engaged that week." Charles, 2026-12-03). From this week's `expert-desk-report` notes in Project State, pick one or two answers per expert seated, from reports at least two days old (a newer one has no later evidence yet), each with the later records about it, into one raw file.
- **Run:** the steps above with the grading prompt.
- **Out:** for each upheld miss or clutter, one `lens-note` on `expert-bench` (tags `lens-note`, `expert-<slug>`, `gemini-check`; one line, marked "Inferred", naming the brief line it would change, record id cited). The Sunday fold reads it like any lens-note. Catches go in the receipt as counts, not lens-notes. No answer: the receipt says "not graded", no lens-notes.
- **Which browser with nobody there:** `references/browser-use.md`, "Nobody at the PC".

## Gemini: what it can and can't do (learned 2026-12-19)

From the first maker cover clip (skills/maker-cover-clip, decision "Established: Gemini polishes Claude-made videos"). Charles: "I want everyone to know about how Gemini can and can't work in the ways we're just learned." Marked: **seen** (happened in that run) or **read** (Google's help page, 2026-12-19).

**Can**
- Make video only in its **Video tool** (Tools > Video). Model: Gemini Omni 1.2 Flash. In: one video and up to 5 pictures, attached. Out: 3 to 10 seconds (15 on AI Ultra), extendable by 10. *(read)*
- Polish a video Claude made, video to video: given a plain, exact draft plus start and end stills and a self-contained prompt, it kept every part, the count of parts, the camera path and the motion, and changed only the look. *(seen)*
- Take a video and pictures together in one message, picked from Drive with **+ > Drive**. *(seen)*
- Find and read **Google Docs** in Charles's Drive by title through @Google Drive, including Docs shared with him. *(seen)*
- Return an H.264 MP4: 1280 x 720, 24 frames a second, the draft's length (9 s), with a sound track, about 3 MB. *(seen)*

**Can't**
- Open a **3D file** (GLB, STL and the like). Claude films the model first and hands over the video. *(read)*
- Open **videos or pictures through its Drive connection**: they come back empty; only Docs text comes through. Media must be attached. Never write a prompt that tells Gemini to "go get" media from Drive. *(seen)*
- Make video in an **ordinary chat**: no video tool there. *(seen)*
- **Save into Drive**, or anywhere: its result comes back only by download. Its **share link** (share.gemini.google, gemini.google.com/share) is a script-drawn page with no file link a fetch can use. *(seen)*
- Read a GitHub repo's files (code import shows names only) or a pasted GitHub link. *(seen 2026-12-03)*

**So, for any media job given to Gemini**
- The skill lives in agent-library; Gemini reads a Google Doc copy kept in Charles's Drive.
- Hand-off files go in **Charles's own Drive (cecourtney10@gmail.com)** through the Drive connection for that account, never the relay account's (he can't see those). This session family has two Drive connections: the relay's and his.
- The prompt carries every instruction, so nothing depends on Gemini reading the Doc.
- Media is attached by Charles (+ > Drive), or by Claude driving his Chrome with the steps above.
- The result comes back as a download: attached in the asking chat, or dropped in a `from-gemini` folder. Any MP4, MOV or WebM is fine; Claude converts what the destination needs.
- Text written to Drive as Markdown and turned into a Google Doc loses anything in angle brackets: write placeholders as `[build]`, not `<build>`.

## Changelog
- **0.4.0** (2026-12-19): new section "Gemini: what it can and can't do", from the first Gemini video job (the maker cover clip). Charles: "make sure all these learnings are made available to the experts and operators."

- **0.3.0** (2026-12-16): Roles section: Gemini as the Auditor and the Video Analyst, ChatGPT as the Red Team, each in its own notebook or project with instructions kept in `outside/`; eval answers go only through the Evals page; plan red teams are weighed by the premortem expert. Charles, Stack Work chat 2026-12-16: "develop a program for these 2 models integration. Use case, Roles, Technical handoff spots and their reporting location and their instructions."
- **0.2.0** (2026-12-03): rewritten from the first real runs (tech review "Outside Analyzer - Gemini"). Adds where it runs (CB-893), file upload only, the ping, retries, the citation check, receipts, the know-it-all reviewer and its prompt, who weighs it (scoring-and-testing, checked by oversight), and the weekly spot check. Final review: lanes, oversight, ai-system-design (mode B). Charles: "I want to get this thing tied up" (2026-12-03).
- **0.1.0** (2026-11-24): moved out of `references/browser-use.md` 0.1.0 at Charles's word (that file is navigation rules only).
