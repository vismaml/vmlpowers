---
description: Form architecture and validation — schema as source of truth, submit state machine, server-side re-validation in Next.js. Apply when building or reviewing any form.
---

# Forms

## Schema Is the Source of Truth

Define the form shape with **zod** (or equivalent runtime validator). Derive the TypeScript type from the schema — never declare a separate type.

```ts
import { z } from "zod";

const InviteSchema = z.object({
  email: z.string().email(),
  role: z.enum(["viewer", "editor", "admin"]),
});

type InviteInput = z.infer<typeof InviteSchema>;
```

One schema covers: client-side validation, the form's TypeScript type, and (in Next.js) server-side validation.

---

## Submit State Machine

Every form is in one of four states:

| State | What's true | What to render |
|---|---|---|
| `idle` | Form is editable | Inputs enabled, submit button enabled |
| `submitting` | Request in flight | Submit button disabled + spinner inside it (see `feedback-patterns.md`) |
| `success` | Server accepted | Snackbar (background) or inline confirmation (action result) — see `feedback-patterns.md` |
| `error` | Server rejected | Inline message below submit button (see `feedback-patterns.md`); form remains editable |

**No double-submit.** Submit button must be disabled while `submitting`.

---

## Use a Form Library, Don't Hand-Roll

Use **React Hook Form** (or framework-equivalent) for:
- Field registration and value tracking
- Dirty / touched / error state per field
- Validation triggers (onBlur, onChange, onSubmit)
- Submit handling

Do not hand-roll `useState` per field for non-trivial forms (>3 fields, conditional validation, async checks).

Wire the schema in via the lib's resolver:

```ts
import { useForm } from "react-hook-form";
import { zodResolver } from "@hookform/resolvers/zod";

const form = useForm<InviteInput>({
  resolver: zodResolver(InviteSchema),
});
```

---

## Error Message UI

Defer to `feedback-patterns.md`:

- **Validation errors** (bad format, missing required, out of range): inline message **below the input** — use the component's `error` + `helperText` props (MUI TextField pattern)
- **Submit errors** (server rejected the whole submission): inline message **below the submit button**, removed on next edit or retry
- **Never expose stack traces** in user-facing messages

---

## Server-Side Re-Validation — Next.js Apps

Client-side zod is **UX only**. The same schema (or a compatible one) **must** validate again in the Server Action or route handler. Trust nothing from the client.

```ts
// shared/schemas/invite.ts — used on both sides
export const InviteSchema = z.object({ ... });

// app/api/invite/route.ts (or a server action)
export async function POST(req: Request) {
  const body = await req.json();
  const parsed = InviteSchema.safeParse(body);
  if (!parsed.success) {
    return Response.json({ error: parsed.error.flatten() }, { status: 400 });
  }
  // ... use parsed.data
}
```

Reuse the schema by importing it on both sides where the project structure allows. If the schemas must diverge, document why.

---

## Server-Side Validation — React-Only SPAs

The server is external; its validation is out of scope for this conventions skill. **But the client must still `zod.parse()` responses at the fetch boundary** to catch contract drift — see API contract rules.

---

## Drafts and Autosave

For long forms (multi-section, multi-step), persist a draft. Choices:

- **Local draft** (`localStorage` keyed by form id) — lowest overhead, no server cost. Lose on logout / device switch.
- **Server draft** (autosave endpoint, debounced) — survives across devices. Costs an endpoint.

Pick one and be explicit. Do not autosave silently into a Zustand store that is discarded on reload — that's worse than no draft.
