# ID registry


Every requirement, issue and test uses these prefixes. An agent can then trace pain → module → story → code → test.

| Prefix | Meaning | Example | Source |
|---|---|---|---|
| CP | Founder-identified pain point | CP35 | V1 (CP01–CP88) |
| CP-BO | Pain coded from an owner interview | CP-BO-002 | Discovery |
| E | Evidence item from discovery | E011 | Discovery (next: E023) |
| H | Market hypothesis | H11 | V1 (H01–H15) |
| SA | Strategic area (was P01–P12) | SA05 | CL-02 |
| FM | Functional module | FM06 | V1 (FM01–FM15) |
| WF | Workflow | WF07 | V1 (17 workflows) |
| US | User story (PRD) | US-FM06-004 | New |
| INV | Invariant (a rule that must never break) | INV-03 | New, Section 12 |
| NFR | Non-functional requirement | NFR-PERF-01 | New |
| D | Founder decision | D-04 | New, Section 10 |
| R | Risk | R09 | V1 (R01–R56) |
| M | Metric | M-01 | New, Section 15 |
| CL | Proposed change to the Idea Card (decision-log Part B) | CL-05 | New |
| BR | Business rule (PRD §7) | BR-34 | PRD |
| RP | Report (PRD §11) | RP09 | PRD |
| OPEN | Open question for the founder (PRD §22) | OPEN-3 | PRD |
| A | Assumption to validate (PRD §21.1) | A7 | PRD |
| C | Document conflict (document-conflicts.md) | C-07 | New, 8 Dec 2026 |
| ADR | Architecture decision record | ADR-0003 | New |

Release slices: R1, R2a, R2b, R3a, R3b, R4 (PRD §5.1). Status tags: **[E]** evidence-backed, **[A]** assumption, **[Proposed]** fix awaiting founder confirmation.

A **trace table** (CP/E → FM → US → GitHub issue → test) will live in `03-product-requirements/traceability.csv`, and it is updated with every PR.

