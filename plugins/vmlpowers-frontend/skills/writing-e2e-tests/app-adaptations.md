---
description: Per-app adaptations — auth seams and dev-server commands differ between Next.js and Vite; SSR-auth apps need the seam wired in every layer (client + middleware + server session); canvas-heavy views and when a screenshot assertion is legitimate. Apply when porting these conventions to a new app or writing tests for canvas-driven views.
---

# App-Specific Adaptations

The conventions in this skill are **portable Playwright patterns**. Two things reliably differ per app: the auth seam wired into the app itself (in an SSR-auth app the seam has multiple layers), and the dev-server boot command. A third — canvas-based views — needs a different assertion strategy on a per-view basis.

## Auth Seam

**Rule:** every app exposes an env-gated seam in its auth code that short-circuits real credentials and yields a deterministic signed-in session. The seam is *inside* the app; the test only sets an env var.

If the app has an **SSR auth gate** (Next.js App Router with middleware + a server layout that redirects on missing/invalid session), the seam must be present at **every** layer that participates in the gate — otherwise the test hits a redirect before any client code runs. Reference SSR shape (names are illustrative):

### Next.js — SSR-auth reference

Three layers all gate on the same env combination: `process.env.NODE_ENV !== "production" && process.env.NEXT_PUBLIC_APP_E2E === "true"` (the `APP_E2E` flag).

1. **Middleware** (`src/middleware.ts`) — coarse UX redirect. In seam-mode it lets every request through so no request is redirected to `/login` before the layout renders.
2. **Server session read** (`src/lib/auth/get-user.ts`) — `getSessionUser()` returns a deterministic `E2E_USER = { email: "e2e@example.test", admin: true }` instead of verifying an ID token from the `session` cookie. This is what the protected layout consults through a cached `getRequestUser`.
3. **Client provider** (`src/context/AuthProvider.tsx`) — an `E2E_MODE` constant short-circuits the auth-state listener and seeds `currentUser` / `currentProject` / token state. Companion early-returns in the token getter, any short-lived-token effect, and the cookie-mint effect keep every downstream branch dead in E2E mode.

The `NODE_ENV !== "production"` half of the guard is essential: it means a stray `NEXT_PUBLIC_APP_E2E=true` leaking into a production build is dead code at compile time and cannot bypass authentication. The flag alone is not enough — always pair it with a build-env guard for anything that touches the security boundary.

A protected **route-group** (e.g. `src/app/(app)/(secure)/…`) is the authoritative boundary: every protected page sits physically under it, and its layout does `const user = await getRequestUser(); if (!user) redirect("/login");`. Middleware is the coarse gate; the layout is the fine gate. In seam-mode both let the request through.

**Session cookie in real (non-E2E) mode.** For context, so tests understand what the seam is bypassing:
- `POST /api/auth/session` writes an httpOnly `session` cookie holding the ID token, minted from the client whenever the ID token changes.
- `DELETE /api/auth/session` clears it, called by `signOut()` before a hard navigation to `/login`.
- Middleware short-circuits on `request.cookies.get("session")` presence.

Nothing in the e2e suite mints or clears this cookie in seam-mode — the seam bypasses all of it. Security specs (below) mint forged cookies to prove the gate rejects them.

Wire it in `.env.e2e`: `NEXT_PUBLIC_APP_E2E=true`. `next` inlines `NEXT_PUBLIC_*` at compile time, so the flag is available in both client bundle and (via `webServer.env`) the running dev server.

Each app documents its concrete seam in its own CLAUDE.md / e2e/README.md.

### Next.js — pre-SSR-auth reference (client-only gate)

If the app has only a client-side auth provider (no middleware, no protected-layout gate, no session cookie), only step 3 above is required.

### Vite SPAs

Vite bundlers use `import.meta.env.VITE_*` and inline at build time. Typical shape:
- Gate on `import.meta.env.VITE_APP_E2E === "true"` (or app-specific flag). Pair with a `import.meta.env.MODE !== "production"` guard for the same reason `NODE_ENV !== "production"` matters on Next.js.
- Seed `localStorage` at app boot with the current-user / current-project keys the app normally reads after login, using `page.addInitScript`. Example shape (adapt to the actual keys of the app):

  ```ts
  await page.addInitScript(() => {
    window.localStorage.setItem("mock:user", JSON.stringify({ email: "e2e@…", admin: true }));
    window.localStorage.setItem("mock:project", "e2e-project");
  });
  ```
- In `playwright.config.ts`, `webServer.command = \`npx vite --port <PORT>\`` and `webServer.env` carries the `VITE_APP_E2E=true` flag.
- Vite SPAs typically have no server-side gate, so there is no middleware / server-layout branch to worry about — the client seam alone is enough.

### Assert the Seam In Every Spec

Whichever seam the app has, **every spec asserts the seam worked** — assert the primary screen renders **and** the login gate is absent:

```ts
await expect(page.getByText("Metrics Dashboard")).toBeVisible();
await expect(page.getByText("Sign in", { exact: false })).toHaveCount(0);
```

Without both assertions, a broken seam silently degrades to "the login screen rendered fine" and every downstream test fails opaquely. On an SSR-auth app, this also catches a middleware or `(secure)` layout that forgot the seam branch — you land on `/login`, not on the dashboard.

## Security Specs — Testing the Gate Itself

SSR-auth apps have an additional need: prove the gate **rejects the wrong request**, not just that the happy path renders. These tests must run against the **real gate**, i.e. with the seam turned **off**. A common solution is a two-mode Playwright config that flips both the env file and the spec selection — see `structure.md` for the config shape.

Security specs live alongside functional specs but use a distinct name suffix (`*.security.spec.ts`) and a helper for forging cookies (e.g. `e2e/security-helpers.ts` exporting `seedCookie(context, name, value, baseURL)`).

Typical assertions:

```ts
test("unauthenticated request to a protected route redirects to /login", async ({ page }) => {
  await page.goto("/");
  await expect(page).toHaveURL(/\/login$/);
});

test("a forged session cookie is rejected by the layout, not trusted by middleware", async ({
  page, context, baseURL,
}) => {
  await seedCookie(context, "session", "forged-garbage-value", baseURL!);
  await page.goto("/");
  // Middleware only checks presence and lets it through; the Node layout's
  // verifySessionCookie rejects it, so we still land on /login.
  await expect(page).toHaveURL(/\/login$/);
});
```

Two things security specs prove that the seam-mode functional suite cannot:
- **Missing session → redirect.** The middleware + `(secure)` layout together must land the user on `/login`.
- **Presence of a session cookie is not enough** — the layout's verification is the security boundary. A forged/garbage cookie must still redirect.

Do not put security-shape assertions in the functional (seam-on) suite. They belong on the real gate.

## Dev-Server Boot

The rest of `playwright.config.ts` (baseURL, dedicated port, `.env.e2e` merge, CI knobs, trace-on-first-retry) is identical across apps. Only two lines change:

| App | `webServer.command` | `.env.e2e` gates |
|---|---|---|
| Next.js | `npx next dev --port ${PORT}` | `NEXT_PUBLIC_*` (compile-time inline) |
| Vite | `npx vite --port ${PORT}` (or `--host` if the app needs it) | `VITE_*` (compile-time inline) |

Never point the e2e config at a production build unless the app specifically ships two behaviours. Test against the same dev server the developer uses locally.

## Canvas-Based Views

Some views are canvas-rendered — image annotators, PDF viewers, chart libraries without SVG output. The `<canvas>` element has no queryable DOM inside; `page.evaluate(() => canvas.toDataURL())` gives you pixels, not structure.

Where possible, **assert on the DOM chrome around the canvas**:
- Toolbars, buttons, mode toggles → `getByRole` / `getByTestId` as normal.
- App-owned state exposed as `data-*` attributes on a wrapper → `expect(wrapper).toHaveAttribute("data-mode", "annotate")`.
- Requests fired by canvas interactions → `page.waitForRequest` predicates on `postData` (see `assertions.md`).

Only when the assertion is genuinely about **rendered pixels** — a bounding box was drawn in the right place, a stroke has the right colour — a screenshot assertion is legitimate:

```ts
await expect(page.getByTestId("annotator-canvas")).toHaveScreenshot("box-drawn.png", {
  maxDiffPixelRatio: 0.01,
});
```

Rules:
- **Screenshot only the canvas element**, not the full page — the layout, header, and any dev-tools panel will drift and mask real regressions.
- Commit the baseline under `e2e/__screenshots__/` and treat updates as a code-review event, not an auto-refresh.
- Prefer `maxDiffPixelRatio` over exact match — subpixel rendering differs across OS.
- Do not screenshot to work around a locator problem — that regresses the whole file to a pixel test.

`evaluating-frontend-readiness/testing.md` still applies: the total number of screenshot tests in a suite should be small (a handful of canvas-specific paths), not the default assertion.

## Feature-Flag / Role Gates

If gated controls only render for a role/flag combination, mock the flag endpoint in the same helper alongside the API mocks:

```ts
const FLAG_ON = { value: true, role: [] as string[], userEmail: [] as string[] };
const ENABLED_FLAGS = {
  quality_distribution_plot_inverting_button: FLAG_ON,
  quality_distribution_normalize_button: FLAG_ON,
  quality_distribution_snapshot_drift_button: FLAG_ON,
};
await page.route(FLAGS_GLOB, async (route) => { await json(route, ENABLED_FLAGS); });
```

The auth seam handles user identity; the flag mock handles per-feature gating. Combine them so a suite covers the same "admin + flags on" scenario every user does.

When the app **evaluates flags server-side** (SSR flag resolution) the flag values must be available to the running dev server, not only mocked in the browser. Point the server flag source at a committed fixture, e.g. `FLAGS_PATH=e2e/fixtures/flags.e2e.json` in `.env.e2e`, and have an SSR flags spec assert on that fixture. Adapt the same pattern for any Next.js flag lib whose reader runs on the server.

## Migration Checklist (Next.js → Vite or Vice-Versa)

When porting these conventions to a new app:

1. **Enumerate every layer of the app's auth gate.** For an SSR-auth Next.js app: client provider + middleware + server session read + protected layout. For a Vite SPA: usually just the client provider.
2. **Wire the seam in each layer**, gated on the app's env-var idiom (`process.env.NEXT_PUBLIC_*` vs `import.meta.env.VITE_*`), paired with a **build-env guard** (`NODE_ENV !== "production"` / `MODE !== "production"`) so a leaked env var cannot bypass auth in prod.
3. **Cover every downstream token/role check** in the seam so dependent UI does not silently bail (example: a `getAuthToken` helper must return a stub in seam mode).
4. Create `.env.e2e` at the app root with the seam flag plus any dummy config the app requires at import time (auth-provider dummies, env-name renders, SSR flag source path, …).
5. Add `playwright.config.ts` at the app root: dedicated port, `baseURL`, `webServer.command` for the app's dev server, `webServer.env` fed from `.env.e2e`.
6. **Assert the seam in every spec** (dashboard visible AND login absent). On SSR-auth apps this also catches a forgotten seam branch in middleware or the server layout — the test lands on `/login` instead of the dashboard.
7. **If the app has an SSR gate**, add a security suite (`*.security.spec.ts`) that runs against the real gate (seam OFF, second env file, second port, second Playwright project) — see `structure.md`.
8. Only *then* start writing the actual test cases against real views.
