# Attribution

This skill's API recipes and examples are adapted from
[CloudAI-X/threejs-skills](https://github.com/CloudAI-X/threejs-skills),
which the upstream author licenses MIT.

The adaptation:

1. **Format conversion** — Claude/Anthropic-Markdown → Hermes Agent SKILL.md
   (frontmatter required: `name`, `description` ≤ 1024 chars, `version`,
   `author`, `license`, `metadata.hermes.{tags,related_skills}`).
2. **Structural additions** — `## When To Use`, `## Common Pitfalls`,
   `## Verification Checklist`, `## One-Shot Recipes`, `## See Also` —
   matched to peer-creative skills in `~/.hermes/skills/creative/`.
3. **Consolidation** — the ten upstream files (`threejs-animation`,
   `threejs-fundamentals`, `threejs-geometry`, `threejs-lighting`,
   `threejs-materials`, `threejs-loaders`, `threejs-interaction`,
   `threejs-postprocessing`, `threejs-shaders`, `threejs-textures`)
   collapsed into one hub skill (`threejs-3d-websites`) plus
   outlinks to upstream for deep dives.
4. **Editorial** — added pitfalls and verification steps that are
   specific to Hermes-mode agent behaviour (e.g. asynchronous
   `loader.load` race conditions when the model reads
   `gltf.animations` synchronously after load).

All actual API names, class names, method signatures, and code patterns
come from the upstream MIT-licensed cheatsheet; any editorial
additions are also MIT.


## Upstream license text (CloudAI-X/threejs-skills)

Reproduced as required by the MIT License for the adapted content:

```
MIT License

Copyright (c) 2026 CloudAI-X

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

The `LICENSE` file of this repository covers only the first-party additions (Copyright (c) 2026 Sergey Puchkov).
