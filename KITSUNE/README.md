# Kitsune project notebook

This directory is the project's persistent planning and handoff record. It lives on the `kitsune/plan` branch.

**Read this directory before making any further source changes.** It is the canonical place for project intent, technical decisions, architecture notes, the work history, validation records, and standing rules.

## Read order

1. `RULES.md` — rules that apply to all future work.
2. `PROJECT_PLAN.md` — purpose, goals, and project scope.
3. `IDENTITY.md` — app identity, package IDs, naming, and visual direction.
4. `ARCHITECTURE.md` — repository structure and build pipeline.
5. `DECISIONS.md` — decisions already made and why.
6. `FILE_MAP.md` — paths changed and what each path controls.
7. `SERVICE_AUDIT.md` — URLs, external services, and migration considerations.
8. `TESTING.md` — validation and build instructions.
9. `ROADMAP.md` — planned work and priorities.
10. `WORK_LOG.md` — chronological history of completed actions and commits.

## Branch responsibilities

- `dev` is the source/integration branch for Kitsune code changes.
- `kitsune/plan` is the durable project notebook. It contains these documents and is kept synchronized with the source branch when the notebook is updated.
- Keep planning/history changes in this directory; do not bury project decisions in chat alone.

## Documentation rule

Every work session that changes or investigates the project must be recorded here. Update `WORK_LOG.md` with the date, exact commit IDs, paths inspected or changed, purpose, validation performed, and results. Update `DECISIONS.md`, `FILE_MAP.md`, `TESTING.md`, and `ROADMAP.md` whenever the corresponding facts change. Never record private personal information, credentials, secrets, or unrelated conversation details.

## Current source reference

- Repository: https://github.com/Cutie-Cookie/Kitsune
- Working source branch: `dev`
- Planning branch: `kitsune/plan`
- Source version inherited at the start of the rebrand: IronFox / Gecko `161.0.1`
- Current source branch head recorded in this notebook: `4e4f779fd949c11c409943eb03020cc2ec511d0d`

Treat GitHub branch heads as mutable. Always verify the current branch and commit before applying a change; update this notebook after it.