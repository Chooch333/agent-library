---
tool: X bookmarks pull (X API)
does: "Reads your own X bookmarks through X's paid developer API so a saved post can enter an automated pipeline, such as an AI drafting a write-up and emailing it for approval"
verdict: shelf
verdict_note: "duplicates the share-sheet intake; small API cost"
come_back_when: "the share step becomes the bottleneck (saving on X easier than sharing to the relay) or shared posts get sorted into piles, and Charles says yes to about $1 a month of X API credits"
blocks: [1, 5]
brief: x-bookmarks-pull
report: saved-posts-x-bookmarks
reviewed: 2026-12-08
draft: false
gives: [a list of newly bookmarked posts, bookmark folders]
needs_beside: [an X developer account and app, a user sign-in token, prepaid X API credits with a spending cap, the existing post pipeline]
waits_on: ["price: $1/month"]
stack_parts: [yt-mobile, yt-relay, shared-posts, post-reader, collector, rd-lab, gmail-out, s01, b05]
reusable_idea: "Make the one-tap save the intake: whatever you bookmark gets drafted and lands in your inbox for approval"
could_unlock: "Afterward you could save a post on X into one of a few bookmark folders, each standing for one fixed pile, and have it reach shared-posts and the night's first look already sorted, with no share-sheet step (yt-relay, shared-posts, post-reader, rd-lab, s01), once shared posts can be sorted into piles and Charles says yes to about $1 a month of X API credits (Inferred)"
inferred: [verdict, verdict_note, come_back_when, blocks, gives, needs_beside, waits_on, stack_parts, reusable_idea, could_unlock]
---
## Verdict history
- 2026-12-08 · Shelf (price unchanged, $0.001 per bookmark read, no minimum) · Desk review, no hands-on test (saved-posts-x-bookmarks report)
- 2026-12-01 · Shelf · Discovery, unattended (x-bookmarks-pull)
