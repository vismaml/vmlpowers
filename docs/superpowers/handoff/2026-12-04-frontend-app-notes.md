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
