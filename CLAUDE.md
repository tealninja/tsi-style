# TSI Design System — agent instructions

This file is for Claude Code (or any AI agent) working in this repo or fetching it from another repo. Humans should start at `README.md` instead.

## What this repo is

The canonical source of truth for TSI visuals: tokens, type, components, logos, voice. **It is not a published package.** Other repos consume it by referencing the raw files (via URL, submodule, or local copy) — not by `npm install`.

When you're working in a TSI product repo and you see a `CLAUDE.md` line like *"Design system: github.com/yourorg/tsi-design-system"*, that points here.

## The 30-second version

- **Colors:** five anchors do all the work. Deep blue `#19446C` (primary/headings), teal `#00929F` (accent/links), sage `#809848` (positive/supporting), warm off-white `#FAF8F4` (page bg — never pure white), dried wood `#EADE86` (hero accent only).
- **Type:** DM Serif Display (display headings, weight 400 only) + Inter (UI/body, 400/500 only — never 600/700) + JetBrains Mono (all numbers).
- **Spacing:** strict 4px grid — `4 · 8 · 16 · 24 · 40 · 64`. Use `--sp-*` tokens. No arbitrary values.
- **Borders:** `0.5px` hairlines everywhere. Inputs are the exception (`1px`).
- **Shadows:** **none.** Ever. Depth is borders only. This is the single most identifying rule.
- **Corner radii:** 4 / 6 / 8 px max. No pills, no blobs.
- **Emoji:** never.

## Files you'll need most

| File | When to read it |
| --- | --- |
| `colors_and_type.css` | Whenever you need a color, font, spacing, or radius value. Link it first; it's the base-token source of truth. Copy the `:root` block into standalone HTML artifacts. |
| `ui_kits/components/components.css` | The extensible component library — buttons, badges, inputs, tables, KPIs, cards, modals, drawers, the `.drf` date-range column filter, etc. Link it after `colors_and_type.css`. Token-driven; nothing hardcoded. |
| `ui_kits/components/index.html` | Living gallery of every component in light + dark. Open in a browser. |
| `TSI Style Guide.html` | Full visual reference — open in browser to see live components. |
| `TSI Slide Templates.html` + `slide-templates.css` | Slide layouts for decks. |
| `ui_kits/dashboard/index.html` | Component patterns for dashboards (TSI Intel). KPI tiles, sidebar, charts, inputs. |
| `reference/TSI_Style_Guide.txt` | Original Word-doc style guide (for documents using Aptos). |
| `reference/TSI_Web_Style_Guide.html` | Original web style guide. |
| `assets/logo-*.svg` | Logo variants — see "Logos" below. |
| `README.md` | Long-form human-facing version of all of this. |

## Hard rules (do not violate without asking)

1. **Never use shadows.** Borders only.
2. **Never use pure white** for page backgrounds — use `--tsi-warm-white` (`#FAF8F4`).
3. **Inter weight stops at 500.** No 600, no 700, no bold. Headings are weight 400–500.
4. **All numbers are mono.** Stats, KPI values, table numerics, units — `var(--font-mono)`.
5. **Never recolor the sage leaf** in the logo. It is `#809848` in every variant.
6. **No emoji, no decorative symbols, no gradients, no textures, no parallax.**
7. **Negative numbers use `−` (U+2212), not a hyphen.** Units always attached (`gCO₂e/MJ`, `BDT/yr`).
8. **Sentence case for headings and labels.** Never Title Case. Acronyms stay uppercase (CI, RED III, HAZOP, MoE, BDT, NFPA).
9. **No marketing intensifiers:** "cutting-edge", "revolutionary", "unlock", "supercharge", "AI-powered" — banned.

## Logos — picking the right variant

| Variant | Use on |
| --- | --- |
| `logo-teal.svg` | Warm off-white surfaces (default light bg) |
| `logo-white.svg` | Deep-blue surfaces (header, hero blocks) |
| `logo-teal-dark.svg` | Dark mode surfaces (`#121A24`) |
| `logo-deep-blue.svg` | Formal documents, print |
| `logo-charcoal.svg` | Low-emphasis contexts |

Minimum size: 22px tall digital, 0.3in print. Clear space: the height of the leaf-mark on every side. Pair leaf + wordmark always; omit the "Responsible Innovation" tagline below ~40px tall.

## Iconography

**Lucide only**, stroke-based, `stroke-width: 1.5`, never filled. Sizes: 16px (inline UI), 20px (buttons/nav), 24px (section), 32px (empty states). Load from CDN: `https://unpkg.com/lucide@latest/dist/umd/lucide.js`. Color: teal for interactive, `--color-text-secondary` for passive, `rgba(255,255,255,0.85)` on deep-blue surfaces.

## Three product surfaces — pick the right typography

| Surface | Stack | Notes |
| --- | --- | --- |
| **tsi-inc.net** website | DM Serif Display + Inter | Squarespace; webfont stack |
| **TSI Intel** dashboards | Inter + JetBrains Mono | Custom HTML / ECharts |
| **TSI reports & decks** | Aptos / Aptos Display / Aptos Mono | Word / PowerPoint only — Aptos is M365 cloud-only, do not use on the web |

If you're building for the web, you substitute: Aptos → Inter, Aptos Display → DM Serif Display, Aptos Mono → JetBrains Mono. See `fonts/README.md`.

## Voice — how TSI writes

Professional, precise, humble. TSI writes like an engineer explaining a result to a peer, not a vendor pitching. Short, declarative sentences. Numbers first when numbers are the point. Always cite method and caveat:

> *"CI scores calculated under RED III Annex V, Part C. Transport reflects truck haul only; rail not available in this corridor."*

Mostly third-person ("the analysis", "the catchment"). "We" sparingly in proposals. Never "you" in analytical output. If the number is impressive, the number does the talking.

## When asked to build something new

1. Link `colors_and_type.css` (base tokens), then `ui_kits/components/components.css` (components). For a standalone artifact, copy the `:root` block from `colors_and_type.css` in instead of linking.
2. If it's a dashboard: use the classes in `ui_kits/components/` (see `index.html` gallery); model layout after `ui_kits/dashboard/`.
3. If it's a deck: use `TSI Slide Templates.html` + `slide-templates.css`.
4. If it's web/marketing: model after `reference/TSI_Web_Style_Guide.html`.
5. Apply the hard rules above. When in doubt, look at how the existing kit solves it — don't invent.

## When asked to extend the design system itself

- Add new **base** tokens to `colors_and_type.css` `:root` block. Add **component** tokens (knobs that default to base tokens) at the top of `ui_kits/components/components.css` — never hardcode a value in a component rule.
- New shared components go in `ui_kits/components/components.css` with a demo added to its `index.html`; verify in both light and dark. Surface/border component tokens that alias a theme-flipping token must be re-declared under `[data-theme="dark"]` so they re-resolve (see the note in `components.css`).
- Keep the README.md and this CLAUDE.md in sync.
- Don't introduce a 6th brand color without explicit approval — the five-anchor palette is the system.

## Known caveats

- **Aptos is not web-licensed.** Office documents only. Web substitutes are documented in `fonts/README.md`.
- `ui_kits/website/` is referenced in the README but not yet built. If asked to make marketing pages, work from `reference/TSI_Web_Style_Guide.html` for now.
- Banners, handouts, and project-summary files in this repo are working artifacts, not reusable templates. The templates are the `*.css` and `*-templates.html` files plus `ui_kits/`.
