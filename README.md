# RaceTrace Poster

[![skills.sh](https://skills.sh/b/foxbitcoo/racetrace_poster)](https://skills.sh/foxbitcoo/racetrace_poster/racetrace-poster)

Version: 2.0

将运动证书、结果截图、真实证据资产和人物照片生成高冲击撕纸风运动海报的 Codex Skill。

A Codex Skill for creating high-impact torn-paper sports posters from race certificates, result screenshots, authentic evidence assets, and athlete photos.

## What It Does

- Extracts race data from certificates or result screenshots.
- Supports trail running, road running, cycling, triathlon, HYROX, swimming, hiking, racket sports, and fitness-style achievements.
- Preserves real route/course/evidence assets instead of inventing fake tracks or sport diagrams.
- Uses athlete photos as real-person references, with cutout-first compositing and identity repair when face fidelity matters.
- Generates multiple poster candidates by default: horizontal and vertical.
- Treats local scripts as correction tools only; final candidates should come from image generation or identity-preserve edits.
- Checks results for face fidelity, evidence accuracy, data readability, and sports poster impact.

## Install

Copy the installable skill folder into your Codex skills directory:

```bash
mkdir -p "${CODEX_HOME:-$HOME/.codex}/skills"
cp -R ./racetrace-poster "${CODEX_HOME:-$HOME/.codex}/skills/"
```

Use it in Codex:

```text
Use $racetrace-poster to create a high-impact sports poster from my result screenshot and athlete photos.
```

## Structure

```text
.
├── README.md
├── VERSION
├── examples/
│   └── prompts.md
└── racetrace-poster/
    ├── SKILL.md
    ├── agents/openai.yaml
    └── references/
```

The installable skill is `racetrace-poster/`. Root-level examples are for GitHub readers.
The package intentionally does not ship bundled private reference images; user-supplied mood images can still be used as loose direction.

## Iteration History

- `2.0`: Expands RaceTrace beyond trail running into a multi-sport poster workflow. Adds sport-specific evidence routing, visual-first generation, identity-preserve repair, stricter QA, and clearer public/private publishing boundaries.
- `1.0`: Initial trail-running poster workflow focused on certificate data, real route preservation, athlete photo references, and torn-paper poster candidates.

## Report Bad Outputs

When a generated poster fails, ask Codex to capture an issue draft:

```text
Use $racetrace-poster. Report to Issue: face drifted and the poster became a clean scorecard instead of a torn-paper sports poster.
```

Do not include private photos, certificates, or personal result screenshots in public issues unless you explicitly intend to share them.
