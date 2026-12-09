---
trigger: always_on
description: ADOS ledger invariants that no code may break.
---
# Ledger invariants (INV-01 to INV-10)

- INV-01 A posted stock movement or payment is never updated or deleted. Corrections are new reversing entries.
- INV-02 Stock on hand per product, batch and location = sum of its posted movements. Never stored as an editable number.
- INV-03 A discrepancy case never changes stock, money or a balance by itself. Only an approved adjustment linked to the case does.
- INV-04 The user who records a dispatch cannot record the receipt of the same consignment.
- INV-05 Total allocated from a payment never exceeds the verified payment amount.
- INV-06 An order above the retailer's available credit cannot be confirmed without a recorded exception approval by an authorised role.
- INV-07 Available to sell is never negative.
- INV-08 Every tenant-data row carries `tenant_id`, and every query is limited to the caller's tenant (Postgres row-level security).
- INV-09 Every write records who, when, device/channel and, where required, why.
- INV-10 AI output is never written to the ledger. It only creates suggestions a person accepts or rejects; the decision is logged.

Enforce in the database (constraints, RLS, triggers) where possible, not only in application code. Each invariant needs at least one automated test.
