---
title: "Private File Chores in the Browser - Jellykit"
type: rd-report
brief: jellykit
reviewed: 2026-12-08
test_date: 2026-12-08
test_completed: 2026-12-08
status: draft
tools: [jellykit]
report_url: ""
clips: []
clips_home: "Private project files, lab-outputs/private-file-chores-jellykit/ (made-up sample PDF and photo, their cleaned copies, the baseline script and its result; not in this repo)"
draft: true
---
# Private File Chores in the Browser

## Jellykit · jellykit.site, no version shown (548 tools listed on 2026-12-08)

**Test problem:** Study whether Jellykit can be checked from this cloud workspace for its "nothing leaves your device" claim, and whether Claude's own code already does its two key private chores (redacting a PDF, stripping a photo's location data).

**Test date:** 2026-12-08

**Test completion date:** 2026-12-08

**Rev history:**

0.  **2026-12-08** First report, unattended catch-up

**Report status:** Draft

Evidence key: Tested (we ran it and measured it), Published (from the maker's own documentation), Assumed (our judgment, not yet checked).

## 01 Tech description

**Jellykit** is a free website of small file tools that run inside the browser tab: its machine-readable list (`llms.txt`) now names **548 tools** in 12 groups (Developer 91, Image 86, Utilities 79, PDF 61, Text 61, Media 40, Design 33, Data 25, Business 23, Privacy and security 20, Social media 17, File 12) (Published, read today; the brief counted 547). The maker's privacy page states that nothing is uploaded, that there are no server routes and no third-party trackers, that visits are counted with self-hosted Umami without cookies, and that the tools work offline after the first visit (Published). It shows no version, licence or source code, and its terms page still fails to load (Published / Tested: fetch failed today). One developer makes it, funded by donations and sponsor slots (Published, via the brief).

### How it runs

- **Where:** in a person's browser, on their own device (Published).
- **Subscription cost:** none. **Cost to run:** \$0 (Published).
- **How Claude controls it:** it can't: there is no API or command line, and each tool waits for a person to drop a file and click (Published / Assumed).
- **Needs:** a modern browser and a person (Published).

## 02 Findings

Jellykit could not be tested from here: this workspace's network refuses jellykit.site, and there is no browser to watch a tool page's traffic, so the claim that files never leave the tab is still the maker's word. The comparison side did run: Claude's own code, offline, redacted a made-up name and phone number from a sample PDF in **0.07 s** (gone from the text and from the file's bytes, the rest kept) and stripped location data from a made-up photo in **0.06 s** (all metadata removed), after a 9-second install of three widely used Python libraries. So for anything that reaches Claude, Jellykit adds nothing. Its only job left is the one the brief named: a person cleaning a file on their own device before it reaches a chat or inbox, which still waits on a network-watched test in a real browser. Verdict: **Shelf**, unchanged.

**0.07 s** · Claude's own code redacting a PDF, offline (Tested)

**0** · bytes of metadata left in the cleaned photo (Tested)

**0** · Jellykit pages reachable from this workspace (Tested)

### Inputs the workflow must supply

- A browser where the person's file lives, with its network log open for the check (Assumed).
- A harmless sample PDF and photo for that check (Tested: made here, kept privately).

### Harness the Total Harness project needs to build

- Nothing for Claude's own file chores: they work in code today (Tested).
- If the person-side use is wanted: one line in a chat skill pointing to the right Jellykit page, only after the network check passes (Assumed).

## 03 Experiment parameters

We tried to reach Jellykit from this workspace, re-read its list and privacy page through the fetch tool, and ran the same two private chores in Claude's own code as the baseline the brief asks to compare against.

**Test input:** a one-page PDF with a made-up name and phone number; a plain made-up photo carrying made-up GPS location data and a camera tag (Tested).

**The test:** (1) open jellykit.site from the workspace shell; (2) redact the name and number with PyMuPDF and check the saved file's text and raw bytes; (3) strip all metadata from the photo with Pillow and confirm none is left.

**Capabilities tested:** reaching the site from the cloud; Claude's own redaction and location stripping, offline.

**Capabilities not tested:**

- Jellykit's own tools and their network traffic, because this workspace's network refuses the site and no browser is installed here.
- Jellykit offline mode and large files, for the same reason.
- Squoosh or Stirling-PDF, the open-source alternatives, which were out of scope for a quick run.

**Output:** the redacted PDF, the cleaned photo, a result file.

**Settings:** PyMuPDF 2.2, Pillow 13.0.0, piexif 1.1.3, in a fresh virtual environment; true redaction (text removed, black box drawn), file saved with clean-up.

**Machines and versions:** this cloud workspace, Python 3.13 (Tested).

**What we measured:**

- **Reachability:** whether the site opens from here.
- **Redaction:** time, and whether the name and number remain in the text or the bytes.
- **Location strip:** time, and metadata bytes left.

**Side checks:** the tool count and privacy statements re-read today through the fetch tool (Published).

**Saved test files:** private project files, `lab-outputs/private-file-chores-jellykit/`: `sample.pdf`, `sample_redacted.pdf`, `photo_gps.jpg`, `photo_clean.jpg`, `baseline.py`, `baseline_result.json`.

## 04 Results by test environment

### Jellykit from the cloud workspace

jellykit.site · not run · **Verdict: Shelf**

- **Result:** refused by this workspace's network; no browser to load it in (Tested)
- **Cost:** \$0
- **Verdict note:** The network-watched test needs a real browser on a person's device or a workspace with a browser that can reach the site.

### Baseline: Claude's own code, offline (side check)

Python 3.13 · PyMuPDF · Pillow · **Verdict: not a Jellykit environment**

- **Install:** 8.9 s for the three libraries (Tested)
- **PDF redaction:** 0.066 s; name and number gone from the text and the raw file; other text kept (Tested)
- **Photo:** 0.064 s; location data present before, 0 bytes of metadata after (Tested)
- **Cost:** \$0
- **Verdict note:** Confirms the brief's "duplicates what we have" for any file that reaches Claude.

No comparison image: Jellykit's output could not be made.

## 05 Use cases

### Now

- None for Claude; its own code does these chores (Tested).

### Later

- A person cleaning a file on their own device before it reaches a chat or inbox, once the network check passes (Assumed).

### Cannot

- Be driven by Claude: no API (Published / Assumed).
- Be checked for its privacy claim from this workspace (Tested).

## 06 Requirements check

| Speed run          | Answer      | Path |
|--------------------|-------------|------|
| arch-renders       | **Not this tool's job** | Touch-up and trims are done in code (Tested for the chores here). |
| family-arcade, game-dev | **Not this tool's job** | Asset chores are done in code during a build (Assumed). |

## 07 Risks and cover

- **"Never uploaded" is unchecked and the code is closed.** Cover: no private file goes through it before a network-watched test (Assumed).
- **No terms of use.** Cover: personal hand use only (Published / Assumed).
- **One-person site with sponsors.** Cover: nothing depends on it (Assumed).

## 08 If adopted

- **What gets built:** nothing for Claude; at most one pointer line in a chat skill.
- **Dollars:** \$0.
- **Your hours:** about 10 minutes for the network-watched check in your own browser (Assumed).
- **Proof of done:** the browser's network log shows no file data leaving while a sample PDF is redacted, and the saved PDF has the text truly gone (Assumed).

------------------------------------------------------------------------

## 09 Sources

- Discovery Brief: Private File Chores in the Browser - Jellykit (jellykit), 2026-12-05.
- [jellykit.site llms.txt](https://jellykit.site/llms.txt) and [privacy page](https://jellykit.site/privacy), read 2026-12-08; terms page failed to load 2026-12-08.
- PyPI: `pymupdf`, `pillow`, `piexif`, installed 2026-12-08.
