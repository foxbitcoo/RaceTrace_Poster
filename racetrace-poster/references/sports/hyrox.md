# HYROX Evidence

Use for HYROX singles, doubles, relay, mixed doubles, and functional fitness race posters.

HYROX must still look like RaceTrace: brutal torn-paper achievement poster first, sport evidence second. Do not let HYROX data turn the image into a clean fitness dashboard.

## Evidence To Extract

- event city, year/date, venue if present
- division/category: Open, Pro, Doubles, Mixed Doubles, Relay, age group
- team name and athlete names
- finish time
- category/overall/age-group rank, percentile, result level
- station splits if present

## Online Lookup

Search exact combinations:

- `HYROX [city] [year] [division] results`
- `HYROX [city] [year] course stations`
- official HYROX event/result pages

Verify current station order from official HYROX sources when exact station order matters.

## Poster Evidence

HYROX usually has no GPS route. Replace route evidence with:

- station sequence strip
- `8 RUNS / 8 WORKOUTS` race evidence bar
- finish screen/time card
- division ticket
- gym floor/stadium backdrop texture
- timing-chip/barcode labels

Station icons may represent SkiErg, sled push, sled pull, burpee broad jumps, rowing, farmers carry, sandbag lunges, wall balls, and finish, but verify order if the user needs exact official order.

## Evidence Manifest Guidance

Summarize HYROX into a compact manifest before final prompting:

```text
sport: HYROX
event_context: [city/year/division]
personal_result_source: [uploaded result screenshot/certificate/user text]
locked_personal_data: finish time, team/name, bib, division, ranks, station splits
evidence_asset_type: HYROX station sequence strip / 8 RUNS + 8 WORKOUTS evidence band
evidence_visual: ripped bottom/side station tape with tiny workout icons, barcode, timing-chip label, finisher stamp
must_display: HYROX, city/year, finish time, team/name, bib, division/rank, 6-8 station labels if legible
must_not_invent: fake route map, fake station order, fake split values, fake sponsor logos
```

## Visual Contract

- The station strip is the HYROX equivalent of a trail route map. Make it a major physical poster object, not a footer afterthought.
- Use torn tickets, black paper, hot pink/yellow/lime tape, photocopy grain, barcode slips, and finisher stamps.
- Keep `HYROX`, city/year, finish time, team/name, bib, and ranks in the largest hierarchy.
- For doubles, the paired athletes should be a real cutout with both faces preserved and the original rectangular source photo removed or hidden.
- If result screenshots are provided, use them as data sources only. Do not paste the full screenshot or webpage table into the poster.
- If station splits are too dense for the target size, keep the eight station names/icons and only the most important split values.

## Stable HYROX Workflow

1. Lock the result data from the screenshot/text.
2. Generate 2-4 visual direction drafts for poster impact: huge `HYROX`, huge finish time, real pair as hero, brutal paper, station evidence strip.
3. Pick only directions with strong poster energy and repairable identity.
4. Repair the athlete pair with the real group cutout before text polishing.
5. Correct locked fields locally or with small label edits: time, Bib, team/name, ranks, age group, run total, Roxzone, station labels.

Do not start from a clean scripted scorecard. Script/local tools are for correction and finishing, not for deciding the poster's visual energy.

## Do Not

- invent a GPS route
- make the station strip tiny or decorative; it is the HYROX equivalent of a route map
- replace team/photo identity with generated athletes
- turn the poster into a clean fitness dashboard
- make a station table that looks like a website, spreadsheet, or app UI
- paste a whole result screenshot or finish photo as a framed rectangular panel
- shrink the real athletes into a distant documentary event photo
