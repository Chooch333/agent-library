---
name: post-reader
version: 0.6.3
status: active
triggers: ["Post Reader run"]
owner: Charles
updated: 2026-12-26
source: BB-2026-10-28-social-post-share (Build 60)
requires: [references/charter.md, references/project-state.md]
wiring:
  runs: on-its-own
  starts: "step 1 of the once-a-day 9 am \"World Graph Reader\" scheduled task (Indianapolis)"
  runs_in: claude-cloud
  reads: [yt-relay-posts]
  writes: [world-graph-article-queue, yt-relay-posts, project-state]
  stack: []
  origin: yours
  label: Post Reader
---

# Post Reader

## What
Once a day, as step 1 of the "World Graph Reader" task, read the X
posts, Instagram posts and GitHub repos Charles shared from his phone
(yt-relay posts/*.json, status pending), send each one where the first
word of his steer says (the table in yt-relay posts/README.md), save it
as an article the Collector already knows how to read unless that table
says not to, and mark the rest as waiting for a first look (the night
run's First look step takes it from there; no chat from Charles). Runs on Charles's Claude plan. Reads pages
with TinyFish fetch_content only (free per page) — never TinyFish
Agent, Browser or Research (metered), never the API key.

## Job boundary
- Writes only: yt-relay posts/<key>.json (status and the fields below),
  world-graph data/articles/<article_id>.md and data/queue/<article_id>.json,
  one Project State run note, and the note a first-word row names. No
  Next steps card.
- Never extracts facts (the Collector does), never writes to the graph,
  never touches queue/ (YouTube) or channels.json.
- Never opens a shared repo through the GitHub connector, only its public
  page: the connector can open private repos, and lab briefs are public.
- Never writes a steer into agent-library (public). yt-relay and
  world-graph are private; the steer may live there.

## Each run, in order
Read `references/charter.md` before the first step.

1. LIST yt-relay posts/*.json with status "pending", oldest
   requested_at first. Cap 10 per run. None is a legal, boring run —
   go to step 2h. Read yt-relay posts/README.md: the field reference, and
   "First words (the one list)", the only place the first words are kept.
   If that table can't be read, leave every post pending, say so in the
   run note and go to step 2h.
2. For each post ("post" means a shared repo too):
   0. First word, before anything is opened or written. Match the steer's
      first word against the table by its matching rule, and keep the row
      for this post: it says which note to file, `rd` and `rd_reason`,
      and whether an article is saved. A row that says no article: do not
      fetch the link, skip a to f, file the row's note as step f.1 says,
      then set the post's `rd` and `rd_reason` and flip it to "done" with
      done_at only (no article_id, title, media or pre_read), commit and
      read back. Write no data/articles/ or data/queue/ file for it, not
      even with status "saved": the nightly export copies saved articles
      into cbrain (EB-358).
   a. Fetch the canonical url with TinyFish fetch_content (format
      markdown, image_links true, page_metadata true, links true,
      per_url_timeout_ms 60000).
   b. Usable means you got the author, the date and the post's own
      text or caption. The author can come from the page title
      ("Ryan Sael on X", "Buildpcb on Instagram") or the og/twitter
      metadata when the `author` field is empty; the date from
      `published_date` or article:published_time. A sign-in wall,
      "post unavailable", or only site chrome is not usable: bump
      attempts, keep pending, and mark failed with failure_reason after
      the 3rd unusable try. On that 3rd try, if the post's step 0 row
      names a note, file it first (f.1, saying the link could not be
      read), then mark failed; if the note can't be filed, leave the
      post pending and attempts at 2. Never guess past an unreadable post.
      A repo (platform "github"): fetch the canonical url and
      <url>/releases, with fetch_content only. Usable means the README's
      own text was read; no releases is fine. The author is the owner. The
      date is the newest release's (GitHub leaves the year off a date in
      the current year), or requested_at when there is none. A
      404 page, a sign-in page or a file list with no README is not
      usable, and counts the same way.
   c. Links: from the post's own text only (not replies, not
      "more posts", not comments), fetch up to 3 linked pages that are
      not x.com, twitter.com, instagram.com or sign-in pages. X shows
      links as t.co short links in the metadata and as the real address
      in the post text (e.g. sael.net/light-bucket) — fetch the real
      address. Keep each page's title, url and main text (cut each at
      3,000 words). A repo: only its home page or docs, as named in the
      README, up to 3; never badges or other github.com pages.
   d. media: "video" when the page shows a video or reel preview
      (amplify_video_thumb in an image link, og:video, "reel" in the
      canonical link or "Instagram reel" in the twitter title), "image"
      for photos, "none" otherwise. A repo is "none".
   e. article_id = first 12 hex characters of SHA-256 of the canonical
      url (same rule as world-graph pipeline/article_store.py
      compute_article_id). If data/queue/<article_id>.json already
      exists, skip writing (never overwrite) and go to f.
      Write data/articles/<article_id>.md with YAML frontmatter:
      article_id, source ("X post", "Instagram post" or "GitHub repo"), title
      ("<author> on X: <first 80 characters of the text>" or
      "<author> on Instagram: <first 80 characters of the caption>" or
      "<owner>/<repo> on GitHub: <first 80 characters of its one-line
      description>"),
      url (canonical), published, fetched_at, word_count, text_source
      "post_fetch", kind "post", platform, media, and guidance when the
      post entry has one. Body: the post text; then, for a video, one
      line: "This post has a video. Only its caption and preview image
      were read, not what is said or shown in it."; then one section per
      linked page ("Linked page: <title> (<url>)" + its text). A repo's
      body: the README text, then "Releases" with the newest five
      releases' notes, cut at 3,000 words.
      Then write data/queue/<article_id>.json in feed_queue.py's
      write_pending shape (keys sorted, 2-space indent): article_id,
      url, title, source_name (the same "X post" / "Instagram post" /
      "GitHub repo" — not a followed feed name, so the Stack screen's quiet-feed check
      never lists it), published, guidance ("" when none), status
      "pending", loaded false, requested_at, done_at null, loaded_at
      null. Read both back.
   f. Pre-read and first look. Write pre_read on every post that
      reaches this step:
      {shows: 2-3 plain sentences on what the post shows or claims,
      subject: the one tool, product or technique the post shows off
      or sells, or null, tech: [named tools, models, libraries,
      products], links: [the linked pages' urls], media}. Plain words.
      From the fetched text only. Hashtag-only names, passing
      ingredients and things already in the stack stay in `tech`, never
      `subject`. Then set `rd`, testing in this order:
      1. First word (v0.6.0). The post's row from step 0, if it has one,
         wins over everything below, an opt-out included. Do what the row
         says, in this order: file the note it names (add_note, exactly
         the tags and project in the row, the content the README's "The
         notes" gives, source "post-reader"); then set `vet`, `rd` and
         `rd_reason` to the row's values. First look for a note already
         filed for this post (find_by_tags on the row's project and tags,
         match_mode all, limit 200, its text naming the post file) and don't file a second. If the
         note can't be filed, leave the post pending for the next run, do
         not count it as an attempt, and say so in the run note. A post
         marked failed after its 3rd unusable read still gets its row's
         note, saying the link could not be read, so the pile hears of it.
      2. Opt-out. A steer that says he wants no tech review ("no
         tech review", "not tech", "skip R&D", or words to that effect)
         sets rd "dropped" with rd_reason "your note", whatever the
         subject and even if the same steer also asks for R&D. A steer
         unclear on this counts as an opt-out. The post is still saved
         as an article as above; it never gets a first look. The phrase
         switches off the automatic first look only, not the separate
         hands-on Tech review.
      3. Otherwise rd "waiting", every shared post, whatever the
         subject (null included: the first look finds the tech in the
         article, or drops it with rd_reason "no tech in it"). Charles,
         2026-12-08, "I want everything I sent in from X.com or YouTube or Instagram to go through a review" (TH-692).
      The night run's First look step (skills/night-run) takes waiting
      posts from there.
   g. Last, after any note is filed: flip the post entry to
      status "done" with article_id, title, media, done_at. Commit, read back.
   h. Vetting (v0.5.0). After all posts in this run, fetch
      skills/claim-vetter/SKILL.md from this repo and follow it for
      posts with `vet` "waiting" (this run's and any left from earlier
      runs, oldest first, up to its limit). It writes to the cbrain
      Supabase project (lpeswznkxzeeyiqaewma) with the Supabase
      connector. If the skill or the Supabase connector is missing,
      leave `vet` "waiting" and say so in the run note.
3. If the run is short on time, stop after the post in hand.
3b. Sites the nightly Action could not read (v0.2.0). Read world-graph
   data/feed_pages.json. For each entry with needs_tinyfish true:
   a. Fetch its url with TinyFish fetch_content (format markdown). No
      metered TinyFish tool, ever. Blocked or only site chrome: set
      last_result to what you saw, keep needs_tinyfish true, go on.
   b. Hash the main text as pipeline/feed_pages.py text_hash does: sha256
      of the text with every run of whitespace collapsed to one space.
      Same as the entry's hash: nothing to save.
   c. Changed: url = <page url>#v-<first 12 of the hash>, article_id from
      that url. Write data/articles/<article_id>.md (frontmatter article_id,
      source = the feed name, title "<name>: page updated <date>", url,
      published and fetched_at now, word_count, text_source "tinyfish_fetch",
      kind "page", page_url, page_hash) and data/queue/<article_id>.json in
      write_pending shape. Status "pending", or "saved" when the source has
      experts and is not on the Stack Advisor list (feeds.json).
   d. Update the entry: hash, last_saved, last_result "ok_tinyfish". Leave
      needs_tinyfish true; the nightly Action clears it when it can read
      the page itself. Commit, read back.
3c. Feed items the nightly Action could not fetch (v0.2.1). OpenAI's site
   refuses GitHub's machines (HTTP 403), but fetch_content reads it. Read
   world-graph data/feed_holds.json. For up to 10 held items, oldest
   `first_held` first (the ones nearest their age limit):
   a. Skip one whose data/queue/<article_id>.json already exists, or whose
      reason is extraction_cut_mark_missing (its heading setting needs a
      fix). Neither counts toward the 10.
   b. Find the hold's `source` by name in world-graph feeds.json. Fetch the
      url with TinyFish fetch_content. When that source has `cut_at`, keep
      only the page above the heading with exactly that text: other entries
      follow it. That heading missing, or there twice: leave the item, never
      save the whole page. Then under the source's `min_words` (100 when it
      sets none), or only site chrome: leave it. The nightly run keeps
      retrying what you leave and marks it failed when its hold runs out
      (world-graph `pipeline/feed_health.py`).
   c. Write data/articles/<article_id>.md (article_id from the hold;
      frontmatter article_id, source, title, url, published, fetched_at,
      word_count, text_source "tinyfish_fetch", and the source's `guidance`
      when it has one) and data/queue/<article_id>.json in write_pending
      shape, status "pending", with the same `guidance`. For a `cut_at`
      source, `published` is the date the page shows above the title, else
      the hold's. Read both back. Never edit data/feed_holds.json: the next
      nightly run sees the queue entry, marks the url seen and ends the
      hold.
4. No card and no email, ever. (The R&D inbox card is gone since
   0.3.0: the night's First look takes waiting posts by itself.)
5. One Project State note on world-graph (add_note, tag post-reader).
   First line plain English, e.g. "Read 3 shared posts, 1 switched off
   by your note (2 waiting for a first look); 0 failed." — always
   "N shared posts, M switched off by your note", and when any post
   was vetted, "K vetted (V verified, M misleading, F false, U
   unsupported or unverifiable)", and when a first word sent any
   elsewhere, "J sent to another pile by your first word" (how many to
   each pile, no titles). For a post whose row saves no article, give
   the count only: no path, link or steer wording, here or in a commit
   message. Then counts and the paths written.

## Progress tracking
None. This skill finishes in one run and opens no card.

## Setup
Step 1 of the scheduled task "World Graph Reader", once a day at 9 am
Indianapolis time (there is no separate "Post Reader" task). The task's
prompt names this skill. Needs the TinyFish, Custom GitHub and Project
State connectors.

## Language
Plain English in the note and the pre-read. Charles is not technical.

## Changelog
- 0.6.3 (2026-12-26) — Step 3c skips a held item whose reason is `extraction_cut_mark_missing`, and neither that nor an item already queued counts toward the 10: nobody can read those pages until the source's `cut_at` in feeds.json is fixed, and they would crowd out pages this step can read. Intake seat's after-build review of BB-2026-12-22-claude-changelog-reader.
- 0.6.2 (2026-12-26) — Step 3c follows the held item's own source in feeds.json: its `cut_at` heading (only the page above it is saved), its `min_words` and its `guidance`. Before, a held Claude Changelog entry would have been saved with other entries mixed in. BB-2026-12-22-claude-changelog-reader (intake seat's item 4).
- 0.6.1 (2026-12-26) — An unreadable post's note is filed before it is marked failed; a day with no new posts, or an unreadable first-word table, still runs 2h, 3b and 3c; the run note gives only a count for a post that saves no article, and the duplicate check matches all tags, up to 200. Intake seat's after-build review of BB-2026-12-22-share-anything.
- 0.6.0 (2026-12-26) — GitHub repos and first words. New step 2.0 reads the first word of the steer against the one table in yt-relay posts/README.md before anything is opened or written, and step 2f.1 does what the row says, so the words are no longer copied here (0.5.0's own first word included). A row that saves no article never reaches world-graph or cbrain. A shared repo is read from its public README and releases with fetch_content, never the GitHub connector. The note is filed before the post is marked, and never twice. BB-2026-12-22-share-anything (CB-998 approved it; TH-692, RR-004); intake seat's path, report CB-1058.
- **0.5.1** (2026-12-22): a refused page is retried for fourteen days, as the code does, not three nights. Stack assessment, Charles's yes 2026-12-22 (CB-998).
- 0.5.0 (2026-12-14) — "Vet" steer: a steer whose first word is "Vet" sets `vet: "waiting"` and `rd: "dropped"` (`rd_reason: "sent to vetting"`), so the post waits for fact checking by skills/claim-vetter instead of a tech first look. New step 2h runs skills/claim-vetter on waiting posts each morning (Charles approved, 2026-12-14: "Turn both on"), and the run note counts verdicts. Charles, 2026-12-14: "I want claude to take the posts I send in via my phone (sim to what I do for tech info) and find a first hand report validating it or find where statistics were first reported" (decision RR-004). Applied as his stated words; no seat.
- 0.4.0 (2026-12-08) — Every shared post without an opt-out steer gets `rd: "waiting"`, not only posts with a `subject` or an R&D ask; the first look drops one with no tech in it (`rd_reason: "no tech in it"`). Charles, 2026-12-08 voice call: "I want everything I sent in from X.com or YouTube or Instagram to go through a review" (decision TH-692). Applied as his stated words; no seat.
- 0.3.0 (2026-11-30) — `pre_read` on every shared post, with a new `subject` (the one tool, product or technique the post shows off, or null). `rd: "waiting"` when the steer asks for R&D or `subject` is not null; an opt-out steer ("no tech review", "not tech", "skip R&D" or the like, unclear counts as opt-out) sets `rd: "dropped"`, `rd_reason: "your note"` first, whatever else it says. Old step 4 (the R&D inbox card) deleted: the night run's First look takes waiting posts by itself. The run note counts "N shared posts, M switched off by your note". Header, wiring and Setup now say what runs: step 1 of the once-a-day 9 am "World Graph Reader" task, not a twice-daily "Post Reader" task. Build 94 (BB-2026-11-29-first-look-runs-itself; CB-842).
- 0.2.2 (2026-11-20) — Every run reads `references/charter.md` before the first step (CB-613). Build 87 (BB-2026-11-19-stop-false-asks).
- 0.2.1 (2026-11-04) — Step 3c: reads feed items held in data/feed_holds.json with fetch_content, because OpenAI's pages answer the nightly Action with HTTP 403. Per BB-2026-11-03-feed-channel-fix (Build 66).
- 0.2.0 (2026-11-04) — Step 3b: reads feed-less sites marked needs_tinyfish with fetch_content (free per page) and writes the article and state back. Per BB-2026-11-03-feed-channel-fix (Build 66).
- 0.1.0 (2026-10-28) — Initial draft. Per BB-2026-10-28-social-post-share (Build 60). Adjusted from the brief's draft only where the first live read showed it: author from the page title when the author field is empty (Instagram), t.co vs real link on X, reel detection from the canonical/twitter title, queue source_name kept off the followed-feed list.
