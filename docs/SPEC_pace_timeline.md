# SPEC: the citywide pace timeline

**Status: PROPOSED 2026-12-25.** The scope exception is decided
(`docs/DECISIONS.md`, 2026-12-25). Nothing is built; §7 lists what the owner
still has to choose. Every figure here is from a scratch prototype and is not
for publication.

## 1. What it is

The opening view: a map of Edmonton that fills in decade by decade, with one
chart of land newly built on per decade and the annexations marked as events.
It answers "how fast did the city spread, and when?" The slice study
(`docs/AREA_SELECTION.md`) then answers "how, in one place?"

**The exception is this one view.** Citywide permits, plans, housing mix, infill
and costs stay out of scope. A citywide layer beyond §2 needs its own decision.

It doesn't wait for the slice (T-1), and it can inform that choice by showing
when each part of the city filled in.

## 2. Sources

| Source | Use | Checked 2026-12-25 |
|---|---|---|
| Property Info `dkk9-cj3x` | `year_built`, `zoning`, coordinates | 439,622 rows in the copy `edmonton-tax-viz` downloaded 2026-09-03; 20,287 have no year |
| Boundary (Annexation) History `c2wd-nyfn` | City limits by date | 36 records, 1892 to 2019, with polygons |
| Corporate Boundary `a62q-eaea` | Today's limits, as a check | 782.1 km² (EPSG:3400) |
| Growth Monitoring Reports `k8bn-rfq9` | Possible outside check on recent years | Listed; contents not opened |

Two traps in the annexation data:
- **Three records are separations** (1922 twice, 1951; 1.8 km² together) with
  positive areas. Summing `area_km2` adds land that left the city.
- **The records don't cover today's city.** 11.7 km² inside the corporate
  boundary is in no annexation polygon. Find out where before drawing limits.

## 3. The measure

**Land newly built on:** divide the city into a square grid in EPSG:3400. A cell
counts from the year its third-oldest surviving building went up. Pace is the
area of cells that start counting in each decade.

Alternatives considered:
- **Counting buildings or accounts:** measures construction, not spread. Condo
  units and infill inflate it.
- **Summing `lot_size` by year built:** a rebuilt house moves its old lot into a
  recent decade, and one large industrial lot swamps a subdivision.
- **Median year built by neighbourhood:** one date per neighbourhood hides
  build-out that took 20 years.

### How far the result depends on the method

New km² per decade, prototype. "All" is every property with a year; "Res" is
residential zoning by prefix match.

| Decade | All, 250 m | All, 500 m | Res, 250 m | Res, 500 m |
|---|---|---|---|---|
| 1940s | 18 | 24 | 18 | 24 |
| 1950s | 46 | 48 | 45 | 44 |
| 1960s | 34 | 42 | 29 | 35 |
| 1970s | 61 | 96 | 50 | 73 |
| 1980s | 35 | 47 | 27 | 33 |
| 1990s | 34 | 38 | 24 | 26 |
| 2000s | 50 | 63 | 40 | 48 |
| 2010s | 53 | 68 | 46 | 58 |
| 2020s (partial) | 21 | 22 | 18 | 19 |

- **Holds in all four columns:** surges in the 1950s, the 1970s and from 2000,
  with slower decades in the 1960s and the 1980s and 1990s.
- **Doesn't hold:** the size of the 1970s peak. For residential land at 250 m,
  the 1950s, 1970s and 2010s are within 5 km² of each other. Don't publish "the
  1970s were the fastest" without the range.

## 4. Limits the page must state

- `year_built` belongs to the building standing now. A demolished or replaced
  building is invisible, so older areas look younger. This is the survivorship
  rule in `docs/AREA_SELECTION.md` §5; using the third-oldest building softens
  it but doesn't remove it. Figures before 1950 are the weakest.
- It covers land with buildings. Roads, parks and serviced empty lots mostly
  don't count.
- Buildings on land annexed later carry their true year, so a cell can fill in
  before the city reached it. Show it that way; don't clip to the limits of the time.
- Edmonton only. Growth in the surrounding municipalities is absent, so this is
  not the region's pace.
- The 2020s are partial. Never draw them as a finished decade.

## 5. Build steps

1. **Fetch** (`src/`): the three datasets, with row counts checked against the
   server and vintages recorded in `data/DATA.md`. Download our own copy instead
   of reading `edmonton-tax-viz`'s ignored `data/raw/`.
2. **Compute** (`src/`): cells with their start year, the per-decade table, and
   the city limits at each annexation. Report properties dropped for having no
   year or no coordinates.
3. **Check** against something independent: city limits against the corporate
   boundary, and recent decades against the Growth Monitoring Reports if they
   carry a comparable figure. Compare a few areas with aerial photos (T-7).
4. **Page:** the map with a decade slider and play button, and the pace chart
   beside it showing the range from §3.

Each step is its own PR. Steps 1 and 2 are new modules, so the owner approves
this plan first.

## 6. Guards

- The count of downloaded rows equals the server's count.
- Built-up area never shrinks from one decade to the next, and the decades sum
  to the total.
- The three separations are subtracted: the test fails if their sign is dropped.
- City limits today match the corporate boundary within a stated tolerance.
- The per-decade table is computed at more than one cell size, and the page
  reads its range from there.

## 7. Open choices for the owner

1. **Headline measure.** Recommended: residential land at 250 m, because it
   moves least with the method and is what most people mean by sprawl. All land
   would be a toggle.
2. **Time step.** Recommended: decades in the chart, single years on the map
   slider.
3. **Map library.** Recommended: MapLibre with deck.gl, which `edmonton-tax-viz`
   already uses.
