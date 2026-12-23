---
name: cbt-hardening-qa
description: >-
  Run defensive security audits, anti-tamper regression tests, multi-cycle CBT API QA,
  multi-viewport browser verification, deployment hardening (any reverse proxy/container/host),
  and generate SECURITY-REPORT.md and RTD-REPORT.md. Use before releasing any CBT application
  to staging or production, regardless of tech stack. Antislop-powered and Serena-ready.
---

# CBT Hardening, QA & Readiness to Deploy (Framework-Agnostic, Antislop-Powered)

Verify functional correctness, defensive security posture, real-browser UI quality, and release readiness for any CBT application. Strictly defensive: validate controls against isolated local/QA instances only; never run unauthorized offensive attacks.

## Step 1: Automated API & Lifecycle QA (Multi-Cycle)

Build and run an isolated QA script (separate QA database/environment flag) verifying:
- **Entitlement & access lifecycle:** Free quota enforcement, quota exhaustion (`403`), rejected order leaves 0 credits, approved order grants 1 credit, duplicate approval/start race returns exactly one `200` and one `409`, resume never deducts another credit.
- **Exam packet integrity:** Unique question draw, expected section counts/order, no leaked answer keys/explanations/transcripts/raw media paths before finish.
- **Section & media locks:** Cross-section writes rejected (`400`), monotonic server section advancement (`POST /advance`), media play cap (`200` up to `maxPlays`, next `403`), post-section/post-finish media blocked (`403`/`409`), lowering `plays[]` rejected (`400`), review media blocked pre-finish (`403`) and allowed post-finish (`200`).
- **Concurrency & scoring:** Optimistic version conflicts (`409`), idempotent finish, deterministic server score calculation across revisions (mid-exam question edits do not alter in-flight attempt scoring).

## Step 2: Defensive Security Regression Audit

Verify every item in [references/security-checklist.md](./references/security-checklist.md) via both static inspection (using Serena `find_referencing_symbols` when available to audit every SQL/auth/media call site) and live isolated QA assertions:
- 100% parameterized queries (zero string interpolation in SQL).
- Public static media paths return `404`.
- `Sec-Fetch-Site` (`cross-site` and `same-site` -> `403`), mismatched `Origin` (`403`), missing/wrong `Content-Type` (`415`), oversized payload (`413`), malformed JSON `null`/`[]` (`400`), out-of-range Int32 IDs (`404`/`400`, never `500`).
- Refresh token rotation, replay rejection (`401`), logout revocation (`401`), immediate session revocation on admin demotion (`401`).
- Rate-limiter bucket isolation (exhausting login limit on one account returns `429` without blocking another user's session refresh).
- Response headers: `Content-Security-Policy`, `X-Content-Type-Options: nosniff`, `X-Frame-Options: DENY`, `Referrer-Policy: no-referrer`, HSTS on HTTPS, no `X-Powered-By` / server version banner.

## Step 3: Antislop Real-Browser Multi-Viewport Gate

Run automated browser checks (Playwright / Cypress / WebDriver) across at least `1366px`, `768px`, `375px`, and `320px`:
- Zero uncaught page errors and zero console errors.
- Zero horizontal overflow on document, modals, exam desk, navigator grid, and admin tables (`scrollWidth <= clientWidth + 1`).
- Keyboard accessibility (`Tab` produces visible `:focus-visible`, `Escape` closes modals and mobile drawers).
- Full participant flow: register -> profile -> start exam -> gated media directions & play limit persistence across reload -> sequential section advance -> finish -> review filters & on-demand blob media -> sign out.
- Full admin flow: sidebar collapse (desktop) & drawer (mobile), order approve/reject, question edit/restore, draft create/delete, role guard, direct sign out.

## Step 4: Hardened Deployment & RTD Report

Apply [references/release-rtd-template.md](./references/release-rtd-template.md) to verify proxy/container/host hardening (whatever infrastructure the user uses: Docker/Compose, systemd, Kubernetes, or PaaS) and write concise, evidence-backed `SECURITY-REPORT.md` and `RTD-REPORT.md` (zero filler, exact command/test results, clear GO / CONDITIONAL GO / NO-GO decision, and rollback steps).
