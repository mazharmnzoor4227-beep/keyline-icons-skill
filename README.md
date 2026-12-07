# Keyline Icons Skill

**The default icon set for Mazhar's app and website work.** Give this skill
to an agent once and it uses Keyline Icons everywhere — no asking again which
set, no inventing names, no substituting lucide or another set.

## What it is

[Keyline Icons](https://keylineicons.com) — 2,429 free icons, drawn on one
24×24 grid with a 2px keyline, built for shadcn/ui. Each icon comes in four
styles (stroke, two-tone, duotone, fill), each rounded and sharp — 19,432
SVG files in all. MIT licensed, commercial use included.

## What is in this repo

| File | What it is |
|---|---|
| `skill/SKILL.md` | When to use Keyline, naming rules, styles & corners, sizing, every install path, the upstream MCP server, lucide migration, Figma |
| `skill/ICONS-CATALOG.md` | **All 2,429 icon names**, in upstream's own 42 categories, with the container and rename rules |
| `skill/KEYWORDS.json` | The 2,267 curated search words + renames + display names (upstream data) — grep this to find an icon by meaning |
| `skill/examples/` | React, CLI and Iconify examples, each verified against the live package/docs |

## Counts (verified live 2026-12-07)

- **2,429 icons** — repo `icons/stroke/*.svg` on `main`, exactly 2,429 files;
  `@keyline-icons/react` 3.3.0 exports exactly 2,429 components; site browser
  shows "2,429 shown"; CLI `list` prints 2,429 lines; MCP `describe_set`
  reports 2,429.
- **8 variants per icon** — 2,429 in each of `icons/stroke`, `icons/two-tone`,
  `icons/duotone`, `icons/fill`, `icons/sharp/stroke`, `icons/sharp/two-tone`,
  `icons/sharp/duotone`, `icons/sharp/fill` = 19,432 SVGs.
- **42 categories** — upstream's own shelves; every icon sits in exactly one.
- **162 container variants** — 81 `square-*` + 81 `circle-*`.
- **2,267 icons with curated keywords** — the other 162 are the containers.

One honest caveat, measured not guessed: style availability is per icon.
An open glyph like `bar-chart` is stroke-only in effect — its fill file
exists on disk but is identical to its stroke file (verified). Use
`search_icons` (MCP) or `keyline-icons search` (CLI) to check a style before
assuming it exists. Iconify 1.2.27 also lags the repo slightly: it lists four
names that are not in the current set (`brush-minus`, `brush-plus`,
`cloud-minus`, `corner`) and spells digit names differently (`3d` vs `3-d`).
The catalog here and the repo are the truth.

## Why no SVGs are bundled here

The 19,432 SVGs live upstream — in the repo, on npm and on Iconify. Bundling
them would make this skill a stale copy the first time upstream ships a new
icon. This repo is a catalog + install/usage reference; the drawings are
always fetched from upstream at build time.

## Quick start

```bash
npm i @keyline-icons/react
```

```tsx
import { Bell, Check, Search } from "@keyline-icons/react"
<Bell className="size-4" />
```

Or copy one icon in with nothing left in your lockfile:

```bash
npx @keyline-icons/cli add bell
```

Or let an agent search the set directly — upstream's MCP server:

```bash
claude mcp add keyline-icons -- npx -y @keyline-icons/mcp
```

## License

This skill's text is written for Mazhar's use. The icon set itself is MIT,
Copyright (c) 2026 Keyline Icons — the `LICENSE` file in
[the upstream repository](https://github.com/keyline-icons/keyline-icons)
governs. Upstream data files used here (`categories`, `keywords`, `renames`)
come from that MIT-licensed repository.

## Links

- Site: https://keylineicons.com
- Install: https://keylineicons.com/install
- Browser: https://keylineicons.com/icons
- Upstream repo: https://github.com/keyline-icons/keyline-icons
- npm React: https://www.npmjs.com/package/@keyline-icons/react
- npm CLI: https://www.npmjs.com/package/@keyline-icons/cli
- npm MCP: https://www.npmjs.com/package/@keyline-icons/mcp
- Iconify: `keyline-icons` on https://icon-sets.iconify.design
