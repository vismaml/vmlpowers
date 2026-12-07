---
description: UX design laws and component inspection rules. Apply when designing or reviewing any UI.
---

# UX Design Laws

## Before Writing Code — Invoke the Design Skill
For new UI, the design gate in `vmlpowers-frontend:designing-frontend-ui` decides whether `frontend-design:frontend-design` is used.

## Validate Every Design Proposal Against These Three Laws

### Miller's Law
> Users can hold ~7 (±2) items in working memory at once.

- Group related controls so the user never processes more than ~7 independent items at a time
- Use progressive disclosure: hide advanced options behind "More" or collapsible sections
- Long forms → break into steps or sections with clear headings
- Long lists → paginate or virtualise; never dump hundreds of rows without hierarchy

### Law of Proximity
> Elements that are close together are perceived as belonging together.

- Group related fields/buttons with tight spacing; separate unrelated groups with whitespace or dividers
- Action buttons (Save / Cancel) must sit adjacent to the thing they affect — not floating at the bottom of an unrelated section
- Labels must be closer to their input than to adjacent inputs

### Law of Similarity
> Elements that look alike are perceived as alike.

- All primary actions share one visual style (same color, weight, size)
- All secondary actions share a different but consistent style
- Destructive actions (Delete, Remove) must look visually different from neutral actions
- Icons used for the same concept must always be the same icon

## Four Mandatory View States

Every view that fetches or displays data **must** be designed in all four states. Designing only the success state is incomplete work.

**If the approach to any state is not clear from the user's prompt, ask before designing.** Useful questions:
- Empty state: "Can the user take an action to populate this view, or is it read-only / waiting on someone else?"
- Error state: "Should the user be able to retry, or is a contact/support link more appropriate here?"
- Loading state: "Is this a full-page load or an inline update within an existing layout?"

| State | When | What to show |
|---|---|---|
| **Loading** | Data is being fetched | Skeleton loader matching the layout of the success state |
| **Empty** | Fetch succeeded, zero results | Icon + explanation + CTA (if user can act) |
| **Success** | Data is present | The populated view |
| **Error** | Fetch failed | Error message + retry action |

### Loading State
Use a skeleton loader that mirrors the shape of the success layout — cards, rows, text lines. This sets user expectations about what is coming. See `feedback-patterns.md` for the correct skeleton vs spinner decision.

### Empty State
- Must contain: icon or illustration + short explanatory text + CTA button *if the user can act to populate the view*
- CTA is the primary action that would fill the view (e.g. "Upload invoice", "Create dataset", "Assign tasks")
- Omit CTA only when the user cannot act (read-only view, waiting on someone else) — but still explain why it is empty

```
[Icon / illustration]
No documents to review
All caught up — new documents will appear here when assigned.

[  Request documents  ]   ← CTA, only if user can act
```

### Success State
The main designed view — populated with realistic representative data, not placeholder lorem ipsum.

### Error State
- Short human-readable message — never expose technical details or stack traces
- Include a retry action where technically possible (e.g. "Try again" button that re-triggers the fetch)
- If retrying is not possible, explain what the user should do instead

## Component Inspection Rule
Before adding any feedback UI (snackbar, alert, dialog, toast, inline message):
1. Search the codebase for existing context providers and hook usage
2. Look for existing snackbar/message contexts or providers in the app (e.g. under `src/contexts/`) before creating new ones
3. Present findings to the user and wait for approval before implementing anything new
