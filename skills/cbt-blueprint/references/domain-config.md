# Generic CBT Domain Config & Stack Adapter Matrix

## 1. Domain Configuration Contract (`ExamBlueprint`)

Represent any CBT domain in one declarative config object (JSON, YAML, TypeScript, PHP config array, Python dataclass, or Go struct):

```json
{
  "examCode": "generic-cbt",
  "title": "Timed Competency Assessment",
  "timerMode": "global",
  "totalMinutes": 90,
  "navigationMode": "locked_sequential",
  "accessModel": {
    "type": "free_quota_then_credit",
    "freeQuota": 2,
    "creditConsumedOn": "attempt_start",
    "resumeConsumesCredit": false,
    "orderVerification": "manual_admin"
  },
  "scoringStrategy": {
    "type": "passing_grade_per_section",
    "disclaimer": "Practice estimate only. Not an official certificate."
  },
  "sections": [
    {
      "id": "sec-1",
      "label": "Section 1",
      "questionCount": 30,
      "minutes": 30,
      "itemType": "media_prompt",
      "mediaRule": {
        "mode": "gated_replay",
        "maxPlays": 2,
        "requireDirectionsBeforeChoices": true
      }
    },
    {
      "id": "sec-2",
      "label": "Section 2",
      "questionCount": 40,
      "minutes": 30,
      "itemType": "single_choice",
      "mediaRule": { "mode": "none" }
    },
    {
      "id": "sec-3",
      "label": "Section 3",
      "questionCount": 30,
      "minutes": 30,
      "itemType": "passage_group",
      "mediaRule": { "mode": "none" }
    }
  ]
}
```

### Common Exam Domain Presets (Examples Only)

- **Civil Service / SKD (CPNS):** 1 global timer (100 min), `free_jump` navigation, 3 sections (TWK, TIU, TKP), `passing_grade_per_section` + weighted options (1-5 points for TKP), `mediaRule: none`.
- **University Entrance (UTBK/SNBT):** `per_section` timers, `locked_sequential`, mixed `single_choice` + `short_text`, `weighted_irt` or `raw_count`.
- **Language Proficiency (TOEFL/IELTS/JLPT):** `global` or `per_section` timer, `locked_sequential`, Listening with `gated_replay` (`maxPlays: 1..2`, `requireDirectionsBeforeChoices: true`), `scaled_band` scoring.
- **Professional / IT Certification:** `global` timer, `free_jump` with question flagging, `single_choice` + `multi_select` + code/diagram stimulus, `percentage` with pass threshold (e.g. `>= 75%`).

## 2. Framework & Database Adapter Matrix

Keep the same contracts regardless of the user's chosen stack:

| CBT Mechanism | Node/TS (Express, NestJS, Fastify, Hono) | PHP (Laravel, Symfony) | Python (Django, FastAPI) | Go (net/http, Chi, Fiber) |
| --- | --- | --- | --- | --- |
| Atomic lock & transaction | `BEGIN` + `SELECT ... FOR UPDATE` | `DB::transaction()` + `->lockForUpdate()` | `transaction.atomic()` + `select_for_update()` | `tx, _ := db.BeginTx()` + `FOR UPDATE` |
| Parameterized queries | `$1..$n` (`pg`) or `?` (`mysql2`) | Query Builder / Eloquent bindings | ORM / `%s` / `:param` bindings | `$1` / `?` `database/sql` args |
| Private gated media | `fs.createReadStream` from `storage/` | `Storage::disk('local')->response()` | `FileResponse` / `StreamingResponse` | `http.ServeContent` from private dir |
| CSRF & Origin protection | Middleware (`Sec-Fetch-Site` + `Origin`) | Built-in CSRF + Origin check middleware | Django CSRF / FastAPI Origin dependency | Custom HTTP middleware |
| Isolated rate limits | Separate buckets per route (`ip:user`) or Redis | `RateLimiter::for('login', ...)` per route | `slowapi` / Redis keyed per route | Per-route `rate.Limiter` or Redis |
| Database portability | PostgreSQL, MySQL 8+, SQLite (dev) | PostgreSQL, MySQL 8+, SQLite | PostgreSQL, MySQL 8+, SQLite | PostgreSQL, MySQL 8+, SQLite |

> Note on SQLite / MySQL differences: MySQL 8+ and SQLite lack partial `WHERE` unique indexes in some versions; enforce single active attempt / single pending order via a generated nullable column (`active_key`) with a `UNIQUE` index or inside a `SERIALIZABLE` / user-row-locked transaction.
