# Area selection: the study unit and the criteria

How the study area is chosen. The decisions are in `docs/DECISIONS.md` (rows
dated 2026-12-18), and this file holds their full reasoning. The evidence is
round 1 of the research rounds: `/home/opc/research/edmonton-sprawl/area_criteria_reply_2026-12-14.md`
and its verification file beside it. Which slice wins is not decided here;
round 2 scores the candidates (T-1).

## 1. The study unit: one edge-anchored slice

The study area is **one contiguous slice of whole current neighbourhoods,
anchored at the city edge and running inward along one corridor or district**.
Citywide coverage stays out of scope (`docs/SCOPE.md`), except for the pace
timeline (`docs/SPEC_pace_timeline.md`).

Why a slice and not a single edge area: a slice is what makes the edge-vs-infill
comparison possible. It also lets one study have both a long history (the older,
inner end) and current relevance (the growing edge). The best prior fiscal work
rests on the same greenfield-vs-infill contrast (Ottawa/Hemson).

A slice is sound when:
- it is made of whole current neighbourhoods (H1);
- it is contiguous along one radial: an arterial, an LRT line, or one district;
- the timeline runs **two tracks on one time axis**: greenfield build-out at
  the edge, and infill change further in.

Boundary options, best first: neighbourhoods along one radial corridor; one
district plan area (15 adopted 2024, current but large); a ring (ranked last,
because rings cut across plan and annexation geography).

## 2. Hard filters (a candidate must pass all four)

| # | Filter | How it's checked |
|---|---|---|
| H1 | Built from whole current neighbourhoods | The area is a list of `neighbourhood_number` values from Neighbourhoods `65fr-66s6`, joined through tax-viz's name-correction map |
| H2 | Contains active edge growth | Building permits (2009+) adding new dwellings in the last 5 years; developing-area status in the district plan |
| H3 | Growth before 2009 can be reconstructed | Year built spread across at least 2 decades, plus aerial coverage (City Archives) |
| H4 | Boundary and annexation events are known and handled | The 1982 and 2019 annexations, boundary snapshots, the 2021/2024 plan repeals. They must be documented, not necessarily absent |

## 3. Weighted criteria (sum to 100)

| # | Criterion | Weight | Measured by |
|---|---|---|---|
| W1 | Relevant now | 15 | Council items, district plan nodes and corridors, IIMPs, LRT or transit changes |
| W2 | Depth of history | 15 | Decades with more than 5% of the current stock built (year built) |
| W3 | Full residential mix and turnover | 15 | Housing types and eras; schools, retail, parks, transit with open and close dates |
| W4 | Edge-to-infill contrast | 15 | Both new-subdivision permits and infill permits (garden suites, semis, demolitions) |
| W5 | Data density above the floor | 15 | Permit counts, development permits (2015+), census tracts aligned to neighbourhoods |
| W6 | Fiscal answerability | 10 | The rubric in §4 |
| W7 | Datable events | 10 | Annexations, school or LRT openings, plan adoptions |
| W8 | Not a one-off | 5 | Excludes singular projects such as a redeveloped airport site |

## 4. W6 fiscal answerability scores data readiness only

W6 asks whether `edmonton-tax-viz` could later trace the area's fiscal effect.
It computes no costs or revenues, so the fiscal clause in `docs/SCOPE.md` still
holds. It is weighted, not a hard filter, so the deferred fiscal work can break
ties without driving the choice.

Each item is scored 0–2, the total is out of 10, and it is scaled to the weight:
1. **Revenue traceability:** assessment by property and year, tax class,
   neighbourhood, and year built to separate new stock from appreciation.
2. **An ex-ante benchmark:** an IIMP or similar study at a unit that can be
   re-observed (e.g. Decoteau ASP, the three Urban Growth Areas, Kendal NSP).
3. **Growth capital and debt traceable:** named capital profiles, IIMP capital tables.
4. **Operating phase-in datable:** service start dates for transit, fire, facilities.
5. **Developer contributions and renewal traceable:** off-site or arterial levies
   by catchment, Neighbourhood Renewal records for older parts.

Round 2 runs a sensitivity test: does the ranking change at W6 = 0 or 20?

## 5. Rules the timeline inherits

- Values before 2009 come from year built and are flagged as such: demolished
  buildings are invisible to it (survivorship).
- Annexations (1982-01-01, 2019-01-01) are shown as dated events; county data
  from before an annexation is not spliced in.
- Plan polygons (ASP/NSP, partly repealed 2021 and 2024) are kept as historical
  layers; analysis runs by neighbourhood.

Guards for these rules come when the area list and the data exist (T-6).
