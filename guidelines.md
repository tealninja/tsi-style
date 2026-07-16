# TSI Development Guidelines

> This document defines the standards, patterns, and decision rules for all software built by or for Teal Sales Incorporated (TSI). It is the source of truth for Claude and any other developer working in this ecosystem.

---

## 1. Philosophy

- **Own the architecture.** Prefer solutions we control over SaaS dependencies.
- **Build to last, not to ship fast.** Every tool should be extensible, not disposable.
- **Components over copy-paste.** If you write something twice, it belongs in the component library.
- **Transparency by default.** Users should always know where their data lives and what state it is in.
- **Ask before assuming.** When requirements are ambiguous, stop and ask — don't guess and build.

---

## 2. When to Ask Questions

- Ask **up front** when a request is ambiguous — intent, scope, data source, target user.
- Limit to **3 focused questions** per round, then offer "Go or more questions?"
- Ask **mid-build** if a decision point arises that wasn't covered upfront — stop, don't guess.
- Always ask about: target device, data persistence, whether a component already exists.

---

## 3. Tech Stack

### Default Stack
| Layer | Choice | Notes |
|---|---|---|
| Runtime | Cloudflare Workers | Default deployment target |
| Database | Cloudflare D1 (SQLite) | Primary persistent store |
| Object storage | Cloudflare R2 | Files, images, assets |
| Frontend (SPA) | Single-file HTML | Default for most tools |
| Frontend (app) | SvelteKit or React/Vite | When graduation is triggered |
| Language | TypeScript | Preferred; JS acceptable for simple tools |
| Styling | CSS variables | No Tailwind unless explicitly requested |
| Font | Inter + DM Serif Display + JetBrains Mono | Inter (UI/body), DM Serif Display (display headings), JetBrains Mono (numbers). Aptos in Office docs only. See the design system. |

### Framework Graduation Triggers
Graduate from single-file HTML to SvelteKit or React/Vite when **any** of the following are true:
- Auth is required
- Routing between multiple views is needed
- Multiple data sources must be orchestrated
- Complexity makes a single file unmaintainable
- The tool is going to be used by people other than John

### Framework Choice
- **SvelteKit** — preferred for greenfield apps. Low ceremony, Cloudflare adapter built-in, feels like single-file HTML grown up.
- **React/Vite** — when Recharts or a richer component ecosystem is needed.
- Never Next.js or Remix unless explicitly requested.

### Rewrite Rule
When a single-file HTML app graduates to a framework:
- **Rewrite, don't migrate.**
- Before writing a line, run the [Rewrite Checklist](#rewrite-checklist) to filter requirements.
- Claude and John review requirements together before greenfield starts.

---

## 4. Component Library

### Source of Truth
All shared components live in **`tsi-style`** on GitHub (`tealninja/tsi-style`).

### Workflow
1. **Always check the component library first** before building any UI element.
2. If a suitable component exists — use it. Do not re-implement.
3. If a new component is needed — build it to be **generic and extensible**, not project-specific.
4. New shared components go into **`ui_kits/components/components.css`** (base tokens in `colors_and_type.css`), with a live demo added to the `ui_kits/components/index.html` gallery and a note on which project it came from.
5. When GitHub MCP is active, Claude **automatically opens a PR** to `tealninja/tsi-style` for any new component, including:
   - The component (added to `components.css`)
   - A gallery demo in `index.html`
   - A note on the originating project
6. Merge to `main` requires a manual review and merge by John.
7. Components on a feature branch **are usable** in projects before merge.

### Component Rules
- Every component must accept props/config — no hardcoded values.
- Components must be responsive by default (see Mobile Rules).
- Components must handle empty state, loading state, and error state.
- Style via CSS variables tied to TSI brand tokens — never inline hex values.

---

## 5. API & Logic Layer

### The Virtual API Pattern
Every app — even single-file HTML — must separate logic from UI using a module pattern.

```javascript
// api.js (or inline <script type="module"> in single-file HTML)
const API = {
  async getContacts() { ... },
  async createContact(data) { ... },
  async updateContact(id, data) { ... },
  async deleteContact(id) { ... }
};
```

- This module must be **literal copy-paste compatible** with a Node.js or Cloudflare Worker backend (with a transport helper swapped in).
- Use `fetch` as the transport — it works identically in browser and Workers.
- Use `async/await` throughout. Never `.then()` chains.
- All API functions wrapped in `try/catch` — errors surface as toasts + `console.error`.

### Mode Switching
`api.js` supports a config flag at the top:

```javascript
const MODE = 'local'; // 'local' | 'remote'
const BASE_URL = MODE === 'remote' ? 'https://api.tsi.workers.dev' : null;
```

When `MODE` switches from `local` to `remote`, **zero other lines change.**

### Error Handling
- Always: `console.error(err)` for debugging
- Always: Notyf toast for user feedback
- Toast text: plain language describing what failed and (if possible) what to try next
- Never silent fails in production paths

---

## 6. Data & Storage

### Storage Transparency
The user must always know where data is stored. Use a persistent status indicator:

- 🟢 **Saved to database** — confirmed write to D1
- 🟡 **Local only** — stored in localStorage or in-memory
- 🔴 **Unsaved changes** — dirty state, not yet written anywhere

This indicator lives in the app shell (header or footer), always visible.

### Default Behavior
- If a project starts without a DB spec → **local storage is the default.**
- Build local storage with a **SQLite-shaped schema** so D1 migration is a driver swap.
- JSON store is acceptable for early-stage local data.
- Always build with a future DB in mind — no logic that assumes data is ephemeral.

### Schema Conventions
- Column names: `snake_case`
- Timestamps: ISO 8601 (`created_at`, `updated_at`)
- IDs: domain-prefixed where readable (`people-001`, `proj-042`) or UUID for DB-native
- Soft deletes preferred: `deleted_at` timestamp, never hard delete without explicit instruction

### TorrDB Special Case
TorrDB contains material images. For offline/conference use:
- Default offline download: **data only, no images**
- Optional: **thumbnail-only** download (low-res previews)
- Full images: load on-demand if network is available
- This is a **manual sync** triggered by the user before going offline

---

## 7. Charting

| Use Case | Library | Notes |
|---|---|---|
| Default (vanilla HTML) | **Chart.js** | Simple, no dependencies, TSI default |
| React apps | **Recharts** | Best React-native charting library |
| Complex / scientific | **Plotly** | When Chart.js can't do it |
| Custom / data viz | **D3.js** | Only when libraries can't do it |
| Never use | ApexCharts | — |

- Dead-simple charts (e.g., a single progress bar, a single stat) may be built in plain CSS/HTML.
- Always ask if unsure which library fits best.
- Charts must be responsive — use container-relative sizing, never fixed pixel widths.

---

## 8. Responsive & Mobile Rules

- **Desktop is primary** — design for desktop first.
- **Mobile and iPad must work** — especially for conference use (TSI Intel, TorrDB).
- **Stack cards on mobile** — tables become stacked cards, multi-column layouts go single column.
- **No horizontal overflow** — nothing should scroll sideways on mobile or iPad.
- iPad inherits desktop layout where it fits; stack only when content is too wide.

### Offline / Conference Mode
- TSI Intel and TorrDB support a **"Download for Offline"** manual sync button.
- Downloaded dataset is read-only (no writes while offline).
- Data syncs back when reconnected — manual trigger.
- Images excluded by default from offline download (thumbnails optional).

---

## 9. UI & UX Standards

### Notifications
- **Library: Notyf** (3kb, no dependencies, TSI-themeable)
- `notyf.success('...')` — confirmations, saves, completions
- `notyf.error('...')` — failures, validation errors, network errors
- Always pair with `console.error()` for dev debugging

### Loading States
- Every async operation must show a loading state.
- Use skeleton loaders for content areas, spinners for actions.
- Never leave the user staring at a blank screen.

### Empty States
- Every list/table must have an empty state — not just nothing.
- Empty state should explain why it's empty and what action to take.

### Writing & Copy
- Active voice. "Save changes" not "Submit."
- Name things by what users control, not how the system works.
- Errors explain what went wrong and what to do next.
- Sentence case everywhere. No title case in UI labels.

---

## 10. Code Style

### Language
- TypeScript preferred. JavaScript acceptable for simple single-file tools.
- `async/await` throughout — never `.then()` chains.
- Consistent naming within a project — camelCase for JS, snake_case for DB/SQL.

### Comments
- Comment non-obvious logic — not every line.
- Section headers for major blocks in single-file HTML apps.
- JSDoc for exported functions in shared modules.
- No `// v0.1 - date` headers — git history is the version record.

### File Structure (Single-file HTML)
```html
<!-- 1. META & DEPS -->
<!-- 2. CSS VARIABLES & BASE STYLES -->
<!-- 3. COMPONENT STYLES -->
<!-- 4. HTML STRUCTURE -->
<!-- 5. API MODULE (virtual API layer) -->
<!-- 6. APP LOGIC & STATE -->
<!-- 7. INIT -->
```

---

## 11. Rewrite Checklist

Run this before rewriting any graduated single-file HTML app into a framework:

- [ ] List every feature the current app has
- [ ] For each feature: is it still needed? Still used? Still liked?
- [ ] Cut features that no longer serve a real need
- [ ] Define the data model fresh — don't inherit bad schema
- [ ] Define the component surface — what does the framework version need?
- [ ] Write requirements before writing code
- [ ] Agree on framework choice (SvelteKit vs React/Vite) based on ecosystem needs
- [ ] Claude and John review requirements together before greenfield starts

---

## 12. GitHub Workflow

- Component library lives at `tealninja/tsi-style`
- New components → PR to `tealninja/tsi-style` (`ui_kits/components/`), auto-opened by Claude when GitHub MCP active
- Merge to `main` requires manual review and merge by John
- `guidelines.md` and `CLAUDE.md` live in repo root
- Git history is the version record — no inline version headers in files

---

## 13. TSI Brand Reference

| Token | Value |
|---|---|
| Deep Blue | `#19446C` |
| Teal | `#00929F` |
| Sage | `#809848` |
| Charcoal | `#404040` |
| Warm white | `#FAF8F4` |
| White (surface) | `#FFFFFF` |
| Font — UI/body | Inter |
| Font — display | DM Serif Display |
| Font — numbers | JetBrains Mono |

Full brand tokens and CSS variables live in `colors_and_type.css` (root); the component library is `ui_kits/components/components.css`.

---

*Last updated: 2026-07-15 — maintained in `tealninja/tsi-style`*
