---
name: racetrace-poster
description: Create high-impact RaceTrace sports posters from certificates, result screenshots, route maps, athlete photos, race data, PBs, finisher records, rankings, and personal achievement moments across trail running, road running, cycling, triathlon, HYROX, swimming, hiking, racket sports, and fitness scenarios while preserving real person identity, authentic evidence assets, and readable data.
---

# RaceTrace Poster

Version marker: `racetrace-poster-2026-06-06-imagegen-contract`.

Turn certificates, route maps, runner photos, and achievement data into high-impact sports posters. The default style is torn-paper editorial collage with loud typography, real-person cutouts, readable stats, and authentic sport evidence.

Core architecture:

```text
stable RaceTrace visual core
+ compact sport evidence manifest
+ ruthless visual-quality gate before delivery
+ visual-first generation
+ pixel-preserve cutout/edit pass
+ local deterministic data correction
```

The final image prompt must stay anchored to the stable RaceTrace torn-paper poster. Sport-specific rules only decide which evidence asset replaces the route card; they must not rewrite the poster into a dashboard, event flyer, or framed result screenshot.

For real-person posters, identity fidelity is a gate, not a preference score. A visually strong candidate with a wrong face is not a final candidate; repair it with a real cutout/edit pass or discard it.

Visual quality is also a gate. Do not wait for the user to complain before switching into a harsher critique mode. Before delivery, assume the user's reaction will be "this is too weak / too clean / too much like a data board" and proactively fix that failure. A correct but ugly poster is a failed poster, not a safe fallback.

Generation contract:

- Final poster candidates must come from `imagegen` or an image-editing pass over a real generated/photographic poster direction.
- Local Python/PIL scripts may create data corrections, contact sheets, masks, cutouts, prompt diagnostics, or layout drafts only.
- Never present a script-first/PIL layout as "generated final candidates", "best pick", or "safe pick".
- If `imagegen` is unavailable, output prompts and a blocked note; do not substitute a clean scripted scorecard.
- When delivering results, explicitly label the generation mode: `imagegen direction`, `identity repair/edit`, `local data correction`, or `layout draft`.

## Read References As Needed

- `references/identity-and-route.md`: hard rules for face consistency, cutout-first compositing, certificates, route maps, and authentic sport evidence.
- `references/event-context.md`: event name, city, year/category, online lookup, source confidence, and conflict handling.
- `references/sport-evidence-index.md`: choose the right sport-specific evidence file; read this before loading any `references/sports/...` file.
- `references/style-dna.md`: visual style, user-supplied mood image handling, and prohibitions.
- `references/composition-patterns.md`: horizontal/vertical layout strategies and candidate count.
- `references/copywriting.md`: data-driven and model-generated copy rules.
- `references/prompt-template.md`: prompt templates for image generation/compositing.
- `references/qa-checklist.md`: post-generation reflection and redraw rules.
- Sport evidence files, loaded only after routing:
  - `references/sports/trail-running.md`
  - `references/sports/road-running.md`
  - `references/sports/cycling.md`
  - `references/sports/triathlon.md`
  - `references/sports/hyrox.md`
  - `references/sports/swimming.md`
  - `references/sports/hiking.md`
  - `references/sports/racket-sports.md`
  - `references/sports/fitness-studio.md`

## Workflow

1. Classify input images:
   - Certificate or result screenshot: extract data and real route/map only.
   - Person photo: identity, outfit, body pose, bib, medal, and cutout source.
   - Style/mood image: visual direction only, not a template to copy.
2. Confirm identity readiness:
   - Require at least one clear face/person photo for real-person posters.
   - If no face/person photo is provided, ask whether the user accepts a non-identical generated athlete or silhouette.
   - Choose the identity source before prompting: the clearest face/person photo, or the clearest group photo for doubles/team posters.
   - If the chosen identity source is weak, warn that the poster can be tested but identity-perfect output is unlikely.
3. Extract data:
   - Use provided certificate/results first.
   - If data is missing, use user-provided text.
   - If both are missing, generate theme-fit copy, but do not invent race results or rankings.
4. Build event context:
   - Extract sport type, event/activity name, city/location, year/date, category/distance/division, and organizer/source hints.
   - If event name, city, or category is missing and online evidence would improve the poster, ask for or recommend adding it.
   - When the user asks for current/online route/course/rules/landmarks, verify with web sources before using them.
5. Route to sport evidence:
   - Read `references/sport-evidence-index.md`.
   - Load only the one sport-specific file that matches the input.
   - For mixed/unclear sports, use the closest file and state uncertainty.
6. Extract or source the authentic evidence asset:
   - If a certificate/result image has a clear route, map, station chart, splits, court, or field evidence, preserve it.
   - If the uploaded evidence is missing or low quality, use event context to search for official or high-confidence online evidence.
   - Personal results remain locked to the user's certificate/result screenshot; online route/course assets must not overwrite personal finish data unless explicitly confirmed.
7. Create a compact evidence manifest:
   - Summarize the routed sport file into the fields in `references/sport-evidence-index.md`.
   - Keep it short. Do not paste full sport rules into the final image prompt.
   - Treat this manifest as the `Evidence asset` slot in `references/prompt-template.md`.
8. Plan candidates before generation:
   - Default output set: 4 candidates, with 2 horizontal posters and 2 vertical posters.
   - If the user asks for fewer/more, follow that count while keeping both orientations when possible.
   - Vary composition and energy, not locked data or identity handling.
   - Write a one-line "why this will not be boring" reason for each candidate. If a candidate's reason is mainly "data is readable", redesign it before generating.
9. Prefer cutout-first compositing for real people:
   - Do not ask the image model to redraw the user's face when the goal is identity consistency.
   - Use the supplied person photo as a real cutout layer when tooling allows; generate the poster background/collage around it.
   - If true cutout tooling is unavailable, explicitly tell the user and use the strongest identity-preserve prompt available.
10. Use visual-first, correction-second generation:
   - First ask the image model for 2-4 high-impact RaceTrace direction drafts.
   - The model may establish paper depth, typography energy, evidence placement, and overall drama.
   - It must not be trusted to finalize faces or all small text.
   - Select only drafts with strong poster impact and repairable identity/data issues.
11. Run the ruthless quality gate before any final recommendation:
   - Reject candidates that are merely clean, balanced, readable, or correct.
   - Reject candidates that could be described as a result card, scorecard, dashboard, PPT infographic, framed event photo, or tidy app/web table.
   - Reject candidates where the person/group is smaller than the data, trapped in a rectangle, or visually secondary to text cards.
   - Reject candidates without one immediate poster hook: oversized athlete/group, oversized finish time, violent torn-paper structure, dramatic evidence strip, or collectible cover energy.
   - If all candidates fail this gate, say so and regenerate instead of recommending the least bad one.
12. Assemble final prompts from `references/prompt-template.md`:
   - Stable torn-paper visual core is mandatory.
   - Insert only the compact sport evidence manifest into the evidence slot.
   - Do not let sport routing, city context, or online lookup override the RaceTrace visual core.
13. Repair identity before data polish:
   - If the best visual draft has face drift, replace or integrate the person/group using the real source cutout.
   - Do not keep rerolling a prompt that redraws the face from imagination.
   - Only after identity passes, use local deterministic tools or image editing to correct names, Bib, ranks, times, and evidence labels.
14. Generate each candidate separately using `imagegen`, then inspect outputs with `references/qa-checklist.md`.
15. Redraw or edit candidates that fail hard checks: wrong face, fake evidence asset, bad medal placement, unreadable/wrong data, copied reference layout, framed photo/dashboard look, or weak sports impact.

Local scripts are for deterministic correction, previews, contact sheets, and small repairs. Do not use a local scripted layout as the main creative solution unless the user explicitly asks for a controlled mockup. A script-first result must be labeled as a layout draft, not a final RaceTrace candidate.

## Output

When delivering, report:

- extracted data and any uncertain fields
- event context and source confidence
- route/course/evidence asset handling
- candidate orientations
- saved paths
- best candidate and why
- any remaining risks, especially text legibility or identity fidelity

## Report To Issue

If the user says `Report to Issue:` or asks to report a bad output, prepare a concise GitHub issue draft for `https://github.com/foxbitcoo/RaceTrace_Poster/issues`.

Include:

- skill name and version marker
- user request summary
- input artifact summary, without private image contents
- output summary and saved paths, if shareable
- failure description
- expected vs actual behavior
- likely failed module: identity, visual quality, evidence asset, data correction, or generation mode
- QA result and relevant failure signals

Do not upload private photos, certificates, result screenshots, personal data, or local-only artifacts to public GitHub issues unless the user explicitly confirms they are safe to share.
