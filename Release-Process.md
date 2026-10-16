# Release Process

Derived from the scripts and [CHANGELOG.md](https://github.com/Lisuiwen/ai-html-annotation/blob/3aeddd9382528367163bf62e2256fc03358e3dbd/CHANGELOG.md).

1. **Chart changes**: edit `.html-prototype/pack-plugins/echarts/files/`, then `node skills/ui-pack-maintain/scripts/stamp-chart-plugin.mjs`.
2. **Pack changes**: bump `manifest.version` (and `schemaVersion` only for contract changes), then `validate-pack.mjs --pack=<dir> --strict`.
3. **Registry**: `node skills/ui-pack-maintain/scripts/generate-registry.mjs --default-ref=<tag>` regenerates `.html-prototype/packs/registry.json` and the skill's `ui/pack-registry.fallback.json`. Each pack entry's `ref` is what `install-pack.mjs` downloads.
4. **Verify**: `npm test` (fails if either registry is stale at the pinned ref).
5. **Changelog**: add a bilingual (English / 中文) section with Added / Changed / Install-update.
6. **Tag** the release with the same ref as the registry (e.g. `v0.5.3`) and publish a GitHub Release so codeload tarballs exist for that tag.

Users update with `npx skills add …` for both skills, then reinstall packs (`install-pack.mjs --pack=<id>`).
