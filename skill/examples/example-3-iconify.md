# Example 3 — Iconify (Vue, Svelte, web components, Tailwind)

Verified 2026-12-07: the set is published as `keyline-icons` on Iconify
(`@iconify-json/keyline-icons` 1.2.27 exists on npm; install page
https://keylineicons.com/install documents the usage below).

```bash
npm i @iconify/vue      # Vue 3
npm i @iconify/svelte   # Svelte 5
```

```vue
<script setup>
import { Icon } from "@iconify/vue"   // named import (Vue)
</script>

<Icon icon="keyline-icons:bell" />
<Icon icon="keyline-icons:bell-fill" width="16" />
<Icon icon="keyline-icons:bell-sharp-two-tone" />
```

```svelte
<script>
  import Icon from "@iconify/svelte"  // default import (Svelte)
</script>

<Icon icon="keyline-icons:bell" />
```

Names carry the style as a suffix — stroke is the bare name:
`-two-tone`, `-duotone`, `-fill`, `-sharp`, `-sharp-two-tone`,
`-sharp-duotone`, `-sharp-fill`.

Anywhere with no framework package (Angular, Solid, plain HTML):

```bash
npm i iconify-icon
```

```html
<iconify-icon icon="keyline-icons:bell"></iconify-icon>
```

Tailwind v4 — the icon renders as a mask, so it takes `text-*` like any
glyph (note the doubled hyphen — Tailwind cannot take a colon inside a
bracket):

```bash
npm i -D @iconify/tailwind4
```

```css
@plugin "@iconify/tailwind4";
```

```html
<span class="icon-[keyline-icons--bell] size-4"></span>
```

To ship the drawings inside your bundle instead of fetching them on demand,
use `unplugin-icons` (it reads the same Iconify copy at build time):

```bash
npm i -D unplugin-icons @iconify-json/keyline-icons
```

```ts
// vite.config.ts
import Icons from "unplugin-icons/vite"
plugins: [Icons({ compiler: "vue3" })]   // or "svelte", "solid"
```

```vue
<script setup>
import IconBell from "~icons/keyline-icons/bell"
import IconBellSharpFill from "~icons/keyline-icons/bell-sharp-fill"
</script>

<IconBell class="size-4" />
<IconBellSharpFill />
```

Caveat (measured 2026-12-07): Iconify lags the repo slightly. Its 1.2.27
release lists four names that are **not** in the current set
(`brush-minus`, `brush-plus`, `cloud-minus`, `corner`) and spells digit
names differently (`3d` instead of `3-d`, `2x2` instead of `2-x-2`,
`16-9` as `ratio-16-9`). Always check a name against
`../ICONS-CATALOG.md` — the catalog and the repo are the truth.
