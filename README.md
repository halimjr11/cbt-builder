# CBT Builder Kit (`cbt-builder`)

Framework-agnostic, domain-agnostic **Computer-Based Test (CBT)** plugin and skills kit for AI coding agents. Powered by **Antislop** quality gates and **Serena** semantic code workflows.

Use it to design, wireframe, build, harden, test, and deploy any CBT platform (CPNS/SKD, UTBK/SNBT, language exams, university exams, IT/professional certifications, hiring assessments) in **any tech stack** (Next.js/NestJS, Laravel, Django, FastAPI, Go, Rails, SvelteKit, Vue, PostgreSQL, MySQL, SQLite, Docker, VPS, or PaaS).

## What Is Inside

| Component | Purpose |
| --- | --- |
| `rules/AGENTS.md` & `AGENTS.md` | Always-on CBT engineering, security, Antislop, and Serena invariants (<5 KB). |
| `skills/cbt-blueprint` | Parameterized `ExamBlueprint` config, stack adapter matrix, database schema, transaction locks, and API contracts. |
| `skills/cbt-wireframe` | Antislop-powered desktop & mobile wireframes (Landing, Dashboard, Pre-Exam Gate, Active Exam Desk + Navigator, Gated Media, Results/Review, Interactive Collapsible Admin Sidebar). |
| `skills/cbt-code-craft` | Serena symbol-level coding & refactoring workflow (with clean fallback) + Antislop code comment hygiene. |
| `skills/cbt-hardening-qa` | Defensive security checklist, multi-cycle QA, multi-viewport browser gate, and Readiness to Deploy (RTD) templates. |

---

## Install Across AI Coding Agents

### 1. Google Antigravity (AGY)

```bash
agy plugin install https://github.com/halimjr11/cbt-builder
```

Or copy this directory into `~/.gemini/config/plugins/cbt-builder/` (`%USERPROFILE%\.gemini\config\plugins\cbt-builder\` on Windows).

### 2. Claude Code

Add the GitHub marketplace and install:

```text
/plugin marketplace add halimjr11/cbt-builder
/plugin install cbt-builder@halimjr11-cbt-builder
```

To submit to Anthropic's official directory, connect `halimjr11/cbt-builder` at `https://claude.ai/directory/manage`.

### 3. OpenAI Codex CLI

Add the GitHub marketplace and install:

```bash
codex plugin marketplace add halimjr11/cbt-builder
codex plugin install cbt-builder
```

Or copy `./skills/*` into `~/.codex/skills/` (or `.agents/skills/` inside your project) along with `AGENTS.md`.

### 4. Gemini CLI

```bash
gemini extensions install https://github.com/halimjr11/cbt-builder
```

### 5. Cursor / Windsurf / GitHub Copilot

- **Cursor:** Copy `.cursor/rules/cbt-builder.mdc`, `AGENTS.md`, and `skills/` into your workspace.
- **Windsurf / GitHub Copilot:** Include `AGENTS.md` in your workspace instructions and copy `skills/*` into your agent skills directory.

---

## Optional: Enable Serena MCP for Symbol-Level Code Editing

All skills work out of the box without Serena, and automatically use Serena's LSP symbol tools when connected. See [skills/cbt-code-craft/references/serena-workflow.md](./skills/cbt-code-craft/references/serena-workflow.md) for the 3-line setup.

## License

[MIT](./LICENSE)
