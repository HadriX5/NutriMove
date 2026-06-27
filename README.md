# NutriMove

NutriMove is a web-based SPA that unifies training planning and nutritional management in a single interface. Users build their weekly workout schedule on a drag-and-drop calendar and receive automatic nutritional adjustments through a simulated AI assistant (no external AI backend — all recommendation logic runs entirely on the front-end).

---

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Framework | Vue 3 (Composition API) |
| Routing | Vue Router 4 |
| State management | Pinia 2 |
| Build tool | Vite 5 |
| Icons | Material Symbols Rounded (CDN) |
| Fonts | Syne + DM Sans (Google Fonts) |
| CSS | Custom CSS only — no external CSS framework |
| Charts | Pure CSS bar charts — no charting library |

## Key Features

- **Unified weekly calendar** — sessions and nutrition rows displayed side by side for every day of the week.
- **Drag-and-drop session planning** — drag sessions from a preset library onto calendar cells; the nutrition plan recalculates automatically.
- **Simulated AI assistant** — two interaction patterns: a contextual popover (after editing a high-intensity session) and a bottom drawer (for full-week nutritional review). All logic is front-end only.
- **Six main views** — Dashboard, Sessions, Meals, Advice, Progress, Profile — plus Login and Signup.
- **Toast notification system** — four variants (success, warning, error, info) with animated entry/exit.
- **Responsive layout** — collapsible sidebar on desktop, bottom navigation bar on mobile (< 768 px).
- **Accessibility target** — WCAG 2.1 AA (keyboard navigation, ARIA roles, focus trapping in modals, `prefers-reduced-motion` support).

## Build & Run

**Requirements:** Node.js (any LTS version) and npm.

```bash
# 1. Install dependencies
npm install

# 2. Start the development server (opens the browser automatically)
npm run dev

# 3. Build for production
npm run build

# 4. Preview the production build locally
npm run preview
```

The dev server starts at `http://localhost:5173` by default (Vite default).

---

## Authors

A project by **Adrià Suárez Batllori** ([@HadriX5](https://github.com/HadriX5)), with collaboration from **Albert Marín** ([@MalbertMB](https://github.com/MalbertMB)).

---

Full technical / UX specification: [INFORME.md](./INFORME.md)
