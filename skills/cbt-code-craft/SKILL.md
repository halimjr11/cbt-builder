---
name: cbt-code-craft
description: >-
  Implement, extend, and refactor Computer-Based Test (CBT) code in any programming language
  or framework using Serena semantic symbol workflows and Antislop code hygiene. Use when writing
  or modifying CBT auth, exam state machines, gated media streaming, scoring engines, or admin
  modules to keep diffs minimal, reference-safe, and free of AI-slop comments or over-engineering.
---

# CBT Code Craft (Serena Semantic + Antislop Code Hygiene)

Write clean, minimal, framework-idiomatic CBT code across any stack (TypeScript/Node, PHP/Laravel, Python/Django/FastAPI, Go, Ruby, Java/Kotlin, C#/.NET).

## Step 1: Activate Serena Semantic Workflow (With Clean Fallback)

Read [references/serena-workflow.md](./references/serena-workflow.md) for the exact tool playbook and setup snippet.

- **When Serena MCP tools are connected:**
  1. Start with `get_symbols_overview` on target files instead of reading whole files blindly.
  2. Inspect only the needed functions/classes via `find_symbol` (`include_body: true`).
  3. Before changing any contract (attempt payload, auth helper, scoring function, media endpoint), run `find_referencing_symbols` across the entire repo to catch every caller, UI consumer, and test.
  4. Apply changes atomically via `replace_symbol_body`, `insert_after_symbol`, or `rename_symbol`.
  5. Record durable architectural invariants in Serena project memory (`write_memory`).
- **When Serena MCP is not installed in the current host:**
  - Preserve the exact same discipline using local grep/ripgrep + AST/symbol search: locate symbol definitions, enumerate all call sites before changing signatures, read only relevant slices, and apply minimal surgical edits.

## Step 2: Enforce CBT Engineering Invariants During Implementation

Regardless of language or framework:
- **Keep domain config isolated:** Store `sections`, `timerMode`, `navigationMode`, `mediaRule`, `scoringStrategy`, and `accessModel` in one config module so changing exam rules requires zero core-engine rewrites.
- **No direct static exposure of exam assets:** Read protected audio/video/documents from a private storage directory outside the web root; stream asynchronously (never synchronous `readFileSync` on the request thread) after verifying auth, ownership, section lock, play limit, and file existence.
- **Guard every boundary input:** Reject non-object JSON (`null`, `[]`), out-of-range Int32 IDs (`< 0` or `> 2147483647`), malformed UUIDs, negative play deltas, and cross-section writes with `400` before touching persistence.
- **Atomic state transitions:** Wrap attempt start, credit redemption, order approval, section advance, and finish in DB transactions with row locks (`FOR UPDATE`) and optimistic `version` checks.
- **Revoke sessions on privilege drop:** Deleting or downgrading an admin role must delete all active sessions for that user in the same transaction.

## Step 3: Antislop Code Hygiene Gate (Mandatory)

If `antislop-code` or `ponytail` is installed, apply it on every modified file. Otherwise run these checks manually before finishing:
- **Smallest complete diff (YAGNI):** No speculative factories, abstract base classes with one implementation, or unused config flags.
- **Zero AI-slop comments:** Delete narrating comments (`// Increment counter`, `// Return user profile`, `// Handle click event`). Keep only comments that explain a non-obvious `why`, a concurrency invariant, or a security boundary.
- **Zero leftover debug code:** No stray `console.log` / `dd()` / `print()`, no unused imports, no commented-out legacy blocks.
- **Type & build check:** Run the project's typechecker/compiler/linter after every batch of edits and fix all errors before running tests.
