# Codex Development Guidelines (Pull Requests & Auto Deployment)

This document standardizes the development workflow with Codex to ensure safe and continuous collaboration.

---

## 🔀 Branching Strategy
- All development must be **pull request–based**.
- Branch naming convention:
  - Features: `feature/<name>`
  - Bug fixes: `fix/<name>`
  - Documentation: `docs/<name>`
  - Refactoring/maintenance: `chore/<name>`

Examples: `feature/image-upload`, `fix/invalid-token`

---

## 🔧 Commit Rules
- Commit in small, meaningful units.
- Recommended prefixes:
  - `feat:` Feature addition
  - `fix:` Bug fix
  - `docs:` Documentation change
  - `refactor:` Refactoring
  - `test:` Tests
  - `chore:` Miscellaneous

Example: `feat: add user authentication API`

---

## 📦 Pull Request Rules
- **Never push directly to `main`**.
- Create PRs on GitHub and merge only after review.
- Use the following PR template:

```markdown
## Overview
Brief purpose and background.

## Implementation
- List implemented changes
- Add screenshots if UI changes

## Checklist
- [ ] Verified locally
- [ ] Impact checked
- [ ] Tests executed (if any)
Keep PRs small and focused (one feature per PR).

🧭 Phase Management & Task Lists
Development proceeds in phases.

At the beginning of each phase, create a task list (tasks/phase-N.md).

At the end of each phase:

Update the task list (completed/incomplete)

Write a report (docs/phase-N_report.md) summarizing results, issues, next steps

Phase 1 must start with:

docs/spec.md (specification)

docs/architecture.md (architecture)

tasks/phase-1.md (task list)

docs/phase-1_report.md (report)

🚀 Deployment Policy
Render auto-deployment must trigger whenever main is updated.

Configure Render GitHub integration (or use render.yaml / GitHub Actions).

🧪 Testing & CI/CD
Tests, if present, must be run automatically in CI (e.g., GitHub Actions).

All CI checks must pass before merging a PR.

🗂️ Recommended Documents
File	Purpose
README.md	Project overview, setup instructions
docs/project_guidelines.md	This guidelines document
docs/spec.md	Feature specifications
docs/architecture.md	System architecture & design
docs/phase-N_report.md	Phase-end reports
tasks/phase-N.md	Phase task lists
.env.example	Example environment variables (no secrets)
render.yaml	Render deployment config (if used)

📁 Suggested Folder Structure
css
コードをコピーする
root/
├── README.md
├── .gitignore
├── .env.example
├── render.yaml
├── tasks/
│   └── phase-1.md
├── docs/
│   ├── project_guidelines.md
│   ├── spec.md
│   ├── architecture.md
│   └── phase-1_report.md
├── src/
└── tests/
🔒 Security
Secrets must never be committed.

.env, *.key, etc. must be git-ignored.

Use Render/Vercel/GitHub Secrets for sensitive values.

pgsql
コードをコピーする

---

## 📄 `docs/spec.md`

```markdown
# Specification: Private Journal Web App

## Goal
A simple **private journal** app where authenticated users create **one entry per day** and can view/edit/delete only their own entries.

## User Stories
- As a visitor, I can sign up with email + password.
- As a user, I can log in/out.
- As a user, I can create **one** entry per day (text).
- As a user, I can list my entries (newest first).
- As a user, I can edit or delete my own entries.
- As a user, I cannot see others’ entries.

## Routes (minimum)
- `GET /signup`, `POST /signup`
- `GET /login`, `POST /login`
- `POST /logout`
- `GET /journals` (list mine)
- `GET /journals/new`, `POST /journals` (create; enforce 1/day)
- `GET /journals/{id}/edit`, `POST /journals/{id}` (update or delete)

## Data Model (minimal)
**User**
- id (PK), email (unique), password_hash, is_admin (bool), created_at

**JournalEntry**
- id (PK), user_id (FK → User), date (unique per user), content (text), created_at, updated_at

## Validation
- Password hashing (bcrypt or equivalent)
- Auth required for all `/journals*` routes
- Ownership checks on read/write
- Entry content length limit (e.g., 1–500 chars)

## Non-Goals (Phase 1)
- Social/sharing, file uploads, rich text, i18n