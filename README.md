# hermes-threejs-skills

> Hermes Agent skills for Three.js — animation, GLTF pipelines, morph targets, skeletal rigs. Adapted from [CloudAI-X/threejs-skills](https://github.com/CloudAI-X/threejs-skills) (~2.3k stars) for the Hermes Agent skill loader format.

## Why this exists

A hub skill for Hermes Agent that covers the **20 % of Three.js advice that prevents 80 % of bugs** when you're building animated 3D websites — hero sections, scroll-driven scenes, product viewers, GLTF character rigs, morph-target faces.

The original `CloudAI-X/threejs-skills` is ten separate skills (animation, fundamentals, geometry, lighting, …). Hermes loads skill descriptions every turn, so ten descriptions is ten description-costs paid on every prompt. This repo collapses them into a single **hub** skill that you load first, then links out to the upstream cheat-sheets when you need a deep dive on shaders / postprocessing / textures.

## Install

```bash
hermes skills install https://github.com/oxso1teee/hermes-threejs-skills/blob/main/skills/threejs-3d-websites/SKILL.md
```

Or directly:

```bash
curl -fsSL https://raw.githubusercontent.com/oxso1teee/hermes-threejs-skills/main/skills/threejs-3d-websites/SKILL.md \
  -o ~/.hermes/skills/creative/threejs-3d-websites/SKILL.md
```

Then start a fresh Hermes session — the loader sees new skills at session start.

## What's inside

- `skills/threejs-3d-websites/SKILL.md` — the hub skill (animation system, GLTF loading, skeletal rigs, morph targets, blending, procedural motion, loop lifecycle, dispose, common pitfalls, verification checklist, ready-to-paste recipes).
- `LICENSE` — MIT.
- `ATTRIBUTION.md` — credits CloudAI-X for the underlying cheatsheet structure.

## Trigger

This skill auto-loads when the user's request matches:

> "Three.js scene / hero / product viewer / GLTF character / morph-target face / scroll-driven 3D / animation"

It does NOT cover:

- Raw GLSL shader writing (punted to upstream `threejs-shaders`)
- Non-Three engines (Babylon / Pixi / PlayCanvas / Regl)
- Server-side rendering of 3D

## Credits

- **Hermes Agent** — Nous Research, https://hermes-agent.nousresearch.com
- **Upstream cheatsheet** — [CloudAI-X/threejs-skills](https://github.com/CloudAI-X/threejs-skills), MIT-licensed.
- **Maintained by** — Sergey Puchkov ([@puchkovs](https://github.com/puchkovs); formerly `oxso1teee`)
