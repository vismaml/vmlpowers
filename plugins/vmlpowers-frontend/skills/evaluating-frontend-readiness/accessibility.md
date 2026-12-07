---
description: Accessibility evaluation — WCAG 2.2 AA criteria, semantic HTML, focus, ARIA, target sizes, motion. Apply when scoring frontend readiness or when reviewing any UI for a11y compliance.
---

# Accessibility (§2)

Largest single category in the rubric. WCAG 2.2 AA is the floor.

## §2 — A11y WCAG 2.2 AA (max 12)

**Look at:**
- Semantic HTML — `<button>` / `<a>` / `<nav>` / `<main>` vs. `<div onClick>`
- Visible focus styles — `:focus-visible` rules, no `outline: none` without replacement
- Label association — `<label htmlFor>` + `id`, or wrapping `<label>` around input
- ARIA usage — `aria-label` on icon-only buttons, `aria-live` regions on async error/success messages, `role` only when no semantic element fits
- Skip-to-content link — first focusable element of a page
- Target size — interactive elements ≥ 24×24 px (WCAG 2.2 SC 2.5.8)
- Table semantics — `<th scope="col" | "row">`, `<caption>`
- Forms — every input has a programmatic label; error text linked via `aria-describedby`
- `prefers-reduced-motion` — CSS or JS guards on animation
- Image `alt` — informative for content images, `alt=""` for decorative
- Heading hierarchy — single `<h1>`, no skipped levels
- Automated testing — `axe-core` (jest-axe, @axe-core/playwright) in CI

| Band | Score | Evidence pattern |
|---|---|---|
| 0 | 0 | `<div onClick>` everywhere, no labels, no focus styles, `outline: none` global |
| Low | 3-5 | Some `<button>` and `<label>` usage; no focus management; no `aria-live`; no skip link |
| Mid | 6-9 | Semantic HTML throughout; visible focus ring (`:focus-visible`); `aria-live` on inline error/success messages; tables use `<th scope>`; alt text on all images; heading hierarchy correct |
| High | 10-12 | All of Mid + `axe-core` integrated in test runner + skip-to-content link + interactive targets ≥ 24×24 px (verifiable in CSS or design tokens) + `prefers-reduced-motion` guard on animations + Lighthouse a11y score ≥ 90 in CI |

## Auto-loaded a11y checks to suggest

When working in a component, these are cheap to fix in-place:

- Icon-only button → add `aria-label`
- New error message → wrap in `role="alert"` or render inside `aria-live="polite"` region
- New input → ensure `<label htmlFor>` matches `id`
- New `useEffect` driving animation → check `prefers-reduced-motion`
- Click handler on `<div>` → replace with `<button>` (or add `role="button"` + `tabIndex={0}` + keyboard handlers — but prefer the element)
