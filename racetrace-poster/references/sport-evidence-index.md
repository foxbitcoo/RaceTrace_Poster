# Sport Evidence Index

Read this after classifying sport type. Then load exactly one matching `references/sports/...` file unless the user explicitly asks for a multi-sport poster.

This file and the matched sport file only produce a compact evidence manifest. They must not override the stable RaceTrace torn-paper visual core in `prompt-template.md`.

## Router

| Input cues | Load |
|---|---|
| 越野, trail, mountain running, UTMB, ITRA, GPX, 爬升, 补给点, 检查点 | `references/sports/trail-running.md` |
| 马拉松, 半马, 10K, road race, 公路跑, 配速, 分段 | `references/sports/road-running.md` |
| 骑行, bike, cycling, gravel, MTB, power, watt, cadence, elevation profile | `references/sports/cycling.md` |
| 铁人三项, triathlon, swim bike run, T1, T2, transition, 70.3, IRONMAN | `references/sports/triathlon.md` |
| HYROX, functional fitness race, mixed doubles, stations, SkiErg, sled, wall balls | `references/sports/hyrox.md` |
| 游泳, open water, swim, pool, laps, lane, split, pace/100m | `references/sports/swimming.md` |
| 徒步, hiking, trekking, summit, trail log, ascent, waypoint | `references/sports/hiking.md` |
| 网球, 羽毛球, tennis, badminton, match, set, score, court | `references/sports/racket-sports.md` |
| 普拉提, 健身, CrossFit, strength, gym, PR, reps, sets, workout | `references/sports/fitness-studio.md` |

## Evidence Manifest

After loading the sport file, produce a compact manifest before planning:

```text
sport:
event_context:
personal_result_source:
locked_personal_data:
evidence_asset_type:
evidence_source:
evidence_confidence: high / medium / low
visual_elements:
must_not_invent:
uncertain_fields:
```

Rules:

- Keep the manifest short enough to fit into the `Evidence asset` slot of `prompt-template.md`.
- Do not paste full sport files, long tables, or web result screenshots into the final generation prompt.
- The manifest chooses what replaces the route card; it does not choose a new poster style.
- If the sport has no route, explicitly say `no GPS route` and name the replacement evidence asset.

## Fallback

If no sport file matches, use:

- real person cutout
- verified personal result data
- event/city context
- generic but honest venue/achievement evidence

Do not fabricate route maps, station orders, court scores, or official diagrams.
