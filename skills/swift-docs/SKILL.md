---
name: swift-docs
description: Generates system architecture and design system documentation into docs/ARCH.md and docs/DESIGN_SYSTEM.md. Use when the user asks to document architecture, system design, design system, tech design, or to "create architecture docs", "generate design system doc", "document system design", "اسکیل معماری", "دیزاین سیستم".
---

# Architecture & Design System Docs Skill

Generate two living documents that reflect the **current state** of the codebase:

- `docs/ARCH.md` — System architecture (how the system is built and flows)
- `docs/DESIGN_SYSTEM.md` — UI design system (tokens, components, patterns)

## When to invoke

Invoke this skill whenever the user asks to:
- "document the architecture", "write ARCH.md"
- "document the design system", "write DESIGN_SYSTEM.md"
- "معماری سیستم رو مستند کن", "دیزاین سیستم رو بنویس"
- "generate system design docs"
- Or after a significant refactor where architecture/design changed

## Workflow

### 1. Discover the project

Before writing, inspect the repo:

- **Language / stack**: `package.json`, `pyproject.toml`, `go.mod`, `Cargo.toml`, `composer.json`, etc.
- **Entry points**: `main.*`, `index.*`, `src/app.*`, `pages/`, `routes/`
- **Layers**: `src/domain`, `src/application`, `src/infrastructure`, `src/presentation`, `components/`, `services/`, `api/`, `hooks/`
- **Infra**: `Dockerfile`, `docker-compose.yml`, `k8s/`, `.github/workflows/`, `terraform/`, `vercel.json`
- **Data**: migrations, `prisma/schema.prisma`, `ormconfig`, models
- **Design tokens**: `tailwind.config.*`, `theme.*`, `tokens.*`, CSS variables, `styled-components` theme, design-token JSON
- **Component library**: `components/ui`, `packages/ui`, Storybook, `*.stories.*`

Use `Glob`, `Grep`, and `Read` — do **not** invent things not present in the repo.

### 2. Write `docs/ARCH.md`

Use this exact template. Omit sections that don't apply (mark as "N/A" if relevant).

```markdown
# System Architecture

> Last updated: <YYYY-MM-DD>

## 1. Overview
One paragraph: what the system does, who uses it, deployment target.

## 2. Tech Stack
| Layer | Technology | Version | Notes |
|-------|-----------|---------|-------|
| Language | | | |
| Framework | | | |
| Database | | | |
| Cache | | | |
| Queue | | | |
| Auth | | | |
| Infra | | | |

## 3. High-Level Diagram
```mermaid
flowchart LR
  Client --> API --> Service --> DB