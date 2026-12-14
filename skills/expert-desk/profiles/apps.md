---
name: apps
captains_default: [product-design, c-stack]
craft_by_mode:
  A: none
  A.1: risks-only, for each craft on the whole index whose call_when matches the work, within max_seats (crafts under a carried captain first); full when the run says `craft: full`
  implementation: full
optional_seats:
  premortem: when a fork is low-confidence and expensive to reverse
max_seats: 6
---
Seated when the work builds, changes or ships one of the websites, web apps or phone apps
Charles builds, usually as a step of App Build (`skills/app-build`): its requirements,
screens, flows, tech plan, release plan, build, testing and launch. ~ What an app teaches or
holds stays with its domain's card (the Ed App's lessons are kids-learning's; a maker lab
build is maker's); this card is for the app as a product and as software.

**Done means:** ~ a release is live where its users reach it; every acceptance check passed,
each traced back to a requirement; every screen was rendered and clicked, never judged from
code alone; what already worked still works; no end user's personal details sit in the
repo, the plan, a card or a log; the plan is current for the next release; Charles used it
and said ship.
(Draft, from App Build's finish line, works-means and rules; Charles refines on first use.)

**Severity**
- *blocks the goal*: ~ an end user's personal details written where the app's rules keep
  them out, or a private record with no real lock; a live address, page or link that worked
  and now breaks; anything paid without a money stop; a screen or release called done from
  code alone; a requirement with no acceptance check, or a screen with no requirement;
  Charles asked for something outside the stops.
- *improves the plan*: ~ removes a step or a stop Charles holds; builds a shared part
  earlier; closes a gap in the trace before the stop that would show it; moves an extra past
  the release's cut line.
- *noted*: everything else.

~ marks lines Claude drafted for this card on 2026-12-14; Charles has not reviewed them yet.
