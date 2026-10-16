# UI Packs

A pack is a reusable visual system (foundation tokens, components, patterns, presets) consumed by prototype generation. Official packs are prototype visual simulations, not production component libraries.

## Official packs ([`registry.json`](https://github.com/Lisuiwen/ai-html-annotation/blob/3aeddd9382528367163bf62e2256fc03358e3dbd/.html-prototype/packs/registry.json))

| id | Description | version | schema | components / patterns / presets |
|---|---|---|---|---|
| `admin-desktop` | Desktop admin: forms, tables, navigation, dashboard charts | 7 | 2 | 51 / 3 / 2 |
| `mobile-vant` | Phone-width Vant-style H5 | 3 | 2 | 21 / 3 / 2 |

Providers for both: `action`, `navigation`, `form`, `data`, `feedback`. Both include the same ECharts set ([[Chart Plugin]]). Registry `defaultRef` is pinned to `v0.5.3`.

## Lookup chain

1. `--pack-root=` and `HTML_PROTOTYPE_PACK_ROOT` (path-delimiter separated)
2. `.html-prototype/packs/` in the working directory and every parent
3. `~/.html-prototype/packs/`

Project packs win over the user cache. Use namespaced ids (e.g. `mycompany-admin`) for your own packs.

## Install ([`install-pack.mjs`](https://github.com/Lisuiwen/ai-html-annotation/blob/3aeddd9382528367163bf62e2256fc03358e3dbd/skills/html-prototype-build/scripts/install-pack.mjs))

- Registry: `--registry=` → `HTML_PROTOTYPE_PACK_REGISTRY` → GitHub raw `registry.json`; on failure falls back to bundled [`ui/pack-registry.fallback.json`](https://github.com/Lisuiwen/ai-html-annotation/blob/3aeddd9382528367163bf62e2256fc03358e3dbd/skills/html-prototype-build/ui/pack-registry.fallback.json).
- Download: GitHub codeload tarball for the entry's `ref` (override base with `HTML_PROTOTYPE_PACK_SOURCE`, or `--ref=`). Tar is parsed in pure Node.
- `--from-local=<dir>` installs a local pack; a target containing a local-origin pack is protected unless `--force` (exit 3, `install-blocked`).
- Agent protocol: `--list-remote`, present options, **wait for the user to choose**, never invent a kit when no pack is available. [pack-install.md](https://github.com/Lisuiwen/ai-html-annotation/blob/3aeddd9382528367163bf62e2256fc03358e3dbd/skills/html-prototype-build/references/pack-install.md).

## Resolve ([`resolve-pack.mjs`](https://github.com/Lisuiwen/ai-html-annotation/blob/3aeddd9382528367163bf62e2256fc03358e3dbd/skills/html-prototype-build/scripts/resolve-pack.mjs))

`--list` returns installed packs (`{ "packs": [] }`, exit 0 when empty). `--pack=<id> --select=<ids>` returns the minimal file closure plus `deliver[]`; optional dependencies only via `--optional=`. Missing pack → exit 2 with `remediation`; unsupported schemaVersion → exit 4.

Consumer rules: [ui/catalog.md](https://github.com/Lisuiwen/ai-html-annotation/blob/3aeddd9382528367163bf62e2256fc03358e3dbd/skills/html-prototype-build/ui/catalog.md), [ui/contract.md](https://github.com/Lisuiwen/ai-html-annotation/blob/3aeddd9382528367163bf62e2256fc03358e3dbd/skills/html-prototype-build/ui/contract.md). Authoring: [[Pack Authoring]].
