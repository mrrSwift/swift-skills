---
name: swift-readme
description: Creates or updates README.md to reflect the current repository state (scripts, env vars, setup, structure). Use when the user asks to "update README", "fix the readme", "write a readme", "readme رو درست کن", "README بنویس", or before a release.
---

# README Maintainer (Swift)

Keep `README.md` accurate and in sync with the codebase. Always **read the repo first**, then write.

## When to invoke
- "update README", "generate README", "fix the README"
- Before publishing a release
- After adding/removing scripts, env vars, or top-level folders
- "README رو به‌روز کن", "ریدمی بنویس"

## Discovery (do this first — never guess)

Read whichever exist:
- **Stack**: `package.json`, `pyproject.toml`, `go.mod`, `Cargo.toml`, `Gemfile`, `Package.swift`, `pubspec.yaml`
- **Scripts / tasks**: `scripts` block in `package.json`, `[tool.poe.tasks]`, `Makefile`, `justfile`, `Taskfile.yml`
- **Env**: `.env.example`, `.env.sample`, `.env.template`, `docker-compose.yml` env blocks, config schema files
- **Structure**: top-level dirs (`src/`, `app/`, `lib/`, `cmd/`, `packages/`, `apps/`)
- **Setup**: `Dockerfile`, `docker-compose.yml`, `devcontainer.json`, `.tool-versions`, `.nvmrc`
- **CI**: `.github/workflows/*.yml`, `.gitlab-ci.yml`
- **Docs already present**: `docs/ARCH.md`, `docs/*.md`, `CONTRIBUTING.md`, `LICENSE`, `SECURITY.md`
- **Existing README**: if present, read it fully and **preserve** custom sections (badges, screenshots, FAQ, credits)

## Output — `README.md` template

Use this order. Skip sections that don't apply.

```markdown
# <Project Name>

<One-paragraph description — infer from package.json description, existing README, or top-level code.>

[![CI](...)] [![License](...)]   <!-- only if badges already exist or CI file exists -->

## Quickstart

### Prerequisites
- <runtime + version, e.g. Node >= 20> (from `.nvmrc` / `engines` / `pyproject.toml`)
- <package manager>
- <DB / services> (from docker-compose)

### Install
```bash
<exact commands from repo — npm ci / pnpm i / poetry install / go mod download>
```

### Configure
```bash
cp .env.example .env   # if .env.example exists
```
List **required** env vars in a table (names only, never values):

| Variable | Required | Description |
|----------|----------|-------------|
| `DATABASE_URL` | yes | <from .env.example comments> |
| ... | | |

### Run
```bash
<dev script from package.json / make dev>
```

### Test
```bash
<test script>
```

## Scripts

| Command | Description |
|---------|-------------|
| `<from package.json scripts / Makefile targets>` | <description> |

## Project Structure

```
<top-level dirs with a one-line purpose each>
```

For deeper detail, see [`docs/ARCH.md`](./docs/ARCH.md).  <!-- only if exists -->

## Stack

- Language / version
- Framework
- Database
- Key libraries (top 5–8 from deps — skip transitive)

## Environment Variables

Same table as Configure, or link to `.env.example`.

## Deployment

<from CI workflow / Dockerfile / vercel.json — one paragraph + link to docs>

## Contributing

See [`CONTRIBUTING.md`](./CONTRIBUTING.md). <!-- only if exists -->

## License

<from LICENSE file — e.g. MIT © 2025 Jane Doe>
```

## Rules

- **Never invent commands.** Every script/command must come from `package.json`, `Makefile`, `pyproject.toml`, etc.
- **Never print secret values** — env table is names + descriptions only.
- **Preserve** existing custom sections. Merge, don't replace. Keep badges/screenshots/FAQ the user wrote.
- **Reference real paths** with backticks.
- If a value can't be found, write `TODO: <where to look>` rather than guessing.
- Keep it **short**: README is a landing page, not a manual. Push deep content to `docs/`.
- Heading order matters — keep Quickstart near the top. Everyone wants to run it fast.

## Finish

Tell the user:
1. `README.md` written/updated at `<path>`
2. Which sections were **auto-filled** vs **preserved** from existing
3. Any `TODO:` items the user needs to fill