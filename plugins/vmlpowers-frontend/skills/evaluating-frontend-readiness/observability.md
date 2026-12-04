---
description: Runtime error handling and client observability evaluation — error tracking, source maps, global handlers, structured logs. Apply when scoring frontend readiness or reviewing what's visible about a deployed app in production.
---

# Observability (§14)

In-production visibility — would a failure in the deployed app reach someone who can fix it, with enough context to act?

---

## §14 — Runtime error handling & observability (max 8)

**Look at (UI error handling — covered by conventions, do not restate):**
- React Error Boundaries wrapping independent sections (see `writing-frontend-code/typescript.md` "Error Boundaries")
- `try / catch` in async functions and `useEffect` (see `writing-frontend-code/typescript.md` "Async / Promises")
- User-facing error messages never expose stack traces (see `writing-frontend-code/feedback-patterns.md`)

**Look at (observability infrastructure — the focus of this category):**

- **Error tracking integration** — Sentry, Rollbar, Datadog RUM, or equivalent. Initialized at app boot, configured with environment + release version
- **Source map upload** — production builds upload source maps to the error tracker but do NOT serve them publicly (no `.map` files reachable via URL in production)
- **Global error handlers** — `window.addEventListener('error', ...)` and `window.addEventListener('unhandledrejection', ...)` route uncaught issues to the tracker
- **Release tracking** — every deployed bundle is tagged with a release ID (git SHA or version) so errors can be tied to a specific deployment
- **Structured client logging** — log entries have a level (`debug` / `info` / `warn` / `error`), a category, and structured fields (not just `console.log` with concatenated strings)
- **Log level discipline** — no `console.log` left in production code paths; `debug` logs stripped or gated behind a flag in production builds
- **Correlation IDs** — outgoing requests include a request ID (`X-Request-Id` or trace context) that the backend logs against, enabling cross-tier debugging
- **User context (PII-safe)** — errors are attributed to an opaque user ID, not a name or email (see `security-and-privacy.md` §21)
- **Sample / quota config** — high-volume errors are sampled to control cost; critical errors always sent

| Band | Score | Evidence pattern |
|---|---|---|
| 0 | 0 | No error tracking. `console.log` everywhere. Errors swallowed silently. No source maps |
| Low | 2-3 | Error tracker initialized (Sentry or similar); no source maps uploaded; no global handlers; ad-hoc `console.log` for logging |
| Mid | 4-6 | Error tracker + source maps uploaded (not served publicly) + release tracking on bundles + global `error` and `unhandledrejection` handlers + structured logger replacing `console.log` in new code |
| High | 7-8 | All of Mid + correlation IDs on outgoing requests + PII-safe user context + log level discipline (no `debug` / `console.log` in production builds) + sample/quota config + a dashboard or alert configured for an error-rate SLO |

---

## Cross-references

- React Error Boundaries — `writing-frontend-code/typescript.md`
- Async error handling and `useEffect` discipline — `writing-frontend-code/typescript.md`
- User-facing error message UI (never expose stack traces) — `writing-frontend-code/feedback-patterns.md`
- Privacy of telemetry data — `security-and-privacy.md` (§21)
