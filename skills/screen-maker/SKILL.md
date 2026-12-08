---
name: screen-maker
description: 'Makes or restyles an app screen and looks at it in a real browser before Charles sees it. Use when a message starts "New screen:" or "Restyle:" (any chat, mid-chat included), or when a build chat or Ed App chat reaches work on how a screen looks. Writes the app''s DESIGN.md and tokens, builds real directions and picks one, builds the screen computer-size first, renders every state at computer, tablet and phone size, fixes what the screenshots show, seats interface-design once, then shows one page of screenshots. Not for explainer pages or games.'
version: 0.1.0
status: active
triggers: ["New screen: <app> — <screen or ask> (a message that starts with it, any chat, mid-chat included)", "Restyle: <app or screen> (a message that starts with it, any chat, mid-chat included)", "design consultation / create a DESIGN.md / design the design system / design system kickoff / design shotgun / design variants / show me different design directions / give me design options / implement this design / code this design / design to HTML (kept from the three skills this one replaced)", "no phrase: a build chat or an Ed App chat whose work is how a screen looks loads it for that part", "Publish, or a plain yes, said after a Screen Maker kid-facing preview is on screen"]
dependencies: [expert-desk]
owner: Charles
updated: 2026-12-08
requires: [references/thread-checkin.md]
source: Stack Work chat "Grow experts on the spot", 2026-12-08 (decision EB-672; seats EB-669 ai-system-design, EB-670 product-design; KE-040; EB-657). Merges skills/design-consultation, design-shotgun and design-html (now deprecated); design-reviewer stays the plan review.
wiring:
  runs: with-you
  starts: "\"New screen:\" or \"Restyle:\" at the start of a message, in any chat; or loaded by a build chat or an Ed App chat when a screen's look is the work"
  runs_in: claude-chat
  reads: [the app's repo, agent-library experts, project-state]
  writes: ["the app's repo: DESIGN.md, design tokens, self-hosted fonts, the screen's files (branch, then main)", "Vercel preview and production through the push", "an artifact page of screenshots", "project-state: one lessons note, the Next steps card"]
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
lost their eyes on import (none rendered what it made).

**Rules (always; these hold on every turn of the work):**
1. **Done means screenshots looked at.** Code alone, a type-check or a green script line is never done. No way
   to render: say so in one plain line ("I couldn't render this screen here, so it isn't finished") and never
   call it done. [CB-142; CB-148; EB-670]
2. **Computer first.** Build and judge the computer layout first (mouse and keyboard), then tablet, then phone.
   [KE-040, Charles 2026-12-08: "Design for PC first"]
3. **Read the app's look before drawing anything.** A new screen joins its family; sibling screens must look
   like one app. The kids-ed family's look is Explore's. [EB-670; EB-668]
4. **Decide and show.** Pick the direction yourself and say why in one line; Charles can switch at any time.
   One question only when no app can be named from the message or the chat. [EB-669 item 4; charter 1, 2, 15]
5. **Kid-facing screens wait for Charles's yes before a boy sees them.** Nothing else waits on him. Never hand
   him a "what to check" list; he judges by using it. [EB-657; EB-672; charter 3; lanes Our way 10]
6. **The interface-design expert sees the final screenshots once**, before Show. [EB-669 item 3; EB-672]
7. **The render script is throwaway.** Never commit a browser test, a smoke script or a CI workflow; the
   retired browser gate stays retired. [CB-441]
8. What Charles reads has no ids or codes; name the app and the screen. [charter 16]

## When

**Fire when:**
- A message starts `New screen:` (a screen that doesn't exist yet) or `Restyle:` (an existing screen, or a
  whole app's look), in any chat, mid-chat included.
- A build chat or an Ed App chat reaches a step whose work is how a screen looks (its layout, type, colour,
  parts, feedback, sizes). It loads this skill for that part; the host chat keeps its own plan, card and
  publish step (How, step 8).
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
- A one-off chat artifact that is not part of an app (a report page, a whiteboard): no repo, no kit.

## How

Steps run in order in one chat's code workspace. Programs in the workspace stop soon after a reply, so the
dev server, the render and the look happen in the same turn [lanes Our way 17; CB-870].

| Step | Precondition | Action | Evidence | Recovery |
|---|---|---|---|---|
| 1 Read | app named, or plain from the chat | Clone the app's repo in the workspace (`gh repo clone Chooch333/<repo>`; reading only: Custom GitHub `get_file_contents`). Read its `DESIGN.md` and token file if they exist, its global styles and root layout (fonts, colours, shapes), the screen's own code (a restyle) and two sibling screens. List the screen's states from its code: every branch that renders something different (loading, empty, not set up, load error, each step, right, wrong, hint, finish, locked, done). Kids-ed family: Explore's look (`components/Explore.tsx`, `app/globals.css`): Bricolage Grotesque headings, Atkinson Hyperlegible text, white cards, 2px ink border, hard 4px offset shadow, pink #ff4d8d, yellow #ffd23f [EB-670]; the code wins where the two differ. | Repo cloned; look summary in five lines; states list | Repo won't clone: read with `get_file_contents` and say the build needs the workspace. No app can be named: one question, then stop. |
| 2 Kit | step 1 done | Write or update the app's kit in its repo. **Tokens** are the one source: the app's existing `:root` or Tailwind `@theme` block, else a new `app/tokens.css` imported by the root layout (colour, type scale, spacing scale, borders, radius, shadows, motion timings). **`DESIGN.md`** at the repo root explains them for the next chat: the one thing to remember about the look; type (display, text, numbers) with the font files; colour tokens with hex; spacing; shape; motion; the parts and their states (button, card, input, feedback, progress); sizes, computer first; which screens share the kit; this app's never-list. **Fonts are self-hosted** in the repo (npm `@fontsource/<font>`, or `next/font/local` with the files) so every render shows the real type. Moving existing values into tokens changes nothing visible: render a sibling before and after (step 5) to prove it. | Kit files in the diff; sibling before/after shots match | A kit change that moves a sibling's look: undo it unless the ask was a `Restyle:` of the whole app. |
| 3 Directions | kit ready; a new screen, or a restyle with a real choice of look | Build two or three directions as real screens with the same data on a scratch page in the branch (Next.js: `app/looks/<screen>/page.tsx`, one variant per `?d=a/b/c`). Inside a family they differ in layout, emphasis and composition, never in the kit; a new app's directions differ in type, colour and layout (two that could swap headlines unnoticed are one direction). Render them at computer size, main state (step 5's script), onto one page. Pick one, with one line on why. | Directions page; the pick and why | Skip when Charles named the look, or the restyle is narrow ("make the hint bigger"); say so in a line. |
| 4 Build | pick made | Build the screen on a branch `screen/<screen-slug>` from the kit's tokens only (no one-off colours or sizes): computer layout first, then tablet, then phone, each an intended layout, not the computer one squeezed. Every state from step 1 is designed, empty and error included, in words a boy (or Charles) would use. Delete the scratch directions page. Run the repo's own build, type-check and tests. | Branch diff touches only the screen, the kit and fonts; build passes | Build fails: fix it before rendering. The diff touches data, API behaviour or an explainer or arcade kit engine: take that out; it is not this skill's. |
| 5 Render | build passes | Pick the route (Render routes below). Workspace: `npm run dev`, with dummy values in `.env.local` for any setting the page needs to render its ready path (never a real key). Write `states.json` (each state: path, the app's own API calls answered with fixture data, the clicks or keys that reach it) and run the render script below. | `SHOOT-RESULT N shots` line; `report.json`; one PNG per size and state | `no-browser`, or the server won't start: next route. No route works: Rule 1, stop. A state can't be reached: list it in the step 6 summary as not rendered; never call the screen done while one is missing. |
| 6 Look and fix | shots taken | Read the measured checks in `SHOOT-RESULT`. Then **open every screenshot** (the Read tool shows the image) and judge, per state and size: the Look checks below. Fix in the code, re-render, look again. | Every shot opened; every check passes, or a fail is named | Three rounds failing the same check: stop and tell Charles in plain words what fails, what was tried and what you think is wrong. |
| 7 Seat | checks pass; the Agent tool is in this session | Run the Expert Desk (`skills/expert-desk/SKILL.md`), mode B, seat interface-design, once, on the final contact sheet and the states list. Apply every *blocks the goal* finding, re-render (step 5) and look (step 6). Apply *improves* findings that are cheap; log the rest as one judgment call on the app's project. No second seat round. | Desk report note; fixes in the diff | No Agent tool: say in one line that the expert couldn't be seated, and go on. |
| 8 Show | step 7 done | Push the branch (Vercel builds a preview). Put the contact sheet (`sheet.html`, images inside) on one artifact page (claude-artifacts `publish_files`). Reply: one line on what was made and the pick, the page link, the preview link. **Not kid-facing:** merge to `main` with `[deploy]`, wait for Vercel READY, and give the live link in place of the preview. **Kid-facing** (anything a boy opens): stay on the preview and say exactly **"Say yes and I'll put it where the boys see it."** **Loaded by another chat:** stop here; the host chat's own publish step ships it. | Artifact link; preview or live link; Vercel READY when merged | Vercel build fails: read its log, fix, push again. |
| 9 Publish | kid-facing; Charles says yes or `Publish` | Merge to `main` with `[deploy]`, wait for Vercel READY (Vercel MCP `get_deployment`), link it where the boys reach it if the ask said where. Report one line: what is live and where. | READY deployment | Not READY after a fix and one retry: tell him what the build log says. |
| 10 Lessons | shown (non-kid) or published | One Project State note on the app's project (kids-ed for kids-ed; cbrain for cbrain-ui; none fits: total-harness), `add_note`, tags `screen-maker` and the app: the screen, rounds, what the measured checks and the look caught, what the seat said, what Charles said, any kit rule that should change. | Note id | Project State down: say so in one line. |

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
"steps": [{ "click" } | { "fill": [sel, text] } | { "press" }] }] }`, optionally `"sizes"` (directions use the
computer size only).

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

## Progress tracking

Follows `references/thread-checkin.md` (naming convention and when to check in).
- kind: chat
- build: the app and screen + "screen", e.g. "Learn practice screen" (thread_key `screen-maker:<app>-<screen-slug>`)
- Opens when: the first turn, once anything is built
- Checks in: end of every turn
- Closes when: a screen that isn't kid-facing is live and shown (`close_thread`, closed_how "published"); a
  kid-facing screen is published on Charles's yes (closed_how "published"); until then its card waits on him
  with the next step "Say yes to put <screen> where the boys see it". Loaded by another chat: none; the host
  chat's card covers it.

## Examples

No live run yet (0.1.0). These are the expected paths; the first real runs replace them.

### Example 1: a kid-facing screen (the case that started this skill)

**Input:** `New screen: kids-ed — Learn's practice screen`, in an Ed App chat.

**Output:** Reads Explore's look and Learn's code; lists the states (who's learning, the path, intro, practice,
right, wrong, hint, worked example, check, finish, mastered, locked, not set up, can't reach the record).
Moves Explore's values into kids-ed's tokens with no visible change (Explore shot before and after), writes
`DESIGN.md`, self-hosts the two fonts. Builds three practice-screen directions at computer size on one page
and picks the one where the problem fills the middle and the answer pad sits beside it. Builds it on
`screen/learn-practice`, renders every state at the three sizes, fixes what the checks and the pictures show,
seats interface-design, applies its blocks, re-renders. Shows the page and the preview link, then:
"Say yes and I'll put it where the boys see it."

### Example 2: a screen for Charles

**Input:** `Restyle: cbrain-ui Dev tab`.

**Output:** No directions (the tab's family already has its kit; the ask is a restyle within it). Builds,
renders the tab's states at the three sizes, fixes, seats interface-design once, merges with `[deploy]`, waits
for READY and shows the page with the live link. The card closes.

### Example 3: no way to render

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

## Changelog

- **0.1.0** (2026-12-08) — First version. Merges design-consultation (the kit), design-shotgun (directions, now
  built screens) and design-html (the build), and adds render, look, fix and one interface-design seat before
  Charles sees anything; design-reviewer stays the plan review. Computer first (KE-040); kid-facing screens
  wait for his yes (EB-657). Charles, 2026-12-08: "1) yes" to "Grow interface-design and build Screen Maker
  now?" (EB-672). Spec by the skill-authoring seat; seats EB-669 (ai-system-design), EB-670 (product-design).
