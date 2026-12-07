---
name: evaluating-frontend-readiness
description: Use when assessing frontend production-readiness; when asked to evaluate, score, audit, check readiness or "is this prod-ready" for a TypeScript/React/Next.js app; when designing frontend architecture or data flow and a completeness check is wanted; or when working in a TypeScript/React codebase (mentions of frontend, UI, web app, Next.js, React) where gaps should surface as inline advisory notes. Scored reports are produced only when explicitly asked.
---

# Evaluating Frontend Readiness — Readiness Rubric

This skill scores how production-ready a frontend codebase is across 23 categories grouped under nine topic files. It does **not** define what to build — that's the job of `writing-frontend-code`. This skill measures whether conventions and production-readiness criteria are met.

## Operating Modes — Picked from User Intent

Pick the mode that matches what the user is actually asking for in the current prompt. Modes are a function of the user's request.

### Mode 1 — Design completeness checklist
**Triggered by:** prompts that are about *designing* something on the frontend — "let's design", "what should this view look like", "how should the data flow", "what's the architecture for X". When the discussion is about a design (not implementation), AND frontend keywords are present.

**Output:** NOT a score. A short checklist surfaced to the user during the design discussion, verifying the design addresses retrofit-expensive categories before any code is written:

- **§22 View-state completeness** — loading / empty / success / error per async view (see `writing-frontend-code/ux-laws.md`)
- **§15 State management** — where does server state live? where does client state live? (Next.js vs. React-only branch — see `writing-frontend-code/state-management.md`)
- **§18 API contracts** — types from `vmlapis/gen/js`, no hand-rolled DTOs duplicating proto shapes
- **§16 Forms** — schema-driven, Next.js apps re-validate server-side (see `writing-frontend-code/forms.md`)
- **§2 A11y** — semantic structure, keyboard reachability, focus management
- **§4 i18n** — strings via catalogue (or explicit deferral for single-locale internal apps)
- **§10 Architecture** — feature folder boundaries, layering
- **§14 Observability** — where runtime errors go

Surface gaps for user discussion. The user may legitimately defer some (e.g. i18n for an internal one-locale app), but the deferral must be **explicit**, not silent.

### Mode 2 — Passive consultation (default when loaded)
**Triggered by:** working in frontend code without an explicit eval or design ask. Implementing a feature, fixing a bug, refactoring a component.

**Output:** Inline advisory notes ONLY when relevant to the current change. No score. Short, factual, with the convention reference. Example: *"Heads up — this view has no empty state. `writing-frontend-code/ux-laws.md` requires all four states. Want me to add one?"* Do not dump the rubric or run a scoring pass.

Surface at most one or two gaps per response. Do not mention gaps the user cannot reasonably fix in the current task.

### Modes 3 and 4 — Explicit and targeted eval
**Triggered by:** the user asks to evaluate / score / audit, "is this prod-ready", "review this for production", or names specific rubric categories ("score the routing and auth", "evaluate a11y and performance").

**Action:** dispatch `vmlpowers-frontend:frontend-auditor` with the scope (repo, path, or named categories) and relay its report. Do not score in this skill. The auditor locates this skill's topic files itself by globbing for `**/evaluating-frontend-readiness/SKILL.md` in the installed plugin, so do not pass paths. The category table and topic files below stay here as the single source of truth; the scoring procedure and report format live in the agent.

## Anti-Conflict Rule

If this skill and `writing-frontend-code` ever appear to contradict, **conventions win**. Conventions defines *what to do*; this skill measures *how well it is done*. Never restate a convention here — reference it.

## The 23 Categories

| # | Category | Max | File |
|---|---|---|---|
| 1 | Responsive + breakpoints | 8 | `presentation-layer.md` |
| 2 | A11y WCAG 2.2 AA | 12 | `accessibility.md` |
| 3 | Theming light/dark | 6 | `presentation-layer.md` |
| 4 | i18n catalogue | 6 | `presentation-layer.md` |
| 5 | Real-time + optimistic UI | 6 | `data-and-state.md` |
| 6 | Auth UX — login + tokens | 6 | `user-flows.md` |
| 7 | File upload UX | 8 | `user-flows.md` |
| 8 | Performance budgets | 8 | `performance.md` |
| 9 | Design system + tokens | 8 | `presentation-layer.md` |
| 10 | Code architecture + layering | 10 | `architecture-and-quality.md` |
| 11 | Code quality — strict TS, DI, no `any` | 10 | `architecture-and-quality.md` |
| 12 | Security headers + CSP | 6 | `security-and-privacy.md` |
| 13 | Testing strategy | 6 | `testing.md` |
| 14 | Runtime error handling & observability | 8 | `observability.md` |
| 15 | State management discipline | 8 | `data-and-state.md` |
| 16 | Form architecture & validation | 8 | `data-and-state.md` |
| 17 | Routing & navigation | 6 | `user-flows.md` |
| 18 | API contract type safety (buf/vmlapis) | 8 | `data-and-state.md` |
| 19 | Build & dependency hygiene | 6 | `architecture-and-quality.md` |
| 20 | Feature flags & runtime config | 4 | `security-and-privacy.md` |
| 21 | Privacy, consent, telemetry | 6 | `security-and-privacy.md` |
| 22 | View-state completeness | 8 | `data-and-state.md` |
| 23 | Image & media optimization | 4 | `performance.md` |

**Total max: 166. Readiness % = `score / 166`.**

## Cross-References to `writing-frontend-code`

Categories that defer wholly or partly to conventions (do not restate rules — link):

| Eval category | Defers to |
|---|---|
| §11 Code quality (TS strict, `any`, `!`, null guards) | `writing-frontend-code/typescript.md` |
| §15 State management | `writing-frontend-code/state-management.md` |
| §16 Form architecture & validation | `writing-frontend-code/forms.md` |
| §22 View-state completeness | `writing-frontend-code/ux-laws.md` (Four Mandatory View States) |
| §5 Loader UI choice, §16 error UI | `writing-frontend-code/feedback-patterns.md` |
| Tables in any data category | `writing-frontend-code/table-design.md` |

## Surface Gaps in Passive Mode — Tone and Trigger

Only mention a gap when:
- The user's current task touches that category, **and**
- Fixing it would be a small, well-scoped change

Phrasing: short, factual, with the convention reference. Example:

> "Heads up: this form uses local `useState` per field rather than a schema-driven form lib. `writing-frontend-code/forms.md` recommends React Hook Form + zod. Want me to refactor while I'm here?"

Do **not**:
- Dump the full rubric on the user
- Score categories proactively
- Mention more than one or two gaps per response
- Lecture on gaps the user can't reasonably fix in the current task

## Per-App Context

Identify whether the app is SSR (Next.js App Router) or a client-only SPA; categories §12, §15, §16, §18 score differently per kind (see topic files).

## Topic Files

- `accessibility.md` — §2
- `presentation-layer.md` — §1, §3, §4, §9
- `data-and-state.md` — §5, §15, §16, §18, §22
- `user-flows.md` — §6, §7, §17
- `architecture-and-quality.md` — §10, §11, §19
- `performance.md` — §8, §23
- `security-and-privacy.md` — §12, §20, §21
- `testing.md` — §13
- `observability.md` — §14
