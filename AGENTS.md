# AGENTS.md — instructions for every coding agent on ADOS

Read this first. It is loaded automatically by Antigravity and Claude Code. For project status and the plan, read `HANDOVER.md`.

## What ADOS is
Multi-tenant web/PWA software for agro-input distributors in Northern Nigeria. Core promise: every order matched to a payment, every dispatch matched to an independent receipt, every difference handled as an approved case. Full requirements: `docs/03-product-requirements/PRD.md`. Current status: `START-HERE.md`.

## Sources of truth (in this order)
1. `docs/01-product-strategy/decision-log.md` — approved founder decisions.
2. `docs/03-product-requirements/` — glossary, PRD, user stories with acceptance criteria.
3. `docs/05-technical-architecture/` — architecture and ADRs.
4. `docs/01-product-strategy/source/` — original files. **Read-only. Never edit.**
If documents disagree, stop and ask in the PR or issue. Do not guess.

## How to work
- One GitHub issue = one branch = one pull request. Branch name: `feat/US-FM06-004-short-name` or `fix/...`.
- Before coding, write a short plan in the PR description: files to change, tests to add, invariants touched.
- Every PR must reference its user story ID (US-…) and update `docs/03-product-requirements/traceability.csv`.
- Use only terms from `docs/03-product-requirements/glossary.md`. Do not invent new names for existing concepts.
- Do not add a feature, module or dependency that is not in an approved issue.
- Do not write application code in `app/` until ADR-0003 (stack) is marked Accepted.

## Non-negotiables
The ledger invariants in `.agents/rules/ledger-invariants.md` (INV-01 to INV-10) must never be broken. Every PR that touches stock, orders, payments, credit or cases must include tests for the invariants it touches.

## Database
Postgres on Neon. Schema changes only through migration files in `db/migrations/`. Never connect to the `main` (production) Neon branch from development or CI. See `.agents/rules/database-neon.md`.

## Secrets
Never commit secrets. Use `.env` locally (git-ignored) and GitHub Actions secrets in CI. `.env.example` lists the variables.

**The repository is public (decision D-26).** Never commit interview records, real names, phone numbers, bank details or any customer data. Test and seed data is hypothetical only. `docs/02-customer-discovery/interviews/` and `docs/01-product-strategy/source/` are git-ignored on purpose; do not remove them from `.gitignore`.

## Done means
Tests pass in CI on the PR's own Neon branch, acceptance criteria in the issue are met, docs and traceability are updated, and a human has approved the PR.
