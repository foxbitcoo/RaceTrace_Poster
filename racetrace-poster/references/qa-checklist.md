# QA Checklist

Run this after every generated candidate.

## Hard Pass Items

- Face matches the uploaded person photo.
- Person is not redrawn into a generic athlete.
- Medal/bib placement is physically plausible and matches references.
- Race data is accurate.
- The real route map shape is preserved when route data is supplied.
- Poster has both sports impact and data readability.
- No sponsor logos or fake brands are introduced.
- The image is either horizontal or vertical as planned.

## Failure Signals

Redraw or edit if:

- Face drift is obvious.
- Route is fake or generic.
- Certificate style is copied too literally.
- Data labels are wrong or unreadable.
- Chinese text is badly misspelled.
- Medal floats, appears in the wrong place, or becomes a random sticker.
- Poster is too clean, corporate, or PPT-like.
- Poster copies a style reference's layout or slogan.
- The person is hidden so much that identity is lost.

## Iteration Rules

- Wrong face: use a real cutout or stronger identity-preserve edit; do not keep regenerating from imagination.
- Wrong route: trace/simplify the certificate route; reduce route detail if needed, but keep geometry.
- Wrong text: reduce text count and keep only essential data cards.
- Weak impact: increase scale, diagonal tension, torn edges, contrast, and oversized type.
- Too cluttered: remove decorative scraps, keep person + time/rank + route + 3-5 stats.

## Delivery Choice

Recommend the best 1-2 candidates:

- Best identity fidelity
- Best data readability
- Best route accuracy
- Strongest sports poster impact

Tell the user which candidate should be refined further.
