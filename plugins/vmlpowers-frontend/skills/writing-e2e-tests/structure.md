---
description: E2E suite layout and hermetic boot — directory layout, file naming, playwright.config.ts shape, `.env.e2e` (and `.env.e2e.gate` for SSR-auth apps with a security suite), dedicated ports, CI knobs. Apply when starting an e2e suite or editing playwright.config.
---

# Structure & Hermetic Boot

## Directory Layout

```
<app-root>/
  e2e/
    <area>-<view>.spec.ts             # functional spec, runs against the seam
    <area>-<view>-helpers.ts          # mock<Area>() + goto<View>() + *_GLOB
    <area>-<view>-fixtures.ts         # typed response shapes + populated + zero
    <area>.security.spec.ts           # only on SSR-auth apps — runs against the real gate
    security-helpers.ts               # only on SSR-auth apps — cookie/CSRF forgery utilities
    fixtures/                         # optional — committed static JSON for SSR-side lookups
    …
    README.md                         # optional; how to run, CI snippets
  .env.e2e                            # env consumed by the DEFAULT webServer (seam ON)
  .env.e2e.gate                       # env consumed by the GATE webServer (seam OFF), if SSR-auth
  playwright.config.ts
```

**Shared helpers/fixtures** (`e2e/helpers.ts`, `e2e/fixtures.ts` — no area prefix) are only acceptable when a whole area has a single spec. As soon as a second spec joins the area, split into area-scoped files. Example: `e2e/helpers.ts` + `e2e/fixtures.ts` for a single-spec area, and `e2e/orders-helpers.ts` + `e2e/reports-helpers.ts` + matching `*-fixtures.ts` once areas need dedicated shapes.

## Two Kinds of Specs

| Suffix | What it tests | Seam | Server |
|---|---|---|---|
| `*.spec.ts` | Functional behaviour of views | **ON** — seam yields signed-in session | Default webServer, `.env.e2e` |
| `*.security.spec.ts` | The auth gate itself (redirects, forged cookies, CSRF, session lifecycle) | **OFF** — real middleware + server layout run | Gate webServer, `.env.e2e.gate` |

Only apps that ship an SSR-auth gate need the second suite — client-only SPAs collapse both into the single functional suite. See `app-adaptations.md` for the *why* of security specs; this file covers the *how of wiring the config to produce both modes*.

## One `describe` Per File

```ts
import { test, expect } from "@playwright/test";
import { mockMetrics, gotoMetrics } from "./helpers";
import { successResponse } from "./fixtures";

test.describe("SSN metrics dashboard", () => {
  test("renders for a signed-in user (auth seam) instead of the login screen", async ({ page }) => {
    await mockMetrics(page);
    await gotoMetrics(page);
    // …
  });
});
```

- Stock `import { test, expect } from "@playwright/test"`.
- **No** `test.extend`, **no** custom fixtures object, **no** Page Object classes.

## `playwright.config.ts` — Required Shape

Shape below is illustrative; adapt names and ports to the app.

### Single-mode (client-only auth, no SSR gate)

- **Dedicated port** — do not reuse the app's default dev port; a stray `next dev` on `:3000` would silently satisfy `reuseExistingServer`.
- **`baseURL`** on the project's `use` — every spec navigates by relative path (`page.goto("/orders/summary")`).
- **`webServer` block** boots the app itself and receives `.env.e2e` via `env`.
- **CI knobs** — `forbidOnly: !!process.env.CI`, `retries: process.env.CI ? 1 : 0`, `reporter: CI ? "list" : [["list"], ["html", { open: "never" }]]`. One Chromium project is enough for most suites.
- **Trace on first retry** — cheap in normal runs, invaluable on flakes in CI.

### Dual-mode (SSR-auth with a security suite) — reference shape

The `playwright.config.ts` picks one of two modes from an `E2E_GATE` env flag and flips port, project shape, spec filter, and env file all at once:

```ts
const GATE = process.env.E2E_GATE === "1";
const PORT = GATE ? 3101 : 3100;
const BASE_URL = `http://localhost:${PORT}`;

projects: [
  GATE
    ? {
        name: "security",
        use: { ...devices["Desktop Chrome"], baseURL: BASE_URL },
        testMatch: /\.security\.spec\.ts$/,
      }
    : {
        name: "chromium",
        use: { ...devices["Desktop Chrome"], baseURL: BASE_URL },
        testIgnore: /\.security\.spec\.ts$/,
      },
],

webServer: {
  command: `npx next dev --port ${PORT}`,
  url: BASE_URL,
  reuseExistingServer: !process.env.CI,
  timeout: 120_000,
  env: webServerEnv(GATE ? ".env.e2e.gate" : ".env.e2e"),
},
```

- `webServerEnv(file)` takes the env-file name so the same loader powers both modes.
- **Two ports (3100 / 3101), two env files, two Playwright projects, two spec filters.** Running `npm run test:e2e` (or the equivalent) uses the default; running with `E2E_GATE=1` uses the gate mode. CI must run both to cover functional + security paths.
- The security project sets `testMatch`, the functional project sets `testIgnore` — both filter on `\.security\.spec\.ts$`. The two are mutually exclusive so a spec never runs in the wrong mode.

## `.env.e2e` — Default (Seam ON)

Two duties:

1. **Activate the app's E2E auth seam.** Example: `NEXT_PUBLIC_APP_E2E=true`. This flag is read by every seam layer — client provider (`src/.../AuthProvider.tsx`), middleware (`src/middleware.ts`), server session (`src/lib/auth/get-user.ts`) — always paired with a `NODE_ENV !== "production"` guard so a leaked env var cannot bypass auth in prod. See `app-adaptations.md` for the seam architecture.
2. **Provide any dummy values the app requires at import time** so it can boot without real credentials. Examples: dummy auth-provider `NEXT_PUBLIC_*` values so the provider's `initializeApp` succeeds; `NEXT_PUBLIC_ENV_NAME=e2e` when a header renders the environment name unconditionally outside prod; `FLAGS_PATH=e2e/fixtures/flags.e2e.json` so an SSR flag reader has a deterministic source.

If the app crashes on render because an env var is missing, add it here as a dummy — do not weaken the render code.

## `.env.e2e.gate` — Gate Mode (Seam OFF)

Only for SSR-auth apps. **The seam flag (e.g. `NEXT_PUBLIC_APP_E2E`) is intentionally absent** — every seam layer falls back to its real branch, so middleware + the server layout gate for real. Reference shape (`.env.e2e.gate`):

- Same auth-provider / env-name dummies as `.env.e2e` (the app still needs to boot).
- No seam flag, no seam-mode-only variables (e.g. no `FLAGS_PATH` if the SSR spec that uses it needs the seam).
- Security specs interact with the real gate: they navigate to protected routes and assert a redirect to `/login`, or forge cookies via `context.addCookies` and assert they are rejected — see `app-adaptations.md`.

Never mix seam and gate variables into a single file. The switch is at file granularity, driven by `E2E_GATE`.

## CI Considerations

Typical knobs, keyed off the `playwright.config.ts`:

- Set `CI=true` — the config keys off it: no `.only`, one retry, `list` reporter, fresh dev server each run.
- On SSR-auth apps, run **both** modes in CI. Two jobs, one per mode:
  - Functional: `npm run test:e2e` (default; seam ON, port 3100).
  - Security: `E2E_GATE=1 npm run test:e2e` (seam OFF, port 3101).
  Failing either blocks the merge.
- Pin the Playwright container tag to the `@playwright/test` version — mismatched browser/library versions produce silent flakes.
- Upload `playwright-report/` and `test-results/` on failure.
- Type-check separately (`tsc --noEmit`) — the dev server SWC-only pipeline does not type-check.

## Node-Version Fallback (Framework-Specific, Portable Pattern)

A `playwright.config.ts` can insert an `nvm`-installed Node ≥ 20.9.0 into the `webServer` PATH when the invoking shell's Node is too old for Next 16. Adapt the same pattern only if your app's dev server has a hard minimum-Node requirement that shells commonly miss (IDE launchers, `node@lts` on macOS). Do not port the code verbatim — port the shape:
1. Compute the required floor.
2. If the caller's Node meets it, no-op.
3. Otherwise, locate a qualifying Node under `~/.nvm/versions/node`, prepend its `bin/` to `env.PATH`.
4. Fail fast with a clear message if none qualifies — never silently use the wrong Node.
