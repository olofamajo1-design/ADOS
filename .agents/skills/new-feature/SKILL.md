---
name: new-feature
description: Use when starting work on a GitHub issue for an ADOS user story. Produces a plan, branch, tests and PR that follow ADOS rules.
---
1. Read the issue, its user story ID and acceptance criteria. Read the glossary terms it uses.
2. Check `docs/01-product-strategy/decision-log.md` for related decisions. If anything is unclear or contradicts a document, comment on the issue and stop.
3. Create branch `feat/<US-ID>-<short-name>`.
4. Write a plan in the PR description: files, migrations, tests, invariants touched.
5. Write failing tests for each acceptance criterion and each invariant touched. Then implement.
6. Run the tests against the PR's Neon preview branch (CI does this automatically).
7. Update `docs/03-product-requirements/traceability.csv` and any affected docs.
8. Open the PR using the template. Do not merge; a human approves.
