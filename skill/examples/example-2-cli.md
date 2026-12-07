# Example 2 — CLI (copy icons in, no dependency)

Verified live 2026-12-07 by running the commands below
(`@keyline-icons/cli` 3.3.0 via npx — no install, no dependencies, no network
at run time; the set ships inside the package).

```bash
# Find icons by name — ranked exact, then prefix, then word, then curated word
npx @keyline-icons/cli search bell
# bell
# bell-x
# bell-z
# bell-dot
# bell-off
# bell-zap
# bell-plus
# bell-ring
# bell-check
# bell-minus
# bell-sparkles
# hand-bell
# concierge-bell
# alarm-clock
# 14 shown

# Print one icon's SVG to stdout (pipes cleanly — headings go to stderr)
npx @keyline-icons/cli show bell > bell.svg
npx @keyline-icons/cli show mail --style fill | pbcopy

# Write icons into a directory (default ./icons)
npx @keyline-icons/cli add bell
npx @keyline-icons/cli add circle-arrow-down bell --out src/icons
npx @keyline-icons/cli add bell --style fill --corners sharp --out src/icons

# Print every icon name (2,429 lines — verified)
npx @keyline-icons/cli list | grep chart
```

Options: `-s, --style <stroke|two-tone|duotone|fill>` (default `stroke`),
`-c, --corners <regular|sharp>` (default `regular`), `-o, --out <dir>`
(default `./icons`), `-l, --limit <n>` (default 25).

Two behaviours worth knowing (from the CLI docs, verified in use):
- `add` resolves **every** name before writing any of them — a typo in the
  third of five leaves nothing on disk, rather than two files and an error.
- A missing style is explained, not silently skipped: `bar-chart` has no
  fill, because it is three open strokes with no interior to fill.
