---
name: cbt-blueprint
description: >-
  Design a domain-agnostic and framework-agnostic Computer-Based Test (CBT) architecture,
  exam configuration contract, database schema, entitlement/monetization flow, and REST/RPC API spec.
  Use when starting a new CBT project (CPNS/SKD, UTBK, language test, certification, university exam,
  hiring test) in any tech stack, or refactoring an existing CBT to enforce server-authoritative rules.
  Antislop-powered and Serena-ready.
---

# CBT Blueprint (Framework-Agnostic, Antislop-Powered, Serena-Ready)

Build a concrete, minimal CBT specification adapted strictly to the user's exam domain and chosen tech stack. Never hardcode a specific exam (such as TOEFL or CPNS) or a specific framework.

## Step 1: Capture Domain & Stack Parameters

Confirm or infer these 7 parameters before writing any spec or schema (see [references/domain-config.md](./references/domain-config.md) for templates and stack adapters):

1. **Exam structure (`sections[]`):** Number of sections, question counts, item types (`single_choice`, `multi_select`, `passage_group`, `short_text`, `media_prompt`), and whether items are drawn randomly from a larger bank or fixed per package.
2. **Timer model (`timerMode`):** `global` (single total clock across the attempt) or `per_section` (independent clock per section). Always enforced server-side via `deadline`.
3. **Section navigation (`navigationMode`):** `locked_sequential` (participants advance via server endpoint and cannot return to prior sections) or `free_jump`.
4. **Media rules (`mediaRule`):** `none`, `gated_replay` (optional pre-media directions card + max `k` plays enforced server-side), or `unlimited_gated`.
5. **Scoring model (`scoringStrategy`):** `raw_count`, `percentage`, `weighted_points`, `passing_grade_per_section`, or `scaled_band`.
6. **Access & monetization (`accessModel`):** `open_free`, `free_quota_then_credit` (e.g., `N` free runs then verified credit), `subscription`, or `invite_token`, plus verification mode (`manual_admin` or `payment_gateway_webhook`).
7. **Target stack:** Frontend framework, backend framework, SQL/NoSQL database, and deployment target requested by the user.

## Step 2: Define Data & API Contracts

Use [references/contracts-and-data.md](./references/contracts-and-data.md) to map the abstract entities into the user's chosen database and framework:

- **Core entities:** `users`, `sessions`, `questions` (plus `question_revisions` / `drafts`), `packages` (optional), `orders` / `entitlements`, `attempts`.
- **Mandatory invariants:**
  - Server computes `deadline`, `section` bounds, `plays[]` counts, and `result`.
  - Database enforces one active attempt per user (`finished IS NULL`) and one pending order per user.
  - Row-level locks (`FOR UPDATE` or atomic conditional update) guard attempt start, credit redemption, and order approval.
  - Active attempt responses strip `answer`, `explanation`, `transcript`, and raw media paths; return only an abstract media flag (`media: "gated"`).
  - Exam revision snapshots (`revision`) prevent mid-attempt admin edits from mutating an in-progress exam's scoring key.

## Step 3: Antislop-Powered Spec Gate

If the `antislop` / `antislop-copywriting` skills are installed, load and apply them. Otherwise enforce these built-in gates:

- Keep `PRD.md` and `SPEC.md` short, concrete, and decision-oriented; delete filler paragraphs and marketing fluff.
- Apply strict YAGNI: omit multi-tenant billing, WebSockets, or microservices unless explicitly requested.
- Avoid em dashes (`U+2014`) and generic AI boilerplate headings; name real states, status codes, and constraints.

## Step 4: Serena Memory & Handoff

- If Serena MCP is available, persist the finalized `ExamBlueprint`, stack choice, and API contracts into Serena project memory (`write_memory`) so implementation and QA turns stay consistent without re-reading full specs.
- Hand off UI screens to `cbt-wireframe`, implementation to `cbt-code-craft`, and verification to `cbt-hardening-qa`.
