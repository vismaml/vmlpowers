---
description: Data and state evaluation — real-time/optimistic UI, state management, forms, API contracts, view-state completeness. Apply when scoring frontend readiness or reviewing code that fetches, stores, or mutates data.
---

# Data and State (§5, §15, §16, §18, §22)

Everything about the data lifecycle — fetch, cache, store, mutate, display.

---

## §5 — Real-time + optimistic UI (max 6)

**Look at:**
- Query lib in use: TanStack Query / SWR / framework-built-in
- Polling cadence configured per query (`refetchInterval`)
- `refetchOnWindowFocus`
- Optimistic mutations: `onMutate` writing to cache before request, `onError` rollback
- Visibility-throttled polling (pause when tab hidden)

| Band | Score | Evidence pattern |
|---|---|---|
| 0 | 0 | Manual `fetch` + `setState` only |
| Low | 1-2 | Query lib in use; no optimistic updates; no refetch config |
| Mid | 3-4 | Query lib + `refetchOnWindowFocus` + polling on time-sensitive queries (e.g. 30 s on a queue) |
| High | 5-6 | All of Mid + optimistic mutations on user actions (submit/withdraw/edit) + rollback on error + polling throttled when tab is hidden |

**Cross-ref:** Loader choice (skeleton / spinner / nothing) → `writing-frontend-code/feedback-patterns.md`.

---

## §15 — State management discipline (max 8)

**This category evaluates adherence to `writing-frontend-code/state-management.md`.**

**Look at:**
- Is there a clear split between server state (in a query lib or RSC) and client state (component / store)?
- Are Zustand / Redux / Context stores holding server-fetched data as source of truth? (anti-pattern)
- Are there module-level mutable singletons (`let user: User | null = null`)?
- In Next.js apps: are read paths in Server Components where possible? Is TanStack Query used only when client interactivity needs it?
- In React-only SPAs: is TanStack Query (or equivalent) used for all server state?

| Band | Score | Evidence pattern |
|---|---|---|
| 0 | 0 | No query lib; data mutated into stores; module-level mutable singletons present |
| Low | 2-3 | Query lib introduced, but stores still hold copies of server data; ad-hoc sync code between store and cache |
| Mid | 4-6 | Server vs. client state cleanly separated in new code; no global mutable singletons; Next.js apps use RSC for read paths where possible |
| High | 7-8 | All of Mid + applies consistently across the codebase (no legacy violations in active areas) + stores hold only ephemeral client state + no manual cache mirroring |

---

## §16 — Form architecture & validation (max 8)

**This category evaluates adherence to `writing-frontend-code/forms.md`.**

**Look at:**
- Is form shape defined by a schema (zod or equivalent), with TS types derived from it?
- Is a form library in use (React Hook Form or equivalent), not hand-rolled `useState` per field?
- Submit state machine: is the submit button disabled while submitting? Is double-submit prevented?
- Error UI: validation below inputs, submit error below CTA (matches `feedback-patterns.md`)?
- **Next.js apps only:** is the same schema (or compatible) re-validated in the Server Action / route handler?
- React-only SPAs: are API responses parsed at the boundary?

| Band | Score | Evidence pattern |
|---|---|---|
| 0 | 0 | Hand-rolled `useState` per field; no schema; no submit disable; double-submit possible |
| Low | 2-3 | Form lib used in some forms; schema only client-side; submit button disables but error UI is ad-hoc |
| Mid | 4-6 | Schema + form lib + correct submit state machine + error UI matches conventions across new forms |
| High | 7-8 | All of Mid + **Next.js: server-side `parse` call in every Server Action / route handler** (or React-only: `zod.parse` at fetch boundary) + schema shared between client and server where structure allows |

---

## §18 — API contract type safety (buf / vmlapis) (max 8)

**Look at:**
- For services backed by `vmlapis`: are types imported from `vmlapis/gen/js/...` (or a thin TS wrapper around them)?
- Hand-written interfaces that duplicate proto-defined shapes (anti-pattern)
- Runtime validation at the fetch boundary — `zod.parse`, protobuf decode + brand types, or equivalent
- How contract drift is caught — at build time (type error), at runtime (parse failure), or silently (never)

**Context:** `vmlapis` emits JS protobuf clients via the buf plugin `protocolbuffers/js:v3.21.2` with `import_style=commonjs,binary` (`vmlapis/buf.gen.all.yaml:15-17`). Generated output is plain JS, not TS — so TS safety needs `.d.ts` (committed or generated) or a wrapper layer.

| Band | Score | Evidence pattern |
|---|---|---|
| 0 | 0 | Hand-rolled `interface ApiResponse { ... }` for every endpoint; no link to `vmlapis` |
| Low | 2-3 | Some imports from `vmlapis/gen/js/...` but also parallel hand-rolled DTOs duplicating proto shapes |
| Mid | 4-6 | Types come from `vmlapis` (or a single wrapper layer around it); no parallel hand-rolled interfaces for `vmlapis`-backed endpoints |
| High | 7-8 | All of Mid + runtime parse at the fetch boundary (`zod.parse` or protobuf decode) so contract drift fails fast + a single named module owns the wrapping (no scattered re-typings) |

**Note:** For endpoints NOT backed by `vmlapis` (Strapi CMS, third-party APIs), the same principle applies — define a single schema, derive types, parse at boundary.

---

## §22 — View-state completeness (max 8)

**This category evaluates adherence to `writing-frontend-code/ux-laws.md` — Four Mandatory View States (loading / empty / success / error).**

**Look at:**
- For each view that fetches data: are all four states implemented?
- Loading: skeleton matching the success layout (not a spinner where a skeleton fits — see `feedback-patterns.md`)
- Empty: icon + explanatory text + CTA (if user can act)
- Success: realistic populated data
- Error: human-readable message + retry action

| Band | Score | Evidence pattern |
|---|---|---|
| 0 | 0 | Most views only render the success state; loading is `null`; empty is `null`; errors swallowed |
| Low | 2-3 | Loading states present (often spinners); empty and error states inconsistent or missing |
| Mid | 4-6 | All four states implemented in new views per `ux-laws.md`; skeleton (not spinner) for page-level loads; empty state has CTA when user can act |
| High | 7-8 | All of Mid + applied consistently across the whole app (no view ships without four states) + error states have working retry where technically possible + stack traces never reach users (see `feedback-patterns.md`) |
