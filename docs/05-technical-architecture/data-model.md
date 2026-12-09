# Data model (D5): release 1, with the ledger designed ahead

**Status:** draft for review, 9 December 2026. Built from PRD v1.4 (§4.3, §6, §7, §14), the rules in `.agents/rules/database-neon.md` and `ledger-invariants.md`, and the permission matrix. Every migration updates this file.

Part A (§1 to §5) is what R1 builds. Part B (§6 to §8) is how the ledger invariants are enforced in Postgres, so R1 sets the right foundations. The ledger tables are **sketched now and built in R2**. Nothing here is a final migration; the SQL snippets show the pattern.

## 1. Conventions (all releases)

| Topic | Rule |
|---|---|
| Keys | `id uuid primary key default gen_random_uuid()` |
| Tenant tables | Also `tenant_id uuid not null`, `created_at timestamptz not null default now()`, `created_by uuid not null`. |
| Money | `numeric(18,2)` in Naira. No currency column: Naira only (D-13). Never float. |
| Quantities | `numeric(18,3)` with a unit. Base unit per product; conversions in `product_unit_conversions`. |
| Time | `timestamptz` stored in UTC, shown in WAT. |
| Names | `snake_case`, plural table names. Migrations `db/migrations/NNNN_short_description.sql`, forward-only (D-11). |
| Connections | Pooled string for the app. Direct (unpooled) string for migrations. |
| Deletes | Tenant data is never hard-deleted. Use `status` or `deactivated_at`. Ledger tables are append-only (§6). |
| Phone numbers | Stored in E.164 format (`+234…`). Treat as personal data (NDPA). |

## 2. Database roles

| Role | Used by | Rights |
|---|---|---|
| `ados_owner` | Migrations only | Owns the tables. Not used at runtime. |
| `ados_app` | The running application | Select, insert, update on tenant tables. **No** update or delete on ledger tables. `NOBYPASSRLS`. Not a table owner. |
| `ados_auth` | Login and session code | Access to the `auth` schema (§4.1) and a narrow function to find a user by phone. |
| `ados_support` | Consented support access | Read-only, and only while a support grant is active (§4.3). |

## 3. Tenant isolation (INV-08)

Every tenant table has row-level security, **forced** so even an owner role obeys it.

```sql
ALTER TABLE locations ENABLE ROW LEVEL SECURITY;
ALTER TABLE locations FORCE ROW LEVEL SECURITY;
CREATE POLICY tenant_isolation ON locations
  USING      (tenant_id = NULLIF(current_setting('app.tenant_id', true), '')::uuid)
  WITH CHECK (tenant_id = NULLIF(current_setting('app.tenant_id', true), '')::uuid);
```

- If `app.tenant_id` isn't set, the policy matches **no rows**. A forgotten setting fails safe.
- **Neon's pooled connections** reuse sessions, so a session-level `SET` would leak between requests. The app must open a transaction per request and run `select set_config('app.tenant_id', $1, true), set_config('app.user_id', $2, true), set_config('app.channel', $3, true)` inside it. The `true` makes the setting local to that transaction.
- A test creates two tenants and asserts that every R1 table returns zero rows from the other tenant, for select, insert, update and delete.

## 4. R1 tables

### 4.1 `auth` schema (before a tenant is known; no row-level security, reached only by `ados_auth`)

| Table | Key columns | Purpose |
|---|---|---|
| `identities` | `id`, `phone_e164` (unique), `full_name`, `created_at` | One person, one phone number. |
| `otp_challenges` | `id`, `phone_e164`, `code_hash`, `expires_at` (5 min), `attempts` (max 5), `locked_until` (15 min) | US-FM15-002. Only a hash of the code is stored. |
| `sessions` | `id`, `identity_id`, `tenant_id`, `device_label`, `started_at`, `expires_at` (= start + 12 h), `revoked_at` | Absolute 12-hour sessions. Revoking ends access within 1 minute. |
| `mfa_factors` | `id`, `identity_id`, `type` (`totp`), `secret_encrypted`, `enabled_at` | Authenticator app for approvers (D-12). |

### 4.2 Tenant tables

| Table | Key columns | Notes |
|---|---|---|
| `tenants` | `id`, `name`, `state`, `lga`, `plan`, `plan_ends_at` (90 days from creation), `created_at` | Not tenant-scoped by `tenant_id`; its own `id` is the tenant. Policy: `id = current tenant`. |
| `memberships` | `id`, `tenant_id`, `identity_id`, `roles` (set of: `owner`, `ops_manager`, `inventory_logistics`, `sales_finance`, `field_officer`), `is_collector`, `is_cashier`, `status` (`invited`, `active`, `deactivated`), `deactivated_at` | A person belongs to a tenant through a membership. Retailer users come in R2a (linked to a `retailers` row). |
| `membership_locations` | `membership_id`, `location_id` | Location scope per user (US-FM15-004). |
| `locations` | `id`, `tenant_id`, `name`, `type` (`warehouse`, `collection_centre`, `branch`, `shop`), `address`, `state`, `lga`, `lat`, `lng`, `responsible_membership_id`, `status` | US-FM01-001. |
| `products` | `id`, `tenant_id`, `name`, `category`, `brand`, `manufacturer`, `base_unit`, `pack_size`, `batch_tracked`, `expiry_tracked`, `regulatory_flag`, `status` | US-FM01-002. |
| `product_unit_conversions` | `product_id`, `from_unit`, `to_unit`, `factor numeric(18,6)` | Example: 20 bags = 1 MT (D-13). |
| `customer_groups` | `id`, `tenant_id`, `name` | Wholesale, retail, distributor. |
| `price_list_items` | `id`, `tenant_id`, `product_id`, `location_id` (nullable), `customer_group_id`, `unit_price numeric(18,2)`, `effective_from date` | **Append-only by convention:** a price change is a new row with a later `effective_from`, never an update (US-FM01-003). |
| `suppliers` | `id`, `tenant_id`, `name`, `contacts`, `certificate_no`, `certificate_expiry`, `status` | US-FM01-004. The registry alerts come in R4. |
| `bank_accounts` | `id`, `tenant_id`, `bank_name`, `account_number`, `account_name`, `active` | Owner only, 2FA (US-FM07-001). |
| `tenant_settings` | `tenant_id` (unique), typed columns (below) | One row per tenant. |
| `approval_limits` | `tenant_id`, `role`, `action` (`credit_exception`, `adjustment`, `purchase_order`, `discount`, `expense`), `max_amount numeric(18,2)` | US-FM15-005. Owner is unlimited. Nothing above a limit is allowed. |
| `monitoring_notice_acceptances` | `membership_id`, `notice_version`, `accepted_at` | US-FM08-006. |
| `support_access_grants` | `id`, `tenant_id`, `granted_by`, `starts_at`, `expires_at` | US-FM15-008. Read-only access, time-limited. |
| `support_access_log` | `id`, `tenant_id`, `platform_admin_id`, `viewed_at`, `what` | Append-only. Visible to the owner. |
| `import_batches` | `id`, `tenant_id`, `kind`, `status` (`validating`, `validated`, `approved`, `posted`), `report jsonb` | US-FM01-005: validation report before anything posts. |

**`tenant_settings` columns and defaults:** `sod_threshold` 500000 · `count_tolerance_pct` 0.5 · `count_tolerance_units` 2 · `overdue_credit_hold_days` 30 · `delivery_confirm_hours` 48 · `expiry_warning_days` 30 · `active_retailer_days` 60 (CHECK 30 to 180) · `discount_limit_pct` 2 · `cash_remit_hours` 24 · `cash_witness_limit` 1000000 · `ops_credit_exception_limit` 1000000 · `single_operator_mode` false. Every change is audited (US-FM01-006).

### 4.3 Support access without breaking isolation
`ados_support` has a policy on each tenant table that allows `select` only while a matching `support_access_grants` row is active. Every read is logged. This is the one deliberate exception to INV-08, and it needs the specialist review in PRD §24.3.

## 5. Audit log (INV-09, NFR-AUD-01)

```
audit_log: id, tenant_id, occurred_at, actor_identity_id, actor_roles, channel
           (web | pwa | sms | system), device_label, ip, offline boolean,
           entity_type, entity_id, action, before jsonb, after jsonb, reason, request_id
```

- Written by a **database trigger** on every tenant table (insert, update, delete), in the same transaction as the change. A change can't commit without its audit row.
- The actor, channel and request ID come from the `app.*` settings in §3. A trigger refuses a write if `app.user_id` is missing.
- **Append-only:** `REVOKE UPDATE, DELETE, TRUNCATE` from `ados_app`, plus a trigger that raises an error on update or delete as a backstop. Kept 7 years.
- Logins, permission changes, approvals and exports are also written to this table by the application.
- **Optional, for review:** a hash chain (each row stores the hash of the previous one) to make tampering by a database administrator detectable.

## 6. Ledger tables, designed now and built in R2

These tables exist so that R1's conventions match what R2 needs. They are not created in R1.

| Table | Shape | Release |
|---|---|---|
| `stock_movements` | Append-only. `tenant_id`, `location_id`, `product_id`, `batch_id`, `movement_type` (PRD §6.10), `quantity` signed `numeric(18,3)`, `unit`, `source_doc_type`, `source_doc_id`, `reverses_movement_id`, `adjustment_id`, `occurred_at`, `client_op_id` | R2a |
| `stock_on_hand` | A **view**: sum of `quantity` per tenant, location, product and batch. Never a stored, editable number (INV-02). | R2a |
| `stock_reservations` | A normal table, not part of the ledger. `order_id`, `product_id`, `location_id`, `quantity`, `kind` (`order`, `paid`) | R2a |
| `available_to_sell` | A view: on hand − reserved − quarantined (BR-01). | R2a |
| `payments` | Append-only facts: amount, method, `payment_source`, bank reference, retailer. | R2a |
| `payment_events` | Append-only status history (`recorded`, `pending verification`, `verified`, `rejected`, …). The current status is derived. This lets "verified" exist without updating a posted payment (INV-01). | R2a |
| `allocations` | Append-only. A reversal is a new row with `reverses_allocation_id` and a negative amount. | R2a |
| `approvals` | Who approved what, when, with 2FA, linked to the request. | R2a |
| `adjustments` | Append-only. Requires `case_id` or `approval_id`. | R3a |
| `reference_counters` | `tenant_id`, `kind`, `year`, `next_value`. Locked with `FOR UPDATE` so numbers (`ORD-`, `PAY-`, cash receipts) are sequential and unique (BR-35). | R2a |

**Offline sync:** every offline-capable table carries `client_op_id uuid` with a unique constraint per tenant, so a retried upload is recognised and not posted twice (NFR-OFF-01).

## 7. How each invariant is enforced in Postgres

| Invariant | Mechanism | Built | Automated test |
|---|---|---|---|
| **INV-01** Posted entries never updated or deleted | `REVOKE UPDATE, DELETE, TRUNCATE` from `ados_app`, plus a `BEFORE UPDATE OR DELETE` trigger that raises. Status lives in event tables, not in the fact rows. | R1 (pattern, audit), R2a (ledger) | As `ados_app`, try update, delete and truncate on each ledger table: all must fail. |
| **INV-02** Stock on hand = sum of movements | `stock_on_hand` is a view. No stock-quantity column exists on any table. | R2a | Post movements, assert the view matches. Assert no column named like on-hand exists. |
| **INV-03** A case never changes stock or money itself | `adjustments.case_id` or `approval_id` is `NOT NULL`. Cases have no foreign key into the ledger. Only the adjustment-posting function writes `adjustment_*` movements, and it requires an approved, unexpired approval. | R3a | Close a case without an approval: no movement exists. |
| **INV-04** Dispatcher can't confirm receipt | `consignments.dispatched_by` and `received_by` with `CHECK (received_by <> dispatched_by)`, plus a trigger for the multi-line case. | R3a | Try to confirm as the dispatcher: fails. |
| **INV-05** Allocated ≤ verified payment | Constraint trigger on `allocations`: lock the payment row `FOR UPDATE`, then check `sum(allocations) <= verified amount`. | R2a | Two concurrent allocations that together exceed the payment: one fails. |
| **INV-06** Credit limit needs an exception | Trigger on the order status change to `confirmed`: either available credit covers it, or an unexpired approved `credit_exception` exists. | R2a | Confirm an over-limit order with no exception: fails. |
| **INV-07** Available to sell never negative | Take `pg_advisory_xact_lock` on (location, product), then check `available_to_sell` after the insert in a constraint trigger on movements and reservations. | R2a | Two concurrent reservations for the last bags: one fails. |
| **INV-08** Tenant isolation | Forced row-level security on every tenant table (§3). A migration check fails the build if any table with a `tenant_id` lacks a policy. | **R1** | Two-tenant test on every table. A schema test lists tables missing a policy. |
| **INV-09** Every write records who, when, how | Audit trigger (§5). `created_by` is `NOT NULL`. `reason` has a `CHECK` where the PRD requires one. | **R1** | Write as each role: an audit row exists with actor and channel. A write with no `app.user_id` fails. |
| **INV-10** AI never writes to the ledger | No AI in the MVP (D-05). When added: AI output goes only to a separate suggestions table, and the ledger's `created_by` must reference a human membership. | Post-MVP | Not applicable in the MVP. |

## 8. R1 migration plan and tests

Planned files, in order:
1. `0001_extensions_and_roles.sql` (extensions, database roles, helper functions)
2. `0002_auth_schema.sql`
3. `0003_tenants_memberships.sql`
4. `0004_audit_log_and_triggers.sql`
5. `0005_locations_products_pricing.sql`
6. `0006_suppliers_bank_accounts.sql`
7. `0007_settings_limits_notices.sql`
8. `0008_support_access.sql`
9. `0009_rls_policies_and_checks.sql`
10. `0010_import_batches.sql`

**R1 gate tests** (PRD §18.1): two-tenant isolation on every table · audit row on every write · append-only audit log · OTP expiry, attempt limit and lockout · session ends at 12 hours · deactivated user loses access within 1 minute · each permission-matrix row for allowed and denied roles.

## 9. Open points for review (OPEN-9)

1. **Identity model.** I propose one global `identities` row per phone number and per-tenant `memberships`. The alternative is a separate user row per tenant, which isolates harder but still needs a login lookup across tenants. Either way, the login lookup is the one cross-tenant read and needs a specialist's review.
2. **Opening balances (US-FM01-005).** **Decided (D-28):** R1 delivers the import template and the validation report only. Posting happens in R2a as ledger entries on a fixed opening date; never edited afterwards.
3. **Audit hash chain:** include it or not.
4. **Phone-number storage:** plain E.164 versus encrypted at rest with a hash for lookup (NDPA minimisation).
5. **Single-operator mode** (permission matrix §4, **decided D-27**) needs `tenant_settings.single_operator_mode` and a `self_approved` flag on transactions.
6. **Added from the architecture review (D-29 and others):** `schema_migrations` table (A1); `device_time` beside server time on synced rows (B3); membership version on sessions (B6); `delivery_proofs` with a per-drop code hash and a `proof_type` of `code` or `exception` (A5); payment states Unmatched, Part-matched, Over-paid (C6). See [architecture-review.md](architecture-review.md).
