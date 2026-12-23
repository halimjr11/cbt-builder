# Readiness to Deploy (RTD) & Infrastructure Hardening Template

Adapt to the user's deployment target (Docker Compose, Kubernetes, systemd bare-metal VPS, or managed PaaS).

## 1. Release Readiness Matrix

| Gate | Requirement | Evidence Needed |
| --- | --- | --- |
| Build & Typecheck | Production build succeeds with 0 errors | Exact build command + exit code 0 |
| Functional CBT QA | Multi-cycle API lifecycle (free quota, credit/order, resume, section lock, media cap, scoring) | Test runner summary & status counts |
| Security Regression | All items in `security-checklist.md` pass on isolated QA | Static SQL check + live assertion output |
| Real-Browser UI Gate | Zero console/page errors, zero overflow at `1366`, `768`, `375`, `320` px, keyboard & a11y verified | Browser suite output + viewport screenshots |
| Infrastructure & Secrets | TLS/HSTS, firewall (`22`/`80`/`443`), non-root runtime, private DB network, strong prod secrets | Proxy config validation + live smoke probe |

Decision rubric:
- **GO:** All 5 gates PASS (or only external ops items like DNS pointing remain).
- **CONDITIONAL GO:** Functional/UI pass, but non-critical hardening or staging-only items remain clearly listed.
- **NO-GO:** Any open High/Critical security flaw, data race, or broken exam integrity rule.

## 2. Infrastructure Hardening Checklist (Infra-Agnostic)

- **Reverse Proxy / Edge (Caddy, Nginx, Traefik, Cloudflare, ALB):**
  - Terminate TLS with valid certificates and send `Strict-Transport-Security: max-age=31536000; includeSubDomains`.
  - Forward exact `Host` / `X-Forwarded-Host`, `X-Forwarded-For`, and preserve incoming `X-Forwarded-Proto`.
  - Explicitly block or omit public static routes for private exam media (`/audio/`, `/media/` -> `404`).
  - Apply edge rate limiting on `/api/login` and `/api/register` (`429`).
- **Runtime / Containers (if using Docker/OCI):**
  - Run app and web processes as non-root (`USER node` / unprivileged UID).
  - Mount private exam media read-only (`:ro`) ONLY into the backend service, never into the static web/proxy container.
  - Place database and backend on an isolated internal network (`internal: true`); expose only the edge proxy to public ports `80`/`443`.
  - Set `security_opt: ["no-new-privileges:true"]` and healthchecks on DB and API services.
- **Host & Operations:**
  - SSH key authentication verified before disabling password login; firewall permits only SSH + HTTP/HTTPS.
  - Production `.env` / secrets locked to `chmod 600` with strong URL-safe random credentials; demo/tester seeding disabled.
  - Automated daily database backup (`pg_dump` / `mysqldump` / snapshot) tested with at least one restore drill.

## 3. Post-Deploy 15-Minute Verification & Rollback

1. Verify health endpoint (`200`), TLS certificate + HSTS + CSP headers, and public media block (`404`).
2. Verify demo accounts rejected (`401`), production admin login works, refresh cookie carries `HttpOnly; SameSite=Strict; Secure` (`__Host-`), and `Origin` mismatch returns `403`.
3. Verify one end-to-end practice attempt (start -> gated media -> advance -> finish -> review) on a disposable test account, then clean up.
4. **Rollback plan:** Document exact steps to redeploy the previous known-good release tag/image, restore the pre-deploy database snapshot if schema changed, and reload proxy config.
