# Decisions Index

Append-only. **One ROW per locked decision** — when, what, why (including what
was rejected), and a pointer to where the argument lives in full. When a decision
locks, add a row; when one is superseded, strike it (`~~...~~`) or mark it
`SUPERSEDED <date>` in place and add the successor — don't delete history.

**What a row owes you:**

1. ⚠️ **EVERY ROW CARRIES A POINTER TO A DOC** — not only to code. Code moves;
   the argument has to live somewhere prose can hold it.
   `scripts/check_doc_citations.py` checks that every pointer resolves.
2. **The row is a self-contained summary** and may paraphrase the argument.
3. **The pointer is the authority.** When a row and its target disagree, the
   target wins and the row gets fixed.
4. **A row names the test that protects it**, or carries `[unverifiable]`.
   `scripts/check_decisions_log.py` enforces this on the merge gate (and that a
   superseded row is marked where it stands).

| When | Decision | Full reasoning |
|------|----------|----------------|
| 2026-12-08 | SUPERSEDED 2026-12-18 (study unit widened to a slice; the fiscal deferral carries over). Scope is one Edmonton edge area, not the whole city; the fiscal cost of its growth is deferred to a later collaboration with `edmonton-tax-viz` rather than built here. Rejected: citywide coverage. [unverifiable] | `docs/SCOPE.md` |
| 2026-12-18 | AMENDED 2026-12-25 (one citywide view allowed; the rest stands). Study unit is one contiguous, edge-anchored slice of whole current neighbourhoods along one corridor or district, with greenfield and infill as two tracks on one time axis; this supersedes the 2026-12-08 row's "one edge area". Citywide stays rejected, and the fiscal cost of growth stays deferred to `edmonton-tax-viz`. Rejected: a single edge area (no edge-vs-infill contrast, little history), a ring (cuts across plan and annexation geography). [unverifiable] until the area list exists (T-6) | `docs/AREA_SELECTION.md` §1 |
| 2026-12-18 | Area selection criteria: hard filters H1 whole neighbourhoods, H2 active edge growth, H3 growth before 2009 reconstructable, H4 boundary and annexation events documented; weights W1 relevant now 15, W2 depth of history 15, W3 residential mix 15, W4 edge-vs-infill contrast 15, W5 data density 15, W6 fiscal answerability 10, W7 datable events 10, W8 not a one-off 5. W6 scores data readiness only and computes no costs. Rejected: fiscal answerability as a hard filter (would let the deferred fiscal work drive the choice). [unverifiable] until selection is computed (T-6) | `docs/AREA_SELECTION.md` §2 |
| 2026-12-25 | One citywide exception: a pace timeline (land newly built on per decade, plus annexations) is the opening view; it amends the 2026-12-18 row that kept citywide out. It needs no slice, so it can be built first, and it informs the slice choice. The detailed study stays limited to one slice, and other citywide layers stay out. Rejected: waiting for the slice; widening the whole study to the city. [unverifiable] scope choice | `docs/SPEC_pace_timeline.md` §1 |
