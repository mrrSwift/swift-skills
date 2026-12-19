# swift-skills

A collection of ten Markdown skills for AI coding agents, built around the antislop system. Each skill is a `SKILL.md` file that encodes a complete workflow: what to discover in the target repo, what rules to follow, what to produce, and how to close out. The set covers UI quality (`swift-slop`, `swift-a11y`), code analysis (`swift-graph`, `swift-bug-hunter`), documentation (`swift-readme`, `swift-docs`), code delivery (`swift-commit`, `swift-test`, `swift-seed`), and durable memory (`swift-memory`).

## Quickstart

### Prerequisites

- An agent harness that loads skills from `SKILL.md` files (for example, a Claude Code or OpenCode-style agent).
- No runtime, package manager, or database. The skills are plain Markdown with YAML frontmatter.

### Install

Copy each skill folder into your agent's skills directory, keeping the `SKILL.md` filename:

```bash
cp -r skills/swift-slop ~/.agents/skills/swift-slop
```

Repeat for every skill you want, or copy the whole `skills/` directory at once. The canonical location per skill is `<skills-dir>/<skill-name>/SKILL.md`.

### Run

There are no scripts to run. Each skill activates on a natural-language request:

| Skill | Trigger phrases |
|---|---|
| `swift-slop` | "use antislop during / after", "audit this UI" |
| `swift-a11y` | "audit accessibility", "check a11y", "a11y review" |
| `swift-graph` | "build a code graph", "map the codebase", "گراف کد" |
| `swift-bug-hunter` | "find bugs from graph", "bug hunt", "باگ‌ها رو از گراف پیدا کن" |
| `swift-commit` | load after every edit to code, config, or tests |
| `swift-docs` | "document the architecture", "write DESIGN_SYSTEM.md" |
| `swift-memory` | load when the user states a durable preference or decision |
| `swift-readme` | "update README", "fix the readme" |
| `swift-seed` | "seed the database", "generate fixtures" |
| `swift-test` | "write tests for X", "generate tests" |

### Test

No test suite is configured: the repo ships no code. Each skill is verified by review against its own rules; `swift-commit` exists to run the target repo's checks before any commit.

## Project Structure

```
skills/
  swift-a11y/        Accessibility audit against WCAG 2.1 AA
  swift-bug-hunter/  Structural bug detection from the code graph
  swift-commit/      Verify and commit gate after every edit
  swift-docs/        Architecture and design system docs
  swift-graph/       Code graph builder (docs/code-graph.json)
  swift-memory/      Durable memory into AGENTS.md
  swift-readme/      README maintainer
  swift-seed/        Realistic seed data generator
  swift-slop/        Anti-slop rules, the unified core
  swift-test/        Unit test generator
docs/                ARCH.md, DESIGN_SYSTEM.md, and analysis output
```

For deeper detail, see [`docs/ARCH.md`](./docs/ARCH.md).

## Stack

- Format: Markdown (`SKILL.md`) with YAML frontmatter (`name`, `description`, `allowed-tools`)
- No runtime dependencies, no build step
- Part of the antislop system: `swift-slop` is the core filter, the other skills plug into it

## Environment Variables

None. The skills read no environment variables and ship no `.env.example`.

## Deployment

N/A. The repo is not deployed. Skills are copied into an agent's skills directory and loaded on demand by the harness.

## Contributing

TODO: add a `CONTRIBUTING.md` if external contributions are expected.

## License

TODO: add a `LICENSE` file. None is present in the repo.
