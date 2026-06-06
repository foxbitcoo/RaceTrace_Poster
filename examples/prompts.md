# Prompt Examples

## Plan Before Generation

```text
Use $racetrace-poster. Do not generate images yet.
Read my result screenshot and athlete photos, then output:
1. locked result data
2. sport evidence manifest
3. identity risk assessment
4. 2 horizontal + 2 vertical poster directions
5. generation prompts for each direction
```

## Generate Four Candidates

```text
Use $racetrace-poster to create a high-impact sports poster from my certificate and athlete photos.
Generate 4 candidates: 2 horizontal and 2 vertical.
Use the certificate/result screenshot for exact data and authentic evidence only.
Use my athlete photo as a real cutout or identity-preserve edit source.
Final candidates must come from image generation or identity-preserve edits, not a clean Python/PIL scorecard.
```

## HYROX Doubles

```text
Use $racetrace-poster for a HYROX doubles finisher poster.
Use my result screenshot for exact finish time, Bib, ranks, age group, Run Total, Roxzone, and station splits.
HYROX has no GPS route; replace the route card with a physical station evidence strip:
8 RUNS / 8 WORKOUTS, SkiErg, Sled Push, Sled Pull, Burpee Broad Jump, Row, Farmers Carry, Sandbag Lunges, Wall Balls.
The two athletes must remain the same people as the uploaded photo. If a visual draft has face drift, repair it with the real group cutout before data correction.
```

## Keep A Strong Reference But Do Not Copy It

```text
Use $racetrace-poster.
This reference image has the right impact and composition energy, but do not copy its text, brand, or layout.
Use my result data, authentic evidence asset, and uploaded person photo to make new horizontal and vertical variants.
Treat the reference as mood only.
```

## Report A Bad Output

```text
Use $racetrace-poster. Report to Issue:
The poster became a clean dashboard/scorecard and the face drifted away from the uploaded athlete photo.
Expected: brutal torn-paper RaceTrace poster, identity-preserve cutout/edit, and locked data corrected after visual quality passes.
```
