---
name: swift-memory
description: "Capture durable preferences, constraints, and decisions from the conversation into AGENTS.md, and keep the antislop routing line active. Load when the user states a preference, a rule, or a decision that should outlive the session."
allowed-tools: Read, Write, Edit, Glob, Grep
---
# swift-memory

> Anti Slop: Rules for AI Coding Agents. Agents Memory skill

> Part of the antislop system. Read together with `antislop.md` (the core). This skill turns what the user says in the conversation into durable notes in `AGENTS.md`, and keeps `AGENTS.md`'s routing line live so the antislop system actually fires on every future task. It writes memory; it does not replace the rules.

## How to use this skill

- Load when the user states something durable: a preference ("I always want X"), a constraint ("never do Y here"), a decision ("we use Z"), a convention, or a correction that should not be repeated.
- The core `antislop.md` remains the style gate. This skill is the memory gate: did the durable fact get written down, and is the routing line live?
- Every entry has the same shape: **Tell**, **Why**, **Fix**.

## What to capture (and what not to)

### Capture these

- **Preferences:** "I prefer tabs over spaces", "Use pnpm, not npm", "Dark mode by default for this project".
- **Constraints:** "Do not touch the legacy/ folder", "No new dependencies without asking", "API keys live in .env.local".
- **Decisions:** "We chose Postgres over MySQL", "Auth is handled by Clerk", "Deploy target is Fly.io".
- **Conventions:** "Commit messages use Conventional Commits", "Tests live in tests/, not beside source".
- **Corrections:** "Don't do X again; do Y instead." A correction is the strongest signal: the default failed once already.
- **Project routing:** which files the agent must read for this project (design direction, style filter, lint config).

### Do not capture these

- **Transient questions:** "What does this function do?" is a question, not a fact.
- **Secrets:** API keys, tokens, passwords, private URLs. Never write a secret to AGENTS.md. If the user pastes one, tell them to move it to `.env` and reference the variable name, never the value.
- **One-off task detail:** "Fix the button on the pricing page" belongs in the commit, not in AGENTS.md.
- **Things the code already says:** a preference the manifest, config, or code encodes (`.prettierrc` already says tabs). Do not duplicate what a config file already states.
- **Things that contradict the core:** if the user asks for a named slop pattern (a blue-purple gradient, fake testimonials), that is R-37's conflict protocol: name the element, name the rule, ask, and record the answer. Do not silently write a slop preference as a rule.

## How to write AGENTS.md

### Locate the file

- **Tell:** `AGENTS.md` exists at the repo root (or the project's chosen name: `CLAUDE.md`, `GEMINI.md`).
- **Fix:** edit it in place. Do not create a second agents file.

- **Tell:** no agents file exists.
- **Fix:** create `AGENTS.md` at the repo root with the skeleton below.

### The skeleton

```markdown
# AGENTS.md

This file is the project's routing and memory file for AI coding agents.
It holds durable preferences, constraints, and decisions. Read it at the start of every task.

## Routing

- For UI, web, copy, or code-comment work: read `DESIGN.md` for direction, then `antislop.md` as the filter.
- For project-specific style: read `.editorconfig`, `prettier` / `eslint` / `ruff` config.
- For build and test commands: see "Commands" below.

## Project

<!-- One line per fact: what the project is, its stack, its deploy target. -->

## Commands

- Test: `<command>`
- Lint: `<command>`
- Typecheck: `<command>`
- Build: `<command>`

## Preferences

<!-- Durable preferences: tools, conventions, defaults. -->

## Constraints

<!-- Hard rules: do-not-touch paths, dependency policy, secrets location. -->

## Decisions

<!-- Choices made and why, so the next session does not relitigate them. -->