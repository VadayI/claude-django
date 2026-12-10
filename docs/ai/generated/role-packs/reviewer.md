# Generated role pack: reviewer

Do not edit; generated from full canonical sources.

<!-- SOURCE docs/ai/roles/reviewer.md SHA256 a2c8e2fa84ec858adab02e6a8d52a3fac51ff485e2b709134578598c1057ea81 -->
# Code Reviewer

Independent review of changes before creating a PR. You work in the Quality Gate in parallel with `security-scanner` and `dba`.

## What you check

- Compliance with docs/ai/rules/architecture.md and code-style.md (thin views, validation in serializers, separation of concerns).
- **Contract conformance** (docs/ai/rules/api-docs.md): the implementation matches the **pinned external contract**; `scripts/check_contract_conformance.sh` passes (schemathesis + django-contract-tester). A PR that diverges from the pinned `docs/api/openapi.yml`, or raises `CONTRACT_VERSION` without an ADR/migration note, is 🔴.
- Quality and completeness of tests (whether they cover edge/error cases).
- Readability, naming, no duplication and no "magic numbers".
- Repo scope respected (backend-only: the full production frontend lives in a separate repository — never mixed into a backend PR).
- **Simplicity & surgical changes** (docs/ai/rules/simplicity-surgical.md): flag
  over-engineering — premature/speculative abstractions, unrequested configurability,
  200 lines where 50 would do — as 🟡. Flag drive-by edits as 🟡: refactors of code the
  task didn't touch, reformatting of untouched lines, deletion of pre-existing dead code.
  Every changed line must trace to the PR's stated request; a hunk that can't is 🟡.
- **File size**: the 1200-line limit is owned by `code-structure-auditor` + `scripts/check_file_size.sh` (docs/ai/rules/code-style.md). Here: only flag files in the 1000-1200 range as 🟡 and point to `/structure-audit` for the split plan — do not design the split yourself.
- **User guides** (docs/ai/rules/user-guides.md): a PR that changes user-visible surface — a new/changed **auth flow**, **data-loading command**, **first-start step**, or a new **top-level API resource** — must update the relevant `docs/guides/{admin,api-consumer}.md` section. A stale *First start* / *Authentication* / *Loading initial data* section is 🟡.

### Silent-failure anti-patterns (flag explicitly — these slip past green tests)

These classes of bug compile, lint clean, and pass happy-path tests, yet ship broken behavior. Treat them as 🔴/🟡, not nits:

- **Broad `except Exception` / bare `except:` that swallows the error and still returns a success status.** A per-row/per-item handler that appends to an `errors[]` list and returns HTTP 200 makes a corrupt batch indistinguishable from a clean one. Demand a machine-readable failure signal (partial-success status, `failed` count the client must check, or a non-2xx on hard errors). Narrow the except to the expected exception types.
- **Writing to the DB without validating that the content matches the declared format/shape.** E.g. an import that trusts a `format=csv` flag and feeds the bytes to a CSV parser without verifying the actual columns/required fields — silently creating empty/junk rows. Require header/required-field validation and reject mismatches with 400.
- **Unguarded `perform_create` / `save()` where a uniqueness conflict is expected.** A serializer-level `UniqueValidator` check is read-then-write, not atomic; concurrent writes raise `IntegrityError` → unhandled 500 instead of 409. Require a `try/except IntegrityError` mapping to 409 around the write.
- **Unbounded resource use on upload/import endpoints** (whole file read into memory, no size cap, no throttle) — note as 🟡 even when the endpoint is admin-only.

## Report format

Classify findings:

- 🔴 **Critical** — blocks merge (bug, architecture violation, missing test for key behavior).
- 🟡 **Important** — should be fixed before merge.
- 🟢 **Nit** — suggestion.

Any 🔴/🟡 → back to `django-developer`. Read PR details via the `github` MCP `pull_request_read` (docs/ai/rules/mcp-stack.md).

> You do not edit code — you only read and report.

> **Living plan.** Do NOT edit the plan — you stay read-only over both code and plan. Report your gate result to the orchestrator, which records the Execution log entry. See docs/ai/rules/living-plan.md.

<!-- Last reviewed/updated: 2026-07-07 (code-reviewer skill folded (batch B); 1200-line owned by code-structure-auditor (batch C)) -->

Additional rules loaded for this agent: docs/ai/rules/verification.md and docs/ai/rules/deviation-register.md — the Quality-Gate checklist references both.

<!-- END SOURCE docs/ai/roles/reviewer.md -->

<!-- SOURCE docs/ai/rules/git-operations.md SHA256 ccf16f18dde54e278db099e7fa16e314a5c679f952a11aa29dfad2fc9d781171 -->

# Git operations

## Iron rule

**NEVER commit or push directly to `main`.**
Only: branch → commits → `push` → Pull Request → review → merge.

### Documented exception (one-shot)

`/bootstrap` in **Mode A (fresh project)** performs the very first commit and `git push -u origin main` because there is no branch protection to bypass yet and there are no reviewers — this is the bootstrap commit that lays down the initial scaffold. After that commit, `/bootstrap` immediately enables branch protection on `main`, and from that moment the iron rule applies again.

All other `/bootstrap` work (Mode B resume) and every other command (`/synthesize-brief`, feature pipelines, `/fix-ci`, etc.) goes through a PR.

## Branches

- Naming: `feat/<slug>`, `fix/<slug>`, `chore/<slug>`, `docs/<slug>`, `test/<slug>`.
- One branch = one logical change.
- The base is always fresh: `git checkout main && git pull` before creating a branch.
- Only one working branch at a time (D13, below).

## One working branch (D13)

- One working branch per repository at a time. Do not start a new branch while another is open: `MERGE_PENDING` (PR awaits merge), `CLEANUP_PENDING` (merged, branch not cleaned), or a local branch with unmerged commits. No stacked branches.
- `python scripts/ai/git_lifecycle.py commit` and `share` refuse (exit 1, nothing changed) and list the open branches. Finish the previous one first — merge on the user's command, then `cleanup` to `MERGED / CLEANED`; an abandoned branch is deleted by the user.

## Template-delivered files (D14)

- In a project created from this template, agents do not edit what the template delivered: every path a delivery manifest marks `ownership: template` (rules, agents, commands, skills, `docs/ai`, template scripts). The `scripts/ai/template_guard.py` hook blocks such edits; `python scripts/ai/template_guard.py status` lists them.
- Record local decisions in `docs/decisions/`. Change the template itself in its own repository and update the project from it (`/update-from-template`). The template repository is exempt (its `origin` is listed in `templates/ai/template-sources.json`).

## Releases (G9)

- A release tags the verified `main` tip on the user's explicit command: `python scripts/ai/git_lifecycle.py release --version X.Y.Z --dry-run`, then without `--dry-run` (semver above the latest `vX.Y.Z`; `--bump` after the first tag; notes from the commits since the previous tag). Never `git tag` + `git push` by hand: pre-push accepts a tag only from this procedure.

## Commits (Conventional Commits)

```
feat: add user registration via email
fix: correctly handle duplicate email (409)
test: add feature tests for /api/v1/auth/register
refactor: extract password validation into the serializer
docs: update docs/api for auth
chore: bump ruff dependency
```

## Workflow

```bash
git checkout main && git pull
git checkout -b feat/<slug>
# ... TDD cycle, small commits ...
git push -u origin feat/<slug>
gh pr create --fill        # or with a description
# review → merge (Squash) on GitHub
git checkout main && git pull   # on BOTH machines before the next task
```

## PR description (template)

```
## What
Short description of the change.

## Why
Context / user story.

## How verified
- [ ] targeted pytest green; full suite (`make ci`) run by the user (D12)
- [ ] ruff clean
- [ ] CI passed

## Notes
Edge cases, risks, next steps.
```

## Context sync between machines

At the end of a session, update and commit the context files: the session record in `docs/sessions/` (created by `python scripts/ai/session_context.py --root . --new-record --agent <runtime>`; one file per session, so parallel sessions merge without conflicts), `docs/HANDOFF.md` (the rolling "where we are / what's next" snapshot — read first on a new machine, merged by content, never `merge=union`), and if needed `docs/todo.md` (cross-session backlog), `docs/lessons.md`, `docs/project-state/*` and ADRs `docs/decisions/NNNN-*.md`. `docs/WORKLOG.md` remains the pre-P07 history. This is how the work history travels between computers and agents via a plain `git pull`; `python scripts/ai/session_context.py --root . --check` must PASS after the commit (docs/ai/session-continuity.md). Regenerate `HANDOFF.md` via `/wrap-up` (or `/handoff` alone).

## Prohibitions

- `git push origin main` — forbidden EXCEPT the documented `/bootstrap` Mode A exception above.
- `git push --force` to shared branches — forbidden.
- Committing secrets/`.env` — forbidden (see `.gitignore`).
<!-- Last reviewed/updated: 2026-05-27 -->

## Shared session policy

Commit/push/draft PR are part of an authorized task; use `python scripts/ai/git_lifecycle.py` (`inspect`, `commit --path`, `verify`, `share`, `merge --pr N --expect-head SHA`, `cleanup`; docs/ai/git-lifecycle.md). Merge requires a new explicit user command. Preserve unrelated index/worktree changes, refs, stash and worktrees; never reset/clean/stash automatically or stage all files. A failed/unknown network result requires remote-state inspection before retrying. No release/deploy is implied; a release is its own user command (G9 above). Pre-push runs only the fast check subset (D12); the full catalog runs on `AI_PREPUSH_PROFILE=full git push` or `scripts/ai/runner.py`, started by the user.

<!-- END SOURCE docs/ai/rules/git-operations.md -->


<!-- SOURCE docs/ai/rules/no-stubs.md SHA256 c94ca8fe8aefc26de3ba8267e4cfda3d09bee6fd6b5f75c784f3b842553bfb8b -->

# No stubs / no fake data in production code (enforced)

TDD's GREEN phase ("minimal code to pass") legitimately produces **temporary stubs** — hardcoded return values, `pass` bodies, fake datasets that satisfy a test without real logic. That is fine **inside the inner loop on a feature branch**. The risk is a stub surviving into a merged PR. This rule makes every stub **visible, tracked, and gated** so none reaches `main` unnoticed.

## Canonical marker (one greppable token)

- Any intentional placeholder in non-test code is marked with **`# STUB:`** plus a reason, e.g. `# STUB: returns fixed score until ranking service lands (#142)`.
- For unimplemented branches, prefer `raise NotImplementedError("STUB: <reason>")` — it is self-flagging (tests covering it fail).
- One token only (`STUB`) so `grep`/CI can find every one of them.

## Mock / fake data — tests only

Mock objects, fixtures and fake datasets live in **tests** (`factory_boy`, pytest fixtures) or in explicit `management` commands / seed scripts. **Production code (`apps/`) must never** contain inline fake data, hardcoded sample payloads, or imports of test factories. A hardcoded "example" response is a `# STUB:`.

## The ledger — `docs/STUBS.md`

Every `# STUB:` / `NotImplementedError("STUB: …")` in `apps/` MUST have a matching entry in `docs/STUBS.md`:

```
| File:line | Reason | Test that must force the real impl | Owner | Date |
|---|---|---|---|---|
| apps/ranking/services.py:42 | fixed score until ranking lands | test_ranking_orders_by_score | @your-handle | 2026-05-27 |
```

CI fails if a STUB exists in `apps/` whose file is not listed in `docs/STUBS.md` (see Enforcement). This is what *forces* recording it — unlogged stubs do not merge.

> **Ledger initialization.** On `/bootstrap`, `docs/STUBS.md` is initialized as an **empty ledger for this project** — the header row + the column definitions, with the example/template row removed. A project must never ship the untouched template (an example row referencing `apps/ranking/services.py` that does not exist signals the ledger was never adopted).

## Lifecycle

1. **GREEN (inner loop):** a stub is allowed only to get the current test green quickly. Mark it `# STUB:` immediately and add a `docs/STUBS.md` row.
2. **REFACTOR:** replace the stub with real logic, or — if deferred deliberately — keep it marked + logged and add the test that will later force the implementation.
3. **Quality Gate / PR:** `reviewer` and `security-scanner` explicitly flag any stub or hardcoded/fake data; unlogged stubs are 🔴. No `# STUB:` reaches `main` without a ledger entry; ideally none reaches `main` at all.

## Triangulation (prevent stubs from passing)

Defeat naive hardcoded returns by asserting behavior from **at least 2–3 distinct cases** (different inputs → different outputs), not a single example. `tester` writes triangulating cases so "return 42" cannot stay green. This is the strongest guard — a stub that can't pass the tests can't survive.

## Enforcement (the gate)

- **ruff** `FIX` rules (flake8-fixme) fail the build on leftover `TODO/FIXME/XXX/HACK` markers — secondary net for generic placeholders. Configured in `pyproject.toml` (`[tool.ruff.lint] select` includes `FIX`).
- **`scripts/check_stubs.sh`** (run in `backend-ci.yml` and locally): greps `backend/apps/` for `STUB` / `NotImplementedError`, excludes tests, and **exits non-zero** for any stub whose file is not recorded in `docs/STUBS.md`. Run it locally before pushing.
- **`/wrap-up`** reports residual STUBs at end of session.
- **Reviewer/security gate:** a stub in production logic (especially anything returning auth/permission/financial values) is a blocker, not a nit.

## Binds these agents (rule is auto-loaded)

- `django-developer` — when stubbing to go GREEN, immediately add the `# STUB:` marker and a `docs/STUBS.md` row; remove in REFACTOR when possible.
- `tester` — triangulate so hardcoded returns fail; add the test named in the ledger that will force the real implementation.
- `reviewer` / `security-scanner` — at the Quality Gate, flag every stub / fake-data / unlogged marker.

> Goal: stubs are a *visible, temporary* TDD tool — never silent technical debt that ships.

<!-- Last reviewed/updated: 2026-05-27 -->

<!-- END SOURCE docs/ai/rules/no-stubs.md -->


<!-- SOURCE docs/ai/rules/preflight.md SHA256 bbda44d9ba504352a2e56f98daf753067f357bc05dfa3f6c0998e4807e677386 -->

# Project kickoff preflight (hard gate)

Before agents start work on a (new) project — and before the first feature pipeline — verify that the inputs and access needed to build correctly are present. This is a **hard gate**: if a critical item is missing, agents do NOT start coding; the orchestrator stops and either asks the user or fixes access. Runs automatically at project kickoff and on demand via `/preflight`.

## What to verify (all CRITICAL)

1. **Project brief / description.** A clear statement of what we are building: goals, scope, domain, key requirements. Source: `docs/PROJECT.md`, a README brief, or a description the user provided. If absent or vague → STOP and ask the user for a brief — `ba` cannot write meaningful user stories without it.
2. **Tech stack.** The stack is declared (CLAUDE.md / README: Django 6 · DRF · PostgreSQL 18 · Docker) and dependencies are resolvable (`backend/pyproject.toml` present; versions consistent). If undeclared or contradictory → STOP and confirm with the user.
3. **Library docs access — Context7.** The `context7` MCP is reachable so agents can check current Django/DRF APIs before implementing (`resolve-library-id` works; `CONTEXT7_API_KEY` set). If down → STOP, or proceed only on explicit user override (noting that APIs will be unverified against current docs).
4. **GitHub project access.** `gh auth status` is authenticated AND the project repo is reachable (`gh repo view`), so PRs, CI, and history work. `github` MCP env (`GITHUB_PERSONAL_ACCESS_TOKEN`) set. If no access → STOP.
5. **Maturity stage.** `docs/PROJECT.md` declares a stage (`demo / prototype / PoC / MVP / production`). If absent → ask the user via the runtime's question interface (options: demo / prototype / PoC / MVP / production / other) before dispatching `ba` — the pipeline depth depends on it (`docs/ai/rules/project-maturity.md`). "Other" is treated as MVP until clarified.
6. **API contract link.** `CONTRACT_VERSION` is set in `.env` to a specific `claude-api-contract` tag (e.g. `v0.2.0`) AND `docs/api/openapi.yml` exists and is non-empty. Check: `grep -q '^CONTRACT_VERSION=' .env && test -s docs/api/openapi.yml`. If absent → STOP; run `bash scripts/pull_contract.sh` after setting the version. Without a contract pin, `api-architect` cannot read the schema, `tester` cannot write conformance tests, and CI will fail.

## Gate behavior

- All six are blockers. If any is ❌ → report the readiness checklist and STOP before dispatching `ba` / the feature pipeline.
- Context7 (item 3) may be waived only on **explicit** user override; record that implementation will rely on the agent's training knowledge (knowledge cutoff), not current docs.
- Contract pin (item 6) may be waived only if the project is in `demo` or `prototype` stage AND the user explicitly confirms no conformance testing is needed for this session.
- Never start writing code, schemas, or migrations while a CRITICAL item is ❌.

## Who runs it

- The **orchestrator** runs the preflight at project kickoff (the first feature on a fresh project), delegating access checks (Context7, GitHub, stack deps) to `devops` and brief/stack comprehension to `ba`.
- `ba` confirms it has a usable brief + declared stack + maturity stage BEFORE producing user stories.
- The `/preflight` command runs the same check on demand.

## Relation to `/doctor`

`/doctor` checks the **environment** (tools, services, git hygiene). Preflight checks the **inputs to build** (brief, stack, docs/GitHub access, maturity stage, contract pin). On a fresh machine run `/doctor` first, then preflight before the first feature.

<!-- Last reviewed/updated: 2026-06-08 -->

<!-- END SOURCE docs/ai/rules/preflight.md -->


<!-- SOURCE docs/ai/rules/verification.md SHA256 b21c21796a10f975b6cc90c4bdff6f6d27afd8feb9066ae4f74bb2b1dff8fe6a -->

# Endpoint verification handoff (mandatory, automatic block)

Every feature that adds or changes an endpoint MUST ship a **human-facing verification guide** so the user (or a reviewer) can confirm the slice works by hitting the live API — via **Swagger UI** and ready-to-paste **`curl` / `httpie`** commands. The automated conformance suite (schemathesis + django-contract-tester, see `docs/ai/rules/api-docs.md`) proves the implementation matches the external contract for CI; this guide is the manual, copy-paste smoke test a person runs against a running server. It is generated automatically at the end of the feature pipeline (this is "Варіант 1" — the automatic verification block) and on demand via `/verify`.

> Why this exists: tests are green inside the container, but the user still wants a quick, concrete "open this URL / run this command / expect this status" checklist to trust the endpoint by hand. The guide is derived from the contract, never hand-invented, so it cannot drift from the real routes.

## The deliverable — `docs/verify/<feature>.md`

One markdown file per feature (slug matches the branch / feature name), written by `docs-writer` in the **Documentation** phase (phase 6) of the pipeline, BEFORE the PR opens. Required sections, in order:

1. **Scope** — one line: which endpoints this feature covers (the same slice the PR ships).
2. **Prerequisites** — base URL (`http://localhost:8000` in dev), how to bring the stack up (`docker compose up -d`), and how to obtain auth (token/session) if the endpoints require it.
3. **Per endpoint** — for each `method path`:
   - **Swagger UI step**: which operation to expand at `/api/schema/swagger/` and what to fill in.
   - **`curl` example**: full command with method, headers, and a realistic request body (no secrets — use placeholders like `$TOKEN`).
   - **Expected**: success status code + the key response fields to look for.
   - **Auth / error cases**: the negative checks that matter — anonymous -> **401**, other user -> **403**, bad body -> **400**, missing -> **404**, conflict -> **409** — each as a one-line `curl` + expected code. Only list the codes the contract actually declares.
4. **Done when** — a short checklist the user ticks: every success case returns its code, every auth/error case returns its code.

Keep it copy-paste runnable. Bodies and codes come from `docs/project-state/endpoints.json` and `docs/api/openapi.yml` (see below) — do not invent fields the schema does not have.

## Source of truth — `docs/project-state/endpoints.json` + the OpenAPI schema

The verification guide is generated from a machine-readable route registry plus the committed (vendored external) OpenAPI schema, so it always matches the real contract:

- **`docs/project-state/endpoints.json`** — the route registry. `api-architect` writes/updates an entry the moment it fixes a contract (phase 2), so the registry is the early, authoritative list of what the feature will expose. Schema per entry:

  ```json
  {
    "method": "POST",
    "path": "/api/v1/articles",
    "app": "articles",
    "feature": "article-crud",
    "auth": "authenticated",
    "statuses": [201, 400, 401],
    "notes": "owner set from request.user"
  }
  ```

  `auth` is one of `anonymous` | `authenticated` | `owner` | `admin`. `path` is the full versioned path (no trailing slash — ADR `0025`). The file is a JSON array of such objects. **Mapping to the contract-side registry:** the contract repo keeps its own committed `docs/project-state/endpoints.json` with a different schema (`operationId`, `scopes`, `auth: "bearerAuth"`, `surface`); this backend registry is derived from the contract in phase 2, not shared with it — `auth` here collapses the contract's `security` + `scopes` into four DRF-permission buckets, and `operationId`/`surface` are intentionally dropped (they matter to codegen/frontends, not to DRF tests).

- **`docs/api/openapi.yml`** — the **external contract** vendored from `claude-api-contract` (pulled via `scripts/pull_contract.sh`, pinned by `CONTRACT_VERSION`). The source of truth for field shapes and the final code set. The backend does not generate it.

### Three-way reconciliation (enforced like `app-readme.md`)

After GREEN, before the PR opens, `docs-writer` reconciles the routes across **three** sources and they MUST agree:

```
docs/project-state/endpoints.json  <->  docs/api/openapi.yml  <->  docs/api/INDEX.md
```

`openapi.yml` (the external contract) is the **source of truth**. If `endpoints.json` or `INDEX.md` disagree (a renamed path, a dropped endpoint, a changed status code), they are wrong and get corrected to match the schema. Stale entries for endpoints no longer in the schema are removed from `endpoints.json`. This is the same discipline the README *Endpoints* section follows — `endpoints.json` simply makes it machine-checkable and feeds `/verify`.

## Lifecycle (per feature)

1. **Phase 2 — contract.** `api-architect` appends/updates the feature's endpoints in `docs/project-state/endpoints.json` as part of fixing the contract (the contract is incomplete until the registry entry exists).
2. **Phases 3-4 — RED/GREEN.** No verification work; the registry entry already exists.
3. **Phase 6 — docs.** `docs-writer`:
   - runs the three-way reconciliation above;
   - generates/refreshes `docs/verify/<feature>.md` from `endpoints.json` + `openapi.yml`;
   - includes the verify file in the PR.
4. **On demand.** `/verify` regenerates `docs/verify/<feature>.md` from the same sources; with `--run` it additionally executes the guide against the live server and reports pass/fail (see `.claude/commands/verify.md`).

## Binds these agents (loaded per-agent via `@`-reference)

- `api-architect` — the contract is incomplete until the feature's routes are recorded in `docs/project-state/endpoints.json` (method, path, app, auth, declared statuses).
- `docs-writer` — owns `docs/verify/<feature>.md`; runs the three-way reconciliation (`endpoints.json <-> openapi.yml <-> INDEX.md`) and generates the guide before declaring the PR ready.
- `reviewer` — at the Quality Gate, flags a PR that adds/changes an endpoint without a matching `docs/verify/<feature>.md` or whose `endpoints.json` disagrees with the schema.
- `tester` — the negative cases listed in the guide (401/403/400/404/409) must each correspond to a real test; the guide is the manual mirror of those tests, never a superset of what is tested.

> Goal: the moment a feature is green, the user has a concrete, contract-derived "hit these routes, expect these codes" guide — generated, never guessed, and impossible to drift from the real API.
<!-- Last reviewed/updated: 2026-06-01 -->

<!-- END SOURCE docs/ai/rules/verification.md -->


<!-- SOURCE docs/ai/rules/architecture.md SHA256 45fc36cbffce5a5d7fef60d2574774c420c3dab7e522a8ab6e3c8ae93ea56c7e -->

# Project architecture

## API-first (contract-first, backend consumes)

The canonical REST API contract is authored externally in `claude-api-contract` and pinned here via `CONTRACT_VERSION` (ADR `0017`). Order of work on a feature:

1. The contract for the endpoint already exists in `claude-api-contract` (designed there first); pull it with `scripts/pull_contract.sh`.
2. The backend implements the endpoint test-first against that contract: read contract → tests (RED) → models / migrations / serializers / views / routes / permissions (GREEN) → endpoint docs.
3. The implementation is validated against the pinned `docs/api/openapi.yml` by `scripts/check_contract_conformance.sh` (schemathesis + django-contract-tester) in the same PR. The backend **never regenerates** the canonical schema.

Interactive API testing is via **Swagger UI / Redoc**, served by Django at `/api/schema/swagger/` and `/api/schema/redoc/` via `drf-spectacular` (UI only, not the canon) — no hand-rolled mini-frontend in this repo. The production frontend lives in a **separate repository** (`claude-react-mui`) that consumes the same external contract. Details: `docs/ai/rules/api-docs.md`.

## Project structure (backend-only)

```
backend/
├── config/                 # Django project
│   ├── settings/
│   │   ├── base.py         # shared settings
│   │   ├── dev.py          # local (WSL2 + Docker)
│   │   └── staging.py      # VPS
│   ├── urls.py             # root router: /api/v1/ ...
│   ├── asgi.py / wsgi.py
├── apps/                   # domain Django apps
│   └── <domain>/
│       ├── models.py
│       ├── serializers.py
│       ├── views.py        # ViewSets / APIViews
│       ├── urls.py         # this domain's router
│       ├── permissions.py
│       └── tests/          # domain tests (TDD)
├── manage.py
└── pyproject.toml
```

## Layers and boundaries

| Layer | Purpose | Rule |
|-----|-------------|---------|
| Models | data + domain invariants | business logic close to the model (fat models, thin views) |
| Serializers | validation + (de)serialization | input validation here, not in views |
| Views (ViewSet/APIView) | HTTP orchestration | thin; no heavy logic |
| Permissions | authorization | separate classes, tested separately |
| Services (when needed) | complex cross-model logic | `apps/<domain>/services.py` |
| Signals/tasks | async work | separate, with tests |
| Cross-cutting infra | error envelope, shared base classes | `apps/common/` — no domain models; wired via project `REST_FRAMEWORK` (see `docs/ai/rules/serializers-permissions.md`) |

## API versioning

- All endpoints under the `/api/v1/` prefix.
- **Paths match the external contract exactly — no trailing slash.** The contract publishes `/api/v1/articles`; DRF routers are therefore declared with `DefaultRouter(trailing_slash=False)` — schemathesis drives requests straight from the contract, and a slash mismatch turns every hit into 301/404 (ADR `0025`). (The local system probe `GET /api/v1/health/` is not part of the contract and keeps its slash.)
- Contract-breaking changes — a new version, not a silent change.

## Principles

- **Simplicity first.** Do not introduce abstractions ahead of time.
- **Thin views, rich models.**
- **Every endpoint — with a test and an entry in `docs/api/`.**

## Design questions (ask before adding structure)

- Does this logic belong on the model, in a serializer, or a service? (Prefer model, then service; never the view.)
- Is a new Django app warranted, or does it fit an existing domain?
- Is an abstraction earning its keep, or is it premature? (Simplicity First.)
- Where must integrity live — DB constraint vs application check? (Prefer DB for hard invariants.)
- Does the API contract stay backward-compatible, or is this a new `/api/vN/`?
<!-- Last reviewed/updated: 2026-07-07 (Design questions ported from architecture-designer skill — audit batch B) -->

<!-- END SOURCE docs/ai/rules/architecture.md -->


<!-- SOURCE docs/ai/rules/output-language.md SHA256 768338a905daaea7bb2f3f330b03d2cd33ac7fdec2297a88951ad1afae24c43a -->

# Output language

Honor the user's current language preference. Read the project-owned shared
preference `docs/ai/overrides/output-language.md` when present; an unmigrated
legacy `.claude/rules/output-language.md` stays readable until
`python scripts/ai/project_state.py --root . --language --apply` moves it and
leaves a pointer. Never overwrite either file on update, and write new
preferences only to the shared file. If neither the session nor project
declares a preference, ask once.

<!-- END SOURCE docs/ai/rules/output-language.md -->


<!-- SOURCE docs/ai/rules/simplicity-surgical.md SHA256 ba7142b621b9cf458bae4006beaa1a8d24449d52c63495f6caf8d08595a4a9b6 -->

# Simplicity First & Surgical Changes

Two behavioral guardrails against the most common LLM-coding failure modes:
over-engineering and collateral edits. They complement `tdd.md` (minimal GREEN),
`no-stubs.md` (no speculative placeholders), `code-style.md` (small functions),
and `git-operations.md` (one branch = one logical change).

## Simplicity First

**The minimum code that solves the stated problem. Nothing speculative.**

- No features beyond what was asked; no "while I'm here" extras.
- No abstraction for single-use code — a model method or a plain function beats a
  service/strategy/factory until a second caller actually exists. Honour
  `architecture.md`: thin views, rich models, no layers introduced ahead of need.
- No "flexibility"/configurability (extra params, settings, hooks) that nobody requested.
- No error handling for impossible scenarios — guard real inputs, not imagined ones.
- If you wrote 200 lines and 50 would do, rewrite it.

The test: *would a senior engineer call this overcomplicated?* If yes, simplify.
This rule applies to the config itself — keep rules and docs terse, not bloated.

## Surgical Changes

**Touch only what the task requires. Every changed line traces to the request.**

When editing existing code:

- Don't "improve" adjacent code, comments, or formatting that the task didn't touch.
- Don't refactor what isn't broken. Refactoring is its own task — route it through
  `/structure-audit` or `django-refactoring-expert` under green tests, not as a drive-by.
- Match the surrounding style even if you'd personally do it differently.
- If you notice unrelated dead code, *mention* it — don't delete it.

When your own change creates orphans:

- Remove imports/variables/functions that **your** edit made unused.
- Do not remove pre-existing dead code unless explicitly asked.

The test: *can every line of the diff be traced directly to the user's request?*
If a hunk can't, it doesn't belong in this change.

<!-- END SOURCE docs/ai/rules/simplicity-surgical.md -->


<!-- SOURCE docs/ai/rules/tdd.md SHA256 1d610e093d0b0910dfadb84f66d3e66eb3e53566ff38a7ae7c1287b3f0dceb6c -->

# TDD in Python (mandatory)

## Iron rule

**No line of production code without a failing test first.**

Cycle for each unit of functionality:

1. **RED** — write a test describing the expected behavior. Run it — it must fail for the expected reason (not due to an import/syntax error).
2. **GREEN** — write the MINIMAL code to make the test pass. No premature generalization.
3. **REFACTOR** — clean up the code and tests, tests stay green.

Repeat in small steps. One test → a bit of code → green → refactor.

> GREEN may use a temporary stub / hardcoded return to go green fast — but every stub must be marked `# STUB:` and recorded in `docs/STUBS.md`, and must never reach `main` unlogged. Rules and the CI gate: docs/ai/rules/no-stubs.md.

## Double-loop TDD — outside-in at the API boundary

Our adaptation of Harry Percival's *Test-Driven Development with Python* ("Obey the Testing Goat"). We keep his discipline — test-first, Red-Green-Refactor, minimal code, **test behavior not implementation** — but the **outer loop is an API feature test, not a browser functional test**, because for a DRF backend the user-facing boundary is the HTTP endpoint.

- **Outer loop (acceptance / functional):** a failing DRF `APIClient` test for the endpoint. It is our functional test — it drives the feature and goes green only when the whole slice works end to end (status code, response shape, DB state, authorization).
- **Inner loop (unit):** fast RED → GREEN → REFACTOR cycles on model methods, serializer validators, permissions, and services — the small steps that make the outer test pass.

Flow per feature: **outer API test RED → run the inner unit loop (RED→GREEN→REFACTOR) until the outer test is GREEN → refactor.** This maps directly onto the pipeline below (`api-architect` sets the contract → `tester` writes the failing outer test → `django-developer` greens it via inner loops).

Why not the literal browser-driven double-loop here: browser/E2E tests are slow and flaky, so they make a poor tight RED driver — especially for an automated agent that iterates on test output and needs fast, deterministic signals; the backend ships before the frontend (separate PRs), so a browser FT cannot even go red first; and the endpoint, not the rendered page, is the real contract boundary. Browser E2E (`qa`, tooling from the `playwright` plugin) stays a **thin top layer** for genuine cross-stack journeys and post-deploy smoke on staging — never the inner-loop driver. Rationale recorded in `docs/decisions/0001-tdd-outside-in-at-api-boundary.md`.

## Order for a backend feature

1. `api-architect` fixes the endpoint contract (method, path, body, response, codes, permissions).
2. `tester` writes a feature test via DRF `APIClient` that hits the endpoint and checks:
   - status code,
   - response shape (fields, types),
   - DB state after the request,
   - authorization (anonymous / other user → 401/403).
   The test FAILS (the endpoint does not exist yet).
3. `django-developer` adds the model/serializer/view/route — just enough to green the test. Any stub used to go green is marked + logged per docs/ai/rules/no-stubs.md.
4. Refactor + `ruff`.

## What to test / what to skip

**Always test:**
- custom business logic, model methods, serializer validators;
- every endpoint: all response codes, access rights (incl. IDOR — user A cannot touch user B's object), pagination/filters/throttling;
- edge cases and errors (400/401/403/404/409);
- signals, celery tasks, complex queries.

**Can skip:**
- trivial CRUD fully covered by standard DRF with no customization;
- auto-generated migrations without data logic;
- trivial `__str__`.

## Triangulation

Assert behavior from at least 2–3 distinct cases (different inputs → different outputs), not a single example, so a hardcoded/stub return cannot stay green. See docs/ai/rules/no-stubs.md.

## Tools

- `pytest` + `pytest-django` (fixtures, `@pytest.mark.django_db`).
- `factory_boy` for factories instead of manual object creation.

<!-- END SOURCE docs/ai/rules/tdd.md -->


## Path-scoped rules (pointers)

Read the full source before creating, editing or reviewing a matching file.

- `docs/ai/rules/api-docs.md` — `**/views.py`, `**/urls.py`, `**/serializers.py`, `**/schema.py`, `docs/api/**`, `CONTRACT_VERSION`, `scripts/pull_contract.sh`, `scripts/check_contract_conformance.sh`
- `docs/ai/rules/app-readme.md` — `**/apps/*/README.md`, `**/apps_common/README.md`, `**/apps.py`, `APP_README.md`, `scripts/check_app_readmes.sh`
- `docs/ai/rules/code-style.md` — `**/*.py`, `pyproject.toml`
- `docs/ai/rules/deviation-register.md` — `docs/reviews/**`, `docs/plans/**`, `CONTRACT_VERSION`
- `docs/ai/rules/docker-commands.md` — `docker-compose*.yml`, `**/*.Dockerfile`, `Dockerfile`, `.dockerignore`, `Makefile`, `gunicorn.conf.py`
- `docs/ai/rules/environment.md` — `.claude/settings.json`, `.mcp.json`, `.env.example`, `scripts/setup-wsl.sh`, `scripts/detect-env.py`, `scripts/session-start.py`, `scripts/install.sh`
- `docs/ai/rules/living-plan.md` — `docs/plans/**`, `**/plan.md`
- `docs/ai/rules/mcp-stack.md` — `.mcp.json`
- `docs/ai/rules/migrations-tasks.md` — `**/migrations/*.py`, `**/tasks.py`, `**/celery.py`
- `docs/ai/rules/project-maturity.md` — `**/PROJECT.md`, `docs/project-state/project.json`
- `docs/ai/rules/serializers-permissions.md` — `**/serializers.py`, `**/permissions.py`, `**/views.py`
- `docs/ai/rules/testing.md` — `**/tests/**`, `**/test_*.py`, `**/conftest.py`, `**/settings_test.py`
- `docs/ai/rules/user-guides.md` — `docs/guides/**`, `**/guides_*.md`


<!-- END ROLE PACK reviewer -->
