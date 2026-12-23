# CBT Defensive Security Checklist (Stack-Agnostic)

Every item below must be verified statically and by automated regression tests against an isolated QA environment before public launch.

## A. Data & Query Safety
- [ ] All SQL/ORM queries use bound parameters (`$1..$n`, `?`, named params); zero string concatenation or template interpolation in query text.
- [ ] Route parameters validated strictly (UUID format or safe Int32 `0..2147483647`) before reaching the database so overflows return `400`/`404`, never `500`.
- [ ] All JSON mutation handlers reject `null`, arrays `[]`, and unexpected primitives with `400`.
- [ ] Strict request body size limit (e.g., `32KB-64KB` for JSON endpoints) enforced at both proxy and app layers (`413`).
- [ ] All admin listing queries enforce `LIMIT` / pagination caps.

## B. Authentication, Sessions & RBAC
- [ ] Passwords hashed with `scrypt`, `argon2id`, or `bcrypt` with per-user random salt and constant-time verification (including dummy check on unknown username to reduce timing leaks).
- [ ] Access and refresh tokens generated with >= 256-bit CSPRNG; database stores only SHA-256 (or equivalent) hashes.
- [ ] Refresh cookies use `HttpOnly; SameSite=Strict; Path=/`, plus `Secure` and `__Host-` prefix on HTTPS.
- [ ] Refresh rotation is atomic; replaying a consumed refresh token or old access token fails (`401`); logout invalidates the full session (`401`).
- [ ] Every admin endpoint enforces server-side `is_admin` check (`403` for non-admins, `401` for unauthenticated).
- [ ] Root/self admin accounts cannot be demoted; demoting any admin immediately deletes all of their active sessions.
- [ ] Demo / seed tester accounts disabled in production (`CBT_DISABLE_DEMO=1` or omitted from prod seed).

## C. CSRF, Origin & Rate-Limit Isolation
- [ ] Mutating HTTP methods reject `Sec-Fetch-Site` whenever present and not `same-origin` or `none` (`403`, blocking sibling-subdomain `same-site` CSRF too).
- [ ] Mutating requests with an `Origin` header must match the trusted host (`X-Forwarded-Host` or `Host`, `403` on mismatch).
- [ ] JSON mutation methods (`POST`, `PUT`, `PATCH`) require `application/json` content-type even on empty bodies (`415`).
- [ ] Rate limiter uses separate buckets per endpoint (login brute-force cannot starve `/refresh` for active examinees).
- [ ] Login throttle keys on composite `ip + username` (tight limit, e.g., 10/min) plus a higher per-IP cap (e.g., 120/min), using expired-entry cleanup + oldest eviction rather than global fail-closed `429`.
- [ ] Reverse proxy adds outer edge rate limiting on `/login` and `/register` with trusted real-IP forwarding (`X-Forwarded-For`).

## D. Exam Integrity & Gated Media
- [ ] Answer keys, explanations, transcripts, and internal scoring weights never appear in active attempt responses (`finished IS NULL`).
- [ ] Exam media files live strictly outside web-served static roots; public `/audio/` or `/media/` routes return `404`.
- [ ] Active media endpoint enforces auth, ownership, unfinished status (`409`), allowed section (`403`), replay limit (`403`), and file existence BEFORE incrementing play counter, then streams asynchronously (`Cache-Control: private, no-store`, `Content-Disposition: inline`).
- [ ] Review media endpoint requires owner + `finished IS NOT NULL`; admin preview endpoint requires `is_admin`.
- [ ] Sequential section lock enforced server-side (`attempts.section` + `POST /advance`); `PUT /attempts/:id` rejects out-of-section index or answer mutations (`400`).
- [ ] Attempt deadline (`deadline_at`), credit deduction, and scoring calculated strictly on the server inside locked transactions (`FOR UPDATE`).

## E. Transport, Headers & Runtime Hardening
- [ ] Web layer sends `Content-Security-Policy` (`default-src 'self'`, `media-src 'self' blob:`, `object-src 'none'`, `frame-ancestors 'none'`), `X-Content-Type-Options: nosniff`, `X-Frame-Options: DENY`, `Referrer-Policy: no-referrer`, `Permissions-Policy`.
- [ ] TLS edge sends `Strict-Transport-Security: max-age=31536000; includeSubDomains`.
- [ ] Framework/server fingerprints disabled (`poweredByHeader: false`, `server_tokens off`).
- [ ] Containers/services run as non-root user, database sits on an internal non-public network (`internal: true`), `no-new-privileges:true` enabled, secrets stored in `chmod 600` env/secret manager (never committed to git).
