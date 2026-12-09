# Glossary

Source: product-definition-v2.md §3, extended and corrected by PRD v1.3 (§3, §6, §25). Changes need a decision-log entry.


| Term | Definition |
|---|---|
| **Tenant** | One customer business (one subscription). Its data is fully isolated from other tenants. |
| **Location** | A warehouse, collection centre, branch or shop owned by a tenant. |
| **Retailer** | A customer business that buys from the tenant. It may also log in to the retailer portal. |
| **Order** | A retailer's request for products, captured from any channel. It has a unique reference (`ORD-…`). |
| **Back-order** | A confirmed order for stock that is not yet available to sell, with an expected date. |
| **Payment** | Money received, recorded once with its bank or channel reference (`PAY-…`). Its status follows PRD §6.3: recorded, pending verification, verified, partly or fully allocated, rejected, refunded or reversed. |
| **Payment source** | How a payment arrived: bank transfer or cash in the MVP. A later payment gateway is added as another source without changing the ledger (D-09). |
| **Unallocated payment** | A verified payment, or the part of one, that is not yet linked to any order or invoice. |
| **Allocation** | A link that assigns an amount of one verified payment to one order or invoice. Many-to-many is allowed. Allocations are reversed, never edited. |
| **Collector** | A staff user authorised to receive cash from retailers and issue numbered receipts (BR-35). |
| **Cashier** | A staff user who receives cash at a location, issues receipts, and receives remittances from collectors. |
| **Cash receipt** | A numbered record, sent to the retailer, that a collector or cashier received an amount of cash. It can't be deleted, only reversed with a reason. |
| **Cash-in-hand** | Cash a collector has received and not yet remitted or deposited. Always visible to finance and the owner. |
| **Remittance** | Handing collected cash to the cashier, recorded and confirmed by finance (BR-36). |
| **Deposit** | Paying collected cash into a business bank account, with a photo of the deposit slip. |
| **Payment terms** | The agreed condition of sale: prepaid, pay on delivery, or credit with N days. |
| **Settlement status** | What has actually happened: unpaid, part-paid, paid, overpaid. This is separate from payment terms. |
| **Credit limit** | The maximum outstanding balance a retailer may hold. Going above it needs a recorded exception approval. |
| **Credit exception** | A recorded approval (`CEX`) that lets one order go above the retailer's available credit. It expires after 72 hours if unused (BR-28). |
| **Credit hold** | An automatic block on new credit orders for a retailer with an invoice more than 30 days overdue (BR-29). |
| **Stock on hand (ledger)** | The quantity the system records at a location, from posted movements. |
| **Physical count** | The quantity counted by a person at a given time. It does not change the ledger by itself. |
| **Stock in transit** | Quantity dispatched and not yet confirmed as received. |
| **Reserved stock** | Stock on hand committed to orders. It is *paid-reserved* if the order is paid, otherwise *order-reserved*. |
| **Available to sell** | Stock on hand minus reserved stock minus quarantined stock (damaged, expired or under investigation). |
| **Consignment** | One dispatch of goods from a source to a destination, with a reference (`CON-…`), quantities, vehicle and driver. |
| **Waybill** | The document for a consignment, with a QR code, quantities by product and batch, vehicle and driver (BR-40). |
| **Independent receipt** | Confirmation of the quantity received, recorded by a person at the destination who did not dispatch it. |
| **Rep-confirmed** | A receipt confirmed by a field officer on a retailer's behalf, with a geotagged photo, and flagged as such (D-08). |
| **Discrepancy case** | A case (`DSC-…`) opened when two records disagree. Examples: dispatched vs. received, ledger vs. count, payment claimed vs. payment seen. It moves through: open → evidence → investigation → decision → resolved or closed. |
| **Claim** | A request by a retailer or staff member about damaged, short, expired or poor-quality goods, with photo proof. An approved claim leads to a credit note or a stock adjustment (US-FM14-002). |
| **Adjustment** | A ledger entry that corrects stock or money. It must be linked to an approved case or approval, and it records who approved it. |
| **Verified transaction** | A completed transaction where every required confirmation is present: payment verified, receipt confirmed independently, and approvals recorded. |
| **Active retailer** | A retailer with at least one **confirmed** order in the last 60 days. The tenant can change the window to 30–180 days (D-14). |
| **Evidence** | A record supporting a claim: photo, GPS point, document, bank reference or signature. Evidence is a signal, never proof of misconduct by itself. |
| **Evidence gate** | A check before a release starts: the interviews or tests in PRD §18.3 exist and the founder has confirmed the affected stories still stand. |
