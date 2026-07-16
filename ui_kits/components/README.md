# TSI Intel — component library

Token-driven, extensible components lifted and normalized from the TSI Intel product
dashboards (pipeline CRM, torrefaction financial model, Japan power database).

- **`components.css`** — the library. Component classes built entirely on tokens.
- **`index.html`** — the living gallery. Open in a browser to see every component in light and dark.

## How to consume it

Link the base tokens **first**, then the components:

```html
<link rel="stylesheet" href="colors_and_type.css">
<link rel="stylesheet" href="ui_kits/components/components.css">
```

Then use the classes:

```html
<button class="btn btn-primary">Run calculation</button>
<span class="badge badge-success">CI target met</span>
<div class="kpi kpi-positive">
  <div class="kpi-label">CI score</div>
  <div class="kpi-value">−38.4</div>
  <div class="kpi-sub">gCO₂e/MJ · weighted</div>
</div>
```

## The two token tiers (why appearance updates when you change the style)

1. **Base tokens** live in `colors_and_type.css` (`--tsi-*`, `--color-*`, `--sp-*`, `--radius-*`,
   `--font-*`). Change one and everything that references it re-skins — in light and dark.
2. **Component tokens** live at the top of `components.css`. Each defaults to a base token but can
   be overridden independently:

```css
:root {
  --btn-radius:  var(--radius-md);   /* default */
  --kpi-value-size: 24px;
  --table-header-bg: var(--tsi-deep-blue);
}
```

Change `--tsi-teal` → every teal element moves. Change only `--btn-radius` → just buttons move,
nothing else. Derived tints and hover shades use `color-mix()` so they track their anchor colour
automatically — no separate values to keep in sync.

Nothing in `components.css` hardcodes a brand value. A component with a hardcoded hex would not
update when you change the style — so that's the quality bar for anything added here.

## What's included

| Group | Components |
| --- | --- |
| **Primitives** | `.btn` (+ `-primary/-teal/-sage/-secondary/-ghost/-danger/-sm`, `.btn-hdr`), `.badge` (semantic), `.stage-pill`, `.chip`, `.tag`, `.formula-chip`, `.avatar`, `.spinner`, `.typing-dots` |
| **Forms** | `.input` `.select` `.textarea` `.checkbox`, `.field` / `.field-label`, `.form-grid*`, `.toggle-row`, `.toggle-group` / `.toggle-opt`, `.slider-row` / `.slider-val`, `.switch` |
| **Filters** | `.drf` date-range filter (header-anchored popover: `.drf-modes` all/before/after/between + dual-thumb `.drf-slider` / `.drf-thumb` / `.drf-range` over the column's date domain, mono `.drf-readout`). Drag/keyboard wiring in `index.html` (`initDateRange`) is copy-ready. |
| **Layout** | `.app-header`, `.brand-badge`, `.tabs` / `.tabs-light` / `.tab`, `.toolbar`, `.sidebar` / `.group`, `.card` (+ `.card-collapsible`), `.panel`, `.collapse-section` (accordion), `.subsection`, `.group-header`, `.section-divider` / `.section-label` / `.section-header`, `.banner`, `.empty-state` |
| **Overlays** | `.modal-overlay` / `.modal`, `.confirm-box`, `.drawer`, `.menu`, `.tip` (tooltip) |
| **Data display** | `.kpi` / `.kpi-row`, `.kpi-strip`, `.summary-bar` / `.stat-cell`, `.stat-mini`, `.data-table` (sortable, row states, compact, editable cells), `.heat-table`, `.meter`, `.bar-row`, `.legend`, `.footnotes`, `.bullets`, `.feed-item`, `.status-*` |
| **Data visualization** | `.climatogram` (dual-axis temp/precip), `.sankey` (`.sankey-link` / `.sankey-node`), `.map-wrap` / `.map` (Leaflet), plus shared SVG marks `.fill-*` / `.viz-axis` / `.viz-label` |

The gallery labels every component with its **name and class** next to a live display, and each one has a
collapsible **Markup** snippet you can copy — so `index.html` doubles as the reference and the how-to. A
**Getting started** panel at the top shows the two `<link>` tags and the dark-mode / token-override pattern. The data-viz samples (climatogram, Sankey, Leaflet catchment map) show how richer
charts wear the TSI palette — categorical hues are the brand anchors (colorblind-separated per the
`dataviz` skill's validator) and every mark carries a direct label or legend, never colour alone. The
Sankey and climatogram are self-contained inline SVG; the map pulls **Leaflet from a CDN** (the one
external dependency) and swaps CARTO light/dark tiles with the theme — it falls back gracefully when
offline.

## House rules baked in

Every component honours the TSI hard rules — so extending the library means keeping them:

- **No shadows.** Depth is borders only. Focus is a border/outline colour change, never a `box-shadow`.
- **Inter weight ≤ 500.** No 600/700 anywhere.
- **All numbers mono.** KPI values, table numerics, stats use `var(--font-mono)`.
- **Radii ≤ 8px.** No pills by default; `.badge-pill` / `--pill-radius` opt in but stay ≤ 8px.
- **Hairline borders** (`--border-hairline`, 0.5px); inputs are the 1px exception.
- **Sentence case** labels; negatives use `−` (U+2212); units attached.

## Extending it

1. Build on tokens only — reference `var(--…)`, never a raw hex or px brand value.
2. Add a component token (e.g. `--mything-pad: var(--sp-3)`) if the component has a knob worth exposing.
3. Verify in **both** themes via `index.html` (toggle top-right).
4. Add a demo block to `index.html` so the gallery stays complete.
5. Prefer a modifier class over a new component when the shape already exists (e.g. a new badge tint,
   not a new badge).

## Provenance

Components were catalogued from `tsi-intel.html`, `tsi-torrefaction-model.html`, and `jpn-pwr-eff.html`,
then normalized: local/hardcoded palettes remapped to canonical tokens, a non-brand Material blue
remapped to teal, shadows stripped, weights capped, and Aptos/Courier mono repointed to JetBrains Mono.
App-specific one-offs (Sankey, Gantt, Leaflet maps, resource grids, geocode) were intentionally left in
their source apps — this library is the reusable core.
