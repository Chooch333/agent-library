---
title: "Outside Analyzer - Gemini"
type: rd-report
reviewed: 2026-12-03
test_date: 2026-12-03
test_completed: 2026-12-03
status: complete
tools: [gemini-upload-hydrogen, gemini-upload-neon, gemini-upload-auto, gemini-import-code, gemini-pasted-link, gemini-carbon, gemini-api]
report_url: https://claude.ai/artifact/M6vNMeGLEkoHVv1T2yG92b
clips:
  - env: File upload, Deeper analysis
    anchor: upload-neon
    file: ""
  - env: File upload, Everyday help
    anchor: upload-hydrogen
    file: ""
  - env: File upload, Auto
    anchor: upload-auto
    file: ""
  - env: Import code from GitHub
    anchor: import-code
    file: ""
  - env: Pasted GitHub link
    anchor: pasted-link
    file: ""
  - env: Code & complex work
    anchor: carbon
    file: ""
  - env: Gemini API
    anchor: api
    file: ""
image: ""
clips_home: "No clips: each output is text, kept in the Duet project's private files, lab/outside-analyzer-gemini"
draft: false
---
# Outside Analyzer

## Gemini web app (Pro plan) · driven by Claude in Chrome

**Test problem:** Study whether Claude can hand Gemini a job on its own, get a usable answer back, and how reliably, so a second, non-Claude model can check Claude's work.

**Test date:** 2026-12-03

**Test completion date:** 2026-12-03

**Rev history:**

0.  **2026-12-03** First draft: 9 runs, 5 experts seated
1.  **2026-12-03** Your correction: the PC must be on, you needn't be at it
2.  **2026-12-03** Know-it-all reviewer tested; who weighs it; weekly spot check; final review; filed

**Report status:** Complete

Evidence key: Tested (we ran it and measured it), Published (from Google's own help pages), Assumed (our judgment, not yet checked).

## 01 Tech description

**Gemini** is Google's AI chat app at gemini.google.com, used here on Charles's own Google account, which shows the Pro plan (Tested). It offers four models: **Auto**, **Everyday help** (4 Hydrogen), **Deeper analysis** (4 Neon), and **Code & complex work** (4 Carbon), which needs a \$99.99/month upgrade (Tested). There was no Discovery Brief; this review did the ground facts itself.

### How it runs

- **Where:** Chrome on Charles's PC, with the Claude in Chrome extension connected. Today's runs used the one connected browser (Windows, the device id the browser rules list as "Unknown" PC) (Tested).
- **How Claude controls it:** by driving the page: new chat, attach a file, pick a model, type, send, read the answer back as text. No API or connector (Tested).
- **Subscription cost:** nothing beyond his existing plan (Tested).
- **Cost to run:** \$0 a run. It draws on his Gemini plan's usage and Claude's, neither of which shows a number (Assumed).
- **Needs:** the PC on and awake, Chrome open, the extension connected and Google signed in. Charles doesn't need to be at it. Gemini reviews stay free, chosen on 2026-11-25 over about \$6–7 a month for an always-on route, as corrected by Charles on 2026-12-03 (Decision record).
- **Ways to give Gemini the material:** pasting a GitHub link is not read (Published); **Import code** links a repo (5,000 files / 100 MB, one repo a chat, no sync) (Published) but showed Gemini only the file names (Tested); **file upload** works (Tested).

## 02 Findings

Claude can run Gemini on its own: every browser step worked on every run, with no help. The weak point is Gemini. Of 9 sends today, 3 came back with a usable answer. Deeper analysis answered once in 6 tries, failed even a one-word "reply OK" check, and refused the know-it-all prompt, while Everyday help answered both times, in about **40 seconds**. With the know-it-all prompt, all 22 of its lines held up against the file, and each came with a reason, a point worth keeping and a point that was clutter. The route adopted is **file upload, a named model, a ping first, retries in a new chat, and a checked answer**, weighed by the scoring-and-testing expert and run as a weekly spot check, written into the existing "ask another model" steps rather than a new workflow.

100%

browser steps done unaided, every run (Tested)

3 of 9

real job sends that came back with an answer (Tested)

≈ 40 s

Everyday help's answer time; Deeper analysis took about 2 min when it worked (Tested)

### Inputs the workflow must supply

- One self-contained file of raw records, with no notes of Claude's in it. Notes steered Gemini's verdicts in an earlier run (Tested).
- Only public or Charles's own material, never client work.
- A saved prompt with a version number, kept with the job (the grading prompt lives with the grading job).
- The PC on and awake, with Chrome open, connected and signed in to Google.

### The agreed way to work with Gemini (after the experts)

1.  **Ping first:** a one-line "reply OK" on the job's first model, then the other: Everyday help first for grading (Deeper analysis refused the grading prompt). If both fail, stop: "no answer", and the job is never sent.
2.  **Send** in a new chat on the model that passed. Never Auto: it refused the job and doesn't say which model answered. Wait up to 6 minutes.
3.  **Retry by kind:** a refusal means switch models; an error or a hang means ping again, then a new chat. At most 3 sends, about 15 minutes.
4.  **His clicks are not failures:** a sign-in, phone code or "are you human" check gets one line to Charles and a wait. It never uses up a try. With nobody there, it ends the run as "no answer".
5.  **Check before use:** a saved script confirms every cited record, every quote word for word, and one line per expert per entry. Failing lines become "unchecked". If over a quarter fail, the answer is unusable.
6.  **No answer** is one line in the chat that asked, recorded as "not graded", never as a zero. No card.
7.  **Receipt:** one Project State note per run: models tried, times, errors, file and prompt version, lines kept and flagged.
8.  **Labelled** "Gemini's view", Inferred, never filed unchecked.

### Added on your call (rev 2)

- **Gemini plays a know-it-all senior reviewer:** it explains in detail why the expert is wrong and it is right, and also says what the expert got right. Every criticism quotes the evidence; each line names a point to keep and a point that was clutter.
- **Who weighs it:** the scoring-and-testing expert decides each of Gemini's lines, knowing it leans toward "the expert was wrong"; the oversight expert checks scoring-and-testing's own answers. Every overrule is logged with Gemini's line quoted and a one-sentence reason, for your spot checks.
- **Two measures:** did the expert find something the others missed; did it avoid clutter.
- **Weekly spot check:** one or two answers per expert seated that week, on Saturday evening before the Sunday fold, so upheld misses and clutter become notes the fold folds into the expert briefs.

## 03 Experiment parameters

One job was sent to Gemini again and again, each time in a new chat, changing only the route in and the model, to measure whether Claude can drive it unaided, how often it answers, how fast, and whether its answer holds up.

**Test input:** `packet-raw.md`, 45 KB: 8 Expert Desk reports and the 15 later records about them, copied word for word from Project State, with no notes added.

**The test:** Give each expert in each report one verdict (caught, missed, overruled, held, no signal) judged only against the later records, citing the record and quoting the expert. The prompt is saved as `prompt.txt`.

**Capabilities tested:** Reading a pasted GitHub link; Import code from GitHub; file upload; picking each free model; a new chat each try; reading the answer back; Claude's own check of every citation.

**Not tested:** Code & complex work (paid upgrade; money stops). The Gemini API (paid, and the decision chose free). A run with nobody at the PC: allowed, not yet tried. Whether Gemini's verdicts are right, beyond their citations: that needs the grading metric, which waits.

**Output:** Gemini's answer as text, one line per expert per entry, read back from the page.

**Machines:** Charles's PC, Chrome with the Claude extension 1.0.109, Windows. Claude in a cloud chat (Tested).

**What we measured:**

- **Unaided:** whether each browser step worked without help.
- **Answer rate:** answered, refused, errored or hung, per send.
- **Time:** send to finished answer.
- **Grounding:** a script checked every cited record against the entry and every quote against the file.

**Side checks:** A control prompt with no file ("reply with the single word OK") on Deeper analysis and Everyday help, to tell a down model from a bad file (Tested).

**Saved test files:** In this Duet project's private files, folder `lab/outside-analyzer-gemini` (not in the public repo): `packet-raw.md`, `prompt.txt`, `run2-neon.txt`, `run-h1.txt`, `prompt-v2.txt`, `run-h2-persona.txt`, `working-doc.md`. The Gemini chats stay in Charles's Gemini history.

## 04 Results by test environment

### File upload · Deeper analysis

4 Neon · 6 sends + 2 pings · **Verdict: Adopt now**

**Output:** Answer (19:23): 22 lines. Every cited record real and in the right entry; every quote word for word.

- **Answer rate:** 1 of 6 (Tested)
- **Time:** ≈ 2 min when it worked; one error after ≈ 4 min
- **Cost:** \$0
- **Quality:** Cleanest answer of the day. After 19:43 it failed even the one-word control, so the fault was the model, not the file. Cause unknown: an outage or a usage cap we can't see (Assumed).
- **Verdict note:** First choice for other jobs, behind a ping; second choice for grading, since it refused the know-it-all prompt (20:01).

### File upload · Everyday help

4 Hydrogen · 2 sends + 1 control · **Verdict: Adopt now**

**Output:** Answer (19:46): 22 lines; 20 of 22 quotes word for word. Know-it-all answer (20:02): 22 lines, every record and every quote checked, with a reason, a keep and a clutter point on each.

- **Answer rate:** 2 of 2 (Tested)
- **Time:** ≈ 40 s
- **Cost:** \$0
- **Quality:** Fast. The know-it-all prompt tightened it: no loose quotes. It leans hard toward "overruled" (16 of 22 lines), several only because you chose differently, which is why scoring-and-testing weighs it (Tested).
- **Verdict note:** First choice for grading Expert Desk work.

### File upload · Auto

1 send · **Verdict: Shelf**

**Output:** Refused: "I'm having a hard time fulfilling your request."

- **Answer rate:** 0 of 1 (Tested)
- **Verdict note:** It doesn't say which model answered, so a result can't be traced. Come back when Auto names its model.

### Import code from GitHub

already "Connected to GitHub as Chooch333" · **Verdict: Shelf**

**Output:** Gemini saw the repo's file names only, not what's in them.

- **Result:** Names only, on Deeper analysis and Auto (Tested). Matches a public Google forum report from August 2026 with no fix (Published).
- **Verdict note:** Come back when Google's fix ships. Even then it's a second GitHub door, against the one-door decision for every AI, so services would rather it be disconnected.

### Pasted GitHub link

link typed in the prompt · **Verdict: Never**

**Output:** Generic error, then a hang on retry.

- **Result:** Google's help says pasted GitHub links are not read (Published). It failed here too (Tested).
- **Verdict note:** The fact that would have to change: Gemini reading a pasted link.

### Code & complex work

4 Carbon · not run · **Verdict: Shelf**

**Output:** Not run: needs the \$99.99/month upgrade.

- **Verdict note:** Come back on your yes to the price and a job the free models can't do. Nothing today needed it.

### Gemini API

paid, headless · not run · **Verdict: Shelf**

**Output:** Not run: paid, and the 2026-11-25 decision chose free.

- **Verdict note:** Come back, with its monthly cost, only if another step must rely on Gemini or it has to run with you away from the PC. It would run as a GitHub Action, which has reached Google AI before; the chat workspace can't.

| Run (all new chats) | Model           | Result                                         | Time                 |
|---------------------|-----------------|------------------------------------------------|----------------------|
| R1 ≈ 19:20          | Auto            | Refused                                        | ≈ 1 min              |
| R2 ≈ 19:23          | Deeper analysis | Answer, all citations clean                    | ≈ 2 min              |
| R3 ≈ 19:30          | Deeper analysis | Error; retry in same chat: nothing             | ≈ 4 min, then 3+ min |
| R4 19:43            | Deeper analysis | "Something went wrong"                         | 3 s                  |
| R5 19:44            | Deeper analysis | Error                                          | ≈ 20 s               |
| C1 19:45            | Deeper analysis | Control "reply OK": error                      | —                    |
| C2 19:45            | Everyday help   | Control: "OK"                                  | 3 s                  |
| R6 19:46            | Everyday help   | Answer, 2 loose quotes                         | ≈ 40 s               |
| R7 20:01            | Deeper analysis | Ping "OK", then refused the know-it-all prompt | ≈ 1 min              |
| R8 20:02            | Everyday help   | Know-it-all answer, all 22 lines checked       | under 1 min          |

## 05 Use cases

- **Now:** a second, non-Claude read on Claude's own work, starting with grading Expert Desk reports against later evidence, and any time you ask for Gemini's view.
- **Later:** a step other work relies on, or runs with your PC off. Both need the paid API on a GitHub Action, and reopen the keep-free decision.
- **Cannot:** read your repos directly (link and Import code both fail); run with your PC off or asleep.

## 06 Requirements check (your workflow terms)

No listed speed run uses this, so it's checked against the four things you said yes to on today's call.

| Your term                       | Answer                                                                                                                                                                                                                                                                                    |
|---------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| A Total Harness workflow        | Yes, but the room says **not a new one**: the steps go into the existing "ask another model" file, whose own rule says its first real run rewrites it. Today was that run.                                                                                                                |
| Nothing depends on it yet       | Yes. A no-answer is "not graded", never a zero, so a Gemini outage can't read as the experts' misses.                                                                                                                                                                                     |
| Automatic retries in a new chat | Yes, with a ping first, a model switch on refusal, and a cap of 3 sends (Tested).                                                                                                                                                                                                         |
| Clear "no answer" result        | Yes: one line naming the tries, plus a receipt.                                                                                                                                                                                                                                           |
| You trigger it, PC on           | PC on: yes, you corrected the record today; you needn't be at it. A sign-in or "are you human" check waits for you, and with nobody there ends the run as "no answer". Who starts it: you chose weekly, a spot check before the Sunday fold. No schedule is set; that waits for your yes. |

## 07 Risks and cover

- **Well-cited wrong verdicts** (ai-system-design, blocks): a citation check proves Gemini read the file, not that it judged right. Cover: Gemini must also quote the evidence words that earn each verdict, the script checks those too, and a second quick run can be required so only lines both agree on count.
- **Gemini goes quiet unseen** (oversight, blocks): without receipts, today's 1-in-5 for Deeper analysis dies with the chat. Cover: a receipt every run.
- **Your clicks read as Gemini failing** (lanes, blocks): with you away, a sign-in check could burn all 3 tries and return a false no-answer. Cover: those stops wait for you and never count.
- **A hidden usage cap** (c-stack): Deeper analysis failed a bare one-word prompt. Cover: the ping, so retries don't spend the job.
- **A second GitHub door** (services): Import code left Google connected to your GitHub, which the stack map doesn't show.
- **Public repo:** only public or your own material goes to Gemini under anything filed in agent-library.

## 08 If adopted

- **Filed 2026-12-03, at your word:** "ask another model" 0.2.0 with the steps, the prompt, who weighs it and the weekly spot check; browser use 0.3.1 with the nobody-at-the-PC rule; this report and a shelf row per route in the lab; your decisions in Project State.
- **Still yours:** a weekly schedule, if you want one; disconnecting Gemini's Import code link on your GitHub.
- **Dollars:** \$0.
- **Your time:** leave the PC on with Chrome open; answer the which-browser question when more than one is connected; clear any sign-in when asked.
- **Proof of done:** one real run through the new steps that leaves a receipt and a checked answer.

**My own view, apart from the experts:** the know-it-all prompt works better than the plain one: tighter quotes and more useful detail. Its lean toward "the expert was wrong" is real, so the weighing step matters more than the prompt.

## 09 Sources

- No Discovery Brief exists for Gemini.
- Google Gemini Help, uploading and importing code (support.google.com/gemini/answer/16176929).
- Google Gemini community forum report on Import code reading names only (August 2026).
- Decision records: Gemini and ChatGPT reviews stay free, in your Chrome while your PC is on (2026-11-25, corrected 2026-12-03); browser use standardized (2026-11-24); the three-site browser check (2026-11-25); one GitHub setup for every AI.
- agent-library: `references/ask-another-model.md` 0.1.0, `references/browser-use.md` 0.3.0, `skills/tech-review` 0.6.1.
- Expert Desk seats, 2026-12-03, mode B: c-stack, oversight, lanes; round two services and ai-system-design. Final review of the filed steps: lanes, oversight, ai-system-design.
- Today's Gemini chats in your history, titled Expert Verdict Analysis, Request Refusal Notice, Expert Verdict Evaluation, Analysis Error Encountered, System Error Check, System Check, Expert Verdict Review.
