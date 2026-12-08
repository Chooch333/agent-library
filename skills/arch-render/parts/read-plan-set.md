# Part: read-plan-set (slot 1 Brief in)

**Proof:** proven on one generated, clean set (Build 33) and the Build 35 takeoff run; not yet on a real public set.

Part of `skills/arch-render` (slot 1). A pointer: the method lives in `skills/arch-massing` (its takeoff reader).

## What it's for
Reads a plan-set PDF into a takeoff: every size and finish, each with the sheet it came from or "assumed". The takeoff feeds `model-from-drawings` (slot 2).

## Use it when
A plan-set PDF comes in for a new building. A plan set comes in as a standard PDF; the run never requires a DXF or any special file prep from Charles.

## What you need to have
- A vector PDF of the set (one floor plan per level, an exterior elevation, a building section; a finish schedule if there is one).
- `skills/arch-massing` and `Chooch333/arch-renders` `pipeline/pascal/takeoff.schema.json`.
- The sheets stay where they came from (Drive or the job's `cad/` record); never commit client sheets to agent-library.

## Time and cost
$0. Minutes per set for the takeoff plus a checker round (*Inferred*; Build 33's generated sample took one round).

## How to run it
Follow `skills/arch-massing` "Default reader: the takeoff": write `takeoff.json` (every number `{v, src}`), have a fresh checker agent grade it against the sheets (at most two fix rounds), and use the tracer (PDF and DXF routes) as backup for a dimension the checker can't settle. Scanned sets stop at gate 1 ("scanned — needs vector PDF/DXF/IFC or a tracing pass").

## Checks and what goes wrong
arch-massing's self-checks (overall size within 2%, loops close, openings inside hosts, side view against the elevation). Limits: orthogonal walls, single-swing doors, simple windows, flat roof. A DWG of the same building is read with `read-dwg`, not converted.

## What the first plaza job taught
Not used on that job (an existing site, no plan set). *Inferred · untested* for a real set.
