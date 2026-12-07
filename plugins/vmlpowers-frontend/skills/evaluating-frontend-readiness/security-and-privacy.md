---
description: Security and privacy evaluation — response headers, CSP, feature flags and runtime config, consent and PII. Apply when scoring frontend readiness or reviewing what reaches the client and what leaves it.
---

# Security and Privacy (§12, §20, §21)

What reaches the client, what runtime config controls behavior, and what data the client emits.

---

## §12 — Security headers + CSP (max 6)

**Look at:**
- Response header configuration — Next.js `next.config.ts` `headers()`, Vite + middleware, or platform-level config (nginx, Cloud Run)
- CSP — `Content-Security-Policy` with `default-src 'self'`; no `'unsafe-inline'` (or scoped via nonces/hashes)
- HSTS — `Strict-Transport-Security: max-age=...; includeSubDomains; preload`
- `X-Content-Type-Options: nosniff`
- `Referrer-Policy: strict-origin-when-cross-origin` (or similar)
- `Permissions-Policy` — disables unused browser features (camera, microphone, geolocation, etc.)
- `X-Frame-Options: DENY` or `frame-ancestors` in CSP
- No inline `<script>` or `<style>` (or only with nonce/hash)
- Iframes — `sandbox` attribute applied
- CDN-loaded assets — Subresource Integrity (`integrity="sha384-..."`)

| Band | Score | Evidence pattern |
|---|---|---|
| 0 | 0 | No headers configured |
| Low | 1-2 | Some basic headers (`X-Content-Type-Options`, basic CSP), no HSTS, no Permissions-Policy |
| Mid | 3-4 | Strict CSP (`default-src 'self'`, no `'unsafe-inline'` in production) + HSTS + nosniff + Referrer-Policy |
| High | 5-6 | All of Mid + Permissions-Policy disabling unused features + iframes sandboxed + SRI on any CDN-loaded assets + CSP report endpoint configured |

**Note for Next.js apps:** headers go in `next.config.ts` `headers()`. For React-only SPAs, headers come from the hosting platform (Cloud Run service config, nginx, Cloudflare).

---

## §20 — Feature flags & runtime config (max 4)

**Look at:**
- Environment variables for runtime config — backend URLs, feature toggles, telemetry endpoints
- No hardcoded URLs in source (search for `http://localhost`, hardcoded production domains)
- No secrets in the client bundle — anything bundled is public; secrets stay server-side (Next.js: only `NEXT_PUBLIC_*` reaches the client)
- Feature flag system — LaunchDarkly, PostHog, Unleash, or a homegrown solution backed by a config endpoint
- Flag flips do not require a rebuild — runtime check, not build-time `process.env`

| Band | Score | Evidence pattern |
|---|---|---|
| 0 | 0 | Hardcoded URLs, no env separation, secrets visible in committed `.env` files |
| Low | 1-2 | Env-driven URLs via `.env` per environment; flags are just `process.env.FEATURE_X` checked at build time |
| Mid | 3 | All of Low + a feature flag system (third-party or homegrown via a config endpoint); no secrets in client bundle; clean separation of public vs. private env vars |
| High | 4 | All of Mid + flags evaluated at runtime against user/context (not just on/off globally) + audit trail of flag changes |

---

## §21 — Privacy, consent, telemetry (max 6)

**Look at:**
- Consent banner / preference center where required by jurisdiction (GDPR, ePrivacy) — applies to public-facing apps
- Analytics tools fire only after consent (or are explicitly excluded as "essential")
- PII redaction in client logs — emails, names, document contents not sent to telemetry verbatim
- Analytics opt-out path that actually disables tracking
- Cookie inventory — every cookie has a declared purpose and category (essential / analytics / marketing)
- Data sent to third parties (Sentry, GA, Mixpanel) configured to scrub PII in transit (Sentry: `beforeSend` PII scrubbers)

**Note:** for **internal-only apps** with authenticated employees and no public consent obligation, much of this category is N/A. Score Low or Mid based on the PII/log handling alone in that case — record the scope choice.

| Band | Score | Evidence pattern |
|---|---|---|
| 0 | 0 | No consent (where required); raw PII in client logs and telemetry; no opt-out |
| Low | 1-2 | Cookie banner present but does nothing (analytics fires regardless); some PII fields included in logs |
| Mid | 3-4 | Consent banner gates analytics correctly + PII redacted from client logs (e.g. Sentry `beforeSend` filters) + opt-out actually disables tracking |
| High | 5-6 | All of Mid + every cookie has declared purpose/category + analytics scope minimal (no contents, only event names + opaque IDs) + privacy policy linked from consent UI + auditable consent ledger |
