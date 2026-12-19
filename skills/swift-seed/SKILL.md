---
name: swift-seed
description: Generates realistic seed/fixture data that matches the project's schema and referential integrity, and wires it into the repo's seeding mechanism (Prisma seed, Django fixtures, Rails seeds, Go seeder, etc.). Use when the user says "seed the database", "generate fixtures", "add seed data", "دیتای تست بساز", "seed بنویس".
---

# Seed Data Generator (Swift)

Produce seed data that is **schema-accurate, referentially valid, and idempotent**.

## When to invoke
- "seed the database", "generate seed data"
- "add fixtures for tests"
- "create demo data for local dev"
- "دیتای seed بساز", "فیکسچر بساز"

## Discovery (mandatory)

1. **Schema source of truth** — read the actual model definitions:
   - Prisma: `prisma/schema.prisma`
   - Drizzle: `src/db/schema.*`
   - TypeORM: `entities/*.ts`
   - SQLAlchemy: `models/*.py`
   - Django: `models.py`
   - GORM: `models/*.go`
   - Rails: `db/schema.rb`
   - Raw SQL: `migrations/*.sql`, `db/migrations/`
2. **Seeding mechanism** — find the repo's convention:
   - `prisma/seed.ts`, `package.json → "prisma": { "seed": ... }`
   - `db/seeds.rb` (Rails), `db/fixtures/` (Django), `seeds/*.go`
   - `scripts/seed.*`, `Makefile → seed` target
   - If none exists, propose one and confirm with the user.
3. **Existing seeds** — read them; match naming, factories, ID style.
4. **Enums & constraints** — list every enum, unique index, foreign key, and non-null field. Seeds must obey all.
5. **Sensitive fields** — never seed real-looking PII in anything that could leak to prod. Use obviously-fake emails (`@example.com`).

## Workflow

1. **Build a dependency graph** of models (parents before children, so FKs resolve).
2. **Choose volume per entity** — default:
   | Entity | Rows |
   |--------|------|
   | Authored content (User, Org) | 5–10 |
   | Content items (Post, Product) | 20–50 |
   | Child rows (Comment, OrderItem) | 2–5 per parent |
   | Lookup tables (Status, Category) | every enum value, at least 1 |
3. **Make it idempotent** — re-running must not duplicate. Use fixed IDs (`user_1`, UUIDv5 from a fixed namespace) or `upsert` / `get_or_create`.
4. **Ensure FK integrity** — every child's FK must point to a real seeded parent.
5. **Realistic values** — pull from `faker` / `faker-js` / `factory_boy` / `go-fakeit` if present. Match locale and field semantics.
6. **Wire up the runner** — update the seed entrypoint to import/call the new seeders in dependency order.
7. **Verify** — run `seeds` against a fresh dev DB. Check: no FK errors, idempotent on 2nd run, row counts match expectations.

## Style rules

- **Fixed timestamps for deterministic tests** — use a constant `SEED_NOW`, not `new Date()`.
- **Fixed IDs** so tests can reference `user_1` reliably.
- **Passwords** — hash with the app's real hasher, but use a single well-known dev password (`password123`) for all seeded users, and log it once.
- **No production data patterns** — SSNs, real emails, real card numbers. If a field looks sensitive, use a fake.
- **Don't seed** secrets, API keys, real tokens.
- **One seeder per model** — `seedUsers()`, `seedOrders()` — not one giant function.
- **Log summary** — `Seeded: 10 users, 50 orders, 120 items`.

## Output

- One or more seed files following the repo's convention.
- Updated runner (e.g. `prisma/seed.ts`) if needed.
- A `Makefile` / npm script entry (`db:seed`) if missing.
- **Reset helper** — if the repo doesn't have one, add a `db:reset` script (`migrate reset && seed`).

## Finish

Report:
1. Files created/updated
2. Entity row counts seeded
3. Verification result (2nd run clean? idempotent?)
4. Any model you **skipped** and why (e.g. `AuditLog` — should not be seeded)