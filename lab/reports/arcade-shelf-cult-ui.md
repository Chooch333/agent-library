---
title: "Animated Arcade Shelf - Cult UI"
type: rd-report
brief: cult-ui
reviewed: 2026-12-08
test_date: 2026-12-08
test_completed: 2026-12-08
status: draft
tools: [cult-ui]
report_url: ""
clips: []
clips_home: "Private project files, lab-outputs/arcade-shelf-cult-ui/ (test shelf page source, its server-rendered HTML, results.json; not in this repo)"
draft: true
---
# Animated Arcade Shelf

## Cult UI · main branch, 2026-12-08 (no numbered releases) · React 19.2.8 · Tailwind 4.3.3 · Motion 15.0.1

**Test problem:** Study whether Claude can pull Cult UI pieces into an arcade-style game shelf from this cloud workspace, how much they add to the page, and what fixes they need.

**Test date:** 2026-12-08

**Test completion date:** 2026-12-08

**Rev history:**

0.  **2026-12-08** First report, unattended catch-up

**Report status:** Draft

Evidence key: Tested (we ran it and measured it), Published (from the maker's own documentation), Assumed (our judgment, not yet checked).

## 01 Tech description

**Cult UI** is a free library of animated website pieces (buttons, cards, scoreboards, carousels, LED signs) for React sites styled with Tailwind. You don't install it as a package: each piece's source code is copied into your own site, normally with the shadcn command-line tool (Published). The maker's list (`llms.txt`) names about 134 pieces, including the ones the brief picked: 3D Carousel, Texture Button, Neumorph Button, Lightboard, Rolling Number and Pixel Heading (Published). MIT licence, by Nolly Studio; about 6,900 stars on GitHub (Published). No numbered releases; the main branch is the version.

### How it runs

- **Where:** inside a React + Tailwind site such as the family arcade (Next.js 15, React 19, Tailwind 4) (Published: arcade repo).
- **Subscription cost:** none. **Cost to run:** \$0 (Tested).
- **How Claude controls it:** copies a piece's source file and installs the small libraries it names; or runs `shadcn add` with the piece's registry address (Published). From this workspace only the copy route worked (Tested).
- **Needs:** React, Tailwind, and per piece small extras such as Motion (animation), class-variance-authority, Radix Slot (Tested).

## 02 Findings

It works from the cloud, by hand. Four pieces were fetched straight from the maker's GitHub, their libraries installed in 9.4 s, and a three-game arcade shelf (an LED "FAMILY ARCADE" sign, rolling best-score counters and chunky Play buttons) built in under a second and rendered on the server with all three games and buttons present. The pieces themselves are small, **12 KB** together; the page totals **131 KB** zipped, most of it React and the Motion animation library, which the arcade would pay once. Two snags: the one-line `shadcn add` install failed because it fetches colour settings from ui.shadcn.com, which this workspace can't reach (cult-ui.com is unreachable too); and one piece (Rolling Number) only compiles with the modern JSX setting, which Next.js already uses. What wasn't tested: how it looks and feels on the boys' tablet, and whether they like it. Verdict: **Shelf**, unchanged. The brief's trigger (the arcade site exists) is now met, so the next step is the side-by-side shelf in the arcade's preview site.

**12 KB** · four Cult UI pieces, minified (Tested)

**131 KB** · whole test shelf page zipped, React and Motion included (Tested)

**9.4 s** · installing the pieces' libraries from npm (Tested)

### Inputs the workflow must supply

- The arcade's shelf page and its game list (Published: arcade repo).
- One chosen look family per site, so button styles don't mix (Assumed).
- A route to the source: the maker's GitHub files, since the shadcn tool needs sites this workspace can't reach (Tested).

### Harness the Total Harness project needs to build

- A "web UI pack" note in the Game Maker / build skills naming the chosen pieces and the copy-from-GitHub route (Assumed).
- A `components.json` setup file in the arcade, so the one-line install works wherever ui.shadcn.com is reachable (Published need; Assumed fix).

## 03 Experiment parameters

We fetched four pieces from the maker's GitHub, built a toy shelf page with them in an empty folder, server-rendered it, measured the bundle, and tried the official one-line install.

**Test input:** three of the arcade's game names with made-up best scores (Tested).

**The test:** fetch `lightboard`, `rolling-number`, `texture-button` and `neumorph-button` sources from the Cult UI repo's main branch; install their libraries; build the shelf with esbuild and Tailwind's command-line tool; render it with React's server renderer; separately run `shadcn add` with the Texture Button registry file from GitHub.

**Capabilities tested:** reaching the source from the cloud; installing the pieces' libraries; building and server-rendering a page; bundle size; the one-line install.

**Capabilities not tested:**

- How the page looks and animates, because there is no browser in this workspace and none could be downloaded.
- Smoothness on the boys' tablet, and whether they like it (needs them).
- 3D Carousel and Pixel Heading, whose files are not at the registry path the other pieces use; not hunted further.

**Output:** a built shelf page (JavaScript and CSS), its server-rendered HTML, size by part.

**Settings:** esbuild 0.28.2, minified, automatic JSX; Tailwind 4.3.3 minified.

**Machines and versions:** this cloud workspace, Node 22.23.5; React 19.2.8, Motion 15.0.1, class-variance-authority 0.7.1, Radix Slot 1.5.3 (Tested).

**What we measured:**

- **Install time:** the pieces' libraries.
- **Build time and size:** JavaScript and CSS, minified and zipped, by part.
- **Server render:** HTML size, buttons and game names present.
- **Install route:** whether `shadcn add` works from here.

**Side checks:** none.

**Saved test files:** private project files, `lab-outputs/arcade-shelf-cult-ui/`: `Shelf.tsx`, `shelf-ssr.html`, `results.json`.

## 04 Results by test environment

### Cloud workspace, copy-from-GitHub route

Cult UI main branch · React 19 · Tailwind 4 · **Verdict: Shelf**

- **Fetch:** all four sources reached on GitHub (Tested)
- **Install:** 9.4 s for the libraries (Tested)
- **Build:** JavaScript 0.39 s, CSS 0.56 s (Tested)
- **Size:** JavaScript 400 KB minified, 131 KB zipped; CSS 60 KB, 8 KB zipped (Tested)
- **By part:** React DOM 181 KB, Motion 158 KB, other libraries 46 KB, Cult UI pieces 12 KB, our page 0.8 KB (Tested)
- **Server render:** 2.8 KB of HTML, 3 Play buttons, all game names (Tested)
- **Fix needed:** Rolling Number failed with the older JSX setting ("React is not defined") and worked with the modern one (Tested)
- **Cost:** \$0
- **Quality:** not seen.
- **Verdict note:** Builds fine from GitHub; come back for the side-by-side on the arcade preview site.

### Cloud workspace, one-line `shadcn add` route

shadcn 4.24.1 · **Verdict: Shelf**

- **Result:** failed after 9.9 s: it fetches `ui.shadcn.com/r/colors/neutral.json`, which this workspace's network refuses (Tested)
- **Cost:** \$0
- **Verdict note:** Use the copy route here; the one-line route needs a machine that reaches ui.shadcn.com.

No comparison image: nothing was drawn.

## 05 Use cases

### Now

- The arcade's shelf page: a side-by-side of today's plain shelf against a Cult UI version in the preview site (Assumed).

### Later

- cbrain-ui screens (tabs, toasts, counters) (Assumed).
- Project or company microsites (Assumed).

### Cannot

- Game graphics, 3D characters, renders or video (Published).
- Drop into a single-file chat artifact without hand-porting (Assumed).

## 06 Requirements check (family-arcade speed run)

| Requirement                    | Answer      | Path |
|--------------------------------|-------------|------|
| Toy-like shelf, not an admin panel | **Yes in concept** | LED sign, rolling scores and chunky buttons built and rendered (Tested); look not judged. |
| Every family device            | **Unknown** | Motion animations on a tablet not timed (Assumed). |
| Small downloads                | **Yes**     | Pieces 12 KB; React and Motion shared by the whole site (Tested). |

## 07 Risks and cover

- **The one-line install needs outside sites.** Cover: copy from GitHub (Tested).
- **Small code fixes per piece** (the JSX setting). Cover: the arcade's Next.js setup already uses the modern setting (Assumed).
- **Look sprawl.** Cover: one look family per site, written into the skill (Assumed).
- **Heavy effects on tablets.** Cover: prefer CSS and SVG pieces; time on a real tablet (Assumed).

## 08 If adopted

- **What gets built:** the restyled shelf with the chosen pieces, and a web UI pack note in the build skill.
- **Dollars:** \$0.
- **Your hours:** about 15 minutes to react to the side-by-side (Assumed).
- **Proof of done:** the boys pick the restyled shelf, and it scrolls smoothly on their tablet (Assumed).

------------------------------------------------------------------------

## 09 Sources

- Discovery Brief: Animated Web Components for Our Sites — Cult UI (cult-ui), 2026-10-19.
- [Cult UI on GitHub](https://github.com/nolly-studio/cult-ui) (MIT; stars from GitHub's page) and the source files under `apps/www/registry/default/ui/`, fetched 2026-12-08.
- [Cult UI llms.txt](https://www.cult-ui.com/llms.txt), read 2026-12-08.
- npm registry: `motion` 15.0.1, `react` 19.2.8, `shadcn` 4.24.1, read 2026-12-08.
- family-arcade `package.json` (Next 15.5, React 19.2, Tailwind 4.3), read 2026-12-08.
