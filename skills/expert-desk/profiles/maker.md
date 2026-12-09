---
name: maker
captains_default: [maker, learning-design, product-design]
craft_by_mode:
  A: none
  A.1: risks-only, for each craft on the whole index whose call_when matches the work, within max_seats (crafts under a carried captain first); full when the run says `craft: full`
  implementation: full
optional_seats:
  premortem: when a fork is low-confidence and expensive to reverse
max_seats: 6
---
Seated when the work is a physical build for the maker lab or a later maker domain:
picking or scoping it, its parts, its guide, or an add-on to it.

**Done means:** ~ the guide was made first, every part was checked as available, the
shopping list is real parts he ordered, the build sits inside his shop rules, and
Charles called it working.

**Severity**
- *blocks the goal*: ~ a step outside his written shop rules; money spent without his
  okay; a wrong wiring or wrong fact shown to a boy; moving on with doubt on a part.
- *improves the plan*: ~ takes a friction step or busy work out of a build; gets the
  parts ordered earlier; moves an extra that carries execution risk to an optional add-on.
- *noted*: everything else.

~ marks lines Claude drafted for this card on 2026-12-09; Charles has not reviewed them yet.
