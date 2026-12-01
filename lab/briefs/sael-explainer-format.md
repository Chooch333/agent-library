---
title: "Interactive 3D Explainer Pages - sael.net format"
type: discovery-brief
discovered: 2026-12-01
tools: [sael-explainer-format]
brief_url: ""
mode: unattended
draft: false
---
# Interactive 3D Explainer Pages - sael.net format
**Discovery Brief · 2026-12-01 · unattended first look**

## What it is
A way of making one interactive 3D explainer per topic. Each one is a single web page that runs in the browser with nothing to install. It is drawn with three.js, a free library for drawing 3D on the graphics card, and an AI writes the whole page in one long run (Published, the post and the maker's site). The shared post is Ryan Sael's newest piece, "The Light Bucket: how a telescope sees". The post says it was made with Opus 5.5 and three.js (Published). On the page you can swap a lens for a mirror, change the eyepiece, close the opening and move the focus. Then you press Look and see through the telescope at the night sky (Published, the page). The post has a video. It was read from its caption only, and this brief does not describe the video.

What's new compared with the format already on the shelf: the page loads real open data files instead of making things up. "Stars brighter than 6th magnitude come from the Yale Bright Star Catalogue and the constellation figures from d3-celestial… the rest of the sky is where it really is" (Published, the page). The Yale Bright Star Catalogue is a standard public list of the stars you can see with your bare eye. d3-celestial is an open-source star map whose constellation-line files can be reused. The physics shown is standard textbook optics, stated on the page:
- light gathered goes up with the square of (opening ÷ pupil), so (200 ÷ 7)² is about 800 times
- magnification = lens focal length ÷ eyepiece focal length
- two stars closer than about 116 ÷ opening (mm) arcseconds blur into one
(Published, the page.)

## Verdict by tool
- **sael.net explainer format: Adopt now, unchanged.** That verdict came from the 2026-10-20 test (report `kids-3d-explainer-page-sael-format`). A discovery can only give Shelf or Never, so this brief sets no new verdict. It adds the open-data angle and the brief the row never had.
- **The new piece, real open data built into a page:** worth a test run (see "Test run, if we do one"). It is not a separate tool, so it gets no row of its own (Assumed).

## Where it fits
- **Harness:** s06 Make on screen (a web page Claude writes and runs); s07 Check on screen (a script checks the page in a browser with no screen); b16 One skill per tool pack (the Explainer Maker skill and its kits); b17 Rubric per domain (an accuracy check against the data file, and a frame-rate floor). (Assumed.)
- **Stack parts today, by id:**
  - `kids-ed`: the Explore explainers site. Its Explainer Maker skill builds from kits, and today the cell kit is the only one. A telescope or sky topic would need a new kit, because the skill refuses to stretch a kit to a topic it wasn't made for (Published, `skills/explainer-maker`).
  - `family-players`: the devices the pages are opened on.
  - `family-arcade`: games of the same single-page three.js shape.
  (Assumed.)

## What we could use it for
- **Now (Inferred):** a one-off sky or telescope page made in a chat by the adopted one-shot route, with the star catalogue built in and checked by the adopted check script. (An Explore page needs a sky kit first; see Later.)
- **Later (Inferred, Tech Scout):** Once a second Explore kit carries its open data file inline and the robot check tests every shown fact against it, the same facts gate could serve Explore pages and arcade games set in real places (the sky, the planets), and any page Claude builds from a structured source file, such as an explorable building page checked against its model.
- **Cannot (Assumed):**
  - Photo-like stills. The look is stylised real-time 3D (Tested in the 2026-10-20 report; nothing new tested here).
  - Live data, such as tonight's actual sky over a given place. The page says its Moon and planets "are placed for this piece" (Published).

Use-case answers that Claude gave itself, all Inferred:
1. The subject is the format plus open data, not the star libraries.
2. The home is `kids-ed` (Explore).
3. It needs a new sky kit, not a stretched cell kit.

## What we checked
- **Ground facts, checked today:**
  - The maker is Ryan Sael. The post is dated 2026-10-28. The maker's site says the explainers are "becoming an open project: free to use, open to contributions" ("Open source, soon"). No licence is posted yet. The site warns "these are simplified models… some of it may be wrong" (Published).
  - three.js is free (MIT licence). Its latest release is r187, from 30 Oct (Published, release page). The version inside Light Bucket was not checked.
  - d3-celestial is BSD-3 licensed, so a company may use it with the copyright notice kept. Its last commit was 2022-07-05 (Published, GitHub). It is old and quiet; that is said once, here.
  - The Yale Bright Star Catalogue is offered as a free download by Harvard's Center for Astrophysics and documented by NASA. No licence text was seen on either page (Published). That it is free to reuse with credit is Assumed.
- **Can Claude run it with no screen?** Yes. Claude writes the page as code and checks it in a headless browser (Tested on 2026-10-20; not re-run here).
- **Cost:** $0 per view, static files. Build time comes out of plan usage. Sael's published yardstick for one piece is Opus 5.5, 86 minutes, $25.66 of API (Published, quoted in the 2026-10-20 report).
- **Reading:** the saved post text and linked page; sael.net; the d3-celestial repo and its commit history; the Harvard and NASA catalogue pages; the three.js releases; two outside write-ups. 9 pages plus 2 web searches.
- **Tech Scout** was seated on this brief the same night; it filled the "Later" line and the shelf row's `could_unlock`.

## What else does this job
- Claude already does this through the Explainer Maker skill and the `kids-ed` kit, limited to topics that have a kit (the cell only today) (Published).
- Claude writing the facts from its own memory with a source note, the way the Explainer Maker does. It works, but nothing can be checked against a file (Assumed).
- d3-celestial on its own: a 2D star map, with no 3D or optics (Published).
- Ready-made planetarium software, such as Stellarium Web. It shows the sky but not how a telescope works (Assumed).

## What others are building with it
1. **Yusuf Köktoğlu, aethelia.space**, 2026-04-23, [dev.to write-up](https://dev.to/yusufktkoglu/how-i-built-a-3d-space-simulator-in-one-day-with-claude-threejs-shaders-42b). A single-file three.js space simulator built with Claude in a day, combining real star-system and moon orbit data, procedurally drawn planets, custom shaders and Web Audio, hosted on Vercel. **Shown working?** He links the live site; we did not open it.
2. **Enrico Bertini**, 2026-01-13, ["Teaching Data Visualization with AI-Generated Explainers"](https://filwd.substack.com/p/teaching-data-visualization-with-f5e). Research papers, slides and book chapters fed to Claude to build small interactive teaching explainers, about 30 to 50 minutes each. Not three.js. **Shown working?** His post says a video shows it; we did not watch it.

## Requirements check
- **family-arcade:** not this tool's job. It shares the single-page three.js shape and the check-script idea (Assumed).
- **game-dev:** not this tool's job (Assumed).
- **arch-renders:** 1. Conventions: yes, the house controls are a fixed convention set (Tested 2026-10-20). 2. Storyboard: not this tool's job. 3. Motion pieces: possible path; swapping parts works the same way as stepping through phases (Assumed). 4. Graphics quality: no, for stills (Tested 2026-10-20). Real data in is the transferable idea: an explorable building page could load its model's real dimensions the same way (Assumed).
- `kids-ed` is not a listed speed run. That is no reason against it.

## Risks and cover
- **d3-celestial has had no commits since 2022.** Cover: take only its constellation-line data file, not the library, and keep its BSD notice inside every one-file page that carries it (Assumed).
- **The maker says his models may be wrong.** Cover: every number is checked against a source; the check script tests the optics formulas and a few star positions against the catalogue (Assumed).
- **Page weight and frame rate.** About 9,000 stars plus a 3D scene could get heavy and slow on integrated graphics and phones. The format already ran at 7 to 20 frames a second there (Tested 2026-10-20; the star count is Assumed). Cover: a frame-rate floor in the rubric and a lite render path.
- **three.js version.** The kids-ed kit pins an older three.js; a sky kit built to match the post would move off that pin (Assumed).
- **Copying.** Sael's pages have no licence yet. Cover: build from a written spec, never from his files, as the 2026-10-20 test did. Name him as the reference design.

## If adopted
- **What gets built:** a sky kit in `kids-ed` (a playbook and a template) that loads the star catalogue and constellation lines from files; a check-script rule that compares the page's numbers with the data file; the credits line for the data.
- **Dollars:** $0. Build time comes out of plan usage (Assumed).
- **Charles's hours:** about 30 minutes, to open the page and judge it (Assumed).
- **Proof of done:** a sky explainer on Explore that passes the check gate; its named stars sit at their catalogue positions; it runs at the rubric's frame-rate floor on a family device.

## Test run, if we do one
- **Test problem:** build a "how a telescope sees" explainer from a written spec, never from Sael's code, with the real sky loaded from the Yale Bright Star Catalogue down to magnitude 6 and d3-celestial's constellation lines.
- **Input:** the spec; the two data files; one reference screenshot.
- **Variants worth comparing:** data inlined in the page vs loaded as a separate file; one-shot build vs a new sky kit; Opus vs a cheaper model, behind the check gate.
- **Questions only a test settles:** page size and load time with the star data; frame rate on integrated graphics with the sky view open; whether the model places stars from the file correctly, or fakes them; whether the check gate catches a faked sky.
- **Run place:** the chat workspace (cloud).

## Sources
- Post: https://x.com/RyanSael/status/2115438976203153742 (caption only)
- The Light Bucket: https://sael.net/light-bucket/ · sael.net: https://sael.net/
- d3-celestial: https://github.com/ofrohn/d3-celestial
- Yale Bright Star Catalog: http://tdc-www.harvard.edu/catalogs/bsc5.html · NASA documentation: https://heasarc.gsfc.nasa.gov/W3Browse/star-catalog/bsc5p.html
- three.js releases: https://github.com/mrdoob/three.js/releases
- Outside builds: https://dev.to/yusufktkoglu/how-i-built-a-3d-space-simulator-in-one-day-with-claude-threejs-shaders-42b · https://filwd.substack.com/p/teaching-data-visualization-with-f5e
- agent-library: `lab/reports/kids-3d-explainer-page-sael-format.md`, `lab/shelf/sael-explainer-format.md`, `skills/explainer-maker/SKILL.md`, `lab/speed-run.md` · cbrain `docs/advisor/stack-briefing.md`
