---
description: Loader and success/error message patterns. Apply when implementing any loading state or user-facing feedback.
---

# Feedback Patterns

## Loaders — Pick the Right One

Using the wrong loader creates anxiety (unnecessary spinner) or confusion (missing indicator for a long wait).

| Wait time | Situation | Use |
|---|---|---|
| Several seconds | Data loads and populates components | Skeleton loader |
| 1–2 seconds | Waiting for backend response to an action | Spinner inside or below the button |
| < 1 second | Local state change only | Nothing |

### Skeleton Loader
**When:** The page/component loads data from the backend and the user must wait before content appears.

Replace the final layout with grey placeholder shapes that match the real content's shape (card, row, text line):

```tsx
import { Skeleton } from "@mui/material";

{isLoading ? (
  <>
    <Skeleton variant="rectangular" height={40} />
    <Skeleton variant="rectangular" height={40} sx={{ mt: 1 }} />
    <Skeleton variant="rectangular" height={40} sx={{ mt: 1 }} />
  </>
) : (
  <DataTable rows={rows} />
)}
```

### Spinner Inside / Below Button
**When:** The user clicks an action button and waits 1–2 seconds for a backend response.

Disable the button and show `CircularProgress` inside or directly below it. Never use a full-screen overlay for a single button action:

```tsx
<Button
  variant="contained"
  disabled={isSubmitting}
  startIcon={isSubmitting ? <CircularProgress size={16} /> : null}
  onClick={handleSubmit}
>
  {isSubmitting ? "Saving..." : "Save"}
</Button>
```

### No Indicator
**When:** The action changes local state only (toggle, reorder, select) and completes in under a second.

Immediate visual feedback from the state change is sufficient — do not show any loader.

---

## Success / Error Messages — Pick the Right One

| Context | Use |
|---|---|
| Background op, non-blocking | Snackbar |
| Result of a quick UI action | Inline message below the CTA |
| Input validation | Inline message below that input field |

### Never Expose Stack Traces
- Never render `error.stack`, `error.message` from a caught exception in user-facing UI
- Log full error details to console: `console.error("[ComponentName] operation failed", error)`
- Use `try/catch` to bubble unexpected errors to the top-level error boundary
- Keep user-facing messages short and human — no technical jargon

### Snackbar — For Background / Non-Blocking Operations
**When:** An action runs in the background and the user can continue working. Also for transient success confirmations.

**In this repo:** Use `useErrorSnackbar` (from `ErrorSnackbarContext`) and `useSuccessSnackbar` (from `SuccessSnackbarContext`). Do not create a new snackbar implementation:

```tsx
const { showSuccess } = useSuccessSnackbar();
const { showError } = useErrorSnackbar();

showSuccess("Export started successfully.");

// error object goes to console only — never to the user
showError("Export failed", "Please try again or contact support.", error);
```

### Inline Message Below CTA — For Quick Action Results
**When:** The user clicks a button and the result is immediately returned and blocks the flow.

Render the message directly below the button. Remove it when the user modifies input or retries:

```tsx
<Button onClick={handleSave}>Save</Button>
{saveError && (
  <Typography color="error" variant="caption" sx={{ mt: 0.5, display: "block" }}>
    {saveError}
  </Typography>
)}
```

### Inline Message Below Input — For Validation
**When:** Input fails validation (missing required field, invalid format, value out of range).

Use the component's built-in `error` + `helperText` props — MUI TextField supports this natively:

```tsx
<TextField
  label="Email"
  error={!!errors.email}
  helperText={errors.email ?? " "}
/>
```
