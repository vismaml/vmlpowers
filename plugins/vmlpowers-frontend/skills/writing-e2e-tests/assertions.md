---
description: Assertion discipline — web-first auto-retry, `waitForRequest` predicates, `expect.poll` for counters, `page.on("request")` accumulators, `getComputedStyle` for colors, and the one allowed use of `waitForTimeout`. Apply when writing or reviewing test bodies.
---

# Assertions

## Web-First, Auto-Retrying

Every `expect(locator).…` in Playwright retries until the test's timeout. Never wrap them in a hand-rolled poll, and never sleep before them:

```ts
await expect(page.getByText("12,345", { exact: true })).toBeVisible();       // will retry
await expect(page.getByTestId("skeleton-stat")).toHaveCount(0);              // will retry
await expect(page.getByTestId("histogram-chart-wrapper"))
  .toHaveAttribute("data-drift-mode", "true");                                // will retry
```

Use `toHaveCount(0)` to assert absence (survives late arrivals better than `not.toBeVisible()`).

## Request-Shape Assertions

The test cares about **what the app sends**, not just what it renders. Use `page.waitForRequest(predicate)` to await the specific call and (optionally) return the `Request` for further inspection:

```ts
function metricsBody(request: Request): Record<string, unknown> {
  const data = request.postData();
  return data ? (JSON.parse(data) as Record<string, unknown>) : {};
}

const docTypeReq = page.waitForRequest((req) =>
  req.url().includes("/api/v1/ssn/metrics-v2") &&
  req.method() === "POST" &&
  Array.isArray(metricsBody(req).documentTypes) &&
  (metricsBody(req).documentTypes as string[]).includes("Invoice"),
);
await page.getByRole("combobox", { name: "Document Type" }).click();
await page.getByRole("option", { name: "Invoice", exact: true }).click();
await page.keyboard.press("Escape");
await docTypeReq;

// Follow-up inspection on the resolved Request:
const fields = metricsBody(await fieldsReq).fields as string[];
expect(fields).toContain("DocumentType");
expect(fields).toContain("TotalInclVat");  // pre-existing defaults preserved
```

**Register the `waitForRequest` promise before the UI interaction.** Playwright otherwise races against an already-fired request.

## Refetch Counting — `expect.poll`

For `"clicking X refetches"`, poll the mutable `counts` from the mock helper:

```ts
await expect.poll(() => mocks.counts.histogram).toBeGreaterThanOrEqual(1);

const before = mocks.counts.histogram;
await page.getByRole("combobox", { name: "View by" }).click();
await page.getByRole("option", { name: "Entropy" }).click();

// See "waitForTimeout as a negative gate" below.
await page.waitForTimeout(400);
expect(mocks.counts.histogram).toBe(before);
```

## Payload Accumulator — `page.on("request")`

When the assertion is *"the second call's payload differs from the first's"*, accumulate all matching requests via `page.on("request")` and diff the parsed bodies:

```ts
const bodies: Array<Record<string, unknown>> = [];
page.on("request", (req) => {
  if (req.url().includes("/api/v1/ssn/metrics-v2") && req.method() === "POST") {
    try { bodies.push(JSON.parse(req.postData() || "{}") as Record<string, unknown>); }
    catch { /* ignore non-JSON */ }
  }
});

await mockMetrics(page, { body: successResponse });
await gotoMetrics(page);
await expect(page.getByText("DOCUMENTS", { exact: true })).toBeVisible();
expect(bodies.length).toBeGreaterThan(0);
const initialStart = bodies[0].startTime as number;

// Interact, then await a request whose payload differs from the first.
const dateReq = page.waitForRequest((req) =>
  req.url().includes("/api/v1/ssn/metrics-v2") &&
  req.method() === "POST" &&
  typeof metricsBody(req).startTime === "number" &&
  (metricsBody(req).startTime as number) > initialStart,
);
// … open picker, apply preset …
const body = metricsBody(await dateReq);
expect(body.startTime as number).toBeGreaterThan(initialStart);
expect(body.endTime as number).toBeGreaterThan(body.startTime as number);
```

## Computed Colours — `page.evaluate` + `getComputedStyle`

The DOM is the source of truth for rendered colour; match on the browser's canonicalised `rgb(r, g, b)` string:

```ts
// metricColors.correct (#03BD7E) canonicalises to rgb(3, 189, 126).
const hasCorrectColor = await page.evaluate(() =>
  Array.from(document.querySelectorAll("div")).some(
    (el) => getComputedStyle(el).backgroundColor === "rgb(3, 189, 126)",
  ),
);
expect(hasCorrectColor).toBe(true);
```

Never compare hex strings — the browser reports RGB and would never match.

## The Only Allowed `waitForTimeout`

`page.waitForTimeout(ms)` is a **negative-assertion gate**: give the app time to *not* do something (typically not fire a refetch), then assert the counter did not move.

```ts
await page.waitForTimeout(400);
expect(mocks.counts.histogram).toBe(before);
```

Never `waitForTimeout` before a positive assertion — that is exactly the anti-pattern `evaluating-frontend-readiness/testing.md` calls out. If a locator seems to need a sleep, the fix is a better auto-retry expectation, not a delay.

## Navigation Waits

Prefer relative paths against `baseURL`:

```ts
await page.goto("/ssn/metrics");                  // baseURL-relative
```

When the test's later steps depend on a specific first-render sentinel, wait for it explicitly:

```ts
await page.goto("/asgt/datasets");
await page.getByTestId("histogram-chart-wrapper").waitFor({ state: "visible" });
```

`waitForLoadState("networkidle")` is not a reliable signal when the app is expected to keep polling — use an app-owned DOM sentinel instead.

## Session-Storage Clean Slate (When It Matters)

Views that persist state in `sessionStorage` (drift mode, filter selections, presets) can leak between tests. Clear it before navigation:

```ts
await page.addInitScript(() => {
  try { window.sessionStorage.clear(); } catch { /* ignore */ }
});
await page.goto("/asgt/datasets");
```

Do this in the `goto` helper so every test in the suite gets the same starting state.

## Assertion Anti-Patterns

- Mixing `expect.poll` and `waitForTimeout` for the same wait — pick one; `expect.poll` for positive convergence, `waitForTimeout` only as a negative gate.
- `waitForRequest` after the interaction — races the network; always create the promise first.
- Comparing colours in hex — the browser reports RGB.
- Asserting on `getBy…().count()` synchronously via `await locator.count()` in a hand-rolled loop — use `expect(locator).toHaveCount(n)`; it retries automatically.
