# Fonts

## Web stack (this repo)

All fonts load from Google Fonts CDN — no files required. Import is embedded at the top of `colors_and_type.css`:

```css
@import url('https://fonts.googleapis.com/css2?family=Inter:ital,wght@0,400;0,500;0,600;1,400&family=DM+Serif+Display:ital@0;1&family=JetBrains+Mono:wght@400;500&display=swap');
```

| Role | Family | Use |
| --- | --- | --- |
| UI / Body | **Inter** | All dashboard UI, body copy, labels, buttons, table cells |
| Display | **DM Serif Display** | Large editorial headings (H1 / page title / hero) in light mode only |
| Mono | **JetBrains Mono** | Numbers: hero stats, KPI values, table numerics, code |

## Office stack (reports & decks)

Office-authored TSI documents should continue to use the **Aptos** family (Aptos, Aptos Display, Aptos Mono, Aptos Slab Italic) per the Word/PowerPoint style guide. These are Microsoft 365 cloud fonts — included with M365 — not licensed for web embed.

## Substitution flag ⚠

The original TSI Style Guide (`reference/TSI_Style_Guide.txt`) specifies **Aptos** as the canonical family. Because Aptos is not licensed for web use, this system substitutes:

- `Aptos` → **Inter** (web-optimized, similar optical size, covers Aptos's weight range)
- `Aptos Display` → **DM Serif Display** (intentional serif contrast for headings; the web style guide explicitly endorses this)
- `Aptos Mono` → **JetBrains Mono** (tabular figures, similar proportions)
- `Aptos Slab Italic` → **DM Serif Display Italic** (pullquote contexts only)

Font stacks in `--font-ui`, `--font-display`, `--font-mono` keep Aptos as the second choice so users with M365 installed will still pick up the canonical family when opening an HTML artifact locally.

**If the client would like brand-exact web rendering,** please provide licensed Aptos webfont files (WOFF2) and drop them in this folder; the import in `colors_and_type.css` should then be replaced with local `@font-face` declarations.
