---
name: swift-design
description: Analyze an existing codebase and generate a comprehensive DESIGN.md documenting architecture, data flow, contracts, decisions, and constraints. Use when the user asks to "create DESIGN.md", "document the architecture", "write a design doc", or "explain how this repo is designed".
---

# Design MD Generator

Produce a single, evidence-based `DESIGN.md` at the repository root (or `docs/DESIGN.md` if a `docs/` directory already exists and the user prefers it).

## Core Rules

1. **Evidence-based only.** Every statement must be traceable to a file path in the repo. When you cannot verify something, write `TBD (no evidence in code)` instead of guessing.
2. **No source dumping.** Reference paths and symbols; do not paste large code blocks. Short snippets (≤ 15 lines) are allowed only when they clarify a contract.
3. **Write in the repo's primary language.** If the codebase comments/README are Persian, write DESIGN.md in Persian. Otherwise English. Ask if unclear.
4. **Do not overwrite an existing DESIGN.md** without explicit confirmation; if one exists, create `DESIGN.new.md` and report the diff intent.
5. **Multi-pass.** First produce the skeleton with all section headers and TODOs, then fill each section from real findings.

## Process

### Step 1 — Inventory the repository
- List top-level directories and files (2 levels deep).
- Read `README*`, `CONTRIBUTING*`, `docs/`, `CHANGELOG*` if present.
- Detect monorepo indicators (`workspaces`, `pnpm-workspace.yaml`, `lerna.json`, `turbo.json`, `nx.json`, `go.work`, `Cargo.workspace`).
- Record the file count by language to infer primary stack.

### Step 2 — Detect stack and dependencies
Read manifest files present in the repo:
- Node: `package.json`, `pnpm-lock.yaml`, `yarn.lock`
- Python: `pyproject.toml`, `requirements*.txt`, `poetry.lock`, `uv.lock`
- Go: `go.mod`, `go.sum`
- Rust: `Cargo.toml`
- Java/Kotlin: `pom.xml`, `build.gradle(.kts)`
- .NET: `*.csproj`, `*.sln`
- PHP: `composer.json`
- Ruby: `Gemfile`
- Elixir: `mix.exs`

Extract: runtime version, key frameworks, ORM/DB drivers, message queues, auth libs, observability libs, test runners.

### Step 3 — Identify entry points and runtime topology
- Locate entry points: `main.*`, `server.*`, `app.*`, `index.*`, `cmd/*/main.go`, `src/main.*`, framework-specific bootstraps.
- Locate config: `.env.example`, `config/`, `settings.*`, `application*.yml`.
- Locate deployment artifacts: `Dockerfile*`, `docker-compose*.yml`, `*.k8s.yaml`, `helm/`, `serverless.yml`, `fly.toml`, `vercel.json`, `.github/workflows/*`.
- Infer process model: single binary, web server, worker pool, cron, serverless functions, multi-service.

### Step 4 — Map modules and responsibilities
- Walk the source tree and group files into logical modules (by directory or by layer).
- For each module capture: path, purpose (1 sentence), public surface (exported symbols/routes/handlers), dependencies on other modules.
- Detect architectural style: layered, hexagonal/ports-adapters, MVC, clean architecture, event-driven, CQRS, modular monolith, microservices. Cite evidence (folder names, import direction rules, adapter folders).

### Step 5 — Trace data flow and critical paths
Pick 2–4 of the most important user/system flows (e.g., "login", "create order", "ingest document", "RAG query"). For each:
- Entry point → middleware → handler → service → repository → external call → response.
- Note async hops (queues, webhooks, jobs).
- Produce a Mermaid `sequenceDiagram`.

### Step 6 — Extract contracts
- **HTTP/RPC:** scan routers/controllers (`@app.route`, `router.get`, `@RestController`, `grpc` defs, OpenAPI/Swagger files, GraphQL schemas). List endpoints grouped by resource.
- **Data model:** scan ORM models, migrations (`migrations/`, `alembic/`, `prisma/schema.prisma`), SQL files. List entities, key fields, relationships.
- **Events/queues:** scan producers/consumers, topic names, schema registries.
- **CLI:** scan `argparse`, `click`, `cobra`, `commander`, `clap`.
- **Env vars:** scan `.env.example` and `os.environ` / `process.env` usages; group by concern.

### Step 7 — Collect decisions, constraints, and debt
- Look for `docs/adr/`, `ADR*`, `DECISIONS*`, `RFC*` files.
- Look for `TODO`, `FIXME`, `HACK`, `DEPRECATED` comments (summarize, do not list all).
- Note hard constraints visible in code: rate limits, retry policies, timeouts, feature flags, licensing.

### Step 8 — Write DESIGN.md
Use the template below. Replace every placeholder. Omit a section only if genuinely not applicable, and say why.

## DESIGN.md Template

```markdown
# Design Document — <Project Name>

| Field | Value |
|---|---|
| Status | Draft / Active / Deprecated |
| Version | <from package manifest or git tag> |
| Last updated | <YYYY-MM-DD> |
| Owners | <from CODEOWNERS / authors, else TBD> |
| Repo | <git remote URL if available> |

## 1. Purpose & Scope
- **Problem:** <what the system solves, 2–3 sentences>
- **Goals:** <bullet list, grounded in README/docs>
- **Non-goals:** <explicitly out of scope, or "TBD">

## 2. System Overview
<2–4 sentence summary of the runtime shape.>

```mermaid
flowchart LR
  <components and their edges, derived from Step 3–4>