---
description: Testing strategy evaluation — unit, integration with MSW, Playwright E2E, axe-core, coverage. Apply when scoring frontend readiness or reviewing the test suite.
---

# Testing (§13)

Pre-production confidence — what would catch a regression before a user does.

---

## §13 — Testing strategy (max 6)

**Look at:**
- Unit tests — Vitest / Jest with React Testing Library; pure logic tested without React
- Integration tests with MSW (or equivalent network mocking) — components under test exercise their real fetch code against in-test handlers
- E2E tests — Playwright (or Cypress); at least the critical user flows (login, primary task, logout) covered
- `axe-core` integration — `jest-axe` for component tests, `@axe-core/playwright` for E2E
- Coverage configuration — `vitest --coverage`, `jest --coverage`; threshold gate in CI
- Lighthouse CI for a11y score (≥ 90 typically expected)
- Tests run in CI and block merges on failure

**Test pyramid expectation:**
- Many unit tests (logic, hooks, pure functions)
- Fewer integration tests (component + real fetch + MSW)
- Even fewer E2E tests (just the critical flows)

| Band | Score | Evidence pattern |
|---|---|---|
| 0 | 0 | No tests, or tests exist but don't run in CI |
| Low | 1-2 | Some unit tests; no integration; no E2E; no coverage gate |
| Mid | 3-4 | Unit tests + integration tests with MSW + at least 3 E2E flows covering critical paths (login, primary task, logout/cleanup) |
| High | 5-6 | All of Mid + `axe-core` assertions per E2E step (or in component tests for every reusable component) + Lighthouse a11y CI ≥ 90 + coverage gate ≥ 60% with no exemptions |

**Cross-ref:** Tests for view-state coverage (loading/empty/success/error) — these should be **per-view integration tests**, since `writing-frontend-code/ux-laws.md` mandates the four states.

**Anti-patterns to flag:**
- Tests that mock the component's own logic instead of MSW-ing its network calls
- Snapshot tests as the only assertion
- E2E tests that share state between specs
- No `await` discipline — flaky tests papered over with retries instead of fixed waits
