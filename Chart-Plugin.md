# Chart Plugin

Source: [`.html-prototype/pack-plugins/echarts/`](https://github.com/Lisuiwen/ai-html-annotation/blob/3aeddd9382528367163bf62e2256fc03358e3dbd/.html-prototype/pack-plugins/echarts) ([PLUGIN.md](https://github.com/Lisuiwen/ai-html-annotation/blob/3aeddd9382528367163bf62e2256fc03358e3dbd/.html-prototype/pack-plugins/echarts/PLUGIN.md)). Not a pack: no install id, not listed by `resolve-pack --list`, not installable alone.

- `files/`: components `data._echarts-core` (internal) and `data.chart-{line,bar,donut,mixed,funnel,gauge,heatmap,map}`, `runtime/charts`, `vendor/echarts` (+ maps). Placeholders `{{prefix}}`, `{{themeVars}}`.
- `hosts.json`: per-host profile; `fragment.json`: manifest slice merged into each host.
- `admin-desktop` keeps `optional: [data.card]` and wide atoms (`ui-` prefix); `mobile-vant` uses `mv-` tokens and phone-width atoms.

Stamp into host packs after editing:

```bash
node skills/ui-pack-maintain/scripts/stamp-chart-plugin.mjs
```

Then validate and regenerate the registry ([[Pack Authoring]]). ECharts license: [NOTICE](https://github.com/Lisuiwen/ai-html-annotation/blob/3aeddd9382528367163bf62e2256fc03358e3dbd/NOTICE).
