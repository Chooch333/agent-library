# Part: option-folders (slot 3 Options)

**Proof:** proven on the first plaza job as one branch per option (four options); the folder layout on one live branch is new from 2026-12-08 and untested.

Part of `skills/arch-render` (slot 3).

## What it's for
Keeps design options apart and comparable: each starts from the locked base, changes only its own design, and is rendered from the same shared views.

## Use it when
Charles wants design options on a locked base (slot 2 done). Skip this slot when there are no options.

## What you need to have
- The locked base (`<slug>/base-vN` branch and `base/` renders).
- The job's shared Camera Views (`cameras/`).
- The option's drawings if any (`read-dwg`) and Charles's description of the option.

## Time and cost
$0. One chat per option; a first pass in one to two chats on the first plaza job (*Inferred* from its notes).

## How to run it
1. One folder `options/<n>/` per option on the job's one live branch, holding its script, `OPTION.md` and `renders/`; one chat per option.
2. Rebuild from the locked base once and confirm it matches the base renders before changing anything.
3. Make the option's change in its own script. Never edit `base/`, another option, or push to a lock.
4. `OPTION.md`: what changed vs the base, every number verified or assumed, and design flags.
5. **Design problems are flagged, never fixed** (slopes, clashes, missing rails): a flag is a stop for Charles.
6. **Never repaint a skin under changed geometry:** flag the mismatch.
7. Render from the shared Camera Views (at least one shared by every option); an option may add its own views, numbered as usual (slot 4).
8. Each render sits beside its finished version in `renders/` after slot 6.

## Checks and what goes wrong
- An option changed before its rebuilt copy matched the base renders.
- An option chat quietly fixing a design problem, or touching the base or another option.
- Front-door copies drifting between branches (why options are now folders on one branch).

## What the first plaza job taught
Four options were drawn from the locked base, each on its own branch with an `OPTION.md`; one carried a design flag (a stair pier jutting into a ramp edge) that went to Charles rather than being fixed. Every option branch carried the whole job tree, client photos included, and the front-door file drifted between branches: the reason for folders on one live branch from now on.
