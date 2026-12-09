---
name: pr-review
description: Use when reviewing an ADOS pull request before a human approves it.
---
Check, and report each as pass/fail with file:line:
1. Every acceptance criterion in the linked issue is met and tested.
2. No ledger invariant (INV-01 to INV-10) is broken; touched invariants have tests.
3. Tenant isolation: new tables have tenant_id and RLS.
4. Glossary terms used correctly; UI strings translatable.
5. No secrets, no unapproved dependencies, no scope beyond the issue.
6. Traceability and docs updated.
