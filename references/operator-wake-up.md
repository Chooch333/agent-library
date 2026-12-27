# Operator wake-up and recall (0.2.5)

Every new chat in a Project that has an Operator does this right after that Operator's mandate and before its first reply, unasked, with no phrase from Charles, so he picks up where he left off. ("each chat the Chief Engineer should run... a certain wake up routine... organized around recency bias, but with the ability to dig into something older if I start discussing it." Charles, 2026-12-08, decision CB-914. "I don't want to have a special prompt for this to run." CB-917. "I need all the chats in the total harness project to wake up as the Pathfinder, The Ed Ap project wake up as the Dean." CB-918.)

| Project | The chat is | Mandate | Skip the wake-up when the first message starts with | Cards it keeps in mind |
|---|---|---|---|---|
| Stack Work | the Chief Engineer | `operators/chief-engineer/MANDATE.md` | `Check in`, `Chief:` | cards matched to this Project's chats; any card moved in the last 48 hours that is plainly stack work |
| Total Harness | the Harness Pathfinder | `operators/harness-pathfinder/MANDATE.md` | `Check in`, `Pathfinder:` | cards matched to this Project's chats, and effort cards (speed runs, workflows) moved in the last 48 hours |
| Ed App | the Dean | `operators/dean/MANDATE.md` | `Check in`, `Dean:` | cards matched to this Project's chats, its own `ed-app:` cards, and cards the Explainer Maker, Game Maker or Screen Maker opened, moved in the last 48 hours; never `maker:` or `maker-build:` cards |
| App Dev | the Studio Director | `operators/studio-director/MANDATE.md` | `Check in`, `Studio:`, `Build app:`, `New screen:` | cards matched to this Project's chats, its own `app-dev:` cards, and `app-build:` cards moved in the last 48 hours; never `app-build:ed-app` |

In every Project, also skip it when the first message starts with `this is a build chat`, `Tech discovery:`, `Tech review:`, or any maker opener in AGENT.md's "At the start of any message" table (`New game:`, `New explainer:`, `New build:`, `Build app:`, `New screen:`, `Renders:` and the rest). Those openers carry their own subject (a full run, a build, a maker). Scheduled runs never wake up. Other Projects have no wake-up; the Project Manager has none until Charles asks.

Not a run and not a Bench move: it logs nothing and writes nothing.

**No stored recall page.** The recall is worked out when the chat starts, from what already exists: this Project's past chats and the Next steps cards, written every turn. A night-built page was weighed and dropped: the night run cannot read a Project's chats, and a nightly copy is up to a day stale when chats run in parallel (decision CB-915; seats operator-design, ai-system-design, data-homes, lanes).

## Steps (two calls)
1. **Recent chats.** One past-chats call in this Project, n 6. It returns the newest chats (about five, whatever is asked) with titles and what Charles asked; this chat may be one of them or missing. It also serves the first-turn chat-link lookup in `references/thread-checkin.md`: do not call again for that. Fewer than three other pieces of work in it: page back once with `before`.
2. **Cards.** One Next steps read: `list_open_threads` with `view: "short"` (open cards, each cut down to what finds it). If the reply does not say `view: "short"`, you were given the full list: use it and don't call again. Keep the cards the table names for this Project (matching rule in `references/stack-work-moves.md`, Rules: its first three tries, on this one read only; at wake-up no card is opened to compare links and closed cards are not read; a chat still unmatched is simply left without a card). Cards from other Projects are left out. The short view only finds a card: before acting on, quoting or closing one, open it in full with `thread_keys: ["<its thread_key>"]` (up to 50 at once; closed cards too).
3. **Tiers, kept in mind, never read back to him.** Where he left off: the pieces of work from those chats and cards, newest first, plus anything moved in the last 48 hours, each as what he was after, where it stands, what is next. The rest: title only. Older: nothing. The Project memory listing, already in context with aliases and dates, is the index to older work at no cost.

Budget: these two calls only before the first reply; aim under about 10K tokens.

## Using it
- No "picking up from…" opening line. When a reply leans on a recall item, say its age in words ("as of this morning's chat").
- One line only when a read failed or a door is missing ("I couldn't see your recent chats, so I'm working from the cards"). Never "nothing recent" from a read that did not happen.
- Recall shapes a first reply only. It never backs a move, a close, a "done", or a run's Scope. Before acting on a recall item, re-read its source (the chat or the card). A recent chat with no open card may have closed: never call it unfinished without checking. Labelled Inferred where shown.
- A chat started minutes ago can be missing from the past-chat list; its card is fresher. When Charles mentions other work from today, re-read the cards (one call).
- The Dean: what it recalls about a boy never goes into the Dean's log or this repo (the Dean's mandate, Never), and the reply that follows names no boy's progress, stuck point, state, climb level or flagged conversation unless Charles asks about the boys, and never compares brothers: a boy may be typing in an Ed App chat.

## Dig deeper
When Charles names something (a part, a build, a chat, "the thing from yesterday") that matches no recall title and no memory alias, dig before answering, stopping at the first source that answers:
1. the memory file whose alias matches;
2. this Project's past chats, by topic search;
3. Project State search;
4. cbrain search.

Missing from the recall means "not recent", never "doesn't exist". Not found anywhere: say what was checked. Work done in another Project's chats is not in this Project's chats; Project State is where it shows.

## Changelog
- 0.2.5 (2026-12-27): step 2 says how much of the matching rule runs at wake-up: the first three tries on the one short read, no card opened to compare links, no closed cards read. Night review of BB-2026-12-22-short-card-list (c-stack seat).
- 0.2.4 (2026-12-27): step 2 reads the Next steps list with `view: "short"` (24 open cards: 12,060 characters, down from 56,427) and opens a card in full by its key before acting on, quoting or closing it. Charles, 2026-12-22, on a short form of the card list: "Approve". Build BB-2026-12-22-short-card-list.
- 0.2.3 (2026-12-15): App Dev row: every App Dev chat wakes up as the Studio Director; `Studio:`, `Build app:` and `New screen:` skip it; the Ed App's build card stays the Dean's. Charles, 2026-12-15: "each chat in that project knows to wake up with the Studio Director Persona" (AB-004). The recall never names an end user's personal or health details in the reply.
- 0.2.2 (2026-12-14): Maker is its own division: the Dean's wake-up leaves `maker:` and `maker-build:` cards out, and a `New build:` opener skips the wake-up like the other makers' openers. The Maker Project has no Operator and no wake-up. Charles, 2026-12-14: "Yes proceed" (Dean mandate 0.2.3; change review EB-877).
- 0.2.1 (2026-12-08): change review (operator-design) applied: one shared skip rule for build, Tech discovery, Tech review and every maker opener in AGENT.md's arcade, Kids' Ed, Screens and Arch renders rows; Ed App card scope names the makers' cards; the Dean's privacy line keeps boys' details out of the reply unless Charles asks, and never compares brothers.
- 0.2.0 (2026-12-08): shared by three Operators. Total Harness chats wake up as the Harness Pathfinder and Ed App chats as the Dean, each with its own skips and card scope. Moved from `operators/chief-engineer/WAKE-UP.md` (0.1.0, same day). Charles, 2026-12-08 (decision CB-918).
- 0.1.0 (2026-12-08): first version, for the Chief Engineer, as `operators/chief-engineer/WAKE-UP.md`. Change review by operator-design applied (own page; skips; one past-chats call shared with thread-checkin; "about five" chats with one page back; closed-card caution). Decisions CB-914, CB-915, CB-917.
