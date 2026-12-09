# Seed data: the 2,000-bag scenario

Hypothetical data, not customer data. Seed scripts in this folder must reproduce every number below, and the end-to-end test suite asserts them. Aligned with PRD v1.3 §18.2 (9 December 2026).

## The scenario

1. A purchase order for 100 MT (2,000 bags) of fertilizer, batch B-001. The supplier dispatches it to Warehouse A. *(tested at R2b)*
2. The warehouse receives **1,980 bags**. A discrepancy case DSC-1 is opened automatically for 20 bags. Stock on hand = 1,980. *(R2b)*
3. Retailer R-17 orders **400 bags** at ₦35,000/bag (₦14,000,000) by WhatsApp message, captured by staff (channel = WhatsApp). Its credit limit is checked. *(R2a)*
4. R-17 transfers **₦8,400,000** to the business bank account, quoting the order reference. The payment is recorded, verified by finance in the bank, and allocated to the order. *(R2a)*
5. 400 bags are dispatched on consignment CON-1. R-17 confirms **395 received** with a photo. Case DSC-2 is opened for 5 bags. *(R3a)*
6. Expected numbers, in two forms (PRD §18.2, C-19):
   - **R2 form** (no dispatch yet): on hand **1,980**; available to sell **1,580** (400 reserved); order balance **₦5,600,000** (₦14,000,000 − ₦8,400,000).
   - **R3 form** (after dispatch and receipt): Warehouse A on hand = 1,980 − 400 = **1,580**. Value confirmed delivered = 395 × ₦35,000 = **₦13,825,000**. Disputed = **₦175,000**. Provisional balance on confirmed goods = ₦13,825,000 − ₦8,400,000 = **₦5,425,000**.
7. A manager investigates DSC-2 and approves a resolution. Only then is a linked adjustment posted, and the statement updates. *(R3a)*

The test passes only when every number above matches and no step breaks an invariant.

## How each slice seeds the data

- **R2a** has no purchase orders yet, so the seed loads an **opening stock of 1,980 bags** of B-001 at Warehouse A as an owner-approved `adjustment_increase` with the reason "opening balance", then runs steps 3 and 4.
- **R2b** runs steps 1 and 2 from an empty warehouse, and must reach the same on-hand figure of 1,980.
- **R3a** runs steps 5 to 7 and asserts the R3 form of step 6.
