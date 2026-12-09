# ADOS — Handover for agents

Updated 9 December 2026. **Current status, decisions and next steps for the founder are in [START-HERE.md](START-HERE.md).** This file is the working plan for agents. Rules for all agents are in [AGENTS.md](AGENTS.md); setup steps are in [SETUP.md](SETUP.md).

## Source of truth
- **What to build:** `docs/03-product-requirements/PRD.md` (v1.4, draft; decisions signed off 9 Dec 2026). **PRD §3.2 wins** over any story that disagrees: assets out of the MVP, English only, no AI, payment gateway as slice R2c. A working hypothesis (D-17): R1 is stable; later releases are re-checked at evidence gates (PRD §18.3).
- **Decisions and proposed changes:** `docs/01-product-strategy/decision-log.md`. D-01 to D-25 are signed off; the CL- changes (Part B) are still proposed.
- **Open problems between documents:** `docs/01-product-strategy/document-conflicts.md`.
- **Background only:** `docs/01-product-strategy/product-definition-v2.md` (superseded by the PRD where they differ) and the original files in `docs/01-product-strategy/source/` (read-only).
- Old versions are in `archive/` folders. Do not read them as current.

## Who does what
Claude writes and challenges documents and reviews pull requests. Antigravity agents implement GitHub issues. GitHub holds docs, code, issues and CI. Neon provides Postgres (region London) with `main` (prod), `staging`, `dev` and `preview/pr-<n>` branches. The founder approves every GitHub or Neon setup action. The team is two people plus AI agents (D-20, second person's role not yet decided): an author never approves their own pull request, so the other person does (proposed, C-07). Keep each step small.

## The plan

**Stage 0 — Setup** (SETUP.md). Not started, and **deferred by the founder** until the documents and R1 issues are ready. Needs the founder's approval for each GitHub and Neon action. The repository will be public (D-26): run the pre-publication check in SETUP.md §1 first. Interview records and source files are git-ignored. Pull requests are approved by the other team member. ADR-0003 (stack) and ADR-0004 (London) are accepted.

**Stage 1 — Documents** (each needs founder approval before dependants start):

| # | Document | File | Status |
|---|---|---|---|
| D1 | Glossary and ID registry | `docs/03-product-requirements/glossary.md`, `id-registry.md` | Updated |
| D2 | Decision log | `docs/01-product-strategy/decision-log.md` | D-01 to D-25 signed off |
| D3 | PRD | `docs/03-product-requirements/PRD.md` | Done (v1.4), awaiting approval |
| D4 | Permission and separation-of-duties matrix | `docs/03-product-requirements/permission-matrix.md` | **Drafted 9 Dec**, awaiting founder review |
| D5 | Data model, ledger and status flows | `docs/05-technical-architecture/data-model.md` | **R1 part drafted 9 Dec**, ledger designed ahead; awaiting review. R2 and later parts are added per release. |
| D6 | 17 workflow specs incl. exceptions | `docs/03-product-requirements/workflows/` | To do |
| D7 | UX: navigation, screens per dashboard, wireframes (English) | `docs/04-product-design/` | To do |
| D8 | Technical architecture | `docs/05-technical-architecture/` | To do |
| D9 | Security and NDPA plan | `docs/05-technical-architecture/security.md` | To do |
| D10 | Test strategy and release gates | `docs/06-development/test-strategy.md` | To do |
| D11 | Agent rules | `AGENTS.md`, `.agents/` | Drafted |
| D12 | Backlog as GitHub issues in milestones R1–R4 | GitHub Issues | To do |
| D13 | Deployment, operations and pilot plan | `docs/07-pilot-and-commercial/` | To do |

**Stage 2 — Build**, one issue at a time: the agent runs the `new-feature` skill → plan, tests, code on a branch → PR → CI creates the Neon preview branch, migrates and tests → Claude runs `pr-review` → founder approves and merges. Release order and gates: `docs/06-development/release-plan.md`; story-level map: PRD §5.1.

**Stage 3 — Test:** invariant tests (INV-01 to INV-10), tenant-isolation tests, end-to-end tests using the 2,000-bag scenario (`db/seed/README.md`), low-bandwidth and mobile checks, a security review, acceptance testing with the BO-001 business.

**Stage 4 — Ship:** `staging` → release gates → `main`. Monitoring, restore tests, runbooks.

**Stage 5 — Pilot:** 3–5 businesses for about 90 days (the first is BO-001), baselines in the first 2 weeks, metrics M-01 to M-08.

## Starter prompt for Claude in Antigravity

Paste this into a new Antigravity conversation with Claude, with this repo open:

> You are working on ADOS. Read START-HERE.md, HANDOVER.md, AGENTS.md, docs/03-product-requirements/PRD.md (v1.4, especially §3.2) and docs/01-product-strategy/decision-log.md first. The PRD is the single source of truth. D-01 to D-25 are signed off by the founder; do not re-ask them. ADR-0003 is accepted, but write no application code until the permission matrix, the R1 data model and the R1 issues exist and I approve starting. Do not run git, gh or any Neon tool, and do not change anything on GitHub or Neon, without my explicit approval for that action. Step 1: review the drafted permission matrix (D4) and the R1 data model (D5) with me and settle OPEN-11 and OPEN-12. Step 2: turn the R1 stories into GitHub issue text for my review. Step 3 (later, when I ask): prepare the GitHub and Neon setup as a checklist for my approval, starting with the pre-publication check for the public repository (D-26). Ask me before changing anything in docs/01-product-strategy/source/.
