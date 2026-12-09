# ADOS — Product Requirements Document (PRD)

**Product:** ADOS — Agro Distribution Operating System · **Company:** AgroSphere Tech
**Version:** 1.4 · **Date:** 9 December 2026 · **Status:** Draft. Decisions D-01 to D-25 were signed off by the founder on 9 December 2026. The PRD itself is not yet approved.
**Scope:** Full approved MVP (12 Must modules, 6 dashboards), delivered in 4 releases.
**Change in v1.2:** MVP payments are cash and bank transfer, recorded and verified in ADOS. No bank-statement upload. Payment gateway integration is planned for a later phase.
**Changes in v1.3:** Records the founder's ten answers of 8 December 2026 (D-16 to D-25). Splits R2 into R2a Money and R2b Stock, and R3 into R3a and R3b. Marks the cash-handling rules as assumptions to validate. Makes SMS, not WhatsApp, the messaging channel until R3. Adds evidence gates (§18.3), delivery constraints (§24) and fixes for document conflicts found on 8 December (full list in §26). Anything marked **[Proposed]** is a recommended fix that needs the founder's confirmation. Older versions are in `archive/`.
**Changes in v1.4 (9 Dec 2026):** the founder signed off D-01 to D-15. Four answers changed the plan: the asset register is out of the MVP (D-02), English only (D-04), no AI in the MVP (D-05), and a payment gateway is added as a separate slice R2c after R2a (D-09). Region is London (D-10). **§3.2 lists what changed and wins over any story that says otherwise.**
**Built from:** Idea Card ADOS-IC-001 V1.0 (founder-approved), the master handover, the original concept note and business value document, interview ADOS-BO-001 (Q1–Q3), Product Definition v2.0, and competitor research done on 8 December 2026.

---

## 1. Product summary

**One line:** ADOS is the control system for agro-input distributors in Northern Nigeria. It matches every bag and every naira: each order to its payment, each dispatch to an independent receipt, and each difference to a controlled, approved case.

**Vision [V1]:** To become a leading intelligent digital operating ecosystem connecting and transforming the agricultural input distribution value chain across Africa.

**Mission [V1]:** To empower agricultural input distribution businesses with accessible, secure and intelligent digital solutions that strengthen operational visibility, accountability, resource protection, business efficiency and sustainable growth.

**Value proposition [V1]:** *Delegate responsibilities without losing operational control.*
**Taglines [V1]:** "Your Entire Business. One Connected Ecosystem." · "Your Business. Your Visibility. Your Control."
**Product line [NEW]:** "Every bag. Every naira. Verified."

---

## 2. Problem, evidence and goals

### 2.1 Problem
Owners of agro-distribution businesses can't reliably see or control stock, orders, deliveries, credit, payments, staff and assets once they delegate. Records are spread across WhatsApp, calls, paper and spreadsheets. Dispatches are rarely confirmed independently. Payments arrive without a clear link to orders. Differences are found late and resolved informally. [V1]

### 2.2 Evidence so far (interview ADOS-BO-001, owner, Q1–Q3)
- The business sources from Nigerian manufacturers and imports, holds goods in warehouses or collection centres, or delivers directly to retailers (E001–E004).
- Retailers prepay, pay on delivery, or buy on credit depending on their capacity (E005–E008).
- **Orders arrive by WhatsApp, calls, texts and other informal channels** (E009, E010).
- **It is hard to match payments to orders.** Retailers have the bank account details and pay before ordering, or order before paying (E011–E015).
- The owner tracks warehouse stock, stock in transit, delivered stock, stock on credit, paid stock, and paid-but-undelivered stock (E016–E022).

Every other pain (staff reports, asset misuse, false visits and so on) is founder observation, not yet validated.

### 2.3 Goals for the MVP
| # | Goal | Measured by |
|---|---|---|
| G1 | Owners trust their numbers | M-01 verified transaction rate ≥ 95% in pilot |
| G2 | Payments are matched fast | M-02 median match time ≤ 1 business day; M-03 unallocated > 3 days trending to 0 |
| G3 | Deliveries are independently confirmed | M-04 delivery confirmation rate ≥ 90% |
| G4 | Differences are controlled, not hidden | M-05 open discrepancy value and age falling month on month |
| G5 | Stock is accurate | M-06 stock accuracy ≥ 98% against counts |
| G6 | Businesses actually use it and pay | M-07 weekly active businesses ≥ 90% of pilots; M-08 ≥ 60% convert to paid at day 90 |

### 2.4 Priority and evidence status (D-16, D-17)
- **Three pillars, equal priority:** (1) money matched to orders, (2) control over staff, assets and delegated work, (3) independently verified deliveries. None outranks the others when deciding scope. The release order is set by delivery risk and evidence (D-23), not by importance.
- **This PRD is a working hypothesis.** Discovery so far is one owner interview (ADOS-BO-001), 3 of 12 questions and 22 evidence items. R1 is stable because it does not depend on market evidence. Stories in R2 to R4 are re-checked at the evidence gates in §18.3 before each release starts.
- **Evidence tags:** **[E]** = backed by interview evidence. **[A]** = assumption from founder experience, not yet validated. §5 shows the tag per module. Cash handling (BR-35 to BR-37, US-FM07-003, US-FM07-005) is **[A]** and has its own gate.

### 2.5 Non-goals (MVP)
- Not a statutory accounting, payroll or tax system. ADOS exports to accounting software (D-06).
- No background vehicle tracking or dedicated IoT devices (D-03).
- No automatic credit approval, stock adjustment, payment posting or accusation by software or AI.
- No manufacturer authentication network, regulator portal, bank integrations beyond payment collection, voice assistant, or international features.
- No sale of tenant data.
- Payment gateway integration (virtual accounts, payment links) is not part of R2a. It is the separate slice R2c, after R2a and once a provider is chosen (D-09, OPEN-1). Card and USSD payments are out of scope.
- No bank-statement upload or bank API integration.

---

## 3. Decisions adopted as defaults

The earlier documents left these open or contradictory. The PRD adopts the recommendation below so building can proceed. **The founder may override any row.** D-01 to D-15 are still adopted defaults awaiting the founder's sign-off. D-16 to D-25 (§3.1) were answered by the founder on 8 December 2026. Rows marked **[Proposed]** are fixes for document conflicts and need confirmation.

| ID | Decision | Default adopted |
|---|---|---|
| D-01 | Offline scope | **Offline allowed:** order capture, field visit check-in, physical count entry, receipt confirmation with photos, expense claim draft. These queue and sync. **Also offline:** cash receipt capture by a collector (numbered receipt sent when synced). **Online only:** payment verification, allocation, credit exceptions, adjustments, approvals, user and permission changes. |
| D-02 | Asset register | **Out of the MVP (signed off 9 Dec 2026).** FM09 and US-FM09-001 to -003 move to after the pilot. Vehicles and drivers keep a simple register for consignments (US-FM04-006). |
| D-03 | Platform and GPS | **Responsive web app installable as a PWA** (Android-first). GPS captured **only at events**: dispatch, receipt, visit check-in, photo evidence. No background tracking in the MVP. Native Android is post-MVP. |
| D-04 | Language | **English only in the MVP (signed off 9 Dec 2026).** Hausa moves to after the pilot. All screen text stays translatable so Hausa can be added later without a rewrite. |
| D-05 | AI in MVP | **No AI in the MVP (signed off 9 Dec 2026).** Payment-match suggestions use rules only (BR-23). The owner daily summary is a template with the same numbers. Both AI features move to after the pilot (§13). Core flows already work without AI (NFR-AI-01). |
| D-06 | Ledger boundary | ADOS keeps the **operational** stock ledger and customer ledger, and exports to accounting software. It is not the official book of account. |
| D-07 | Tiers | **All controls and verification are in every tier.** Tiers differ by limits (locations, users, retailers, WhatsApp messages) and advanced reports. |
| D-08 | Direct supplier-to-retailer delivery | The **retailer confirms receipt** (portal or WhatsApp link, with photo). A field officer may confirm on their behalf with a geotagged photo, flagged as "rep-confirmed". |
| D-09 | Payment methods | **MVP: cash and bank transfer.** Retailers pay cash to authorised collectors or cashiers, or transfer to the business's own bank account(s), quoting the order reference. Every payment is recorded in ADOS and **verified by finance**: transfers by checking the business bank account (bank app, alert or statement viewed by finance; no file upload), cash when it is remitted and counted or deposited. **Later phase:** payment gateway integration (per-retailer virtual accounts, payment links), designed for now through a payment-source field so it plugs in without changing the ledger. **Cash handling is an assumption to validate in interviews (D-18).** **Signed off 9 Dec 2026 with a change:** a payment gateway is added as a separate slice **R2c** right after R2a, so R2a ships with cash and transfer first. The provider (Monnify or Paystack) is chosen after a pricing and rules check (OPEN-1). Legal advice is needed on collecting money for other businesses (OPEN-10). Manual verification stays for payments outside the gateway. |
| D-10 | Hosting | Neon Postgres in **AWS London** (aws-eu-west-2), signed off 9 Dec 2026, plus an NDPA cross-border assessment before production use (OPEN-2). Measure speed from Northern Nigeria early in R1. |
| D-11 | Stack (from ADR-0003) | TypeScript, Next.js PWA, Postgres on Neon with row-level security, Playwright end-to-end tests. **[Proposed] SQL-first migrations:** the schema, row-level security, triggers and revokes are hand-written SQL files in `db/migrations/`. Drizzle is used only for typed queries (C-05). ADR-0003 is updated to match once the founder accepts it. |
| D-12 | Login | **Phone number + one-time code (SMS in R1 and R2; WhatsApp option from R3, D-25)** for everyone. Owners and finance approvers also need a second factor (authenticator app) to approve. |
| D-13 | Currency and units | Naira only, 2 decimal places. Quantity in the product's base unit (e.g. bag), with conversions (e.g. 20 bags = 1 MT for 50 kg bags) defined per product. |
| D-14 | Active retailer | At least one confirmed order in the last 60 days. Tenant can change it to 30–180 days. |
| D-15 | Separation-of-duties threshold | Default ₦500,000 per order. Above it, one person can't do all of: create the order, verify its payment and approve its dispatch. Separately, the person who records a payment can't verify it (BR-34). The tenant can lower the threshold. **[Proposed]** One rule used everywhere (BR-30, the permission matrix, the tests) (C-02). |

### 3.1 Founder decisions of 8 December 2026

| ID | Decision | Adopted |
|---|---|---|
| D-16 | Core priority | **Three pillars with equal weight:** money matched to orders, control over staff and assets, and verified deliveries. The full MVP scope stays. |
| D-17 | Status of this PRD | **Working hypothesis.** Build R1 while interviews continue. Each later release is re-checked against new evidence before it starts (§18.3). |
| D-18 | Cash handling | **Kept in R2 as an assumption [A].** Interviews must answer how cash is collected, who holds it and how it is banked. If the answers differ, the cash stories are revised or deferred before R2a builds them. |
| D-19 | First pilot | **The ADOS-BO-001 business.** Finish its interview (Q4 to Q12) and ask for anonymised real examples of orders, payments and stock. |
| D-20 | Who builds | **A team of two (the founder and one other person, role not yet decided) plus AI agents** (updated 9 Dec 2026; was: the founder plus AI agents only). Delivery rules and the points that need outside specialist review are in §24. |
| D-21 | Staff monitoring | **Kept, proportionate and disclosed** (BR-60, BR-61). Validated with real field staff before R3 starts. |
| D-22 | Retailer portal | **Full portal as written**, built in two slices: R3a (confirm delivery, statement, orders, payment instructions) and R3b (ordering, proof of transfer, cash receipts, complaints). |
| D-23 | Order inside R2 | **Money side first (R2a), stock side second (R2b).** |
| D-24 | Competitors | **Test three tools hands-on** (BeatRoute, Moniebook, one Nigerian tool) in parallel with R1. Findings reviewed before R2 starts. |
| D-25 | WhatsApp | **Staff capture, SMS and share links first.** No WhatsApp Business API before R3 (§12.3). |
| D-27 | Single-operator mode | **Allowed, off by default.** Owner turns it on with 2FA; every such action is flagged "self-approved", queued as an exception and shown on the day-close summary (resolves OPEN-11). |
| D-28 | Opening balances | **Posted as ledger entries on a fixed opening date in R2a.** R1 delivers the import template and validation only (resolves OPEN-12). |
| D-29 | Delivery proof without SMS or signal | **Customer 4-digit code, checkable offline.** If impossible: photo + location + second approver, recorded as an exception case (resolves OPEN-13). |

### 3.2 Sign-off of 9 December 2026: what changed

The founder signed off D-01 to D-15 on 9 December 2026. Eleven were accepted as written (D-01, D-03, D-06, D-07, D-08, D-10, D-11, D-12, D-13, D-14, D-15; D-10 with London chosen). Four changed the plan. **Where a story below disagrees with this table, this table wins.**

| Decision | Reading rule for the rest of this PRD |
|---|---|
| D-02 Assets out | Ignore §8.13 (US-FM09-001 to -003), the FM09 row in §5, and FM09 in §5.1 and the plans. Not built in the MVP. |
| D-04 English only | Wherever a story says "English/Hausa" or "Hausa", build English only. All text must stay translatable (NFR-LANG-01). US-FM15-007 is reduced to that translation framework: no language switch in the MVP. |
| D-05 No AI | §13.1 and §13.2 are not MVP features, and "AI payment-match suggestions" is removed from R2a. "Rule/AI suggestions" means rule suggestions (BR-23). The daily summary (US-FM13-003) is a template with the same numbers. INV-10 and NFR-AI-01 still apply if AI is added later. |
| D-09 Gateway | R2a ships cash and bank transfer. A new slice **R2c** adds the payment gateway right after R2a. Gateway stories are not written yet; they follow OPEN-1 (provider) and OPEN-10 (legal check). Gateway payments use the same ledger through the payment-source field. |

---

## 4. Users and roles

### 4.1 Roles

| Role | Who | Main job | Device |
|---|---|---|---|
| **Owner / MD** | Economic buyer; may be away from site | "Tell me where my stock and money are, and what needs my decision today." | Phone first, laptop |
| **Operations manager** | Runs day-to-day | "Keep orders, stock and people moving; catch problems early." | Laptop, phone |
| **Inventory and logistics officer** | Storekeeper, warehouse manager, dispatcher | "Receive, store, dispatch and confirm goods without disputes." | Shared tablet or phone |
| **Sales and finance officer** | Order desk, accounts clerk | "Capture every order, match every payment, keep credit safe." | Laptop |
| **Marketer / field officer** | Visits retailers in a territory | "Visit retailers, take orders, collect evidence, report the market." | Low-end Android, weak network |
| **Retailer** (external user) | Agro-retail shop that buys from the tenant | "Order easily, see what I owe, confirm what I received." | Any phone; WhatsApp link, no app install |
| **Platform admin** (AgroSphere staff) | Not a tenant role | Run the service: tenants, subscriptions, consented support access | Laptop |

A user may hold more than one role, for example in a small business where the owner is also the finance officer. The separation-of-duties rules (BR-30 to BR-33) still apply per transaction.

### 4.2 Personas (from discovery and founder experience)

- **Alhaji Musa, owner** of a growing fertilizer and agro-chemical distributor in Kano: 2 warehouses, 8 staff, about 120 retailers. He travels often. He checks WhatsApp all day and wants the truth in 2 minutes.
- **Aisha, sales and finance officer:** receives 40+ WhatsApp orders and 30+ bank alerts a day in peak season. Her worst job is working out who paid for what.
- **Ibrahim, storekeeper:** keeps a paper ledger and fears being blamed for shortages he didn't cause.
- **Sani, field officer:** covers 3 LGAs on a motorbike with a ₦60k Android phone, and is often offline.
- **Mama Grace, retailer:** orders by voice note, pays by transfer, and disputes short deliveries by phone.

### 4.3 Permission summary (deny by default)

✔ = allowed · A = allowed but needs approval · ✖ = not allowed. Full matrix in the permission matrix document (derived from this table).

| Action | Owner | Ops mgr | Inv & log | Sales & fin | Field | Retailer |
|---|---|---|---|---|---|---|
| Manage users and roles | ✔ | A | ✖ | ✖ | ✖ | ✖ |
| Edit products and price lists | ✔ | ✔ | ✖ | A | ✖ | ✖ |
| Create purchase order | ✔ | ✔ | ✖ | ✔ | ✖ | ✖ |
| Approve purchase order | ✔ | ✔ (≤ limit) | ✖ | ✖ | ✖ | ✖ |
| Record goods received (supplier) | ✖ | ✔ | ✔ | ✖ | ✖ | ✖ |
| Create sales order | ✔ | ✔ | ✖ | ✔ | ✔ | ✔ (own) |
| Confirm order (credit check) | ✔ | ✔ | ✖ | ✔ | ✖ | ✖ |
| Approve credit exception | ✔ | A (≤ limit) | ✖ | ✖ | ✖ | ✖ |
| Record payment (transfer) | ✔ | ✔ | ✖ | ✔ | ✔ | ✔ (send proof, own) |
| Receive cash and issue receipt | ✔ | ✖ | ✖ | ✔ (cashier) | ✔ (if authorised collector) | ✖ |
| Verify payment | ✔ | ✖ | ✖ | ✔ | ✖ | ✖ |
| Remit or deposit cash | ✖ | ✔ | ✖ | ✔ | ✔ | ✖ |
| Confirm cash remittance received | ✔ | ✖ | ✖ | ✔ | ✖ | ✖ |
| Allocate payment | ✔ | ✖ | ✖ | ✔ | ✖ | ✖ |
| Approve refund or payment reversal | ✔ | ✖ | ✖ | ✖ | ✖ | ✖ |
| Approve dispatch | ✔ | ✔ | ✖ | ✖ | ✖ | ✖ |
| Record dispatch | ✖ | ✔ | ✔ | ✖ | ✖ | ✖ |
| Confirm receipt | ✖ | ✔ (inbound) | ✔ (inbound) | ✖ | ✔ (rep-confirmed) | ✔ (own) |
| Record physical count | ✖ | ✔ | ✔ | ✖ | ✔ (retailer stock) | ✖ |
| Open discrepancy case | ✔ | ✔ | ✔ | ✔ | ✔ | ✔ (complaint) |
| Approve adjustment | ✔ | A (≤ limit) | ✖ | ✖ | ✖ | ✖ |
| Approve retailer activation | ✔ | ✔ | ✖ | ✔ | ✖ | ✖ |
| View staff location evidence | ✔ | ✔ | ✖ | ✖ | own only | ✖ |
| View all reports | ✔ | ✔ | own area | own area | own | own statement |
| Change tenant settings and limits | ✔ | ✖ | ✖ | ✖ | ✖ | ✖ |

---

## 5. Scope and releases

| Module | Class | Release | Evidence |
|---|---|---|---|
| FM01 Business management | Must | R1 | [A] |
| FM15 Administration and security | Must | R1 | [A] |
| FM02 Procurement | Must | R2 | [E] E001, E002 |
| FM03 Inventory and warehouse | Must | R2 | [E] E016–E022 |
| FM05 Sales and orders | Must | R2 | [E] E009–E015 |
| FM06 Credit | Must | R2 | [E] E007, E008 |
| FM07 Finance and reconciliation | Must | R2 | [E] E011–E015 |
| FM13 Reporting (basic) | Must | R2 → R4 | [A] |
| FM04 Logistics and consignment | Must | R3 | [E] E003, E004, E017 |
| FM08 Personnel and tasks | Must | R3 | [A] |
| FM10 Retailer relationships | Must | R3 | [E] E004, E008 |
| FM14 Monitoring and verification | Must | R3 | [A] |
| FM09 Assets (basic) | Deferred (D-02) | after the pilot | [A] |
| FM11 Traceability and compliance | Should | R4 | [A] |
| FM12 Market intelligence (basic) | Could | R4 | [A] |
| FM13 Reporting (full) + subscriptions | Must | R4 | [A] |

**Release goals**
- **R1 Foundation:** a tenant can be set up securely with users, roles, locations and products. Audit and translation are in place.
- **R2 Match** (D-23, two slices, money first):
  - **R2a Money:** a business can capture orders from any channel, run credit, record transfers (and cash, subject to D-18), verify and allocate payments, and see each retailer's ledger and statement. Stock comes from the opening balance and approved adjustments, and orders reserve against it. *This is the first release the pilot business uses.*
  - **R2b Stock:** purchase orders, supplier receipts, transfers, counts, batches and expiry, quarantine and the stock-side reports. From R2b, supplier receipts are recorded as receipts, not adjustments.
  - **R2c Gateway (D-09):** a payment gateway (virtual accounts or payment links), added after R2a once the provider and the legal check (OPEN-1, OPEN-10) are settled. Manual verification stays for payments outside the gateway.
- **R3 Verify** (D-22, two slices): every dispatch ends with an independent receipt or a discrepancy case. Retailers and field officers are on the system.
  - **R3a:** dispatch with QR waybill, independent receipt, discrepancy cases and approved adjustments, and the first retailer portal slice (confirm delivery, statement).
  - **R3b:** the rest of the retailer portal, field visits and tasks, expenses, claims, reminders and WhatsApp ordering.
- **R4 Manage:** the owner control tower, daily summary, full reports, compliance registry, asset register and subscriptions. Pilot-ready for 3–5 businesses.

### 5.1 Story-level release map (C-12)

Section headings in §8 show a story's module. The release tag on each story is binding. Some stories ship earlier or later than their module.

| Slice | Stories |
|---|---|
| **R1** | FM15-001 to -008; FM01-001 to -006; **FM07-001** (bank accounts); **FM08-006** (monitoring notice); RP21 |
| **R2a** | **FM10-001** (retailer onboarding); FM06-001 to -005; FM05-001 to -004, -006; FM07-002 to -010; FM03-001 and -002 (opening stock, reservations, available to sell); FM14-001 (basic, payment cases); RP03 to RP09A |
| **R2c** | Payment gateway (D-09). Stories to be written after the provider is chosen (OPEN-1) and the legal check (OPEN-10). Follows R2a; its order relative to R2b is decided when the provider approves the account. |
| **R2b** | FM02-001 to -005; FM03-003 to -007; FM14-001 (receipt and count cases); RP01, RP02, RP10 |
| **R3a** | FM04-001 to -004 and -006; FM14-001 (full), -003 to -005; FM10-002 (slice 1) and -003; FM02-006; FM03-008; RP11 to RP14 |
| **R3b** | FM10-002 (slice 2), -004, -005; FM14-002; FM08-001 to -004; FM05-005 and -008; FM06-006; FM04-005; FM07-011; RP15, RP16 |
| **R4** | FM15-009; FM13-001, -003, -004; FM07-012; FM08-005; FM10-006; FM11; FM12; FM05-007; RP17 to RP20, RP22 |

Notes:
1. **During R2a** new supplier receipts are recorded as owner-approved `adjustment_increase` entries with the reason "supplier receipt, before R2b". INV-01 to INV-03 still hold, because the entry is approved and appended, never edited.
2. **During R2a** the three-way match view (US-FM07-009) shows ordered and paid values. Delivered values appear from R3a.

---

## 6. Core concepts and status flows

The glossary in the Product Definition v2 (§3) is binding. The status flows below are binding for design and data model.

### 6.1 Purchase order (PO)
`draft → submitted → approved → partly received → received → closed` · side states: `rejected`, `cancelled` (only before any receipt).

### 6.2 Sales order (ORD)
`draft → submitted → confirmed → reserved → partly dispatched → dispatched → partly delivered → delivered → completed` · side states: `on credit hold` (awaiting exception approval), `cancelled` (before dispatch only; releases reservation), `disputed` (open case attached).
- **Confirmed:** price fixed and credit check passed or exception approved.
- **Reserved:** stock reserved at a location.
- **Completed:** fully delivered and confirmed, invoiced, and either fully settled or moved to the credit ledger under terms.

### 6.3 Payment (PAY)
`recorded → pending verification → verified → (partly allocated → fully allocated)` · side states: `rejected` (transfer not found in the bank, or duplicate), `refunded` (owner-approved), `reversed` (by approved reversal only).
**Methods:** `bank_transfer` (to a registered business bank account) and `cash` (to an authorised collector or cashier). A `payment_source` field is kept for the later gateway integration.
**Cash remittance:** `collected → remitted to cashier | deposited to bank → confirmed by finance` · side state: `shortfall` (opens a case).

### 6.4 Allocation (ALC)
`suggested → confirmed` or `suggested → rejected` · a confirmed allocation can only be `reversed` by a new entry with a reason.

### 6.5 Invoice (INV-doc)
Generated on dispatch for delivered terms, or on confirmation for prepaid. `issued → part-paid → paid` / `overdue` (past due date) / `credited` (by credit note after an approved case).

### 6.6 Consignment (CON)
`planned → loading → dispatched → in transit → arrived → received (full) | received (short/over/damaged) → closed` · side states: `cancelled` (before dispatch), `lost` (by approved case).

### 6.7 Discrepancy case (DSC)
`open → evidence gathering → under investigation → decision proposed → approved → resolved (adjustment posted or none needed) → closed` · side states: `rejected` (no discrepancy), `escalated` (past SLA).
Case types: delivery short/over/damaged, count variance, transfer not found in bank, duplicate payment, cash not remitted on time, cash remittance shortfall, third-party payer, pricing dispute, credit breach, retailer complaint, unauthorised movement, expired stock.

### 6.8 Credit exception (CEX)
`requested → approved | rejected` · expires if unused in 72 hours.

### 6.9 Retailer onboarding
`lead → data captured → verified (KYC docs, location photo) → approved → active ↔ inactive (rule) → suspended (by authorised user)`.

### 6.10 Stock movement types (ledger entries)
`receipt_supplier`, `transfer_out`, `transfer_in`, `dispatch_sale`, `return_from_retailer`, `return_to_supplier`, `adjustment_increase`, `adjustment_decrease`, `quarantine_in`, `quarantine_out`, `write_off`. Each one references its source document. Reservations are a separate table and are not ledger movements.

### 6.11 Task / visit
`assigned → in progress → submitted → approved | returned for correction` · `overdue` if not submitted by due time.

---

## 7. Business rules

### Ledger and invariants (always on)
- **INV-01** Posted stock movements and payments are never updated or deleted; corrections are reversing entries.
- **INV-02** Stock on hand = sum of posted movements per product, batch and location.
- **INV-03** A discrepancy case never changes stock, money or balances by itself; only an approved adjustment linked to it does.
- **INV-04** The dispatcher of a consignment can't confirm its receipt.
- **INV-05** Allocations from a payment never exceed its verified amount.
- **INV-06** An order above available credit can't be confirmed without an approved credit exception.
- **INV-07** Available to sell is never negative.
- **INV-08** All tenant data is isolated by tenant ID with database row-level security.
- **INV-09** Every write records actor, time, device/channel and, where required, a reason.
- **INV-10** AI output is never written to the ledger; it only creates suggestions a person accepts or rejects.

### Stock
- **BR-01** Available to sell = on hand − order-reserved − paid-reserved − quarantined, per product and location.
- **BR-02** Paid-reserved stock (order fully paid, not yet dispatched) has priority over order-reserved stock and can't be re-allocated without owner approval. *Answers E021.*
- **BR-03** Batch selection on dispatch suggests first-expiry-first-out. Overriding it needs a reason.
- **BR-04** Stock within 30 days of expiry (tenant-configurable) is flagged. Expired stock moves to quarantine automatically, and that move is logged as a system action.
- **BR-05** A physical count never changes the ledger. A variance above the tolerance (default 0.5% or 2 units, whichever is larger) opens a count-variance case.

### Orders and pricing
- **BR-10** Every order has a unique reference and a **source channel**: WhatsApp, call, SMS, walk-in, field officer, retailer portal, other.
- **BR-11** Price comes from the retailer's price list (by location and customer group). A manual price change or discount above the tenant limit (default 2%) needs approval.
- **BR-12** Trade schemes (e.g. buy 100 get 2, slab discounts) are applied automatically when eligible and shown on the order and invoice. (Could; R4.)
- **BR-13** An order can be confirmed without payment only if payment terms allow it (pay on delivery or credit) and the credit check passes.

### Payments and allocation
- **BR-20** A payment is recorded once. A bank-transfer reference can be used only once per bank account. Same amount + retailer + date within 10 minutes triggers a duplicate warning. Duplicates are rejected and logged, never posted.
- **BR-21** Payments may arrive **before or after** the order. A payment with no order stays **unallocated** and counts as a credit on the retailer's account. *Answers E013, E014.*
- **BR-22** Many-to-many is allowed: one payment can pay many orders or invoices, and one order can be paid by many payments.
- **BR-23** Allocation suggestion order: (1) the order whose reference appears in the narration, (2) an exact amount match to an open order of the same retailer, (3) the oldest open invoice of that retailer. A person confirms.
- **BR-24** A transfer from someone other than the retailer (third-party payer) must be linked to the retailer by finance, with the payer's name and a note.
- **BR-25** Overpayment stays as unallocated credit. Refunds need owner approval and are paid by transfer (with reference) or cash (with signed receipt).
- **BR-34** **Transfer verification:** a transfer becomes verified only when finance confirms it has arrived in the business bank account and records the bank reference. Above the separation-of-duties threshold, the verifier can't be the person who recorded it. Transfers not verified within 2 business days open a "transfer not found" case.
- **BR-35** **Cash receipts:** only users marked as authorised collectors or cashiers can receive cash. Each cash receipt gets a sequential receipt number, and the retailer gets an SMS/WhatsApp copy at once (or when synced). Receipts can't be deleted; a mistake is reversed with a reason.
- **BR-36** **Cash remittance:** cash in a collector's hands must be remitted to the cashier or deposited in the business bank account within 24 hours (tenant-configurable), with a deposit slip photo for deposits. Each collector's cash-in-hand is always visible to finance and the owner. Late remittance raises an exception; a confirmed shortfall opens a case (neutral wording, BR-53).
- **BR-37** Cash payments above a tenant-set limit (default ₦1,000,000 per receipt) need a second person to witness, or must be paid by transfer.
- **Evidence status of BR-35 to BR-37: [A] assumption (D-18).** Not yet supported by interview evidence. Validated at the R2a cash gate (§18.3) before the cash stories are built.

### Credit
- **BR-26** Each retailer has payment terms (prepaid, pay on delivery, credit N days) and a credit limit, which can be seasonal (e.g. higher in planting season, with start and end dates).
- **BR-27** Available credit = credit limit − (unpaid invoices + confirmed undelivered credit orders − unallocated credit).
- **BR-28** Credit exceptions are approved by the owner, or by the ops manager up to their limit (default ₦1,000,000). Each one records amount, reason and expiry.
- **BR-29** A retailer with an invoice more than 30 days overdue (configurable) is put on credit hold automatically. New credit orders need an exception.

### Separation of duties and approvals
- **BR-30** Above the threshold (D-15), the order creator, the payment verifier and the dispatch approver of one order can't all be the same person. **[Proposed]** Wording aligned with D-15 and BR-34 (C-02).
- **BR-31** Users can't approve their own requests (exceptions, adjustments, expenses, POs).
- **BR-32** Approval limits are set per role by the owner. Everything above a limit goes to the owner.
- **BR-33** Approving money or stock changes needs the second login factor (D-12).

### Deliveries and verification
- **BR-40** Every dispatch has a waybill with a QR code, quantities by product and batch, vehicle, driver, and the dispatcher's geotagged photo of the loaded goods.
- **BR-41** Receipt is confirmed by the receiving party (another location's storekeeper, or the retailer, or a field officer as rep-confirmed). They enter quantities received, condition and a photo.
- **BR-42** Received ≠ dispatched (short, over or damaged) opens a delivery case automatically. Stock in transit for the difference stays "in dispute" until the case is resolved.
- **BR-43** A consignment not confirmed within 48 hours of expected arrival (configurable) raises an exception and an alert.
- **BR-44** The retailer is invoiced for quantities **dispatched** by default. Disputed quantities are shown separately and are not chased until the case is decided. *Implements the V1 example: ₦13,825,000 confirmed, ₦175,000 disputed.*

### Discrepancy cases
- **BR-50** Every case has an owner, a due date by type (default 3 business days), evidence attachments, and an audit trail.
- **BR-51** A resolution proposes zero or more adjustments: stock, money, or credit note. Each one needs approval within the approver's limit.
- **BR-52** An overdue case escalates to the next level, and finally to the owner.
- **BR-53** Case language is neutral. No field or message may name a person as at fault until a decision is approved.

### Personnel and monitoring
- **BR-60** Location is captured only at defined events and shown to staff when captured. Owner and ops manager can see it; field officers see only their own. Validated with real field staff before R3 starts (D-21, §18.3).
- **BR-61** A visit counts as verified when check-in has a geotag within 200 m of the retailer's saved location (configurable) and a photo. Otherwise it is "unverified", which is not the same as "false".
- **BR-62** Expense claims need a receipt photo and approval. Claims above the limit go to the owner.

### Retailers
- **BR-70** A retailer is activated only after data capture, verification (name, phone, location photo, ID/CAC if available) and approval by an authorised role.
- **BR-71** A retailer user sees only their own orders, statement, deliveries and complaints.

---
## 8. Functional requirements — user stories

Format: **US-ID — Title** (Release · Priority) · story · acceptance criteria (Given/When/Then) · trace.
Priority: **Must** = needed for the release gate; **Should** = in the release if capacity allows; **Could** = later in MVP if time allows.

---

### 8.1 FM15 Administration and security (R1)

**US-FM15-001 — Tenant sign-up and setup** (R1 · Must)
As a new owner, I want to register my business, so I can start using ADOS.
- Given a new owner on the sign-up page, when they enter business name, phone, state and LGA and verify the one-time code, then a tenant is created with them as Owner and a 90-day pilot plan (the platform admin can adjust the length per tenant) (C-08, proposed).
- Given a tenant is created, then all its data is isolated (INV-08) and the creation is written to the audit log.
Trace: SA01, FM15 · INV-08, INV-09

**US-FM15-002 — Phone and one-time-code login** (R1 · Must)
As any user, I want to log in with my phone number and a code, so I don't need to remember passwords.
- Given a registered phone, when the user requests a code, then a 6-digit code is sent by SMS (a WhatsApp option arrives in R3, D-25), valid for 5 minutes, with at most 5 attempts.
- Given 5 failed attempts, then login is locked for 15 minutes and the owner is notified.
- Sessions end 12 hours after sign-in (absolute, not inactivity), and the user signs in again (NFR-SEC-02; C-16, proposed).

**US-FM15-003 — Second factor for approvers** (R1 · Must)
As an owner, I want approvals to need a second factor, so a stolen phone session can't approve money or stock.
- Given a user with approval rights, when they approve a credit exception, adjustment, refund, payment reversal or user change, then they must enter an authenticator code (BR-33).

**US-FM15-004 — Invite users and assign roles** (R1 · Must)
As an owner, I want to invite staff with roles and locations, so each person sees only what they need.
- Given the owner invites a phone number with roles and location scope, when the invitee logs in, then they see only screens and data permitted by the role matrix (§4.3).
- Given a role change, then it takes effect at the user's next request and is audited.
- An owner can deactivate a user immediately; their sessions end within 1 minute.

**US-FM15-005 — Approval limits** (R1 · Must)
As an owner, I want to set approval limits per role, so managers can approve small items and I approve big ones.
- Given limits for credit exceptions, adjustments, POs, discounts and expenses, when an approval request exceeds the approver's limit, then it routes to the owner (BR-32).

**US-FM15-006 — Audit log** (R1 · Must)
As an owner, I want every change recorded, so I can see who did what and when.
- Every create, approve, reject, reverse, login, permission change and export writes an append-only audit entry: actor, role, time, device, IP or offline marker, before/after values, reason (INV-09).
- The owner can filter the audit log by user, date, module and record. Nobody can edit or delete entries.

**US-FM15-007 — Translation framework (no language switch in the MVP)** (R1 · Must · reduced by D-04)
As a user, I want to use ADOS in English or Hausa.
- Given a user sets Hausa, then all translated screens show in Hausa, and untranslated strings fall back to English (D-04).

**US-FM15-008 — Consented support access** (R1 · Should)
As an owner, I want AgroSphere support to see my data only when I allow it.
- Given a support request, when the owner grants access for N hours, then the platform admin can view (not edit) the tenant. Every view is audited and visible to the owner.

**US-FM15-009 — Subscription and plan limits** (R4 · Must)
As an owner, I want to see my plan and usage, and upgrade.
- Plans enforce limits on locations, users, retailers and WhatsApp messages (D-07). At 90% of a limit the owner is warned. At 100%, new records of that type are blocked with an upgrade prompt. Existing data is never blocked.
- Billing is recorded per tenant. Subscription payments are made by bank transfer to AgroSphere and verified by the platform admin, with renewal reminders. (Gateway billing in a later phase.)

---

### 8.2 FM01 Business management (R1)

**US-FM01-001 — Business profile and locations** (R1 · Must)
As an owner, I want to add my warehouses, collection centres and branches, so stock is tracked by location.
- Given the owner adds a location with name, type, address, LGA/state, GPS pin and responsible person, then it appears in stock, dispatch and receipt screens.

**US-FM01-002 — Product catalogue** (R1 · Must)
As an ops manager, I want a product list with units and pack sizes, so orders and stock use the same definitions.
- Each product has: name, category (fertilizer, seed, crop protection, equipment, other), brand, manufacturer, base unit (e.g. bag), pack size (e.g. 50 kg), unit conversions (e.g. 20 bags = 1 MT), batch-tracked yes/no, expiry-tracked yes/no, regulatory flag (D-13).
- Bulk import from a spreadsheet template, with row-level error messages.

**US-FM01-003 — Price lists** (R1 · Must)
As an owner, I want prices by location and customer group, so the right price is used automatically.
- Given price lists by location and group (e.g. wholesale, retail, distributor), when an order is created, then the matching price is applied (BR-11). Price changes take effect from a date and are audited.

**US-FM01-004 — Suppliers** (R1 · Must)
As an ops manager, I want a supplier list, so POs and receipts link to the right supplier.
- Supplier fields: name, contacts, products supplied, registration certificate number and expiry (FM11).

**US-FM01-005 — Opening balances import** (R1 · Must)
As an owner, I want to load opening stock, retailer balances and credit limits, so I can go live without retyping history.
- Opening stock posts as `adjustment_increase` with reason "opening balance", and opening retailer balances as opening invoices or credits. Both are approved by the owner and audited.
- A validation report lists problem rows before anything is posted.

**US-FM01-006 — Business settings** (R1 · Must)
As an owner, I want to set thresholds (SoD threshold, count tolerance, overdue days, delivery confirmation window, expiry warning days, active-retailer window).
- Defaults per Section 3 and Section 7. Every change is audited.

---

### 8.3 FM02 Procurement (R2)

**US-FM02-001 — Create purchase order** (R2 · Must)
As a sales/finance officer or ops manager, I want to raise a PO, so supplier orders are recorded before goods arrive.
- PO contains supplier, products, quantities, agreed unit cost, expected delivery date and destination (a location, or **direct to retailer**).
- A PO above the approver's limit routes to the owner.
Trace: E001, E002

**US-FM02-002 — Approve purchase order** (R2 · Must)
- Given a submitted PO, when an approver approves it, then its status is "approved" and the supplier copy (PDF/WhatsApp) can be shared. Self-approval is blocked (BR-31).

**US-FM02-003 — Receive goods from supplier** (R2 · Must)
As a storekeeper, I want to record what actually arrived, so stock is correct from the start.
- Given an approved PO, when the storekeeper records quantities by product and batch/expiry, condition and a photo of the waybill, then `receipt_supplier` movements post for good stock and damaged goods go to quarantine.
- Given received ≠ ordered, then a delivery case opens automatically (BR-42) and the PO becomes "partly received".
Trace: CP19, CP20 · INV-01, INV-02, INV-03

**US-FM02-004 — Landed cost** (R2 · Should)
- Transport, offloading and other costs can be added to a receipt and spread across units to give the landed unit cost used for margin reports.

**US-FM02-005 — Imports** (R2 · Could)
- A PO can be marked as an import with expected port, clearing agent and documents. Status milestones are tracked as notes. No customs integration.

**US-FM02-006 — Direct supplier-to-retailer delivery** (R3 · Must)
- Given a PO with destination "direct to retailer" linked to a sales order, when the supplier dispatches, then a consignment is created from supplier to retailer. Receipt is confirmed by the retailer (D-08). No warehouse stock movement posts, only the sale.
Trace: E004

---

### 8.4 FM03 Inventory and warehouse (R2)

**US-FM03-001 — Stock view** (R2 · Must)
As any authorised user, I want to see stock by product, batch and location, with its status, so I know what we really have.
- For each product and location show: on hand, order-reserved, paid-reserved, quarantined, **available to sell** (BR-01), in transit out, in transit in, and stock with retailers on credit (from the customer ledger).
- Every figure shows when it was last updated and links to its movements.
Trace: E016–E022 · INV-02, INV-07

**US-FM03-002 — Movement history** (R2 · Must)
- Each movement shows type, quantity, batch, source document, actor and time. Filter by date, product, location and type. Export to Excel.

**US-FM03-003 — Transfer between locations** (R2 · Must)
- Given a transfer from A to B, when A dispatches, then `transfer_out` posts at A and stock is in transit. When B confirms receipt (another user, INV-04), then `transfer_in` posts at B. Differences open a case.

**US-FM03-004 — Physical count** (R2 · Must)
As a storekeeper, I want to record a count, so the system can show variances without changing the books.
- Counts can be full or by product. The system hides expected quantities from the counter by default (blind count; owner can turn it off).
- Given variance > tolerance (BR-05), then a count-variance case opens. The ledger doesn't change until an adjustment is approved (INV-03).
- Counts can be entered offline (D-01).

**US-FM03-005 — Batch and expiry** (R2 · Must)
- Batch-tracked products require a batch number and, if expiry-tracked, an expiry date at receipt.
- Dispatch suggests first-expiry-first-out (BR-03). Near-expiry and expired stock is flagged; expired stock moves to quarantine (BR-04).

**US-FM03-006 — Quarantine** (R2 · Must)
- Damaged, expired or disputed stock can be moved to quarantine with a reason and photo. Quarantined stock is not available to sell. Releasing it needs approval.

**US-FM03-007 — Low and slow stock alerts** (R2 · Should)
- Reorder levels per product and location. Alerts when available to sell drops below the level. Weekly list of slow movers (no sale in 60 days).

**US-FM03-008 — Returns** (R3 · Must)
- Returns from retailers (reason, condition, photo) post `return_from_retailer` into quarantine pending inspection, and propose a credit note through a case. Returns to supplier post `return_to_supplier`.

---

### 8.5 FM05 Sales and orders (R2)

**US-FM05-001 — Order inbox from any channel** (R2 · Must)
As a sales officer, I want one place to capture every order however it arrives, so none are lost.
- Order capture form: retailer (search by name/phone), products and quantities, delivery or pickup, location, requested date, **source channel** (BR-10), and optional attachment (screenshot or voice note of the WhatsApp message).
- Quick entry on mobile in under 60 seconds for a 3-line order.
- Each order gets a unique reference (e.g. ORD-2026-000123) that can be sent to the retailer to use as the payment narration.
Trace: E009, E010, CP-BO-001, CP-BO-004

**US-FM05-002 — Confirm order with credit check** (R2 · Must)
- Given a submitted order, when the officer confirms it, then prices are fixed (BR-11) and the credit check runs (BR-27).
- If within available credit, or prepaid and fully paid, or pay-on-delivery within limit, then status is "confirmed" and stock is reserved (BR-01, BR-02).
- If above available credit, then status is "on credit hold" and a credit exception can be requested (INV-06).
- If stock isn't available to sell, the order can be confirmed as back-order with an expected date, or split.

**US-FM05-003 — Order confirmation to retailer** (R2 · Must)
- On confirmation, the retailer gets an SMS (staff can also share the same text as a WhatsApp link, §12.3) with order reference, items, total, amount due, the business bank account details (with the order reference to quote in the transfer narration), and payment terms (in English or Hausa per retailer preference).

**US-FM05-004 — Edit or cancel order** (R2 · Must)
- Before dispatch, an order can be edited (re-runs pricing and credit check) or cancelled with a reason (releases reservation). After dispatch, changes are only possible through a return or a case.

**US-FM05-005 — WhatsApp ordering** (R3 · Should)
As a retailer, I want to order through WhatsApp, so I don't need to learn a new app.
- Through the WhatsApp Business Platform, a retailer can send a message, browse a simple catalogue, and submit an order. The order arrives in the inbox as "submitted" with channel = WhatsApp for staff confirmation.
- Free-text or voice orders land in the inbox as "draft from WhatsApp" for staff to complete.

**US-FM05-006 — Invoices** (R2 · Must)
- Invoices are generated per BR-44, with tenant branding, as a PDF and shareable link. Credit notes are created only from approved cases or returns.

**US-FM05-007 — Trade schemes and discounts** (R4 · Could)
- Schemes (buy X get Y, slab discount, seasonal promo) with start/end dates, applied automatically when eligible (BR-12). Manual discounts beyond the limit need approval (BR-11).

**US-FM05-008 — Field order capture** (R3 · Must)
- A field officer can capture an order at a retailer, offline if needed (D-01). It syncs as "submitted" with channel = field officer, geotag and time.

---

### 8.6 FM06 Credit (R2)

**US-FM06-001 — Retailer payment terms and limit** (R2 · Must)
- Each retailer has terms (prepaid, pay on delivery, credit N days), a credit limit, and optional seasonal limits with dates (BR-26). Changes need owner approval and are audited.
Trace: E007, E008, CP35–CP37

**US-FM06-002 — Available credit at order time** (R2 · Must)
- Order screens show credit limit, used, unallocated credit and available credit (BR-27), plus overdue amount and days.

**US-FM06-003 — Credit exception request and approval** (R2 · Must)
- Given an order on credit hold, when the officer requests an exception with a reason, then the approver within limits (BR-28) gets a notification. On approval (with second factor), the order confirms. Exceptions expire after 72 hours if unused.
Trace: INV-06

**US-FM06-004 — Ageing and credit hold** (R2 · Must)
- Ageing buckets: current, 1–30, 31–60, 61–90, 90+ days. Automatic credit hold per BR-29, released when the overdue amount is cleared or by owner override.

**US-FM06-005 — Retailer statement** (R2 · Must)
- Statement for any date range: opening balance, invoices, payments, allocations, credit notes, closing balance, unallocated credit, disputed amounts shown separately (BR-44). Share as PDF or WhatsApp link (English/Hausa).

**US-FM06-006 — Reminders** (R3 · Should)
- Automatic polite reminders before and after the due date (schedule set by tenant), by SMS/WhatsApp, with the business bank account details and the order or invoice reference to quote.

---

### 8.7 FM07 Finance and reconciliation (R2)

**US-FM07-001 — Business bank accounts and payment instructions** (R1 · Must)
As an owner, I want to register the bank accounts retailers pay into, so every order and invoice shows the right payment instructions.
- The owner adds one or more business bank accounts (bank, account number, account name). Only the owner can add or change them, with second factor, and every change is audited.
- Orders, invoices, statements and reminders show the account details and tell the retailer to quote the order or invoice reference in the transfer narration.
Trace: E012, E013

**US-FM07-002 — Record a bank transfer** (R2 · Must)
As a sales/finance officer, I want to record a transfer as soon as I hear about it, so it isn't forgotten.
- Staff record: retailer, amount, date, bank account received into, sender name, bank reference (if known), narration, and a screenshot of the alert or retailer's proof. Status: "pending verification".
- A retailer can send proof of transfer from the portal or WhatsApp link (amount, date, screenshot); it creates the same pending record.
- Duplicate checks per BR-20.
Trace: E011–E015, CP-BO-002, CP-BO-003

**US-FM07-003 — Record a cash receipt** (R2a · Must · **[A] validate first, D-18**)
As an authorised collector or cashier, I want to give a proper receipt for cash, so the retailer and the business both have proof.
- Collector records retailer, amount, and optionally the order or invoice; a sequential receipt number is issued and sent to the retailer by SMS/WhatsApp (BR-35). Geotag and time are captured.
- Works offline; the receipt number is reserved on the device and confirmed on sync (D-01).
- The cash is added to the collector's cash-in-hand until remitted (BR-36).

**US-FM07-004 — Verify payments** (R2 · Must)
As a finance officer, I want one list of payments awaiting verification, so I can check them against the bank quickly.
- The list shows pending transfers with amount, date, account, sender and screenshot, oldest first.
- Finance checks the business bank account (bank app or online banking), enters or confirms the bank reference and marks **verified**, or **rejects** with a reason (not found, wrong amount, duplicate). BR-34 applies.
- Cash payments become verified when their remittance is confirmed (US-FM07-005).

**US-FM07-005 — Cash remittance and deposit** (R2a · Must · **[A] validate first, D-18**)
As a finance officer, I want to see every collector's cash-in-hand and confirm when it is handed over or banked, so no cash goes missing.
- A collector records a remittance (to cashier) or a deposit (to bank, with deposit slip photo), listing the receipts it covers.
- The cashier or finance confirms the amount received or the deposit seen in the bank. Equal amounts → receipts verified. Less → shortfall case (BR-36).
- Cash-in-hand by collector, with age, is shown on the finance and owner dashboards. Late remittance raises an exception.

**US-FM07-006 — Unallocated payments queue** (R2 · Must)
As a finance officer, I want one queue of payments not yet linked to orders, so nothing is forgotten.
- Shows all verified payments with an unallocated balance, age, method (cash/transfer), payer name, retailer, and rule/AI suggestions (BR-23, §13.1).
- Sorted oldest first. Items older than 3 days are highlighted (M-03).

**US-FM07-007 — Allocate payment** (R2 · Must)
- Given a verified payment, when finance allocates amounts to one or more orders or invoices, then allocations are confirmed and settlement statuses update. Sum of allocations ≤ payment (INV-05).
- Partial allocation leaves the remainder unallocated. One invoice can receive several payments (BR-22).
- A wrong allocation is reversed with a reason, never edited (INV-01).

**US-FM07-008 — Refunds and reversals** (R2 · Must)
- An overpayment or cancelled paid order can be refunded only with owner approval (second factor), by transfer (with reference) or cash (with signed receipt photo) (BR-25). A wrongly verified payment is reversed with a reason and opens a case (INV-01).

**US-FM07-009 — Three-way match view** (R2 · Must)
As an owner, I want to see, for each order, what was ordered, paid and delivered, so I know which ones are out of line.
- Per order: ordered value, paid (allocated), dispatched, delivered (confirmed), disputed, balance. Filters: paid-not-delivered (E021), delivered-not-paid, part-paid, disputed.

**US-FM07-010 — Daily reconciliation and cash book** (R2 · Must)
- End of day: transfers recorded vs. verified vs. rejected, by bank account; cash received vs. remitted vs. deposited, by collector; cash-in-hand not yet remitted; allocated vs. unallocated. The finance officer marks the day as reviewed; the owner sees who reviewed it.

**US-FM07-011 — Expenses** (R3 · Must)
- Expenses (category, amount, location, receipt photo) are submitted, approved within limits (BR-62) and included in reports. Linked to a task or consignment where relevant (fuel, offloading).

**US-FM07-012 — Export to accounting** (R4 · Must)
- Export invoices, payments, credit notes and expenses for a period as Excel/CSV in a format importable by QuickBooks, Sage and generic spreadsheets (D-06).

---

### 8.8 FM04 Logistics and consignment (R3)

**US-FM04-001 — Plan and approve dispatch** (R3 · Must)
- From one or more confirmed orders, the ops manager creates a consignment: source location, destination(s), products, batches (FEFO suggested), vehicle, driver, expected arrival. Dispatch approval follows BR-30.

**US-FM04-002 — Record dispatch with QR waybill** (R3 · Must)
- When the storekeeper records loading with a geotagged photo, then a waybill with QR code is generated (PDF/print and WhatsApp link). `dispatch_sale` or `transfer_out` posts and stock moves to "in transit" (BR-40).

**US-FM04-003 — Independent receipt confirmation** (R3 · Must)
As the receiving party, I want to confirm what I actually received, so differences are recorded fairly.
- The receiver scans the QR (or opens the link), enters quantities received per line, condition, and a photo. Geotag and time are captured. The dispatcher can't confirm (INV-04).
- Works offline and syncs later (D-01).
- Given received = dispatched in good condition, then the consignment is "received (full)". Otherwise a delivery case opens automatically (BR-42).
Trace: CP20, CP26, CP27 · INV-03, INV-04

**US-FM04-004 — Consignment tracking board** (R3 · Must)
- Board of all consignments by status, with age since dispatch, expected arrival, and alerts for unconfirmed past the window (BR-43). Drill-down to waybill, photos and events.

**US-FM04-005 — Trip milestones** (R3 · Should)
- The driver (on a phone link, no login beyond OTP) can tap "departed", "stopped", "arrived". Each tap records time and geotag. Missing milestones aren't treated as misconduct.

**US-FM04-006 — Vehicle and driver register** (R3 · Must)
- Vehicles (plate, type, capacity, owned/hired) and drivers (name, phone, licence). Used on consignments. Full asset details are in FM09.

---

### 8.9 FM10 Retailer relationships (R3)

**US-FM10-001 — Retailer onboarding and approval** (R2 · Must)
- Capture: business name, owner name, phones, LGA/state, GPS pin, shop photo, ID/CAC (optional), customer group, preferred language, assigned field officer. Activation follows BR-70.

**US-FM10-002 — Retailer portal via link** (R3 · Must)
As a retailer, I want to use ADOS without installing an app.
- The retailer logs in with phone + code from a link sent by SMS (WhatsApp from R3). Lightweight pages in English/Hausa (BR-71). Built in two slices (D-22):
  - **R3a:** my orders, my statement, confirm delivery (US-FM10-003), payment instructions.
  - **R3b:** catalogue and order, send proof of a transfer, my cash receipts, make a complaint (US-FM10-004).

**US-FM10-003 — Retailer confirms delivery** (R3 · Must)
- Same rules as US-FM04-003, from the retailer portal or WhatsApp link.

**US-FM10-004 — Retailer complaints** (R3 · Must)
- The retailer can raise a complaint (short delivery, damage, quality/authenticity, pricing, payment not reflected) with photo. It becomes a case visible to the retailer with status updates.

**US-FM10-005 — Retailer profile and activity** (R3 · Must)
- Profile shows orders, payments, statement, visits, complaints, active/inactive status (D-14), and trends (order frequency, value).

**US-FM10-006 — Retailer segmentation** (R4 · Should)
- Lists of active, inactive, new-not-repeat, declining (order value down > 30% vs. prior period) and high-overdue retailers, with one-click assignment of follow-up tasks.

---

### 8.10 FM08 Personnel and tasks (R3)

**US-FM08-001 — Assign tasks** (R3 · Must)
- Managers assign tasks (visit, collection follow-up, stock count, delivery, other) with due date, location/retailer and required evidence (photo, geotag, form).

**US-FM08-002 — Field visit check-in** (R3 · Must)
As a field officer, I want to log visits quickly even offline.
- Check-in records time, geotag and photo. A visit form captures purpose, retailer stock observation (optional), orders taken, issues, and next step. Verified/unverified per BR-61.
Trace: CP51–CP54, CP64

**US-FM08-003 — Route plan** (R3 · Should)
- A field officer sees today's planned visits and tasks in order, with retailer location links (opens maps app).

**US-FM08-004 — Supervisor review** (R3 · Must)
- Managers see submitted tasks and visits, approve or return with comment. Lists of overdue tasks and unverified visits.

**US-FM08-005 — Staff performance view** (R4 · Must)
- Per person: tasks completed on time, verified visits, orders captured, collections followed up, retailer activation, data quality. Outcome measures shown next to activity counts.

**US-FM08-006 — Monitoring disclosure** (R1 · Must)
- At first login, staff see and accept a plain-language notice (English/Hausa) explaining what is recorded (event location, photos, times) and who can see it (BR-60).

---

### 8.11 FM14 Monitoring and verification (R3)

**US-FM14-001 — Discrepancy case management** (R3 · Must; basic case creation in R2)
- Cases open automatically (delivery difference, count variance, transfer not found, cash shortfall, duplicate payment, unconfirmed delivery) or manually. Each has type, linked records, value at stake, owner, due date (BR-50), evidence, and timeline.
- Statuses per §6.7. The resolution proposes adjustments that need approval (BR-51). Neutral language (BR-53).
Trace: CP17, CP26, CP38 · INV-03

**US-FM14-002 — Claims with photo proof** (R3 · Must)
- Retailers and staff can file claims (damage, short, expiry, quality) with photos. Approved claims generate credit notes or stock adjustments with links back to the claim.

**US-FM14-003 — Exception rules** (R3 · Must)
- Built-in rules, each switchable per tenant with thresholds:
  - dispatch not confirmed after N hours
  - payment unallocated after N days
  - credit limit breached by exception more than N times in a month
  - count variance above tolerance
  - stock adjustment above value
  - same user created, verified and approved above threshold (should be blocked; logged if attempted)
  - price override above limit
  - order cancelled after payment
  - visit unverified rate above N%
- Each exception goes into the queue for the responsible role.

**US-FM14-004 — Exception queue** (R3 · Must)
- One queue per role of open exceptions and cases, sorted by value and age. Each item has a clear next action.

**US-FM14-005 — Approved adjustments** (R3 · Must)
- Stock or money adjustments can only be created from a case or approved request, show before/after, need approval within limits with second factor, and post as new ledger entries (INV-01, INV-03).

---

### 8.12 FM13 Reporting and analytics (R2 basic → R4 full)

**US-FM13-001 — Owner control tower** (R4 · Must; basic version R2)
- See §9.1.

**US-FM13-002 — Standard reports** (R2–R4 · Must)
- MVP report list in §11. Each report filters by date, location, product, retailer, staff. Exports to Excel and PDF. Shows data freshness.

**US-FM13-003 — Owner daily summary** (R4 · Must)
- Each morning at a time the owner chooses (default 7:00 WAT), the owner gets a WhatsApp and email summary in English or Hausa (§13.2).

**US-FM13-004 — Scheduled reports** (R4 · Should)
- Any standard report can be scheduled weekly or monthly to email/WhatsApp.

---

### 8.13 FM09 Assets — basic (DEFERRED: out of the MVP, D-02)

**US-FM09-001 — Asset register**
- Assets: ID, type (vehicle, motorbike, scale, forklift, phone/tablet, generator, other), custodian, location, condition, purchase date and value (optional), maintenance due date. Photo.

**US-FM09-002 — Custody handover**
- Handover from one custodian to another, recorded by both with photo and condition. History kept.

**US-FM09-003 — Maintenance reminders**
- Alerts before maintenance due dates. Maintenance records link to expenses.

---

### 8.14 FM11 Traceability and compliance (R4 · Should)

**US-FM11-001 — Regulatory registry**
- Store the tenant's own agro-dealer sales permit and other licences, and each supplier's certificate of registration (under the National Fertilizer Quality Control Act 2019), with number, issuer, expiry date and document scan.
- Alerts 60 and 30 days before expiry. A PO to a supplier with an expired certificate shows a warning that needs an override reason.

**US-FM11-002 — Batch trace**
- For any batch: where it came from (supplier, PO, receipt), where it is (locations), and which retailers received it and when. Supports recall and authenticity questions.

**US-FM11-003 — Authenticity complaint flag**
- Retailer complaints of type "authenticity/quality" link to the batch and supplier and are reported separately.

---

### 8.15 FM12 Market intelligence — basic (R4 · Could)

**US-FM12-001 — Field price observation**
- During a visit, a field officer can record observed prices and availability for own and competitor products (product, brand, price, unit, outlet), with time and place.

**US-FM12-002 — Market view**
- Simple tables and a map-free list by LGA: average observed price by product and week, availability notes. Labelled "field observations, not verified market data".

---

## 9. Dashboards

Every dashboard tile shows its **last update time** and whether figures are **verified, pending or disputed**. Every number drills down to the records behind it.

### 9.1 Owner / MD — "Control tower"
- **Today's decisions:** approvals waiting (credit exceptions, adjustments, POs, refunds, expenses above limit).
- **Money:** sales today, week and month; payments received (cash and transfer); transfers awaiting verification; cash in hand not yet remitted, by collector; unallocated payments (count, value, oldest); receivables and overdue by ageing; disputed amounts.
- **Stock:** value and quantity by location; available to sell; paid-not-delivered (E021); in transit; quarantined; near expiry.
- **Deliveries:** consignments in transit; awaiting confirmation; confirmed today; open delivery cases.
- **Control:** open cases by type, value and age; exceptions fired this week; north-star M-01 verified transaction rate.
- **People:** tasks overdue; unverified visits; staff with most exceptions (neutral wording: "items needing review").
- **Growth:** active retailers, new retailers, declining retailers, top products by margin.

### 9.2 Operations manager
Exception queue · orders awaiting confirmation or dispatch · consignments board · tasks and visits for review · stock alerts · POs awaiting approval or receipt.

### 9.3 Inventory and logistics
Expected receipts today · dispatches to prepare · consignments awaiting confirmation (inbound) · counts due · near-expiry and quarantine lists · stock by location.

### 9.4 Sales and finance
Order inbox (new, on hold, back-order) · transfers to verify · cash remittances to confirm · unallocated payments queue · today's reconciliation · overdue retailers · credit exceptions requested · invoices due.

### 9.5 Marketer / field officer (mobile, offline-capable, Hausa)
Today's route and tasks · quick order · quick visit · my retailers (balances, last order) · record cash receipt · my cash in hand and remittances · my submissions pending sync.

### 9.6 Retailer (portal link, Hausa/English)
Place order · my orders and deliveries · confirm delivery · my statement and payment instructions · send proof of transfer · my cash receipts · complaints.

---
## 10. End-to-end workflows (the 17 V1 workflows mapped to stories)

| WF | Workflow | Stories | Key exceptions handled |
|---|---|---|---|
| WF01 | Business onboarding | FM15-001/004/005, FM01-001…006, FM08-006 | Bad import rows; missing opening balances |
| WF02 | Supplier and procurement | FM01-004, FM02-001/002 | PO above limit; expired supplier certificate |
| WF03 | Inbound consignment and receipt | FM02-003/004/005 | Short/over/damaged → case; missing batch data |
| WF04 | Inventory management | FM03-001…007 | Count variance → case; expiry → quarantine |
| WF05 | Retailer onboarding | FM10-001 | Missing KYC; duplicate phone |
| WF06 | Sales and order | FM05-001…008 | Back-order; split; cancellation after payment |
| WF07 | Credit | FM06-001…006 | Credit hold; expired exception; seasonal limit end |
| WF08 | Outbound consignment | FM04-001/002/004/005/006 | Vehicle change; partial dispatch |
| WF09 | Independent delivery verification | FM04-003, FM10-003, FM02-006 | No confirmation in window; rep-confirmed; offline |
| WF10 | Payment | FM07-001…008 | Payment before order; transfer not found; duplicate; cash not remitted; cash shortfall; third-party payer; refund |
| WF11 | Financial reconciliation | FM07-009/010/012 | Transfers recorded ≠ verified; cash received ≠ remitted |
| WF12 | Personnel and tasks | FM08-001…005, FM07-011 | Overdue task; unverified visit; expense above limit |
| WF13 | Assets | FM09-001…003, FM04-006 | Custody dispute |
| WF14 | Market intelligence | FM12-001/002 | Outlier prices flagged, not removed |
| WF15 | Traceability and compliance | FM11-001…003 | Recall; authenticity complaint |
| WF16 | Discrepancy and dispute | FM14-001…005, FM10-004 | Escalation past due; rejected case |
| WF17 | Reporting | FM13-001…004 | Stale data shown with freshness warning |

### 10.1 Payment-first and order-first flows (from E013/E014)
- **Payment first (transfer):** retailer transfers to the business account → staff or retailer record it with proof → finance verifies it in the bank → unallocated → retailer's balance shows credit → order captured → credit check counts the credit → finance allocates (rule/AI suggestion helps).
- **Order first (transfer):** order confirmed → retailer gets bank details and the order reference → transfers quoting the reference → recorded and verified → suggestion matches by reference/amount → finance confirms the allocation.
- **Cash:** field officer or cashier collects cash → numbered receipt sent to the retailer → cash remitted or deposited within 24 hours → finance confirms → payment verified → allocated to the order.
- **Either way**, the owner can see at any moment which money has no order and which orders have no money.

---

## 11. MVP reports

| # | Report | Release |
|---|---|---|
| RP01 | Stock position by location, product and batch (incl. available to sell, paid-reserved) | R2 |
| RP02 | Stock movement ledger | R2 |
| RP03 | Sales by period, product, location, retailer, channel | R2 |
| RP04 | Payments received and allocation status | R2 |
| RP05 | Unallocated payments ageing | R2 |
| RP06 | Receivables ageing and overdue | R2 |
| RP07 | Retailer statement | R2 |
| RP08 | Three-way match: ordered vs paid vs delivered | R2 |
| RP09 | Daily reconciliation and cash book | R2 |
| RP09A | Cash collection and remittance by collector (cash-in-hand ageing, shortfalls) | R2 |
| RP10 | Purchases and supplier receipts (incl. receipt differences) | R2 |
| RP11 | Consignments and delivery confirmation rate | R3 |
| RP12 | Discrepancy cases: open, resolved, value, age, by type | R3 |
| RP13 | Adjustments register (who approved what) | R3 |
| RP14 | Count variances and stock accuracy | R3 |
| RP15 | Tasks, visits and verification rate by staff | R3 |
| RP16 | Expenses by category, location, staff | R3 |
| RP17 | Gross margin by product and retailer (landed cost) | R4 |
| RP18 | Retailer activity and segmentation | R4 |
| RP19 | Near expiry, quarantine and write-offs | R4 |
| RP20 | Compliance registry expiries and batch trace | R4 |
| RP21 | Audit log extract | R1 |
| RP22 | Accounting export | R4 |

---

## 12. Notifications and integrations

### 12.1 Notifications
Channels: in-app, push (PWA), SMS, WhatsApp, email. Each user sets preferences, except for security messages, which are always sent.

| Event | To | Channel (default) |
|---|---|---|
| Approval requested / decided | Approver / requester | In-app + push + WhatsApp |
| Order confirmed / on hold | Retailer / sales officer | WhatsApp or SMS |
| Cash received (receipt) | Retailer | SMS/WhatsApp receipt immediately |
| Payment verified | Retailer; sales officer | WhatsApp/SMS confirmation |
| Cash not remitted in time | Collector; finance; ops manager | In-app + push |
| Consignment dispatched | Receiver (location or retailer) | WhatsApp/SMS with QR link |
| Delivery not confirmed in window | Ops manager | In-app + push |
| Case opened / due / escalated | Case owner / next level | In-app + push |
| Credit due reminder | Retailer | WhatsApp/SMS |
| Licence/certificate expiry | Owner | In-app + email |
| Daily summary | Owner | WhatsApp + email |
| Login lock / new device | User + owner | SMS |

### 12.2 Integrations (MVP)
| Integration | Purpose | Notes |
|---|---|---|
| **Payment gateway (slice R2c, after R2a)** | Per-retailer virtual accounts, payment links, automatic confirmation | Shortlist Monnify, Paystack (OPEN-1). The MVP keeps a `payment_source` field and a payment-adapter boundary so it can be added without changing the ledger. |
| **WhatsApp Business Platform** | Order capture, confirmations, statements, delivery links, daily summary | Via Meta's Cloud API or a Nigerian BSP. Per-message costs apply and changed in 2026; check current Nigeria rates before pricing (OPEN-3). **Not used before R3 (D-25).** |
| **SMS gateway** | Login codes, fallback messages | Nigerian SMS provider with DND-route support. |
| **Email** | Reports, summaries | Transactional email service. |
| **Maps** | Open retailer location in the phone's map app | Links only; no embedded paid maps in MVP. |
| **Accounting export** | QuickBooks, Sage, Excel | File export only (US-FM07-012). |
| **AI model provider** | Payment-match reading of messy narrations; daily summary text | Behind one internal AI service; switchable off (NFR-AI-01). |

### 12.3 Messaging channels by release (D-25)

| Release | Login codes | Confirmations, receipts, statements, reminders, delivery links | Daily summary |
|---|---|---|---|
| R1 | SMS | none yet | none |
| R2 | SMS | SMS, plus a WhatsApp link (`wa.me`) that a staff member sends by hand | none |
| R3 | SMS, WhatsApp option | WhatsApp Business API with SMS fallback (needs OPEN-3 decided); WhatsApp ordering (US-FM05-005) | none |
| R4 | SMS, WhatsApp option | as R3 | WhatsApp and email (email only if the API is not ready) |

**Rule:** wherever a story says "SMS/WhatsApp", read it as this table for the current release. A staff-sent share link is not a delivered message. The system records that a link was generated, by whom and for which record.

---

## 13. AI features (post-MVP: not built in the MVP, D-05)

### 13.1 Payment-match suggestions (R2)
- **Input:** a verified payment (amount, method, sender name, narration, date, screenshot of the alert or proof) and the retailer's open orders and invoices.
- **Step 1, rules:** reference in narration → exact amount → oldest invoice (BR-23). Most matches are expected here.
- **Step 2, AI (only when rules don't give one clear answer):** read free-text narrations and the attached WhatsApp text or screenshot to suggest the retailer and order(s), with a confidence level and a one-line reason.
- **Output:** a suggestion card in the unallocated queue. Accept, edit or reject. The decision is logged (INV-10).
- **Quality bar:** ≥ 90% of accepted suggestions are not later reversed; measured monthly. If below the bar, AI suggestions are switched off for that tenant and rules continue.

### 13.2 Owner daily summary (R4)
- **Content:**
  - yesterday's sales, collections and unallocated money
  - overdue changes
  - deliveries confirmed vs pending
  - new and overdue cases
  - approvals waiting
  - stock alerts
  - 3 "things to look at today", ranked by value at risk
- **Rules:** uses only verified or clearly labelled pending data; every line links to the records; shows data time; no names of staff as "at fault" (BR-53); English or Hausa.
- **Fallback:** if AI is off, a template-based summary with the same numbers is sent.

### 13.3 AI guardrails (all phases)
- No AI creates, approves or posts any money or stock entry (INV-10).
- Tenant data is never used to train models and never sent with another tenant's data.
- Prompts and outputs are logged for audit, with personal data minimised.
- Cost cap per tenant per month. Usage reported to the platform admin.
- Post-MVP AI (order-quantity suggestions, anomaly detection, demand forecasting, Hausa voice orders) needs at least one season of clean data and its own evaluation plan.

---

## 14. Non-functional requirements

| ID | Requirement |
|---|---|
| NFR-PERF-01 | Routine screens load in ≤ 3 s at the 90th percentile on a low-end Android phone (≈ ₦60k class, 2–3 GB RAM) over a throttled 3G profile (1.6 Mbps, 300 ms latency). |
| NFR-PERF-02 | Field and retailer screens: first load ≤ 1.5 MB, then cached; each later screen ≤ 200 KB of data. |
| NFR-PERF-03 | Lists paginate; reports over 10,000 rows run in the background and notify when ready. |
| NFR-OFF-01 | Offline actions (D-01) queue on the device and sync within 60 s of reconnection; ≥ 98% sync without manual fix; conflicts shown to the user, never silently overwritten. |
| NFR-OFF-02 | Offline records show "not yet synced" until accepted by the server. Server-side rules (credit, SoD) are re-checked on sync. |
| NFR-AVAIL-01 | 99.5% monthly availability for core flows; planned maintenance outside 06:00–22:00 WAT. |
| NFR-DATA-01 | Point-in-time restore ≥ 7 days; daily logical backup kept 30 days; restore tested monthly. RPO ≤ 15 min, RTO ≤ 4 h. |
| NFR-SEC-01 | Zero cross-tenant exposure. Automated isolation tests on every release (INV-08). |
| NFR-SEC-02 | OTP login; second factor for approvals; sessions end 12 h after sign-in (absolute); device list visible to the user, with remote sign-out. |
| NFR-SEC-03 | Encryption in transit (TLS 1.2+) and at rest. Secrets never in code. |
| NFR-SEC-04 | Webhooks verified by signature; idempotent on provider reference. |
| NFR-SEC-05 | OWASP Top 10 checks and dependency scanning in CI; no critical or high findings at release. |
| NFR-AUD-01 | Audit log append-only, kept ≥ 7 years. |
| NFR-LANG-01 | 100% of strings translatable; English only in the MVP (D-04). Numbers and dates in Nigerian format; currency ₦ with thousands separators. |
| NFR-A11Y-01 | Touch targets ≥ 44 px; contrast WCAG AA; icons always paired with text; readable on 360 px screens. |
| NFR-AI-01 | All core flows work with AI switched off. |
| NFR-SCALE-01 | MVP sized for 50 tenants, 30 users each, 500 retailers each, 2,000 transactions per tenant per day in peak season, without redesign. |
| NFR-OBS-01 | Error tracking, uptime monitoring and slow-query alerts. Every request is traceable by an ID shown to the user on error. |

---

## 15. Data protection, privacy and security

- **Law:** Nigeria Data Protection Act 2023 (NDPA). AgroSphere is the **data processor** for tenant data; each tenant is the **controller** for its staff and retailer data. A data processing agreement forms part of the terms.
- **Lawful basis:** contract (staff and retailers in the course of business) and legitimate interest (fraud and loss prevention), recorded per data type.
- **Minimisation:** location only at events (BR-60); ID documents optional; no biometric data.
- **Rights:** a tenant can export all its data (CSV + documents) at any time and request deletion at contract end (after the legal retention period for financial records).
- **Cross-border transfer:** Neon/AWS in London or Frankfurt (D-10); covered by a transfer assessment and contract clauses. Revisit if an in-Nigeria or in-Africa option becomes needed.
- **Staff notice:** US-FM08-006.
- **Breach:** incident response plan; notify affected tenants promptly, and NDPC within the legal deadline.
- **Access:** platform admin access only with tenant consent (US-FM15-008), logged.

---

## 16. Localisation and usability

- English and Hausa (D-04). Hausa written by a native speaker and reviewed with field users; a glossary of agro terms is kept consistent.
- Plain language, short labels, icons with text, large numbers.
- Every form usable one-handed on a phone. Camera-first inputs: waybill photo, receipt photo, delivery photo.
- Defaults that reduce typing: last-used retailer, product favourites, quantity steppers, units in bags and MT.
- Works in low light and sunlight (high-contrast theme option).
- Onboarding: assisted by AgroSphere field agents (Section 19). In-app 2-minute guides in Hausa and English for each role.

---

## 17. Metrics and analytics events

| ID | Metric | Formula | Events |
|---|---|---|---|
| **M-01 (North star)** | Verified transaction rate | verified completed ÷ eligible completed × 100 | `order.completed`, `payment.verified`, `receipt.confirmed` |
| M-02 | Payment match time | median (`allocation.confirmed` − `payment.verified`) | as named |
| M-02b | Payment verification time (C-14) | median (`payment.verified` − `payment.recorded`) | `payment.recorded`, `payment.verified` |
| M-03 | Unallocated payments > 3 days | count and ₦ value | daily snapshot `payments.unallocated` |
| M-04 | Delivery confirmation rate | consignments independently confirmed ÷ dispatched | `consignment.dispatched`, `receipt.confirmed` |
| M-05 | Open discrepancy value and median age | sum and median | `case.opened`, `case.resolved` |
| M-06 | Stock accuracy | 1 − abs(ledger − count) ÷ ledger | `count.recorded` |
| M-07 | Weekly active businesses / users | ≥ 1 posted transaction in 7 days | any `*.posted`, `session.started` |
| M-08 | Paid conversion at day 90 | pilots converting ÷ pilots | `subscription.activated` |

**Event standard:** every event carries tenant ID, user ID, role, channel (web, PWA, WhatsApp, API, system), online/offline origin, and timestamp. Product analytics never contain transaction amounts linked to named people outside the tenant.

**Pilot baseline:** in the first 2 weeks of each pilot, measure current match time, unallocated volume, delivery disputes and count variance from existing records, to compare at days 30, 90 and 180.

---

## 18. Release gates and acceptance

### 18.1 Gates
| Gate | Must pass |
|---|---|
| **R1 → R2** | Tenant isolation tests pass; every write audited; OTP (by SMS) + second factor working; translation framework in place (English only, D-04); roles enforce §4.3; CI applies only pending migrations to each Neon branch (C-06); the architecture-review checks A1 to A3, B1 to B6 and B8 pass (see `docs/06-development/r1-issues.md`, R1-23: includes a speed test from Northern Nigeria and a restore drill); the evidence gate for R2 (§18.3) is passed. |
| **R2a → R2b** | Scenario steps 3 and 4 pass on an opening stock of 1,980 bags; INV-05, 06, 07, 10 have passing tests; transfer recording and verification, allocation and the unallocated queue work end to end; the BO-001 business (or one friendly business) records and matches a week of real payments with no data-loss bug. Cash stories ship only if the cash gate (§18.3) passed. |
| **R2b → R3** | Both slices complete. Scenario steps 1–4 pass, and step 6 passes in its R2 form (§18.2). INV-01, 02, 05, 06, 07, 10 have passing tests. If cash is in scope: cash receipts, remittance and a shortfall case work end to end, including offline cash receipts. The evidence gate for R3 (§18.3) is passed. |
| **R3a → R3b** | Scenario steps 5 to 7 pass with the retailer confirming through the link; INV-03 and INV-04 tests pass; offline receipt sync ≥ 98% in a field test. |
| **R3b → R4** | Full acceptance scenario passes in its R3 form; the whole retailer portal works on 3 low-end phones; offline visit sync ≥ 98% in a field test. |
| **R4 → Pilot** | All NFRs met; security review with no critical/high issues; restore test passed; daily summary correct for 14 consecutive days on test data; onboarding playbook done; data processing agreement and terms ready. |

### 18.2 Acceptance scenario (shared test case; hypothetical data)
1. PO for 100 MT (2,000 bags × 50 kg) of fertilizer, batch B-001, to Warehouse A.
2. Warehouse receives **1,980** bags. Case DSC-1 opens for 20 bags. On hand = 1,980.
3. Retailer R-17 orders **400 bags** at **₦35,000** = **₦14,000,000** by WhatsApp message, captured by staff (channel = WhatsApp). Credit check runs.
4. R-17 transfers **₦8,400,000** to the business bank account quoting the order reference → recorded → verified by finance in the bank → allocated to the order.
5. 400 bags dispatched on CON-1. R-17 confirms **395** with photo. Case DSC-2 opens for 5 bags.
6. Warehouse A on hand = **1,580**. Confirmed delivered value = **₦13,825,000**. Disputed = **₦175,000**. Provisional balance on confirmed goods = **₦5,425,000**.
7. DSC-2 investigated; resolution approved; only then the adjustment or credit note posts and the statement updates.

The test passes only if every number matches and no invariant is broken at any step.

**Step 6 in two forms (C-19, proposed fix).** Step 6 as written needs the 400-bag dispatch, which arrives in R3a. So at the R2 gate the test asserts: on hand **1,980**; available to sell **1,580** (400 reserved); order balance **₦5,600,000** (₦14,000,000 − ₦8,400,000 allocated). At the R3 gate it asserts the full numbers: on hand **1,580**, delivered **₦13,825,000**, disputed **₦175,000** and provisional balance **₦5,425,000**. R2a runs steps 3 and 4 on an opening stock of 1,980 bags. Step 2 (the short receipt and case DSC-1) is tested at R2b. The seed README is updated to match.

### 18.3 Evidence gates (D-17)

A gate is passed when the evidence below exists and the founder has confirmed that the affected stories still stand. If the evidence contradicts a story, the story changes through the decision log before it is built.

| Before | Evidence needed |
|---|---|
| **R1 build** | Nothing from the market. Needs the founder's sign-off on D-01 to D-25, ADR-0003 and ADR-0004. |
| **R2a cash stories** (US-FM07-003, -005; BR-35 to BR-37) | ADOS-BO-001 answered Q4 to Q12 and asked how cash is collected, who holds it and how it is banked. At least two more finance or sales officers asked the same. |
| **R2 starts** | Three tools tested hands-on (D-24) and the findings reviewed. Anonymised sample orders and payments from the BO-001 business (OPEN-7). |
| **R3 starts** | At least 3 field officers or marketers interviewed on visit checks, location and offline work (D-21). At least 3 storekeepers interviewed on independent receipt. At least 3 retailers interviewed on the portal (H14). OPEN-3 (messaging provider) decided. |
| **R4 starts** | At least 2 more owners interviewed on willingness to pay (H11). OPEN-4 (prices and onboarding fee) decided. |

(The counts are proposals. The founder can change them.)

---

## 19. Commercial requirements reflected in the product

- **Plans (provisional prices, OPEN-4):** Basic ₦15,000/month, Professional ₦40,000/month, Enterprise from ₦100,000/month. All controls in every plan (D-07).

| Limit | Basic | Professional | Enterprise |
|---|---|---|---|
| Locations | 1 | 5 | Unlimited |
| Users | 5 | 20 | Unlimited |
| Retailers | 100 | 500 | Unlimited |
| WhatsApp messages / month (bundle) | 500 | 3,000 | Custom |
| Advanced reports (RP17–RP20), scheduled reports | — | ✔ | ✔ |
| Market observations (FM12) | — | ✔ | ✔ |
| Compliance registry and expiry alerts (FM11) | ✔ | ✔ | ✔ |
| Support | WhatsApp, business hours | Priority | Named contact |

- **Paid assisted onboarding** (one-off, OPEN-4): data import, first stock count, staff training, retailer sign-up drive. (Benchmark: Afiari charges ₦40,000 for a simpler retail setup.)
- **Pilot:** 3–5 businesses, about 90 days, free or discounted, with a written baseline and a conversion conversation at day 75. The first pilot is the BO-001 business (D-19).
- **[Proposed] Control features in every plan (C-09):** the compliance registry and expiry alerts move to every plan, so D-07 (all controls in every tier) holds. Basic's limits (1 location, 5 users, 100 retailers) are smaller than the lead persona's business, so expect pilots on Professional. Limits are reviewed under OPEN-4.

---

## 20. Competitive context (what shaped this PRD)

| Competitor | Idea adopted in ADOS | Where ADOS differs |
|---|---|---|
| BeatRoute | WhatsApp ordering; statements on WhatsApp; claims with photo proof; offline local-language app | Built for brands managing distributors; ADOS is the distributor's own control system with independent receipt |
| Gofrugal (fertilizer edition) | Batch/lot/expiry; price lists by location and group; sales rep receipts | Not localised for Nigerian transfers or Hausa |
| Monnify / Paystack | Virtual account per retailer and payment links (planned for the later gateway phase) | Building blocks; ADOS adds the order and delivery match |
| Moniebook (Moniepoint) | End-of-day reconciliation | Retail POS focus; no consignments or retailer credit network |
| Afiari | Daily WhatsApp summary; paid onboarding with field agents | Retail-side, not agro distribution |
| Kasuwa 360 | Very simple debt tracking | Single shop; shows how low the price bar is for small traders |
| SokoForce / SokoJumla | Field visit and order capture | Sales-side only |
| Generic ERP (Odoo, Zoho, QuickBooks, Sage) | Export compatibility | ADOS exports to them rather than replacing them |

Not yet tested hands-on. Per D-24, BeatRoute, Moniebook and one Nigerian tool (for example Kasuwa 360) are tested hands-on in parallel with R1. The findings are reviewed at the R2 evidence gate (§18.3), before pilot pricing is set.

---

## 21. Assumptions and risks

### 21.1 Key assumptions to validate in discovery and pilot
- A1 Owners will pay ₦15k–₦100k/month for control and verification (H11).
- A2 Retailers will confirm deliveries and send proof of transfer (H14).
- A3 Staff will adopt if it saves them work (H13).
- A4 Event-based GPS and photos are enough verification without background tracking (H08).
- A5 Hausa UI materially improves field adoption (H15).
- A6 Finance can verify transfers daily against the bank account without a statement upload.
- A7 Retailers will quote the order reference when they transfer, often enough for matching to be fast.
- A8 Retailers' cash is collected by field officers or cashiers and remitted within a day (BR-35 to BR-37). **Not yet evidenced (D-18).**
- A9 Retailers will use the full portal: confirm deliveries, send proof of transfer and file complaints (H14, D-22).
- A10 Field staff will accept proportionate, disclosed location checks (D-21).
- A11 One founder plus AI agents can deliver four releases at the quality in §24 (D-20).

### 21.2 Top risks
| Risk | Score | Response in this PRD |
|---|---|---|
| R09 Scope creep | 25 | Release gates; changes only through the decision log |
| R56 Failure to show value | 25 | R2 delivers payment matching first; pilot baselines |
| R01 Willingness to pay | 20 | Pricing interviews; paid onboarding as commitment test |
| R02 Employee resistance | 20 | WhatsApp-first, Hausa, disclosure, outcome-based performance views |
| R12 Workflow misinterpretation | 20 | Acceptance scenario; finish BO-001 and other interviews in parallel |
| R17 Connectivity | 20 | Offline queue and lightweight pages |
| R33/R35 Unauthorised access/transactions | 20 | RLS, second factor, SoD, invariants |
| R25 Incorrect AI | 20 | AI suggests only; quality bar; automatic fallback |
| R57 (new) Bank-backed tools move into distribution | — | Differentiate on independent verification and agro workflows; partner on rails |
| R58 (new) WhatsApp cost increases | — | Bundles per plan; SMS and portal-link fallback |
| R59 (new) Cash diversion or late remittance | — | Authorised collectors only, numbered receipts sent to retailers, 24-hour remittance, cash-in-hand visibility, shortfall cases (BR-35 to BR-37) |
| R60 (new) Slow manual transfer verification | — | Pending list oldest first, proof screenshots, AI match suggestions; payment gateway in a later phase |
| R61 (new) Delivery capacity: one founder plus AI agents, three equal pillars | — | R2a/R2b and R3a/R3b slices, one story per PR, outside specialist review at the points in §24.3, evidence gates before each release |

---

## 22. Open questions (only these need the founder)

| ID | Question | Needed before |
|---|---|---|
| OPEN-1 | Which payment gateway to integrate in R2c (Monnify or Paystack): pricing and rules check first (D-09) | Before the R2c stories are written |
| OPEN-2 | NDPA cross-border assessment sign-off. The region is London (D-10) | Before production use |
| OPEN-3 | WhatsApp provider (Meta direct or a Nigerian BSP) and current Nigeria per-message rates | US-FM05-005 (R3) |
| OPEN-4 | Final plan prices and onboarding fee after willingness-to-pay interviews | Pilot conversion (R4) |
| OPEN-5 | Any default in Section 3 the founder wants to change | Anytime; affected stories re-checked |
| OPEN-6 | How cash is collected, held and banked at the BO-001 business and at others (D-18) | Before the R2a cash stories |
| OPEN-7 | BO-001 business profile (size, products, warehouses, staff, retailers) and anonymised sample orders and payments (D-19) | Before R2a design is final |
| OPEN-8 | Hands-on test results for the three competitor tools (D-24) | Before R2 starts |
| OPEN-9 | Who gives specialist review for security, row-level security, offline sync, NDPA and Hausa (§24.3) | Security and row-level security before the R1 schema; offline sync before R2a cash receipts |
| OPEN-10 | Legal check: can ADOS (or its customers) collect retailers' money through a gateway, and who must hold the provider account? | Before the R2c stories are written |
| OPEN-11 | **Resolved by D-27 (9 Dec 2026).** Single-operator mode allowed, off by default, owner 2FA, flagged "self-approved". | Closed |
| OPEN-12 | **Resolved by D-28 (9 Dec 2026).** Opening balances: R1 template and validation only; posted as ledger entries in R2a. | Closed |
| OPEN-13 | **Resolved by D-29 (9 Dec 2026).** Delivery proof without SMS or signal: offline-checkable customer code; fallback is photo + location + second approver as an exception case. | Closed |
| OPEN-14 | Which SMS provider sends one-time codes (and later order links) to Nigerian numbers: delivery rates to Northern networks, price, sender ID rules | Before R1-06 (OTP login) starts |

---

## 23. Out of scope for the MVP (explicit)
Background GPS and dedicated IoT trackers · native iOS/Android apps · full accounting, payroll and tax · bank integrations beyond collection · regulator and manufacturer portals · advanced AI (forecasting, credit scoring, anomaly detection, voice) · route optimisation · HR module · international/multi-currency · sale of data · bespoke ERP customisation.

---

## 24. Delivery approach and constraints (D-20)

### 24.1 Constraint
ADOS is built by two people (the founder and one other; the second person's role is not yet decided) plus AI agents. There is no confirmed dedicated developer. The plan below keeps each step small enough to review properly. If the second person is a developer, several of the outside reviews in §24.3 can move in-house.

### 24.2 Working rules
- One story = one issue = one branch = one pull request (AGENTS.md). A story that can't be built and reviewed in one PR is split first.
- At most two stories in progress at once.
- A PR merges only with green CI on its own Neon branch, a Claude `pr-review`, and approval from the other team member (an author can't approve their own PR). **[Proposed]** Each person has their own GitHub account.
- Each PR names its user story, the invariants it touches and the tests it adds. It updates `traceability.csv`.
- No story starts before its release's evidence gate (§18.3) is passed.
- The slices R2a, R2b, R3a and R3b are shippable on their own. If time runs short, a slice can be cut, but a story is never half-built into a release.

### 24.3 Where outside specialist review is advised (OPEN-9)
These are the points where a mistake is costly and hard for an agent or a non-engineer to spot. Who reviews is the founder's decision.

| Point | When | Why |
|---|---|---|
| Row-level security and tenant isolation design (INV-08) | Before the R1 schema is merged | A leak between tenants ends the business (R34). |
| Offline sync and conflict handling | Before R2a cash receipts | Data loss and double posting (R18). |
| Production Neon setup, backups and restore test | Before the pilot | NFR-DATA-01. |
| Security review | R4 gate | NFR-SEC-05. |
| NDPA cross-border assessment | Before production use (OPEN-2) | Legal duty as data processor. |
| Hausa translation | Before R3 | Native speaker and field review (R32). |

## 25. Glossary additions required

The glossary is binding (AGENTS.md), but it lacks terms this PRD uses. `glossary.md` must add these through a decision-log entry:

- **Collector, Cashier, Cash receipt, Cash-in-hand, Remittance, Deposit** (BR-35 to BR-37)
- **Credit hold, Credit exception** (BR-28, BR-29)
- **Claim** (US-FM14-002), **Back-order** (US-FM05-002), **Waybill** (BR-40)
- **Rep-confirmed** (D-08), **Payment source** (D-09)
- **Corrections:** *Active retailer* uses a **confirmed** order (D-14), not a *verified* one. *Payment* statuses follow §6.3 (more than three).

## 26. Change summary, v1.2 to v1.3

| Change | Where | Why |
|---|---|---|
| Founder decisions D-16 to D-25 added | §3.1 | Answers of 8 Dec 2026 |
| Priority and evidence status | §2.4 | D-16, D-17 |
| R2 split into R2a and R2b; R3 split into R3a and R3b; story-level release map | §5, §5.1, §18.1 | D-22, D-23; C-12 |
| Cash handling flagged as assumption with its own gate | BR-35 to BR-37, US-FM07-003, -005, §18.3 | D-18 |
| SMS-only messaging until R3; channel table | D-12, §12.2, §12.3, US-FM15-002, US-FM05-003 | D-25; C-03 |
| Separation-of-duties wording unified | D-15, BR-30 | C-02 |
| SQL-first migrations | D-11 | C-05 |
| Trial plan 30 → 90 days | US-FM15-001 | C-08 |
| Compliance registry in every plan | §19 | C-09, D-07 |
| Scenario step 3 reworded; step 6 split into R2 and R3 forms | §18.2 | C-13, C-19 |
| Verification-time metric M-02b | §17 | C-14 |
| Session length made absolute (12 h) | US-FM15-002, NFR-SEC-02 | C-16 |
| Evidence gates | §18.3 | D-17 |
| Delivery constraints and specialist review points | §24 | D-20 |
| Competitor testing plan | §20 | D-24 |
| New assumptions A8 to A11, risk R61, open questions OPEN-6 to OPEN-9 | §21, §22 | D-18 to D-24 |
| v1.4: assets out of the MVP, English only, no AI, gateway slice R2c, region London | §3.2 | Sign-off of 9 Dec 2026 (D-02, D-04, D-05, D-09, D-10) |
| Glossary additions listed | §25 | C-15 |

**Outside this PRD:** the other conflicts, and which are still open (ADR acceptance, the Neon workflow fix, how PRs get approved, regenerating the Word copy), are tracked in `docs/01-product-strategy/document-conflicts.md`.

---

## Appendix A — Traceability (evidence → stories)

| Evidence | Meaning | Stories |
|---|---|---|
| E001, E002 | Local and imported sourcing | US-FM02-001, -005 |
| E003, E004 | Warehouses and direct delivery | US-FM01-001, US-FM02-006, US-FM04-003 |
| E005–E008 | Prepay, pay on delivery, credit by capacity | US-FM06-001…004, BR-13, BR-26–29 |
| E009, E010 | Orders via WhatsApp, calls, texts | US-FM05-001, -005, BR-10 |
| E011–E015 | Payment-order matching problems | US-FM07-001…010, BR-20–25, BR-34–37, §13.1 |
| E016–E022 | Stock in warehouse, transit, delivered, credit, paid, paid-undelivered | US-FM03-001, US-FM07-009, BR-01, BR-02 |

## Appendix B — Sources
Founder documents: Idea Card ADOS-IC-001 V1.0 (via master handover), original concept note (Oct 2026), business value document (Oct 2026), interview ADOS-BO-001 Q1–Q3, Product Definition v2.0.
Web sources (accessed 8 Dec 2026): BeatRoute distributor management guide and Africa SFA pages; Gofrugal fertilizer distribution page; Moniebook (Moniepoint); Kasuwa 360 App Store page; TechPoint Africa feature on Afiari; Monnify accept-payments page; Nairametrics (2022) on fertilizer dealer registration and sales permits; National Fertilizer Quality Control Act 2019 (FAOLEX); WhatsApp Business Platform pricing; Neon regions documentation.
