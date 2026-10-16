# AI HTML Annotation Wiki

Agent Skills for Claude Code, Codex, Cursor and other Agent Skills clients: build native HTML prototypes from reusable **UI packs**, bind product annotations to the real DOM, review with pins, edit in the browser, jump to source, and capture clean multi-state screenshots.

This wiki is written from the source code at commit [`3aeddd9`](https://github.com/Lisuiwen/ai-html-annotation/tree/3aeddd9382528367163bf62e2256fc03358e3dbd). Project status: experimental 0.x, zero npm dependencies, MIT.

## What is in the repository

| Part | Path | Purpose |
|---|---|---|
| Prototype skill | [`skills/html-prototype-build/`](https://github.com/Lisuiwen/ai-html-annotation/blob/3aeddd9382528367163bf62e2256fc03358e3dbd/skills/html-prototype-build) | Generation contract, pack consumer scripts, client runtime, author tools, local server, screenshot CLI |
| Pack author skill | [`skills/ui-pack-maintain/`](https://github.com/Lisuiwen/ai-html-annotation/blob/3aeddd9382528367163bf62e2256fc03358e3dbd/skills/ui-pack-maintain) | Pack contract, validator, resolver, registry generator, chart plugin stamper |
| Official UI packs | [`.html-prototype/packs/`](https://github.com/Lisuiwen/ai-html-annotation/blob/3aeddd9382528367163bf62e2256fc03358e3dbd/.html-prototype/packs) | `admin-desktop`, `mobile-vant` + `registry.json` |
| Chart plugin source | [`.html-prototype/pack-plugins/echarts/`](https://github.com/Lisuiwen/ai-html-annotation/blob/3aeddd9382528367163bf62e2256fc03358e3dbd/.html-prototype/pack-plugins/echarts) | ECharts components stamped into host packs |
| Claude Code marketplace | [`.claude-plugin/marketplace.json`](https://github.com/Lisuiwen/ai-html-annotation/blob/3aeddd9382528367163bf62e2256fc03358e3dbd/.claude-plugin/marketplace.json) | Plugin `ai-html-annotation` loading both skills |
| Examples | [`examples/`](https://github.com/Lisuiwen/ai-html-annotation/blob/3aeddd9382528367163bf62e2256fc03358e3dbd/examples) | `minimal-notes-system` (desktop), `mobile-work-order` (phone) |
| Tests | [`tests/`](https://github.com/Lisuiwen/ai-html-annotation/blob/3aeddd9382528367163bf62e2256fc03358e3dbd/tests), [`scripts/validate-skill.mjs`](https://github.com/Lisuiwen/ai-html-annotation/blob/3aeddd9382528367163bf62e2256fc03358e3dbd/scripts/validate-skill.mjs) | `npm test` |

## Pages

- [[Installation]] · [[Quick Start]]
- [[Architecture]] · [[Prototype Delivery Structure]] · [[Annotations and Scenarios]]
- [[Author Server]] · [[Author Tools]] · [[Sketch Board]] · [[Screenshots]]
- [[UI Packs]] · [[Pack Authoring]] · [[Chart Plugin]]
- [[CLI Reference]] · [[Configuration]]
- [[Testing]] · [[Release Process]] · [[FAQ]]
