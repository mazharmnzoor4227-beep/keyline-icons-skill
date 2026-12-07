# Keyline Icons — Default Icon Skill

**Use Keyline Icons for every icon in Mazhar's app and website work, unless he
asks for another set.** This skill is the whole set: 2,429 icons, every name
catalogued in `ICONS-CATALOG.md`, with the install paths, the style system and
the search rules. An agent given this skill uses THESE icons by default and
does not ask again which set to use.

## The set at a glance

| Fact | Value |
|---|---|
| Icons | **2,429**, all on one 24×24 grid, 2px keyline |
| Styles per icon | stroke, two-tone, duotone, fill — each rounded AND sharp |
| Files | 19,432 SVGs (2,429 × 4 styles × 2 corners) |
| Colour | `currentColor` — inherits the text colour in scope |
| Default stroke width | 2 (allowed: 1, 1.5, 2, 2.5) |
| Sizes | insert at 16 / 20 / 24 / 32; in shadcn `size-4` (16px) in a Button |
| License | MIT — commercial use included. `LICENSE` in the upstream repo governs |
| Source of truth | `github.com/keyline-icons/keyline-icons` (`icons/` = normalised SVGs, `raw/` = Figma exports), npm `@keyline-icons/react` 3.3.0, Iconify `keyline-icons` |
| Site | https://keylineicons.com — install page https://keylineicons.com/install |

## Hard rule

**Pick from this catalog first.** Never invent an icon name, never substitute
another set (lucide, Heroicons, …) without asking Mazhar, and never draw a
one-off icon when the set has one. If a name does not exist, search first —
an empty result from the MCP/CLI search means the set has no such icon, and
that is a real answer, not a prompt to guess a synonym and hope.

## Picking an icon — search ranking

Search the same way on the site, in the CLI and in the MCP server. Ranking:

1. **Exact name** (`check` beats everything for `check`)
2. **Prefix** (`check-*` next)
3. **Word** (a whole word inside a name)
4. **A curated word** — 2,267 icons carry human keywords in
   `KEYWORDS.json` (e.g. `a-arrow-down` answers to "download", "receive",
   "incoming"; `accent-grave` answers to "backtick", "markdown", "code").
   The 162 icons without keywords are the container variants — search them
   by their base name.

Prefer the live search over guessing:

```bash
npx @keyline-icons/cli search arrow        # ranked, exact first
npx @keyline-icons/cli search check --limit 10
```

or the MCP tool `search_icons` (same ranking). **Typos resolve in one turn:**
`chekc` suggests `check`, `arow` suggests the `arrow-*` family — even though
there is no bare `arrow` icon.

## Naming rules

- Names are **kebab-case, compounds base-first**: `mail-check`, not
  `check-mail`. Search the **base word** to find a family (`mail` finds
  `mail`, `mail-check`, `mail-plus`, …).
- **Containers are prefixes:** `square-arrow-down`, `circle-arrow-down`.
  162 container variants exist (81 square + 81 circle). A container wraps the
  base drawing rather than replacing it; it also gives a glyph the enclosed
  area a duotone or fill needs — `square-bar-chart` has all three styles
  while bare `bar-chart` is stroke-only in effect.
- **React export = PascalCase of the name:** `mail-check` → `MailCheck`,
  `a-arrow-down` → `AArrowDown`. Every icon also answers to its name plus
  `Icon` (`CheckIcon` beside `Check`) — the form shadcn/ui's own components
  import. One exception: shadcn's `Loader2Icon` is `LoaderCircleIcon` here.
- **Renames (old → current):** `rocket-2` → `rocket-fast`, `bot-2` →
  `bot-circle`, `train` → `train-front`, `align-left` → `text-align-start`,
  `align-center` → `text-align-center`, `align-right` → `text-align-end`,
  `align-justify` → `text-align-justify`, `align-left-2` →
  `text-align-2-start`, `align-right-2` → `text-align-2-end`,
  `circle-half-striped` → `shadows`. Never use an old name.
- **Digit spellings:** use the catalog spelling. Iconify spells some names
  differently from the repo (`3d` vs `3-d`, `2x2` vs `2-x-2`, `16-9` vs
  `16-9` as `ratio-16-9`) and its 1.2.27 release lists four names that are
  NOT in the current set (`brush-minus`, `brush-plus`, `cloud-minus`,
  `corner`). The catalog and the repo are the truth; Iconify can lag.

## Styles and corners

Every icon has a **stroke** drawing. Two-tone keeps that outline over a 40%
plate. Duotone drops the outline: a grey body with the detail in black. Fill
is solid. Rounded takes a radius off every corner and ends each stroke round;
sharp takes every corner to a true point and squares every cap. The ink
reaches exactly as far either way, so nothing in a layout moves when you swap
one for the other.

**Style availability is per icon, not per set.** Duotone and fill need a
fillable region — from the glyph's own enclosed area or from a square/circle
container. An open glyph like `bar-chart` (three open strokes, no interior)
has none, so it is stroke-only in effect: its fill file exists on disk but is
identical to its stroke file. Check availability with `search_icons` (it lists
which styles each match has) before assuming a style exists.

React entry points — one per style, so an app ships only the styles it
imports:

```ts
import { Bell } from "@keyline-icons/react"                // stroke
import { Bell } from "@keyline-icons/react/two-tone"       // two-tone
import { Bell } from "@keyline-icons/react/duotone"        // duotone
import { Bell } from "@keyline-icons/react/fill"           // fill
import { Bell } from "@keyline-icons/react/sharp"          // sharp stroke
import { Bell } from "@keyline-icons/react/sharp/two-tone" // sharp two-tone
import { Bell } from "@keyline-icons/react/sharp/duotone"  // sharp duotone
import { Bell } from "@keyline-icons/react/sharp/fill"     // sharp fill
```

## Sizing and colour

- The set is drawn at **2 units on a 24 grid** — that is where it is tested
  and where it should stay. Lighter weights (1, 1.5) are for large,
  decorative use. Below 16px they break the drawings up, because the gaps
  between elements were measured against a 2-unit keyline.
- Colour comes from `currentColor`: no fill or stroke attribute of your own.
  In React Native there is no CSS to inherit from, so colour is a `color`
  prop (defaults to black; the two-tone/duotone plates follow it).
- **In a shadcn/ui Button**, the Button sizes nested SVGs itself with
  `[&_svg:not([class*='size-'])]:size-4` — a bare icon is 16px, a `size` prop
  is overridden by that class, and `className="size-6"` is what actually
  changes it (24px). Button size variants: `xs` 12px, `sm` 14px, default
  16px. DropdownMenu carries the same `:not()` clause, so your own `size-*`
  wins there too. **Sidebar does not:** it uses `[&>svg]:size-4` with no
  exception and on a direct child, so a class of your own is ignored there.
  Check against your own buttons rather than assuming.

## Install paths

| Stack | How |
|---|---|
| React (whole set) | `npm i @keyline-icons/react`, then `import { Bell } from "@keyline-icons/react"` |
| shadcn/ui registry (source, no dependency) | `npx shadcn add @keyline/bell` · `npx shadcn add @keyline/fill/bell` · `npx shadcn add @keyline/sharp/fill/bell` · `npx shadcn search @keyline` — lands at `@components/icons/<name>.tsx` (needs `components.json`; older CLIs: add `"registries": {"@keyline": "https://keylineicons.com/r/{name}.json"}`) |
| CLI (copy one in) | `npx @keyline-icons/cli add bell` — writes `./icons` by default; `search`, `show`, `list` (see examples) |
| No install at all | Open any icon in the browser at keylineicons.com, copy as SVG or JSX at your size/stroke width, paste it in |
| Vue 3 / Svelte 5 | Iconify: `npm i @iconify/vue` / `npm i @iconify/svelte`, `<Icon icon="keyline-icons:bell" />` |
| Angular / Solid / plain HTML | `iconify-icon` web component: `<iconify-icon icon="keyline-icons:bell"></iconify-icon>` |
| Tailwind v4 | `@iconify/tailwind4` plugin, `<span class="icon-[keyline-icons--bell] size-4"></span>` (note the doubled hyphen) |
| Build-time bundling | `unplugin-icons` + `@iconify-json/keyline-icons`: `import IconBell from "~icons/keyline-icons/bell"` |
| React Native / Expo | `npm i @keyline-icons/react-native react-native-svg` — same names/entry points; per-icon imports (`@keyline-icons/react-native/icons/check`) outside Expo SDK 54, because Metro keeps every icon a style exports (~1 MB per style import) |
| Figma / FigJam | Figma plugin (search, style/corner toggles, insert at 16/20/24/32, `currentColor` swapped for real ink); same plugin in both editors |

Iconify name suffixes (stroke is the bare name): `-two-tone`, `-duotone`,
`-fill`, `-sharp`, `-sharp-two-tone`, `-sharp-duotone`, `-sharp-fill`
(e.g. `keyline-icons:bell-fill`, `keyline-icons:bell-sharp-two-tone`).
Iconify fetches on demand — nothing ships in your bundle until first render;
use `unplugin-icons` when the drawings must ship in the bundle.

## The upstream MCP server — use it, do not reinvent it

Upstream ships `@keyline-icons/mcp` (3.3.0, MIT). It carries the whole set
inside the package: no API key, no network. Install:

```bash
claude mcp add keyline-icons -- npx -y @keyline-icons/mcp
```

or, for anything that speaks MCP over stdio:

```json
{ "mcpServers": { "keyline-icons": { "command": "npx", "args": ["-y", "@keyline-icons/mcp"] } } }
```

Tools (verified live 2026-12-07):

| Tool | What it does |
|---|---|
| `describe_set` | Counts, styles, and the rule deciding which icons have which style. Call this first. |
| `search_icons` | Find icons by name (same ranking as the CLI). Returns which styles each has. |
| `get_icon` | Full SVG source for one name, style and corner treatment (`regular` or `sharp`). |
| `get_react_usage` | The import line and JSX from `@keyline-icons/react`, sharp entry points included. |

## Switching from lucide

Both sets are 24×24 with a 2px keyline and a `currentColor` stroke, so the
swap is an import change, not a markup change:

```diff
- import { Check, Menu } from "lucide-react"
+ import { Check, Menu } from "@keyline-icons/react"
```

Two differences: shadcn's `Loader2Icon` is `LoaderCircleIcon` here, and
lucide's `absoluteStrokeWidth` has no equivalent — the stroke scales with the
icon, which keeps an enlarged keyline looking drawn rather than hairline.
Where names differ, it is usually a compound reading base-first (`mail-check`
rather than `check-mail`).

## Figma

The set is drawn in Figma: one component set per icon, with Container, Style
and Corners variant properties. What ships is what is in the file — `raw/` in
the repo is the export of every variant straight out of Figma under the name
Figma gives it; `icons/` holds the normalised SVGs everything is built from.
The plugin reads the icons and the shelves over the network from the repo, so
a release reaches everyone without a plugin update. A click centres the icon
in the selected frame; a drag lands it where you let go — either way at 16,
20, 24 or 32, with the line scaled to match. In FigJam an insert becomes a
group rather than a frame, which is what makes recolouring land on the drawing
instead of on a wrapper.

## Files in this skill

- `SKILL.md` — this file
- `ICONS-CATALOG.md` — all 2,429 names in upstream's 42 categories
- `KEYWORDS.json` — the 2,267 curated search words + renames + display names
  (upstream data, `packages/figma-plugin/icons.json`)
- `examples/` — React, CLI, Iconify (each verified against the live
  package/docs 2026-12-07)

## License and related

MIT, Copyright (c) 2026 Keyline Icons. The `LICENSE` file in the upstream
repository is the actual grant and governs; the licence asks that its notice
travels with copies of the set itself rather than with a product that happens
to use an icon. **Do not bundle the 19,432 SVGs into this skill repo** — the
upstream repo, npm and Iconify are the source of truth; this skill is a
catalog + install/usage reference, so it never goes stale on a drawing.

Need icons the set does not have, drawn for your own product? That is a paid
service on the same grid: https://keylineicons.com/custom. The maker's other
products (Overflow Design, Preline UI, cilo) are separate projects — not part
of this skill.
