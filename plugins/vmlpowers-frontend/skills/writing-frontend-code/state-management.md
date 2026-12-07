---
description: State management discipline — server state vs. client state, Next.js vs React-only patterns. Apply when introducing, restructuring, or reviewing any state that lives outside a single component.
---

# State Management

## Core Rule — Server State and Client State Are Different Things

| Kind | What it is | Where it lives |
|---|---|---|
| **Server state** | Data fetched from a backend (lists, entities, derived server data) | A query lib (TanStack Query) — or, in Next.js, RSC / route handlers / server actions |
| **Client state** | Ephemeral UI state (open/closed, selection, draft input, current tab) | `useState` for local; small store (Zustand / Context) for shared |

**Never store server-fetched data in a Zustand / Redux / Context as the source of truth.** The query layer owns the cache; stores hold only local UI state.

Symptoms of mixing them — fix on sight:
- Fetching data, then `setState` into a Zustand store
- Re-fetching by calling a store action instead of `queryClient.invalidateQueries`
- "Manually keeping the store in sync with the API"

---

## Next.js Apps (server included)

Order of preference for **read paths**:

1. **Server Component** that fetches directly (no client state at all)
2. **Route handler** + `fetch` in a Server Component
3. **TanStack Query** on the client — only when interactivity requires cache/refetch/polling (e.g. live approvals queue, optimistic updates)

For **write paths**:

1. **Server Action** invoked from a form or button
2. **Route handler** called from a client component when Server Actions don't fit

Do **not** recreate server state in a client store just because a child needs it. Pass via props, or use a small context scoped to the subtree.

---

## React-Only SPAs (external API server)

- **TanStack Query** for all server state (lists, entities, mutations)
- **Zustand** or **Context** for shared client state (selection, filters, UI mode)
- **`useState`** for local state
- One `QueryClient` per app, configured at the root

---

## No Global Mutable Singletons

```ts
// BAD — module-level mutable state
let currentUser = null;
export function setUser(u: User) { currentUser = u; }

// GOOD — owned by a store, context, or component
```

The only acceptable module-level singletons are **truly immutable constants** (config, lookup tables) and **infrastructure clients** (the `QueryClient`, the API client instance).

---

## Context — When To Use, When To Stop

Use context for:
- Theme, locale, auth user — values read by many components, change rarely
- A small subtree's shared client state (e.g. a wizard's current step)

Do **not** use context for:
- Server data (use the query lib)
- Frequently-changing values across the whole tree (causes mass re-renders) — split into smaller contexts or move to a store
- Prop drilling 2 levels deep — that's just props
