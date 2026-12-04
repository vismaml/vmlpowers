---
name: writing-e2e-tests
description: Use when writing, reviewing, or refactoring Playwright end-to-end tests for a React/Next.js frontend; when creating an `e2e/` suite; when editing `e2e/**/*.spec.ts`, `e2e/**/*-helpers.ts`, `e2e/**/*-fixtures.ts`, or `playwright.config.ts`; when the prompt mentions e2e, end-to-end, playwright, spec, or page.route; or when answering "how do we structure e2e tests here". Reference-only - for the wider testing rubric, see `evaluating-frontend-readiness/testing.md`.
---

# Frontend E2E Testing — Playwright Conventions

## Scope vs `evaluating-frontend-readiness/testing.md`

`evaluating-frontend-readiness/testing.md` scores **whether** a suite exists and hits the pyramid (unit + MSW-integration + E2E). This skill defines **how** the E2E layer is structured and written. If the two overlap, treat this file as the concrete E2E convention; the rubric stays the neutral scorer.

**No MSW in e2e.** MSW is for the integration layer (component + real fetch). At the e2e layer, network is intercepted with `page.route` — see `mocking.md`.

## Critical Rules (Always Follow)

### Suite Layout
- Every e2e suite lives under `e2e/` at the app root. Each spec has a sibling `-helpers.ts` (mock registration + navigation) and `-fixtures.ts` (typed response shapes). Shared helpers/fixtures are allowed only when a whole area is covered by a single spec.
- `test.describe` wraps the file, one per file. Stock `import { test, expect } from "@playwright/test"`.
- **No Page Object Model, no `test.extend`, no MSW.** Shared logic = plain async helper functions.
- See `structure.md`.

### Hermetic Boot
- Dedicated port for the e2e dev server (not the default dev port) — set in `playwright.config.ts` `webServer.command` and `use.baseURL`.
- `.env.e2e` file loaded by the config into `webServer.env`; it activates the app's auth seam and provides any dummy config the app requires at import time.
- **Auth: use the app's env-gated E2E seam. Never write a real login.** Every spec asserts the seam worked (dashboard visible AND "Sign in" absent).
- See `structure.md`.

### Mocking
- Mock **every** backend call at the network boundary with `page.route(GLOB, route.fulfill)`. Every URL glob is exported as an uppercase `*_GLOB` constant from helpers.
- Mock function signature: `mock<Area>(page, options?)` where `options` supports `body` OR `resolver(requestBody) → body`, `status`, `delayMs`. `status >= 400` returns an error envelope.
- For refetch / no-refetch assertions, the mock function returns a mutable `counts` object it mutates in each route handler.
- See `mocking.md`.

### Locators
- **Semantic first**: `getByRole({ name, exact })`, `getByText(..., { exact })`, `getByPlaceholder`. Use `exact: true` whenever the target string is a substring of another visible string.
- `getByTestId` + `data-testid` attributes only for **non-semantic** widgets (charts, skeletons, chart-derived bars, filter cards, drift crumbs) and for enumerated items via prefix match (`[data-testid^="hist-bar-decile-3-"]`).
- Scope duplicates: `page.locator("tbody").getByText(...)`, `page.getByRole("dialog").getByRole("checkbox", ...)`.
- See `locators.md`.

### Assertions
- Web-first, auto-retrying: `await expect(locator).toBeVisible() / toHaveCount(n) / toHaveText(...)`. Never wrap in a manual poll.
- Request-shape assertions via `page.waitForRequest(predicate)` where the predicate parses `req.postData()`. For refetch counting, `expect.poll(() => counts.x).toBeGreaterThan(before)`. For payload comparisons across a series of requests, `page.on("request")` accumulator.
- `waitForTimeout` is a **negative-assertion gate only** ("give it time; assert no new request landed"). Never as a correctness wait.
- Computed styles (bar colours, drift-mode attribute) via `page.evaluate` + `getComputedStyle`, matched as `rgb(r, g, b)`.
- See `assertions.md`.

### MUI Quirks
- Click the label / row, not the visually-hidden `<input type="checkbox">`. Same for radios.
- Nudge MUI sliders with keyboard (`ArrowLeft` / `ArrowRight`) — no drag math.
- Open MUI `<Select>` by clicking the sibling `combobox` div, not the hidden native input.
- Use `dispatchEvent("click")` when the target is functionally correct but visually covered by a docked nav / sticky header.
- Freeform tag inputs: `fill(value)` + `press("Enter")` to commit.
- See `mui-quirks.md`.

### Cross-Platform (macOS local ↔ Linux CI)
- Tests must pass identically on both OSes: authored/debugged on **macOS**, gated on **Linux CI**. A pass on only one is a broken test.
- **Primary chord** (paste/copy/select-all/save): use Playwright's `press("ControlOrMeta+v")` — resolves to `Meta` on macOS, `Control` on Linux. **Never** hardcode `Meta+…` or `Control+…`. `Alt` / `Shift` / `Enter` / arrows / `wheel` are OS-neutral — use as-is.
- **Screenshots are not portable** (font/antialias/canvas rendering differ). Keep `toHaveScreenshot` baselines local-only + gitignored and skip on CI (`ignoreSnapshots: !!process.env.CI`); prefer functional assertions. Only generate CI baselines inside the CI Linux container.
- **Clipboard**: gate the grant on `browserName === "chromium"`; populate via `navigator.clipboard.writeText`, paste with `ControlOrMeta+v`.
- **CI timing**: size `timeout` to the worst-case CI run (contention: shared dev server, coverage, parallel canvas contexts), not local speed. Never `waitForTimeout` to mask CI slowness.
- **Coordinate clicks**: Linux classic scrollbars occupy layout width (macOS overlay scrollbars don't) — offset from `boundingBox()`, don't click page-absolute `{ x, y }` inside scroll containers.
- **Timezone/locale**: pin `TZ` + `LANG` in `webServer.env` — CI defaults to UTC/`C`; date masks, formatted dates/currency, and `localeCompare` sorting otherwise diverge from a Mac.
- **Fonts**: missing CI fonts change text *metrics* (width/wrap/ellipsis), not just pixels — install the same fonts or assert on data.
- See `cross-platform.md`.

### App-Specific Adaptations
- The auth seam and dev-server command differ per app (Next.js apps typically use a `NEXT_PUBLIC_*` flag + `next dev`; Vite SPAs typically use an `import.meta.env.VITE_*` flag + `localStorage` + `vite`). Wire the equivalent seam and boot command in your app's `playwright.config.ts`. Each app documents its concrete seam in its own CLAUDE.md / e2e/README.md.
- **SSR-auth apps need the seam wired in every gate layer** (client provider + middleware + server session read + protected layout), always paired with a build-env guard (`NODE_ENV !== "production"`) so a leaked env var cannot bypass auth in prod. Also add a security suite (`*.security.spec.ts`) that runs the real gate with the seam OFF via a second env file + Playwright project.
- Canvas-heavy views (image annotators, PDF renderers) cannot be asserted functionally through the DOM — visual/screenshot assertions are legitimate for those specific views only.
- See `app-adaptations.md`.

## Detailed Reference

- `structure.md` — directory layout, file naming, hermetic boot (config + `.env.e2e` + `.env.e2e.gate` for dual-mode SSR-auth), CI knobs
- `mocking.md` — `page.route` + `route.fulfill`, options object, resolver pattern, `counts` for refetch, error retry
- `locators.md` — semantic priority, `data-testid` when semantic fails, scoping duplicates, prefix match
- `assertions.md` — web-first asserts, `waitForRequest`, `expect.poll`, `page.on("request")`, `getComputedStyle`, allowed `waitForTimeout` use
- `mui-quirks.md` — hidden inputs, sliders, `<Select>`, occlusion, Autocomplete
- `cross-platform.md` — macOS-local ↔ Linux-CI portability: `ControlOrMeta` modifier, OS-specific screenshot baselines, clipboard permission gating, CI timing budget
- `app-adaptations.md` — Next.js (SSR-auth: multi-layer seam + security specs) vs Vite (client-only) seam, canvas views, screenshot exception
