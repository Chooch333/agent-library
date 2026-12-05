---
title: "Private File Chores in the Browser - Jellykit"
type: discovery-brief
mode: unattended
discovered: 2026-12-05
tools: [jellykit]
brief_url: ""
draft: false
---
# Private File Chores in the Browser - Jellykit

Discovery Brief · 2026-12-05 · written unattended by the night's first look (no chat, no questions)

From a shared X post promoting jellykit.site, plus a follow-up post by the same author carrying his support and GitHub profile links. Tags: Published = from the maker's own pages or another source checked today. Assumed = our judgment. Inferred = Claude's own answer to a question it would normally ask Charles. Nothing here is tested.

**Verdict · Shelf.** Come back when: **a file has to be cleaned on a person's own device before it reaches a chat or the watched inbox (redact it, strip its location data, shrink it), and a network-watched test shows nothing leaves the tab**; the next step then is that test run. Nothing in the tech itself stops its use. But it is a hand tool for a person, and every job it does, Claude already does in code. That makes it "duplicates what we have", a Shelf with a "maybe, when…".

## What it is

- **Jellykit** is a free website holding about 540 small tools in 12 groups: images, PDF, data (CSV and JSON), developer helpers, text, design (colour, gradients, type), files (ZIP, file inspector), unit converters and calculators, business papers (invoice, receipt, packing slip), social-media image sizes and character counts, audio and video (trim, crop, compress, frames, video to GIF, screen and webcam recorder), and privacy (password makers, text and PDF redaction, photo location-data removal). (Published: jellykit.site, llms.txt)
- **"Runs in your browser"** means the file is opened by the page and worked on by code running in that browser tab (JavaScript, WebAssembly, Canvas and Web Workers, the browser's own background threads). The result is saved through the normal download. The maker states there are no server routes, no accounts, no cloud AI and no third-party trackers, and that the tools work offline after the first visit. (Published: Privacy Center)
- **What it stores:** favourites, recent file names and thumbnails, and saved projects, kept in the browser's own storage on that device only. It counts page visits with a self-hosted, open-source counter (Umami) that the maker says never sees files. (Published)
- **Open source and repo:** as far as can be checked, it is not open source. The maker's GitHub profile (50 public repos) has no repo matching "jelly". The site links no source code and shows no licence, and its terms page does not exist (404). The follow-up post's GitHub link is the maker's general profile, not a project repo. The page code reaches the browser and can be viewed there, but with no licence it cannot be reused. (Published for what was found; Assumed for "not open source")
- **Machine-readable list:** the site publishes `llms.txt`, a plain list of every tool with its page address and a one-line description, meant for AI assistants. (Published)

## Verdict by tool

| Tool | Verdict | Come back when |
|---|---|---|
| Jellykit | Shelf | A file must be cleaned on a person's own device before it reaches a chat or the watched inbox; then a network-watched test run |

## Where it fits

- Harness steps: s06 Make on screen. It is a set of on-screen tools, but for a person's hands, not Claude's. (Assumed)
- Blocks: b08 Screen eyes. Only if Claude ever drives web pages itself would these pages become something Claude could use. (Assumed)
- Stack parts: `chats` (where Claude already does these chores in code), `family-players` (people on phones, tablets and laptops who could use it by hand), `family-arcade` and `kids-ed` (sites whose images, icons and sound clips are small file chores of this kind). (Assumed)
- It would replace: nothing that runs today. (Assumed)

## What we could use it for

- **Now (Inferred):** nothing running needs it. A person can already use it by hand for one-off file chores, with no setup.
- **Later:** (Inferred, Tech Scout) a person could clean a file on their own phone or laptop before it goes into a chat or the watched inbox, by stripping a photo's location data, blacking out text in a PDF or shrinking a clip. Family players could also trim their own sounds and images by hand for arcade games and explainers. Both uses wait on a test showing nothing leaves the browser tab.
- **Cannot:** be driven by Claude without a screen. There is no API, command line or connector, and each tool waits for a person to drop a file and click. It cannot read scanned PDFs as text (no OCR offline), and very large files can run past the tab's memory. (Published for the limits; Assumed for "no API", from the site's own statement that it has no server routes)

**Use-case answers, Inferred** (unattended mode asks no one): (1) Who would use it: a person, by hand; Claude would at most point to the right tool page. (2) Which job: quick file chores on one's own device where the file should not leave it, such as redacting, stripping photo location data, and trimming or shrinking media. (3) Worth a test run now: no; Claude does the same jobs in code today.

## What we checked

The saved post text and its linked page. The follow-up post's saved text: the maker's support page and GitHub profile. Read today: the home page, Privacy Center, Contact, Settings, two tool pages (Merge PDF, CSV Studio), the Career category page, `llms.txt`, and a search of the maker's GitHub repos for "jelly" (none). The terms page returned 404. The maker is one developer based in Bengaluru, who funds it with a Buy Me a Coffee page and sponsor slots on the home page. No launch date or version is shown. Its counts do not agree: the home page says 2,500,000+ users and 546 tools, the maker's support page says 250k+ users, and `llms.txt` says 547 tools. Tech Scout was seated and found no combination in which Claude itself would use Jellykit, so it filled what Jellykit could unlock with hand-side uses only (cleaning a file on the device before it reaches a chat or the watched inbox, and family players preparing game assets by hand), all Inferred, and it kept the verdict at Shelf; on its advice the come-back trigger no longer includes Claude's built-in browser handing a file to a page, since a file that reaches Claude defeats the point.

## What else does this job

- **What Claude does today without it:** in the chat workspace, Claude merges, splits, redacts and converts PDFs, edits and converts images, and trims and compresses media in code, then returns the file. (Assumed)
- **Existing shelf rows:** PdfCraft and PhotoCraft, both Shelf, both "maybe, when" a job outgrows Claude's own tools.
- **Other browser-only or self-hosted tool sets, all open source:** Squoosh (image compression in the browser), CyberChef (data transforms in the browser), IT-Tools (developer helpers, can be self-hosted) and Stirling-PDF (a self-hosted PDF tool set). (Assumed; not checked today)

## What others are building with it

Not searched.

## Requirements check

- arch-renders: not this tool's job for graphics quality, the main requirement. At most it serves the hand-side touch-up and clip trimming around a finished render, which Claude already does in code. (Assumed)
- family-arcade and game-dev: not this tool's job. Sprite backgrounds, icons and sound trims are hand chores Claude already does in code during a build. (Assumed)

Serving no listed speed run is a reason for Shelf with a when, never Never.

## Risks and cover

- **"Never uploaded" is the maker's claim, and the code is closed.** Nobody can read the source to confirm it. Cover: before any private file goes through it, a test watches the tab's network traffic. (Assumed)
- **No terms of use.** There is no page granting or limiting business use. Cover: hand use for private chores only, until terms appear. (Published for the 404; Assumed for cover)
- **One-person site with sponsor slots.** Tools can change or disappear without notice, and the home page carries paid sponsor links. Cover: nothing in the stack depends on it. (Published for sponsors; Assumed for cover)
- **Counts that do not match** (users and tools across its own pages) make the site's own numbers weak evidence. (Published)

## If adopted

What gets built: nothing. At most, one line in a chat skill pointing at its `llms.txt` list, so Claude can send a person to the right local tool page when a file should not be shared. Dollars: $0. His hours: none beyond use. Proof of done: a private file is redacted on the device and only the redacted copy reaches a chat. (Assumed)

## Test run, if we do one

- The one test problem: redact a PDF and strip location data from a photo in Jellykit, with the page's network traffic watched, then repeat with the network off.
- Input: a harmless sample PDF with a fake name and phone number, and a phone photo with location data.
- Variants worth comparing: Jellykit, against Claude's own code in the chat workspace, against an open-source browser tool (Squoosh for images, Stirling-PDF for redaction).
- Questions only a test can settle: does any file content leave the tab; is redacted text truly gone from the saved PDF; does it work offline as stated; can Claude's built-in browser hand a file to a tool page at all.
- Run place: the chat workspace (a headless browser there can load the pages and log network requests).

## Sources

- The shared X post and its linked page, saved by the Post Reader
- The follow-up X post and its linked support and GitHub profile pages, saved by the Post Reader
- jellykit.site — read 2026-12-05
- jellykit.site/privacy — read 2026-12-05
- jellykit.site/contact — read 2026-12-05
- jellykit.site/settings — read 2026-12-05
- jellykit.site/career — read 2026-12-05
- jellykit.site/tools/pdf-merge — read 2026-12-05
- jellykit.site/tools/csv-studio — read 2026-12-05
- jellykit.site/llms.txt — read 2026-12-05
- jellykit.site/terms — 404, 2026-12-05
- github.com/AbhinavXJ (repositories matching "jelly": none) — read 2026-12-05
