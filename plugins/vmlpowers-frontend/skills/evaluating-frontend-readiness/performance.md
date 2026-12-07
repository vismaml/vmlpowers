---
description: Performance evaluation — bundle budgets, code splitting, virtualization, image and media optimization. Apply when scoring frontend readiness or reviewing performance-sensitive code.
---

# Performance (§8, §23)

What ships to the browser, what loads when, and what costs CPU once loaded.

---

## §8 — Performance budgets (max 8)

**Look at:**
- Bundle splitting — route-level `lazy` / dynamic import; heavy libs (charts, editors, PDF) dynamic-imported
- `loading="lazy"` on below-the-fold images
- Font subsetting and `preload` for critical font files
- Virtualization for large grids / lists (`@tanstack/react-virtual`, `react-window`)
- Lighthouse CI configured with budgets (`lighthouserc.js`, `.lighthouserc.json`)
- Bundle-size gate in CI — `size-limit`, `bundlewatch`, or Next.js bundle analyzer with thresholds
- Tree-shaking — no full lodash import (`import _ from 'lodash'`); prefer named imports
- Production source maps generated but not served publicly (uploaded to error tracker — see `observability.md`)

| Band | Score | Evidence pattern |
|---|---|---|
| 0 | 0 | One big bundle; no lazy images; no splits |
| Low | 2-3 | Routes code-split; some lazy images; some named imports for heavy libs |
| Mid | 4-6 | Routes code-split + heavy libraries dynamic-imported + virtualized grids for large data (≥50 rows × ≥30 cols, or any list >500 items) |
| High | 7-8 | All of Mid + Lighthouse CI configured with target ≥ 90 (performance) + bundle-size CI gate (`size-limit` or similar) + font subset + critical font preload + no full-library imports detectable via bundle analysis |

---

## §23 — Image & media optimization (max 4)

**Look at:**
- Explicit `width` and `height` (or aspect-ratio CSS) on every image — prevents Cumulative Layout Shift
- Modern formats — WebP, AVIF; `<picture>` with format fallback, or framework `<Image>` component (Next.js `next/image`)
- Responsive `srcset` for varying display sizes
- `decoding="async"` and `loading="lazy"` for non-critical images
- Video — `preload="metadata"` (not `auto`) for non-critical media; poster image set

| Band | Score | Evidence pattern |
|---|---|---|
| 0 | 0 | `<img>` with no dimensions, no lazy, no format consideration |
| Low | 1 | `loading="lazy"` added but no width/height, no format upgrade |
| Mid | 2-3 | Width/height set on all images (or `next/image` used throughout); WebP/AVIF served via `<picture>` or framework component; `decoding="async"` on below-the-fold images |
| High | 4 | All of Mid + responsive `srcset` for varying viewport sizes + video uses `preload="metadata"` with poster + framework optimization pipeline (Next.js Image, Cloudinary, ImgIX) configured with size budgets |

**Cross-ref:** Image alt text → `accessibility.md` (§2).
