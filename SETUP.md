# ADOS setup guide: GitHub, Neon and Antigravity

Follow these steps once. They take about 30–45 minutes. Steps marked **(you)** need your accounts; nothing here needs code.

## 1. GitHub (repository and settings)

1. **(you)** Create a **public** repository named `ados` (no README), after the pre-publication check at the end of this section (decision D-26). Then add these files (or let Claude push them once the repo exists, with your approval). Add your team member as a collaborator.
2. **Branch protection** — Settings → Branches → Add rule for `main`:
   - Require a pull request before merging, with 1 approval.
   - Require status checks to pass (`create-branch` from the Neon workflow, once it has run once).
   - Require review from Code Owners.
3. **Milestones** — Issues → Milestones → create `R1 Foundation`, `R2 Match`, `R3 Verify`, `R4 Manage`.
4. **Labels** — add `user-story`, `bug`, `decision-needed`, and one `module:FM01` … `module:FM15` label per module.
5. **Project board (optional)** — Projects → New → Board with columns Backlog, Ready, In progress, In review, Done.

### Pre-publication check (the repository is public)

Anything pushed to a public repository can be read, copied and cached by anyone, even if you make it private later. Before the first push:

- [ ] `.gitignore` excludes `docs/02-customer-discovery/interviews/` and `docs/01-product-strategy/source/` (interview records, original files, the founder's name). They stay in the shared folder, not in git.
- [ ] Search the whole folder for names, phone numbers, emails, bank details, keys and tokens. Nothing real may be committed. Test and seed data is hypothetical only.
- [ ] You accept that the PRD, plan prices, risks and competitor notes will be public. If not, move that file out before pushing.
- [ ] `.env` is never committed. Only `.env.example` is.
- [ ] After creating the repo: turn on secret scanning, and in Settings → Actions → General require approval before workflows run for outside contributors. Secrets (`NEON_API_KEY`) live only in GitHub Actions secrets.
- [ ] Remember that anyone can open issues and pull requests on a public repo. Only collaborators can merge.

## 2. Neon (database)

1. **(you)** Sign in at neon.com and create a project named `ados`.
   - **Region:** `AWS Europe (London)` (decided, D-10 and ADR-0004). The region cannot be changed after the project is created. Neon has no African region (checked 8 Dec 2026).
   - Postgres version: the latest offered.
   - Database name: `ados`.
2. **Branches** (Neon console → Branches):
   - `main` — production. Created automatically. Nobody develops against it.
   - `staging` — create from `main`. Used for release testing.
   - `dev` — create from `main`. Shared development; also the parent of every PR preview branch.
3. **API key** — Account settings → API keys → create `github-actions`. Copy it once.
4. **Project ID** — Project settings → General → copy the Project ID.
5. **Connection strings** — Connect → choose the `dev` branch → copy the pooled and the direct (unpooled) strings. Put them in a local `.env` file (copy `.env.example`). Never commit `.env`.

## 3. Connect GitHub to Neon

In GitHub: Settings → Secrets and variables → Actions.
- **Secret** `NEON_API_KEY` = the API key from step 2.3.
- **Variable** `NEON_PROJECT_ID` = the project ID from step 2.4.

After this, every pull request gets its own database branch `preview/pr-<number>` (copied from `dev`), migrations are applied to it, tests run against it, and the branch is deleted when the PR closes. The workflow is `.github/workflows/neon-branch.yml`.

(Alternative: Neon also offers a GitHub integration in the Neon console that sets the secret and variable for you.)

## 4. Antigravity (agent IDE)

1. **(you)** Install Antigravity and sign in.
2. Clone the repository: `git clone https://github.com/<your-account>/ados.git`, then **File → Open Folder** → `ados`.
3. Antigravity loads the agent context automatically:
   - `AGENTS.md` — always loaded.
   - `.agents/rules/*.md` — ledger invariants and coding standards always on; product, database and security rules load when relevant.
   - `.agents/skills/` — `new-feature`, `db-migration`, `pr-review`.
4. Check: open the Customizations / Rules panel and confirm the 5 rules and 3 skills appear. If a rule is missing, check that its frontmatter `trigger:` is valid.
5. **Neon MCP (optional, recommended):** add Neon's MCP server in Antigravity's MCP settings so the agent can create branches and run read-only queries on `dev`. Never give it access to `main`.
6. Sign in to GitHub inside Antigravity so the agent can push branches and open PRs.

## 5. How a feature flows

1. An issue is written from the PRD using the **User story** template, put in a milestone.
2. In Antigravity, ask the agent to run the `new-feature` skill on the issue.
3. The agent plans, writes tests, codes on its own branch, and opens a PR.
4. GitHub Actions creates the PR's Neon branch, applies migrations and runs tests.
5. Claude reviews the PR (`pr-review` checklist). You approve and merge.
6. Release: migrations are applied to `staging`, tested, then to `main`.

## 6. Before any code is written

- Done: all decisions (D-01 to D-25) are signed off in `docs/01-product-strategy/decision-log.md`, and ADR-0003 (stack) and ADR-0004 (London) are accepted. The NDPA assessment is still needed before production use.
- Decide how pull requests get approved when you author them through agents (step 1.2 can deadlock on a solo account; see C-07 in `docs/01-product-strategy/document-conflicts.md`).
- The PRD (v1.3) is written. Still to write: the permission matrix (D4) and the R1 data model (D5).
