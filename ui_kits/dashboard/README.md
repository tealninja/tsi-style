# TSI Intel Dashboard — UI Kit

Recreates the "Wood basket assessment" dashboard pattern from the TSI web style guide. Single-screen analytical dashboard with:

- Fixed 48px deep-blue header (logo + title + theme toggle)
- Fixed 280px sidebar (controls + TSI Intel footer badge)
- KPI row + map placeholder + secondary chart
- Light / dark mode
- Real form controls (slider, select, toggle)

Components (in `src/`):
- `Header.jsx` — fixed deep-blue top bar
- `Sidebar.jsx` — location / radius / feedstock controls with Run button
- `KpiRow.jsx` — four KPI tiles
- `MapPanel.jsx` — map placeholder with radius ring
- `FeedstockChart.jsx` — horizontal bar chart of feedstock supply
- `Badge.jsx`, `Button.jsx`, `Toggle.jsx` — primitives

Open `index.html` for the interactive prototype.
