---
description: Presentation-layer evaluation — responsive layout, theming, i18n, design system tokens. Apply when scoring frontend readiness or reviewing visual / layout / theming code.
---

# Presentation Layer (§1, §3, §4, §9)

Everything users see — layout responsiveness, theme switching, translated strings, and the component / token system underneath.

---

## §1 — Responsive + breakpoints (max 8)

**Look at:**
- `<meta name="viewport">` in document head
- Breakpoint definitions (Tailwind `theme.screens`, MUI `theme.breakpoints`, CSS `@media`)
- CSS Grid / Flex usage in layout shell
- Density modes (Comfortable / Compact) and whether they persist
- Fixed-width containers (`max-width: 1440px` without responsive fallback is a tell)

| Band | Score | Evidence pattern |
|---|---|---|
| 0 | 0 | No responsive logic. Fixed-width container with no media queries |
| Low | 2-3 | Mobile baseline only. No tablet / desktop adjustments |
| Mid | 4-6 | Mobile-first present; tablet + desktop breakpoints declared in Tailwind/MUI/CSS; data-heavy views widen at FHD+ |
| High | 7-8 | All breakpoints up to 4K covered; density modes (Comfortable / Compact) persisted in user prefs; no fixed-width container |

---

## §3 — Theming light/dark (max 6)

**Look at:**
- CSS custom properties on `:root` (or framework token system)
- `data-theme` attribute toggle on `<html>` or `<body>`
- `prefers-color-scheme` media query / `matchMedia` listener
- Token file (single source — `theme.ts`, `tokens.json`, `tokens.css`)
- Persistence (user profile field, `localStorage`)
- SVG logos using `currentColor` (not hard-coded fills)

| Band | Score | Evidence pattern |
|---|---|---|
| 0 | 0 | One hardcoded theme. No tokens |
| Low | 1-2 | Two themes via class toggle. No system mode. Colors duplicated across components |
| Mid | 3-4 | Tokens-driven via CSS variables or theme provider; `data-theme` switch; persisted on user profile or `localStorage` |
| High | 5-6 | All of Mid + `prefers-color-scheme` listener with live update + single token file as source of truth + SVG `currentColor` logos + dark/light parity verified visually |

---

## §4 — i18n catalogue (max 6)

**Look at:**
- Locale catalogue files (JSON / PO / TS exports under `locales/` or `i18n/`)
- Namespaced keys (`common.save`, `invoices.list.title`) vs. flat keys
- Fallback chain configured in the i18n lib
- ICU MessageFormat usage for plurals and selects
- CI key parity script (catch missing translations in other locales)
- Logical CSS properties (`margin-inline-start` not `margin-left`) for RTL safety

| Band | Score | Evidence pattern |
|---|---|---|
| 0 | 0 | Strings hardcoded in components |
| Low | 1-2 | Catalogue file for one locale only; flat keys |
| Mid | 3-4 | Namespaced keys; fallback locale configured; key parity script exists |
| High | 5-6 | All of Mid + ICU plural rules used where appropriate + RTL-safe logical properties + CI key-parity gate that fails the build on drift |

**Note:** for internal-only apps with a single locale, this category may legitimately score Low — record that as a deliberate choice, not a gap.

---

## §9 — Design system + tokens (max 8)

**Look at:**
- Chosen pattern — headless library (Radix, React Aria), styled library (MUI, Mantine, Ant), or hybrid (shadcn/ui)
- Token file with required keys: `surface`, `text`, `border`, `accent`, `state` (hover/active/disabled), `spacing`, `radius`, `shadow`
- Component coverage — Button, Input, Select, Dialog, Snackbar, Table, Tabs, Tooltip, etc.
- A `/styleguide` route or Storybook (or equivalent showcase)
- Whether components are imported from the system or hand-rolled per page

| Band | Score | Evidence pattern |
|---|---|---|
| 0 | 0 | Atoms built from scratch per view. No tokens |
| Low | 2-3 | One headless or styled lib + ad-hoc styles. No token file |
| Mid | 4-6 | Library + token file with required keys (surface / text / border / accent / state / spacing / radius / shadow) |
| High | 7-8 | All of Mid + 20+ shared atoms covered (Button, Input, Select, Dialog, Snackbar, Tabs, Tooltip, Avatar, Badge, Skeleton, Drawer, Menu, etc.) + `/styleguide` route or Storybook + consistent application across views |

**Cross-ref:** Table-specific design rules → `writing-frontend-code/table-design.md`. Loader and message components → `writing-frontend-code/feedback-patterns.md`.
