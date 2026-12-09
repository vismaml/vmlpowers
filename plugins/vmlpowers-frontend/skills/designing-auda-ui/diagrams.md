# Diagrams

Rules for architecture diagrams with layers. Source: manual v2 page 14, section 08. Token names are in `tokens.css`.

**Working decision.** The manual says section 08 was added after the first page built from it (the System Overview) and is "a working decision rather than something read from the deck". `open-points.md` lists it. Values marked *derived* are not in the manual.

## Exception zone

Inside a diagram, this file overrides the general rules:

| General rule | Inside a diagram |
|---|---|
| One colour field per view (`colour-and-contrast.md`) | Several ramp fills, one per role (table below) |
| Radius 0 (`corporate-id.md`) | Container nodes have an 8px radius |
| Dashed border means disabled (`states.md`) | Dashed outline means intended future service. The disabled cue does not apply |

Everything else still applies: text contrast, the type tokens, no visible colour gradients (CSS gradient functions only as the dot and solid-fill technique in `corporate-id.md`).

## Rules

1. Nodes are rectangles with an 8px corner radius, outlined in `--ink` at about 1.75px.
2. Circles (`border-radius: 50%`) are kept for nodes that are points, not containers.
3. Solid outline means available. Dashed outline means intended future service. Always include a legend that says so.
4. Connectors are dashed `--ink` lines at the outline weight (about 1.75px).
5. Dotted guides in `--grey-6` show which columns a node covers. They are decoration, exempt from the 3:1 line rule. Draw them with radial-gradient dots, as in `corporate-id.md`.
6. Node names and lane labels: Fraunces Italic (`--font-diagram`, `diagram-36`). Technical captions: Geist Mono (`--font-mono`, `mono-18`).
7. Node name labels are pure black, `--grey-0` (manual pp. 7 and 15). All other diagram text is `--ink`.
8. The dark square with the white auda icon marks the orchestrating element: an `--ink` square holding `assets/auda-icon-white.svg` as an `<img>` (`corporate-id.md`). Never set an "A" in Fraunces or any other face instead.
9. Wrap the diagram in the double-line frame with the article rule on top (`corporate-id.md`).
10. On narrow screens, replace the drawing with a stacked list in the same style: the same fills, outlines and labels, one node per item. Switch below 768px (*derived*).

Page 13 gives 4.5–5px for connectors between the circle nodes on the slides. Use that weight for circle-and-dashed-line diagrams, and the 1.75px outline weight for layered architecture diagrams.

## Fills by role

| Role | Fill |
|---|---|
| Data cells | `--grey-8` |
| Control plane | `--red-7` |
| Products | `--blue-6` |
| Intended services | `--blue-7` or `--blue-8` |
| Shared evaluation | `--green-7` |
| Analytics | `--yellow-8` |

All fills are in the light half, so dark text passes on every one:

| Command | Result |
|---|---|
| `node contrast-check.mjs grey-0 blue-6 --size diagram-36` | 12.37:1, all PASS (exit 0). The lowest of the fills |
| `node contrast-check.mjs ink blue-6 --size diagram-36` | 9.94:1, all PASS (exit 0) |
| `node contrast-check.mjs surface ink --focus` | 16.88:1, PASS (exit 0). The white icon on the orchestrating square (an icon: opposite halves and 3:1) |

Never add a fill from step 5 or darker without running the checker.

## CSS sketch (*derived*)

```css
.node {
  border: 1.75px solid var(--ink);
  border-radius: 8px;
  padding: var(--space-16);
  background: var(--grey-8);
}
.node--future { border-style: dashed; }   /* intended future service, not disabled */
.node--point  { border-radius: 50%; }
.node__name {
  font-family: var(--font-diagram);
  font-style: italic;
  font-weight: 400;
  font-size: var(--text-diagram-36-size);
  line-height: var(--text-diagram-36-lh);
  color: var(--grey-0);
}
.node__orchestrator {                     /* ink square holding <img src="auda-icon-white.svg" alt=""> */
  display: grid;
  place-items: center;
  inline-size: 56px;
  block-size: 56px;
  background: var(--ink);
}
.node__orchestrator img { block-size: 32px; inline-size: auto; }
.node__caption {
  font-family: var(--font-mono);
  font-size: var(--text-mono-18-size);
  line-height: var(--text-mono-18-lh);
  color: var(--ink);
}
```

In SVG, draw connectors as `stroke: var(--ink); stroke-width: 1.75; stroke-dasharray: 6 6`. The dash lengths are *derived*.
