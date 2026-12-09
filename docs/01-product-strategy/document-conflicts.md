# Document conflicts

Problems found between ADOS documents on 8 December 2026. Updated 9 December 2026. 20 found: 3 still open, 3 waiting for confirmation, 14 handled.

## Still open (need you or a code change)

| ID | Problem | What is needed |
|---|---|---|
| C-06 | The Neon workflow copies each preview database from `dev`, then re-applies every migration file. That fails once `dev` has any migration. | A code fix (a table that tracks applied migrations) before the first pull request. |
| C-18 | A Word copy of the PRD must match `PRD.md`. | After the PRD is approved, regenerate it from v1.4. (The v1.2 Word file is in `docs/03-product-requirements/archive/`.) |
| C-20 | The permission matrix and data model were stubs, so R1 couldn't be built. | **Drafted 9 Dec 2026**, awaiting your review (permission-matrix.md, data-model.md). Closes when you approve them. |

## Handled, waiting for your confirmation ([Proposed] in the PRD)

| ID | Problem | Fix written |
|---|---|---|
| C-08 | Trial plan 30 days, pilot 90 days. | 90-day plan, adjustable. |
| C-09 | Compliance registry only in higher plans, against the "all controls in every plan" rule. | Registry in every plan. |
| C-16 | Session length "12 h inactivity" vs "12 h". | 12 hours after sign-in. |

## Fixed

| ID | Problem | Fix |
|---|---|---|
| C-01 | Virtual accounts (v2, seed) vs cash and transfer (PRD). | PRD wins. Banner on v2. Seed fixed. (Gateway now planned as slice R2c, D-09.) |
| C-02 | Four different separation-of-duties rules. | One rule, signed off as D-15. |
| C-03 | WhatsApp needed in R1 and R2 for messages. | SMS plus staff-sent links; API from R3 (D-25). |
| C-04 | PRD adopts the stack but ADR-0003 was "Proposed". | ADR-0003 Accepted (D-11, 9 Dec 2026). |
| C-05 | Drizzle can't express row-level security, triggers or revokes. | SQL-first migrations, signed off in D-11. |
| C-07 | Branch protection needs 1 approval, but an author can't approve their own PR. | Team of two, public repository (D-26): each person approves the other's pull requests. Branch protection is available on a public repo on the Free plan. |
| C-10 | HANDOVER.md out of date. | Updated and trimmed. |
| C-11 | Stale HANDOVER.md outside the repo. | Moved to `ADOS_PRODUCT/_archive/`. |
| C-12 | Release tags differ from module releases. | Story-level map in PRD §5.1. |
| C-13 | WhatsApp ordering R2 vs R3. | PRD wins; scenario step 3 reworded. |
| C-14 | Match time starts at different events. | PRD wins; new metric M-02b. |
| C-15 | Glossary missing and wrong terms. | Glossary extended. |
| C-17 | INV-02 wording differs. | Rules file uses the PRD wording. |
| C-19 | Test step 6 needs R3 dispatch but was an R2 gate. | Step 6 has an R2 form and an R3 form. |
