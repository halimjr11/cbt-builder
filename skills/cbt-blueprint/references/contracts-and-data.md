# Generic CBT Data & API Contracts

Adapt SQL syntax and HTTP routing conventions to the project's database and framework while preserving every invariant below.

## 1. Core Relational Schema (Abstract SQL)

```sql
-- Accounts & role flag
users (
  id            PK (uuid or bigint),
  username      UNIQUE NOT NULL,
  password_hash NOT NULL,          -- scrypt / argon2id / bcrypt + per-user salt
  display_name  NOT NULL,
  target_goal   NULLABLE,
  is_admin      BOOLEAN NOT NULL DEFAULT false,
  created_at    TIMESTAMP NOT NULL
)

-- Server-side sessions (store ONLY cryptographic hash of access & refresh tokens)
sessions (
  id                 PK,
  user_id            FK -> users(id) ON DELETE CASCADE,
  access_token_hash  UNIQUE NOT NULL,
  refresh_token_hash UNIQUE NOT NULL,
  access_expires_at  BIGINT NOT NULL,
  refresh_expires_at BIGINT NOT NULL
)

-- Question bank (versioned revisions keep active exams deterministic)
questions (
  id            PK,
  section_id    NOT NULL,
  group_id      NULLABLE,          -- shared passage / shared dialogue group
  item_type     NOT NULL,          -- single_choice | multi_select | short_text | media_prompt
  content_json  NOT NULL,          -- prompt, options, stimulus/passage, media_key (internal only)
  answer_json   NOT NULL,          -- NEVER sent before finished
  explanation   NOT NULL,          -- NEVER sent before finished
  is_active     BOOLEAN NOT NULL DEFAULT true
)

question_revisions (
  revision      INT NOT NULL,
  question_id   FK -> questions(id),
  override_json NOT NULL,
  PRIMARY KEY (revision, question_id)
)

-- Optional monetization / entitlement orders
orders (
  id            PK (uuid),
  user_id       FK -> users(id),
  package_title NOT NULL,
  amount        INT NOT NULL CHECK (amount > 0),
  status        NOT NULL CHECK (status IN ('pending','approved','rejected')),
  created_at    BIGINT NOT NULL,
  decided_at    BIGINT NULL,
  reviewer_id   FK -> users(id) NULL
  -- Enforce at most 1 pending order per user
)

-- Exam attempts
attempts (
  id              PK (uuid),
  user_id         FK -> users(id),
  kind            NOT NULL,        -- practice | tryout | official
  entitlement_id  UNIQUE FK -> orders(id) NULL,
  started_at      BIGINT NOT NULL,
  deadline_at     BIGINT NOT NULL,
  finished_at     BIGINT NULL,
  bank_revision   INT NOT NULL,
  question_ids    JSON NOT NULL,
  answers_json    JSON NOT NULL,
  flags_json      JSON NOT NULL,
  plays_json      JSON NOT NULL,   -- server-enforced media play counts
  current_section INT NOT NULL DEFAULT 0,
  current_index   INT NOT NULL DEFAULT 0,
  version         INT NOT NULL DEFAULT 0,  -- optimistic concurrency lock
  result_json     JSON NULL
  -- Enforce at most 1 active attempt (finished_at IS NULL) per user
)
```

## 2. Exam Attempt State Machine

1. **Start (`POST /attempts`):**
   - Lock user row (`FOR UPDATE`).
   - Auto-finalize any expired active attempt (`now >= deadline_at`).
   - Reject with `409` if an unfinished attempt exists.
   - Verify quota (`practice`) or unclaimed approved `entitlement_id` (`tryout`); reject with `403` if ineligible.
   - Draw question IDs avoiding recently seen items when bank size allows; insert attempt with `deadline_at = now + duration`, `current_section = 0`, `version = 0`.
   - Return sanitized active packet (NO answer keys, NO explanations, NO transcripts, NO raw media URLs).
2. **Autosave (`PUT /attempts/:id`):**
   - Validate `version`, `current_index`, `answers`, `flags`, and monotonic `plays` (never allow decreasing server play count).
   - If `navigationMode === 'locked_sequential'`, reject `current_index` or any mutated answer outside `[sectionStart, sectionEnd)` with `400`.
   - Require `row.version === body.version` (`409` on mismatch), increment `version = version + 1`.
3. **Section Advance (`POST /attempts/:id/advance`, when `locked_sequential`):**
   - Verify owner, not finished, optional `version` match (`409`), and `current_section < sections.length - 1` (`400`).
   - Atomically set `current_section += 1`, `current_index = nextSectionStart`, `version += 1`.
4. **Gated Media Stream (`POST /attempts/:id/media/:index`):**
   - Verify owner, not finished (`409`), section matches media section (`403`), `plays[index] < maxPlays` (`403`), and file exists on private disk BEFORE incrementing `plays[index]`.
   - Stream asynchronously with `Content-Disposition: inline`, `Cache-Control: private, no-store`, `X-Plays-Used: <n>`.
5. **Finish / Auto-Finalize (`POST /attempts/:id/finish` or on deadline expiry):**
   - Idempotent: if already finished, return stored result without recomputing.
   - Load question snapshot at `attempt.bank_revision`, compute score via configured `scoringStrategy`, store `result_json` and `finished_at = min(now, deadline_at)`.
6. **Review Media (`GET /attempts/:id/review-media/:index`):**
   - Owner only; reject with `403` while `finished_at IS NULL`; stream asynchronously after finish.
7. **Admin Console Endpoints (require `is_admin = true`):**
   - `GET /admin/overview`: live KPIs (pending orders, active/completed attempts, revenue, users, bank counts).
   - `GET /admin/orders` (`LIMIT`), `POST /admin/orders/:id` (atomic `WHERE status='pending'`, `409` on replay).
   - `GET /admin/exams` (`LIMIT`), `GET /admin/users` (`LIMIT`), `PATCH /admin/users/:id/role` (block demoting self/root admin; immediately `DELETE FROM sessions WHERE user_id = ?` on demotion).
   - `GET /admin/questions`, `PUT /admin/questions/:id` (bumps revision), `POST /admin/questions/:id/reset`, `GET /admin/media/:id` (authenticated admin preview), CRUD `drafts`, and package pricing config.
