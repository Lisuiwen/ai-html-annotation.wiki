# Pack Authoring

Skill: [`ui-pack-maintain`](https://github.com/Lisuiwen/ai-html-annotation/blob/3aeddd9382528367163bf62e2256fc03358e3dbd/skills/ui-pack-maintain/SKILL.md). References: [contract](https://github.com/Lisuiwen/ai-html-annotation/blob/3aeddd9382528367163bf62e2256fc03358e3dbd/skills/ui-pack-maintain/references/contract.md), [pack-authoring](https://github.com/Lisuiwen/ai-html-annotation/blob/3aeddd9382528367163bf62e2256fc03358e3dbd/skills/ui-pack-maintain/references/pack-authoring.md), [schema-version](https://github.com/Lisuiwen/ai-html-annotation/blob/3aeddd9382528367163bf62e2256fc03358e3dbd/skills/ui-pack-maintain/references/schema-version.md), [registry-format](https://github.com/Lisuiwen/ai-html-annotation/blob/3aeddd9382528367163bf62e2256fc03358e3dbd/skills/ui-pack-maintain/references/registry-format.md), [evidence](https://github.com/Lisuiwen/ai-html-annotation/blob/3aeddd9382528367163bf62e2256fc03358e3dbd/skills/ui-pack-maintain/references/evidence.md), [semantic-review](https://github.com/Lisuiwen/ai-html-annotation/blob/3aeddd9382528367163bf62e2256fc03358e3dbd/skills/ui-pack-maintain/references/semantic-review.md).

## Pack anatomy

```text
<pack>/
├─ PACK.md            id, name frontmatter + prose
├─ manifest.json      only machine-readable index / dependency source
├─ design-system.md
├─ foundation/        tokens + document CSS baseline, DOM-free
├─ components/<category>/<leaf>/{COMPONENT.md,component.html}
├─ patterns/<leaf>/{PATTERN.md,pattern.html}     optional
├─ presets/<leaf>/{PRESET.md,seed.html}          optional, business-fact-free
└─ vendor/ runtime/ assets/                      when declared; listed in manifest.delivery
```

## manifest.json

Required: `schemaVersion`, `id` (hyphen-case), `version`, `classPrefix` and `tokenPrefix` (end in `-`, enforced on every class / custom property), `foundation {id, contract, sources}`, `providers` (each with `compatibleFoundations` including the pack's foundation), `components`. Optional: `patterns`, `presets`, `delivery` (schema v2). Entry fields: `contract`, `source`, `requires`, `optional`, `uses`, `assets`, `vendor`, `runtime`, `adapter`, `atoms`.

Supported `schemaVersion`: **1, 2** (`_pack-schema.mjs` in both skills; keep in sync). Bump `version` for content changes; bump `schemaVersion` only for resolver-visible contract changes.

## Hard rules

- Components are single leaves; patterns compose without copying; patterns/presets don't select internal components.
- State adapters only project passed local state: no `PrototypeViewers`, persistence, URL parsing or global handlers.
- Only required deps in `requires`; conditional ones in `optional`.

## Workflow

```bash
node <ui-pack-maintain>/scripts/list-packs.mjs
node <ui-pack-maintain>/scripts/validate-pack.mjs --pack=<id|dir> --strict
node <ui-pack-maintain>/scripts/resolve-pack.mjs --pack=<id|dir> --entry=<id>[,<id>]
node <ui-pack-maintain>/scripts/generate-registry.mjs          # regenerate registry + fallback
node <ui-pack-maintain>/scripts/generate-registry.mjs --check
```

For a new pack or substantial semantic change, run the isolated semantic review. See [[Release Process]].
