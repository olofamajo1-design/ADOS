# Change log

Proposed changes to Idea Card ADOS-IC-001 V1.0. Only founder-approved rows take effect. **No row has been approved yet** (9 December 2026).

| ID | Change | Why | Status |
|---|---|---|---|
| CL-01 | Restructure the handover into topic sections with one ID scheme (Section 4). | Agents and reviewers need one place per topic and stable IDs. | Proposed |
| CL-02 | Rename the strategic areas from P01–P12 to **SA01–SA12**. | "P01" is also used for interview participants. | Proposed |
| CL-03 | Add a glossary with exact definitions (Section 3). | Terms like "verified", "available to sell" and "active retailer" are used but never defined. | Proposed |
| CL-04 | Sharpen positioning to **"every bag and every naira matched and verified"** (Section 6). | Competitors already offer generic inventory, sales and credit features. | Proposed |
| CL-05 | Add per-retailer **payment collection accounts** (virtual bank accounts) to FM06/FM07. | This directly answers the only evidenced pain (E011, E015) and is a proven pattern in Nigeria. | **Deferred to a later phase.** PRD v1.2 D-09 limits the MVP to cash and bank transfer; the payment-source field keeps the door open. |
| CL-06 | Add a **WhatsApp order and statement channel** to FM05/FM10. | Orders already arrive on WhatsApp (E010). BeatRoute ships WhatsApp ordering. | Proposed, **amended:** staff capture, SMS and share links through R2; WhatsApp Business API from R3 (D-25). |
| CL-07 | Add a **regulatory registry** (supplier certificates and dealer sales permits, with expiry alerts) to FM11. | The Fertilizer Quality Control Act 2019 licensing regime. | Proposed |
| CL-08 | Add **claims with photo proof** for damaged or short goods to the discrepancy flow. | BeatRoute and Gofrugal pattern. Fits ADOS's evidence-led control. | Proposed |
| CL-09 | Add an **owner daily summary** on WhatsApp and email to FM13. | Afiari ships a daily WhatsApp summary. Low cost, high owner value. | Proposed |
| CL-10 | Split the full MVP into **4 releases (R1–R4)** without changing its scope (Section 11). | Scope creep (R09) and failure to show value (R56) are both scored 25. | Proposed, **amended:** R2 splits into R2a Money and R2b Stock; R3 into R3a and R3b (D-22, D-23). |
| CL-11 | Cut about 60 metrics to **8 MVP metrics**, each tied to an app event (Section 15). | A metric with no tracked event can't be measured. | Proposed (M-02b added in PRD v1.3) |
| CL-12 | Add a **paid assisted onboarding** fee and a payments revenue line to the business model (Section 17). | Afiari charges a one-off onboarding fee and uses field agents. | Proposed |
| CL-13 | Resolve the open contradictions as recommended in Section 10. | They block the PRD and the database design. | Proposed (now D-01 to D-15) |
| CL-14 | Treat the PRD as a **working hypothesis** with evidence gates before each release (PRD §2.4, §18.3). | Discovery is 1 interview and 3 of 12 questions. | Proposed (founder answered, D-17) |
| CL-15 | Keep **cash handling** in R2 as an assumption with its own validation gate (BR-35 to BR-37). | Not yet supported by interview evidence. | Proposed (founder answered, D-18) |
| CL-16 | Use **SQL-first migrations**; Drizzle for typed queries only (D-11, ADR-0003). | Row-level security, triggers and revokes can't be expressed in an ORM schema. | Proposed |
| CL-17 | Add delivery rules for a **founder plus AI agents** team, and list where specialist review is advised (PRD §24). | Capacity risk R61. | Proposed (founder answered, D-20) |
