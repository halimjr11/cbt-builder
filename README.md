<p align="center">
  <img src="./assets/logo.svg" alt="CBT Builder Kit logo" width="88" height="88" />
</p>

<h1 align="center">CBT Builder Kit (<code>cbt-builder</code>)</h1>

<p align="center">
  Framework-agnostic, domain-agnostic <strong>Computer-Based Test (CBT)</strong> plugin and skills kit for AI coding agents.<br/>
  Powered by <strong>Antislop</strong> quality gates and <strong>Serena</strong> semantic code workflows.
</p>

<p align="center">
  <a href="./LICENSE"><img src="https://img.shields.io/badge/license-MIT-0F2D52.svg" alt="MIT License" /></a>
  <img src="https://img.shields.io/badge/version-1.0.0-1D6FEB.svg" alt="Version 1.0.0" />
  <img src="https://img.shields.io/badge/agents-Antigravity%20%7C%20Claude%20%7C%20Codex%20%7C%20Cursor%20%7C%20Gemini-0F2D52.svg" alt="Multi-Agent Compatible" />
  <img src="https://img.shields.io/badge/stack-Framework--Agnostic-16A34A.svg" alt="Framework-Agnostic" />
</p>

---

Build reliable, tamper-resistant CBT platforms (CPNS/SKD, UTBK/SNBT, language exams, university exams, professional certifications, hiring assessments) in **any programming language, web framework, database, or deployment target**.

`cbt-builder` packages hard-won CBT engineering invariants, domain-agnostic UI/UX wireframes, symbol-level code discipline, defensive security checklists, and Release-to-Deploy (RTD) templates into one cross-agent repository.

## Core Guarantees

- **Zero Domain or Stack Lock-in:** Extracts `sections[]`, `timerMode`, `navigationMode`, `mediaRule`, `scoringStrategy`, and `accessModel` into an explicit `ExamBlueprint` config before writing code. Works equally well with Next.js/NestJS, Laravel, Django, FastAPI, Go, Rails, SvelteKit, Vue, PostgreSQL, MySQL, or SQLite.
- **Server-Authoritative Exam Integrity:** Deadlines, attempt quotas, paid credits/tickets, monotonic section advancement, media replay counters, and scores are enforced on the server inside row-locked transactions (`FOR UPDATE`) with optimistic concurrency (`version`).
- **Confidentiality Before Submission:** Answer keys, explanations, transcripts, and protected exam media never touch public static directories (`public/`, `static/`) or active attempt responses before submission.
- **Antislop-Powered Craft:** Every UI wireframe, copy block, and code edit enforces WCAG AA contrast (`>= 4.5:1`), native HTML semantics (`<button>`, `<dialog>`, `<details>`, `<progress>`), `>= 44x44px` tap targets, zero overflow (`320px-1440px`), natural copy, and zero AI-slop comments.
- **Serena-Ready Code Workflow:** Uses Serena LSP symbol tools (`get_symbols_overview`, `find_symbol`, `find_referencing_symbols`, `replace_symbol_body`, `rename_symbol`) when connected, with a clean fallback when Serena is not installed.

## End-to-End CBT Flow

```mermaid
flowchart LR
    L["Landing / Catalog"] --> A["Auth (Sign in / Register)"]
    A --> D["Participant Dashboard"]
    D -->|Unfinished attempt| E["Active Exam Desk"]
    D -->|Free quota or credit| G["Pre-Exam Rules Dialog"]
    D -->|No quota & no credit| O["Order / Access Request"]
    O -->|Verified| D
    G -->|Confirm Start| E
    E -->|Optional Directions & Media Gate| E
    E -->|Server Section Advance| E
    E -->|Submit or Server Timeout| R["Results & Answer Review"]
    R --> D
    A -->|Admin role| AD["Interactive Sidebar Admin Console"]
```

## What Is Included

| Component | Path | What It Covers |
| --- | --- | --- |
| **Always-On Rules** | [`rules/AGENTS.md`](./rules/AGENTS.md) & [`AGENTS.md`](./AGENTS.md) | Universal CBT integrity, parameterized SQL, CSRF/Origin, rate-limit isolation, session revocation, Antislop, and Serena invariants. |
| **`cbt-blueprint`** | [`skills/cbt-blueprint/SKILL.md`](./skills/cbt-blueprint/SKILL.md) | Parameterized [`domain-config.md`](./skills/cbt-blueprint/references/domain-config.md), stack adapter matrix (Node, PHP, Python, Go), and abstract SQL + REST/RPC [`contracts-and-data.md`](./skills/cbt-blueprint/references/contracts-and-data.md). |
| **`cbt-wireframe`** | [`skills/cbt-wireframe/SKILL.md`](./skills/cbt-wireframe/SKILL.md) | Full desktop & mobile [`wireframes.md`](./skills/cbt-wireframe/references/wireframes.md) for Landing, Dashboard, Pre-Exam Gate, Active Exam Desk + Navigator, Gated Media, Results/Review, and Collapsible Admin Sidebar with Antislop Delivery Gates. |
| **`cbt-code-craft`** | [`skills/cbt-code-craft/SKILL.md`](./skills/cbt-code-craft/SKILL.md) | Serena symbol-first implementation & refactoring [`serena-workflow.md`](./skills/cbt-code-craft/references/serena-workflow.md) + Antislop code comment hygiene and minimal-diff discipline. |
| **`cbt-hardening-qa`** | [`skills/cbt-hardening-qa/SKILL.md`](./skills/cbt-hardening-qa/SKILL.md) | Defensive [`security-checklist.md`](./skills/cbt-hardening-qa/references/security-checklist.md), multi-cycle API QA, multi-viewport browser checks, and infrastructure-agnostic [`release-rtd-template.md`](./skills/cbt-hardening-qa/references/release-rtd-template.md). |

## Supported Exam Domains & Stacks

| Dimension | Examples |
| --- | --- |
| **Exam Domains** | CPNS/SKD (TWK/TIU/TKP weighted passing grades), UTBK/SNBT (per-section timers), Language Tests (gated audio replay + directions), IT/Professional Certifications, University & Hiring Assessments |
| **Backend Stacks** | Node/TypeScript (Express, NestJS, Fastify, Hono), PHP (Laravel, Symfony), Python (Django, FastAPI), Go (net/http, Chi, Fiber), Ruby on Rails, Java/Kotlin, .NET |
| **Frontend Stacks** | React/Next.js, Vue/Nuxt, SvelteKit, Laravel Blade/Inertia/Livewire, HTMX/Jinja/Templ, Angular, vanilla HTML/CSS |
| **Databases & Deploy** | PostgreSQL, MySQL 8+, MariaDB, SQLite (local/QA); Docker Compose, Kubernetes, systemd VPS, or managed PaaS |

---

## Install Across AI Coding Agents

This repository ships thin, zero-duplication manifests pointing to the same `AGENTS.md` and standard `skills/*/SKILL.md` bundle.

### Google Antigravity (AGY)

```bash
agy plugin install https://github.com/halimjr11/cbt-builder
```

Or copy this directory into:
- Windows: `%USERPROFILE%\.gemini\config\plugins\cbt-builder\`
- macOS / Linux: `~/.gemini/config/plugins/cbt-builder/`

### Claude Code

Register this GitHub repository as a marketplace and install the plugin:

```text
/plugin marketplace add halimjr11/cbt-builder
/plugin install cbt-builder@halimjr11-cbt-builder
```

*(Uses [`.claude-plugin/marketplace.json`](./.claude-plugin/marketplace.json), [`.claude-plugin/plugin.json`](./.claude-plugin/plugin.json), and [`CLAUDE.md`](./CLAUDE.md).)*

### OpenAI Codex CLI

Register the marketplace and install:

```bash
codex plugin marketplace add halimjr11/cbt-builder
codex plugin install cbt-builder
```

Or copy `./skills/*` into `~/.codex/skills/` (or `.agents/skills/` inside your project) along with `AGENTS.md`.
*(Uses [`.agents/plugins/marketplace.json`](./.agents/plugins/marketplace.json), [`.codex-plugin/plugin.json`](./.codex-plugin/plugin.json), and [`AGENTS.md`](./AGENTS.md).)*

### Gemini CLI

```bash
gemini extensions install https://github.com/halimjr11/cbt-builder
```

*(Uses [`gemini-extension.json`](./gemini-extension.json).)*

### Cursor, Windsurf & GitHub Copilot

- **Cursor:** Copy [`.cursor/rules/cbt-builder.mdc`](./.cursor/rules/cbt-builder.mdc), `AGENTS.md`, and `skills/` into your repository.
- **Windsurf / GitHub Copilot:** Include `AGENTS.md` in your workspace instructions (e.g., `.github/copilot-instructions.md` or `.windsurfrules`) and copy `skills/*` into your skills directory.

---

## Example Prompts

- *"Use `cbt-blueprint` to design a CPNS SKD tryout platform (TWK, TIU, TKP with weighted TKP scoring and passing grades) using Laravel 12, Inertia, and MySQL."*
- *"Use `cbt-wireframe` to draft desktop and mobile wireframes for an IT certification CBT with code-snippet questions, flagging, and an interactive admin sidebar."*
- *"Use `cbt-code-craft` with Serena symbol checks to implement server-authoritative section locking and gated audio replay limits in our FastAPI backend."*
- *"Use `cbt-hardening-qa` to audit our CBT API for IDOR, SQL safety, rate-limit isolation, and generate `SECURITY-REPORT.md` and `RTD-REPORT.md`."*

## Optional: Enable Serena MCP

`cbt-builder` works immediately without extra dependencies and automatically uses Serena's LSP symbol tools whenever Serena MCP is connected in your AI host.

```bash
uv tool install -p 3.13 serena-agent@latest --prerelease=allow
```

```json
{
  "mcpServers": {
    "serena": {
      "command": "serena",
      "args": ["start-mcp-server", "--context", "ide", "--project-from-cwd"]
    }
  }
}
```

See [`skills/cbt-code-craft/references/serena-workflow.md`](./skills/cbt-code-craft/references/serena-workflow.md) for the full symbol-first workflow.

## Repository Layout

```text
cbt-builder/
├── plugin.json                         # Antigravity plugin manifest
├── .claude-plugin/                     # Claude Code plugin & marketplace manifests
├── .codex-plugin/                      # Codex CLI plugin manifest
├── .agents/plugins/marketplace.json    # Codex CLI GitHub marketplace index
├── .cursor/rules/cbt-builder.mdc       # Cursor workspace rule adapter
├── gemini-extension.json               # Gemini CLI extension manifest
├── AGENTS.md                           # Root agent rules (Codex, Cursor, Copilot, Gemini)
├── CLAUDE.md                           # Claude Code entry pointer
├── assets/logo.svg                     # 128x128 square SVG plugin icon
├── rules/AGENTS.md                     # Antigravity always-on plugin rules
└── skills/
    ├── cbt-blueprint/                  # Domain config, stack adapters, DB & API contracts
    ├── cbt-wireframe/                  # Antislop desktop & mobile CBT wireframes
    ├── cbt-code-craft/                 # Serena semantic workflow + Antislop code hygiene
    └── cbt-hardening-qa/               # Defensive security checklist, QA & RTD templates
```

## License

[MIT](./LICENSE) © 2026 halimjr11
