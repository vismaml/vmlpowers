# Spacing and layout

Rules first. Token names are in `tokens.css`. The step scale is *derived* from the manual (see `open-points.md`).

## Hard rules

1. Use only `--space-*` tokens for margin, padding and gap. No raw px or rem.
2. Components set no outer margin. The parent spaces its children with `gap` or a stack layout (a flex or grid column with `gap`).
3. Space inside a group is smaller than space between groups. Use the relation table below; do not invent pairings.
4. Rectangles are square (`--radius: 0`). Circles only for diagram nodes, bank-logo nodes and swatches.
5. A borderless step-8 card needs `--space-32` between it and every neighbouring surface. Two such cards at `--space-16` fail. Use `--space-32` or a border. The rule is in `colour-and-contrast.md`, tier 3.

## Scale

px at the 1920 reference width. Fluid steps use `clamp()` and reach the listed value at 1920 (*derived*). Fixed steps never change.

| Token | px | Fixed or fluid | Min at 375 (*derived*) |
|---|---|---|---|
| `--space-4` | 4 | fixed | 4 |
| `--space-8` | 8 | fixed | 8 |
| `--space-12` | 12 | fixed | 12 |
| `--space-16` | 16 | fixed | 16 |
| `--space-20` | 20 | fixed | 20 |
| `--space-24` | 24 | fluid | 16 |
| `--space-32` | 32 | fluid | 20 |
| `--space-40` | 40 | fluid | 24 |
| `--space-52` | 52 | fluid | 32 |
| `--space-72` | 72 | fluid | 40 |

From the manual: 20 is the frame gap (centre to centre), 52 the outer frame inset, 72 the slide margin and inner frame inset. The other steps are *derived*.

## Relations (all *derived*, confirm with designer)

One token per relation. Use it every time.

| Relation | Token |
|---|---|
| eyebrow to heading | `--space-12` |
| heading to text | `--space-24` |
| text to text in a group | `--space-8` |
| group to group | `--space-32` |
| text to rule | `--space-24` |
| card padding | `--space-32` |
| section to section | `--space-72` |

```css
.stack { display: flex; flex-direction: column; gap: var(--space-8); }
.card { padding: var(--space-32); }
```

## Columns

Column widths are max-widths, centred, never fixed widths (*derived* as a web translation). At narrower viewports the column shrinks to the viewport minus the section's side padding.

| Column | Max-width | Use |
|---|---|---|
| hero | 1172px | Hero text column and its rule (manual p. 13) |
| article | 602px | Blog article column and its rule (manual p. 13) |

## Frame

A framed view uses the outer line at 52px and the inner line at 72px from the edge (`--frame-outer-inset`, `--frame-inner-inset`; geometry in `tokens.css`). Rule styling is in `corporate-id.md`.

## Sources

- Carbon spacing (carbondesignsystem.com/elements/spacing/overview/): a small named step scale, applied consistently.
- Every Layout (every-layout.dev), "The Stack": parents space children, children carry no outer margin.
