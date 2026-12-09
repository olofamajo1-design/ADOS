---
trigger: model_decision
description: Read when handling authentication, permissions, personal data, location data, payments or AI calls.
---
# Security and privacy

- Roles and permissions follow the matrix in `docs/03-product-requirements/permission-matrix.md`; deny by default.
- Separation of duties (PRD D-15, BR-30, BR-34): above the tenant threshold, one person cannot do all of create an order, verify its payment and approve its dispatch. The person who records a payment cannot verify it.
- Messaging: SMS for login codes and notifications in R1 and R2. No WhatsApp Business API before R3 (D-25).
- Approvers (owner, finance) need MFA.
- Location is captured only at defined events (dispatch, receipt, visit), disclosed to staff, visible only to authorised roles.
- Nigeria Data Protection Act (NDPA): collect the minimum personal data, record the lawful basis, support export and deletion requests.
- There is no AI in the MVP (D-05). If AI is added later: AI calls go through one internal service; never send another tenant's data; log prompts and outputs; core flows must work with AI disabled.
