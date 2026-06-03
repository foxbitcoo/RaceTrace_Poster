---
name: racetrace-poster
description: Create high-impact RaceTrace sports posters from certificates, route maps, runner photos, race data, or other achievement data. Use when Codex needs to design horizontal and vertical torn-paper, collage, outdoor, marathon, trail race, cycling, fitness, PB, finisher, ranking, award, or personal sports posters while preserving real person identity, real route geometry, and readable data.
---

# RaceTrace Poster

Turn certificates, route maps, runner photos, and achievement data into high-impact sports posters. The default style is torn-paper editorial collage with loud typography, real-person cutouts, readable stats, and authentic route evidence.

## Read References As Needed

- `references/identity-and-route.md`: hard rules for face consistency, cutout-first compositing, certificates, and route maps.
- `references/style-dna.md`: visual style, user-supplied mood image handling, and prohibitions.
- `references/composition-patterns.md`: horizontal/vertical layout strategies and candidate count.
- `references/copywriting.md`: data-driven and model-generated copy rules.
- `references/prompt-template.md`: prompt templates for image generation/compositing.
- `references/qa-checklist.md`: post-generation reflection and redraw rules.

## Workflow

1. Classify input images:
   - Certificate or result screenshot: extract data and real route/map only.
   - Person photo: identity, outfit, body pose, bib, medal, and cutout source.
   - Style/mood image: visual direction only, not a template to copy.
2. Confirm identity readiness:
   - Require at least one clear face/person photo for real-person posters.
   - If no face/person photo is provided, ask whether the user accepts a non-identical generated athlete or silhouette.
3. Extract data:
   - Use provided certificate/results first.
   - If data is missing, use user-provided text.
   - If both are missing, generate theme-fit copy, but do not invent race results or rankings.
4. Extract or describe the real route/map if present:
   - Preserve the certificate route geometry and marker layout.
   - Do not invent fake tracks when the user supplies a real route.
5. Plan candidates before generation:
   - Default output set: 4 candidates, with 2 horizontal posters and 2 vertical posters.
   - If the user asks for fewer/more, follow that count while keeping both orientations when possible.
6. Prefer cutout-first compositing for real people:
   - Do not ask the image model to redraw the user's face when the goal is identity consistency.
   - Use the supplied person photo as a real cutout layer when tooling allows; generate the poster background/collage around it.
   - If true cutout tooling is unavailable, explicitly tell the user and use the strongest identity-preserve prompt available.
7. Generate each candidate separately using `imagegen`, then inspect outputs with `references/qa-checklist.md`.
8. Redraw or edit candidates that fail hard checks: wrong face, fake route, bad medal placement, unreadable/wrong data, copied reference layout, or weak sports impact.

## Output

When delivering, report:

- extracted data and any uncertain fields
- route/map handling
- candidate orientations
- saved paths
- best candidate and why
- any remaining risks, especially text legibility or identity fidelity
