---
description: Data table design rules. Apply whenever building or modifying a table component.
---

# Table Design

Every data table must have all three of these — no exceptions.

## Sorting
- All meaningful columns must be sortable
- Use `TableSortLabel` (MUI) or equivalent; show the sort direction visually
- Default sort should reflect the most useful order for the user's task

## Alternating Row Colors (Striped)
- Even rows: default background
- Odd rows: slightly tinted (e.g. `action.hover` from the MUI theme)
- Aids visual tracking across wide tables

```tsx
<TableRow
  sx={(theme) => ({
    "&:nth-of-type(odd)": {
      backgroundColor: theme.palette.action.hover,
    },
  })}
>
```

## Cell / Row Highlight on Hover
- On row hover: highlight the entire row with a contrasting background
- On cell hover (for interactive/clickable cells): highlight the individual cell

```tsx
<TableRow
  sx={{
    "&:hover": { backgroundColor: "action.selected", cursor: "pointer" },
  }}
>
```
