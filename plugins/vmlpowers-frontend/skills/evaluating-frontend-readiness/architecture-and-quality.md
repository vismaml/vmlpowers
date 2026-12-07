---
description: Architecture and code quality evaluation — feature layering, strict TS / DI / no `any`, build and dependency hygiene. Apply when scoring frontend readiness or reviewing structural / static code concerns.
---

# Architecture and Quality (§10, §11, §19)

Static, structural concerns — how the code is organized, how strict it is, and how clean the build inputs are.

---

## §10 — Code architecture + layering (max 10)

**Look at:**
- Folder structure — feature folders (`features/invoices/`, `features/auth/`) vs. type folders (`components/`, `hooks/`, `services/`)
- Per-feature layering: `presentation/` (React components, hooks), `domain/` (pure logic, types, validators), `infrastructure/` (API clients, storage, network)
- Public barrel per feature (`features/invoices/index.ts` re-exports only the public API)
- Cross-feature imports — do features import from each other's internals (`features/invoices/domain/...`) or only from public barrels (`features/invoices`)?
- Framework-agnostic domain — can domain logic compile without React/Next.js imports?
- Lint rule enforcing the import boundaries (`eslint-plugin-boundaries`, `eslint-plugin-import` with `no-restricted-imports`)

| Band | Score | Evidence pattern |
|---|---|---|
| 0 | 0 | Type-folders only (`components/ services/ hooks/`); everything imported from everywhere |
| Low | 2-4 | Feature folders exist but no internal layering; cross-feature imports go anywhere |
| Mid | 5-7 | Feature folders + per-feature `presentation` / `domain` / `infrastructure` split + public barrel (`index.ts`) per feature |
| High | 8-10 | All of Mid + lint rule enforcing no-cross-feature-internal-imports + domain layer compiles without framework imports (testable with vanilla TS / Vitest, no JSX) |

---

## §11 — Code quality — strict TS, DI, no `any` (max 10)

**This category partly evaluates adherence to `writing-frontend-code/typescript.md`.**

**Look at (TS strictness — delegated to conventions):**
- `tsconfig.json` strict flags: `strict`, `noUncheckedIndexedAccess`, `exactOptionalPropertyTypes`, `noFallthroughCasesInSwitch`
- `any` usage in new code (legacy `any` is tolerated per conventions; new is not)
- `!` non-null assertion usage in new code
- `??` and `?.` vs. `||` and ternary for null guards
- `@ts-ignore` vs. `@ts-expect-error` vs. fixing the type

**Look at (architecture — not in conventions):**
- Dependency injection — are use cases / services constructor-injected, or do they directly import network/storage modules?
- Composition root — single place at app boot that wires concrete implementations into abstract interfaces
- `Result<T, E>` discriminated union for fallible operations vs. throwing exceptions
- Floating promises — `void` on intentional fire-and-forget, otherwise `await` or `.catch`

| Band | Score | Evidence pattern |
|---|---|---|
| 0 | 0 | `strict: false`. `any` everywhere. `!` everywhere. No DI |
| Low | 2-4 | `strict: true` only (no extra flags). Many casts. No DI. Use cases import infrastructure directly |
| Mid | 5-7 | Full strict-mode flags (`noUncheckedIndexedAccess`, `exactOptionalPropertyTypes`); few casts; constructor-injected use cases for the core feature(s) |
| High | 8-10 | All of Mid + zero `any` in new code + `Result<T, E>` types for fallible operations + a composition root file + zero floating promises (lint rule `no-floating-promises` enabled and clean) |

---

## §19 — Build & dependency hygiene (max 6)

**Look at:**
- Lockfile committed (`package-lock.json`, `yarn.lock`, `pnpm-lock.yaml`)
- Node version pinned — `.nvmrc`, `engines` field in `package.json`, Volta config
- Dependency updater configured — Renovate, Dependabot (`renovate.json`, `.github/dependabot.yml`)
- Duplicate dependencies — `npm dedupe` clean, no two versions of React or major libs
- Unused dependencies — `depcheck` clean
- Security audit — `npm audit` / `yarn audit` no high/critical, or whitelisted with reason
- Build is reproducible — same lockfile + same Node version yields same bundle

| Band | Score | Evidence pattern |
|---|---|---|
| 0 | 0 | No lockfile, or lockfile not committed; no Node pin |
| Low | 1-2 | Lockfile committed; Node pinned somewhere (`.nvmrc` or `engines`) |
| Mid | 3-4 | All of Low + Renovate or Dependabot configured + `npm audit` checked + no obvious unused or duplicate deps |
| High | 5-6 | All of Mid + audit gate in CI (high/critical fail the build) + `depcheck` and `npm ls` clean + dependency PRs reviewed regularly (recent merge history shows it) |
