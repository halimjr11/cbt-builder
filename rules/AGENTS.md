# CBT Builder Kit Rules (Framework-Agnostic, Antislop-Powered, Serena-Ready)

Apply these invariants whenever designing, wireframing, implementing, auditing, or deploying any Computer-Based Test (CBT) system.

## 1. Domain & Framework Neutrality
- Never lock the project to a single exam domain (TOEFL, CPNS, UTBK, certification) or stack (Next.js, NestJS, Laravel, Django, Go, PostgreSQL, MySQL, SQLite, Docker).
- Extract exam structure (`sections[]`, `timerMode`, `navigationMode`, `mediaRule`, `scoringStrategy`, `accessModel`) into an explicit domain config before coding.
- Follow the user's requested language, framework, ORM/SQL driver, and deployment target cleanly.

## 2. Server-Authoritative Exam Integrity
- Compute and enforce deadlines, attempt quotas, paid credits/tickets, section advancement, media replay counters, and final scores strictly on the server.
- Treat client clocks, client-submitted section numbers, and client-submitted play counters as display hints only.
- Enforce optimistic concurrency (`version`) on answer saves and atomic database transactions with row-level locks (`FOR UPDATE` or equivalent) for starting attempts, redeeming credits, and approving orders.
- Enforce unique active attempt per user and unique pending order per user at the database layer.

## 3. Confidentiality Before Submission
- Never return answer keys, explanations, transcripts, or internal grading weights while an attempt is unfinished (`finished IS NULL`).
- Never place exam media (audio, video, protected PDFs, diagrams) inside public static asset directories (`public/`, `static/`, `storage/app/public/`).
- Serve active exam media only through an authenticated, owner-checked, limit-enforced endpoint with `Cache-Control: private, no-store`, `Content-Disposition: inline`, and `X-Content-Type-Options: nosniff`.
- Serve review media only after `finished IS NOT NULL` to the attempt owner, and admin preview media only to authenticated admins.

## 4. Defensive Security Invariants
- Use 100% parameterized / bound queries; validate route IDs (UUID or bounded Int32 `0..2147483647`) and reject malformed bodies (`null`, `[]`, non-object) with `400`, never `500`.
- Hash passwords with strong KDF (`scrypt` / `argon2id` / `bcrypt`) using constant-time comparison; store only hashes of session/refresh tokens.
- Set refresh cookies `HttpOnly; SameSite=Strict; Path=/` (add `Secure` and `__Host-` prefix under HTTPS).
- Reject mutating requests with cross-origin or sibling-site `Sec-Fetch-Site` (allow only `same-origin` or `none`), validate `Origin` against expected host, and require JSON content-type on JSON mutation endpoints.
- Isolate rate-limit buckets per endpoint (never let login brute-force exhaust session refresh); key login throttling on composite `ip + username` plus a higher per-IP ceiling, using expiry sweep + oldest eviction (never global fail-closed lockout).
- Immediately revoke all active sessions of a user when their admin/elevated role is removed.
- Ship `Content-Security-Policy`, `X-Content-Type-Options: nosniff`, `X-Frame-Options: DENY`, `Referrer-Policy: no-referrer`, HSTS at TLS edge, and disable framework fingerprint headers (`X-Powered-By`, `server_tokens`).

## 5. Antislop-Powered Craft & Serena Code Hygiene
- Every UI, wireframe, and user-facing copy must pass Antislop standards: WCAG AA contrast (`>= 4.5:1`), native semantic HTML (`<button>`, `<dialog>`, `<details>`, `<progress>`), tap targets `>= 44x44px`, zero horizontal overflow (`320px` to `1440px`), natural copy without filler, and no em dashes (`U+2014`).
- Every code edit must pass Antislop code hygiene: remove generic AI-slop comments that narrate obvious code; keep only comments explaining non-obvious `why` or security invariants; prefer the smallest clean change (YAGNI).
- When Serena MCP tools are available, navigate and edit at the symbol level (`get_symbols_overview`, `find_symbol`, `find_referencing_symbols`, `replace_symbol_body`, `rename_symbol`) instead of blind whole-file reads or brittle text replacements.
