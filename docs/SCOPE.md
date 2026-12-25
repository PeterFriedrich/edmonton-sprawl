# SCOPE — what this project deliberately does not do

The one hand-kept input to the Claude web brief (`scripts/make_brief.py`, setup
in `docs/CLAUDE_WEB.md`). Everything else in the brief is generated from files
the repo already maintains; this is the list an outside reviewer can't derive —
ideas that were considered and turned down, so they stop coming back as
recommendations.

One bullet each: **the thing**, then why not, and a pointer if a decision row
or doc holds the argument. A turned-down idea that has a locked decision needs
no bullet here — the brief already carries `docs/DECISIONS.md`.

## Out of scope

- **Citywide coverage, beyond the pace timeline** — one citywide view, the pace of growth by decade, is in scope as the opening view (`docs/SPEC_pace_timeline.md`). Everything else citywide is out: the project studies one edge-anchored slice of neighbourhoods (`docs/AREA_SELECTION.md`), so the timeline can go deep on it; widening to all of Edmonton is a different project.
- **Fiscal cost of the growth, as a standalone model** — what this development pattern costs the city comes in over time, built with `edmonton-tax-viz`, which owns the revenue-per-acre numbers; don't rebuild those here.
