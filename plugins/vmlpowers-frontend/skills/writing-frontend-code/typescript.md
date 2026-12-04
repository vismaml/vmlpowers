---
description: TypeScript conventions — component patterns, type system rules, async, exports. Apply when writing or reviewing any TypeScript/React code.
---

# TypeScript Conventions

## Component Patterns

### Reuse Before Creating
Before writing a new component:
1. Look at the files in the same directory and its siblings
2. Look at `src/components/` for existing shared components
3. Search for the concept (e.g. `Dialog`, `Filter`, `Table`, `Accordion`) — there is almost certainly an existing component

The annotation tool has many custom MUI wrappers (`StyledAccordion`, `StyledArrowBackIcon`, `antSwitch`, etc.) that must be used consistently.

### Component Typing
Prefer plain `function` declarations — the modern Next.js App Router pattern. Avoid `React.FC<Props>`:

```tsx
// PREFERRED
interface UserCardProps { name: string; role: string; }
export function UserCard({ name, role }: UserCardProps) { ... }

// App Router pages — default export required by the framework
export default function Page() { ... }
export default function Layout({ children }: { children: React.ReactNode }) { ... }

// AVOID for new code — legacy pattern still in codebase
const UserCard: React.FC<UserCardProps> = ({ name }) => { ... }
```

### Props
- Always define a named `interface` for props — no inline types on function signatures
- Use `ReactNode` for children
- Keep props minimal — accept data and callbacks; let the component own its visual state

### State & Effects
- Co-locate state with the component that owns it
- Lift state only when two siblings genuinely need to share it
- Prefer context (existing providers) over prop drilling beyond two levels

### Error Boundaries
- Wrap independent UI sections in error boundaries to prevent full-page crashes

---

## Types vs Interfaces

Follow the local pattern for the layer you're in:

| Layer | Convention |
|---|---|
| React component props | `interface` |
| Context types | `interface` |
| Domain models (`config/types.ts`, `services/types.ts`) | `type` |
| Unions / intersections / mapped types | `type` |

```ts
// React props — interface
interface AddDialogProps { open: boolean; onAdd: (name: string) => void; }

// Domain model — type (where the app already uses `type` for domain models)
export type Project = { id: string; name: string; };

// Union — always type
type Status = "pending" | "active" | "disabled";
```

---

## `any` — Legacy vs New Code

The codebase has widespread `any` in older files. **Do not add new `any`.**

- **New code**: use `unknown` + narrowing, or the correct type
- **Existing `any`**: leave it unless actively refactoring — don't spread it further
- **Catch blocks**: always use `err: unknown` + `instanceof Error` narrowing:

```ts
try { ... } catch (err: unknown) {
  const message = err instanceof Error ? err.message : "Unexpected error";
  showError("Operation failed", message);
  console.error("[ComponentName] failed", err);
}
```

---

## Null & Undefined

- Use `?.` and `??` — never `||` for null-guards (masks falsy `0` and `""`)
- Avoid `!` non-null assertion — narrow explicitly instead (legacy code has it; do not copy):

```ts
// BAD — exists in legacy code, do not copy
const name = user!.name;

// GOOD
if (user !== null) { const name = user.name; }
```

---

## Type Narrowing

Use type guards — never cast with `as` unless TypeScript cannot infer and you have verified the type:

```ts
function isError(value: unknown): value is Error {
  return value instanceof Error;
}

// discriminated union — prefer over instanceof for plain objects
type Result<T> = { ok: true; data: T } | { ok: false; error: string };
```

---

## Utility Types

| Need | Use |
|---|---|
| All fields optional | `Partial<T>` |
| All fields required | `Required<T>` |
| Subset of fields | `Pick<T, "a" \| "b">` |
| Exclude fields | `Omit<T, "a" \| "b">` |
| Key→value map | `Record<K, V>` |
| Return type of fn | `ReturnType<typeof fn>` |
| Unwrap Promise | `Awaited<T>` |

---

## Enums — Avoid

Prefer `as const` union types — enums compile to unexpected runtime objects and complicate tree-shaking:

```ts
// BAD
enum Direction { Up, Down }

// GOOD
const DIRECTIONS = ["up", "down"] as const;
type Direction = typeof DIRECTIONS[number]; // "up" | "down"
```

---

## Generics

Add a type parameter only when it removes duplication of behaviour — not speculatively:

```ts
// worth it
function first<T>(arr: T[]): T | undefined { return arr[0]; }

// not worth it — only ever called with User
function fetchUser<T>(): Promise<T> { ... } // just type it as Promise<User>
```

---

## Async / Promises

- Always `await` or handle rejections — never fire-and-forget without `.catch`
- Type async functions explicitly: `async function load(): Promise<User[]>`
- `Promise.all` for independent concurrent calls; sequential `await` only when order matters
- **`useEffect` with async** — always wrap in `try/catch`; legacy code may have bare fire-and-forget calls — do not copy them:

```ts
// BAD — existing pattern, do not copy
useEffect(() => { run(); }, []);

// GOOD
useEffect(() => {
  const run = async () => {
    try {
      const data = await fetchMetrics();
      setMetrics(data);
    } catch (err: unknown) {
      showError("Failed to load", err instanceof Error ? err.message : undefined);
    }
  };
  run();
}, []);
```

---

## Exports

**Next.js App Router files** (`page.tsx`, `layout.tsx`, `error.tsx`, `loading.tsx`, `not-found.tsx`) **must** use `export default` — framework requirement.

For all other files: follow the local pattern of the app you're in; default exports for components are acceptable where already established. For brand-new utility modules, helpers, and context files prefer named exports — but do not convert existing default exports without a clear reason.

---

## Imports

- Group: external libraries → internal modules → relative paths
- No re-exporting types within an app — import directly from the source

---

## Constants & Magic Values

```ts
// extract magic values to named const
const SORT_DIRECTIONS = ["asc", "desc"] as const;
type SortDirection = typeof SORT_DIRECTIONS[number]; // "asc" | "desc"
```

---

## Strict Mode

Always write code that passes `strict: true`. Never `@ts-ignore` — fix the type. `@ts-expect-error` is acceptable only in test files for intentional error cases.
