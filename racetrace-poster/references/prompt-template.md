# Prompt Templates

## Candidate Planning

Before image generation, produce a short plan:

```text
Data locked:
- event:
- name:
- bib:
- distance/category:
- time:
- rankings:
- route description:

Candidates:
1. horizontal dossier spread
2. horizontal action banner
3. vertical explosive cover
4. vertical low-angle/social cover
```

## Base Image Prompt

Use one prompt per candidate. Replace bracketed fields.

```text
Use case: compositing / identity-preserve / ads-marketing
Asset type: [horizontal 16:9 / vertical 4:5] RaceTrace achievement poster

Input images:
- Certificate/result image: use only for exact data and real route map. Do not copy the certificate style.
- Person photo: use as real identity and cutout source. Preserve face and body; do not redraw the face.
- Optional user-supplied mood/style image: use only for energy, texture, camera angle, and typography density. Do not copy text, brands, subjects, or layout.

Primary request:
Create a high-impact sports achievement poster in RaceTrace style: torn-paper editorial collage, loud typography, real person cutout, readable stats, authentic route evidence.

Identity invariant:
Use the supplied person as a real photo cutout layer. Preserve face shape, eyes, brows, nose, mouth, skin tone, body build, outfit, bib, and medal placement. Do not beautify, slim, age, face-swap, or redraw the person.

Data:
"[event_name]"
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

Route:
Use the real route from the certificate: [route_shape_description]. Display it as a torn map card or route strip. Do not invent or alter the route geometry.

Style:
Torn paper, old newspaper, race certificate scraps, route map card, bib sticker, finisher stamp, barcode, safety pins, tape, mud splashes, halftone dots, risograph grain, photocopy texture, rough paper fibers. High contrast black/off-white/race red with [accent colors].

Composition:
[candidate-specific layout: dossier spread / action banner / explosive cover / low-angle hero]. Keep the face unobstructed. Make [dominant anchor] the first visual read. Put data on readable torn labels. Keep the poster loud, flamboyant, collectible, and sports-driven.

Text hierarchy:
Largest: [event_name] and [finish_time].
Medium: [person_name], [bib_number], key rankings.
Small but legible: distance/elevation/date.

Avoid:
Fake route maps, wrong numbers, wrong name, sponsor logos, copied reference text, floating medal, different face, clean certificate layout, PPT infographic, unreadable microtext, watermark.
```

## Cutout Integration Prompt

Use when editing/compositing around a real person cutout:

```text
Edit the poster by integrating the supplied person cutout. Keep the person pixels, face, body, outfit, bib, and medal unchanged. Add torn paper rim, paper shadow, photocopy grain, and foreground scraps around the cutout so it feels embedded in the collage. Do not repaint the face. Do not change the body shape.
```
