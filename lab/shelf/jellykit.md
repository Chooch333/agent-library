---
tool: Jellykit
does: "Free website of about 540 small file tools (PDF, image, data, text, design, media, privacy) that run inside the browser tab, with no sign-up and no upload"
verdict: shelf
verdict_note: "duplicates what Claude does in code; a hand tool with no API"
come_back_when: "A file must be cleaned on a person's own device before it reaches a chat or the watched inbox (redact, strip location data, shrink); then a network-watched test run showing nothing leaves the tab. Same wait as the PdfCraft and PhotoCraft rows: a file job Claude's code cannot or should not do"
blocks: [8]
brief: jellykit
report: private-file-chores-jellykit
reviewed: 2026-12-08
draft: false
gives: [redacted PDFs, photos with location data removed, converted and compressed images and PDFs, trimmed audio and video clips, a machine-readable list of tool pages]
needs_beside: [a modern browser, a person to drop the file and click]
waits_on: [a job where a file must not leave the device]
stack_parts: [chats, family-players, family-arcade, kids-ed, s06, b08]
reusable_idea: "Do private file chores in page code on the device (WebAssembly, no upload), and publish an llms.txt list so an assistant can route a person to the exact tool page"
could_unlock: "Afterward a person could clean a file on the device it lives on before only the cleaned copy reaches a chat or the watched inbox, and family players could prepare their own game sounds and images by hand [chats, gmail-in, family-players, family-arcade, kids-ed, s06]"
inferred: [verdict, verdict_note, come_back_when, blocks, gives, needs_beside, waits_on, stack_parts, reusable_idea, could_unlock]
---
## Verdict history
- 2026-12-08 · Shelf (duplicates what Claude does in code; a hand tool with no API) · Tested: site unreachable from the cloud; baseline redaction and location strip in Claude's own code, offline (private-file-chores-jellykit report)
- 2026-12-05 · Shelf · Discovery, unattended (jellykit)
