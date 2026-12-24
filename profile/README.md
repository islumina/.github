<p align="center">
  <img src="github-readme-1280x400.png" alt="Islumina Banner" width="100%">
</p>

<p align="center">
  A luminous engine where static assets are brought to life through intelligent state machines and autonomous agents.
</p>

---

## Packages

Eight minimal, single-responsibility TypeScript packages for browser and game runtimes. Zero cross-package dependencies — compose only what you need.

| Package | Role | npm |
|---------|------|---|
| [aiecsjs](https://github.com/islumina/aiecsjs) | Archetype ECS · TypedArray SoA · SAB-ready snapshot transport | [![npm](https://img.shields.io/npm/v/aiecsjs?style=flat-square&color=4f46e5&labelColor=1e1b4b&label=npm)](https://www.npmjs.com/package/aiecsjs) |
| [aifsmjs](https://github.com/islumina/aifsmjs) | Deterministic FSM · definition–implementation split · replay | [![npm](https://img.shields.io/npm/v/aifsmjs?style=flat-square&color=4f46e5&labelColor=1e1b4b&label=npm)](https://www.npmjs.com/package/aifsmjs) |
| [aispritejs](https://github.com/islumina/aispritejs) | Input-driven 2D sprite animation · renderer-agnostic | [![npm](https://img.shields.io/npm/v/aispritejs?style=flat-square&color=4f46e5&labelColor=1e1b4b&label=npm)](https://www.npmjs.com/package/aispritejs) |
| [aiaudiojs](https://github.com/islumina/aiaudiojs) | Thin Web Audio shell over Howler.js (`howler@2.2.4` peer) · crossfade · AbortSignal · dispose | [![npm](https://img.shields.io/npm/v/aiaudiojs?style=flat-square&color=4f46e5&labelColor=1e1b4b&label=npm)](https://www.npmjs.com/package/aiaudiojs) |
| [aieventjs](https://github.com/islumina/aieventjs) | Typed event emitter · AbortSignal · wildcard · Mitt-shaped | [![npm](https://img.shields.io/npm/v/aieventjs?style=flat-square&color=4f46e5&labelColor=1e1b4b&label=npm)](https://www.npmjs.com/package/aieventjs) |
| [aiquadtreejs](https://github.com/islumina/aiquadtreejs) | 2D quadtree collision broadphase · per-frame rebuild | [![npm](https://img.shields.io/npm/v/aiquadtreejs?style=flat-square&color=4f46e5&labelColor=1e1b4b&label=npm)](https://www.npmjs.com/package/aiquadtreejs) |
| [aipooljs](https://github.com/islumina/aipooljs) | Object pool · fixed-size default · configurable overflow · double-release detection | [![npm](https://img.shields.io/npm/v/aipooljs?style=flat-square&color=4f46e5&labelColor=1e1b4b&label=npm)](https://www.npmjs.com/package/aipooljs) |
| [aibridgejs](https://github.com/islumina/aibridgejs) | Transport-agnostic bridge · iframe · Flutter WebView · custom adapters | [![npm](https://img.shields.io/npm/v/aibridgejs?style=flat-square&color=4f46e5&labelColor=1e1b4b&label=npm)](https://www.npmjs.com/package/aibridgejs) |

## Tools & AI Context

- **[aisprite-studio](https://github.com/islumina/aisprite-studio)** — Pure-JS sprite atlas generation (4K whole-animation rows, native transparent RGBA PNG + chroma-key fallback), deterministic QA, and WebP packing toolkit running in both Browser Web Workers and a zero-Python Node.js MCP server.
- **[Sprite Playground](https://islumina.org/en/playground/)** — Hosted PixiJS + ai\*js web editor with an in-browser 4K row cutter, QA scorer, and native WebP spritesheet packer.
- **[Showcase](https://islumina.org/en/showcase/)** — Editor and interactive demos built with the packages. [Submit a project](https://github.com/islumina/.github/issues/new?template=showcase.yml).
- **[/llms.txt](https://islumina.org/llms.txt)** — Machine-readable ecosystem index and package reference links for AI coding agents.

---

<p align="center">
  <a href="https://islumina.org/en/">islumina.org</a> &nbsp;·&nbsp; <a href="https://islumina.org/en/playground/">Playground</a> &nbsp;·&nbsp; <a href="https://islumina.org/llms.txt">llms.txt</a> &nbsp;·&nbsp; MIT &nbsp;·&nbsp; TypeScript &nbsp;·&nbsp; Browser / Node ≥22 / Bun / Deno / WebView
</p>
