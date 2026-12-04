---
description: Network mocking via `page.route` — mock function shape, options (body/status/delayMs/resolver), refetch counters, error → retry pattern, typed fixtures. Apply when writing or reviewing e2e helpers or route handlers.
---

# Mocking (Network Boundary)

## Why `page.route`, Not MSW

E2E is a **real browser hitting a real dev server**. Interception belongs at the network boundary of the browser's page. MSW is a Service Worker / Node interceptor designed for the *integration* layer (component + real fetch inside Jest/Vitest). Using MSW in e2e adds a second interception surface with different semantics — never do it.

## Mock Function Shape

Every helper file exports:

1. **URL glob constants** — uppercase, `*_GLOB`, one per endpoint. Playwright accepts `**/…` globs which match any base URL, so the same glob works locally and in CI.
2. **A `mock<Area>(page, options?)` function** that registers `page.route` handlers for every URL the view calls.
3. **`goto<View>(page)`** — navigates via `baseURL`-relative path and (when useful) awaits a first-render sentinel.


### Minimal (single endpoint, body-only options)

```ts
// e2e/<area>-helpers.ts
import type { Page } from "@playwright/test";
import { successResponse, type MetricsV2Response } from "./<area>-fixtures";

export const METRICS_V2_GLOB = "**/api/v1/ssn/metrics-v2";

interface MockMetricsOptions {
  body?: MetricsV2Response;  // defaults to the populated success fixture
  status?: number;           // >= 400 -> error envelope
  delayMs?: number;          // exercises the loading skeleton
}

export async function mockMetrics(
  page: Page,
  { body = successResponse, status = 200, delayMs = 0 }: MockMetricsOptions = {},
): Promise<void> {
  await page.route(METRICS_V2_GLOB, async (route) => {
    if (delayMs > 0) {
      await new Promise((r) => setTimeout(r, delayMs));
    }
    if (status >= 400) {
      await route.fulfill({
        status,
        contentType: "application/json",
        body: JSON.stringify({ error: "e2e injected failure" }),
      });
      return;
    }
    await route.fulfill({
      status,
      contentType: "application/json",
      body: JSON.stringify(body),
    });
  });
}
```

### Body-Conditional Resolver

When the same test needs different responses depending on the request payload (e.g. "field X is now selected → return a row for X"), swap `body` for a `resolver` callback that receives the parsed body:

```ts
interface MockOptions {
  resolver?: (body: ReportRequestBody) => ReportMetricsResponse;
  status?: number;
  delayMs?: number;
}

await page.route(REPORT_GLOB, async (route) => {
  if (delayMs > 0) await new Promise((r) => setTimeout(r, delayMs));
  if (status >= 400) { /* error envelope, return */ }

  let body: ReportRequestBody = {};
  try {
    body = JSON.parse(route.request().postData() || "{}") as ReportRequestBody;
  } catch { /* leave body empty */ }

  const response = resolver ? resolver(body) : baseResponse;
  await route.fulfill({ status: 200, contentType: "application/json", body: JSON.stringify(response) });
});
```

Consumer:
```ts
await mockReportMetrics(page, {
  resolver: (body) => (body.fields ?? []).includes("OrderNumber") ? withOrderNumber : baseResponse,
});
```

### Refetch / No-Refetch Counters

When the assertion is *"changing X refetches"* or *"changing Y does NOT refetch"*, return a **mutable `counts` object** from the mock function and mutate it inside each route handler:

```ts
export interface AsgtDatasetsMocks {
  counts: {
    flags: number; types: number; targets: number; histogram: number;
    positions: number; timeseries: number; trainings: number;
  };
}

export async function mockAsgtDatasets(page: Page): Promise<AsgtDatasetsMocks> {
  const mocks: AsgtDatasetsMocks = { counts: { /* zeros */ } };
  await page.route(HISTOGRAM_GLOB, async (route) => {
    mocks.counts.histogram++;
    await json(route, histogramResponse());
  });
  // …
  return mocks;
}
```

Consumer:
```ts
const mocks = await mockAsgtDatasets(page);
await gotoDatasets(page);

// apply filter -> histogram request
await expect.poll(() => mocks.counts.histogram).toBeGreaterThanOrEqual(1);
const before = mocks.counts.histogram;

// switch view-by metric -> pure client-side, no refetch
await page.getByRole("combobox", { name: "View by" }).click();
await page.getByRole("option", { name: "Entropy" }).click();
await page.waitForTimeout(400);
expect(mocks.counts.histogram).toBe(before);
```

The `waitForTimeout(400)` here is a **negative-assertion gate** — see `assertions.md`.

### Error State + Retry

`status >= 400` returns an error envelope so the view surfaces its error UI. To assert *"retry works"*, re-register the same glob with a success body **after** the initial failure — Playwright's later route handler wins:

```ts
await mockReportMetrics(page, { status: 502 });
await gotoReport(page);
await expect(page.getByText("Something failed. Please try again later.")).toBeVisible();

// Re-register — the next call now succeeds.
await mockReportMetrics(page, { resolver: () => baseResponse });
await page.getByRole("button", { name: "Try again" }).click();

await expect(page.getByText("12,345", { exact: true })).toBeVisible();
```

### Loading Skeleton

`delayMs` must be **greater than the view's own loading threshold** so the skeleton actually appears. If the view's `useDelayedLoading` hook waits 500 ms before showing skeletons, so tests use `1500 ms`:

```ts
await mockMetrics(page, { body: successResponse, delayMs: 1500 });
await gotoMetrics(page);
await expect(page.getByTestId("skeleton-stat").first()).toBeVisible();
// after the response lands, skeletons are gone.
await expect(page.getByText("1,234")).toBeVisible();
await expect(page.getByTestId("skeleton-stat")).toHaveCount(0);
```

## Typed Fixtures

Every mocked endpoint has a `*-fixtures.ts` file:

- **Types mirror the real server shape**, with a comment naming the server-side source of truth (e.g. a header comment citing the generated response type or the `src/services/...` module that defines it).
- **At minimum a populated success fixture**, plus zero / empty variants as needed. Numbers are chosen so **every displayed value is unique** (every percentage lands on a distinct visible string), which lets locators use plain `getByText("12,345")` without collision.
- **No hand-rolling per test** — build variants by spread + override:
  ```ts
  const withOrderNumber: ReportMetricsResponse = {
    ...baseResponse,
    fieldCorrectnessList: [...baseResponse.fieldCorrectnessList, { field: "OrderNumber", … }],
  };
  ```

## Anti-Patterns

- Mocking the **fetch layer** in the app under test (e.g. injecting stubs into modules) — that leaves the real HTTP path untested. Always intercept at `page.route`.
- Registering the same glob inside the test body instead of the helper, unless the test explicitly needs a per-test override (as in the retry test).
- Fixture strings that also appear in surrounding copy — forces `{ exact: true }` everywhere and breeds fragile locators.
- Silently swallowing `JSON.parse` errors on `postData()` **without** falling back to an empty body — the resolver must still respond, otherwise the view hangs (safe pattern: `try { … } catch { /* leave body empty */ }`).
