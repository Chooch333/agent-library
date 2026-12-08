---
name: screen-maker
description: 'Makes or restyles an app screen and looks at it in a real browser before Charles sees it. Use when a message starts "New screen:" or "Restyle:" (any chat, mid-chat included), when a build chat or Ed App chat reaches work on how a screen looks, or when App Build reaches its prototype, look or build step. Reads the app''s PLAN.md first and refuses a screen the plan does not name. Builds a release''s grey-box clickable prototype, brings look and layout suggestions to a talk with Charles, writes the app''s DESIGN.md and tokens, builds the screen computer-size first, renders every state at computer, tablet and phone size, fixes what the screenshots show, seats interface-design once, shows one page of screenshots and turns Charles''s pins into fixes or plan changes. Not for explainer pages or games.'
version: 0.2.0
status: active
triggers: ["New screen: <app> — <screen or ask> (a message that starts with it, any chat, mid-chat included)", "Restyle: <app or screen> (a message that starts with it, any chat, mid-chat included)", "design consultation / create a DESIGN.md / design the design system / design system kickoff / design shotgun / design variants / show me different design directions / give me design options / implement this design / code this design / design to HTML (kept from the three skills this one replaced)", "no phrase: a build chat or an Ed App chat whose work is how a screen looks loads it for that part", "Publish, or a plain yes, said after a Screen Maker kid-facing preview is on screen", "no phrase: loaded by App Build at its prototype, look and build steps"]
dependencies: [expert-desk]
owner: Charles
updated: 2026-12-08
requires: [references/thread-checkin.md]
source: Stack Work chat "Grow experts on the spot", 2026-12-08 (decision EB-672; seats EB-669 ai-system-design, EB-670 product-design; KE-040; EB-657). Merges skills/design-consultation, design-shotgun and design-html (now deprecated); design-reviewer stays the plan review. 0.2.0 fits it to the App Build workflow (decisions EB-680, EB-683, EB-692; seats EB-685 product-design, EB-686 ai-system-design).
wiring:
  runs: with-you
  starts: "\"New screen:\" or \"Restyle:\" at the start of a message, in any chat; loaded by a build chat or an Ed App chat when a screen's look is the work; loaded by App Build at its prototype, look and build steps"
  runs_in: claude-chat
  reads: [the app's repo (PLAN.md first), agent-library experts, project-state, Vercel Toolbar comments, artifact page comments]
  writes: ["the app's repo: DESIGN.md, design tokens, self-hosted fonts, the screen's files (branch, then main)", "the app's repo: a release's grey-box sketch pages (a sketch branch, never merged)", "the app's PLAN.md: a line per pin, patch fixed or plan change", "Vercel preview and production through the push", "an artifact page of screenshots", "replies on Charles's pin threads", "project-state: one lessons note, the Next steps card"]
  stack: []
  origin: yours
  label: Screen Maker
---

# Screen Maker

## What

Turns "New screen: …" or "Restyle: …" into an app screen that has been seen, in a real browser, at every size
and in every state, before Charles looks at it. It gives each app a kit (its `DESIGN.md` and design tokens, in
the app's repo), builds real directions instead of describing them, builds the chosen one, renders it, looks at
the screenshots, fixes what they show and shows one page. It decides and shows: no questions at each phase.
It exists because screens were being built with no skill behind their look ("the Dean in the Ed App is
creating UX for the App, but it is NOT good", Charles, 2026-12-08) and the three design skills it replaces had
lost their eyes on import (none rendered what it made). Since 0.2.0 it is also App Build's screen maker: it
reads the app's plan before anything else, builds a release's whole grey-box prototype so Charles can click
through it, brings its own look and layout suggestions to a talk with him, and builds each planned screen,
because an app is planned and sketched whole before screens are built one by one (EB-680, EB-683).

**Rules (always; these hold on every turn of the work):**
1. **Done means screenshots looked at.** Code alone, a type-check or a green script line is never done. No way
   to render: say so in one plain line ("I couldn't render this screen here, so it isn't finished") and never
   call it done. [CB-142; CB-148; EB-670]
2. **Computer first.** Build and judge the computer layout first (mouse and keyboard), then tablet, then phone.
   [KE-040, Charles 2026-12-08: "Design for PC first"]
3. **Read the app's look before drawing anything.** A new screen joins its family; sibling screens must look
   like one app. The kids-ed family's look is Explore's. [EB-670; EB-668]
4. **Decide and show.** Pick the direction yourself and say why in one line; Charles can switch at any time.
   One question only when no app can be named from the message or the chat. The one exception is App Build's
   look step: there the suggestions go to a talk with him (Look mode). [EB-669 item 4; charter 1, 2, 15; EB-692]
5. **Kid-facing screens wait for Charles's yes before a boy sees them.** Run on its own: a yes per screen.
   Inside App Build: one yes per release, at App Build's ship stop; Screen Maker shows and stops. A sketch never
   reaches a boy. Nothing else waits on him. Never hand him a "what to check" list; he judges by using it.
   [EB-657; EB-672; charter 3; lanes Our way 10; App Build spec, stop 4]
6. **The interface-design expert sees the final screenshots once**, before Show. Sketch mode has no seat:
   App Build's prototype review seats the desk. [EB-669 item 3; EB-672]
7. **The render script is throwaway.** Never commit a browser test, a smoke script or a CI workflow; the
   retired browser gate stays retired. [CB-441]
8. What Charles reads has no ids or codes; name the app and the screen. [charter 16]
9. **The plan comes first.** Every mode starts by reading the app's `PLAN.md` (and `DESIGN.md`). A screen the
   plan doesn't name is refused in one plain line pointing to App Build. The one exception: an app with no
   `PLAN.md` and a narrow `Restyle:` (one existing screen or part, its look only: no new screen, state, flow,
   data or purpose). [EB-680; EB-683; App Build spec, "Screen Maker refuses a screen the plan doesn't name"]

## When

**Fire when:**
- A message starts `New screen:` (a screen that doesn't exist yet) or `Restyle:` (an existing screen, or a
  whole app's look), in any chat, mid-chat included.
- A build chat or an Ed App chat reaches a step whose work is how a screen looks (its layout, type, colour,
  parts, feedback, sizes). It loads this skill for that part; the host chat keeps its own plan, card and
  publish step (How, step 8).
- App Build reaches its prototype step (Sketch mode), its look step (Look mode) or its build step (Build mode,
  one planned screen at a time). App Build keeps its own plan page, card, stops and ship.
- One of the design phrases kept from the replaced skills (`design consultation`, `create a DESIGN.md`,
  `design shotgun`, `design variants`, `implement this design` and the rest in AGENT.md) is said about an
  app screen.
- `Publish`, or a plain yes, said after a Screen Maker kid-facing preview is on screen.

**Do NOT fire when:**
- The page is an explainer (`New explainer:`, explainer-maker) or a game or cabinet (`New game:`, game-maker):
  their kits own their look. The screens around them (Explore's list, the arcade's panels) are this skill's.
- The ask is a judgment of a plan before anything is built (`design review` → design-reviewer), or a judgment
  of a built screen's look with no ask to change it ("is this good?" seats interface-design under AGENT.md's
  experts rule).
- A message starts `Dean:`: that is the Dean, even if later words say "new screen" (AGENT.md, Dean vs the
  kids' workflows).
- A message starts `Build app:`: that is App Build, which loads this skill at its own steps.
- A one-off chat artifact that is not part of an app (a report page, a whiteboard): no repo, no kit.

## How

| Mode | Started by | Steps |
|---|---|---|
| **Screen** | `New screen:`, `Restyle:`, a build chat or Ed App chat | 1 to 10 |
| **Build** | App Build's build step, one screen from its release plan | 1, 2 (read the kit; add a missing part only), 4 to 8; step 3 skipped (the look was settled at App Build's look stop); step 8 stops at the preview; step 10's lines go to App Build's run note |
| **Sketch** | App Build's prototype step | 1, then Sketch mode S1 to S4 |
| **Look** | App Build's look step | 1, then Look mode L1 to L4 |

Charles's comments on anything shown, in any mode, are read and handled under Pins.

Steps run in order in one chat's code workspace. Programs in the workspace stop soon after a reply, so the
dev server, the render and the look happen in the same turn [lanes Our way 17; CB-870].

| Step | Precondition | Action | Evidence | Recovery |
|---|---|---|---|---|
| 1 Read | app named, or plain from the chat | Clone the app's repo in the workspace (`gh repo clone Chooch333/<repo>`; reading only: Custom GitHub `get_file_contents`). **Read `PLAN.md` first**, then `DESIGN.md`. Find the screen's entry in the plan (purpose, states, where it sits, the flows through it, its acceptance check ids); it drives the build: its states are the states list, its flows are the clicks the render walks, and every state an acceptance check names gets rendered. A branch in the code that renders something the entry doesn't list is named in the summary and goes to App Build's change control (Pins, tiers). Then read the token file, global styles and root layout (fonts, colours, shapes), the screen's own code (a restyle) and two sibling screens. With no plan entry (the narrow-restyle exception), list the states from the code: every branch that renders something different (loading, empty, not set up, load error, each step, right, wrong, hint, finish, locked, done). Kids-ed family: Explore's look (`components/Explore.tsx`, `app/globals.css`): Bricolage Grotesque headings, Atkinson Hyperlegible text, white cards, 2px ink border, hard 4px offset shadow, pink #ff4d8d, yellow #ffd23f [EB-670]; the code wins where the two differ. | Plan entry quoted (or "no plan: narrow restyle"); look summary in five lines; states list | Screen not in `PLAN.md`, or no `PLAN.md` and not a narrow restyle: one line, "<screen> isn't in <app>'s plan, so I won't build it on its own. Say `Build app: <app>` and it goes into the plan first.", then stop (Rule 9). Repo won't clone: read with `get_file_contents` and say the build needs the workspace. No app can be named: one question, then stop. |
| 2 Kit | step 1 done | Write or update the app's kit in its repo. **Tokens** are the one source: the app's existing `:root` or Tailwind `@theme` block, else a new `app/tokens.css` imported by the root layout (colour, type scale, spacing scale, borders, radius, shadows, motion timings). **`DESIGN.md`** at the repo root explains them for the next chat: the one thing to remember about the look; type (display, text, numbers) with the font files; colour tokens with hex; spacing; shape; motion; the parts and their states (button, card, input, feedback, progress); sizes, computer first; which screens share the kit; this app's never-list. **Fonts are self-hosted** in the repo (npm `@fontsource/<font>`, or `next/font/local` with the files) so every render shows the real type. Moving existing values into tokens changes nothing visible: render a sibling before and after (step 5) to prove it. Build mode: the kit exists; a part the screen needs that the kit lacks is added to it and noted in `PLAN.md` as a patch. | Kit files in the diff; sibling before/after shots match | A kit change that moves a sibling's look: undo it unless the ask was a `Restyle:` of the whole app. |
| 3 Directions | kit ready; a new screen, or a restyle with a real choice of look | Build two or three directions as real screens with the same data on a scratch page in the branch (Next.js: `app/looks/<screen>/page.tsx`, one variant per `?d=a/b/c`). Inside a family they differ in layout, emphasis and composition, never in the kit; a new app's directions differ in type, colour and layout (two that could swap headlines unnoticed are one direction). Render them at computer size, main state (step 5's script), onto one page. Pick one, with one line on why. | Directions page; the pick and why | Skip when Charles named the look, when the restyle is narrow ("make the hint bigger"), or when `DESIGN.md` says the look was settled at App Build's look stop; say so in a line. |
| 4 Build | pick made | Build the screen on a branch `screen/<screen-slug>` from the kit's tokens only (no one-off colours or sizes): computer layout first, then tablet, then phone, each an intended layout, not the computer one squeezed. Every state from step 1 is designed, empty and error included, in words a boy (or Charles) would use. Delete the scratch directions page. Run the repo's own build, type-check and tests. | Branch diff touches only the screen, the kit and fonts; build passes | Build fails: fix it before rendering. The diff touches data, API behaviour or an explainer or arcade kit engine: take that out; it is not this skill's. |
| 5 Render | build passes | Pick the route (Render routes below). Workspace: `npm run dev`, with dummy values in `.env.local` for any setting the page needs to render its ready path (never a real key). Write `states.json` (each state: path, the app's own API calls answered with fixture data, the clicks or keys that reach it) and run the render script below. | `SHOOT-RESULT N shots` line; `report.json`; one PNG per size and state | `no-browser`, or the server won't start: next route. No route works: Rule 1, stop. A state can't be reached: list it in the step 6 summary as not rendered; never call the screen done while one is missing. |
| 6 Look and fix | shots taken | Read the measured checks in `SHOOT-RESULT`. Then **open every screenshot** (the Read tool shows the image) and judge, per state and size: the Look checks below. Fix in the code, re-render, look again. | Every shot opened; every check passes, or a fail is named | Three rounds failing the same check: stop and tell Charles in plain words what fails, what was tried and what you think is wrong. |
| 7 Seat | checks pass; the Agent tool is in this session | Run the Expert Desk (`skills/expert-desk/SKILL.md`), mode B, seat interface-design, once, on the final contact sheet and the states list. Apply every *blocks the goal* finding, re-render (step 5) and look (step 6). Apply *improves* findings that are cheap; log the rest as one judgment call on the app's project. No second seat round. | Desk report note; fixes in the diff | No Agent tool: say in one line that the expert couldn't be seated, and go on. |
| 8 Show | step 7 done | Push the branch (Vercel builds a preview). Put the contact sheet (`sheet.html`, images inside) on one artifact page (claude-artifacts `publish_files`). Reply: one line on what was made and the pick, the page link, the preview link. **Not kid-facing:** merge to `main` with `[deploy]`, wait for Vercel READY, and give the live link in place of the preview. **Kid-facing** (anything a boy opens): stay on the preview and say exactly **"Say yes and I'll put it where the boys see it."** **Loaded by another chat or by App Build:** stop here, kid-facing or not; the host's own publish step ships it (App Build: with the release, after its ship stop). | Artifact link; preview or live link; Vercel READY when merged | Vercel build fails: read its log, fix, push again. |
| 9 Publish | kid-facing, run on its own; Charles says yes or `Publish` | Merge to `main` with `[deploy]`, wait for Vercel READY (Vercel MCP `get_deployment`), link it where the boys reach it if the ask said where. Report one line: what is live and where. | READY deployment | Not READY after a fix and one retry: tell him what the build log says. |
| 10 Lessons | shown (non-kid) or published | One Project State note on the app's project (kids-ed for kids-ed; cbrain for cbrain-ui; none fits: total-harness), `add_note`, tags `screen-maker` and the app: the screen, rounds, what the measured checks and the look caught, what the seat said, what Charles said, any kit rule that should change. Loaded by App Build: no note of its own; the same lines go to App Build's one run note. | Note id | Project State down: say so in one line. |

### Sketch mode (App Build's prototype step)

Every release 1 screen and state as grey boxes, laid out but with no look, clickable along the plan's flows,
so Charles can click through the whole release before anything is styled. Pages after release 1 stay boxes on
the site map and are never built. Never merged; never seen by a boy. [EB-680; App Build spec, steps 10 and 11]

| Step | Precondition | Action | Evidence | Recovery |
|---|---|---|---|---|
| S1 Plan in | step 1 done; `PLAN.md` has release 1's target scope, the site map and the flows | List every release 1 screen and its states (plan entries; an existing screen's code too), each flow as a click path from its first screen to its end, and the later-release pages. | The list, every flow traced end to end | Site map or flows missing from the plan: hand back to App Build naming the missing step; never invent a screen or a flow. |
| S2 Boxes | S1 done | Branch `sketch/release-<n>` from `main`. All pages under `app/sketch/` (Next.js; another stack: its own route folder, same pattern), with their own `app/sketch/layout.tsx` setting plain styles over the app's so its look doesn't leak in. `app/sketch/page.tsx` is the site map as boxes: release 1 screens as links, later pages as plain boxes marked "Later release" that link nowhere. One page per release 1 screen (`app/sketch/<screen>/page.tsx`), each state reached by `?s=<state>` and by a small state strip at the top. Every page carries a fixed **"Layout only"** label. Grey boxes: white page, mid-grey blocks, dark ink words, one plain font, no colour, pictures or icons; each box says what goes there ("problem", "answer pad", "hint") and headings and buttons carry the plan's real words. Computer layout first, then tablet and phone, each laid out for its size. Flows click: each button or link in a flow goes to the next screen and state the flow names, with fixture data inside the page (no API calls, no sign-in, nothing stored); a link to a later page says "Later release". Run the repo's build. | Build passes; diff only under `app/sketch/` | Anything outside `app/sketch/` changed: take it out. A release 1 screen can't be laid out from its plan entry: name it in the hand-back as a plan question. |
| S3 Render | S2 builds | `states.json`: every screen and state (`/sketch/<screen>?s=<state>`), plus one state per flow reached only by its clicks (`steps`) to prove the flow clicks through; `"fonts": []`. Run the same render script at the three sizes, computer first (step 5's routes and recovery). | `SHOOT-RESULT`; every flow's end reached by clicks | A flow stops short: fix the link and re-render. |
| S4 Look and hand back | shots taken | Open every shot and judge the measured checks and the sketch checks (Look checks). Push the branch (Vercel preview). Put `sheet.html` on one artifact page (`publish_files`). Hand back to App Build: the preview link to the sketch's site map page, the contact-sheet link, any state not rendered. No interface-design seat: App Build's prototype review seats the desk. | Preview READY; artifact link | Vercel build fails: read its log, fix, push again. |

### Look mode (App Build's look step)

interface-design leads; Claude brings its **own** suggestions for look and layout, each with why, to a talk
with Charles: keep, change or combine, not pick one from a list. Each app gets its own look. [EB-692]

| Step | Precondition | Action | Evidence | Recovery |
|---|---|---|---|---|
| L1 Suggest | release 1's cut line locked at the prototype review; key screens named by App Build (else release 1's first screen, the screen where the main job happens and one empty or finish state) | Two or three suggestions for look and layout, built as real screens on a scratch page (`app/looks/<key-screen>/page.tsx`, `?d=a/b/c`, each suggestion's values scoped to its own page), the same data on every key screen, with layout options where the layout is a real choice. Each differs in type, colour and layout, has its one deliberate choice, and a one-line why (what it is for, what it trades). Each shows its parts (button, card, input, feedback, progress) at rest, hovered, focused, pressed and disabled. An app with a live look (the Ed App: Explore): one suggestion keeps it, and any other says which live screens it would change. Render at computer size; look and fix (step 6). | Suggestions sheet; each why; Claude's lead in one line | A suggestion that could swap headlines with another unnoticed is the same suggestion: replace it. |
| L2 Seat | L1 shots pass | Expert Desk mode B, interface-design, once (Rule 6), on the suggestions sheet. Apply its *blocks the goal* findings before the talk; its view goes beside each suggestion in a line. | Desk report note | No Agent tool: say so in one line, go on. |
| L3 Talk | L2 done | Put the sheet on one artifact page. At App Build's look stop, bring each suggestion with its why and Claude's lead; talk it through with Charles: keep, change, combine. | His settled look, in his words | He wants something none shows: another L1 round on what he said. |
| L4 Kit | look settled | Write the settled look into the kit (step 2: tokens, `DESIGN.md` with "Look settled at App Build's look stop, <date>", self-hosted fonts, every part in every state). Render the parts sheet and the key screens in it (steps 5 and 6). Delete the scratch page. Hand back to App Build with the sheet's artifact link. | Kit in the diff; parts sheet looked at | A later change he asks for is a patch: fix the kit and note it in `PLAN.md`. |

### Pins (Charles's comments on the prototype or a screen)

Read them at the start of any turn in a run whose sketch or screen has been shown, and whenever he says he left
comments. Routes, in order:
1. **Vercel Toolbar comments on the branch preview.** `list_toolbar_threads` (team, project, `branch` = the
   sketch or screen branch, unresolved), then `get_toolbar_thread` for each (page, selected text, element,
   device). Reply once per thread with `reply_to_toolbar_thread` (each call posts a new message). ~ untested
   [App Build spec, speed run: pins need testing].
2. **Comments on the contact-sheet artifact page.** `read_comments` (the page's slug; a thread id reads it in
   full). Reply with `reply_comment` on threads he sent to Claude; the rest are answered in chat.
3. **He says it in chat.**

Each pin becomes one of two things, under App Build's change control; Claude picks the tier and names it:
- **Patch** (words, styling, a bug fix, a box moved on one screen): fixed on the branch, re-rendered, looked at
  (steps 5 and 6), and one line in `PLAN.md`; no rewind.
- **Structural** (a requirement, a flow, data or privacy, scope: a screen or state added or cut, a step in a
  flow): not built here. Written as a plan change in `PLAN.md`, marked structural, and handed to App Build,
  which goes back to the earliest step it touches. In doubt: structural. A pin that would widen release 1 after
  its cut line is locked goes to a later release in the plan, never into release 1.
- Run on its own with no plan (the narrow restyle): pins on the look are fixed; one that asks for a new screen,
  state or flow gets Rule 9's line.

The reply on each pin is one line in plain words: what changed, or what goes back into the plan and why.

### Render routes (in order)

1. **The chat's code workspace (default).** Node and npm are there. Use the browser already in the workspace
   first (the script tries Playwright's own, then `/usr/bin/google-chrome`); `npx playwright install chromium`
   only if neither exists. ~ Tested from a Claude Code cloud session, 2026-12-08: Playwright's download hosts
   were refused, a Chrome already on the machine rendered, Google Fonts answered 403 and the app's live site
   did not answer; the chat workspace itself was not tested [skill-authoring seat, 2026-12-08]. A Vercel preview
   sits behind Vercel sign-in and is not fetched from the cloud [lanes Lens 8, Our way 10; KE-038].
2. **A browser on Charles's PC.** When the app can't run in the workspace: read `references/browser-use.md`
   first and follow it, open the branch's Vercel preview there (he is signed in), set each size with the
   browser's resize tool, walk each state by hand and screenshot each. The measured checks are then judged by
   eye; say so in the step 6 summary.
3. **Neither:** Rule 1. Say so plainly, keep the card open with what is missing, and never call it done.

### The render script (`shoot.mjs`)

Copy it into the workspace beside `states.json`; run `npm i playwright && node shoot.mjs states.json shots`.
Tested 2026-12-08 on a throwaway page: it caught small text, low contrast, a missing font and wrong-sized
targets, and answered POST calls by their `action` field (how kids-ed's `/api/learn` works).
`states.json`: `{ "title", "base": "http://localhost:3000", "fonts": ["<every family the kit names>"],
"states": [{ "name", "path", "routes": [{ "match": "**/api/x", "action"?, "status"?, "json" | "seq" }],
"steps": [{ "click" } | { "fill": [sel, text] } | { "press" }] }] }`, optionally `"sizes"` (directions and look
suggestions use the computer size only).

```js
// shoot.mjs <states.json> <outdir>: each state at each size, computer first. Screenshots, measured checks, report.json, sheet.html.
import { chromium } from 'playwright';
import fs from 'node:fs'; import path from 'node:path';
const [cfgPath, out = 'shots'] = process.argv.slice(2);
const cfg = JSON.parse(fs.readFileSync(cfgPath, 'utf8')); fs.mkdirSync(out, { recursive: true });
const SIZES = cfg.sizes ?? [
  { name: 'computer', viewport: { width: 1440, height: 900 } },
  { name: 'tablet', viewport: { width: 1024, height: 768 }, hasTouch: true },
  { name: 'phone', viewport: { width: 390, height: 844 }, hasTouch: true, isMobile: true, deviceScaleFactor: 2 }];
async function launch() {
  try { return await chromium.launch(); } catch {}
  for (const p of ['/usr/bin/google-chrome', '/usr/bin/chromium']) if (fs.existsSync(p)) return chromium.launch({ executablePath: p });
  console.log('SHOOT-RESULT no-browser'); process.exit(2);
}
const browser = await launch(); const rows = [];
for (const size of SIZES) for (const st of cfg.states) {
  const ctx = await browser.newContext({ viewport: size.viewport, hasTouch: !!size.hasTouch, isMobile: !!size.isMobile, deviceScaleFactor: size.deviceScaleFactor ?? 1 });
  const page = await ctx.newPage(); const errors = [];
  page.on('pageerror', e => errors.push(String(e))); page.on('console', m => m.type() === 'error' && errors.push(m.text()));
  for (const r of [...(st.routes ?? [])].reverse()) { let n = 0;   // first listed route wins; "action" matches a POST body's action
    await page.route(r.match, route => {
      if (r.action && route.request().postDataJSON()?.action !== r.action) return route.fallback();
      const body = r.seq ? r.seq[Math.min(n++, r.seq.length - 1)] : (r.json ?? {});
      return route.fulfill({ status: r.status ?? 200, contentType: 'application/json', body: JSON.stringify(body) });
    }); }
  await page.goto(cfg.base + (st.path ?? '/'), { waitUntil: 'networkidle' });
  for (const s of st.steps ?? []) {
    if (s.click) await page.click(s.click); if (s.fill) await page.fill(s.fill[0], s.fill[1]);
    if (s.press) await page.keyboard.press(s.press); await page.waitForTimeout(s.wait ?? 150); }
  await page.evaluate(() => document.fonts.ready); await page.waitForTimeout(st.settle ?? 400);
  const m = await page.evaluate((fonts) => {
    const vis = el => { const r = el.getBoundingClientRect(), cs = getComputedStyle(el); return r.width > 0 && r.height > 0 && cs.visibility !== 'hidden' && cs.display !== 'none'; };
    const rgb = s => (s.match(/[\d.]+/g) || []).map(Number);
    const lum = ([r, g, b]) => { const f = c => (c /= 255) <= 0.03928 ? c / 12.92 : ((c + 0.055) / 1.055) ** 2.4; return 0.2126 * f(r) + 0.7152 * f(g) + 0.0722 * f(b); };
    const bg = el => { for (let e = el; e; e = e.parentElement) { const c = rgb(getComputedStyle(e).backgroundColor); if (c.length >= 3 && (c[3] ?? 1) > 0.9) return c; } return [255, 255, 255]; };
    const name = el => (el.id ? '#' + el.id : el.tagName.toLowerCase()) + ' "' + (el.textContent || '').trim().slice(0, 30) + '"';
    const small = [], lowContrast = [], smallTargets = [];
    for (const el of document.querySelectorAll('body *')) {
      if (!vis(el) || ![...el.childNodes].some(n => n.nodeType === 3 && n.textContent.trim())) continue;
      const cs = getComputedStyle(el), px = parseFloat(cs.fontSize);
      if (px < 16) small.push(name(el) + ' ' + px + 'px');
      const a = lum(rgb(cs.color)), b = lum(bg(el)), k = (Math.max(a, b) + 0.05) / (Math.min(a, b) + 0.05);
      if (k < 4.5) lowContrast.push(name(el) + ' ' + k.toFixed(2)); }
    for (const el of document.querySelectorAll('a,button,input,select,textarea,[role=button]')) {
      if (!vis(el)) continue; const r = el.getBoundingClientRect();
      if (r.width < 44 || r.height < 44) smallTargets.push(name(el) + ' ' + Math.round(r.width) + 'x' + Math.round(r.height)); }
    const loaded = new Set([...document.fonts].filter(f => f.status === 'loaded').map(f => f.family.replace(/["']/g, '')));
    return { small, lowContrast, smallTargets, missingFonts: fonts.filter(f => !loaded.has(f)),
             sideScroll: document.documentElement.scrollWidth > innerWidth + 1 };
  }, cfg.fonts ?? []);
  const file = `${size.name}-${st.name}.png`; await page.screenshot({ path: path.join(out, file), fullPage: true });
  rows.push({ size: size.name, state: st.name, file, errors, ...m }); await ctx.close();
}
await browser.close();
fs.writeFileSync(path.join(out, 'report.json'), JSON.stringify(rows, null, 2));
const img = f => 'data:image/png;base64,' + fs.readFileSync(path.join(out, f)).toString('base64');
fs.writeFileSync(path.join(out, 'sheet.html'), `<!doctype html><meta charset=utf-8><title>${cfg.title}</title><style>body{font:15px sans-serif;margin:24px}section{display:flex;gap:16px;align-items:flex-start}figure{margin:0}img{max-width:640px;max-height:600px;border:1px solid #ccc}</style><h1>${cfg.title}</h1>`
  + cfg.states.map(s => `<h2>${s.name}</h2><section>${rows.filter(r => r.state === s.name).map(r => `<figure><img src="${img(r.file)}"><figcaption>${r.size}</figcaption></figure>`).join('')}</section>`).join(''));
const fails = rows.filter(r => r.errors.length || r.small.length || r.lowContrast.length || r.smallTargets.length || r.missingFonts.length || r.sideScroll);
console.log(`SHOOT-RESULT ${rows.length} shots, ${fails.length} with measured fails`);
for (const { file, ...f } of fails) console.log(JSON.stringify(f));
```

Never trust `document.fonts.check()` for this: it answered yes for a font that was not loaded; the script reads
the loaded faces instead [skill-authoring seat test, 2026-12-08].

### Look checks (step 6)

**Measured** (the script): text under 16px; text contrast under 4.5:1; a click or tap target under 44×44px;
a font the kit names that did not load; sideways scrolling; page errors. [design-html and design-reviewer
universal rules, folded in here]

**By eye, on every screenshot:**
- **One focal point** per state: the eye lands on the one thing this state is for.
- **Sibling match:** shot beside a sibling screen in the same run, it reads as the same app (type, colour,
  shapes, shadows, spacing). [EB-668; KE-037]
- **The computer layout uses the computer:** no narrow column floating in a wide empty page. [EB-670; KE-040]
- **Every state designed**, empty and error included, in the reader's words; no system words on a boy's screen
  ("clean check", "test out", "practice bar"). [EB-670]
- **Kid-facing feedback:** right, wrong and finish shown as more than one line of coloured text; wrong is
  never styled as an alarm; progress shown, not only told; nothing busy around the one problem; help (a hint)
  easy to find. [EB-668 seed lens; EB-670]
- **Not the AI-generic look:** purple or blue-to-purple gradients; the three-column icon-in-a-circle feature
  row; icons in coloured circles as decoration; everything centred; one bubbly radius on everything; blobs,
  floating circles, wavy dividers; emoji as decoration in headings or bullets; a coloured left border on cards;
  stock hero lines ("Welcome to…", "Unlock the power of…"); hero, three features, testimonials, pricing as the
  page; an app made of stacked cards where layout would do; `system-ui` or an overused font (Inter, Roboto,
  Arial, Helvetica, Open Sans, Lato, Montserrat, Poppins, Space Grotesk) as the main type unless the app
  already uses it. [skills/design-consultation, design-html, design-reviewer lists, merged]
- **Safe is not the goal:** each direction, and the pick, has one deliberate choice that makes this app its
  own; a look that could be any app fails. [design-consultation, SAFE/RISK; EB-670 "safe forgettable look"]

**Sketch checks (Sketch mode, in place of the by-eye list):** one focal point; the computer layout uses the
computer; every release 1 state present and laid out at each size, the phone laid out for the phone and not
squeezed; the plan's real words on headings and buttons, no system words; "Layout only" visible on every page;
every flow reaches its end by clicks. Sibling match, kid-facing feedback styling, the AI-generic list and "safe
is not the goal" are the look's, not the sketch's. The measured checks still run (no fonts named).

## Progress tracking

Follows `references/thread-checkin.md` (naming convention and when to check in).
- kind: chat
- build: the app and screen + "screen", e.g. "Learn practice screen" (thread_key `screen-maker:<app>-<screen-slug>`)
- Opens when: the first turn, once anything is built
- Checks in: end of every turn
- Closes when: a screen that isn't kid-facing is live and shown (`close_thread`, closed_how "published"); a
  kid-facing screen is published on Charles's yes (closed_how "published"); until then its card waits on him
  with the next step "Say yes to put <screen> where the boys see it". Loaded by another chat or by App Build
  (any mode): none; the host's card covers it, and pins are read while the host's run is open.

## Examples

No live run yet (0.2.0). These are the expected paths; the first real runs replace them.

### Example 1: the Ed App's prototype (App Build's prototype step)

**Input:** App Build, running `Build app: Ed App`, reaches its prototype step.

**Output:** Reads kids-ed's `PLAN.md`: release 1's screens, their states and flows; the site map's later pages.
Builds every release 1 screen and state as grey boxes under `app/sketch/` on `sketch/release-1`, computer
first, each page labelled "Layout only", the flows clickable from the sketch's site map page, later pages plain
boxes marked "Later release". Renders every state at the three sizes and each flow by its clicks, opens every
shot, fixes a floating column on the computer size, pushes for a preview and puts the contact sheet on one page.
Hands back to App Build with both links. Charles pins "hint should sit beside the problem" on the preview: a
patch, moved, re-rendered, one line in the plan, one reply on his comment. He pins "add a parents' page":
structural, written into the plan for a later release, since release 1's cut line only shrinks.

### Example 2: the Ed App's look (App Build's look step)

**Input:** App Build reaches its look step after the prototype review locked release 1.

**Output:** Three suggestions on the key screens: one keeps Explore's white cards and hard shadows and widens
the layout for the computer; one moves the problem onto a large centre stage with the pad docked right; one
changes type and colour and says which live Explore pages would change. Each with its why and its parts in
their states. interface-design seated once; its block applied. At the look stop Claude leads with one and talks
it through with Charles; he keeps one with another's docked pad. The settled look goes into the kit and
`DESIGN.md`; parts and key screens re-rendered; back to App Build.

### Example 3: a kid-facing screen in App Build's build step

**Input:** App Build's release plan hands Screen Maker one planned screen.

**Output:** Reads the screen's plan entry (purpose, its states, the flows through it, its acceptance checks)
and the settled kit; no directions. Builds it on `screen/<slug>`, renders every planned state at the three
sizes, fixes what the checks and the pictures show, seats interface-design, applies its blocks, re-renders,
pushes and shows the contact sheet and the preview. Stops there: no per-screen yes; the release waits for
Charles's ship at App Build's last stop.

### Example 4: a screen for Charles (narrow restyle, no plan)

**Input:** `Restyle: cbrain-ui Dev tab`.

**Output:** cbrain-ui has no `PLAN.md`, and this restyles one existing tab's look only, so it goes on. No
directions (the tab's family already has its kit). Builds, renders the tab's states at the three sizes, fixes,
seats interface-design once, merges with `[deploy]`, waits for READY and shows the page with the live link. The
card closes.

### Example 5: a screen the plan doesn't name

**Input:** `New screen: kids-ed — a leaderboard`, and kids-ed's plan has no leaderboard.

**Output:** One line: "A leaderboard isn't in the Ed App's plan, so I won't build it on its own. Say
`Build app: Ed App` and it goes into the plan first." Nothing is built.

### Example 6: no way to render

**Input:** `New screen: …` in a chat with no code workspace and no PC browser connected.

**Output:** Steps 1 and 2 by reading the repo; then one line: "I couldn't render this screen here, so it isn't
finished. It needs a chat with a code workspace, or Chrome open on your PC." The card stays open with that
next step. Nothing is pushed as done.

## Pitfalls

- A screen's look judged from its code, never rendered: Learn's blockers (right and wrong as one coloured line,
  progress only in words) were found by reading code after it shipped, and a run with no browser passed it.
  [EB-670]
- A UI build reported done by a session with no browser; every defect it missed was obvious within seconds of
  clicking. [CB-142; CB-148]
- A green script line taken as the result: a smoke harness once gave a false pass, and a canvas of zero height
  passed every non-visual check. Open the pictures. [CB-150; CB-170]
- The design skills imported without their eyes: directions given as text, code never rendered, a review on
  text only. [EB-670; skills/design-shotgun 0.1.1, What]
- A stop for Charles at each phase (product context, research, proposal, each refinement) in the imported
  skills. [EB-669 item 4; skills/design-consultation Phases 1 to 3]
- A new screen that drifts from its siblings (Learn's flat navy panels beside Explore's white cards), and a
  fix that borrowed a sibling's style by accident (Learn's buttons picked up Explore's list-card style).
  [EB-668; KE-037]
- System words shown to a boy ("Clean check · 1 of 5", "test out", "practice bar"). [EB-670;
  kids-ed components/Learn.tsx]
- A 560px column floating on a computer screen while the boys mostly use the PC. [EB-670; KE-040]
- Browser tests kept as a standing gate went stale and cost Actions time; they were retired. [CB-441]
- ~ Fonts loaded from Google were refused from a cloud session, and `document.fonts.check()` still answered
  yes: the screenshots would have shown a fallback font. [skill-authoring seat test, 2026-12-08]
- ~ `npx playwright install` was refused from a cloud session, and the Playwright installed looked for a browser
  build the machine didn't have; a Chrome already installed worked. [skill-authoring seat test, 2026-12-08]
- Screens taken one at a time with no plan or whole-app sketch behind them: "Its not just taking down little
  chunks at a time right? I want to be walked through a process." (Charles on 0.1.0's way of working). [EB-680]
- A look stop that offered only keep-or-switch between directions; Charles wanted "a moment to discuss look
  and layout with Claude making its own suggestions". [EB-692]

## Changelog

- **0.2.0** (2026-12-08) — Fitted to the App Build workflow. Every mode reads the app's `PLAN.md` (and
  `DESIGN.md`) first; the screen's plan entry drives the build and a screen the plan doesn't name is refused
  (one exception: no plan and a narrow restyle). New Sketch mode: a release's every screen and state as grey
  "layout only" boxes on a sketch branch, flows clickable, the same render script, one contact sheet, later
  pages never built. New Look mode: Claude's own look and layout suggestions, each with why, talked through
  with Charles; directions skipped once his look stop settled the look. Inside App Build the kid-facing yes
  is per release at its ship stop. New Pins: Vercel Toolbar comments on the preview (untested), then comments
  on the contact-sheet page, then chat; each a patch fix or a structural plan change. Every 0.1.0 rule, the
  render script and the Look checks kept. Decisions EB-680, EB-683, EB-692 (Charles, 2026-12-08, "1) yes" to
  the App Build workflow); seats EB-685, EB-686.
- **0.1.0** (2026-12-08) — First version. Merges design-consultation (the kit), design-shotgun (directions, now
  built screens) and design-html (the build), and adds render, look, fix and one interface-design seat before
  Charles sees anything; design-reviewer stays the plan review. Computer first (KE-040); kid-facing screens
  wait for his yes (EB-657). Charles, 2026-12-08: "1) yes" to "Grow interface-design and build Screen Maker
  now?" (EB-672). Spec by the skill-authoring seat; seats EB-669 (ai-system-design), EB-670 (product-design).
