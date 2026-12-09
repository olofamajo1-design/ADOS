# ADR-0002: Postgres on Neon, with a database branch per pull request
Status: Accepted (founder's tool choice)
Context: ADOS needs a relational, auditable ledger with tenant isolation, and agents need safe throwaway databases.
Decision: Neon serverless Postgres. Branches: main (production), staging, dev, preview/pr-<n> per PR via GitHub Actions. Row-level security for tenant isolation.
Consequences: Neon has no African region (checked 8 Dec 2026: nearest are aws-eu-west-2 London and aws-eu-central-1 Frankfurt). See ADR-0004 for hosting region and NDPA.
