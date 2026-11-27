# ShelfLife AI Copilot Instructions

## Project context and sources of truth

- ShelfLife AI is a perishable-inventory intelligence and waste-prevention platform.
- Follow [`docs/requirements.md`](../docs/requirements.md) as the source of truth for approved MVP business behavior. Follow [`docs/architecture.md`](../docs/architecture.md) for architectural guidance.
- Keep approved MVP behavior separate from future AI, ML, explainability, and optimization ideas. Do not implement future features unless they are explicitly approved.
- When requirements conflict, are ambiguous, or would change approved behavior, explain the conflict and ask for clarification before proceeding.
- Do not treat unresolved technical questions or recommendations in the architecture document as approved business requirements.

## Approved technologies and scope

- Frontend: React, Vite, JavaScript, and Tailwind CSS.
- Backend: Python, FastAPI, and Pydantic.
- Persistence: PostgreSQL, SQLAlchemy, and Alembic.
- Future-only technologies: Pandas, NumPy, Scikit-learn, SHAP, and Google OR-Tools.
- Prefer free and open-source development technologies. Do not add paid APIs, paid cloud services, microservices, Redis, Kafka, Kubernetes, or other unnecessary infrastructure.
- Keep the unauthenticated MVP local-only. Authentication is deferred; do not expose the application through public hosting or tunnels.

## Learning and implementation workflow

- Treat the developer as a beginner learning full-stack development. Explain unfamiliar ideas in plain language, why an approach fits, and important code or design decisions.
- Work on one approved task at a time. Do not generate the entire application at once.
- Before changing code, inspect relevant existing files and explain a brief implementation plan.
- Make focused changes only to files relevant to the task. Preserve unrelated work and do not silently add features or business rules.
- Ask before significant architectural changes. Prefer the simplest maintainable solution; avoid premature optimization and unnecessary abstractions.
- After implementation, summarize changed files, key decisions, tests and their actual results, manual verification steps, and known limitations or unresolved issues.

## Coding standards

- Write readable, modular, maintainable code with meaningful names and minimal duplication.
- Follow Python PEP 8 and use type hints where appropriate.
- Follow React component and hook conventions; build reusable, responsive, accessible UI.
- Keep API route handlers thin and business logic in services.
- Comment non-obvious logic, not self-explanatory statements.

## Backend and data integrity

- The backend is authoritative for business rules. Frontend validation improves usability but never replaces server-side validation.
- Use SQLAlchemy for database access and Alembic for reviewed schema migrations. Use parameterized queries; never build database queries by interpolating untrusted input.
- Preserve the approved FEFO order, expiry classification and eligibility, positive new-batch quantities, non-negative remaining quantities, and prohibition on direct quantity overwrites.
- Sales and stock adjustments must be atomic and concurrency-safe, with adjustment reasons and audit history preserved.
- Use exact decimal arithmetic for INR amounts. Respect Asia/Kolkata business-date rules, calendar-date expiries, and UTC sale timestamps.
- Use a dedicated, limited-privilege application database user. Never recreate or delete the existing `shelflife_ai` database. Do not run destructive database operations or migrations that could lose data without explicit approval.

## Frontend behavior

- Separate API communication from presentation logic. Never connect the frontend directly to PostgreSQL.
- Provide clear loading, success, empty, and error states.
- Keep the UI responsive and accessible. Do not show a failed request as a successful operation.

## Security and configuration

- Never hardcode or commit real credentials, tokens, or passwords. Keep secrets in environment variables or local ignored environment files; keep them out of frontend bundles, logs, and error responses.
- Preserve `.env.example` as a placeholder-only template and retain the existing ignore protections for local environment files. Do not replace placeholders with working credentials.
- Do not expose secrets or database details through errors, screenshots, or generated documentation.
- Keep the unauthenticated application, API, and database local-only. Do not use public tunnels, public hosting, or real sensitive/production data.

## Testing and debugging

- Add focused tests for new or changed business behavior, including normal, boundary, invalid-input, and failure cases.
- Add database integration or concurrency tests when relevant. Use deterministic data and controllable dates/timezones.
- Identify a bug's root cause before proposing a change. Explain how to reproduce and verify the fix.
- Report test commands and results accurately. Never claim tests passed unless they were actually executed successfully.

## Dependencies and terminal commands

- Ask before installing, upgrading, or removing dependencies, and explain why a new dependency is needed.
- Use a project-specific Python virtual environment; avoid unnecessary changes to global development environments.
- Before running terminal commands, explain what they do and request approval. Never run destructive commands without explicit approval.

## Git workflow

- Never commit, push, force-push, reset, or delete branches without explicit permission.
- Never overwrite or discard unrelated user changes. Inspect relevant Git changes before suggesting a commit.
- Suggest clear commit messages when requested. Keep credentials, virtual environments, installed dependencies, and generated artifacts out of version control.
