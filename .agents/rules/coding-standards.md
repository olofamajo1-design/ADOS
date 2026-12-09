---
trigger: always_on
description: General coding standards for ADOS.
---
# Coding standards

- Small PRs (aim < 400 changed lines excluding tests and generated files).
- Write tests first for business rules. Every acceptance criterion maps to at least one test.
- All user-facing text goes through the translation layer (English and Hausa); no hard-coded strings in UI.
- Mobile first: design for a 360 px wide screen and slow networks; keep pages light.
- Log every write to the audit log (INV-09).
- No new third-party dependency without stating why in the PR.
- Never commit secrets, `.env` files or customer data.
