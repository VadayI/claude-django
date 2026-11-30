# {SLUG}

> Backend-only Django REST Framework service. Bootstrapped from [`claude-django`](https://github.com/VadayI/claude-django) on `{DATE_ISO}`.
>
> **Owner:** [@{OWNER}](https://github.com/{OWNER}) · **Staging:** `<STAGING_HOST>` (Debian VPS)

## Stack

Python 3.13 · Django 6 · Django REST Framework · PostgreSQL 18 · Docker · pytest + pytest-django · ruff · drf-spectacular (OpenAPI).

The contract is the **REST API**. There is no frontend in this repo. A production frontend, if needed, lives in a separate repository and consumes `docs/api/openapi.yml`.

## Quick start

This project requires **WSL2 Ubuntu** (on Windows) / **Linux** / **macOS** + **Docker Desktop**. See `CLAUDE.md` → "Where this runs" for the rationale. On Windows keep the clone in the WSL2 filesystem (`~/src/{SLUG}`), not on a Windows drive: a bind mount from `/mnt/c`/`/mnt/d` makes tests and builds 10–50× slower, and agent sessions there are blocked (`docs/ai/wsl-ext4-migration.md`). The full test suite (`make ci`) is run by you, at most twice a day; agents run targeted tests only.

```bash
# 1. Fill secrets (DJANGO_SECRET_KEY, etc.)
cp .env.example .env
$EDITOR .env

# 2. Bring up Postgres + backend
docker compose up -d
docker compose ps

# 3. Apply migrations
docker compose exec backend python manage.py migrate

# 4. (Optional) Create an admin user
docker compose exec backend python manage.py createsuperuser

# 5. Open the interactive API client
# Swagger UI: http://localhost:8000/api/schema/swagger/
# Redoc:      http://localhost:8000/api/schema/redoc/
# Raw schema: docs/api/openapi.yml
```

## Process discipline

- **API-first (contract-first).** The REST API contract is authored externally in `claude-api-contract` and pinned via `CONTRACT_VERSION`. Every endpoint: pull contract → failing test → minimal code → green → conformance-validated in the same PR. The CI conformance gate enforces the implementation matches the pinned contract; the backend never regenerates the canon (ADR 0017).
- **TDD.** No production code without a failing test first. Red → Green → Refactor.
- **PRs only.** `main` is protected. Branch → commits → PR → review → merge. Conventional Commits (`feat: …`, `fix: …`, `test: …`, `docs: …`, `refactor: …`, `chore: …`). Branch naming: `feat/<slug>`, `fix/<slug>`, etc.
- **Per-app README.** Every Django app under `backend/apps/<app>/` has a local `README.md` (CI gate `scripts/check_app_readmes.sh`).
- **No silent stubs.** `# STUB:` markers in production code must be logged in `docs/STUBS.md` (CI gate `scripts/check_stubs.sh`).
- **Max 1200 lines per file.** No non-migration source file exceeds 1200 lines; split into a package of single-responsibility modules (CI gate `scripts/check_file_size.sh`; audit + split plan via `/structure-audit`).
- **User guides stay current.** `docs/guides/admin.md` (operator) and `docs/guides/api-consumer.md` (integrator) are updated whenever first-start, data-loading, auth, or a top-level resource changes (`/guides`; `reviewer` gates freshness).

## How Claude Code drives this repo

The full agent pipeline, rules, and commands are described in `CLAUDE.md`. Two starting rituals:

```text
/doctor      # verify the local environment matches .claude/rules/environment.md
/preflight   # verify the build inputs (brief, stack, Context7, GitHub) before the first feature
```

Useful commands:

```text
/synthesize-brief   # synthesize docs/PROJECT.md from anything in docs/ (briefs, PDFs, screenshots)
/audit              # ask the auditor agent what to run next, given current state
/fix-ci <PR#>       # debug + fix a failing CI run on a PR
/review-pr <PR#>    # full review with inline comments
/guides             # refresh the admin + API-consumer onboarding guides
/structure-audit    # find files over the 1200-line limit and propose folder-splits
/update-from-template  # pull newer agents/rules/commands/gates from claude-django (opens a PR)
/wrap-up            # end-of-session: WORKLOG + lessons + lint/tests + commit suggestion
```

## Where things live

```
backend/                    # Django project (config/) + apps (apps/<domain>/)
docs/
  PROJECT.md                # project brief (fill via /synthesize-brief or by hand)
  WORKLOG.md                # what we did in each session (committed)
  STUBS.md                  # ledger of intentional # STUB: placeholders
  lessons.md                # things learned during the project
  api/
    openapi.yml             # ← vendored external contract @ CONTRACT_VERSION (scripts/pull_contract.sh; never regenerated from code)
    INDEX.md                # human index of endpoints / per-endpoint narrative notes
  guides/                   # admin.md (operator) + api-consumer.md (integrator) onboarding guides
  decisions/                # ADRs — architectural decision records
  plans/                    # work plans before non-trivial features
scripts/
  detect-env.py             # writes .ai-runtime/env-detect.json on SessionStart
  check_stubs.sh            # CI gate: forbids unlogged STUBs
  pull_contract.sh          # pull external contract openapi.yml@CONTRACT_VERSION
  check_contract_conformance.sh  # CI gate: validate impl vs pinned contract
  check_app_readmes.sh      # CI gate: forbids apps without README
  check_file_size.sh        # CI gate: forbids files over 1200 lines
.claude/                    # agents, rules, commands, skills, memory, settings
.github/workflows/          # backend-ci.yml (ruff + gates + pytest)
docker-compose.yml          # local dev stack (postgres + backend)
```

## Deploy (staging)

```bash
ssh <user>@<STAGING_HOST>
cd ~/projects/{SLUG}
git pull
docker compose -f docker-compose.staging.yml up -d --build
docker compose -f docker-compose.staging.yml exec backend python manage.py migrate
```

Mobile testing — open the staging subdomain in the phone's browser.

## License

{TODO}

## Shared agent instructions

Claude and Codex share `AGENTS.md` and `docs/ai/catalog.json`. Run `make ai-check`
to verify core/adapters/ownership. Read `docs/ai/production-structure.md` for
selected roles, preserved legacy functions, update conflicts and current limits.
Bootstrap retains `templates/ai/` because the offline generator uses its schemas.
