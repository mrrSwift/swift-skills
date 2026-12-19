# System Architecture

> Last updated: 2026-12-19

## 1. Overview

swift-skills is a set of ten agent skills whose purpose is to make AI coding agents follow a project's own standards instead of producing generic AI output. There is no application code and no server: the "system" is a collection of `SKILL.md` files that an agent harness loads on demand. The deployment target is an agent's skills directory (for example `~/.agents/skills/<name>/SKILL.md`). The core is `swift-slop`, the unified anti-slop rules; the other nine skills plug into it.

## 2. Tech Stack

| Layer | Technology | Version | Notes |
|-------|-----------|---------|-------|
| Language | Markdown, YAML frontmatter | n/a | `SKILL.md` files |
| Framework | n/a | n/a | plain files, no framework |
| Database | n/a | n/a | no persistence |
| Cache | n/a | n/a | |
| Queue | n/a | n/a | |
| Auth | n/a | n/a | |
| Infra | agent harness skill loader | n/a | e.g. `.agents/skills/` |

## 3. High-Level Diagram

```mermaid
flowchart LR
  User -->|request| Agent
  Agent -->|loads| Skill[SKILL.md]
  Skill --> Discovery[Repo discovery]
  Discovery --> Rules[Skill rules]
  Rules -->|swift-slop| Gate[Delivery Gate]
  Gate -->|swift-commit| Commit
```

## 4. Components

### The core: swift-slop

The unified rules file. It defines scope and two usage modes (DURING and AFTER), a diagnostic catalog of AI-slop patterns, mandatory rules R-01 to R-40 in three tiers (Hard Gate, Purpose-Gate, Quality Locks), the liveliness dials, mobile layout depth, code-comment hygiene, Core Web Vitals, and a mandatory Delivery Gate that must pass before any UI ships.

### The satellite skills

| Skill | Role |
|-------|------|
| `swift-memory` | Captures durable preferences, constraints, and decisions into `AGENTS.md`, and keeps the antislop routing line live |
| `swift-a11y` | Static WCAG 2.1 AA audit of components and templates; read-only by default, apply mode only on request |
| `swift-graph` | Scans the repo and writes `docs/code-graph.json`: files, symbols, imports, calls, routes, components |
| `swift-bug-hunter` | Reads the graph, runs structural checks (B1 to B12), confirms each candidate against source, and writes `docs/BUGS.md` |
| `swift-commit` | Closing step of every edit: run the project's tests, lint, and typecheck, then commit only a green tree |
| `swift-docs` | Writes `docs/ARCH.md` and `docs/DESIGN_SYSTEM.md` from the current state of the codebase |
| `swift-readme` | Keeps `README.md` accurate and in sync with the repo (scripts, env vars, structure) |
| `swift-seed` | Generates schema-accurate, referentially valid, idempotent seed data |
| `swift-test` | Generates unit tests that match the target repo's existing framework and style |

### The three-file model (from swift-slop)

1. `DESIGN.md` holds the visual identity: personality, palette, typography, dials. It is data, not instructions.
2. `AGENTS.md` (or `CLAUDE.md` / `GEMINI.md`) routes the agent: "for UI work, read `DESIGN.md` for direction, then the anti-slop filter."
3. The anti-slop filter itself rejects slop and requires liveliness. It does not invent direction.

## 5. Data Flow

1. The user makes a request or states a preference.
2. The agent loads the relevant `SKILL.md`, routed by the `AGENTS.md` routing line that `swift-memory` maintains.
3. The skill runs its mandatory discovery: read the target repo's manifests, conventions, and existing files before acting. Skills never invent commands; every command in a skill's output comes from the target repo's manifest.
4. For analysis work, `swift-graph` builds `docs/code-graph.json` and `swift-bug-hunter` runs structural checks (B1 to B12) against it, confirming each finding in source before writing `docs/BUGS.md`.
5. For UI work, `swift-slop` gates every visual decision with the purpose test, and the Delivery Gate runs before delivery with PASS/FAIL evidence.
6. `swift-commit` closes the loop: run the project's own checks, then commit only a tree that passes them.

## 6. Conventions

- Every skill is a `SKILL.md` with YAML frontmatter: `name`, `description`, and, where relevant, `allowed-tools`.
- Skills carry both English and Persian trigger phrases in their descriptions (for example, "بررسی دسترسی‌پذیری" for the a11y audit).
- Output files follow fixed conventions: `docs/A11Y_AUDIT.md` (swift-a11y), `docs/ARCH.md` and `docs/DESIGN_SYSTEM.md` (swift-docs), `docs/code-graph.json` (swift-graph), `docs/BUGS.md` (swift-bug-hunter), `AGENTS.md` (swift-memory), `anti-slop/audit-NNN-YYYY-MM-DD.md` (swift-slop AFTER mode).
- When a value cannot be found in the repo, skills write `TODO: <where to look>` rather than guessing.
