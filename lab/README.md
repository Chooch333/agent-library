# lab/ — the R&D lab's record

Written by `Tech discovery:` chats (`skills/tech-discovery/SKILL.md`, the first look, no test) and `Tech review:` chats (`skills/tech-review/SKILL.md`, the test run). Read by the R&D tab on the Total Harness screen in cbrain-ui. Plain files. Nothing here is a cbrain page, and the Skills screen ignores this folder.

## Files

- `shelf/<tool>.md` — one file per tool. The front matter is the shelf row. The body holds `## Verdict history`, newest line first.
- `briefs/<tech>.md` — one file per discovery: the Discovery Brief. Kept apart from `cards/` so the two show separately. A brief is never edited by a test run.
- `reports/<review>.md` — one file per test run: the R&D Report (older files are tech cards). A review of a suite covers several tools. Replaces the old `cards/` folder; Build 32.1 moves the files and points the R&D tab here.
- `speed-run.md` — the speed-run brief. Read at the start of each review. Not shown on the screen.

## Shelf file fields

| Field | Meaning |
|---|---|
| `tool` | The tool's name. |
| `does` | One line: what it does. |
| `verdict` | `adopt-now`, `shelf` or `never`. |
| `verdict_note` | Short qualifier such as `as a trial`. May be empty. |
| `come_back_when` | The trigger for a shelf or never verdict: one event, or a second piece arriving, or something else changing (e.g. "a newer Three.js ships and a world tool's export plugs into it"). Empty for adopt-now. |
| `blocks` | Total Harness block numbers it touches, such as `[16, 17, 19]`. May be empty. |
| `brief` | File name in `briefs/` without `.md`. May be empty (tools reviewed before 2026-10-14 have none). A test run finds the brief through this field. |
| `report` | File name in `reports/` without `.md`. Empty until the tool has a test run or, since 2026-12-08, the night's unattended review (`skills/tech-review` Unattended mode), which every row gets. (Was `card` before 2026-10-14.) |
| `reviewed` | Date of the latest review, `YYYY-MM-DD`. |
| `draft` | No longer used: a lab row is filed and labelled Inferred, never held for Charles's approval (charter 20). Leave it out or `false`. An unattended row (the night's automatic first look) is `draft: false` with `inferred` filled. |

**Building-block fields** (since 2026-11-29, Build 94; each optional). They let a row be read as a piece that joins with others, not only as a tool for one job.

| Field | Meaning |
|---|---|
| `gives` | Plain nouns it puts out, a short list, e.g. `[circuit board files, parts list]`. |
| `needs_beside` | A short list of what it needs next to it to be useful, e.g. `[a Blender run place]`. |
| `waits_on` | A list of exact names it is waiting for: a shelf file name (`spark`), a stack-briefing part id (`night-builds`), or a plain name for a piece not seen yet. |
| `stack_parts` | A list of the same ids the Stack Advisor's `connects_to` accepts: stack-briefing part ids, harness steps `s01`–`s11`, blocks `b01`–`b21`. Ids only; no client, job, person or investing names. |
| `reusable_idea` | One line: the idea worth keeping from it even if the tool itself is never used. Any row, not only Never. |
| `could_unlock` | One "afterward you could…" line. Written only by a discovery (with Tech Scout's seat) or a later combination, never by a backfill. Empty until one has earned it. |
| `inferred` | A list of the field names Claude filled without Charles, e.g. `[gives, needs_beside, waits_on, stack_parts, reusable_idea]`. Shown on screen as Inferred. |

The shelf row's field list lives only in this file. Skills and experts point here; they never copy it.

## Verdict rule (2026-11-29)

- **Never** is only a hard fact about the tech itself: Claude cannot run it, its licence forbids the use, or it is unsafe. A Never row still names the one fact that would have to change (`come_back_when`).
- **Price is not a Never fact.** It makes a Shelf row whose when is Charles's yes to the figure.
  Its `waits_on` lists the price, written quoted, as `"price: $<n>/month"`. The question reaches Charles once, as one closed choice with the monthly figure, when every other `waits_on` name is met (at once when there are none). The Chief Engineer's Lab shelf report carries it.
- **"Nothing needs it" and "duplicates what we have"** describe today's stack, not the tech. They make a Shelf row with a "maybe, when…".
- **A shortfall a test showed** makes a Shelf row whose when is the maturity it needs.

## History line

`- YYYY-MM-DD · <Verdict> (<note>) · <reason, or "First review (<card>)">`

An unattended first look writes `- YYYY-MM-DD · <Verdict> · Discovery, unattended (<brief>)`. A verdict changed by a re-read under the verdict rule writes `- YYYY-MM-DD · <Verdict> (was <old>) · re-read under the 2026-11-29 Never rule, Inferred`.

Newest on top. A line is never edited or deleted. A change of verdict adds a line such as `Shelf (was Adopt now)`.

## Discovery Brief file (in `briefs/`)

Since 2026-10-14. Front matter: `title`, `type: discovery-brief`, `discovered` (date), `tools` (shelf file names the brief covers), `brief_url` (the published page; left empty since 2026-11-19, when Charles stopped page publishing for briefs), `draft`. Body sections, in order: What it is, Verdict by tool, Where it fits, What we could use it for, What we checked, What else does this job, What others are building with it (since 2026-11-29; "not searched" when no search was available), Requirements check, Risks and cover, If adopted, Test run if we do one, Sources. Evidence marks: Published or Assumed (never Tested); an unattended brief also marks Claude's own use-case answers Inferred. Verdicts are Shelf or Never only. A new shelf row's first history line reads `Discovery (<brief>)`, or `Discovery, unattended (<brief>)` for the night's automatic first look. Unattended briefs carry `mode: unattended` in the front matter. An unattended brief that Tech Scout has not judged yet also carries `scout: pending`, cleared when the next night with a helper tool fills `could_unlock` (`skills/night-run` step 6d).

## R&D Report file (in `reports/`)

Since 2026-10-14 each test run files an R&D Report, not a tech card. Since 2026-12-08 the night run also files one, as `status: draft`, for every row a first look files (Charles: "I want everything I sent in from X.com or YouTube or Instagram to go through a review"; decision TH-692); a with-you review may replace it. Template: `templates/rd-report.html`. First report: `reports/flythrough-renderer-blender.md`.

Front matter: `title`, `type: rd-report`, `brief` (the Discovery Brief's file name, when there is one), `reviewed`, `test_date`, `test_completed`, `status`, `tools` (shelf file names the report covers), `report_url` (the published page), `clips` (one `env` + `file` per test environment, `""` when none), `clips_home`, `draft`. The body follows the section order in the lab rules (`R&D REPORT`). The results table gives the verdict per environment on the review date; the shelf file holds the current one.

Every claim carries one evidence mark: Tested (run hands-on), Published (from the maker's own documentation), Assumed (judgment). Older cards use ✓✓, ✓ and ~ for the same three.
