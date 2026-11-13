# TEC Domain App Template — Claude Code Instructions

## What This Repo Is

The **golden starter template** for a new app in the TEC Federated Platform.
It ships a correct, Portal-ready skeleton: Hub SSO, dual-mode Pi payments,
CSRF, legal pages, and CI policy guards. Clone it, run the "New app setup"
checklist below, and you have a compliant app — no missing pieces.

**Reference of record:** `yasira82/tec-knowledge-base` — especially
`C-12_Dual_Mode_Payment.md` (payment + anti-regression) and
`audits/PORTAL_SUBMISSION_RUNBOOK_*.md`.

---

## Stack

- Next.js 15 App Router + TypeScript strict · React 18
- `@yasser172/tec-ui` (design system) · `@yasser172/tec-auth` · `@yasser172/tec-sdk`
- Vitest (unit) + Playwright (e2e) · Deployment: Vercel

---

## Architecture Rules (non-negotiable)

### CSRF — middleware ONLY (P2 single source of truth)
CSRF is enforced in **`middleware.ts`** and **nowhere else**: a request is trusted
if the double-submit token matches **OR** it is first-party (Origin host === Host /
`*.tecosystem.app`).
- ❌ **NEVER** add a CSRF check inside a route handler (`csrfCookie !== csrfHeader`
  → 403). It 403's legit Mode-2 payments in Pi Browser (drops `sameSite=None`
  cookies). The CI `payment-policy` job fails the build if you do. (KB C-12 §11)
- ✅ A route may *forward* `x-csrf-token` to a downstream call; it must never *validate* it.

### ADR-007 — Dual-mode payment (Pi foreign session)
Every buy handler MUST guard before touching `window.Pi`:
```typescript
const isHubNavigation = () =>
  document.referrer.toLowerCase().includes('hub.tecosystem.app');
if (isHubNavigation() || !(window as any).Pi || !piReady) {
  redirectToHubPayment(...);   // Mode 1: Hub modal → /hub?pay=1&...
  return;
}
// Mode 2: standalone — createPaymentRecord() then createU2APayment() (src/lib/pi-payment.ts)
```

### ADR-009 — Unified payment contract
`amount` is a **number**; gateway path is **`/api/payment/*`** (singular); the only
inter-service header is **`x-internal-key`** + `INTERNAL_SECRET`. Don't re-declare
payment Zod locally — shapes live in `@yasser172/tec-sdk`.

### Two-SDK boundary
```
Client components → src/lib-client/*  (browser state, Pi hooks)
API routes (BFF)  → @yasser172/tec-sdk via /api/bff/*  (server-only)
```

### Auth / cookies (LOCKED)
SSO via Hub cookies `tec_access_token`, `tec_csrf`, `tec_user`. Never localStorage.
Identity is derived from the `tec_user` cookie server-side — **never from the request body**.

---

## What's included

```
middleware.ts                              CSRF (double-submit OR Origin) + page guard
src/app/api/auth/sso-callback/route.ts     Hub SSO landing (open-redirect-safe)
src/app/api/auth/refresh/route.ts          token refresh
src/lib/sso-once.ts                        a sign-in token used ONCE across every instance — asked of auth-service (/api/auth/sso/consume); no jti, or no answer → refused (P6)
src/app/api/csp-report/route.ts            where the Report-Only connect-src list reports what it WOULD block (host only) — enforce the named list only after a Pi Browser sign-in and payment report nothing (TEC-AUDIT-0051)
src/app/api/auth/pi-login/route.ts         the app signs ITSELF in: Pi token → one-time token for its own sso-callback (C-123 §3)
src/lib/pi/self-sign-in.ts                 standalone visit (Quest · campaign · Pi's app list) with no session → sign in once, never loop
src/components/pi/SignInGate.tsx           the door: /app shows "Sign in with Pi" before any screen when there is no session (C-123 §10); a Hub visit goes straight through
src/app/api/bff/payment/{create,approve,complete,resolve-incomplete}/route.ts
docs/examples/bff-route.example.ts         example domain route — copy to src/app/api/bff/<resource>/
src/lib/gateway-fetch.ts                   the ONE way a BFF calls the gateway (deadline past the gateway's 504; TEC-AUDIT-0033)
src/app/api/health/route.ts                health endpoint (C-92/C-96) — fail-safe, public, never 500s
src/app/api/ready/route.ts                 readiness (C-92/C-96) — public, 503 when a dependency is unusable
src/lib/pi-payment.ts                      createPaymentRecord + createU2APayment
src/lib/pi/PiRuntime.ts                    PAL — single choke-point for window.Pi.* (R1)
src/lib/pi/PiCircuitBreaker.ts             CLOSED→OPEN→HALF_OPEN (3 fails → 60s)
src/lib/flags.ts                           feature flags (NEXT_PUBLIC_FLAG_*) + useFlag
src/lib/observability/logger.ts            structured JSON logger (log.info/warn/error) — no silent failures (C-96)
src/lib/observability/reportError.ts       Sentry-ready error reporter (single swap-point)
src/lib/subscription/pro-status.ts         CANONICAL Pro-status resolver (nested-envelope unwrap) — import, don't re-parse
src/app/api/bff/subscription/route.ts      GET /api/bff/subscription → { pro, plan, isExpired, daysRemaining }
src/app/privacy/page.tsx · terms/page.tsx  Pi Portal legal pages
src/styles/tec-design-tokens.css           import in app/layout.tsx
.github/workflows/ci.yml                   payment-policy + CSRF guard + lint/typecheck/test/build
```

**v2 (production-ready by default):** every new app ships
- `/api/health` — uniform C-92 signal (platform health runtime + observability scrape + SLO/runtime-evidence loop);
- `/api/ready` — the counterpart, and **deliberately the opposite of health in one respect**:

  ```
  health  → "am I alive?"   — ALWAYS 200, never blocks a deploy
  ready   → "can I serve?"  — 503 when a dependency I need is unusable
  ```

  One endpoint cannot be both. Health must never fail under load: during the
  "Backend Offline" incident (NEW-W) a liveness check that failed while the gateway
  was merely busy reported the platform down, and **the false alarm was the outage
  people saw**. But an endpoint that always answers 200 can never gate a rollout or
  take a broken instance out of rotation — so readiness is a second endpoint that
  **is allowed, and required, to fail**. Unconfigured counts as not-ready (P6): an
  app that does not know where its gateway is cannot serve a signed-in user, and
  "no config" must never read as "fine". `tec-asset-service` has had this split
  since the start; `ready-route.test.ts` pins it here.
- structured `log` + `reportError` — use `log.error`/`reportError` in catch blocks (a silent error handler is an invisible failure, C-96; `reportError` is the one place to wire Sentry per app);
- `PiRuntime` (PAL) + `PiCircuitBreaker` — never call `window.Pi.*` directly; go through PiRuntime so an SDK change is a one-file fix (R1) and flapping is contained;
- `flags.ts` — feature flags from day one (`NEXT_PUBLIC_FLAG_<NAME>`);
- **Pro-status resolver** — gate any Pro feature with `resolveProStatus(token)` /
  `resolveProState(token)` from `src/lib/subscription/pro-status.ts`. Subscription is
  commerce-owned (C-47); this reads the LIVE status with the session token and unwraps
  the **nested** envelope `{ data: { subscription: { plan, isActive, isExpired,
  current_period_end, daysRemaining } } }` in ONE place. **Do NOT hand-roll another
  parser** — a per-app copy that read `.data.plan` (flat) once locked Pro OFF for every
  paying user across the fleet. `pro-status.test.ts` pins it against the real shape;
  fails closed to FREE (P6). `daysRemaining`/`isExpired` drive a renewal reminder.
  **It reads THIS app's Pro (`?app=<APP_SOURCE>`)** — each app's Pro is its own, the
  Hub plan is separate (owner, 2026-10-02; tec-core-backend #356). Put
  `<CancelProButton />` (`src/components/pro`) in your Pro card's "You're on Pro" state:
  it cancels this app's Pro only (`POST /api/bff/subscription/cancel`). It hides for the
  Founding gift (`legacy`, nothing of this app's to cancel) — except for an admin, who
  may switch the gift off in one app to test it as FREE; Re-grant restores it.
- coverage gate — `npm run test:coverage` (add devDep `@vitest/coverage-v8`; 60% floor, raise as the app grows).

---

## A fix here must reach the apps — `template-sync.json`

`template-sync.json` lists what every app made from this template must carry: **shared**
files (byte for byte), **markers** (a fix inside a file each app customises), pinned
**dependencies**, the fleet apps that are **untracked** (not made from here), and per-app
**exceptions** — each with its reason.

- `node scripts/template-sync.mjs check <app-dir> --repo <Repo>` — what that app lacks.
- `node scripts/template-sync.mjs apply <app-dir> --repo <Repo>` — copies the shared files in and
  prints what is left for a person (markers, versions). Then the app's tests, then one PR.
- `.github/workflows/fleet-drift.yml` runs `fleet` after every merge here and every Monday on
  every app in the KB's `architecture/app-fleet.yaml`, and keeps ONE issue (label `fleet-drift`).
  An app not under `untracked` is checked — a new app is covered the day it joins the fleet.

**Changing a shared file here is half the change.** The other half is the apps; the issue says
which. A fix made first in an app belongs here too — Round 3's ArrivalReport (re-send after ten
minutes, the `/pi-test` trace) lived in Life and Zone only until 11 Nov 2026; it is here now.
Why this exists: 11 Nov 2026, a fix went to 16 apps by hand and NBF and
Brookfield — weeks behind, the sign-in door included — were missed, with nothing to say so.

---

## CI economics — every workflow here carries `concurrency`

`ci.yml`, `e2e.yml` and `codeql.yml` each open with:

```yaml
concurrency:
  group: ${{ github.workflow }}-${{ github.ref }}
  cancel-in-progress: ${{ github.ref != 'refs/heads/main' }}
```

**Keep it, and keep it in this exact spelling.** A new workflow added to an app
without it makes every intermediate push on a PR branch pay for a full pipeline —
five CI jobs, a CodeQL analysis, and a Playwright install-build-and-run — answering
a question about a commit nobody will look at again.

**`main` is deliberately excluded from cancellation.** A run there is the post-merge
record and the status a deploy gate reads; cancelling it trades money for the one
signal worth keeping. `cancel-in-progress: true` is the WRONG form — tec-app carried
it and was killing its own main runs until September 2026.

> **Why this section exists.** This rule was live in `tec-knowledge-base`'s
> `knowledge-ci.yml` for months, and in a weaker variant in `tec-app`. **This
> template did not have it — so all 23 apps cloned from it were born without it**,
> and the platform paid for two years of superseded pipelines before anyone added up
> the bill. A rule that lives in one repo and not in the template is a rule the fleet
> does not have. Same shape as the `^1.1.0` caret trap (C-02 Session 46) and the
> Dependabot config: learned once, never propagated.

CodeQL here runs on `pull_request` + a weekly `schedule` and **not** on `push: main` —
the PR run already analysed that exact code, and the weekly run keeps the Security-tab
baseline (what ages and closes alerts) refreshing on the default branch.

**Tag-triggered workflows (`release.yml`, any publish) must NOT get `concurrency`** —
a release or an npm publish must never be cancellable mid-flight.

---

## New app setup checklist

```
□ package.json: set "name"
□ middleware.ts: adjust PROTECTED_ROUTES
□ sso-callback/route.ts: set ALLOWED_AUDIENCES + DEFAULT_REDIRECT to your domain
□ src/lib/app-source.ts: set APP_SOURCE slug (ONE place — pi-payment.ts + payment/create
   both import it, so they can't drift). Also set the matching PI_API_KEY_<SLUG> on
   tec-payment-service — else Mode-2 approve fails with Pi 404 (KB C-12 §11). CI blocks 'app'.
□ privacy/page.tsx + terms/page.tsx: set APP / DOMAIN / governing law / contacts
□ Add ADR-007 isHubNavigation() guard to every buy handler
□ .env: API_GATEWAY_URL · INTERNAL_SECRET · SSO_SECRET · NEXT_PUBLIC_PI_APP_ID · PI_SANDBOX=false (prod)
   ⚠️ NEXT_PUBLIC_HUB_URL / NEXT_PUBLIC_APP_URL must be REAL https URLs (or unset).
      A placeholder like `C_HUB_URL` becomes the login + Mode-1 payment redirect
      target → `C_HUB_URL/hub` → 404 (July 2026 System incident). NEXT_PUBLIC_* is
      inlined at BUILD time — you MUST redeploy after changing it. The code now
      ignores a non-http value and falls back, but keep the env clean anyway.
□ Pi Developer Portal: register domain + App ID; set /privacy + /terms URLs
□ Verify a real Pi payment Mode 1 (via Hub) AND Mode 2 (standalone)
```

---

## What NOT To Do

- Do NOT validate CSRF in a route handler — middleware only (CI blocks it)
- Do NOT send `amount` as a string, or use `/payments` / `x-service-secret`
- Do NOT skip the ADR-007 `isHubNavigation()` guard before `window.Pi`
- Do NOT store tokens in localStorage; do NOT derive identity from the body
- Do NOT add `NEXT_PUBLIC_*` for internal service URLs or `INTERNAL_SECRET`
- Do NOT use an open `redirect` param without the same-origin guard (open redirect)
- Do NOT set `NEXT_PUBLIC_HUB_URL` / `NEXT_PUBLIC_APP_URL` to a non-URL placeholder
  (e.g. `C_HUB_URL`) — it becomes the redirect target → 404. Real https URL or unset.

---

## Commit Convention

```
feat(scope):  new feature      fix(payment): payment flow fix (test carefully)
fix(scope):   bug fix          chore(scope): build/config
```

---

## Skills

Available via plugin — invoke automatically when the situation matches:

| Situation | Skill |
|-----------|-------|
| Writing new feature or fixing a bug → use TDD | `/tdd` |
| Bug, regression, or unexpected behavior | `/diagnose` |
| Writing or modifying tests | `/test-guard` |
| Writing or modifying BFF routes, payment handlers, or API contracts | `/clean-code-guard` |
| Updating docs, CLAUDE.md, or knowledge-base entries | `/docs-guard` |
| Planning a new feature or architectural decision | `/grill-with-docs` |
| Breaking down a roadmap item into GitHub Issues | `/to-issues` |
| Session is getting long or context is filling up | `/handoff` |
| Adding pre-commit hooks to this repo | `/setup-pre-commit` |
