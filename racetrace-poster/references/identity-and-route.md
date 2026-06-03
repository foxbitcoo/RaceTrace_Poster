# Identity And Route Rules

## Person Identity

Use real person photos as source identity, not as loose inspiration.

Hard rules:

- Require at least one clear face/person image before making a poster that claims to show the user.
- Preserve face shape, eyes, brows, nose, mouth, skin tone, hair/cap, body build, outfit, bib, and medal placement.
- Do not beautify, slim, age, face-swap, or redraw the person into a generic athlete.
- If the user says the prior face is wrong, prioritize cutout compositing over regenerated faces.
- If no face/photo is available, ask whether to use a silhouette or generated non-identical athlete.

Preferred method:

1. Select the clearest person photo.
2. Cut the person out locally or via available image-editing/background-removal tooling.
3. Generate or edit the poster around the cutout.
4. Add torn edges, shadow, paper rim, grain, and layout integration around the cutout, not by changing the face.

Prompt invariant:

```text
Use the supplied runner/person as a real photo cutout layer. Preserve the face and body exactly. Do not redraw the face. Only integrate the cutout into torn paper, shadows, paper edges, grain, labels, and poster layout.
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
