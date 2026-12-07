---
description: Full workflow for generating a design manual and Claude Design prompt. Run before any UI/UX design work, unless an approved spec already records the gate outcome.
---

# Claude Design Workflow

Run this workflow before producing any design output, unless an approved spec already records the gate outcome for this UI work.

## Decision Tree

```
User asks for UI/UX design
        │
        ▼
Step 1 — Ask:
"Do you have a design manual for this app?
 (file path or paste the content)"
        │
   ┌────┴──────────────────┐
  Yes                      No
  │                        │
  │                        ▼
  │              Step 2 — Ask:
  │         "Should I generate one?"
  │              │              │
  │             Yes             No
  │              │              │
  │              ▼              ▼
  │     Step 2a — Ask:     Infer design
  │  "From the whole app   system from
  │   or a specific        codebase and
  │   view / URL?"         continue
  │              │
  │              ▼
  │     Step 2b — Detect component
  │     library → suggest design system
  │     → ask user to confirm/change
  │              │
  │              ▼
  │     Scan codebase or view,
  │     generate design-manual.md
  │     (deviations only) + HTML version
  │              │
  │              ▼
  │     Step 2c — Capture reference shots:
  │     write capture.ts (Playwright),
  │     run it against the dev server,
  │     commit shots under reference-shots/
  │              │
  └──────────────┘
                 │
                 ▼
        Step 3 — Ask:
"Would you like me to adapt your prompt
 for Claude Design, including the
 design manual?"
        │
   ┌────┴────┐
  Yes        No → proceed with design work
        │        using the manual as context
        ▼
  Generate ready-to-paste
  Claude Design prompt
```

---

## Detecting the Design System

Before scanning for tokens, detect the component library from the package manifest or import statements. Map it to the closest supported Claude Design system and present it as a suggestion:

| Component library | Suggested design system |
|---|---|
| `@mui/material` / `@material-ui` | Material Design 3 |
| `antd` / `@ant-design` | Ant Design |
| `@fluentui/react` | Microsoft Fluent Design |
| `@shadcn/ui` / `radix-ui` | No standard system — describe fully |
| `@chakra-ui` | No standard system — describe fully |
| Custom / none | No standard system — describe fully |

Present the suggestion with a brief reason:
> "I found `@mui/material` in the package manifest. I suggest using **Material Design 3** as the base design system — Claude Design knows it natively, so the manual only needs to document your custom tokens and overrides. Does that work, or would you prefer a different system?"

If the user confirms a known design system: the manual documents **only deviations** — custom color tokens, typography overrides, layout specifics, and project-specific interaction patterns. Do not re-describe the base system from scratch.

If no standard system matches: document the full design system.

---

## Creating a Design Manual

Scan to extract the real design system — **do not invent anything**.

### Whole App vs Specific View / URL

**Whole app** — scan the full codebase:
- Package manifest — identify the component library and its version
- Theme files (`theme.ts`, `theme/`, `styles/`) — extract color tokens, typography scale, spacing
- Existing components — note recurring patterns: card style, button variants, form layout, table style, dialog structure
- Global CSS / CSS variables — extract root-level design tokens
- `public/` or `assets/` — note logo format and color usage

**Specific view / URL** — scope the scan to one screen:
- Read only the files for that view (screen component + its direct children)
- Extract colors, font sizes, spacing, and component variants used in that view only
- Note any deviations from the rest of the app (flag them)
- If a URL is given: use `WebFetch` to load the page, then extract visual tokens from the rendered HTML/CSS

In both cases: **do not invent tokens** — only document what you can verify from source or rendered output.

### Design Manual Structure

```markdown
# [App Name] Design Manual

## Overview
One paragraph: what the app does, who uses it, the general aesthetic.

## Base Design System
[e.g. Material Design 3 via MUI v6 — document only deviations below]
[OR: No standard system — full token set follows]

## Color System (custom overrides / full set)
| Token | Value | Usage |
|---|---|---|
| primary | #... | CTAs, active states, links |
| secondary | #... | Supporting actions |
| error | #... | Error states, destructive actions |
| warning | #... | Warnings, caution states |
| background.default | #... | Page background |
| background.paper | #... | Cards, panels, dialogs |
| text.primary | #... | Main body text |
| text.secondary | #... | Labels, captions, metadata |

## Typography (overrides or full)
| Role | Font | Size | Weight |
|---|---|---|---|
| Heading 1 | ... | ... | ... |
| Body | ... | ... | ... |
| Caption | ... | ... | ... |

## Spacing
Base unit: [e.g. 8px]. Scale: 4, 8, 12, 16, 24, 32, 48, 64.

## Component Variants (overrides or full)
- **Button**: contained (primary CTA), outlined (secondary), text (tertiary)
- **TextField**: outlined variant, all with helper text slot
- **Dialog**: max-width sm/md, title + divider + action row
- **Snackbar**: bottom-left, via notistack

## Layout & Grid
- Max content width: [e.g. 1440px]
- Page padding: [e.g. 24px]
- Sidebar width: [e.g. 240px]

## Iconography
Library: [e.g. MUI Icons]. Style: [e.g. Outlined]. Size: [e.g. 20px default].

## Interaction Patterns (non-standard only)
[Document only patterns that differ from the base design system defaults]

## Tone & Voice (UI copy)
[e.g. "Professional, concise. No exclamation marks. Errors in plain language."]

## Reference Shots
See `reference-shots/`. Canonical views in `views/`, component-state close-ups in `components/`.
Regenerate with: `pnpm capture-design-shots` (runs `reference-shots/capture.ts`).
```

### After Generating the Manual
1. Write it as `design-manual.md` in the relevant project directory
2. Immediately also generate the HTML version — see below
3. Capture the reference-shots library — see "Reference Shots Library" below

---

## HTML Version of the Design Manual

Generate a standalone `design-manual.html` in the same directory. Requirements:

- **Single self-contained file** — no external dependencies, no CDN links; all CSS inlined in `<style>`
- **Styled with the app's own tokens** (colors, fonts, spacing from the manual)
- **Sticky sidebar nav** with section anchors
- Usable offline — open in a browser, no server required

Render these sections specially:
- **Color System** → each color as a swatch chip with hex value and token name
- **Typography** → each role as a live text example in the actual font/size/weight
- **Spacing** → visual boxes showing each step on the scale
- **Reference Shots** → embed thumbnails inline next to the relevant manual section (e.g. button-anatomy shot next to *Component Variants → Button*; canonical view shots in a gallery at the end). Thumbnails link to the full-size file in `reference-shots/`.

---

## Reference Shots Library

The design manual is incomplete without reference shots. Text-only manuals miss spacing rhythm, density, hierarchy weight, real component proportions, and micro-interactions — exactly the things Claude Design needs to nail the design.

### Folder Layout

```
design-manual/
  design-manual.md
  design-manual.html
  reference-shots/
    capture.ts            # Playwright script — single source of truth
    views/                # one PNG per canonical view (dashboard.png, settings.png, ...)
    components/           # one PNG per component-state close-up (button-hover.png, table-row.png, ...)
```

### What to Capture

- **`views/`** — every major screen in the app, in success state by default. One PNG per screen. Add `<view>-empty.png`, `<view>-error.png`, `<view>-loading.png` only when those states differ visibly from the defaults documented in the manual.
- **`components/`** — close-ups of canonical components, one PNG per state: button (default / hover / focus / disabled), text field (default / focus / error), table row (default / hover / selected), dialog, snackbar, empty state, error state. Skip variants that are trivially derivable from a captured one.

Do not capture variants that contradict the manual — fix the code or the manual first.

### Capture Rules

- **Fixed viewport** — default `1440 × 900`. If the manual documents a different canonical width, use that.
- **Fixed locale** — pin the locale (e.g. `en-GB`); never capture against the developer's local default.
- **Theme** — if the app supports both light and dark, capture both as `*-light.png` / `*-dark.png`. Otherwise single shot.
- **Deterministic test data** — use a seeded mock or recorded fixture. Never live data (PII, fluctuating numbers, dated content).
- **No personal browser state** — fresh profile, no extensions, no devtools open.

### `capture.ts` — Single Source of Truth

Commit a `capture.ts` Playwright script alongside the manual. The script is the contract; shots are derived artifacts. Required shape:

- Hardcoded list of `{ name, url, selector?, theme? }` entries — one per shot.
- Iterates the list, navigates the dev server, captures full page (no selector) or a selector crop, writes the PNG to `views/` or `components/`.
- Wired to one command — e.g. `pnpm capture-design-shots` or `npm run capture:design` — that regenerates the whole set in under a minute.

The skill prescribes the shape, not the contents — the script is project-specific (dev-server URL, auth shim, viewport, theme toggling).

### Staleness Rule

Re-run `capture.ts` whenever a change ships that touches visual tokens, layout, component variants, or any documented surface. **Stale shots are worse than no shots** — they lie to Claude Design.

### For Modifications — Current-State Capture

When Route A fires on a *modification of existing UI* (not new design), Step 3 (Adapt the prompt for Claude Design) must additionally:

1. Check whether `reference-shots/views/<view>.png` already exists for the view being modified.
2. If yes — suggest attaching it as the current-state baseline.
3. If no — prompt the user: "Drop a screenshot of the current view, or shall I add it to `capture.ts` and regenerate?"

This gives Claude Design a baseline to redesign *from*, not just a manual to redesign *toward*.

---

## Generating the Claude Design Prompt

Once the manual is available, generate a prompt the user can paste directly into Claude Design.

If a known design system was confirmed, declare it and include only the delta. If no standard system applies, include the full token set.

```
## Design System

**Base:** [e.g. Material Design 3] — follow its defaults unless overridden below
**Component library:** [e.g. MUI v6]

**Custom overrides (delta from base system only):**
- Primary color: [value] (overrides default)
- [Any other token that differs from the base system default]
- [Layout specifics: e.g. left sidebar 240px, content max-width 1440px]
- [Any non-standard interaction patterns]

*(If no standard design system applies, replace the above with the full token
set: colors, typography, spacing, components, layout.)*

---

## Reference Shots

**Attached (from `design-manual/reference-shots/`):**
- [filename.png] — [one-line description, e.g. "current dashboard view"]
- [filename.png] — [one-line description, e.g. "button states close-up"]

**Current-state baseline (modifications only — omit for new design):**
- [filename.png or "see attached"] — the view as it exists today, to be redesigned

*(Pick only shots relevant to this task — typically the view being designed + one
or two adjacent canonical views + the most relevant component close-ups. Do not
attach the entire library.)*

---

## App Context

**App:** [App name and one-line description]
**Audience:** [Who uses this — e.g. "internal data annotators", "finance team admins"]
**Aesthetic:** [One sentence tone — e.g. "Dense enterprise tool, clean and utilitarian"]

---

## What to Design

[Rephrase the user's original request — be specific about:]
- The screen name and its purpose
- The primary user action on this screen
- Key data/content to display (list the fields or data entities)
- Interaction states to show: **empty state** (with CTA if user can act), loading, filled, error
- Any constraints: modal vs full page, minimum viewport width, etc.

---

## Design Rules to Follow

Follow the conventions in `vmlpowers-frontend:writing-frontend-code` (the *reference* skill paired with this workflow). The most load-bearing rules for design:

- **Miller's Law** — never show more than 7 independent elements in one group (see `writing-frontend-code/ux-laws.md`)
- **Law of Proximity / Similarity** — group related elements; separate unrelated groups with whitespace (see `writing-frontend-code/ux-laws.md`)
- **Four mandatory view states** — loading (skeleton), empty (icon + text + CTA if actionable), success (populated), error (human language, shown below the triggering element). See `writing-frontend-code/ux-laws.md` and `writing-frontend-code/feedback-patterns.md`
- **Loaders** — skeleton for page data, spinner for action responses, nothing for sub-1s local state. See `writing-frontend-code/feedback-patterns.md`
- **Messages** — snackbar for background ops, inline below CTA for quick UI actions, inline below input for validation. See `writing-frontend-code/feedback-patterns.md`
- **Tables** — striped rows, sort indicators, row highlight on hover. See `writing-frontend-code/table-design.md`
- **Actions** — primary actions look identical; destructive actions look distinct
```

**Tip:** Translate the user's request precisely. "A settings page for notifications" should expand into: what fields appear, what the save/cancel flow looks like, what the empty/loaded/error states are.
