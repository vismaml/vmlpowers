---
description: User flow evaluation — auth UX, file upload UX, routing and navigation. Apply when scoring frontend readiness or reviewing multi-step interactive flows.
---

# User Flows (§6, §7, §17)

Interactive multi-step UX — sign in, upload, navigate.

---

## §6 — Auth UX (max 6)

**Look at:**
- Login UI — credential form, SSO redirect, or mock user picker (for dev)
- Token storage — `sessionStorage` (preferred for SPA), HttpOnly cookie (preferred for Next.js with server-side rendering), `localStorage` (smell)
- Idle timeout — auto-logout after N minutes of inactivity
- Hard expiry — token TTL respected; refresh flow or forced re-login
- Multi-tab broadcast — `BroadcastChannel` to log all tabs out together
- Logout cleanup — clears tokens, query cache, in-memory state

**Note on Next.js apps:** prefer HttpOnly session cookies set by the server; tokens never touch JS. The bands below assume an SPA model — adapt evidence accordingly for Next.js (e.g. "Mid" becomes "auth lives in HttpOnly cookies + middleware-protected routes + idle-check via a server-side session refresh endpoint").

| Band | Score | Evidence pattern |
|---|---|---|
| 0 | 0 | Hardcoded user, no login screen |
| Low | 1-2 | Login or user picker exists; token in `localStorage` (XSS-exposed) |
| Mid | 3-4 | Login + token in `sessionStorage` (or HttpOnly cookie for Next.js) + idle timeout |
| High | 5-6 | All of Mid + multi-tab broadcast (`BroadcastChannel` or storage event) + hard expiry enforced + logout clears tokens, query cache, and in-memory state |

---

## §7 — File upload UX (max 8)

**Look at:**
- `<input type="file">` only vs. drag-and-drop zone + click-pick
- Per-file progress (not just a global spinner)
- Client-side type and size validation before upload starts
- Thumbnail preview for images; PDF preview for PDFs
- Camera capture (`capture="environment"`) on mobile if applicable
- Drop zone reachable by keyboard (a11y)
- Server type echo — server confirms file type, client doesn't trust client-side validation alone

| Band | Score | Evidence pattern |
|---|---|---|
| 0 | 0 | No upload UI |
| Low | 2-3 | `<input type="file">` only; no progress; no validation |
| Mid | 4-6 | Drop zone + click-pick + per-file progress + client-side type/size validation + thumbnail preview for images |
| High | 7-8 | All of Mid + PDF inline preview + `capture="environment"` for mobile camera + keyboard-pickable drop zone (focusable, Enter triggers picker) + server echoes/verifies file type (client validation is UX only) |

**Cross-ref:** Upload error messaging → `writing-frontend-code/feedback-patterns.md`.

---

## §17 — Routing & navigation (max 6)

**Look at:**
- Routes code-split per route (Vite/Next.js `lazy` import or framework default)
- Route guards / middleware for protected routes (Next.js middleware, React Router loader, route guard hook)
- Scroll restoration — back/forward navigation returns to previous scroll position
- Route-level error and loading boundaries (`error.tsx` / `loading.tsx` in Next.js; `<Suspense>` + `<ErrorBoundary>` per route in React Router)
- Deep-link integrity — pasting a URL into a new tab lands on the right view with correct state restored
- Back button behavior — does it work correctly through modals, multi-step flows, filter changes?
- 404 / not-found page

| Band | Score | Evidence pattern |
|---|---|---|
| 0 | 0 | One big bundle, no routing structure; modals tied to local state with no URL representation |
| Low | 1-2 | Routes defined; no code-splitting; no scroll restoration; no error/loading boundaries per route |
| Mid | 3-4 | Routes code-split; route-level loading and error boundaries; route guards on protected routes; 404 page exists |
| High | 5-6 | All of Mid + scroll restoration + deep-link tested (URL alone restores filters, tabs, selections) + back button behaves correctly through multi-step flows |
