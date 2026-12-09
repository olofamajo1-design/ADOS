---
trigger: glob
globs: db/**,**/*.sql,**/migrations/**,**/schema*
description: Rules for Postgres schema and Neon usage.
---
# Database and Neon rules

- Neon branches: `main` = production (never used by agents or CI), `staging` = pre-release, `dev` = shared development, `preview/pr-<n>` = created automatically for each PR by `.github/workflows/neon-branch.yml`.
- All schema changes are forward-only migration files in `db/migrations/`, named `NNNN_short_description.sql`. Never edit a merged migration; add a new one.
- Every tenant table: `id uuid primary key`, `tenant_id uuid not null`, `created_at timestamptz not null default now()`, `created_by uuid not null`. Enable row-level security with a tenant policy.
- Ledger tables (stock movements, payments, allocations, adjustments, audit log) are append-only: revoke UPDATE/DELETE from the application role.
- Money: `numeric(18,2)` in Naira. Quantities: `numeric(18,3)` with a unit. Never use float.
- Use the pooled connection string for the app and the direct (unpooled) one for migrations.
- Seed data lives in `db/seed/` and must reproduce the 2,000-bag scenario exactly.
