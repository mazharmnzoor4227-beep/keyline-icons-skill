# Example 1 — React (whole set as components)

Verified 2026-12-07 against `@keyline-icons/react` 3.3.0
(`index.d.ts` exports `Bell`, `Check`, `Plus`, `Settings`, `Search`,
`LoaderCircle`; install page https://keylineicons.com/install).

```bash
npm i @keyline-icons/react
```

```tsx
import { Bell, Check, Search } from "@keyline-icons/react"

export function NotificationsButton() {
  return (
    <button type="button">
      <Bell className="size-4" />   {/* 16px in a shadcn Button, sized by the Button */}
      <span>Notifications</span>
    </button>
  )
}

// Explicit sizes — the class wins over the prop inside a Button:
<Check size={16} />            // 16px on its own; inside a Button the Button's class still wins
<Search strokeWidth={1.5} />   // lighter weight, large decorative use only
<Settings className="size-6" /> // 24px — this is what actually changes it in a Button
```

Style entry points — one import path per style, so the app ships only the
styles it imports (all verified in the install docs):

```tsx
import { Bell } from "@keyline-icons/react"                // stroke
import { Bell } from "@keyline-icons/react/two-tone"       // two-tone
import { Bell } from "@keyline-icons/react/duotone"        // duotone
import { Bell } from "@keyline-icons/react/fill"           // fill
import { Bell } from "@keyline-icons/react/sharp"          // sharp stroke
import { Bell } from "@keyline-icons/react/sharp/fill"     // sharp fill
```

A name that does not exist is a build error, not a blank glyph — that is the
better time to find out. Check a name in `../ICONS-CATALOG.md` first.
