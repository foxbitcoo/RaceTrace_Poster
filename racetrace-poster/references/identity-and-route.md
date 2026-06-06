# Identity And Evidence Rules

## Person Identity

Use real person photos as source identity, not as loose inspiration.

Hard rules:

- Require at least one clear face/person image before making a poster that claims to show the user.
- Preserve face shape, eyes, brows, nose, mouth, skin tone, hair/cap, body build, outfit, bib, and medal placement.
- Do not beautify, slim, age, face-swap, or redraw the person into a generic athlete.
- If the user says the prior face is wrong, prioritize cutout compositing over regenerated faces.
- If no face/photo is available, ask whether to use a silhouette or generated non-identical athlete.

Identity is a hard gate:

- A poster with strong style but a wrong face is not a final candidate.
- Do not keep rerolling full prompts hoping the face aligns. Keep the strongest poster direction, then repair identity with a real cutout or identity-preserve edit.
- If no edit/cutout path is available, label the output as a visual direction draft and ask the user before treating it as final.
- Data accuracy does not compensate for face drift on real-person posters.

## Group Identity

For doubles, relay, team, podium, doubles tennis, HYROX pairs, triathlon teams, or any poster with multiple people, preserve the group as the identity source.

Hard rules:

- Preserve the exact number of visible people from the selected source photo unless the user explicitly asks to crop some out.
- Preserve each visible face, body shape, outfit, pose, and relative position.
- Do not add extra teammates, remove people, swap faces, or turn a group into one hero athlete.
- If the uploaded group photo has multiple clear people, prefer cutting out the group together as one `group cutout` so spacing, contact, and pose stay natural.
- Preserve the people, not the source rectangle. The original rectangular photo boundary, backdrop wall, screenshot frame, or venue background is not identity and should be removed, hidden, or converted into a ripped photo opening unless the user explicitly asks to preserve it.
- A `group cutout` means the intended people only, preferably together in one layer, with off-white torn rim, shared shadow, grain, and foreground paper scraps.
- If separate individual photos are provided, ask or state that the final grouping is a composited arrangement; preserve each face separately.
- For crowded background scenes, identify the intended subjects first. If ambiguous, ask the user which people to keep.
- Before generation, judge whether the group photo is poster-worthy: intended subjects should be large enough, reasonably sharp, and visually separable from the background.
- If the only group photo is a distant venue shot, use it only for evidence/context testing; tell the user it is weak for identity-preserve social posters and recommend a closer team/photo before final generation.
- If the only available source is a full result screenshot or distant event photo, flag identity quality as weak. Do not use the screenshot/photo as the main poster frame.

Preferred method:

1. Select the clearest person photo.
2. For single-person posters, cut the person out locally or via available image-editing/background-removal tooling.
3. For multi-person posters, cut the intended people out together as one group layer when possible.
4. Generate high-impact visual directions, but treat them as drafts until identity passes.
5. Generate or edit the poster around the cutout.
6. Add torn edges, shadow, paper rim, grain, and layout integration around the cutout, not by changing the face.
7. Correct text/data locally after identity passes.

## Identity Quality Ladder

Before recommending a candidate, classify identity:

- `pass`: face/person/group is clearly the uploaded subject; source pixels or a faithful cutout/edit appear preserved.
- `repairable`: poster direction is strong, but face or body has drift; run final identity repair before delivery.
- `fail`: wrong face, missing teammate, added person, generic athlete, or source photo used only as loose inspiration; discard as a final candidate.

Only `pass` candidates can be recommended as final. `repairable` candidates may be shown as direction drafts if clearly labeled.

Prompt invariant:

```text
Use the supplied runner/person as a real photo cutout layer. Preserve the face and body exactly. Do not redraw the face. Only integrate the cutout into torn paper, shadows, paper edges, grain, labels, and poster layout.
```

Group prompt invariant:

```text
Use the supplied group photo as a real group cutout layer. Preserve every intended subject's face, body, outfit, pose, contact, spacing, and relative position. Remove or hide the original rectangular photo boundary and unrelated background. Do not add people, remove people, swap faces, or redraw any face. Only integrate the group cutout into torn paper, shadows, paper edges, grain, labels, and poster layout.
```

Repair prompt invariant:

```text
Keep the poster's successful style and layout, but replace the generated person/group with the supplied real cutout. Preserve source face pixels visually unchanged. Blend only edges, shadows, paper rim, tape overlap, grain, and foreground scraps. Do not repaint faces or alter body shapes.
```

## Certificate Data

Treat certificates and result screenshots as data sources. Extract:

- event name
- person name
- bib number
- category/distance
- finish time
- rankings
- actual distance
- elevation gain/descent
- date
- weather/location if present

If a field is unclear, ask the user or mark it uncertain. Do not invent missing race facts.

## Authentic Evidence Asset

Each sport needs one authentic evidence asset. It may be a route, track map, course profile, station strip, split chart, court score, leaderboard ticket, or movement checklist.

Hard rules:

- Preserve real evidence from uploaded files when it is clear.
- When uploaded evidence is missing or low quality, use `event-context.md` and the routed sport file to search for official/high-confidence online evidence.
- Keep personal finish data locked to the user's result/certificate source.
- Do not invent official routes, stations, scores, splits, rankings, city landmarks, or event formats.
- Evidence assets are poster material, not layout systems. Render them as physical scraps: torn tickets, route cards, timing-chip labels, barcode slips, finisher stamps, station strips, court-score paper, lane cards, or PR notes.
- Do not paste a whole results screenshot, webpage table, or full certificate as the main visual panel. Extract data/evidence, then redesign it into RaceTrace torn-paper materials.

## Route / Track Map

When a real route map is supplied, it is a hard-data asset.

Hard rules:

- Preserve the route shape from the certificate or uploaded route image.
- Preserve visible markers such as N arrow, SF, checkpoints, color diamonds, start/end icons, and their relative positions.
- Do not generate generic mountain paths, random contour lines, fake GPS tracks, or invented route geometry.
- If the real route cannot be extracted cleanly, describe it accurately and use a simplified traced version.

Before generating, write a route description like:

```text
The route map is a pale thin-line two-part irregular outline: a left rounded loop-like section with the SF marker near the left side, connected toward a larger right winding section; purple checkpoint diamonds sit along the path and a yellow checkpoint sits near the far right end; a north arrow is on the upper-left.
```

Use this route description in every prompt that displays the map.

If no real route exists for the sport, do not make one. Use the sport-specific evidence asset instead.
