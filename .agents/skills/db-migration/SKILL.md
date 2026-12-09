---
name: db-migration
description: Use when a change needs a new table, column, index, constraint or RLS policy in the ADOS Postgres (Neon) database.
---
1. Read `.agents/rules/database-neon.md` and `.agents/rules/ledger-invariants.md`.
2. Create `db/migrations/NNNN_<description>.sql` with the next number. Forward-only.
3. Include: tenant_id, RLS policy, audit columns, constraints enforcing any invariant; for ledger tables revoke UPDATE/DELETE.
4. Update `docs/05-technical-architecture/data-model.md` with the change.
5. Add a test proving RLS isolates tenants for the new table.
6. Never run migrations against the Neon `main` branch yourself.
