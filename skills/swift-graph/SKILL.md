---
name: swift-graph
description: Scans the codebase and builds a JSON graph of files, symbols, imports, calls, routes, and components. Use when the user asks to map the codebase, generate a dependency graph, or says "code graph", "گراف کد", "نقشه کد". Output: docs/code-graph.json.
allowed-tools: Read, Write, Edit, Glob, Grep, Bash
---
# Code Graph Builder (Swift)

Scan the whole repository and emit a machine-readable graph of **files, symbols, and edges** between them. The graph is consumed by `swift-graph-bug-hunter` and any other analysis skill.

## When to invoke

- "build a code graph", "map the codebase", "generate the dependency graph"
- "code graph json", "گراف کد بساز", "نقشه کد"
- Before running `swift-graph-bug-hunter` if `docs/code-graph.json` is missing or stale
- After a large refactor

## Output

`docs/code-graph.json` — one file, UTF-8, compact JSON.

```json
{
  "version": "1.0",
  "generated": "2026-12-19T10:00:00Z",
  "meta": {
    "root": ".",
    "languages": ["typescript"],
    "files": 234,
    "nodes": 1024,
    "edges": 3200,
    "entrypoints": ["file:src/index.ts", "file:src/cli.ts"],
    "ignored": ["node_modules", "dist", ".git"]
  },
  "nodes": [
    {
      "id": "file:src/auth/login.ts",
      "type": "file",
      "path": "src/auth/login.ts",
      "language": "typescript",
      "loc": 120,
      "is_test": false,
      "is_entrypoint": false,
      "is_config": false,
      "exports": ["login", "logout"]
    },
    {
      "id": "fn:src/auth/login.ts#login",
      "type": "function",
      "name": "login",
      "file": "src/auth/login.ts",
      "line": 10,
      "exported": true,
      "async": true,
      "signature": "(email: string, password: string) => Promise<User>",
      "tags": []
    },
    {
      "id": "class:src/services/UserService.ts#UserService",
      "type": "class",
      "name": "UserService",
      "file": "src/services/UserService.ts",
      "line": 5,
      "exported": true,
      "methods": ["find", "create"]
    },
    {
      "id": "component:src/components/Hero.tsx#Hero",
      "type": "component",
      "name": "Hero",
      "file": "src/components/Hero.tsx",
      "line": 3,
      "exported": true,
      "framework": "react"
    },
    {
      "id": "route:POST:/api/login",
      "type": "route",
      "method": "POST",
      "path": "/api/login",
      "file": "src/routes/auth.ts",
      "line": 12
    }
  ],
  "edges": [
    {"from": "file:src/auth/login.ts", "to": "file:src/db/user.ts", "type": "imports"},
    {"from": "fn:src/auth/login.ts#login", "to": "fn:src/auth/login.ts#hashPassword", "type": "calls", "resolution": "local"},
    {"from": "fn:src/auth/login.ts#login", "to": "class:src/services/UserService.ts#UserService", "type": "calls", "resolution": "import"},
    {"from": "class:src/services/AdminService.ts#AdminService", "to": "class:src/services/UserService.ts#UserService", "type": "extends"},
    {"from": "route:POST:/api/login", "to": "fn:src/auth/login.ts#login", "type": "handles"},
    {"from": "component:src/pages/Home.tsx#Home", "to": "component:src/components/Hero.tsx#Hero", "type": "renders"},
    {"from": "file:src/auth/__tests__/login.test.ts", "to": "file:src/auth/login.ts", "type": "tests"}
  ]
}
```

### Node types

| Type | Meaning | Required fields |
|------|---------|-----------------|
| `file` | Source file | `path`, `language`, `loc`, `is_test`, `is_entrypoint`, `is_config`, `exports` |
| `function` | Named function / arrow fn / method (top-level only for symbols) | `name`, `file`, `line`, `exported`, `async`, `signature`, `tags` |
| `class` | Class / struct / impl block | `name`, `file`, `line`, `exported`, `methods` |
| `interface` | Interface / type / enum / protocol | `name`, `file`, `line`, `exported` |
| `component` | UI component (React/Vue/Svelte/Angular/Web Component) | `name`, `file`, `line`, `exported`, `framework` |
| `route` | HTTP route declaration | `method`, `path`, `file`, `line` |
| `constant` | Exported const / enum value | `name`, `file`, `line`, `exported` |

### Edge types

| Type | Meaning |
|------|---------|
| `imports` | file A imports from file B |
| `imports_reexport` | file A imports via a re-export barrel |
| `calls` | symbol A calls symbol B (resolved) |
| `calls_heuristic` | likely call, unresolved receiver (weak signal) |
| `uses` | symbol A references symbol B (type, const, JSX) |
| `extends` | class A extends class B |
| `implements` | class A implements interface B |
| `renders` | component A renders component B in JSX/template |
| `handles` | route points to handler function |
| `tests` | test file targets a source file |

Optional `resolution` on `calls`: `"local"` (same file), `"import"`, `"reexport"`, `"heuristic"`.

Optional `tags` on functions: `["stub"]`, `["todo"]`, `["fixme"]`, `["deprecated"]`, `["exported-but-private"]`.

## Discovery

Run before scanning:

1. **Languages** — from `package.json`, `pyproject.toml`, `go.mod`, `Cargo.toml`, `Gemfile`, `pom.xml`, `*.csproj`, `Package.swift`, or file extensions across the tree.
2. **Enumerate files** — prefer `git ls-files` (respects `.gitignore`). Fallback: `find . -type f` with excludes.
3. **Excludes** (always): `node_modules/`, `dist/`, `build/`, `out/`, `target/`, `.next/`, `.nuxt/`, `.svelte-kit/`, `.git/`, `.venv/`, `venv/`, `__pycache__/`, `.pytest_cache/`, `vendor/`, `.gradle/`, `Pods/`, `coverage/`, `.cache/`, `tmp/`, `*.log`, `*.lock`, `*.min.*`.
4. **Parsers available** — check `which` / `--version` for: `ts-morph`, `tree-sitter`, `python3` (has `ast`), `go`, `rust-analyzer`, `pygments`. Use a real parser when present; regex fallback otherwise.
5. **Entrypoints** — `package.json` `main`/`bin`/`scripts`, `pyproject.toml` `[project.scripts]`, `main.*`/`index.*`/`app.*`/`server.*`/`cli.*`, `pages/`, `app/` route files, `Dockerfile` `CMD`, `Procfile`, `Procfile.dev`, test files, config files (`*.config.*`, `.eslintrc*`, `tsconfig.json`, `vite.config.*`).

## Build workflow

1. **Enumerate files** with `git ls-files` (or `find` fallback). Cap: skip files > 1 MB or binary (check first bytes / extension). Report skipped count in `meta`.
2. **Per file**: `wc -l` for LOC; detect language from extension; classify `is_test` (`*.test.*`, `*_test.*`, `test_*.py`, `*.spec.*`, `__tests__/`, `tests/`), `is_config` (`*.config.*`, `.*rc`, `tsconfig.json`, `Makefile`, `Dockerfile`), `is_entrypoint` (matches the entrypoint rules above).
3. **Extract symbols per file** — with parser if available, else regex:
   - Functions: `function name`, `const name = (...) =>`, `def name`, `func name`, `fn name`
   - Classes / structs: `class Name`, `struct Name`, `impl Name`
   - Interfaces / types / enums: `interface Name`, `type Name =`, `enum Name`, `protocol Name`
   - Exports: `export` keyword (JS/TS), `pub` (Rust), `@dataclass` / uppercase top-level (Python convention), `@export` (Go), `public` (Java/C#)
   - Components: JSX-returning top-level function in `.tsx/.jsx`; `.vue` SFC with `<template>`; `.svelte`; Angular `@Component`; Web Component `customElements.define`
4. **Build file nodes** and **import edges** — parse import statements per file:
   - JS/TS: `import ... from '...'`, `require('...')`, dynamic `import('...')`
   - Python: `import x`, `from x import y`
   - Go: `import "path"`
   - Rust: `use crate::...`, `mod ...`
   - Ruby: `require`, `require_relative`
   - Resolve paths to file IDs; if target is a directory, try `index.*` (JS/TS) or `mod.rs` (Rust) or `__init__.py` (Python).
   - **Unresolved import** → still emit the edge (target may be external). Mark in `resolution` if resolvable; the bug hunter detects dangling ones.
5. **Resolve symbols** — build an `exports` map per file from step 3. For each imported symbol in file A, find the definition in file B (`fn:<B>#<name>`, `class:<B>#<name>`, etc.). Build `file` → `symbol` lookup.
6. **Extract calls** — for each function body, extract identifier-call pairs (`name(`):
   - Same-file definition → `calls` edge, `resolution: "local"`
   - Via import → `calls` edge, `resolution: "import"`
   - Via re-export → `calls` edge, `resolution: "reexport"`
   - Anything else (method on unknown receiver, dynamic) → skip or emit `calls_heuristic` if confident enough
   - Cap: 500 call edges per file to avoid pathological cases
7. **Extract extends / implements** — parse `extends X`, `implements X`, `: X` in class declarations; resolve to `class`/`interface` nodes.
8. **Extract routes** — framework-specific:
   - Express / Fastify / Koa / Hono: `(app|router).(get|post|put|patch|delete|all)(path, handler)`
   - Next.js: `pages/**/*.tsx`, `app/**/route.{ts,js}`, `app/**/page.{ts,js}`
   - FastAPI / Flask: `@app.(get|post|...)`, `@router.(get|post|...)`
   - Rails: `config/routes.rb` entries
   - Go net/http / chi / gin / echo: `http.HandleFunc`, `r.Get(...)`, `e.GET(...)`
   - Spring: `@RequestMapping`, `@GetMapping`, ...
   - Express-style handlers get a `handles` edge from `route:` to the handler function.
9. **Extract component rendering** — for JSX/template trees, `<ComponentName` usage where `ComponentName` matches a `component` node in scope (imported) → `renders` edge.
10. **Extract tests** — test files import source files → `tests` edge (test file → source file).
11. **Compute entrypoints list** — the ids of all files marked `is_entrypoint: true`.
12. **Write `docs/code-graph.json`**. If `docs/` does not exist, create it. If the graph exceeds 10,000 nodes, note in `meta.split_suggested: true` (the file still writes as one JSON; a follow-up can split).

## Per-language notes

| Language | Parser | Regex fallback |
|----------|--------|----------------|
| TS/JS | `ts-morph`, `@babel/parser`, tree-sitter | `export (default )?(function|class|const)`, `import .* from`, `require\(` |
| Python | `ast` (via `python3 -c`), `pygments`, tree-sitter | `def `, `class `, `^import `, `^from ` |
| Go | `go/ast` via `go list -json`, tree-sitter | `^func `, `^type `, `^import ` |
| Rust | `rust-analyzer`, tree-sitter | `^\s*(pub )?fn `, `^\s*(pub )?struct `, `^\s*use ` |
| Ruby | `Ripper`, tree-sitter | `^\s*def `, `^\s*class `, `require` |
| Java | `javaparser`, tree-sitter | `class Name`, `public .*\(`, `^import ` |
| C# | Roslyn, tree-sitter | `class Name`, `^using ` |
| Swift | SourceKit, tree-sitter | `^\s*(public )?func `, `^\s*class `, `^\s*import ` |

If no parser is available, use the regex fallback and mark edges as `resolution: "heuristic"` where resolution is uncertain. Graph quality degrades gracefully; the bug hunter is told to treat `heuristic` edges as weak signals.

## Rules

- **Scan the whole repo** (first-party code). Never include `node_modules`, `dist`, `build`, `target`, `vendor`, `.venv`.
- **Never fabricate nodes or edges.** If a symbol cannot be resolved, do not emit a `calls` edge — emit nothing, or `calls_heuristic`.
- **Every node has a unique `id`.** Convention: `file:<path>`, `fn:<file>#<name>`, `class:<file>#<name>`, `interface:<file>#<name>`, `component:<file>#<name>`, `route:<METHOD>:<path>`, `constant:<file>#<name>`.
- **File paths are repo-relative** with no leading `./`, and `/` as separator on all platforms.
- **Line numbers are 1-based** and point to the declaration line (not the body).
- **`generated` timestamp is UTC ISO-8601** — the bug hunter uses it to detect stale graphs.
- **Deterministic output** for identical source: sort nodes by `id`, edges by `(from, type, to)`. This makes diffs readable.
- **Cap per-file work**: skip files > 1 MB, skip files > 5,000 LOC for call extraction (still record the file node). Report skipped in `meta`.
- **Never modify source.** This skill only writes `docs/code-graph.json`.

## Verify

Before reporting done:

1. `docs/code-graph.json` parses as JSON (`jq . docs/code-graph.json > /dev/null`).
2. Node count ≥ file count (every file has a node).
3. Every edge's `from` and `to` is either a node id in the graph, or a file id referencing an external import (mark these with `"external": true` when the target is not in the graph).
4. `meta.files` equals the count of `file` nodes.
5. Spot-check one import edge and one call edge by reading the source at the referenced line.

## Finish

Report:
1. Path: `docs/code-graph.json`
2. Summary: `N files, M symbols, K routes, J components, E edges`
3. Languages detected
4. Any directory or file skipped (with reason)
5. Any parser unavailable, with a suggestion (e.g. "install `ts-morph` for accurate TS call resolution")