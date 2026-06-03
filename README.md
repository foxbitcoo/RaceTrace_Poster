# RaceTrace Poster

Version: 1.0

将越野跑证书、真实轨迹和人物照片生成高冲击运动海报的 Codex Skill。

A Codex Skill for creating high-impact sports posters from trail race certificates, real routes, and runner photos.

## What It Does

- Extracts race data from certificates or result screenshots.
- Preserves real route maps instead of inventing fake tracks.
- Uses runner photos as real-person references, with cutout-first compositing when identity matters.
- Generates multiple poster candidates by default: horizontal and vertical.
- Checks results for face fidelity, route accuracy, data readability, and sports impact.

## Install

Copy the installable skill folder into your Codex skills directory:

```bash
mkdir -p "${CODEX_HOME:-$HOME/.codex}/skills"
cp -R ./racetrace-poster "${CODEX_HOME:-$HOME/.codex}/skills/"
```

Use it in Codex:

```text
Use $racetrace-poster to create a high-impact sports poster from my certificate and runner photos.
```

## Structure

```text
.
├── README.md
├── examples/
│   └── prompts.md
└── racetrace-poster/
    ├── SKILL.md
    ├── agents/openai.yaml
    └── references/
```

The installable skill is `racetrace-poster/`. Root-level examples are for GitHub readers.
The 1.0 package intentionally does not ship bundled reference images; user-supplied mood images can still be used as loose direction.
