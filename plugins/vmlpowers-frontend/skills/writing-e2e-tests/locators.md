---
description: Locator strategy — semantic first (getByRole/getByText/getByPlaceholder with exact), `data-testid` only for non-semantic widgets, scoping duplicates, prefix match for enumerated items. Apply when writing or reviewing e2e selectors.
---

# Locators

## Priority Order

1. **`getByRole(name, { exact })`** — highest priority; ties the test to accessibility semantics rather than implementation.
2. **`getByText(..., { exact })`** — for labels, KPI numbers, status copy that has no ARIA role of its own.
3. **`getByPlaceholder`** — for free-text inputs whose accessible name is only the placeholder.
4. **`getByTestId` + `data-testid`** — only for non-semantic widgets (charts, skeletons, chart-derived bars, filter cards, drift crumbs) and enumerated items via prefix match.
5. **`page.locator(css)`** — last resort for MUI-internal selectors (e.g. `.MuiSlider-root input[type='range']`) or when the semantic role is unreachable.

## `exact: true` Whenever a Substring Would Collide

`getByText` and `getByRole({ name })` default to **case-insensitive substring**. When the target text is a substring of surrounding copy — e.g. `"DOCUMENTS"` is inside `"documents with feedback"` — pass `{ exact: true }`:

```ts
await expect(page.getByText("DOCUMENTS", { exact: true })).toBeVisible();
await expect(page.getByText("FEEDBACK RATE", { exact: true })).toBeVisible();
await expect(page.getByText("documents with feedback", { exact: true })).toBeVisible();
```

Applies equally to `getByRole("option", { name: "Invoice", exact: true })` — MUI lists frequently contain both `"Invoice"` and `"Invoice reminder"`.

## Scoping Duplicates

When the same visible string appears in multiple regions, scope the locator to the nearest semantic ancestor:

```ts
// Error banner renders once per loading region — scope with .first().
await expect(page.getByText("Something failed. Please try again later.").first()).toBeVisible();
```

```ts
// Only the tbody row should match — not the sidebar chip with the same label.
await expect(page.locator("tbody").getByText("Order Number", { exact: true })).toBeVisible();
```

```ts
// Interact only with the dialog's controls.
const dialog = page.getByRole("dialog");
await dialog.getByRole("checkbox", { name: "Document Type", exact: true }).check();
await dialog.getByRole("button", { name: "Apply Changes" }).click();
```

Prefer scoping over `.nth(n)` — index positions rot when the layout changes.

## `data-testid` Rules

Use `data-testid` when there is no accessible role that uniquely names the element:

- **Charts and their internals** — no ARIA for SVG bars or Nivo stack keys. Example: `data-testid="histogram-chart-wrapper"`, `data-testid="hist-bar-decile-3-20+"`.
- **State attributes on the same element** — pair a `data-testid` with a `data-*` attribute for behavioural assertions: `page.getByTestId("histogram-chart-wrapper").toHaveAttribute("data-drift-mode", "true")`.
- **Non-semantic containers** — filter card, drift crumb, drift-back link, etc.: `data-testid="filter-card"`, `data-testid="drift-crumb-current"`.
- **Enumerated items** — `data-testid^="hist-bar-decile-{d}-"` and iterate with a prefix match:
  ```ts
  for (let d = 0; d < 10; d++) {
    await expect(page.locator(`[data-testid^="hist-bar-decile-${d}-"]`).first()).toBeAttached();
  }
  ```
- **Native inputs whose accessible name is not unique enough** — e.g. two MUI Autocomplete inputs on the page. Tag one with `data-testid="dataset-type-select"` so the helper can target it precisely.

**Do not** add `data-testid` to elements that already have a stable role + name. That path breaks accessibility feedback (a broken role goes unnoticed by the test) and doubles the maintenance surface.

## `toBeAttached` vs `toBeVisible`

Playwright treats zero-height elements as hidden. Stacked charts (Nivo, Recharts) emit a `<rect>` per key per column, and empty segments have height 0 — asserting `toBeVisible` on them would fail even when the column is correctly rendered. Assert `toBeAttached` (present in the DOM) instead:

```ts
await expect(
  page.locator(`[data-testid^="hist-bar-decile-${d}-"]`).first(),
).toBeAttached();
```

## Locator Anti-Patterns

- `page.locator("text=/…/i")` in place of `getByText` — loses the semantic-first discipline and defaults to fuzzy matching.
- Chained `.locator("div").locator("div")` — brittle; use `getByRole("dialog").getBy…` instead.
- `.nth(N)` unless N is truly the semantics ("second page") — order changes.
- Testing what the test framework is testing: `getByTestId("submit-btn")` when `getByRole("button", { name: "Save" })` works. Roles first.
