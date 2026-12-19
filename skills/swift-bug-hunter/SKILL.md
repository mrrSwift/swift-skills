---
name: swift-bug-hunter
description: Reads docs/code-graph.json, detects structural bugs (orphans, cycles, dead code, dangling imports, unreachable nodes, stub functions, TODOs, hub overload), confirms each finding against source, and writes a prioritized report to docs/BUGS.md. Use when the user says "find bugs from graph", "bug hunt", "graph bug scan", "باگ‌ها رو از گراف پیدا کن".
allowed-tools: Read, Write, Edit, Glob, Grep, Bash
---
# Graph Bug Hunter (Swift)

Read the code graph, run structural checks, confirm each candidate against the source, and write `docs/BUGS.md`.

**Scope:** this skill finds **structural bugs** — orphans, cycles, dead code, dangling references, unreachable nodes, stub implementations, TODO/FIXME markers, hub overload, deep call chains. It does **not** find logic bugs (off-by-one, wrong conditions, races). Logic bugs need tests, fuzzing, or different tooling. Do not claim to find them here.

## When to invoke

- "find bugs from the graph", "bug hunt", "graph bug scan"
- "باگ‌ها رو از گراف پیدا کن", "باگ‌یابی از گراف"
- Before a release, as a structural sanity pass
- After a large refactor, to catch dead code and dangling imports

## Prerequisites

1. `docs/code-graph.json` must exist. If not, tell the user: *"No graph found. Run `swift-code-graph` first."* — do not proceed.
2. **Freshness check:** compare `meta.generated` to the latest source commit time (`git log -1 --format=%cI`) and to the newest mtime of files in `docs/`. If the graph is > 24h old or older than the latest source change, warn and offer to regenerate. Do not silently proceed with a stale graph.
3. Load only what you need from the graph via `jq`. Do not `Read` the whole file into context if it exceeds ~5 MB.

## Detection rules

Each rule has: **Signal** (graph query), **Severity**, **Confidence**, **False-positive check**, **Fix shape**.

The bug hunter reports a finding **only after** the FP check passes. If the FP check says "not a bug", drop it and log it in the "False positives rejected" section of the report.

### B1 — Dangling import

- **Signal:** an edge `type: "imports"` where `to` is a `file:` id that does **not** exist in `nodes` and is not marked `external: true`.
- **Severity:** HIGH · **Confidence:** HIGH (graph is definitive).
- **Query:** `jq '[.edges[] | select(.type=="imports") | select(.to as $t | [$root.nodes[].id] | index($t) | not) | select(.external != true)]' docs/code-graph.json`
- **FP check:** none needed. Read the import line in the source file to confirm the path. If the target is resolvable via a path alias (tsconfig `paths`, `babel` plugin), it is not a bug — log it as a resolver gap in the graph builder.
- **Fix:** correct the import path, add the missing file, or add the alias to the graph builder's resolver.

### B2 — Circular import

- **Signal:** a cycle in `imports` edges between `file` nodes.
- **Severity:** HIGH · **Confidence:** HIGH.
- **Query:** `jq` DFS or hand-rolled cycle detection over `imports` edges. Report each distinct cycle once (canonicalized by sorting node ids).
- **FP check:** circular imports are sometimes intentional (mutual type references). Read each file in the cycle. If all cycles are type-only imports (`import type`), drop to LOW and note it. If any runtime value flows across the cycle, keep HIGH.
- **Fix:** extract the shared type / constant into a separate module (`types.ts`, `constants.ts`) and have both files import from it.

### B3 — Orphan file

- **Signal:** a `file` node with **0 incoming** `imports` edges, not `is_entrypoint`, not `is_test`, not `is_config`, and not exported from an `index.*` barrel that other code imports.
- **Severity:** MEDIUM · **Confidence:** MEDIUM (dynamic imports, CLIs, and route-based loaders are common exceptions).
- **Query:** filter `file` nodes by incoming `imports` count = 0 and `is_entrypoint = false`.
- **FP check (mandatory, do all four):**
  1. Grep the codebase for the file's stem (e.g. `foo` for `foo.ts`) — is it imported dynamically (`import('.../foo')`)?
  2. Is it referenced by a framework convention (Next.js `pages/*`, Rails `app/controllers/*`, Django `views.py`, Vite plugins)?
  3. Is it a CLI entrypoint listed in `package.json` `bin` or a `scripts/*` file?
  4. Is it imported by a test file? (Tests may be excluded from the graph's `imports` edges if the test importer was missed.)
  If any FP check hits, drop the finding.
- **Fix:** delete the file, or wire it up. Report the candidate and let the user decide.

### B4 — Dead export

- **Signal:** a `function` / `class` / `interface` / `component` / `constant` node with `exported: true` and **0 incoming** edges of type `calls`, `uses`, `extends`, `implements`, `renders`, `calls_heuristic`, `imports`, `imports_reexport` (from any file, including tests).
- **Severity:** LOW-MEDIUM · **Confidence:** MEDIUM.
- **Query:** for each exported symbol, count incoming edges across all usage types. Zero → candidate.
- **FP check:**
  1. Is the symbol re-exported by a public entry file (`src/index.ts`, `pkg/public.ts`, `__init__.py` with `__all__`)? If yes, it is public API — not dead.
  2. Grep the codebase for the symbol name as text. If it appears outside its own definition file, drop the finding (likely used dynamically or referenced in docs / tests).
  3. Skip if the symbol is a framework hook with a conventional name (`getServerSideProps`, `loader`, `action`, `middleware`, `useEffect` callbacks, Rails callbacks).
- **Fix:** remove the export, or add the missing consumer. Never remove silently — report and let the user pick.

### B5 — Unreachable node

- **Signal:** a `function` / `class` / `component` node not reachable from **any** entrypoint by following `calls`, `uses`, `extends`, `implements`, `renders`, `handles` edges.
- **Severity:** MEDIUM · **Confidence:** HIGH (given the entrypoint list is complete).
- **Query:** BFS from all `entrypoints` (from `meta.entrypoints`) across outgoing edges; the complement is unreachable.
- **FP check:**
  1. Verify `meta.entrypoints` is non-empty and covers the real entrypoints. If `meta.entrypoints` is empty or suspicious, warn the user and skip B5 (the check is meaningless without entrypoints).
  2. Component nodes may be rendered via dynamic routes or lazy import. If a component's file is under `pages/`, `app/`, or `routes/`, treat it as reachable.
  3. Symbols under `tests/`, `__tests__/`, `*.test.*` are exempt.
- **Fix:** remove the dead code, or wire it into a reachable path.

### B6 — Missing test for a critical file

- **Signal:** a `file` node with `loc >= 50`, not `is_test`, not `is_config`, not `is_entrypoint`, and **0 incoming** `tests` edges.
- **Severity:** LOW · **Confidence:** HIGH (the signal is simple; whether it matters is a judgment).
- **Query:** `jq '[.nodes[] | select(.type=="file") | select(.is_test==false and .is_config==false and .loc>=50)]'` then exclude files whose id appears as `to` of a `tests` edge.
- **FP check:**
  1. Check for `__snapshots__/` or `storybook` stories referencing the file.
  2. Check for a test file in a `tests/` dir with the same stem even if the edge is missing (graph builder may have missed the import).
  3. Skip if the file is pure types (`*.d.ts`, `types.ts` with only interfaces) or a barrel (`index.ts` with only re-exports).
- **Fix:** add a test file that covers the file's public exports.

### B7 — Route without handler

- **Signal:** a `route` node with **0 outgoing** `handles` edges, and the route declaration line in source does not contain an inline handler.
- **Severity:** HIGH · **Confidence:** HIGH.
- **FP check:** read the route declaration in source. If the handler is inline (e.g. `app.get('/x', (req, res) => ...)`), it is fine — the graph builder missed it. Log as a graph resolver gap.
- **Fix:** attach a real handler, or remove the route.

### B8 — Stub implementation

- **Signal:** a `function` node whose `tags` include `"stub"`, or a body that consists only of `throw new Error('not implemented')` / `throw new Error('TODO')` / `return null` / `return undefined` / `pass` / `...`.
- **Severity:** HIGH · **Confidence:** HIGH (source is definitive).
- **Query:** filter function nodes by tags; also scan source of high-fan-in functions (many incoming `calls` edges) for stub bodies.
- **FP check:** read the function body. A function that intentionally returns `null` on a documented "not found" path is not a stub. Only flag when the entire body is the stub and the function has **incoming call edges** (someone is calling it).
- **Fix:** implement the function, or remove the caller.

### B9 — TODO / FIXME in a hot path

- **Signal:** a `function` node with `tags` containing `"todo"` or `"fixme"`, where the function has ≥ 3 incoming edges (it is called from multiple places).
- **Severity:** MEDIUM · **Confidence:** HIGH (the marker exists; severity is a judgment).
- **FP check:** read the TODO comment in context. If it is a "nice-to-have" note that will never be acted on, drop to LOW. If it marks a known correctness gap, keep MEDIUM.
- **Fix:** create an issue and link it in the comment (e.g. `// TODO(ISSUE-123): ...`).

### B10 — Hub overload (god object candidate)

- **Signal:** a `file` or `class` node with **fan-in ≥ 10** or **fan-out ≥ 20** (incoming or outgoing edges of `imports` / `calls` / `uses` / `renders`).
- **Severity:** LOW · **Confidence:** MEDIUM (a hub is a smell, not a bug).
- **Query:** `jq` group edges by `to` (for fan-in) and `from` (for fan-out), filter by count.
- **FP check:** a shared `types.ts`, a utility `utils/index.ts` barrel, or a framework entry file legitimately has high fan-in. If the hub is a barrel or shared types module, drop the finding. If it is a `class` with many methods and many callers (e.g. `UserService` called from 30 places), keep it.
- **Fix:** split into cohesive units. Report it; do not auto-refactor.

### B11 — Deep call chain

- **Signal:** a `calls` path from any function to any leaf longer than **15** hops.
- **Severity:** LOW · **Confidence:** HIGH.
- **Query:** BFS from functions with 0 incoming `calls` edges; find longest simple path.
- **FP check:** framework dispatch (middleware chains, DI containers, event buses) creates deep chains legitimately. If the chain crosses a framework boundary (e.g. Express middleware `next()` chain), drop the finding.
- **Fix:** flatten or introduce a facade. Report the path.

### B12 — Duplicate symbol in the same module

- **Signal:** two symbol nodes with the same `name` in the same `file`.
- **Severity:** MEDIUM · **Confidence:** HIGH.
- **Query:** group symbol nodes by `(file, name)`, filter groups with count > 1.
- **FP check:** overloaded functions in TS (same name, different signature) or Python (`@overload`) are legitimate. Read both definitions; if it is intentional overloading, drop.
- **Fix:** rename one, or use overload signatures.

## Severity scale

| Level | Meaning | Action |
|-------|---------|--------|
| **HIGH** | Likely breaks runtime, or a live correctness gap | Fix now, before shipping |
| **MEDIUM** | Code smell, potential bug, maintainability risk | Fix this week |
| **LOW** | Cleanup, inconsistency, best-practice | Backlog |

## Confidence scale

| Level | Meaning |
|-------|---------|
| **HIGH** | Graph signal is definitive, or source confirmed. 90%+ certain. |
| **MEDIUM** | Strong signal with known exceptions. 60-90% certain. |
| **LOW** | Weak hint; needs source confirmation. < 60% certain. |

The FP check is what converts a MEDIUM graph signal into a confirmed HIGH finding. **Every finding in `BUGS.md` must have completed the FP check** unless the finding is marked `graph-only` (B1 dangling import, B4 dead export when the FP check itself is "no re-export found").

## Report format

Write to `docs/BUGS.md` (create `docs/` if missing):

```markdown
# Bugs Report

> Generated: <YYYY-MM-DD>
> Graph: docs/code-graph.json (generated <meta.generated>)
> Scope: <languages> | <N> files | <M> nodes | <E> edges

## Summary

| Severity | Count |
|----------|-------|
| HIGH | a |
| MEDIUM | b |
| LOW | c |
| **Total** | **a+b+c** |

Rules fired: B1 (x), B2 (y), ...

## HIGH

### BUG-001 — <short title>
- **Rule:** B1 — Dangling import
- **Severity:** HIGH · **Confidence:** HIGH
- **Where:** `src/auth/login.ts:3`
- **What:** Imports `./database` but no file matches `src/auth/database.*`
- **Evidence:** edge `file:src/auth/login.ts -> file:src/auth/database.ts` (target missing from graph)
- **Fix:** point the import to `../db/user.ts` (the module that exports `findByEmail`), or add `src/auth/database.ts`

### BUG-002 — <short title>
- ...

## MEDIUM

### BUG-0NN — <short title>
- ...

## LOW

### BUG-0NN — <short title>
- ...

## False positives rejected

Documented here so the next run does not re-raise them:

- `src/components/Hero.tsx` — 0 incoming `renders` edges, but it is a route-level component imported by `app/page.tsx` via the Next.js router (framework convention). Not a bug.
- `src/index.ts` — exports 12 symbols with 0 external consumers, but this is the package's public entry. Not a bug.

## Graph gaps observed

Note any check that could not run cleanly because the graph was incomplete:

- `calls` resolution for JavaScript class methods is heuristic — some real call edges are missing (B5 may over-report).
- Python `from pkg import *` star imports were not resolved.
```

### Rules for the report

- **Sort by severity** (HIGH → MEDIUM → LOW), then by rule number, then alphabetically by `Where`.
- **Every finding cites `Rule`, `Severity`, `Confidence`, `Where` (`file:line`), `What`, `Evidence`, `Fix`.**
- **Do not fix anything** unless the user explicitly says "fix it" / "apply the fixes". Default mode is report-only.
- **Do not re-raise dropped findings** across runs — read the existing `docs/BUGS.md` first, keep a stable "False positives rejected" section, and append new ones rather than starting clean.
- **Cite the graph edge verbatim** in `Evidence`. If the user needs to verify, they can grep the graph.

## Rules

- **Never invent bugs.** If the FP check is not conclusive, mark `Confidence: LOW` and put the finding at the bottom, or drop it.
- **Never scan source without a graph signal.** The graph tells you where to look; do not read the entire repo. Exception: the FP check for one finding, on ≤ 3 files.
- **Never modify source.** This skill only writes `docs/BUGS.md`.
- **Report graph gaps** in the final section. If the graph is missing edge types or has poor resolution, say so — it affects how many bugs were not found.
- **Regenerate the graph** before running if it is stale (> 24h or older than the latest commit). Offer the user that option; do not silently regenerate.
- **Cap the report** at 200 findings. If more, keep all HIGH + the top 20 MEDIUM + note the rest in a summary line: *"…and N more LOW findings (rerun to see all)"*.

## Verify

Before reporting done:

1. `docs/BUGS.md` exists and renders as valid Markdown.
2. Every finding has `Rule`, `Severity`, `Confidence`, `Where`, `What`, `Evidence`, `Fix`.
3. Every `Where` path exists (`Glob` on the file, then read the cited line).
4. Every HIGH finding has been confirmed against source (a source read was performed).
5. The "False positives rejected" section is non-empty if any candidate was dropped.

## Finish

Report to the user:
1. Path: `docs/BUGS.md`
2. Counts: `HIGH: a, MEDIUM: b, LOW: c` · `Total: N`
3. Top 3 HIGH findings (one line each, with `file:line`)
4. Any graph gap that limited coverage (e.g. "call resolution was heuristic for `*.js`")
5. Next step: *"Say 'fix BUG-001, BUG-002' to apply specific fixes"* — do not apply without approval.

## Apply mode (only when the user says "fix it" / "apply the fixes")

- Apply only the `BUG-NNN` ids the user explicitly approved. Never touch unapproved findings.
- For each approved fix:
  - B1 dangling import: correct the path, re-verify by re-reading the import line.
  - B2 circular import: extract shared types to a new module; re-verify with a fresh graph run (or a spot check).
  - B3 orphan file: delete only if the user confirmed. Otherwise leave and reclassify.
  - B4 dead export: remove the export keyword, not the code. If the whole file becomes dead after removal, ask before deleting.
  - B5 unreachable: same as B3.
  - B7 route without handler: add handler, or remove route (user picks).
  - B8 stub: implement, or remove callers (user picks).
  - B9 TODO hot path: convert to a linked issue reference. Do not silently delete the TODO.
- After applying: re-run `swift-code-graph` (or spot-check the changed files with the same detection rule) and update `docs/BUGS.md` to move fixed items to a `## Fixed in this run` section. Never delete a fixed finding's record.