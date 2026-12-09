# R1 Foundation: issue drafts

**Status:** drafts for your review, 9 December 2026. **Nothing is on GitHub yet.** When you approve, each block below is copied into a GitHub issue (template "User story") under the milestone **R1 Foundation**. Issue numbers will be assigned by GitHub; until then they are called R1-01 to R1-23.

Sources: PRD v1.4 §8.1, §8.2, US-FM07-001, US-FM08-006, RP21 and gate §18.1; [data-model.md](../05-technical-architecture/data-model.md); [permission-matrix.md](../03-product-requirements/permission-matrix.md); [architecture-review.md](../05-technical-architecture/architecture-review.md); [ux-design-spec.md](../04-product-design/ux-design-spec.md); decisions D-04, D-11, D-12, D-27, D-28.

## Rules that apply to every issue (AGENTS.md)
- One issue = one branch = one pull request, approved by the other team member.
- The PR description starts with a short plan: files to change, tests to add, invariants touched.
- Migrations are forward-only SQL in `db/migrations/`. CI applies only pending migrations (R1-02).
- Every PR updates `docs/03-product-requirements/traceability.csv` and `data-model.md` if the schema changes.
- Test data is hypothetical. No real names, phone numbers or bank details (public repo, D-26).
- English only; all screen text goes through the translation helper (R1-19, D-04).
- Screens follow the UX spec: one decision per screen, at most 3 steps per task, 48 px targets, status never by colour alone.

## Order and dependencies

| # | Issue | Story | Depends on | Size |
|---|---|---|---|---|
| R1-01 | Project skeleton and CI | enabler | none | M |
| R1-02 | Migration runner and Neon workflow fix | enabler (C-06, A1) | 01 | S |
| R1-03 | App shell and design tokens | enabler (UX) | 01 | M |
| R1-04 | Database roles, tenant context and RLS test harness | enabler (INV-08; A2) | 02 | M |
| R1-05 | Audit log and triggers | US-FM15-006 | 04 | M |
| R1-06 | OTP login | US-FM15-002 | 04, 05 | L |
| R1-07 | Tenant sign-up, memberships, sessions | US-FM15-001 | 06 | L |
| R1-08 | Second factor for approvers | US-FM15-003 | 07 | M |
| R1-09 | Permission matrix as code | enabler (§4.3) | 07 | M |
| R1-10 | Invite users, roles and locations scope | US-FM15-004 | 08, 09, 12 | M |
| R1-11 | Approval limits | US-FM15-005 | 08, 09, 16 | S |
| R1-12 | Business profile and locations | US-FM01-001 | 05, 09 | S |
| R1-13 | Product catalogue and import | US-FM01-002 | 05, 09 | M |
| R1-14 | Customer groups and price lists | US-FM01-003 | 13 | S |
| R1-15 | Suppliers | US-FM01-004 | 05, 09 | S |
| R1-16 | Business settings and single-operator mode | US-FM01-006, D-27 | 08, 09 | M |
| R1-17 | Bank accounts and payment instructions | US-FM07-001 | 08, 09 | S |
| R1-18 | Monitoring disclosure | US-FM08-006 | 07 | S |
| R1-19 | Translation framework | US-FM15-007 | 03 | S |
| R1-20 | Consented support access | US-FM15-008 | 05, 09 | M |
| R1-21 | Opening balances: template and validation | US-FM01-005, D-28 | 13, 12 | M |
| R1-22 | Audit log screen and extract | RP21 | 05, 09 | S |
| R1-23 | R1 gate checks and speed test | gate §18.1, D-10 | all | S |

Sizes: S about a day of agent work plus review, M two to three days, L three to five days.

**Build in this order:** 01, 02, 03 and 04 in parallel where possible; then 05; then 06, 07, 08, 09; then the rest in any order; 23 last. R1-10 and R1-11 need R1-12 and R1-16, so build those first.

**Needs a decision before R1-06 starts: the SMS provider** (see the end of this file).

---

## R1-01 Project skeleton and CI
**Milestone:** R1 Foundation · **Labels:** enabler · **Depends on:** none

**Why:** nothing else can be reviewed until there is an app that builds and tests on every pull request.

**Plan (files):** `app/` (Next.js, TypeScript strict, PWA manifest), `package.json`, lint and format config, `playwright.config.ts`, `.env.example`, `.github/workflows/ci.yml`.

**Acceptance criteria**
- Given a pull request, when CI runs, then it installs, lints, type-checks, runs unit tests and runs one Playwright smoke test that opens the home page.
- The app is installable as a PWA (manifest and a minimal service worker) and loads under 150 KB of JavaScript on the first screen (low-bandwidth rule).
- The service worker and API send a version header; an old client gets an "update required" screen (review B4).
- A guard fails the build if any code outside `db/` imports a raw database pool (review A2; wired up fully in R1-04).
- No secrets in the repo; `.env.example` lists the variables.

**Invariants touched:** none. **Tests:** CI smoke test; version-mismatch test.
**Out of scope:** any business screen.

## R1-02 Migration runner and Neon workflow fix
**Labels:** enabler, conflict C-06 · **Depends on:** R1-01 · **Needs:** GitHub and Neon set up (SETUP.md), with your approval of each step

**Why:** today the workflow re-applies every migration to a preview branch copied from dev, and fails (C-06, review A1).

**Plan:** `db/migrate.ts`, `db/migrations/0000_schema_migrations.sql`, update `.github/workflows/neon-branch.yml`.

**Acceptance criteria**
- A `schema_migrations` table records id, checksum and applied time.
- Given a branch with some migrations already applied, when the runner runs, then it applies only the pending ones, in order.
- Given an applied migration file whose content has changed, then the runner fails and names the file.
- Given a preview branch copied from dev, then the workflow succeeds with no migrations pending.
- CI never connects to the `main` Neon branch (database-neon rule).

**Tests:** runner on an empty database; on a partly migrated one; on a tampered file. **Invariants:** none.

## R1-03 App shell and design tokens
**Labels:** enabler, UX · **Depends on:** R1-01

**Plan:** `app/styles/tokens.css`, `app/components/` (Button, Badge, Field, Banner, ListRow, BottomNav, TopBar), `app/(shell)/layout.tsx`.

**Acceptance criteria**
- Tokens match [ux-design-spec.md](../04-product-design/ux-design-spec.md) §4 for light and dark themes (ground, surface, line, ink, action, verified, provisional, disputed).
- Components have rest, pressed, focus (3 px ring), disabled, error and loading states.
- Status badges always show icon + word + colour.
- Bottom navigation shows only the items the signed-in role may use (wired to R1-09 once it exists).
- All text contrast is at least 4.5 to 1 (automated axe check in Playwright, both themes).
- Touch targets are at least 44 px.

**Tests:** component render tests; axe accessibility test on a sample page in both themes.

## R1-04 Database roles, tenant context and RLS test harness
**Labels:** enabler, security · **Depends on:** R1-02 · **Specialist review:** required before merge (PRD §24.3, OPEN-9)

**Plan:** migration `0001_extensions_and_roles.sql`; `db/withTenant.ts`; `db/test/isolation.test.ts`; schema test.

**Acceptance criteria**
- Roles `ados_owner`, `ados_app` (NOBYPASSRLS, not owner), `ados_auth`, `ados_support` exist with the rights in data-model §2.
- `withTenant(tenantId, userId, channel, fn)` opens a transaction, runs `set_config(..., true)` for `app.tenant_id`, `app.user_id`, `app.channel` and then `fn`. It is the only way application code gets a connection (review A2).
- Given no tenant is set, any select on a tenant table returns zero rows and any insert fails.
- A reusable test helper creates two tenants and checks select, insert, update and delete across them, for every table with a `tenant_id`. Later issues add their tables to it.
- A schema test fails the build if any table with a `tenant_id` lacks forced RLS and a policy.
- Money columns use `numeric(18,2)`; the test fails on any `float`, `real` or `double precision` money column (review B5).
- Synced rows have `device_time` stored beside server time (review B3, convention only in R1).

**Invariants touched:** INV-08 (built and tested), INV-09 (pattern). **Tests:** all of the above; a pooled-connection leak test (two requests, two tenants, one connection).

## R1-05 Audit log and triggers
**Story:** US-FM15-006 · **Depends on:** R1-04

**Plan:** migration `0004_audit_log_and_triggers.sql`; trigger helper; app audit writer for logins, approvals, exports and permission changes.

**Acceptance criteria**
- Every insert, update and delete on a tenant table writes an `audit_log` row in the same transaction: actor, roles, channel, device, IP or offline marker, entity, action, before, after, reason, request id.
- A write with no `app.user_id` fails.
- `ados_app` cannot update, delete or truncate `audit_log`; a trigger also raises on update and delete.
- Given a tenant owner, they can filter by user, date, module and record (screen in R1-22).
- Entries are kept 7 years (no purge job exists).

**Invariants touched:** INV-09, INV-01 (pattern). **Tests:** write as each role and find the audit row; try update, delete and truncate as `ados_app`; write without actor.
**Open for review:** hash chain deferred to R3b (review C4).

## R1-06 OTP login
**Story:** US-FM15-002 · **Depends on:** R1-04, R1-05 · **Needs:** SMS provider decision · **Specialist review:** required

**Plan:** migration `0002_auth_schema.sql` (identities, otp_challenges); `app/api/auth/*`; `lib/sms/` adapter with a console implementation for dev and a real provider for staging and production.

**Acceptance criteria**
- Given a registered phone, when the user requests a code, then a 6-digit code is sent by SMS, valid 5 minutes, at most 5 attempts. Only a hash of the code is stored.
- Given 5 failed attempts, then login is locked 15 minutes and the owner is notified.
- Requests are rate limited per phone and per IP (review C3).
- Phone numbers are stored in E.164 and never written to logs (review C1).
- Wrong code and unknown phone show the same message (no account guessing).
- The SMS adapter is replaceable; the WhatsApp option arrives in R3 (D-25).

**Tests:** expiry, attempt limit, lockout, rate limit, same-message test, log scrub test.

## R1-07 Tenant sign-up, memberships and sessions
**Story:** US-FM15-001 · **Depends on:** R1-06 · **Specialist review:** required (login lookup)

**Plan:** migration `0003_tenants_memberships.sql`; `auth.memberships_for_phone()` as `SECURITY DEFINER`; sign-up flow (3 steps: business details, phone, code).

**Acceptance criteria**
- Given business name, phone, state and LGA and a verified code, then a tenant is created with the person as Owner and a 90-day pilot plan (length adjustable by the platform admin; C-08 is still proposed, so keep it a setting).
- Creation is written to the audit log and the tenant is isolated (INV-08).
- After login, a person with several tenants chooses one; the session is bound to one tenant.
- The login lookup is one narrow function that returns only that phone's memberships. `ados_auth` has no table grants (review A3).
- Sessions last 12 hours absolute (US-FM15-002, C-16 proposed) and carry a membership version; a role change or deactivation invalidates them on the next request (review B6).
- A user sees only data for their tenant (two-tenant test).

**Invariants touched:** INV-08, INV-09. **Tests:** sign-up, two-tenant isolation, session expiry at 12 hours, version invalidation, function returns nothing for unknown phone.
**UX:** sign-up is 3 steps (details, phone, code).

## R1-08 Second factor for approvers
**Story:** US-FM15-003 · **Depends on:** R1-07

**Acceptance criteria**
- Owners and finance approvers set up an authenticator app (TOTP) at first approval; the secret is stored encrypted.
- Given a user with approval rights, when they approve a credit exception, adjustment, refund, payment reversal or user change, then a valid code is required (BR-33). A reusable `requireSecondFactor()` guard is provided for later releases.
- Wrong codes are rate limited. Each approval is audited with "2FA verified".
- Owner can reset another approver's factor, with their own factor, audited.

**Tests:** guard allows with valid code, blocks without, blocks reuse of the same code within its window.

## R1-09 Permission matrix as code
**Depends on:** R1-07

**Plan:** `lib/permissions/matrix.ts` generated from [permission-matrix.md](../03-product-requirements/permission-matrix.md); `can(membership, action, resource)`; test per row.

**Acceptance criteria**
- Each of the 36 matrix rows is a named permission with allowed roles and limits.
- Server code checks `can()`; UI hides what a role cannot use, but the server is the check.
- One test per row proves the allowed roles pass and every other role fails.
- Separation-of-duties rules (matrix §3) are functions with tests; the above-threshold rule uses `tenant_settings.sod_threshold` (D-15).

**Invariants touched:** supports INV-04 and INV-06 later.

## R1-10 Invite users, roles and location scope
**Story:** US-FM15-004 · **Depends on:** R1-08, R1-09, R1-12

**Acceptance criteria**
- Owner invites a phone number with roles and location scope (task in 2 steps: phone and roles, then locations and send).
- Given the invitee logs in, then they see only screens and data the role allows.
- A role change takes effect at the user's next request and is audited.
- Owner can deactivate a user; their sessions end within 1 minute.
- A user cannot give anyone a role above their own; only the owner assigns owner.
- Role changes need the second factor (R1-08).

**Tests:** matrix row tests with real invites; deactivation within 1 minute; escalation attempt fails.

## R1-11 Approval limits
**Story:** US-FM15-005 · **Depends on:** R1-08, R1-09, R1-16

**Acceptance criteria**
- Owner sets limits per role for credit exceptions, adjustments, purchase orders, discounts and expenses (`approval_limits`).
- Given an approval request above the approver's limit, then it routes to the owner (BR-32). Nothing above a limit is allowed.
- Owner is unlimited. Every change is audited.

**Tests:** below, equal to, and above limit for each action; routing to owner.

## R1-12 Business profile and locations
**Story:** US-FM01-001 · **Depends on:** R1-05, R1-09

**Acceptance criteria**
- Owner adds a location: name, type (warehouse, collection centre, branch, shop), address, LGA and state, GPS pin, responsible person.
- Locations appear in the selectors that stock, dispatch and receipt screens will use.
- Deactivate instead of delete. Audited. Two-tenant isolation test added to the harness.
- Adding a location is 2 steps: name and type, then address and responsible person.

## R1-13 Product catalogue and import
**Story:** US-FM01-002 · **Depends on:** R1-05, R1-09

**Acceptance criteria**
- Fields: name, category (fertilizer, seed, crop protection, equipment, other), brand, manufacturer, base unit, pack size, unit conversions (for example 20 bags = 1 MT), batch-tracked, expiry-tracked, regulatory flag.
- Spreadsheet template download and bulk import with row-level error messages. Nothing is imported unless all rows pass or the user chooses to import only valid rows after seeing the report.
- Conversions are tested: 20 bags of 50 kg = 1 MT.
- Quantities use `numeric(18,3)`.

**Tests:** import with good rows, bad rows and duplicates; conversion test.

## R1-14 Customer groups and price lists
**Story:** US-FM01-003 · **Depends on:** R1-13

**Acceptance criteria**
- Price lists by location and customer group (wholesale, retail, distributor).
- A price change is a new row with a later `effective_from`, never an update. Audited.
- A function returns the price applied for a product, location, group and date (BR-11), with tests for the date boundary and for the most specific match winning.

## R1-15 Suppliers
**Story:** US-FM01-004 · **Depends on:** R1-05, R1-09

**Acceptance criteria**
- Name, contacts, products supplied, registration certificate number and expiry.
- Deactivate instead of delete. Audited. Isolation test added.
- (Expiry alerts come in R4.)

## R1-16 Business settings and single-operator mode
**Story:** US-FM01-006, decision D-27 · **Depends on:** R1-08, R1-09

**Acceptance criteria**
- One screen for: SoD threshold, count tolerance, overdue days, delivery confirmation window, expiry warning days, active-retailer window (30 to 180 days), with the defaults in data-model §4.2. Every change is audited.
- **Single-operator mode** is off by default. Only the owner can switch it on, and only with the second factor.
- When on, a person may perform steps that would normally need a second person, but each such action is flagged `self_approved`, goes to the exception queue, and is shown on the owner's day-close summary (D-27).
- When off, the block in the permission matrix applies and the attempt is logged (US-FM14-003).

**Tests:** setting bounds; mode needs 2FA; flag set on a self-approved action; blocked when off.

## R1-17 Bank accounts and payment instructions
**Story:** US-FM07-001 · **Depends on:** R1-08, R1-09

**Acceptance criteria**
- Owner adds one or more business bank accounts (bank, account number, account name). Only the owner can add or change them, with the second factor. Every change is audited.
- A shared "payment instructions" component returns the account details plus the line "quote the order reference in the transfer narration", ready for orders, invoices and statements in R2.
- Account numbers are masked in lists and shown in full only on the detail screen.

## R1-18 Monitoring disclosure
**Story:** US-FM08-006 · **Depends on:** R1-07

**Acceptance criteria**
- At first login a staff member sees a plain-language English notice of what is recorded (event location, photos, times) and who can see it (BR-60), and must accept to continue.
- Acceptance is stored with notice version and time. A new notice version asks again.
- Retailer users are excluded.

## R1-19 Translation framework
**Story:** US-FM15-007, reduced by D-04 · **Depends on:** R1-03

**Acceptance criteria**
- All screen text goes through one `t()` helper and message files; there is no hard-coded text in components (lint rule).
- English only. There is no language switch in the MVP.
- Given a missing key, the English string shows and a test fails in CI.
- Adding Hausa later means adding a message file only.

## R1-20 Consented support access
**Story:** US-FM15-008 (Should) · **Depends on:** R1-05, R1-09 · **Specialist review:** required (the one deliberate exception to INV-08)

**Acceptance criteria**
- Owner grants support access for N hours (default 24, maximum 72) and gives a reason. Nothing is visible to support before that.
- `ados_support` can only select, and only while a matching grant is active; it expires on its own.
- Every support view is logged and visible to the owner (review B1).
- Revoking a grant ends access immediately.

**Invariants touched:** INV-08 (exception), INV-09. **Tests:** no grant means zero rows; active grant means read-only; expired grant means zero rows; every read logged; write attempts fail.

## R1-21 Opening balances: template and validation
**Story:** US-FM01-005, reduced by D-28 · **Depends on:** R1-12, R1-13

**Acceptance criteria**
- The owner downloads templates for opening stock (location, product, batch, quantity) and retailer balances (retailer, amount owed or credit, credit limit).
- Upload produces a validation report listing problem rows before anything is posted. Batch status moves `validating` to `validated`.
- **Nothing is posted in R1.** Posting as ledger entries on a fixed opening date, with owner approval and the second factor, is built in R2a (D-28). The issue states this on the screen: "Ready to post when the stock ledger is on."
- The validation rules are written as tests that R2a will reuse.

## R1-22 Audit log screen and extract
**Story:** RP21 (and the filter part of US-FM15-006) · **Depends on:** R1-05, R1-09

**Acceptance criteria**
- Owner can filter by user, date, module and record, and export the filtered list as a spreadsheet file. The export is itself audited.
- No edit or delete control exists anywhere.
- Large logs page fast on a phone (first page under 2 seconds on throttled 3G in the test).

## R1-23 R1 gate checks and speed test
**Gate:** PRD §18.1 R1 to R2, decision D-10 · **Depends on:** all

**Acceptance criteria (the gate)**
- Tenant isolation tests pass on every table.
- Every write audited.
- OTP by SMS and the second factor work end to end on a real phone.
- Translation framework in place (English only).
- Every permission-matrix row has an allowed and a denied test.
- CI applies only pending migrations to each Neon branch (C-06).
- **Speed from Northern Nigeria:** measure page load and API time from a phone in Kano on a real network, and record the result in `docs/05-technical-architecture/`. This checks the London region choice (D-10).
- **Restore drill:** restore to a new Neon branch from a point in time; check row counts and audit totals; record the time taken (review B8).
- Pre-publication check in SETUP.md §1 passes (public repo).

---

## Decision needed before R1-06: SMS provider
R1 needs one provider that can send one-time codes to Nigerian numbers reliably. The PRD says "none yet" (§12.3 table). The adapter in R1-06 keeps the choice replaceable, so this does not block R1-01 to R1-05. A comparison is in [sms-provider-comparison.md](../05-technical-architecture/sms-provider-comparison.md): shortlist Termii and Africa's Talking, run a 20-message live test, and start the sender ID approval early because it can take weeks. The sender ID is **ADOS**, and the founder (CEO of AgroSphere Tech, CAC-registered) signs the application. This is OPEN-14.

## Not in R1 (kept out on purpose)
PIN fallback for login (review C3), audit hash chain (C4), opening-balance posting (D-28, R2a), payment states and gateway (R2a, R2c), offline sync (R2a onward), WhatsApp (R3).
