# Permission and separation-of-duties matrix (D4)

**Status:** draft for review, 9 December 2026. Derived from PRD v1.4 §4.3, §7 (BR-30 to BR-34, BR-71) and the stories cited per row. Rows marked **[Derived]** are not in PRD §4.3 and come from a story; they need confirmation.

**Rule 0: deny by default.** If an action is not allowed here, it is denied. A user may hold several roles; the rules in §3 still apply per transaction.

**Legend:** ✔ allowed · **A** allowed with an approval, or only within the role's limit (§2) · ✖ denied · **2FA** the user must enter an authenticator code at that moment (BR-33, US-FM15-003).

Columns are the six tenant roles. The platform admin (AgroSphere staff) is not a tenant role and is covered in §5.

## 1. Matrix

| # | Action | Owner | Ops mgr | Inv & log | Sales & fin | Field | Retailer | Release | Notes |
|---|---|---|---|---|---|---|---|---|---|
| **Administration and setup** | | | | | | | | | |
| 1 | Manage users and roles | ✔ | A | ✖ | ✖ | ✖ | ✖ | R1 | 2FA. Ops mgr can only invite roles the owner permits (US-FM15-004). |
| 2 | Deactivate a user **[Derived]** | ✔ | ✖ | ✖ | ✖ | ✖ | ✖ | R1 | Sessions end within 1 minute. |
| 3 | Set approval limits **[Derived]** | ✔ | ✖ | ✖ | ✖ | ✖ | ✖ | R1 | 2FA (US-FM15-005). |
| 4 | Change tenant settings and limits | ✔ | ✖ | ✖ | ✖ | ✖ | ✖ | R1 | Every change audited (US-FM01-006). |
| 5 | Manage business bank accounts **[Derived]** | ✔ | ✖ | ✖ | ✖ | ✖ | ✖ | R1 | 2FA. Owner only (US-FM07-001). |
| 6 | View the audit log **[Derived]** | ✔ | ✖ | ✖ | ✖ | ✖ | ✖ | R1 | Nobody can edit or delete entries (US-FM15-006). |
| 7 | Grant AgroSphere support access **[Derived]** | ✔ | ✖ | ✖ | ✖ | ✖ | ✖ | R1 | Time-limited, read only, logged (US-FM15-008). |
| 8 | Manage locations **[Derived]** | ✔ | ✖ | ✖ | ✖ | ✖ | ✖ | R1 | US-FM01-001. |
| 9 | Edit products and price lists | ✔ | ✔ | ✖ | A | ✖ | ✖ | R1 | Sales & fin proposes, owner or ops mgr approves. Price changes take effect from a date. |
| 10 | Manage suppliers **[Derived]** | ✔ | ✔ | ✖ | A | ✖ | ✖ | R1 | US-FM01-004. |
| 11 | Import and approve opening balances **[Derived]** | ✔ | A | ✖ | ✖ | ✖ | ✖ | R1 | Ops mgr prepares, owner approves with 2FA (US-FM01-005). |
| **Procurement** | | | | | | | | | |
| 12 | Create purchase order | ✔ | ✔ | ✖ | ✔ | ✖ | ✖ | R2b | |
| 13 | Approve purchase order | ✔ | A | ✖ | ✖ | ✖ | ✖ | R2b | Ops mgr up to limit; self-approval blocked (BR-31). |
| 14 | Record goods received (supplier) | ✖ | ✔ | ✔ | ✖ | ✖ | ✖ | R2b | Owner is deliberately excluded. |
| **Inventory** | | | | | | | | | |
| 15 | Record physical count | ✖ | ✔ | ✔ | ✖ | ✔ | ✖ | R2b | Field: retailer stock only. A count never changes the ledger (INV-03). |
| 16 | Move stock to quarantine **[Derived]** | ✔ | ✔ | ✔ | ✖ | ✖ | ✖ | R2b | Reason and photo required (US-FM03-006). |
| 17 | Release stock from quarantine **[Derived]** | ✔ | A | ✖ | ✖ | ✖ | ✖ | R2b | Needs approval (US-FM03-006). |
| 18 | Approve adjustment | ✔ | A | ✖ | ✖ | ✖ | ✖ | R3a | 2FA. Ops mgr up to limit. Linked to an approved case (INV-03). |
| **Sales and credit** | | | | | | | | | |
| 19 | Create sales order | ✔ | ✔ | ✖ | ✔ | ✔ | ✔ own | R2a | Retailer: own orders only (BR-71). |
| 20 | Confirm order (credit check) | ✔ | ✔ | ✖ | ✔ | ✖ | ✖ | R2a | INV-06. |
| 21 | Approve credit exception | ✔ | A | ✖ | ✖ | ✖ | ✖ | R2a | 2FA. Ops mgr up to limit (default ₦1,000,000). |
| 22 | Approve retailer activation | ✔ | ✔ | ✖ | ✔ | ✖ | ✖ | R2a | BR-70. |
| **Payments** | | | | | | | | | |
| 23 | Record payment (transfer) | ✔ | ✔ | ✖ | ✔ | ✔ | ✔ own | R2a | Retailer sends proof only; it stays "pending verification". |
| 24 | Receive cash and issue receipt | ✔ | ✖ | ✖ | ✔ cashier | ✔ if collector | ✖ | R2a | Only users flagged collector or cashier (BR-35). **Assumption D-18.** |
| 25 | Verify payment | ✔ | ✖ | ✖ | ✔ | ✖ | ✖ | R2a | The person who recorded it can't verify it (BR-34). |
| 26 | Remit or deposit cash | ✖ | ✔ | ✖ | ✔ | ✔ | ✖ | R2a | **Assumption D-18.** |
| 27 | Confirm cash remittance received | ✔ | ✖ | ✖ | ✔ | ✖ | ✖ | R2a | **Assumption D-18.** |
| 28 | Allocate payment | ✔ | ✖ | ✖ | ✔ | ✖ | ✖ | R2a | INV-05. |
| 29 | Approve refund or payment reversal | ✔ | ✖ | ✖ | ✖ | ✖ | ✖ | R2a | 2FA. Owner only. |
| **Delivery** | | | | | | | | | |
| 30 | Approve dispatch | ✔ | ✔ | ✖ | ✖ | ✖ | ✖ | R3a | BR-30. |
| 31 | Record dispatch | ✖ | ✔ | ✔ | ✖ | ✖ | ✖ | R3a | |
| 32 | Confirm receipt | ✖ | ✔ inbound | ✔ inbound | ✖ | ✔ rep-confirmed | ✔ own | R3a | The dispatcher of a consignment can't confirm it (INV-04). |
| **Cases and oversight** | | | | | | | | | |
| 33 | Open discrepancy case | ✔ | ✔ | ✔ | ✔ | ✔ | ✔ complaint | R2a | Retailer files a complaint, which becomes a case. |
| 34 | Approve retailer-facing credit note **[Derived]** | ✔ | A | ✖ | ✖ | ✖ | ✖ | R3a | Only from an approved case or return (US-FM05-006). |
| 35 | View staff location evidence | ✔ | ✔ | ✖ | ✖ | own only | ✖ | R3b | BR-60. |
| 36 | View all reports | ✔ | ✔ | own area | own area | own | own statement | R2a | "Own area" = their locations or retailers. |

## 2. Approval limits and thresholds (defaults; the owner can change them)

| Item | Default | Source |
|---|---|---|
| Separation-of-duties threshold per order | ₦500,000 | D-15 |
| Ops manager credit-exception limit | ₦1,000,000 | BR-28 |
| Discount above this needs approval | 2% | BR-11 |
| Cash receipt needing a second witness | above ₦1,000,000 | BR-37 |
| Adjustment, purchase order and expense limits per role | set by the owner; nothing is allowed above a limit | BR-32 |
| Credit exception expiry | 72 hours unused | BR-28 |

## 3. Separation-of-duties rules (enforced in the database where possible)

1. **Order, payment, dispatch (D-15, BR-30).** Above the threshold, one person can't do all of: create the order, verify its payment, approve its dispatch.
2. **Recorder can't verify (BR-34).** Above the threshold, the person who recorded a payment can't verify it.
3. **No self-approval (BR-31).** Nobody approves their own exception, adjustment, expense, purchase order or refund.
4. **Dispatcher can't confirm receipt (INV-04).**
5. **Approvers need 2FA (BR-33).** Rows 1, 3, 5, 11, 18, 21, 29 above.
6. **Retailers see only their own data (BR-71).**
7. **Cash over the limit needs a witness, or goes by transfer (BR-37).**

## 4. Open question: very small businesses

If one person (usually the owner) is the only user able to play every role, rules 1 and 2 would block them. PRD US-FM14-003 says such an attempt "should be blocked; logged if attempted".

**Decided (D-27, 9 Dec 2026):** block by default. A tenant with only one eligible person can turn on **single-operator mode**, set by the owner with 2FA. Every transaction done that way is flagged "self-approved", goes to the exception queue for later review, and shows on the owner's day-close summary.

## 5. Platform admin (AgroSphere staff)

Not a tenant role. No access to any tenant's data, except read-only access while the owner has granted support access for a set number of hours (row 7). Every view is logged and visible to the owner. The platform admin can manage tenants and subscriptions (R4) but can't see tenant business records.

## 6. How this becomes code

- Roles and the "A" cells map to permissions checked in the application **and** to database checks for the separation-of-duties rules (see `docs/05-technical-architecture/data-model.md` §7).
- Each row becomes a test: for each role, the allowed and denied outcome. Deny-by-default means a new action with no row is denied.
- A change to this matrix needs a decision-log entry.
