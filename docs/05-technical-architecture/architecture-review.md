# Architecture review: loopholes and fixes

Status: **Draft for founder review** · Reviewed: 9 Dec 2026 · Scope: ADR-0003, ADR-0004, data-model.md, permission-matrix.md, PRD invariants INV-01..INV-10, the Neon workflow.

Nothing here changes a signed-off decision (D-01..D-26). The three items that needed a decision are now D-27, D-28 and D-29. Everything else is a fix we can just make while building.

## How to read this
- **Critical**: fix before the release named, or the "every bag and every naira matched" promise can be broken.
- **High**: fix inside the release named.
- **Medium**: fix before the first paying customer.

## Critical

| # | Loophole | Why it matters | Fix | Release |
|---|---|---|---|---|
| A1 | **Preview branches re-run all migrations** (C-06). The Neon workflow copies dev into a preview branch, then applies every migration again and fails. | CI cannot prove tests pass on a clean branch, so the "done means" rule in AGENTS.md cannot be met. | Add a `schema_migrations` table (id, checksum, applied_at). The runner applies only unapplied files and fails if an applied file's checksum changed. | R1 |
| A2 | **A query with no tenant set could run on a pooled connection.** Neon pooling shares connections, so a leftover `app.tenant_id` could leak between requests. | Cross-tenant data exposure is the worst failure this product can have. | Set the tenant with `set_config('app.tenant_id', $1, true)` inside the request's transaction only. A single `withTenant()` helper is the only way to get a connection. Add tests: no tenant returns zero rows; tenant A cannot read tenant B; a raw pool import fails lint. | R1 |
| A3 | **Login must look up a person across all tenants** before a tenant is known. | Either login breaks, or the auth role gets broad read access. | Global `identities` plus per-tenant `memberships`. The auth role calls one `SECURITY DEFINER` function that returns memberships for a verified phone, and nothing else. No table grants for `ados_auth`. | R1 |
| A4 | **Offline sales can oversell the last bags.** Two salespeople offline both sell the final 40 bags. | Breaks INV-05 (no negative available stock) at sync time. | Server decides at sync. A losing sale is not dropped: it becomes a visible "Needs attention" item with the reason. The phone also shows bags from its own unsynced sales as soft-reserved. | R2b |
| A5 | **Delivery proof depends on SMS.** Customer code by SMS fails with no signal, or if a driver and customer collude. | The independent receipt (INV-07) is the core promise. | Issue each drop's code hash to the driver's phone at day start so it can be checked offline. Code goes only to the phone number on file; changing a customer's phone needs approval. Fallback for no code: photo plus location plus second approver, recorded as an exception case, never as a normal delivery. **Decided (D-29).** | R3a |
| A6 | **Gateway webhooks can arrive twice, late or never.** | A payment could be credited twice or missed. | Verify signature, store `provider_event_id` as unique, ignore replays, and run a scheduled reconciliation that asks the provider for the last 48 hours. | R2c |

## High

| # | Loophole | Fix | Release |
|---|---|---|---|
| B1 | **Support staff access is an exception to RLS.** | Read-only `ados_support`, only after the tenant owner approves, with an expiry (default 24 h), a stated reason, and an audit row for every query session. | R1 |
| B2 | **Order numbers (SO-0042) cannot be issued offline** without risking duplicates. | Offline orders show "Pending number" and get the real number at sync. Local id is `client_op_id`. The UI must never print a final number while offline. | R2a |
| B3 | **Device clocks are wrong.** Phones drift or are set back. | Ledger rows use server time. Device time is stored as `device_time` for information only. Day close uses Africa/Lagos on the server. | R1 |
| B4 | **Stale PWA talks to a newer API.** A cached client posts an old payload. | Send an API version header. The server answers "update required" and the app shows a clear update screen. Keep the IndexedDB schema versioned with forward migrations. | R1 |
| B5 | **Money precision.** | Keep `numeric(18,2)` as in data-model.md and D-13 (naira, 2 decimals). No floats anywhere, including in JavaScript: do money maths in whole kobo integers or a decimal library. One rounding rule (round half up per line). Add a test for every money function and a schema test that rejects float money columns. | R1 |
| B6 | **Revoked staff keep a cached session.** | Sessions carry a membership version. Removing a person or changing a role invalidates their session on the next request, and a lost phone can be revoked and its queue refused. | R1 |
| B7 | **Single-operator tenants break separation of duties** (OPEN-11). | The owner may approve their own action only in single-operator mode; it is flagged "self-approved" and shown on the owner's day-close summary. **Decided (D-27).** | R2a |
| B8 | **No restore drill.** Backups exist only on paper. | Before the first pilot: restore to a new Neon branch from a point in time, check row counts and ledger totals, and write down the time it took. | R2a |
| B9 | **Opening balances** (OPEN-12). If they are edited rather than posted, history can be rewritten. | Post them as ledger entries on a fixed opening date. **Decided (D-28).** | R2a |

## Medium

| # | Loophole | Fix |
|---|---|---|
| C1 | Logs may contain phone numbers or names, and the repo is public. | Log ids only. A log-scrubbing test and a rule in AGENTS.md. |
| C2 | Shared order or receipt links could be guessed. | Signed, expiring, read-only links with 128-bit tokens. They show only what that person needs. |
| C3 | Login by SMS code alone is brittle where SMS is slow. | Phone plus code, with a 6-digit PIN fallback bound to the device. Rate-limit both. |
| C4 | Audit trail can be altered by someone with owner database rights. | Application never connects as owner. Optional per-tenant hash chain with a daily hash stored outside the database (open point in data-model.md section 9; recommend deferring to R3b). |
| C5 | London hosting and the Nigerian data law (ADR-0004). | Complete the NDPA assessment before the first real customer data is loaded. |
| C6 | Unmatched, partial and over-payments have no defined states. | Add states: Unmatched, Part-matched, Over-paid. Over-payment becomes customer credit, never a silent write-off. |
| C7 | No monitoring of sync failures. | Count and alert on operations stuck more than 24 hours, and on any rejected oversell. |

## What is already sound
- RLS forced on every tenant table, with policies that fail closed.
- Append-only ledger with both a REVOKE and a trigger.
- Stock as a view, so on-hand cannot drift from movements (INV-02).
- `client_op_id` for idempotent sync.
- Forward-only SQL migrations with Drizzle only for typed queries.

## Decisions (answered 9 Dec 2026)
1. **OPEN-11 → D-27:** single-operator mode allowed, off by default, flagged "self-approved".
2. **OPEN-12 → D-28:** opening balances posted as ledger entries in R2a.
3. **OPEN-13 → D-29:** delivery proof by offline-checkable customer code; fallback photo + location + second approver as an exception case.

## Still to do from this review
- Add A1..A6 and B1..B9 as R1 and R2 acceptance criteria in the PRD (§18.3 evidence gates), when the R1 issues are written.
- Fix the Neon workflow (C-06) with A1, when GitHub and Neon are set up.
- Done: decisions recorded (decision-log, PRD §3.1 and §22), data-model.md open points updated.
