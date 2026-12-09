# Release plan

The plain-language overview. The story-by-story list and the exact test conditions live only in the PRD (§5.1 and §18), so they can't drift apart. Updated 9 December 2026. Pending founder sign-off.

Built by the founder plus AI agents: small steps, one change per pull request. Each release (or half-release) can be used on its own.

| Release | What a customer can do | How we know it is done |
|---|---|---|
| **R1 Foundation** | Set up the business: locations, products, users, roles, bank accounts. | One business can never see another's data. Every change is recorded. Login by SMS code works. |
| **R2a Money** | Capture orders from any channel, check credit, record bank transfers (and cash, if confirmed), verify and match payments, see each retailer's balance and statement. | A real business matches a week of payments with no lost data. The 2,000-bag test passes for the order and payment steps. |
| **R2c Gateway** | Pay through a payment gateway, so payments match automatically. Added right after R2a. | Provider chosen after a pricing and rules check, and a legal check done. Stories are written after that. Manual verification stays for other payments. |
| **R2b Stock** | Raise purchase orders, receive from suppliers, transfer stock, count, track batches and expiry. | The 2,000-bag test passes for the purchase and short-receipt steps. |
| **R3a Dispatch and receipt** | Dispatch with a QR waybill, get an independent receipt, handle differences as approved cases, let retailers confirm delivery by link. | The 2,000-bag test passes end to end, including the approved correction. A dispatcher can never confirm their own delivery. |
| **R3b Field and retailers** | Full retailer portal, field visits and tasks, expenses, claims, reminders, WhatsApp ordering. | The whole portal works on three cheap phones. Offline visits sync reliably. |
| **R4 Manage** | Owner dashboard, daily summary (a template, no AI), reports and exports, compliance registry, subscriptions. (Asset register and Hausa come after the pilot.) | Security review passed, restore test passed, ready for the 3 to 5 business pilot. |

## Before each release starts (evidence check)

| Before | What must exist |
|---|---|
| R1 | Your sign-off on the decisions and the technology choice. |
| R2a cash | Interviews that show how cash is really collected and banked. |
| R2 | Three competitor tools tested. Sample real orders and payments from the BO-001 business. |
| R3 | Interviews with field officers, storekeepers and retailers. Messaging provider chosen. |
| R4 | More owner interviews on willingness to pay. Prices decided. |

During R2a, new supplier receipts are entered as owner-approved stock adjustments, until R2b adds proper receipts.
