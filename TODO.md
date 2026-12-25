# TODO

The source of truth for what's left. Read first every session; update in place.

**Format contract** (`tools/todo_archive.py` depends on it): top-level items are
`- [ ]` / `- [x]` lines directly under `## Open work`; `###` sub-headings may
group them; closed items are moved to `docs/TODO_archive.md` by the tool, which
leaves a one-line stub under `## Done`. An open item can be stale — reproduce the
symptom and re-measure the stated cause before acting on it.

**Item IDs** (`tools/todo_ids.py`, checked by `tests/test_todo_ids.py`): each
item line starts `- [ ] **T-12. Title.**`. An ID is never reused or renumbered,
and the `## Done` stub keeps it. `python tools/todo_ids.py --next` gives the next
free one; `--assign` numbers items that have none (the check is off until a repo's
first ID). Sub-steps are cited as
"T-12 step 3". `Owner runs:` lines take no ID.

**By-hand actions** only the owner can do (a command a session's permissions
block, a settings change) go under `### Waiting on the owner`, the last group in
`## Open work`, one line each, so they can be collated across repos with
`grep -n '^- \[ \] \*\*Owner runs:'` (anchored, so this example doesn't match):
``- [ ] **Owner runs:** `<command or action>` — why · confirm: `<check>` · urgency · since YYYY-MM-DD``
The SessionStart hook lists the open ones; run each `confirm:` check and tick
the lines that pass.

## Open work

- [ ] **T-9. Build the citywide pace timeline.** The opening view: land newly built on per decade, with annexations. Doesn't depend on T-1. Plan: `docs/SPEC_pace_timeline.md`. Next: the owner approves the plan and settles its §7 choices, then step 1 (fetch).
- [ ] **T-1. Choose the slice and its neighbourhoods.** The study unit is one edge-anchored slice of whole neighbourhoods, and the criteria are locked (`docs/AREA_SELECTION.md`). Round 2 prompt is ready to send (`/home/opc/research/edmonton-sprawl/area_candidates_prompt_2026-12-18.md`): tax-viz's four slices, contiguous lists and a connector rule, W6 sensitivity at 0 and 20. Next: the owner sends it; verify and file the reply. Done when `CLAUDE.md` §Project names the slice and `data/DATA.md` records its neighbourhood list and boundary source.
- [ ] **T-2. Fiscal collaboration with `edmonton-tax-viz` (long-term).** What the area's growth costs the city, using that project's revenue-per-acre numbers rather than a rebuild here. Not started; message the `edmonton-tax-viz` session when the timeline is far enough along.
- [ ] **T-4. Look for historical neighbourhood boundaries.** `65fr-66s6` holds current shapes only (0 rows with an end date, checked 2026-12-14). Round 1 cites 2016 and 2021 census-day snapshots and a "Neighbourhood Boundaries : 2019" region; check whether they exist and differ from today's shapes (feeds H4).
- [ ] **T-5. Decide whether the 2024/2025 assessment gap matters here.** tax-viz measured 131 accounts missing in 2024 and 2025, and a mis-captured 2025 roll (`~/edmonton-tax-viz/docs/SPEC_temporal.md` §0.4). Count rows per year inside the chosen slice and say whether a growth timeline can bridge it.
- [ ] **T-6. Guard the selection once the area list exists.** Tests for: area IDs are a subset of current neighbourhoods; the slice is contiguous; at least one neighbourhood has new-subdivision permits and one has infill permits; weights sum to 100; no cost or revenue dollar fields in selection outputs. Then replace `[unverifiable]` on the 2026-12-18 `docs/DECISIONS.md` rows with the test names.
- [ ] **T-7. Source dated events for the timeline (W7).** School and LRT opening dates (EPSB/ECSD, ETS), annexation dates, plan adoptions and repeals; and an inventory of aerial photo coverage (City Archives 1924–1997) for H3. Round 2 may answer part of this.
- [ ] **T-8. Find the fiscal benchmarks for W6.** Whether a 2026 Decoteau/Kettle Lakes IIMP exists (search `civic-docs-index` titles first), and whether off-site levy and Neighbourhood Renewal data exist by catchment. Round 2 asks too; verify what it returns.

### Waiting on the owner

## Done

Closed items moved out of `## Open work` live in **`docs/TODO_archive.md`** — one line each below, reasoning there.

- [x] **T-3. Check that each candidate slice is contiguous.** — DONE 2026-12-18 · `docs/TODO_archive.md`
