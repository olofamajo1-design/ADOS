# ADOS — Product Definition v2.0 (Draft for founder approval)

> **Superseded in part (9 Dec 2026).** The PRD (v1.3, `docs/03-product-requirements/PRD.md`) is the source of truth for the MVP. Where this document differs, the PRD wins: **payments** are cash and bank transfer in the MVP (virtual accounts are a later phase; CL-05 is deferred), **WhatsApp** is SMS and share links until R3 (D-25), **releases** are R1, R2a, R2b, R3a, R3b, R4, and **separation of duties** uses one rule (D-15). See `docs/01-product-strategy/document-conflicts.md`.

**Agro Distribution Operating System · AgroSphere Tech**
**Version:** 2.0-draft · **Date:** 8 December 2026 · **Status:** Proposed. Nothing here replaces Idea Card ADOS-IC-001 V1.0 until the founder approves the change log in Section 1.
**Built from:** 01_ADOS_Master_Handover.md, 02_original_concept.txt, 03_original_business_value.docx, and competitor research done on 8 December 2026 (sources in Section 20).
**Who it is for:** the founder, and the agents that will build ADOS (Claude, Antigravity). Each section is written so it can later become its own file in the GitHub repo.

---

## How to read this document

- **[V1]** = carried over unchanged from the approved Idea Card V1.0.
- **[NEW]** = a proposed addition. Each one cites a competitor or source, or says it comes from product judgement.
- **[CHANGE]** = a proposed change to V1.0. Each one is listed in the change log and needs founder approval.
- **[ASSUMED]** / **[EVIDENCE: E0xx]** = how well a requirement is backed. Discovery so far is 3 answers from 1 interview, so almost everything is still ASSUMED.

---

## 1. Change log (needs founder approval)

| ID | Change | Why | Status |
|---|---|---|---|
| CL-01 | Restructure the handover into topic sections with one ID scheme (Section 4). | Agents and reviewers need one place per topic and stable IDs. | Proposed |
| CL-02 | Rename the strategic areas from P01–P12 to **SA01–SA12**. | "P01" is also used for interview participants. | Proposed |
| CL-03 | Add a glossary with exact definitions (Section 3). | Terms like "verified", "available to sell" and "active retailer" are used but never defined. | Proposed |
| CL-04 | Sharpen positioning to **"every bag and every naira matched and verified"** (Section 6). | Competitors already offer generic inventory, sales and credit features. | Proposed |
| CL-05 | Add per-retailer **payment collection accounts** (virtual bank accounts) to FM06/FM07. | This directly answers the only evidenced pain (E011, E015) and is a proven pattern in Nigeria. | Proposed |
| CL-06 | Add a **WhatsApp order and statement channel** to FM05/FM10. | Orders already arrive on WhatsApp (E010). BeatRoute ships WhatsApp ordering. | Proposed |
| CL-07 | Add a **regulatory registry** (supplier certificates and dealer sales permits, with expiry alerts) to FM11. | The Fertilizer Quality Control Act 2019 licensing regime. | Proposed |
| CL-08 | Add **claims with photo proof** for damaged or short goods to the discrepancy flow. | BeatRoute and Gofrugal pattern. Fits ADOS's evidence-led control. | Proposed |
| CL-09 | Add an **owner daily summary** on WhatsApp and email to FM13. | Afiari ships a daily WhatsApp summary. Low cost, high owner value. | Proposed |
| CL-10 | Split the full MVP into **4 releases (R1–R4)** without changing its scope (Section 11). | Scope creep (R09) and failure to show value (R56) are both scored 25. | Proposed |
| CL-11 | Cut about 60 metrics to **8 MVP metrics**, each tied to an app event (Section 15). | A metric with no tracked event can't be measured. | Proposed |
| CL-12 | Add a **paid assisted onboarding** fee and a payments revenue line to the business model (Section 17). | Afiari charges a one-off onboarding fee and uses field agents. | Proposed |
| CL-13 | Resolve the open contradictions as recommended in Section 10. | They block the PRD and the database design. | Proposed |

---

## 2. One-page summary

**What ADOS is.** Web and mobile software that lets owners of agro-input distribution businesses in Northern Nigeria see and control their stock, orders, deliveries, credit, payments, staff and assets in one place. Every movement of goods and money is matched and independently confirmed. [V1, sharpened]

**Who pays.** The owner or MD of a small, medium or large agro-dealer or wholesaler, starting with new and fast-growing businesses. [V1]

**The core problem in one sentence.** Owners can't trust their own numbers. Orders arrive on WhatsApp, calls and texts. Payments land in the bank without a clear order attached. Stock is split across warehouse, transit, credit, paid-not-delivered and delivered. And nobody independently confirms what was actually received. [EVIDENCE: E009–E022; the rest is founder observation]

**What makes ADOS different.** Competitors (Section 5) cover inventory, sales-force apps, retail POS and payments *separately*. None of them combines all four of these:
1. **Three-way matching**: order ↔ payment ↔ goods delivered.
2. **Independent confirmation** of receipt by someone other than the sender.
3. **Controlled discrepancy cases** that never silently change the books.
4. **Agro-specific needs**: batches and expiry, seasonal credit, Fertilizer Act permits, Hausa, and very poor connectivity.

**MVP shape.** The full approved MVP (12 Must modules, 6 dashboards), delivered in 4 releases. The first release a customer can use is **R2 "Match"**: orders, payments, stock and the customer ledger.

**AI stance.** AI-enabled, not AI-dependent. In the MVP, AI only *suggests* payment matches and writes the daily summary. A person confirms every financial and stock change. [V1]

---

## 3. Glossary (one exact definition per term)

| Term | Definition |
|---|---|
| **Tenant** | One customer business (one subscription). Its data is fully isolated from other tenants. |
| **Location** | A warehouse, collection centre, branch or shop owned by a tenant. |
| **Retailer** | A customer business that buys from the tenant. It may also log in to the retailer portal. |
| **Order** | A retailer's request for products, captured from any channel. It has a unique reference (`ORD-…`). |
| **Payment** | Money received, recorded once with its bank or channel reference (`PAY-…`). Its status is *pending verification*, *verified* or *rejected*. |
| **Unallocated payment** | A verified payment, or the part of one, that is not yet linked to any order or invoice. |
| **Allocation** | A link that assigns an amount of one verified payment to one order or invoice. Many-to-many is allowed. Allocations are reversed, never edited. |
| **Payment terms** | The agreed condition of sale: prepaid, pay on delivery, or credit with N days. |
| **Settlement status** | What has actually happened: unpaid, part-paid, paid, overpaid. This is separate from payment terms. |
| **Credit limit** | The maximum outstanding balance a retailer may hold. Going above it needs a recorded exception approval. |
| **Stock on hand (ledger)** | The quantity the system records at a location, from posted movements. |
| **Physical count** | The quantity counted by a person at a given time. It does not change the ledger by itself. |
| **Stock in transit** | Quantity dispatched and not yet confirmed as received. |
| **Reserved stock** | Stock on hand committed to orders. It is *paid-reserved* if the order is paid, otherwise *order-reserved*. |
| **Available to sell** | Stock on hand minus reserved stock minus quarantined stock (damaged, expired or under investigation). |
| **Consignment** | One dispatch of goods from a source to a destination, with a reference (`CON-…`), quantities, vehicle and driver. |
| **Independent receipt** | Confirmation of the quantity received, recorded by a person at the destination who did not dispatch it. |
| **Discrepancy case** | A case (`DSC-…`) opened when two records disagree. Examples: dispatched vs. received, ledger vs. count, payment claimed vs. payment seen. It moves through: open → evidence → investigation → decision → resolved or closed. |
| **Adjustment** | A ledger entry that corrects stock or money. It must be linked to an approved case or approval, and it records who approved it. |
| **Verified transaction** | A completed transaction where every required confirmation is present: payment verified, receipt confirmed independently, and approvals recorded. |
| **Active retailer** | A retailer with at least one verified order in the last 60 days. The tenant can change the window. |
| **Evidence** | A record supporting a claim: photo, GPS point, document, bank reference or signature. Evidence is a signal, never proof of misconduct by itself. |

---

## 4. ID registry

Every requirement, issue and test uses these prefixes. An agent can then trace pain → module → story → code → test.

| Prefix | Meaning | Example | Source |
|---|---|---|---|
| CP | Founder-identified pain point | CP35 | V1 (CP01–CP88) |
| CP-BO | Pain coded from an owner interview | CP-BO-002 | Discovery |
| E | Evidence item from discovery | E011 | Discovery (next: E023) |
| H | Market hypothesis | H11 | V1 (H01–H15) |
| SA | Strategic area (was P01–P12) | SA05 | CL-02 |
| FM | Functional module | FM06 | V1 (FM01–FM15) |
| WF | Workflow | WF07 | V1 (17 workflows) |
| US | User story (PRD) | US-FM06-004 | New |
| INV | Invariant (a rule that must never break) | INV-03 | New, Section 12 |
| NFR | Non-functional requirement | NFR-PERF-01 | New |
| D | Founder decision | D-04 | New, Section 10 |
| R | Risk | R09 | V1 (R01–R56) |
| M | Metric | M-01 | New, Section 15 |
| CL | Change-log entry | CL-05 | New |

A **trace table** (CP/E → FM → US → GitHub issue → test) will live in `03-product-requirements/traceability.csv`, and it is updated with every PR.

---

## 5. Competitor landscape and what to learn from each

Researched on 8 December 2026 from vendor pages and press. None of these products has been hands-on tested yet; that is still a Stage 2 task.

| Competitor | What it is | Strong ideas worth adopting | Gap ADOS can own |
|---|---|---|---|
| **BeatRoute** (India/Africa, FMCG) | Distributor management and sales-force automation | Orders on desktop, mobile **and WhatsApp**. Automatic trade schemes (Buy X Get Y, slab discounts). **Claims with digital proof** and approval workflow. **Account statements on WhatsApp**. Offline, local-language mobile app. **Order AI** that suggests quantities. Tally integration. | Built for FMCG brands managing *their* distributors, not for the distributor's own internal control. No independent receipt, no agro batch or permit logic. Enterprise pricing. |
| **SokoForce / SokoJumla** (Kenya) | Sales-force automation and retail ordering | Field rep visit tracking and ordering for informal retail. | Sales-side only. No warehouse, consignment or reconciliation control. |
| **Gofrugal** (India) | Retail and distribution ERP with a fertilizer edition | **Batch, lot and expiry tracking**. **Licence-based billing** for regulated inputs. Price by location and customer group. Sales-rep app that **collects payments and issues receipts**. Central price control across branches. Fast/slow-mover alerts. | Not Nigeria-localised (no Naira bank-transfer matching, no Hausa). An ERP that needs heavy setup. |
| **Moniebook** (Moniepoint, Nigeria) | Retail POS, inventory and bookkeeping | **Automatic end-of-day payment reconciliation** tied to Moniepoint terminals. Offline mode. Multi-branch. Staff roles. Strong bank brand and distribution. | Retail-shop focus: no consignments, retailer credit network or independent delivery confirmation. A likely competitor if it moves up-market, and a possible partner. |
| **Kasuwa 360** (Nigeria) | Simple app for local vendors | Very simple catalogue, stock, sales and **debt tracking**. Free with in-app purchases. Shows how low the price bar is for small traders. | Single-shop tool. No multi-warehouse, roles or verification. |
| **Afiari** (Nigeria) | POS and back office for informal retailers, plus data for FMCG makers | **Daily WhatsApp summary** of revenue, profit and sales. **Field agents do onboarding and stock-taking** for a one-off fee (₦40k). **Market-intelligence product sold to manufacturers.** ₦60k/year subscription. | Retail-side. Not built for agro distribution or credit control. |
| **Monnify / Paystack** (Nigeria, payment rails) | Virtual bank accounts and payment confirmation | **Reserved virtual accounts** give each payer their own account number, so incoming transfers are identified and **reconciled automatically**, with real-time notifications. | These are building blocks, not competitors. ADOS should integrate them. |
| **Generic ERP and accounting** (Odoo, Zoho, QuickBooks, Sage, Tally) | General business software | Mature accounting, exports, integrations. | Generic: no independent receipt, agro credit seasons or discrepancy-case control. Costly to configure. ADOS should *export* to them, not replace them. |
| **Manual tools** (WhatsApp, Excel, paper) | The real incumbent | Free, familiar, works on any phone. | No matching, no audit trail, no single view. ADOS must be *as easy as WhatsApp* for clerks and retailers. |

V1 also named AgroFlow, AFAP IMS, 1Channel, MartPoint Enterprise, FarmEx Vendors, Nanocodes, OutletIQ and Stockwaka. They were not re-checked today; they stay on the Stage 2 hands-on testing list.

**The three strongest lessons:**
1. **Meet users in WhatsApp** (BeatRoute, Afiari). Don't ask retailers to change channel on day one.
2. **Let the bank rail do the matching** (Monnify, Moniebook). A virtual account per retailer removes most of the "who paid for what" problem before any AI is needed.
3. **Sell onboarding as a service** (Afiari). Data migration and the first stock-take are where adoption is won or lost.

---

## 6. Positioning [CHANGE CL-04]

- **Category:** Agro-distribution control software.
- **For** owners of agro-input distribution businesses in Northern Nigeria
- **who** can't trust their stock, payment and delivery numbers once they delegate to staff,
- **ADOS is** the control system that **matches every bag and every naira**: each order to its payment, each dispatch to an independent receipt, and each difference to a controlled case.
- **Unlike** sales-force apps (BeatRoute, SokoForce), retail POS tools (Moniebook, Kasuwa 360, Afiari) or generic ERPs,
- **ADOS** is built around the distributor's own internal control, works in WhatsApp and Hausa on weak networks, and understands batches, seasonal credit and fertilizer permits.

Taglines stay as approved: *"Your Entire Business. One Connected Ecosystem."* and *"Your Business. Your Visibility. Your Control."* [V1]
Proposed product line: **"Every bag. Every naira. Verified."** [NEW]

---

## 7. Product principles (rules every feature must follow)

1. **Nothing changes silently.** Posted records are never edited or deleted, only reversed or adjusted with an approval. [V1]
2. **The sender never confirms their own delivery.** Receipt is confirmed by someone independent of dispatch. [V1]
3. **Evidence is a signal, not a verdict.** Alerts and anomalies open cases; they never accuse anyone or change the books. [V1]
4. **People approve money and stock.** No automatic credit approval, stock adjustment, payment or accusation by software or AI. [V1]
5. **It works on a bad day.** Core flows work on a cheap Android phone, on 2G/3G, and during an AI or GPS outage. [V1]
6. **Meet people where they are.** WhatsApp, English and Hausa, and paper-receipt photos are all first-class inputs. [NEW]
7. **Show freshness.** Every number shows when it was last updated and whether it is verified, pending or disputed. [V1, made explicit]
8. **Proportionate monitoring.** Staff location is collected only for defined work events, disclosed to staff, and visible only to authorised roles. [V1]

---

## 8. Users, roles and dashboards [V1, with jobs added]

| Role | Job to be done | Top 3 screens |
|---|---|---|
| **Owner / MD** (buyer) | "Tell me where my stock and money are, and what needs my decision today." | Control tower, approvals inbox, exceptions |
| **Operations manager** | "Keep orders, stock and people moving, and catch problems early." | Exception queue, tasks, procurement |
| **Inventory and logistics** | "Receive, store, dispatch and confirm goods without disputes." | Receipts, dispatch and consignments, stock counts |
| **Sales and finance** | "Capture every order, match every payment, keep credit safe." | Order inbox, payment matching, retailer ledger |
| **Marketer / field officer** | "Visit retailers, take orders, collect evidence, report the market." | Today's route, retailer card, quick order |
| **Retailer** (external) | "Order easily, see what I owe, and confirm what I received." | Catalogue and order, statement, confirm delivery |
| **Platform admin** (AgroSphere, not a dashboard role) | Run the service safely. | Tenants, subscriptions, support access (logged) |

**Separation of duties (minimum):** no single person can (a) create an order, (b) verify the payment and (c) dispatch the goods for the same transaction above the tenant's threshold. Every exception approval is recorded with its approver. Full matrix in D4.

---

## 9. Modules — MVP class, release and competitor-inspired additions

MVP class from V1: **Must** = FM01–08, FM10, FM13–15. **Should** = FM09, FM11. **Could** = FM12.

| Module | MVP / Release | Core (V1) | Additions [NEW] (source) |
|---|---|---|---|
| **FM01 Business management** | Must · R1 | Tenant, locations, products, units, users, roles | Product master with **pack size and unit conversion** (bags ↔ MT); price lists by location and customer group (Gofrugal) |
| **FM02 Procurement** | Must · R2 | Purchase orders, supplier receipts, landed cost | Supplier **registration certificate** stored and checked at PO time (Fertilizer Act; links to FM11) |
| **FM03 Inventory and warehouse** | Must · R2 | Stock ledger per location, transfers, counts, batches and expiry | **Batch/lot and expiry** with first-expiry-first-out suggestions (Gofrugal). **Quarantine status** for damaged, expired or disputed stock. **Available-to-sell** shown everywhere. Fast/slow-mover alerts (Gofrugal) |
| **FM04 Logistics and consignment** | Must · R3 | Dispatch, transit, independent receipt, direct supplier-to-retailer route | **QR code on each waybill** scanned at receipt. Photo of goods at loading and arrival. Smartphone GPS at dispatch and receipt events only (no background tracking in the MVP — see D-03) |
| **FM05 Sales and orders** | Must · R2 | Order capture, reservation, invoicing | **Order inbox from any channel**, each order tagged by source (WhatsApp, call, SMS, walk-in, field rep, portal). **WhatsApp ordering** via the WhatsApp Business Platform (BeatRoute). Trade schemes and slab discounts with approval rules (BeatRoute) |
| **FM06 Credit** | Must · R2 | Credit limits, terms, exceptions, ageing | **Seasonal credit terms** (planting-season limits). Credit check shown at order time with the exception-approval path. Retailer **statement shareable on WhatsApp/PDF** (BeatRoute) |
| **FM07 Finance and reconciliation** | Must · R2 | Payment register, allocation, customer ledger, reconciliation | **Per-retailer virtual collection accounts** (Monnify/Paystack style) that identify the payer automatically. **Unallocated payments queue** with **AI/rule match suggestions** confirmed by a person. **Bank statement import** (CSV) for tenants without virtual accounts. End-of-day reconciliation report (Moniebook) |
| **FM08 Personnel and tasks** | Must · R3 | Tasks, visits, expenses, performance | Field visit with **geotagged photo** and retailer check-in. Expense claims with receipt photo |
| **FM09 Assets** | Should · R4 | Asset register, custody, maintenance | Basic register only in the MVP (resolves the V1 contradiction — see D-02) |
| **FM10 Retailer relationships** | Must · R3 | Retailer onboarding with approval, profiles, portal | **Retailer portal as a light web page with WhatsApp login link** (no app download). Retailer **confirms delivery quantity** and raises complaints. Credit and statement view |
| **FM11 Traceability and compliance** | Should · R4 | Batch/QR traceability | **Regulatory registry**: supplier certificates of registration and the tenant's own agro-dealer sales permit, with expiry alerts (Fertilizer Act 2019) |
| **FM12 Market intelligence** | Could · R4 | Field price and availability observations | Structured price-observation form on the field rep's visit. Later, anonymised and consented insights for manufacturers (Afiari model, see Section 17) |
| **FM13 Reporting and analytics** | Must · R4 (basic in R2) | Dashboards, reports, exports | **Owner daily summary** on WhatsApp and email (Afiari). Excel/PDF export. **Export to accounting** (QuickBooks/Sage/Excel format) rather than building accounting |
| **FM14 Monitoring and verification** | Must · R3 | Rules, exceptions, discrepancy cases | **Claims with photo proof** and approval workflow (BeatRoute). Exception rules library (e.g. "dispatch with no receipt after 48 h", "payment unallocated after 3 days") |
| **FM15 Administration and security** | Must · R1 | Auth, roles, audit log, tenant isolation, subscriptions | Phone-number login with OTP plus optional MFA for owners. **Support access** to a tenant only with owner consent, always logged |

---

## 10. Decisions needed from the founder (resolve the V1 contradictions)

| ID | Question | Recommendation | Why |
|---|---|---|---|
| **D-01** | Which actions work offline? | Offline: order capture, field visits, counts, receipt confirmation with photos (queued and synced later). **Online only:** payment verification, credit exceptions, adjustments, approvals. | V1 says sensitive offline actions wait for central validation. This makes it concrete. |
| **D-02** | Is the asset register Must or Should? | **Should, basic register only in R4** (ID, type, custodian, condition, maintenance date). | V1 lists it as Should but includes it in requirements. |
| **D-03** | Web app (PWA) or native Android for GPS? | **PWA for the MVP**, with GPS taken only at key events (dispatch, receipt, visit). Native Android with background tracking moves to post-MVP. | Background GPS can't run in a PWA. Event GPS covers verification at much lower cost and privacy risk. |
| **D-04** | Hausa scope at launch? | **Full UI in English and Hausa** for the field rep, warehouse and retailer screens. Owner and finance screens in English first, Hausa in R4. | Literacy and adoption risk (R03) is highest on the field and retailer side. |
| **D-05** | Is AI in the MVP? | **Yes, limited to two features**: payment-match suggestions and the owner daily summary text. Both need a person to confirm or are read-only. | Gives AI value without AI risk (R25, R30). |
| **D-06** | Operational ledger vs. official accounting? | **ADOS keeps the operational customer and stock ledger** and exports to accounting software. It is not the statutory book of account. | V1 already leans this way. Doing accounting would add tax, payroll and audit scope. |
| **D-07** | What is in each price tier? | **All verification controls in every tier.** Tiers differ by number of locations, users, retailers, WhatsApp volume and advanced reports. | V1 says core controls are in all tiers but puts reconciliation in Pro. Control is the product, so it shouldn't be paywalled. |
| **D-08** | Who confirms receipt for direct supplier-to-retailer deliveries? | **The retailer**, through the portal or WhatsApp link, with a photo. A field rep can confirm on their behalf with a geotag, flagged as "rep-confirmed". | Keeps the independence rule on the direct route. |
| **D-09** | Payment collection provider? | Shortlist **Monnify and Paystack** virtual accounts. Choose after a pricing and API check in Stage 0. Bank CSV import as a fallback. | Both offer dedicated virtual accounts in Nigeria. |
| **D-10** | Where is the data hosted? | Decide before build: Neon in its nearest EU region, plus an NDPA assessment and customer contract terms for cross-border transfer. Re-check whether an in-Africa option is needed. | As far as known, Neon has no African region. |

---

## 11. MVP release plan (full scope, delivered in 4 releases) [CHANGE CL-10]

| Release | Name | Modules | A customer can… | Gate to move on |
|---|---|---|---|---|
| **R1** | Foundation | FM01, FM15, audit log, Hausa/English framework | Set up the business, locations, products, users and roles | Tenant isolation tests pass. Every write produces an audit log entry. |
| **R2** | Match | FM02, FM03, FM05, FM06, FM07, basic FM13 | Capture orders from any channel, record and match payments, see stock and available-to-sell, run credit and retailer statements | 2,000-bag scenario (Section 13) passes end to end. First pilot user can work for a week. |
| **R3** | Verify | FM04, FM08, FM10, FM14 | Dispatch with QR, get independent receipts, handle discrepancy cases and claims, manage field visits, give retailers the portal | Every consignment ends verified or in a case. No adjustment without approval. |
| **R4** | Manage | FM09 (basic), FM11, FM12 (basic), full FM13, subscriptions | Owner control tower, daily summary, reports and exports, regulatory registry, asset register | All V1 release gates pass (Section 16). Ready for the 3–5 business pilot. |

---

## 12. Invariants (rules the code must never break)

These go into `.agents/rules/ledger.md` and get automated tests.

- **INV-01** A posted stock movement or payment is never updated or deleted. Corrections are new reversing entries.
- **INV-02** Stock on hand at a location = the sum of its posted movements. It is never stored as an editable number.
- **INV-03** A discrepancy case never changes stock, money or a retailer balance by itself. Only an approved adjustment linked to the case does.
- **INV-04** The user who records a dispatch cannot record the receipt of the same consignment.
- **INV-05** The total allocated from a payment never exceeds the verified payment amount.
- **INV-06** An order above the retailer's available credit can't be confirmed without a recorded exception approval by an authorised role.
- **INV-07** Available to sell is never negative. A sale or reservation that would make it negative is blocked.
- **INV-08** Every row of tenant data carries a tenant ID, and every query is limited to the caller's tenant (Postgres row-level security).
- **INV-09** Every write records who, when, from which device or channel, and why (when a reason is required).
- **INV-10** AI output is never written to the ledger. It can only create suggestions a person accepts or rejects, and the acceptance is logged.

---

## 13. Core scenario used as the shared test case [V1 UC001, made precise]

This becomes the seed data for demos and the end-to-end test suite. It is hypothetical data, not customer data.

1. A purchase order for 100 MT (2,000 bags) of fertilizer, batch B-001. The supplier dispatches it to Warehouse A.
2. The warehouse receives **1,980 bags**. A discrepancy case DSC-1 is opened automatically for 20 bags. Stock on hand = 1,980.
3. Retailer R-17 orders **400 bags** at ₦35,000/bag (₦14,000,000) by WhatsApp. Its credit limit is checked.
4. R-17 transfers **₦8,400,000** to its virtual account. The payment is identified and verified, then allocated to the order.
5. 400 bags are dispatched on consignment CON-1. R-17 confirms **395 received** with a photo. Case DSC-2 is opened for 5 bags.
6. Warehouse A stock = 1,980 − 400 = **1,580**. Value confirmed delivered = 395 × ₦35,000 = **₦13,825,000**. Disputed = **₦175,000**. Provisional balance on confirmed goods = ₦13,825,000 − ₦8,400,000 = **₦5,425,000**.
7. A manager investigates DSC-2 and approves a resolution. Only then is a linked adjustment posted, and the statement updates.

The test passes only when every number above matches and no step breaks an invariant.

---

## 14. Non-functional requirements (with numbers)

| ID | Requirement |
|---|---|
| NFR-PERF-01 | Routine screens load in ≤3 s at the 90th percentile on a ₦60k-class Android phone over a throttled 3G profile (1.6 Mbps, 300 ms latency). |
| NFR-PERF-02 | The first load of the field and retailer apps is ≤1.5 MB, cached after that. |
| NFR-OFF-01 | Offline actions (D-01) queue locally and sync within 60 s of reconnection. ≥98% sync with no manual fix. |
| NFR-AVAIL-01 | 99.5% monthly availability for core flows. |
| NFR-SEC-01 | Zero cross-tenant data exposure, tested on every release (INV-08). |
| NFR-SEC-02 | OTP login. MFA required for owner and finance roles when approving. Sessions expire after 12 h. |
| NFR-DATA-01 | Point-in-time restore for at least 7 days. A restore is tested monthly. |
| NFR-LANG-01 | Every user-facing string is translatable. Hausa covers 100% of field, warehouse and retailer screens at R3. |
| NFR-AI-01 | Every core flow works with the AI provider switched off. |
| NFR-AUD-01 | The audit log is append-only and kept for 7 years, or longer if the law requires. |

---

## 15. MVP metrics (8, each tied to an event) [CHANGE CL-11]

| ID | Metric | Formula | Event(s) in the app |
|---|---|---|---|
| **M-01 North star** | Verified transaction rate | verified completed transactions ÷ eligible completed × 100 | `order.completed`, `payment.verified`, `receipt.confirmed` |
| M-02 | Payment match time | median time from `payment.received` to `allocation.confirmed` | `payment.received`, `allocation.confirmed` |
| M-03 | Unallocated payments | count and value unallocated for more than 3 days | daily snapshot |
| M-04 | Delivery confirmation rate | consignments with independent receipt ÷ consignments dispatched | `consignment.dispatched`, `receipt.confirmed` |
| M-05 | Open discrepancy value and age | ₦ value and median age of open cases | `case.opened`, `case.resolved` |
| M-06 | Stock accuracy | 1 − abs(ledger − count) ÷ ledger, per count | `count.recorded` |
| M-07 | Weekly active businesses / users | businesses with ≥1 posted transaction in 7 days | any `*.posted` |
| M-08 | Pilot willingness to pay | pilots converting to paid at day 90 | billing |

Every other V1 metric stays in the backlog and is added when its event exists. Baselines are measured in each pilot's first two weeks.

---

## 16. AI plan (concrete)

| Phase | Feature | Guardrail |
|---|---|---|
| MVP (R2) | **Payment-match suggestions**: rules first (amount, account, reference, date), then an LLM to read messy narrations and WhatsApp text. | Suggestion only. A person confirms (INV-10). Accuracy is measured on M-02. |
| MVP (R4) | **Owner daily summary** in English or Hausa, from verified data only. | Read-only. Cites the records behind each line. Shows data freshness. |
| Post-MVP | Order-quantity suggestions for retailers (BeatRoute Order AI pattern) | Needs 1+ season of history. |
| Post-MVP | Anomaly detection on discrepancies and credit behaviour | Opens cases only (INV-03). |
| Post-MVP | Hausa voice notes to orders | Needs evaluation on real recordings. |

The models are reached through a provider API behind one ADOS service, so the provider can be swapped and switched off. No tenant data is used for training. Prompts and outputs are logged for audit.

---

## 17. Business model updates [V1 + CL-12]

| Stream | V1 | Proposed change |
|---|---|---|
| Subscriptions | Basic ₦15k, Pro ₦40k, Enterprise ₦100k+ per month | Keep for testing. Tiers by locations, users, retailers and WhatsApp volume. **All controls in every tier** (D-07). |
| Assisted onboarding | Mentioned | **One-off paid onboarding**: data import, first stock count, training, retailer sign-up. Afiari charges ₦40k for a much simpler retail setup, so price-test ₦100k–₦250k. |
| Payments | Not in V1 | Possible revenue share on virtual-account collections, subject to the provider's terms and the regulator. |
| WhatsApp messaging | Not in V1 | Pass through Meta's per-message cost or include a bundle per tier. Check current Nigeria rates before pricing. |
| Market intelligence | Mentioned | Later, and only with explicit tenant consent and aggregated data (Afiari sells similar data to manufacturers). Never confidential tenant data. |

**Price reference points:** Afiari charges ₦60k/year for retail, and Kasuwa 360 is free with in-app purchases. ADOS's ₦15k/month Basic (₦180k/year) must be justified by measurable control value (M-01, M-05). This is the key question for the willingness-to-pay interviews (H11).

---

## 18. Top risks after these changes

| Risk | Score | What this document does about it |
|---|---|---|
| R09 Scope creep | 25 | Release gates R1–R4. The change log needs founder approval. |
| R56 Failure to show value | 25 | R2 "Match" gives value early. Pilot baselines start in week 1. |
| R01 Willingness to pay | 20 | Pricing questions in discovery. Paid onboarding tests commitment. |
| R02 Employee resistance | 20 | WhatsApp-first, Hausa, assisted onboarding, proportionate monitoring. |
| R12 Workflow misinterpretation | 20 | Shared 2,000-bag scenario and invariants. Finish discovery interviews in parallel. |
| R17 Connectivity | 20 | Offline queue (D-01), small app size, numbers in NFRs. |
| R33/R35 Unauthorised access or transactions | 20 | Row-level security, MFA for approvers, separation of duties, invariants. |
| R43 Low subscription revenue | 20 | Onboarding and payment revenue lines. |
| **NEW R57** Moniebook or another bank-backed tool moves into distribution | — | Differentiate on independent verification and agro workflows. Consider partnering for payment rails. |
| **NEW R58** WhatsApp Business costs rise | — | Pass-through pricing. Portal-link fallback. |

---

## 19. What comes next

1. Founder reviews this draft and approves or edits CL-01 to CL-13 and D-01 to D-10.
2. Discovery continues in parallel: BO-001 question 4 onwards, then the other stakeholder groups, plus hands-on testing of BeatRoute, Moniebook and two Nigerian tools.
3. The approved v2 becomes the base for the next documents: PRD (D3), permission matrix (D4), data model and ledger spec (D5), workflow specs (D6), UX (D7), architecture on Neon (D8), security and NDPA (D9), test strategy (D10), agent rules (D11), backlog (D12), and deployment and pilot plan (D13).

---

## 20. Sources (accessed 8 December 2026)

- BeatRoute distributor management guide: https://beatroute.io/platform/distributor-management-system/distributor-management-software-guide/
- BeatRoute Africa SFA: https://beatroute.io/africa/platform/sfa-software/
- SokoJumla (Kenya): https://citizen.digital/business/kenyan-sales-force-automation-tool-sokojumla-revolutionising-retail-ecosystem-n344021
- Gofrugal fertilizer distribution: https://gofrugal.com/distribution/specialized/fertilizer-distribution-software.html
- Moniebook: https://moniepoint.com/moniebook
- Kasuwa 360 (App Store): https://apps.apple.com/us/app/-/id6741732659
- Afiari feature (TechPoint Africa): https://techpoint.africa/feature/afiari-startup-feature/
- Monnify accept payments: https://monnify.com/products/accept-payments
- Fertilizer dealer registration and sales permits (Nairametrics, 2022): https://nairametrics.com/2022/09/02/fg-issues-registration-certificates-sales-permit-to-fertilizer-dealers-bars-others/
- National Fertilizer Quality Control Act 2019 (FAOLEX): https://faolex.fao.org/docs/pdf/nig217470.pdf
- WhatsApp Business Platform pricing: https://developers.facebook.com/docs/whatsapp/pricing
- Neon regions: https://neon.com/docs/introduction/regions
