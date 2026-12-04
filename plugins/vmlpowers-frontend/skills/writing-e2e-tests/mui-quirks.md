---
description: MUI-specific interaction quirks — click labels not hidden checkboxes, keyboard-nudge sliders, open Select via sibling combobox, dispatchEvent for occluded elements, Autocomplete freeSolo commit. Apply when driving MUI components from e2e tests.
---

# MUI Interaction Quirks

MUI's DOM shape is often not what its `Checkbox` / `Slider` / `Select` APIs suggest. These are the patterns that survive.

## Hidden `<input type="checkbox">` — Click the Row/Label Instead

`<Checkbox>` renders a visually-hidden native `<input>` plus a clickable ripple layer. Calling `.check()` on the hidden input is fragile — the click point often lands under a docked nav drawer, a sticky header, or the ripple layer. **Click the label / row** the user would click:

```ts
// GOOD — matches user interaction, avoids hidden-input flakiness.
await page.getByTestId("normalize-checkbox-row").click();

// BAD — hidden input, click may be intercepted.
// await page.locator("input[name='normalize']").check();
```

Same applies to `<Switch>` and radio-in-row patterns. Ship a `data-testid` on the row wrapper (`data-testid="drift-checkbox-row"`) so tests can target it cleanly.

## MUI `<Slider>` — Keyboard-Nudge, No Drag Math

Drag math is fragile and depends on the viewport width. Focus the underlying `input[type="range"]` and press arrow keys:

```ts
const slider = page.locator(".MuiSlider-root input[type='range']");
await slider.focus();
await slider.press("ArrowRight");
await slider.press("ArrowRight");
```

The keyboard step is the MUI-configured `step` (or `1` if unset). This is the same signal the a11y spec requires, so it's stable.

## MUI `<Select>` — Open via the Sibling `combobox` Div

`<Select>` renders as a visually-hidden native `<input>` (the form value) plus a sibling `<div role="combobox">` (the interactive surface). Clicking the hidden input does nothing. Target the combobox sibling — either directly by role+name, or by an accessible sibling walk when the hidden input carries the `data-testid`:

```ts
// Direct — when the combobox has a stable accessible name.
await page.getByRole("combobox", { name: "View by" }).click();
await page.getByRole("option", { name: "Entropy" }).click();
```

```ts
// Sibling walk — when only the hidden input carries the data-testid.
export async function openMuiSelectByTestId(page: Page, testId: string): Promise<void> {
  await page
    .locator(`[data-testid="${testId}"]`)
    .locator('xpath=preceding-sibling::div[@role="combobox"]')
    .click();
}
```

Close a multi-select by pressing `Escape` after picking:

```ts
await page.getByRole("combobox", { name: "Document Type" }).click();
await page.getByRole("option", { name: "Invoice", exact: true }).click();
await page.keyboard.press("Escape");
```

## MUI `<Autocomplete>` (freeSolo + multiple) — Fill + Enter

Freeform tag inputs commit on `Enter`:

```ts
const tagInput = page.getByPlaceholder("Add tags to filter both panels…");
await tagInput.click();
await tagInput.fill("finance");
await tagInput.press("Enter");
```

The value only becomes part of the form state after the `Enter` press. If the field is debounced (e.g. a 300 ms debounce on a `datasetType` input), the follow-up `waitForRequest` covers the wait — do **not** add `waitForTimeout(300)`.

## Occluded / Off-Screen Clicks — `dispatchEvent("click")`

When the target is functionally correct (the right element, the right handler) but visually covered by a docked drawer, sticky header, or dialog scrim, Playwright's actionability checks will time out. If the fix belongs in the app (raise the target above the drawer), do that. If the test needs to proceed on unchanged app code, dispatch the event directly:

```ts
// The "← All deciles" breadcrumb sits top-left and, once scrolled into view,
// is covered by the docked nav drawer in the test viewport. dispatchEvent fires
// its onClick without hit-testing.
await page.getByTestId("drift-back-all").dispatchEvent("click");
```

Reach for `dispatchEvent` sparingly — it bypasses the exact hit-testing a user would experience. Reserve it for elements where the visual position is a **known** test-viewport quirk and not the assertion under test.

## Dialogs

Scope every interaction to the dialog. `page.getByRole("dialog")` returns the current MUI `<Dialog>`:

```ts
await page.getByRole("button", { name: "Customize fields" }).click();
const dialog = page.getByRole("dialog");
await expect(dialog.getByText("Select fields")).toBeVisible();
await dialog.getByRole("checkbox", { name: "Document Type", exact: true }).check();
await dialog.getByRole("button", { name: "Apply Changes" }).click();
```

Assert `await expect(dialog).toBeHidden()` after the closing action; do not assume the animation is instantaneous — `toBeHidden` retries.

## Quick Reference

| Component | Interaction |
|---|---|
| `Checkbox` / `Switch` / row-of-controls | Click the row / label, not the hidden input |
| `Slider` | `.MuiSlider-root input[type='range']` → focus + `press("ArrowLeft/Right")` |
| `Select` | Click the sibling `combobox` div — either by role+name or via `openMuiSelectByTestId` helper |
| `Select` (multi) | Close with `page.keyboard.press("Escape")` |
| `Autocomplete` (freeSolo) | `fill(value)` + `press("Enter")` |
| Occluded target | `.dispatchEvent("click")` (last resort, comment the reason) |
| `Dialog` | Scope with `page.getByRole("dialog")`, assert `toBeHidden()` after close |
