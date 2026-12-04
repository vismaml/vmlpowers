---
name: writing-frontend-code
description: Use when writing, reviewing, or refactoring TypeScript/React/Next.js frontend code; when editing *.ts, *.tsx, *.jsx files; when the prompt mentions frontend, UI, UX, TypeScript, React, Next.js, view, page, component, screen, layout, panel, dialog, form, or control; or when answering "what's the convention for ..." or "is this the right way to ...". Reference-only - for the design workflow gate, see `vmlpowers-frontend:designing-frontend-ui`.
---

# Writing Frontend Code — Quick Reference

## Design work

When the prompt or current task indicates design intent (designing, redesigning, building, adding, restyling, or laying out a UI element), invoke `vmlpowers-frontend:designing-frontend-ui` first (unless an approved spec already records the design-gate outcome); its design gate runs **before** these conventions apply to any new or modified code. The conventions in this skill still govern *what* gets built; that skill governs *how a design task starts*.

## Critical Rules (Always Follow)

### Before Writing Any Component
- Scan neighboring components/views in the same directory — find and reuse existing custom common components
- Never create a new snackbar, dialog, or message component without first checking what already exists

### UI/UX Design
- Validate every design against: **Miller's Law**, **Law of Proximity**, **Law of Similarity**
- Every view must be designed in **4 states**: loading (skeleton), empty (icon + text + CTA if actionable), success (populated), error (message + retry)
- If the approach to any state is ambiguous, ask the user before designing (e.g. can they act in the empty state? retry on error?)
- Always inspect existing snackbar/message components before implementing feedback UI — wait for user approval if uncertain

### Loaders — Pick the Right One
| Wait time | User action | Use |
|---|---|---|
| Several seconds | Waiting for data to populate components | Skeleton loader |
| 1–2 seconds | Waiting for backend response to an action | Spinner inside or below the button |
| < 1 second | Local state change only | Nothing — no indicator |

### Success / Error Messages — Pick the Right One
| Context | Use |
|---|---|
| Background op, non-blocking | Snackbar |
| Result of quick UI action | Inline message below the CTA |
| Input validation | Inline message below that input field |

- **Never** show stack trace text to the user
- Log errors via the logger instance or bubble them to the top via `try/catch`
- Keep user-facing messages short and human — no technical jargon

### Tables
- Always include: column sorting, alternating row colors (even/odd), cell highlight on hover

### State Management
- **Server state and client state are different things — never mix them.** Server-fetched data belongs in a query lib (TanStack Query) or, in Next.js, in RSC / server actions. Local UI state belongs in `useState` / a small store. Never store server data in Zustand/Redux as the source of truth
- **No global mutable singletons** — no module-level `let x = ...` patterns. State lives in a store, a context, or a component
- Next.js: prefer Server Components for read paths; TanStack Query only when client-side cache/refetch is needed. React-only SPAs: TanStack Query for all server state
- See `state-management.md` for full rules

### Forms
- **Schema is the source of truth** — define form shape with zod, derive TS types from the schema, never declare types separately
- **Submit state machine:** `idle` / `submitting` / `success` / `error`. Submit button disabled while `submitting` — no double-submit
- Use a form lib (React Hook Form or equivalent) for dirty/error/touched tracking — don't hand-roll `useState` per field
- **Next.js apps:** the same schema (or a compatible one) MUST re-validate on the server side (Server Action or route handler). Client-side zod is UX only — trust nothing from the client
- See `forms.md` for full rules

### TypeScript — Key Rules
- `interface` for React component props and context types; `type` for domain objects, unions, intersections, mapped types (use `type` for domain models where the app already does so — follow the local pattern of the app you're in)
- **New code:** never `any` — use `unknown` + narrowing; never `!` non-null assertion — narrow explicitly. Legacy code has both; don't spread them further
- Prefer `?.` and `??` over `||` / ternary for null-guards
- Avoid `enum` — use `as const` union types instead (keep existing code compliant)
- Use `Partial`, `Pick`, `Omit`, `Record`, `ReturnType` — don't rewrite what stdlib provides
- **Next.js App Router files** (`page.tsx`, `layout.tsx`, `error.tsx`, `loading.tsx`, `not-found.tsx`) **require** `export default` — keep them. All other files: prefer named exports, but follow the local pattern of the app you're in (default exports for components are acceptable where already established); do not convert existing files without reason
- All async functions must handle rejections; `useEffect` async helpers must have `try/catch` — never fire-and-forget
- Code must pass `strict: true`; fix type errors, never `@ts-ignore`
- Prefer plain `function` declarations for components over `React.FC<Props>` arrow functions

## Detailed Reference

- `ux-laws.md` - Miller's Law, Law of Proximity, Law of Similarity, component inspection rule
- `feedback-patterns.md` - Skeleton/spinner/no-indicator decision, snackbar vs inline message vs validation message
- `table-design.md` - Sorting, striped rows, hover highlight
- `typescript.md` - Component patterns, type system rules, null handling, async, exports, strict mode
- `state-management.md` - Server vs. client state, Next.js vs. React-only patterns, no global mutable singletons
- `forms.md` - Schema as source of truth, submit state machine, server-side re-validation for Next.js
