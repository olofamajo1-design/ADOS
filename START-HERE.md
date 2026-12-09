# ADOS: start here

Last updated 9 December 2026. This is the only page you need to know where things stand. Everything else in the folder is detail for the agents.

## What ADOS is
Software for agro-input distributors in Northern Nigeria. It matches every order to a payment, and every delivery to a receipt from someone other than the sender. Nothing about money or stock changes without a person's approval.

## What you have decided (all 25 signed off on 9 December)
1. All three problems matter equally: money matching, control over staff, and verified deliveries.
2. The plan is a working guess. We build the first release while interviews continue, and re-check before each later release.
3. Cash handling stays, but we confirm it in interviews before building it.
4. The first pilot customer is the business you are interviewing (ADOS-BO-001).
5. You are a team of two, working with AI agents, so every step is kept small. (The second person's role is still to be decided.)
6. Staff location checks stay, but only at key moments, and staff are told.
7. Retailers get the full portal, built in two parts.
8. The money side (orders, payments, credit) is built before the stock side.
9. We test three competitor apps hands-on.
10. WhatsApp: staff log orders by hand and share links. SMS for codes. The official WhatsApp service comes later.
11. **Changed from the plan:** the asset register is **out of the MVP**. The app is **English only** for now. There is **no AI** in the MVP. A **payment gateway** is added as its own slice right after the first money release.
12. **Accepted as proposed:** works offline for field tasks, web app (not native Android), accounting export only, all controls in every plan, the retailer confirms direct deliveries, Naira only, 60-day active retailer, ₦500,000 duties limit, phone and SMS-code login, cash and transfer payments first.
13. **Technology accepted:** TypeScript and Next.js, Postgres on Neon, plain SQL database changes. **Data region: London.**
14. **The GitHub repository will be public**, shared with your team member, who approves your pull requests (and you theirs). Interview records and your original source files are kept out of it on purpose.

## Where we are
- The plan is written (PRD v1.4) and your decisions are recorded.
- The permission matrix and the first-release database design are drafted for your review.
- Nothing is built.
- Nothing is on GitHub or Neon yet (deferred on purpose).
- 3 of 12 interview questions answered.

## What happens next, in order
1. **Read the new documents once** (your three questions are answered, see below): who can do what (`docs/03-product-requirements/permission-matrix.md`), the first-release database design (`docs/05-technical-architecture/data-model.md`), the architecture check (`docs/05-technical-architecture/architecture-review.md`) and the UX design (`docs/04-product-design/ux-design-spec.md`). Tell me if anything looks wrong. *Optional review.*
2. **Review the first-release tasks.** 23 issues are drafted in `docs/06-development/r1-issues.md`, in build order, each with its acceptance checks. *Waiting on your approval.* One open question: which SMS provider sends login codes (OPEN-14, needed before issue R1-06). The comparison is in `docs/05-technical-architecture/sms-provider-comparison.md`.
3. **Later, when you are ready: set up GitHub and Neon** (SETUP.md). Skipped for now at your request. Nothing is created without your yes.
4. **Build the first release:** login, roles, products, locations, audit trail.

**Three questions answered on 9 December (now decisions D-27 to D-29)**
- **D-27 (was OPEN-11):** a one-person business may switch on "single-operator mode" (owner's authenticator code). Off by default. Every action is flagged "self-approved" and shown on the day-close summary.
- **D-28 (was OPEN-12):** opening stock and balances are posted as ledger entries in the second release. The first release only builds the import template and checks.
- **D-29 (was OPEN-13):** a delivery is normally proved by the customer's 4-digit code, which works offline. With no code possible: photo + location + a second approver, recorded as an exception.

In parallel, you continue the interview (questions 4 to 12, including how cash is handled), and I prepare a short comparison of the payment gateways (Monnify and Paystack) with the legal questions to ask.

## Which files matter to you
| File | When to open it |
|---|---|
| This page | Always |
| `docs/03-product-requirements/PRD.md` | When you want the full detail of a feature. Section 3.2 lists what your sign-off changed. |
| `docs/01-product-strategy/decision-log.md` | The one list of decisions, and proposed changes to your approved Idea Card |
| `docs/05-technical-architecture/architecture-review.md` | The gaps found in the technical design, and how each is fixed |
| `docs/04-product-design/ux-design-spec.md` | How the screens work: the 2 to 3 step rule, colours, type, components |
| `docs/06-development/release-plan.md` | A plain-language view of what each release delivers |

You can ignore the rest. `document-conflicts.md` lists four open problems. Folders named `archive` hold old versions and are not current.

## If you meet a code in a document
- **D-12** = a decision. **R1 to R4** = release 1 to 4 (set-up, money and stock, deliveries and retailers, owner dashboard). **R2a, R2c, R3b** = a part of a release.
- **C-xx** = a problem found between documents. **CL-xx** = a proposed change. **OPEN-x** = a question for you. **BR-x** = a business rule. **US-xx** = a user story.
- You never need to remember these. Ask me, and I'll say it in plain words.
