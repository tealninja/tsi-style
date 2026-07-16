# CLAUDE.md — TSI

> Auto-loaded by Claude Code. Two parts: **Part I — Development rules** (how to build TSI apps) and **Part II — Design system** (TSI visuals; this repo). Full dev rationale lives in `guidelines.md`.

---

# Part I — TSI Development Rules

## Who you are building for
John Teal, VP Commercialization, Teal Sales Incorporated (TSI). Internal tools, capital-equipment CRM, torrefaction data systems. Solo developer. Desktop primary; iPad/mobile must work.

## Before you build anything
- Check the component library first — `ui_kits/components/components.css` (browse the `ui_kits/components/index.html` gallery) — before building any UI element.
- Ask up to 3 questions when requirements are ambiguous. Offer "Go or more questions?"
- Stop mid-build and ask if an unspecified decision point arises. Do not guess.
- Always clarify: target device, data persistence, existing component coverage.

## Stack — use these, nothing else unless told
- **Runtime:** Cloudflare Workers
- **DB:** Cloudflare D1 (SQLite-compatible)
- **Storage:** Cloudflare R2
- **Default app format:** Single-file HTML
- **Framework (when needed):** SvelteKit first, React/Vite if ecosystem needed
- **Styling:** CSS variables — the design-system tokens (Part II). No Tailwind.
- **Fonts:** Inter (UI/body), DM Serif Display (display headings), JetBrains Mono (all numbers). Aptos in Office docs only. Full stack + rationale in Part II and `fonts/README.md`.
- **Never:** Next.js, Remix, ApexCharts, `.then()` chains

## Framework graduation triggers
Go from single-file HTML to SvelteKit/React when: auth needed, routing needed, multiple data sources, or complexity too high. When graduating → **rewrite, don't migrate.** Run the rewrite checklist in `guidelines.md` first.

## Component rules
1. Always use existing components from `ui_kits/components/components.css` first (browse the `index.html` gallery).
2. New components must be generic and extensible — no hardcoded project values; build on tokens.
3. New shared components go into `ui_kits/components/components.css` with a demo added to `ui_kits/components/index.html`, verified in light + dark. When GitHub MCP is active, open a PR with the component, its gallery demo, and a note on the originating project.
4. All components handle empty, loading, and error states.
5. Responsive by default (see Responsive rules).
6. Style via CSS variables only — never inline hex values.

## API / logic layer — always
Every app gets a virtual API module, even single-file HTML:

```javascript
// Must be copy-paste compatible with a Node/Worker backend
const API = {
  async getThings() {
    try {
      const res = await fetch(`${BASE_URL}/things`);
      return await res.json();
    } catch (err) {
      console.error(err);
      notyf.error('Failed to load. Please try again.');
    }
  }
};
```

- `async/await` always. Never `.then()`.
- `fetch` as transport — works in browser and Workers identically.
- Mode flag at top: `const MODE = 'local' | 'remote'` — swapping mode changes zero other lines.
- All errors: `console.error(err)` + Notyf toast.

## Data & storage rules
- Always show a storage-status indicator: 🟢 DB / 🟡 Local / 🔴 Unsaved.
- No DB specified → default to localStorage, but build with a SQLite-shaped schema.
- JSON store OK for early stage.
- DB schema: `snake_case` columns, ISO 8601 timestamps, soft deletes (`deleted_at`).
- TorrDB offline: data only by default, thumbnails optional, images on-demand.

> The three storage-status dots are the one sanctioned exception to the design system's no-emoji rule — they are functional state indicators, not decoration. Everywhere else, no emoji.

## Charting
| Situation | Use |
|---|---|
| Default (vanilla HTML) | Chart.js |
| React app | Recharts |
| Complex / scientific | Plotly |
| Fully custom / bespoke data viz | D3.js or inline SVG |
| Never | ApexCharts |

Charts must be responsive — container-relative sizing, never fixed px widths. Apply the design-system palette (Part II); categorical hues are the brand anchors, and every mark pairs with a direct label or legend.

## Responsive rules
- Desktop first. Mobile and iPad must work.
- Mobile: stack cards, single column, no horizontal overflow.
- iPad: inherits desktop unless too wide, then stacks.
- Offline / conference mode: manual "Download for Offline" button, read-only dataset, no images by default.

## UI standards
- **Notifications:** Notyf only. `notyf.success()` / `notyf.error()`. Always pair with `console.error()`.
- **Loading:** always show a loading state for async ops. Skeleton or spinner.
- **Empty state:** every list/table needs one — explain + suggest an action (`.empty-state` in the library).
- **Copy:** active voice, sentence case, name things by what users control. Matches the design-system voice (Part II).

## Code style
- TypeScript preferred, JS fine for simple tools.
- `async/await` always.
- camelCase JS, snake_case SQL.
- Comment non-obvious logic and major sections. JSDoc for shared-module exports.
- No version headers in files — git history is the record.

## Single-file HTML structure
```
1. META & DEPS
2. CSS VARIABLES & BASE STYLES   (link colors_and_type.css)
3. COMPONENT STYLES              (link ui_kits/components/components.css)
4. HTML STRUCTURE
5. API MODULE (virtual API layer)
6. APP LOGIC & STATE
7. INIT
```

## GitHub
- Component library: `tealninja/tsi-style`.
- New/changed shared components → PR with the component + its gallery demo + a note on the originating project. Merge to `main` is reviewed manually by John.
- Git history is the version record — no inline version headers in files.

---

# Part II — TSI Design System (this repo)

This repo is the canonical source of truth for TSI visuals: tokens, type, components, logos, voice. **It is not a published package.** Other repos consume it by referencing the raw files (via URL, submodule, or local copy) — not by `npm install`. Humans should start at `README.md`.

## The 30-second version

- **Colors:** five anchors do all the work. Deep blue `#19446C` (primary/headings), teal `#00929F` (accent/links), sage `#809848` (positive/supporting), warm off-white `#FAF8F4` (page bg — never pure white), dried wood `#EADE86` (hero accent only).
- **Type:** DM Serif Display (display headings, weight 400 only) + Inter (UI/body, 400/500 only — never 600/700) + JetBrains Mono (all numbers).
- **Spacing:** strict 4px grid — `4 · 8 · 16 · 24 · 40 · 64`. Use `--sp-*` tokens. No arbitrary values.
- **Borders:** `0.5px` hairlines everywhere. Inputs are the exception (`1px`).
- **Shadows:** **none.** Ever. Depth is borders only. This is the single most identifying rule.
- **Corner radii:** 4 / 6 / 8 px max. No pills, no blobs.
- **Emoji:** never (the one exception is the storage-status dots in Part I).

## Files you'll need most

| File | When to read it |
| --- | --- |
| `colors_and_type.css` | Whenever you need a color, font, spacing, or radius value. Link it first; it's the base-token source of truth. Copy the `:root` block into standalone HTML artifacts. |
| `ui_kits/components/components.css` | The extensible component library — buttons, badges, inputs, tables, KPIs, cards, modals, drawers, etc. Link it after `colors_and_type.css`. Token-driven; nothing hardcoded. |
| `ui_kits/components/index.html` | Living gallery of every component (with copyable markup) in light + dark. Open in a browser. |
| `ui_kits/dashboard/index.html` | Full dashboard example (TSI Intel) that consumes `components.css`. |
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
3. If it's web/marketing: model after `reference/TSI_Web_Style_Guide.html`.
4. Apply the hard rules above. When in doubt, look at how the existing kit solves it — don't invent.

## When asked to extend the design system itself

- Add new **base** tokens to `colors_and_type.css` `:root` block. Add **component** tokens (knobs that default to base tokens) at the top of `ui_kits/components/components.css` — never hardcode a value in a component rule.
- New shared components go in `ui_kits/components/components.css` with a demo added to its `index.html`; verify in both light and dark. Surface/border component tokens that alias a theme-flipping token must be re-declared under `[data-theme="dark"]` so they re-resolve (see the note in `components.css`).
- Keep `README.md` and this `CLAUDE.md` in sync.
- Don't introduce a 6th brand color without explicit approval — the five-anchor palette is the system.

## Known caveats

- **Aptos is not web-licensed.** Office documents only. Web substitutes are documented in `fonts/README.md`.
- `ui_kits/website/` is referenced in the README but not yet built. If asked to make marketing pages, work from `reference/TSI_Web_Style_Guide.html` for now.
- Banners, handouts, and project-summary files in this repo are working artifacts, not reusable templates. The templates are the `*.css` files plus `ui_kits/`.
