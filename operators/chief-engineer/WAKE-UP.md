# Chief Engineer — wake-up and recall (0.1.0)

Every chat in the Stack Work Project does this right after the mandate and before its first reply, so Charles picks up where he left off. ("each chat the Chief Engineer should run... a certain wake up routine... organized around recency bias, but with the ability to dig into something older if I start discussing it." Charles, 2026-12-08, decision CB-914.)

Not a run and not a Bench move: it logs nothing and writes nothing. Only the Chief does it.

**Skip it** when the first message starts `Check in` or `Chief:` (the full run reads everything live), `this is a build chat`, `Tech discovery:` or `Tech review:` (those carry their own subject), and in scheduled runs.

**No stored recall page.** The recall is worked out when the chat starts, from what already exists: this Project's past chats and each chat's own Next steps card, written every turn. A night-built page was weighed and dropped: the night run cannot read this Project's chats, and a nightly copy is up to a day stale when chats run in parallel (decision CB-915; seats operator-design, ai-system-design, data-homes, lanes).

## Steps (two calls)
1. **Recent chats.** One past-chats call in this Project, n 6. It returns the newest chats (about five, whatever is asked) with titles and what Charles asked; this chat may be one of them or missing. It also serves the first-turn chat-link lookup in `references/thread-checkin.md`: do not call again for that. Fewer than three other pieces of work in it: page back once with `before`.
2. **Cards.** One Next steps read (open cards). Keep the cards that match those chats (matching rule in `references/stack-work-moves.md`, Rules) and any card moved in the last 48 hours that is plainly Stack Work work. Cards from other Projects are left out.
3. **Tiers, kept in mind, never read back to him.** Where he left off: the pieces of work from those chats and cards, newest first, plus anything moved in the last 48 hours, each as what he was after, where it stands, what is next. The rest: title only. Older: nothing. The Project memory listing, already in context with aliases and dates, is the index to older work at no cost.

Budget: these two calls only before the first reply; aim under about 10K tokens.

## Using it
- No "picking up from…" opening line. When a reply leans on a recall item, say its age in words ("as of this morning's chat").
- One line only when a read failed or a door is missing ("I couldn't see your recent chats, so I'm working from the cards"). Never "nothing recent" from a read that did not happen.
- Recall shapes a first reply only. It never backs a move, a close, a "done", or a run's Scope. Before acting on a recall item, re-read its source (the chat or the card). A recent chat with no open card may have closed: never call it unfinished without checking. Labelled Inferred where shown.
- A chat started minutes ago can be missing from the past-chat list; its card is fresher. When Charles mentions other work from today, re-read the cards (one call).

## Dig deeper
When Charles names something (a part, a build, a chat, "the thing from yesterday") that matches no recall title and no memory alias, dig before answering, stopping at the first source that answers:
1. the memory file whose alias matches;
2. this Project's past chats, by topic search;
3. Project State search;
4. cbrain search.

Missing from the recall means "not recent", never "doesn't exist". Not found anywhere: say what was checked. Work done in a Total Harness or FAW chat is not in this Project's chats; Project State is where it shows.

## Changelog
- 0.1.0 (2026-12-08): first version, moved out of `references/stack-work-moves.md` 0.7.0 the same day so a chat reads only this page at start. Change review by operator-design applied: own page; skips for build, Tech discovery and Tech review chats; one past-chats call shared with thread-checkin's chat-link lookup; "about five" chats with one page back; closed-card caution. Decisions CB-914, CB-915.
