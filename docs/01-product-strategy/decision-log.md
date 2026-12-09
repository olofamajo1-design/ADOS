# Decision log

**The one list the founder signs off.** It has two parts: product decisions (D-) and changes to the approved Idea Card (CL-). The old change log is merged here (the original is in `archive/`).

**Status (9 December 2026):**
- **D-01 to D-15 were signed off by the founder on 9 December 2026.** Eleven were accepted as written; four changed the plan (D-02, D-04, D-05, D-09), and D-10 was settled as London.
- **D-16 to D-25** were answered by the founder on 8 December 2026.
- **D-26 to D-29** were answered on 9 December 2026 (repository, single-operator mode, opening balances, delivery proof).
- Conflicts and their status are in [document-conflicts.md](document-conflicts.md).
- **No CL- row has been approved** (Part B).

## Part A: Product decisions

| ID | Decision | Adopted | Status |
|---|---|---|---|
| D-01 | Offline scope | **Offline allowed:** order capture, field visit check-in, physical count entry, receipt confirmation with photos, expense claim draft. These queue and sync. **Also offline:** cash receipt capture by a collector (numbered receipt sent when synced). **Online only:** payment verification, allocation, credit exceptions, adjustments, approvals, user and permission changes. | Signed off |
| D-02 | Asset register | **Out of the MVP.** The asset register (FM09) moves to after the pilot. Vehicles and drivers keep a simple register for consignments. | **Signed off, changed** (was: basic register in R4) |
| D-03 | Platform and GPS | **Responsive web app installable as a PWA** (Android-first). GPS captured **only at events**: dispatch, receipt, visit check-in, photo evidence. No background tracking in the MVP. Native Android is post-MVP. | Signed off |
| D-04 | Language | **English only in the MVP.** Hausa moves to after the pilot. All screen text stays translatable so Hausa can be added later. | **Signed off, changed** (was: English and Hausa) |
| D-05 | AI in MVP | **No AI in the MVP.** Payment-match suggestions use rules only. The owner daily summary is a template with the same numbers. AI comes after the pilot. | **Signed off, changed** (was: two AI features) |
| D-06 | Ledger boundary | ADOS keeps the **operational** stock ledger and customer ledger, and exports to accounting software. It is not the official book of account. | Signed off |
| D-07 | Tiers | **All controls and verification are in every tier.** Tiers differ by limits (locations, users, retailers, WhatsApp messages) and advanced reports. | Signed off |
| D-08 | Direct supplier-to-retailer delivery | The **retailer confirms receipt** (portal or WhatsApp link, with photo). A field officer may confirm on their behalf with a geotagged photo, flagged as "rep-confirmed". | Signed off |
| D-09 | Payment methods | **MVP: cash and bank transfer.** Retailers pay cash to authorised collectors or cashiers, or transfer to the business's own bank account(s), quoting the order reference. Every payment is recorded in ADOS and **verified by finance**: transfers by checking the business bank account (bank app, alert or statement viewed by finance; no file upload), cash when it is remitted and counted or deposited. **Later phase:** payment gateway integration (per-retailer virtual accounts, payment links), designed for now through a payment-source field so it plugs in without changing the ledger. **Cash handling is an assumption to validate in interviews (D-18).** **Change:** a payment gateway is added as a separate slice **R2c** right after R2a. The provider (Monnify or Paystack) is chosen after a pricing and rules check (OPEN-1), and a legal check on collecting money is needed (OPEN-10). Manual verification stays for payments outside the gateway. | **Signed off, changed** (was: gateway in a later phase) |
| D-10 | Hosting | Neon Postgres in an **AWS London or Frankfurt** region, plus an NDPA cross-border assessment. Final region is OPEN-2. **Chosen: London (aws-eu-west-2).** The NDPA assessment is still to do before production use. | Signed off (London) |
| D-11 | Stack (from ADR-0003) | TypeScript, Next.js PWA, Postgres on Neon with row-level security, Playwright end-to-end tests. **SQL-first migrations:** schema, row-level security, triggers and revokes are hand-written SQL files in `db/migrations/`. Drizzle is used only for typed queries. | Signed off. ADR-0003 Accepted |
| D-12 | Login | **Phone number + one-time code (SMS in R1 and R2; WhatsApp option from R3, D-25)** for everyone. Owners and finance approvers also need a second factor (authenticator app) to approve. | Signed off |
| D-13 | Currency and units | Naira only, 2 decimal places. Quantity in the product's base unit (e.g. bag), with conversions (e.g. 20 bags = 1 MT for 50 kg bags) defined per product. | Signed off |
| D-14 | Active retailer | At least one confirmed order in the last 60 days. Tenant can change it to 30–180 days. | Signed off |
| D-15 | Separation-of-duties threshold | Default ₦500,000 per order. Above it, one person can't do all of: create the order, verify its payment and approve its dispatch. Separately, the person who records a payment can't verify it (BR-34). The tenant can lower the threshold. One rule used everywhere. | Signed off |
| D-16 | Core priority | **Three pillars with equal weight:** money matched to orders, control over staff and assets, and verified deliveries. The full MVP scope stays. | Founder answered |
| D-17 | Status of the PRD | **Working hypothesis.** Build R1 while interviews continue. Each later release is re-checked against new evidence before it starts (PRD §18.3). | Founder answered |
| D-18 | Cash handling | **Kept in R2 as an assumption.** Interviews must answer how cash is collected, who holds it and how it is banked. If the answers differ, the cash stories are revised or deferred before R2a builds them. | Founder answered |
| D-19 | First pilot | **The ADOS-BO-001 business.** Finish its interview (Q4 to Q12) and ask for anonymised real examples of orders, payments and stock. | Founder answered |
| D-20 | Who builds | **A team of two (the founder and one other person, role not yet decided) plus AI agents.** Updated 9 Dec 2026; was: the founder plus AI agents only. Delivery rules and specialist-review points are in PRD §24. | Founder answered, updated |
| D-21 | Staff monitoring | **Kept, proportionate and disclosed** (BR-60, BR-61). Validated with real field staff before R3 starts. | Founder answered |
| D-22 | Retailer portal | **Full portal as written**, built in two slices: R3a (confirm delivery, statement, orders, payment instructions) and R3b (ordering, proof of transfer, cash receipts, complaints). | Founder answered |
| D-23 | Order inside R2 | **Money side first (R2a), stock side second (R2b).** | Founder answered |
| D-24 | Competitors | **Test three tools hands-on** (BeatRoute, Moniebook, one Nigerian tool) in parallel with R1. Findings reviewed before R2 starts. | Founder answered |
| D-25 | WhatsApp | **Staff capture, SMS and share links first.** No WhatsApp Business API before R3 (PRD §12.3). | Founder answered |
| D-26 | Repository visibility | **A public GitHub repository, shared with the second team member as a collaborator** (9 Dec 2026). Chosen so branch protection and approval rules work on the Free plan. The founder accepted that the PRD, pricing, risks and plans are public. **Customer interview records and the original source files are excluded** (`.gitignore`) and stay in the shared folder. Pull requests are approved by the other team member. | Founder answered |
| D-27 | Single-operator mode (was OPEN-11) | **Allowed, off by default.** The system blocks one person from doing every job. A tenant with only one eligible person can turn on single-operator mode; the owner sets it with the authenticator second factor (D-12). Every action done that way is flagged "self-approved", goes to the exception queue, and shows on the owner's day-close summary. | Founder answered (9 Dec 2026) |
| D-28 | Opening balances (was OPEN-12) | **Posted as ledger entries on a fixed opening date, in R2a.** R1 delivers the import template and the validation report only. Opening stock and retailer balances are never edited afterwards; mistakes are fixed with a correction entry. | Founder answered (9 Dec 2026) |
| D-29 | Delivery proof without SMS or signal (was OPEN-13) | **Normal proof is the customer's 4-digit code, checkable offline** (code hashes are sent to the driver's phone at day start). If no code is possible, the driver may use **photo + location + a second approver**, recorded as an **exception case**, never as a normal delivery, and counted on the exceptions report. Changing a customer's phone number needs approval. | Founder answered (9 Dec 2026) |

## Part B: Changes to the approved Idea Card (ADOS-IC-001 V1.0)

Only founder-approved rows take effect. None approved yet.

| ID | Change | Status |
|---|---|---|
| CL-01 | Restructure the handover into topic sections with one ID scheme. | Proposed |
| CL-02 | Rename the strategic areas from P01–P12 to SA01–SA12 (P01 clashes with interview participant IDs). | Proposed |
| CL-03 | Add a glossary with exact definitions. | Proposed |
| CL-04 | Sharpen positioning to "every bag and every naira matched and verified". | Proposed |
| CL-05 | Add per-retailer payment collection accounts (virtual bank accounts) to FM06/FM07. | **Deferred to a later phase** (D-09) |
| CL-06 | Add a WhatsApp order and statement channel to FM05/FM10. | Proposed, **amended:** staff capture, SMS and share links through R2; Business API from R3 (D-25) |
| CL-07 | Add a regulatory registry (supplier certificates, dealer sales permits, expiry alerts) to FM11. | Proposed |
| CL-08 | Add claims with photo proof to the discrepancy flow. | Proposed |
| CL-09 | Add an owner daily summary on WhatsApp and email to FM13. | Proposed |
| CL-10 | Split the full MVP into releases without changing its scope. | Proposed, **amended:** R2 into R2a and R2b, R3 into R3a and R3b (D-22, D-23) |
| CL-11 | Cut about 60 metrics to 8 MVP metrics, each tied to an app event. | Proposed (M-02b added in PRD v1.3) |
| CL-12 | Add a paid assisted onboarding fee and a payments revenue line to the business model. | Proposed |
| CL-13 | Resolve the open contradictions as recommended. | Proposed (now D-01 to D-15) |
| CL-14 | Treat the PRD as a working hypothesis, with evidence gates before each release. | Proposed (D-17) |
| CL-15 | Keep cash handling in R2 as an assumption with its own validation gate. | Proposed (D-18) |
| CL-16 | SQL-first migrations; Drizzle for typed queries only. | Proposed (D-11) |
| CL-17 | Delivery rules for a founder plus AI agents team, and where specialist review is advised. | Proposed (D-20) |
