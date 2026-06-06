# QA Checklist

Run this after every generated candidate.

## Hard Pass Items

- Generation mode is honest: final candidates came from `imagegen` or identity-preserve edit, not script-only layout.
- Face matches the uploaded person photo.
- For double/group/team posters, every intended face matches the uploaded group or individual photos.
- Person is not redrawn into a generic athlete.
- Identity quality is `pass`, not merely `repairable`.
- Group posters preserve intended people count, spacing, contact, and relative positions.
- Medal/bib placement is physically plausible and matches references.
- Race data is accurate.
- The authentic evidence asset matches the sport: real route/course for route sports, station strip for HYROX, split/lane/course evidence for swimming, score/court evidence for racket sports, movement/PR evidence for fitness.
- The real route map shape is preserved when route data is supplied.
- Online evidence is not used to overwrite personal result data unless explicitly confirmed.
- Poster has both sports impact and data readability.
- Torn-paper collage is the dominant visual language, not a thin border treatment.
- A real person/group cutout breaks through paper or is embedded into ripped paper layers.
- For group posters, the original rectangular source photo/frame/background is not the main visual unless explicitly requested.
- The sport evidence reads as physical race material, not a web/app/table UI.
- No sponsor logos or fake brands are introduced.
- The image is either horizontal or vertical as planned.

## Failure Signals

Redraw or edit if:

- Face drift is obvious.
- Face is attractive or poster-like but no longer recognizably the uploaded person.
- The output preserves clothing/pose but changes facial structure, eyes, mouth, head shape, or age.
- A teammate is missing, duplicated, invented, face-swapped, or visually turned into a different person.
- A group source photo is reduced into a single hero athlete without user approval.
- Route is fake or generic.
- A no-route sport receives a fake GPS route.
- The sport evidence asset is decorative, too tiny, or unrelated to the athlete's sport.
- City/landmark details are invented or from the wrong event location.
- Certificate style is copied too literally.
- Data labels are wrong or unreadable.
- Chinese text is badly misspelled.
- Medal floats, appears in the wrong place, or becomes a random sticker.
- Poster is too clean, corporate, or PPT-like.
- Poster looks like a black information dashboard with a framed event photo.
- Poster reads as an information dashboard before it reads as a sports achievement poster.
- A whole result screenshot, webpage table, certificate, or rectangular event photo becomes the main layout panel.
- A local script/PIL layout, contact sheet, or clean data board is presented as a finished generated poster set.
- Sport evidence appears as clean UI cards/tables instead of torn tickets, station strips, route cards, score scraps, lane cards, stamps, or barcode slips.
- Torn paper appears only as neat card edges while the overall layout stays flat and clean.
- Group/person source is distant and documentary, with no clear hero subject.
- Poster copies a style reference's layout or slogan.
- The person is hidden so much that identity is lost.

## Iteration Rules

- Wrong face: keep the best visual direction only as a draft, then use a real cutout or identity-preserve edit; do not keep regenerating from imagination.
- Wrong group identity: keep the best visual direction only as a draft, then use one real group cutout layer when possible; if using separate people, composite them explicitly and preserve each face; do not regenerate the group from imagination.
- Wrong route: trace/simplify the certificate route; reduce route detail if needed, but keep geometry.
- Wrong sport evidence: reload `sport-evidence-index.md`, then the matching sport file; replace route/card assumptions with the correct evidence type.
- Wrong text: reduce text count and keep only essential data cards.
- Weak impact: increase scale, diagonal tension, torn edges, contrast, and oversized type.
- Weak torn-paper feel: replace flat background with large ripped paper slabs, overlap cards, add tape/shadows/newsprint scraps, and make the person/group break through a paper layer.
- Framed photo look: convert the photo into a torn window or group cutout; remove or hide the original rectangular source boundary; crop tighter around the people; add foreground scraps crossing the photo edge.
- Dashboard look: return to `prompt-template.md`; keep the same data but rebuild it as ripped labels, stamps, barcode slips, and one major evidence strip.
- Too cluttered: remove decorative scraps, keep person + time/rank + sport evidence + 3-5 stats.
- Text/data wrong but style and identity pass: do local deterministic correction or a small edit patch; do not reroll the full image.
- Style strong but identity fails: do identity repair first; do not spend time correcting text on the wrong-face version.
- Script-only output: label it as `layout draft`, then either call `imagegen` for real visual directions or stop with prompts if image generation is unavailable.

## Delivery Choice

Recommend the best 1-2 candidates:

- Identity must pass before recommendation.
- Best identity fidelity
- Best data readability
- Best evidence accuracy
- Strongest sports poster impact

Tell the user which candidate should be refined further.
