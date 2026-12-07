---
description: Cross-platform e2e — tests must pass identically on macOS (local dev) and Linux (CI). Use ControlOrMeta not Meta/Control for shortcuts, gate clipboard permissions on chromium, treat toHaveScreenshot baselines as OS-specific, budget CI timing for contention. Apply when a spec uses keyboard modifiers, clipboard, screenshots, or when wiring CI.
---

# Cross-Platform: macOS Local ↔ Linux CI

The suite runs on two OSes: developers author and debug on **macOS**, CI runs on **Linux** (headless Chromium container). A test that passes locally but fails on CI (or vice-versa) is broken. Every OS-dependent surface below has one correct portable form.

**The core rule: never hardcode an OS-specific choice a test framework already abstracts.** Playwright resolves the modifier for you, and screenshots are the one thing it *cannot* make identical across OSes.

## Keyboard Modifiers — `ControlOrMeta`, Never `Meta`/`Control`

The primary chord (paste, copy, select-all, save) is `Cmd` on macOS and `Ctrl` on Linux/Windows. Hardcoding either half breaks the other OS: `Meta+v` pastes locally on a Mac and does nothing in Linux CI.

Playwright ships a special key that resolves per-OS at runtime — **use it**:

```ts
// GOOD — resolves to Meta on macOS, Control on Linux/Windows.
await gridSelector.press("ControlOrMeta+v");
```

```ts
// BAD — Mac-only. Passes locally, silently no-ops in Linux CI.
// await gridSelector.press("Meta+v");
```

A common regression: specs written on a Mac use `Meta+v` and pass locally; migrating every occurrence to `ControlOrMeta+v` fixes CI.

**OS-neutral keys need no abstraction** — `Alt`, `Shift`, `Enter`, `Escape`, arrow keys, and the `wheel` behave the same on both OSes. Only the `Ctrl`/`Cmd` primary chord differs.

```ts
// Fine as-is — Alt/Shift/Enter are identical across macOS and Linux.
await page.keyboard.down("Alt");
await page.keyboard.down("Shift");
await page.keyboard.press("Enter");
```

## Screenshots — Baselines Are OS-Specific, Skip on CI

`toHaveScreenshot` baselines are **not portable**. Font hinting, subpixel antialiasing, and canvas/emoji rendering differ between macOS and headless Linux Chromium, so a macOS-generated PNG will never match a Linux CI render — `maxDiffPixelRatio` cannot absorb whole-glyph reflow.

Recommended resolution:

```ts
// Snapshots are gitignored (local-only, macOS baselines) so CI has nothing
// to compare against; functional assertions in the same specs still run.
ignoreSnapshots: !!process.env.CI,
```

- **Baselines are gitignored** and regenerated locally per developer — they are a local visual sanity check, not a CI gate.
- **`ignoreSnapshots: !!process.env.CI`** turns every `toHaveScreenshot` into a no-op on CI while the functional assertions in the same spec still execute.
- **Prefer functional assertions over visual ones.** A screenshot that only exists to prove "a thing rendered" is better expressed as a DOM/role/text assertion that runs on both OSes. Reserve `toHaveScreenshot` for canvas-heavy views the DOM genuinely cannot express (see `app-adaptations.md`) — and even there, keep it CI-skipped, not CI-gating.

If you must compare screenshots on CI, the only robust path is to **generate baselines on the same OS/container CI uses** (a Linux Playwright docker image), never from a Mac. Until then, keep them local-only.

## Clipboard Permissions — Gate on `browserName`

Clipboard read/write needs an explicit grant, and the permission names are Chromium-specific — Firefox/WebKit reject them. Gate the grant so the spec stays portable if the project matrix ever widens:

```ts
if (browserName === "chromium") {
  await context.grantPermissions(["clipboard-read", "clipboard-write"]);
}
```

Populate the clipboard programmatically rather than via a real copy chord (portable, no OS timing):

```ts
await page.evaluate(() => navigator.clipboard.writeText("ABC\nDEF\nGHI"));
await gridSelector.press("ControlOrMeta+v"); // then paste with the portable chord
```

## CI Timing — Budget for Contention, Not for the Fast Path

Linux CI runs slower and more contended than a warm Mac: one shared dev server, V8 coverage instrumentation, and multiple Chromium canvas contexts. Timing tuned to local speed flakes on CI.

Example `playwright.config.ts` settings:

```ts
retries: process.env.CI ? 2 : 0,          // CI absorbs transient flakes; local fails fast
workers: process.env.CI ? 1 : undefined,  // serialize on CI to cut contention
timeout: 120_000,                          // e.g. canvas specs ~30s uncontended, far more under CI load
```

- Set the per-test `timeout` from the **worst-case CI run**, not the local best case — 120s absorbs contention without masking real logic failures (those surface as assertions well under the bound).
- **Never** reach for `waitForTimeout` to paper over CI slowness — it's a negative-assertion gate only (see `assertions.md`). Use web-first auto-retrying assertions, which already scale with however long the machine takes.
- `forbidOnly: !!process.env.CI`, `retries`, single `workers`, and the `list` reporter are the standard CI knobs — see `structure.md` for the full set.

## Layout — Scrollbars & Coordinate Clicks

Linux Chromium renders **classic scrollbars that occupy layout width**; macOS uses **overlay scrollbars** that take no space. Inside any scroll container the content box is therefore a few px narrower on Linux — and any click issued by absolute coordinate can land on a different target across the two OSes.

Suites that click canvas and grid surfaces by coordinate are directly exposed:

```ts
// Click by absolute position inside a canvas
await page.locator("canvas").nth(1).click({ position: { x: 280, y: 48 } });

// Grid-cell selection inside a scroll container
await gridSelector.hover({ position: { x: 50, y: 120 } });
```

- The fixed viewport (e.g. 1800×1012) removes viewport-size drift but **does not** remove scrollbar-width drift inside a scroller.
- Prefer element-relative math over page-absolute: read `boundingBox()` and offset from it, so a shifted container still resolves correctly.
- Where the app allows, neutralise scrollbars deterministically (hide via CSS in the e2e build, or assert on a surface that doesn't scroll).
- **Watch-out:** raw `position: { x, y }` inside a scroll container is fragile. If a coordinate test passes locally but mis-clicks on CI, scrollbar width is the first suspect.

## Timezone & Locale

CI containers default to **UTC + a `C`/POSIX locale**; a Mac dev box runs the developer's local TZ and regional locale. Anything the app parses or formats by locale/TZ can diverge between the two:

- **Date input masks are locale-shaped.** A spec that types `dateFromInput.pressSequentially("06202025")` is entering `MM/DD/YYYY` (US). If the picker's mask follows a different locale on CI, the same digits parse to a different date and the count/order assertion breaks.
- **Displayed dates / currency / numbers.** Fixtures carry ISO values (`document_date: "2021-01-01"`) that the app renders through locale/TZ formatting; a UTC-vs-local offset can shift a displayed day.
- **`localeCompare` collation** depends on the active locale.

Fix: pin the environment for the dev server so both OSes agree — add to `webServer.env`:

```ts
webServer: {
  command: "npm run start -- --port 3002 --mode e2e",
  env: { TZ: "UTC", LANG: "en-US.UTF-8" }, // both OSes now format/parse identically
  // …
},
```

If the config sets **neither**, the suite inherits the host's TZ/locale — a latent Mac↔Linux divergence waiting on the first date/format/sort assertion that matters.

## Fonts — Metrics, Not Just Pixels

Skipping screenshots handles the *pixel* difference, but missing fonts on the Linux container also change text **metrics**: element width, line wrapping, ellipsis/truncation, and overflow. A `toBeVisible()` on a clipped label, an overflow check, or a `toHaveText` on a wrapped string can flip between OSes even with `ignoreSnapshots` on.

- Install the **same font set** in the CI container that developers have, or
- Assert on the underlying data / accessible name rather than the rendered layout where a metric-sensitive assertion isn't the point of the test.

## Quick Reference

| Surface | Portable form | Broken form |
|---|---|---|
| Primary chord (paste/copy/select-all) | `press("ControlOrMeta+v")` | `press("Meta+v")` / `press("Control+v")` |
| Alt / Shift / Enter / arrows / wheel | Use as-is (OS-neutral) | — |
| Screenshots | Local-only baselines + `ignoreSnapshots: !!process.env.CI`; prefer functional asserts | `toHaveScreenshot` gating CI against macOS baselines |
| Clipboard | `if (browserName === "chromium") grantPermissions([...])` + `navigator.clipboard.writeText` | Ungated grant; real copy chord |
| Timing | `timeout` sized to worst-case CI; auto-retrying asserts | `waitForTimeout` tuned to local speed |
| Coordinate clicks | Element-relative offset from `boundingBox()`; neutralise scrollbars | Page-absolute `{ x, y }` assuming macOS overlay scrollbars |
| Timezone / locale | Pin `TZ` + `LANG` in `webServer.env`; deterministic date masks | Inherit host TZ/locale; US-only date input mask |
| Fonts | Same font set in CI container; assert on data | Rely on text metrics (width/wrap/ellipsis) matching across OSes |

## Common Mistakes

- **`Meta+v` "because it works on my machine."** It works only on your machine. `ControlOrMeta` is a single-token fix — there is no reason to hardcode either half.
- **Committing screenshot baselines.** They bind the suite to one developer's OS. Gitignore them and skip on CI, or generate them in the CI container.
- **Inheriting the host TZ/locale.** A date/currency/sort assertion that passes on a Mac in local time can fail on a UTC CI box. Pin `TZ` + `LANG` on the dev server so the target is fixed, not ambient.
- **Absolute-coordinate clicks that assume overlay scrollbars.** macOS overlay scrollbars take no width; Linux classic scrollbars do. Offset from `boundingBox()` instead of the page.
- **Treating a green local run as proof.** Local (macOS) and CI (Linux) are different targets; the merge gate is the Linux run. If you can't run CI, at least reason through every modifier / screenshot / timing / coordinate / date line against the Linux path before claiming done.
