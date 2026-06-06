# Prompt Templates

## Candidate Planning

Before image generation, produce a short plan:

```text
Data locked:
- event:
- sport:
- city/location:
- people mode: single / double / group / team
- name:
- bib:
- distance/category:
- time:
- rankings:
- evidence manifest:
- evidence confidence:

Candidates:
1. horizontal dossier spread
2. horizontal action banner
3. vertical explosive cover
4. vertical low-angle/social cover
```

## Evidence Manifest To Prompt

Sport-specific files are used only to fill this compact manifest. Do not paste long sport rules into the final prompt.

```text
sport:
event_context:
personal_result_source:
locked_personal_data:
evidence_asset_type:
evidence_source:
evidence_visual:
must_display:
must_not_invent:
uncertain_fields:
```

In the final prompt, this manifest becomes one physical poster object: route card, station strip, lane/split ticket, court-score scrap, PR ticket, or movement checklist. It must support the torn-paper poster; it must not become a clean dashboard/table.

## Identity-Stable Strategy

Use this decision before each candidate:

```text
identity_source:
- chosen image:
- single / group:
- face clarity: high / medium / low
- source pose:
- must preserve:
- identity risk:
generation_mode:
- visual direction draft / identity-preserve edit / final data correction
```

Rules:

- For final deliverables, do not rely on a newly generated face.
- If the image model produces a great poster but the face drifts, keep the poster direction and run an identity-preserve edit/cutout integration pass.
- If a real cutout is available, generate or edit the collage around the cutout. Keep the face pixels visually unchanged.
- If only prompt-level identity preservation is available, mark identity risk and do not call the result final until the user accepts the face.

## Generation Mode Contract

Use these labels honestly:

- `imagegen direction`: an AI-generated visual draft for poster energy.
- `identity-preserve edit`: a selected visual direction repaired with the real person/group cutout.
- `local data correction`: small text/data patches after identity and style pass.
- `layout draft`: local script/PIL composition, contact sheet, data board, or prompt diagnostic.

Only `imagegen direction` plus an identity pass, or `identity-preserve edit`, can become final candidates. A `layout draft` must not be called a generated poster set, best pick, safe pick, or final RaceTrace candidate.

## Base Image Prompt

Use one prompt per candidate. Replace bracketed fields.

```text
Use case: compositing / identity-preserve / ads-marketing
Asset type: [horizontal 16:9 / vertical 4:5] RaceTrace achievement poster

Input images:
- Certificate/result image: use only for exact personal data and authentic evidence assets. Do not copy the certificate style.
- Person/group photo: use as real identity and cutout source. Preserve every intended face and body; do not redraw faces.
- Optional user-supplied mood/style image: use only for energy, texture, camera angle, and typography density. Do not copy text, brands, subjects, or layout.

Primary request:
Create a high-impact sports achievement poster in stable RaceTrace style: brutal torn-paper editorial collage, loud oversized typography, real person cutout, readable stats, and one authentic sport evidence asset.

Identity invariant:
Use the supplied person as a real photo cutout layer or identity-preserved edit source. Preserve face shape, eyes, brows, nose, mouth, skin tone, hair/cap, body build, outfit, bib, and medal placement. Do not beautify, slim, age, face-swap, or redraw the person. Build the torn-paper collage around the person; do not generate a new athlete who merely resembles them.

Group identity invariant:
If the source image contains a doubles pair, relay team, podium group, or multiple intended subjects, use them as a real group cutout layer or identity-preserved edit source. Preserve the exact intended people count, every visible face, outfit, pose, contact, spacing, and relative position. Do not add people, remove people, swap faces, or turn the group into one generated hero athlete.

Group cutout invariant:
Preserve the people, not the source frame. Remove or hide the original rectangular photo boundary and unrelated background unless the user explicitly asks to keep the scene. The group should break through paper layers or sit inside a ripped paper/photo opening with foreground scraps crossing the edge. Do not place the whole source image as a neat framed event photo.

Torn-paper invariant:
The result must feel like a torn-paper poster, not a clean sports dashboard. Build the composition from layered ripped paper sheets, crooked labels, tape, stamps, newsprint scraps, rough shadows, and torn photo windows. The person/group must break through or be embedded into these paper layers. Do not use a plain black background with neat cards and one rectangular photo.

Data:
"[event_name]"
"[sport_type]"
"[city_or_venue]"
"[people_mode]"
"[person_name]"
"[bib_number]"
"[category_or_distance]"
"[finish_time]"
"总排名 [overall_rank]"
"性别排名 [gender_rank]"
"实际距离 [actual_distance]"
"累计爬升 [elevation_gain]"
"累计下降 [elevation_descent]"
"[date]"

Evidence asset:
"[compact_evidence_manifest]"
Display it as one major physical torn-paper evidence object, not a UI widget or tiny decoration. If it is a route, preserve the real geometry. If it is not a route, do not invent a GPS track. If it is HYROX or station-based fitness evidence, replace the route card with a large race station evidence band or ticket strip.

City/event context:
Use verified city, venue, terrain, or landmark cues only: [city_context]. Keep them secondary to person, result, and evidence asset.

Style:
Torn paper, old newspaper, race certificate scraps, evidence card, bib sticker, finisher stamp, barcode, safety pins, tape, mud splashes, halftone dots, risograph grain, photocopy texture, rough paper fibers. High contrast black/off-white/race red with [accent colors].
Make torn paper the dominant material language: large ripped slabs, overlapping paper depth, tape, shadows, distressed ink, rough cutout rims, and foreground scraps.

Composition:
[candidate-specific layout: dossier spread / action banner / explosive cover / low-angle hero]. Keep the face unobstructed. Make [dominant anchor] the first visual read. Put data on readable torn labels. Put the sport evidence asset where the old route/map card would go. Keep the poster loud, flamboyant, collectible, and sports-driven.
For group photos, avoid a distant framed-event-photo look. Use a group cutout or a ripped photo window that overlaps titles/data/evidence; if the group is too small or too distant, crop tighter or report that the source is weak.

For HYROX or station sequence evidence:
No GPS route. Build a major bottom or side evidence band reading like race-day proof: 8 RUNS / 8 WORKOUTS, station names, key splits if provided, timing-chip/barcode/stamp details. Make HYROX, city/year, finish time, team/name, bib, and rank the largest hierarchy. Do not turn stations into a clean web table.

Text hierarchy:
Largest: [event_name] and [finish_time].
Medium: [person_name], [bib_number], key rankings.
Small but legible: distance/elevation/date.

Avoid:
Fake route maps, fake sport-specific evidence, wrong numbers, wrong name, sponsor logos, copied reference text, floating medal, different face, missing teammate, extra generated teammate, clean certificate layout, PPT infographic, clean dashboard layout, clean UI tables, large rectangular photo frame, pasted full result screenshot, thin decorative-only torn borders, unreadable microtext, watermark.
```

## Visual Direction Draft Prompt

Use this when exploring upper-bound poster impact. A direction draft is not final until identity passes.

```text
Create a high-impact RaceTrace sports achievement poster direction. Prioritize cover-level drama: huge subject presence, oversized finish time, brutal torn-paper collage, strong contrast, physical race evidence, stamps, barcode, tape, and paper depth. Use the supplied person/group photo as the identity and pose reference, but do not finalize the face if exact preservation is not possible in this pass. Avoid dashboard, UI table, framed screenshot, distant athletes, and generic sports illustration.
```

## Final Identity Repair Prompt

Use this after choosing a strong visual draft whose face/person is not exact enough:

```text
Edit the chosen poster direction by replacing the generated athlete area with the supplied real person/group cutout. Keep the source face pixels, body, outfit, bib, pose, contact, and spacing visually unchanged. Preserve the poster's torn-paper typography, evidence strips, data labels, color, and energy. Blend only the edges: torn paper rim, shadow, grain, foreground scraps, tape overlap, and photocopy texture. Do not repaint faces. Do not alter body shape. Do not add or remove people.
```

## Locked Data Correction Prompt

Use only after identity and visual impact pass:

```text
Correct only the locked text/data fields: [fields]. Keep the existing poster composition, paper texture, person/group cutout, color, shadows, and typography energy. Use small local replacements that look like printed paper labels, stamps, stickers, or tape. Do not cover large areas with flat blocks. Do not redesign the poster.
```

## Cutout Integration Prompt

Use when editing/compositing around a real person cutout:

```text
Edit the poster by integrating the supplied person cutout. Keep the person pixels, face, body, outfit, bib, and medal visually unchanged. Add torn paper rim, paper shadow, photocopy grain, and foreground scraps around the cutout so it feels embedded in the collage. Do not repaint the face. Do not change the body shape.
```

For doubles/team/group cutouts:

```text
Edit the poster by integrating the supplied group cutout. Keep every intended person's pixels, face, body, outfit, contact/spacing, and pose visually unchanged. Add torn paper rim, shared shadow, photocopy grain, and foreground scraps around the group so it feels embedded in the collage. Do not repaint faces. Do not change body shapes. Do not add or remove people.
```
