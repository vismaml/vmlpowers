# Frontend skill app-specific content (handoff)

Passages stripped from the `vmlpowers-frontend` skills so they stay app-agnostic. Source: `claude-van-damme/.claude/skills/frontend-*` (paths below are relative to that directory; line numbers refer to the original files). Each passage is verbatim. Task 8/9 moves them into the owning app repos; Task 10 deletes this file.

## customer-portal-nextjs (vml-frontend)

### frontend-e2e-testing/structure.md:55-57

````
## `playwright.config.ts` — Required Shape

Grounded in `customer-portal-nextjs/playwright.config.ts` (portal head).
````

### frontend-e2e-testing/structure.md:106-127

````
## `.env.e2e` — Default (Seam ON)

Two duties:

1. **Activate the app's E2E auth seam.** Portal: `NEXT_PUBLIC_E2E=true` (`.env.e2e:6`). This flag is read by every seam layer — client provider (`src/context/AuthContext.tsx:70-73`), middleware (`src/middleware.ts:11-17`), server session (`src/lib/auth/session.ts:43-55`) — always paired with a `NODE_ENV !== "production"` guard so a leaked env var cannot bypass auth in prod. See @app-adaptations.md for the seam architecture.
2. **Provide any dummy values the app requires at import time** so it can boot without real credentials. Portal example: dummy Firebase `NEXT_PUBLIC_FIREBASE_*` values so `initializeApp` succeeds (`.env.e2e:7-11`); `NEXT_PUBLIC_ENV_NAME=e2e` because `Header.tsx` renders `GetEnvName().toUpperCase()` unconditionally outside prod (`.env.e2e:12-14`); `FLAGS_PATH=e2e/fixtures/flags.e2e.json` so the SSR flag reader has a deterministic source (`.env.e2e:15`).

If the app crashes on render because an env var is missing, add it here as a dummy — do not weaken the render code.

## `.env.e2e.gate` — Gate Mode (Seam OFF)

Only for SSR-auth apps. **`NEXT_PUBLIC_E2E` is intentionally absent** — every seam layer falls back to its real branch, so middleware + the server layout gate for real. Portal reference (`.env.e2e.gate`):

- Same Firebase / env-name dummies as `.env.e2e` (the app still needs to boot).
- No `NEXT_PUBLIC_E2E`, no seam-mode-only variables (e.g. no `FLAGS_PATH` if the SSR spec that uses it needs the seam).
- Security specs interact with the real gate: they navigate to protected routes and assert a redirect to `/login`, or forge cookies via `context.addCookies` and assert they are rejected — see @app-adaptations.md.

Never mix seam and gate variables into a single file. The switch is at file granularity, driven by `E2E_GATE`.

## CI Considerations

Grounded in `customer-portal-nextjs/e2e/README.md` and the portal `playwright.config.ts`:
````

### frontend-e2e-testing/SKILL.md:75-75

````
- The auth seam and dev-server command differ per app (Next.js portal uses `NEXT_PUBLIC_E2E` + `next dev`; Vite SPAs typically use `VITE_MOCK` + `localStorage` + `vite`). Wire the equivalent seam and boot command in your app's `playwright.config.ts`.
````

### frontend-e2e-testing/app-adaptations.md:13-38

````
If the app has an **SSR auth gate** (Next.js App Router with middleware + a server layout that redirects on missing/invalid session), the seam must be present at **every** layer that participates in the gate — otherwise the test hits a redirect before any client code runs. Portal is the reference SSR shape:

### Next.js — SSR-auth reference (portal)

Three layers all gate on the same env combination: `process.env.NODE_ENV !== "production" && process.env.NEXT_PUBLIC_E2E === "true"`.

1. **Middleware** (`src/middleware.ts:11-17`) — coarse UX redirect. In seam-mode it lets every request through so no request is redirected to `/login` before the layout renders.
2. **Server session read** (`src/lib/auth/session.ts:43-55`) — `getSessionUser()` returns a deterministic `E2E_USER = { email: "e2e@visma.test", admin: true }` (`session.ts:11`) instead of verifying a Firebase ID token from the `session` cookie. This is what `(secure)/layout.tsx` consults through `getRequestUser = cache(getSessionUser)` (`src/lib/auth/request-user.ts:8`).
3. **Client provider** (`src/context/AuthContext.tsx:70-73,190-206`) — `E2E_MODE` short-circuits `onAuthStateChanged`, seeds `currentUser` / `currentProject` / `slToken`. Companion early-returns in `getFirebaseToken` (`:91-102`), the short-lived-token effect (`:158-162`), and the `onIdTokenChanged` cookie-mint effect (`:288-289`) keep every downstream branch dead in E2E mode.

The `NODE_ENV !== "production"` half of the guard is essential: it means a stray `NEXT_PUBLIC_E2E=true` leaking into a production build is dead code at compile time and cannot bypass authentication. `NEXT_PUBLIC_E2E` alone is not enough — always pair it with a build-env guard for anything that touches the security boundary.

`(secure)` **route-group** is the authoritative boundary: every protected page sits physically under `src/app/(app)/(secure)/…`, and its layout does `const user = await getRequestUser(); if (!user) redirect("/login");` (portal `src/app/(app)/(secure)/layout.tsx:11-14`). Middleware is the coarse gate; the layout is the fine gate. In seam-mode both let the request through.

**Session cookie in real (non-E2E) mode.** For context, so tests understand what the seam is bypassing:
- `POST /api/auth/session` writes an httpOnly `session` cookie holding the Firebase ID token (`src/app/api/auth/session/route.ts`, `src/lib/auth/session.ts:25-37`), minted from the client on every `onIdTokenChanged` (`AuthContext.tsx:288-303`).
- `DELETE /api/auth/session` clears it (`session.ts:69-72`), called by `signOut()` (`AuthContext.tsx:123-144`) before a hard navigation to `/login`.
- Middleware short-circuits on `request.cookies.get("session")` presence (`middleware.ts:20`).

Nothing in the e2e suite mints or clears this cookie in seam-mode — the seam bypasses all of it. Security specs (below) mint forged cookies to prove the gate rejects them.

Wire it in `.env.e2e`: `NEXT_PUBLIC_E2E=true` (portal `.env.e2e:6`). `next` inlines `NEXT_PUBLIC_*` at compile time, so the flag is available in both client bundle and (via `webServer.env`) the running dev server.

### Next.js — pre-SSR-auth reference (client-only gate)

If the app has only a client-side auth provider (no middleware, no `(secure)` layout, no session cookie), only step 3 above is required. This is the shape the skill originally documented; portal outgrew it when SSR auth landed.
````

### frontend-e2e-testing/app-adaptations.md:106-106

````
| Vite (annotation-tool class) | `npx vite --port ${PORT}` (or `--host` if the app needs it) | `VITE_*` (compile-time inline) |
````

### frontend-e2e-testing/app-adaptations.md:152-152

````
When the app **evaluates flags server-side** (SSR flag resolution) the flag values must be available to the running dev server, not only mocked in the browser. Portal points the server flag source at a committed fixture through `FLAGS_PATH=e2e/fixtures/flags.e2e.json` in `.env.e2e` (`.env.e2e:15`), and the `flags-ssr.spec.ts` suite asserts on that fixture. Adapt the same pattern for any Next.js flag lib whose reader runs on the server.
````

### frontend-e2e-testing/app-adaptations.md:160-160

````
3. **Cover every downstream token/role check** in the seam so dependent UI does not silently bail (portal example: `getFirebaseToken` had to return a stub, `AuthContext.tsx:91-102`).
````

### frontend-e2e-testing/mocking.md:66-71

````
```ts
interface MockOptions {
  resolver?: (body: AnnotationRequestBody) => AnnotationMetricsResponse;
  status?: number;
  delayMs?: number;
}
````

### frontend-e2e-testing/mocking.md:89-94

````
```ts
await mockAnnotationMetrics(page, {
  resolver: (body) => (body.fields ?? []).includes("OrderNumber") ? withOrderNumber : baseResponse,
});
```
(portal `e2e/qualitycontrol.spec.ts:208-213`)
````

### frontend-e2e-testing/mocking.md:143-149

````
```ts
await mockAnnotationMetrics(page, { status: 502 });
await gotoQualityControl(page);
await expect(page.getByText("Something failed. Please try again later.")).toBeVisible();

// Re-register — the next call now succeeds.
await mockAnnotationMetrics(page, { resolver: () => baseResponse });
````

### frontend-e2e-testing/mocking.md:177-183

````
  ```ts
  const withOrderNumber: AnnotationMetricsResponse = {
    ...baseResponse,
    fieldCorrectnessList: [...baseResponse.fieldCorrectnessList, { field: "OrderNumber", … }],
  };
  ```
  (portal `e2e/qualitycontrol.spec.ts:196-207`)
````

### frontend-evaluation/SKILL.md:136-139

````
## Per-App Context

The monorepo has both **Next.js apps** (server included — `vml-frontend/customer-portal-nextjs`, `homepage`, etc.) and **React-only SPAs** (`vml/js/annotation-tool`). Several categories — state management (§15), forms (§16), API contracts (§18), security headers (§12) — score differently depending on which kind of app. Each topic file calls out the Next.js vs. React-only split where it matters.

````

### frontend-e2e-testing/structure.md:25-25

````
**Shared helpers/fixtures** (`e2e/helpers.ts`, `e2e/fixtures.ts` — no area prefix) are only acceptable when a whole area has a single spec. As soon as a second spec joins the area, split into area-scoped files. Reference: portal has `e2e/helpers.ts` + `e2e/fixtures.ts` for the single `ssn-metrics.spec.ts`, and `e2e/qualitycontrol-helpers.ts` + `e2e/asgt-datasets-helpers.ts` + matching `*-fixtures.ts` for the areas with dedicated shapes.
````

### frontend-e2e-testing/structure.md:69-69

````
Portal's `playwright.config.ts` picks one of two modes from an `E2E_GATE` env flag and flips port, project shape, spec filter, and env file all at once (`playwright.config.ts:69-104`):
````

### frontend-e2e-testing/structure.md:102-102

````
- `webServerEnv(file)` takes the env-file name (portal: `playwright.config.ts:45-67`) so the same loader powers both modes.
````

### frontend-e2e-testing/structure.md:129-129

````
- Set `CI=true` — the config keys off it (`playwright.config.ts:79-81,101`): no `.only`, one retry, `list` reporter, fresh dev server each run.
````

### frontend-e2e-testing/structure.md:140-140

````
Portal's `playwright.config.ts:20-67` inserts an `nvm`-installed Node ≥ 20.9.0 into the `webServer` PATH when the invoking shell's Node is too old for Next 16. Adapt the same pattern only if your app's dev server has a hard minimum-Node requirement that shells commonly miss (IDE launchers, `node@lts` on macOS). Do not port the code verbatim — port the shape:
````

### frontend-e2e-testing/mocking.md:19-19

````
Grounded reference: portal `e2e/helpers.ts:11-60` and `e2e/qualitycontrol-helpers.ts:13,84-127`.
````

### frontend-e2e-testing/mocking.md:60-60

````
(portal `e2e/helpers.ts:27-55`)
````

### frontend-e2e-testing/mocking.md:86-86

````
(portal `e2e/qualitycontrol-helpers.ts:74-122`)
````

### frontend-e2e-testing/mocking.md:118-118

````
(portal `e2e/asgt-datasets-helpers.ts:25-73`)
````

### frontend-e2e-testing/mocking.md:135-135

````
(portal `e2e/asgt-datasets.spec.ts:84-104`)
````

### frontend-e2e-testing/mocking.md:154-154

````
(portal `e2e/qualitycontrol.spec.ts:88-115`)
````

### frontend-e2e-testing/mocking.md:158-158

````
`delayMs` must be **greater than the view's own loading threshold** so the skeleton actually appears. Portal's `useDelayedLoading` waits 500 ms before showing skeletons, so tests use `1500 ms`:
````

### frontend-e2e-testing/mocking.md:168-168

````
(portal `e2e/ssn-metrics.spec.ts:75-88`)
````

### frontend-e2e-testing/mocking.md:174-175

````
- **Types mirror the real server shape**, with a comment naming the server-side source of truth (portal example: `e2e/fixtures.ts:1-9` cites `FeedbackMetricsV2Response.toObject()`; `e2e/asgt-datasets-fixtures.ts:2-8` cites `src/services/asgt/quality-distribution.ts` and `src/services/asgt/datasets.ts`).
- **At minimum a populated success fixture**, plus zero / empty variants as needed. Numbers are chosen so **every displayed value is unique** (see `e2e/qualitycontrol-helpers.ts:37-72` — every percentage lands on a distinct visible string), which lets locators use plain `getByText("12,345")` without collision.
````

### frontend-e2e-testing/mocking.md:190-190

````
- Silently swallowing `JSON.parse` errors on `postData()` **without** falling back to an empty body — the resolver must still respond, otherwise the view hangs (see `e2e/qualitycontrol-helpers.ts:106-113` for the safe pattern: `try { … } catch { /* leave body empty */ }`).
````

### frontend-e2e-testing/mui-quirks.md:20-20

````
(portal `e2e/asgt-datasets.spec.ts:236-244` with the rationale in the comment)
````

### frontend-e2e-testing/mui-quirks.md:22-22

````
Same applies to `<Switch>` and radio-in-row patterns. Ship a `data-testid` on the row wrapper (`data-testid="drift-checkbox-row"` — `e2e/asgt-datasets.spec.ts:250-254`) so tests can target it cleanly.
````

### frontend-e2e-testing/mui-quirks.md:34-34

````
(portal `e2e/asgt-datasets.spec.ts:155-160`)
````

### frontend-e2e-testing/mui-quirks.md:47-47

````
(portal `e2e/asgt-datasets.spec.ts:98-99`)
````

### frontend-e2e-testing/mui-quirks.md:58-58

````
(portal `e2e/asgt-datasets-helpers.ts:86-93`)
````

### frontend-e2e-testing/mui-quirks.md:67-67

````
(portal `e2e/ssn-metrics.spec.ts:118-120`)
````

### frontend-e2e-testing/mui-quirks.md:79-79

````
(portal `e2e/asgt-datasets.spec.ts:41-45`)
````

### frontend-e2e-testing/mui-quirks.md:81-81

````
The value only becomes part of the form state after the `Enter` press. If the field is debounced (e.g. portal's `Datasets.tsx` has a 300 ms debounce on `datasetType`), the follow-up `waitForRequest` covers the wait — do **not** add `waitForTimeout(300)`.
````

### frontend-e2e-testing/mui-quirks.md:93-93

````
(portal `e2e/asgt-datasets.spec.ts:274-280` with the rationale in the comment)
````

### frontend-e2e-testing/mui-quirks.md:108-108

````
(portal `e2e/ssn-metrics.spec.ts:205-213`)
````

### frontend-e2e-testing/app-adaptations.md:60-60

````
await expect(page.getByText("Smartscan Feedback Metrics")).toBeVisible();
````

### frontend-e2e-testing/app-adaptations.md:63-63

````
(portal `e2e/ssn-metrics.spec.ts:24-30`)
````

### frontend-e2e-testing/app-adaptations.md:71-71

````
Security specs live alongside functional specs but use a distinct name suffix (`*.security.spec.ts`) and a helper for forging cookies (portal `e2e/security-helpers.ts:7-14`, exports `seedCookie(context, name, value, baseURL)`).
````

### frontend-e2e-testing/app-adaptations.md:91-91

````
(portal `e2e/auth-gate.security.spec.ts:10-30`)
````

### frontend-e2e-testing/app-adaptations.md:148-148

````
(portal `e2e/asgt-datasets-helpers.ts:32-39,55`)
````

### frontend-e2e-testing/assertions.md:17-17

````
(portal `e2e/qualitycontrol.spec.ts:47`, `ssn-metrics.spec.ts:87`, `asgt-datasets.spec.ts:254`)
````

### frontend-e2e-testing/assertions.md:47-47

````
(portal `e2e/ssn-metrics.spec.ts:11-15,111-121,215-219`)
````

### frontend-e2e-testing/assertions.md:66-66

````
(portal `e2e/asgt-datasets.spec.ts:91-104`)
````

### frontend-e2e-testing/assertions.md:99-99

````
(portal `e2e/ssn-metrics.spec.ts:225-273`)
````

### frontend-e2e-testing/assertions.md:114-114

````
(portal `e2e/ssn-metrics.spec.ts:178-186` and `qualitycontrol.spec.ts:143-151`)
````

### frontend-e2e-testing/assertions.md:126-126

````
(portal `e2e/asgt-datasets.spec.ts:101-102,132-133,161-162`)
````

### frontend-e2e-testing/assertions.md:137-137

````
(portal `e2e/helpers.ts:59`)
````

### frontend-e2e-testing/assertions.md:145-145

````
(portal `e2e/asgt-datasets-helpers.ts:79-80`)
````

### frontend-e2e-testing/assertions.md:159-159

````
(portal `e2e/asgt-datasets-helpers.ts:78-80`)
````

### frontend-e2e-testing/locators.md:24-24

````
(portal `e2e/ssn-metrics.spec.ts:42-48`)
````

### frontend-e2e-testing/locators.md:36-36

````
(portal `e2e/ssn-metrics.spec.ts:96-100`)
````

### frontend-e2e-testing/locators.md:42-42

````
(portal `e2e/qualitycontrol.spec.ts:220-221,243-245`)
````

### frontend-e2e-testing/locators.md:50-50

````
(portal `e2e/ssn-metrics.spec.ts:205-213`)
````

### frontend-e2e-testing/locators.md:58-60

````
- **Charts and their internals** — no ARIA for SVG bars or Nivo stack keys. Portal: `data-testid="histogram-chart-wrapper"`, `data-testid="hist-bar-decile-3-20+"` (see `e2e/asgt-datasets.spec.ts:17,263`).
- **State attributes on the same element** — pair a `data-testid` with a `data-*` attribute for behavioural assertions: `page.getByTestId("histogram-chart-wrapper").toHaveAttribute("data-drift-mode", "true")` (`e2e/asgt-datasets.spec.ts:254`).
- **Non-semantic containers** — filter card, drift crumb, drift-back link, etc.: `data-testid="filter-card"`, `data-testid="drift-crumb-current"` (`e2e/asgt-datasets.spec.ts:170-177,267`).
````

### frontend-e2e-testing/locators.md:67-67

````
  (portal `e2e/asgt-datasets.spec.ts:119-124`)
````

### frontend-e2e-testing/locators.md:81-81

````
(portal `e2e/asgt-datasets.spec.ts:119-124` with the rationale in the comment)
````

### frontend-e2e-testing/structure.md:64-64

````
- **CI knobs** — `forbidOnly: !!process.env.CI`, `retries: process.env.CI ? 1 : 0`, `reporter: CI ? "list" : [["list"], ["html", { open: "never" }]]`. One Chromium project is enough for portal-style suites.
````

### frontend-e2e-testing/structure.md:67-67

````
### Dual-mode (SSR-auth with a security suite) — portal reference
````

### frontend-e2e-testing/structure.md:72-72

````
// playwright.config.ts:69-74
````

### frontend-e2e-testing/structure.md:77-77

````
// playwright.config.ts:85-97
````

### frontend-e2e-testing/structure.md:92-92

````
// playwright.config.ts:98-104
````

### frontend-e2e-testing/mocking.md:73-73

````
await page.route(ANNOTATION_GLOB, async (route) => {
````

### frontend-e2e-testing/mocking.md:77-79

````
  let body: AnnotationRequestBody = {};
  try {
    body = JSON.parse(route.request().postData() || "{}") as AnnotationRequestBody;
````

### frontend-e2e-testing/locators.md:68-68

````
- **Native inputs whose accessible name is not unique enough** — e.g. two MUI Autocomplete inputs on the page. Portal tags one with `data-testid="dataset-type-select"` so the helper can target it precisely (`e2e/asgt-datasets.spec.ts:61-64`).
````

### frontend-e2e-testing/app-adaptations.md:69-69

````
SSR-auth apps have an additional need: prove the gate **rejects the wrong request**, not just that the happy path renders. These tests must run against the **real gate**, i.e. with the seam turned **off**. Portal solves this with a two-mode Playwright config that flips both the env file and the spec selection — see @structure.md for the config shape.
````

### frontend-e2e-testing/app-adaptations.md:105-105

````
| Next.js (portal) | `npx next dev --port ${PORT}` | `NEXT_PUBLIC_*` (compile-time inline) |
````

### frontend-e2e-testing/app-adaptations.md:161-161

````
4. Create `.env.e2e` at the app root with the seam flag plus any dummy config the app requires at import time (Firebase dummies, env-name renders, SSR flag source path, …).
````

## annotation-tool (vml)

### frontend-e2e-testing/app-adaptations.md:40-53

````
### Vite SPAs (annotation-tool class of app)

Vite bundlers use `import.meta.env.VITE_*` and inline at build time. Typical shape:
- Gate on `import.meta.env.VITE_MOCK === "true"` (or app-specific flag). Pair with a `import.meta.env.MODE !== "production"` guard for the same reason `NODE_ENV !== "production"` matters on Next.js.
- Seed `localStorage` at app boot with the current-user / current-project keys the app normally reads after login, using `page.addInitScript`. Example shape (adapt to the actual keys of the app):

  ```ts
  await page.addInitScript(() => {
    window.localStorage.setItem("mock:user", JSON.stringify({ email: "e2e@…", admin: true }));
    window.localStorage.setItem("mock:project", "e2e-project");
  });
  ```
- In `playwright.config.ts`, `webServer.command = \`npx vite --port <PORT>\`` and `webServer.env` carries the `VITE_MOCK=true` flag.
- Vite SPAs typically have no server-side gate, so there is no middleware / server-layout branch to worry about — the client seam alone is enough.
````

### frontend-e2e-testing/app-adaptations.md:106-106

````
| Vite (annotation-tool class) | `npx vite --port ${PORT}` (or `--host` if the app needs it) | `VITE_*` (compile-time inline) |
````

### frontend-e2e-testing/cross-platform.md:21-21

````
(annotation-tool `e2e/purchase-lines-annotate.spec.ts:2495,2584,2661` — paste into the purchase-lines grid)
````

### frontend-e2e-testing/cross-platform.md:28-28

````
This exact migration happened in this repo: the pre-TypeScript specs used `Meta+v` (annotation-tool history, `#461`/`#173`); the TS migration (`#1083`) replaced every occurrence with `ControlOrMeta+v`.
````

### frontend-e2e-testing/cross-platform.md:43-51

````
This repo's resolution (annotation-tool `playwright.config.ts:24-31`):

```ts
// Snapshots are gitignored (local-only, macOS baselines) so CI has nothing
// to compare against; functional assertions in the same specs still run.
ignoreSnapshots: !!process.env.CI,
```

- **Baselines are gitignored** and regenerated locally per developer — they are a local visual sanity check, not a CI gate.
````

### frontend-e2e-testing/cross-platform.md:66-66

````
(annotation-tool `e2e/standard-fields-annotate.spec.ts:124-129`)
````

### frontend-e2e-testing/cross-platform.md:74-74

````
(annotation-tool `e2e/purchase-lines-annotate.spec.ts:2486-2495`)
````

### frontend-e2e-testing/cross-platform.md:80-90

````
Grounded in annotation-tool `playwright.config.ts`:

```ts
retries: process.env.CI ? 2 : 0,          // CI absorbs transient flakes; local fails fast
workers: process.env.CI ? 1 : undefined,  // serialize on CI to cut contention
timeout: 120_000,                          // canvas specs run ~30s uncontended, far more under CI load
```

- Set the per-test `timeout` from the **worst-case CI run**, not the local best case — 120s here absorbs contention without masking real logic failures (those surface as assertions well under the bound).
- **Never** reach for `waitForTimeout` to paper over CI slowness — it's a negative-assertion gate only (see @assertions.md). Use web-first auto-retrying assertions, which already scale with however long the machine takes.
- `forbidOnly: !!process.env.CI`, `retries`, single `workers`, and the `list` reporter are the standard CI knobs — see @structure.md for the full set.
````

### frontend-coding-conventions/ux-laws.md:78-78

````
2. In this repo, check `src/contexts/` for `ErrorSnackbarContext`, `SuccessSnackbarContext`, and similar
````

### frontend-coding-conventions/feedback-patterns.md:76-76

````
**In this repo:** Use `useErrorSnackbar` (from `ErrorSnackbarContext`) and `useSuccessSnackbar` (from `SuccessSnackbarContext`). Do not create a new snackbar implementation:
````

### frontend-e2e-testing/cross-platform.md:34-36

````
await page.keyboard.down("Alt");   // standard-fields-annotate.spec.ts:180
await page.keyboard.down("Shift"); // purchase-lines-annotate.spec.ts:3414
await page.keyboard.press("Enter");// standard-fields-edit.spec.ts:277
````

### frontend-e2e-testing/cross-platform.md:99-99

````
// Bounding-box click by absolute position — standard-fields-annotate.spec.ts:70-78
````

### frontend-e2e-testing/cross-platform.md:102-103

````
// Grid-cell selection inside the scroll container div.dvn-scroller —
// purchase-lines-annotate.spec.ts:2469-2483
````

### frontend-e2e-testing/cross-platform.md:107-107

````
- The fixed viewport (`playwright.config.ts:38` — 1800×1012) removes viewport-size drift but **does not** remove scrollbar-width drift inside a scroller.
````

### frontend-e2e-testing/cross-platform.md:110-110

````
- **Watch-out, not yet mitigated:** the suite currently uses raw `position: { x, y }` inside `div.dvn-scroller`. If a coordinate test passes locally but mis-clicks on CI, scrollbar width is the first suspect.
````

### frontend-e2e-testing/cross-platform.md:116-117

````
- **Date input masks are locale-shaped.** `tasks-sorting.spec.ts:170` types `dateFromInput.pressSequentially("06202025")` — that's `MM/DD/YYYY` (US). If the picker's mask follows a different locale on CI, the same digits parse to a different date and the count/order assertion breaks.
- **Displayed dates / currency / numbers.** Fixtures carry ISO values (`document_date: "2021-01-01"` — standard-fields-annotate) that the app renders through locale/TZ formatting; a UTC-vs-local offset can shift a displayed day.
````

### frontend-e2e-testing/cross-platform.md:130-130

````
The config currently sets **neither** (`playwright.config.ts:50-55`), so the suite inherits the host's TZ/locale today — a latent Mac↔Linux divergence waiting on the first date/format/sort assertion that matters.
````

## Workspace-specific

Statements about "this codebase" whose app is unclear. Most likely app: customer-portal-nextjs (Next.js App Router, `config/`/`services/`, `AuthContext.tsx`) unless noted.

### frontend-coding-conventions/SKILL.md:69-69

````
- `interface` for React component props and context types; `type` for domain objects, unions, intersections, mapped types (existing codebase uses `type` for domain models in `config/` and `services/` — follow the local pattern)
````

### frontend-coding-conventions/SKILL.md:72-72

````
- Avoid `enum` — use `as const` union types instead (codebase is already compliant)
````

### frontend-coding-conventions/SKILL.md:74-74

````
- **Next.js App Router files** (`page.tsx`, `layout.tsx`, `error.tsx`, `loading.tsx`, `not-found.tsx`) **require** `export default` — keep them. All other files: prefer named exports, but default exports are the established pattern in this codebase for components; do not convert existing files without reason
````

### frontend-coding-conventions/typescript.md:2-2

````
description: TypeScript conventions for this codebase — component patterns, type system rules, async, exports. Apply when writing or reviewing any TypeScript/React code.
````

### frontend-coding-conventions/typescript.md:63-63

````
// Domain model — type (matches existing codebase in config/services)
````

### frontend-coding-conventions/typescript.md:168-168

````
- **`useEffect` with async** — always wrap in `try/catch`; the existing codebase has bare fire-and-forget calls in `AnnotationMetrics.tsx` and `AuthContext.tsx` — do not copy:
````

### frontend-coding-conventions/typescript.md:194-194

````
For all other files: default exports are the established pattern in this codebase for components and are acceptable. For brand-new utility modules, helpers, and context files prefer named exports — but do not convert existing default exports without a clear reason.
````
