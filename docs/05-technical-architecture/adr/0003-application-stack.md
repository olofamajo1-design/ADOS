# ADR-0003: Application stack
Status: **Accepted** by the founder on 9 December 2026 (decision D-11), including the SQL-first migrations amendment.

## Proposal
TypeScript, Next.js (web + installable PWA), Postgres on Neon, Playwright for end-to-end tests, i18n for English/Hausa.

**Amendment (9 Dec 2026, conflict C-05): SQL-first migrations.** The schema, row-level security policies, triggers and `REVOKE UPDATE/DELETE` on ledger tables are hand-written, forward-only SQL files in `db/migrations/` (see `.agents/rules/database-neon.md`). A typed SQL layer such as Drizzle is used only for queries in application code, not to generate the schema.

## Why
- One language front to back, strong agent support.
- PWA covers the offline queue and phone install (decision D-03).
- INV-01, INV-05, INV-07 and INV-08 must be enforced in the database. An ORM schema can't express row-level security, triggers or revokes, so migrations must be plain SQL.

## Alternatives considered
- Django/Python.
- React Native for a native Android app later (post-MVP, D-03).

## Consequences
- The CI workflow applies migration files to each Neon branch. It must track which files were already applied (conflict C-06), because preview branches are copied from `dev`.
- Founder plus AI agents build it (D-20). A specialist should review the row-level security design before the R1 schema is merged (PRD §24.3).
- Offline sync (IndexedDB queue and conflict display) is the hardest piece. It is needed from R2a if cash receipts stay in scope (D-18).

## What this unlocks
The stack is settled. Application code in `app/` can start once the permission matrix, the R1 data model and the R1 issues exist and the founder approves starting (AGENTS.md).
