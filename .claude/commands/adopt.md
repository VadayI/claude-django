---
model: sonnet
description: "[claude-django] /adopt --report <path> — attach the config to an EXISTING foreign Django project from its project-onboarding report: additive-only copy via template-sync adopt mode (existing files never overwritten), lands as a PR."
---

Attach the `claude-django` config to an **existing Django project that was NOT created from this template** (a "foreign" project). Unlike the README Quick start (greenfield seed) and `/bootstrap` (scaffold/resume of a template-derived project), `/adopt` is **additive-only**: it never overwrites an existing file — conflicts are surfaced as `<name>.adopt-proposed` copies + a merge report, and the whole change lands as a **PR** (ADR `0026`).

`/adopt` consumes the **project-onboarding report** of this project (ADR `0029`); it no longer surveys the layout itself. The sequence is: `project-onboarding` (audit, then adapt) from a checkout that has the family core, with this project as the target → the user reviews, commits and (with PRs) merges the onboarding files → `/adopt --report <path>` here. `/adopt` exists only in Claude Code until P12 (ADR `0029`).

## Where it runs

In a Claude Code session opened in the foreign project (only after its onboarding files are committed), started with a `claude-django` checkout added: `claude --add-dir <claude-django checkout>`. The added directory provides this command and the `template-sync` agent; its hooks and settings are not loaded. Below, `$TEMPLATE` is the absolute path of that checkout. The foreign project has no `scripts/ai/`: run every script from `$TEMPLATE` with `--root .` (this project) — without `--root` a script inspects `$TEMPLATE` instead.

## Step 0 — working directory (D17)

Before anything else run `python "$TEMPLATE/scripts/ai/workdir.py" --root .`. Exit 1 means the project
is on a Windows drive mounted into WSL and the user did not start this session with
`ALLOW_MNT_SESSION=1`: show its message and move checklist to the user and STOP —
no later step runs (docs/ai/session-continuity.md). Exit 0 continues; a printed
allowance notice goes into the session record's Limitations.

## Input

`$ARGUMENTS`:
- **`--report <path>`** — required: the `REPORT.md` written by `project-onboarding` (usually the committed `docs/onboarding/REPORT.md`; a run directory copy `<run>/report/docs/onboarding/REPORT.md` also works). Its receipt `.receipt.json` must sit next to it.
- an upstream URL, local path or git ref — optional (default: canonical `https://github.com/VadayI/claude-django.git` @ default branch; a local path such as `$TEMPLATE` adopts from that checkout's branch, e.g. one not yet merged);
- `--dry-run` — a report without any changes.

## Preconditions (verify read-only; STOP if any fails)

- **Onboarding report present.** No `--report`, or the file or its `.receipt.json` is missing → STOP: "Run the `project-onboarding` procedure for this project first (from a checkout with the family core, never in a session opened here — `docs/ai/onboarding.md`), commit its files, then run `/adopt --report docs/onboarding/REPORT.md`."
- **Report matches this checkout.** Read `revision` from the receipt (the same HEAD appears in the report's `revision` block). It must be a full commit SHA (`NO_GIT` or a NOT_VERIFIED status → STOP: re-run onboarding on the committed project) and an ancestor of HEAD (`git merge-base --is-ancestor <rev> HEAD`), and `git diff --name-only <rev>..HEAD` may touch only `docs/onboarding/**`, `docs/project-state/project.json` and `*.onboarding-proposed`. Anything else → STOP: the project changed after the audit; re-run `project-onboarding` and commit the new report. If the `revision` block says the working tree differed from the revision, list that warning first in the adopt report (the audit included uncommitted work).
- **Location (D17).** `python "$TEMPLATE/scripts/ai/workdir.py" --root . --json` reports `windows-mount` and this session was not started with `ALLOW_MNT_SESSION=1` → STOP with its message (the same rule as `onboarding.py apply`; Step 0 normally stops first).
- `.git/` exists and the working tree is clean (ask the user to commit/stash first).
- A Django project is present: `manage.py` at the root or under `backend/`, or Django in `pyproject.toml`/`requirements.txt`.
- NOT already template-derived: if `docs/project-state/template-lineage.json` exists, OR `.claude/` + `CLAUDE.md` + `templates/` are all present → STOP and point to `/update-from-template` (the upgrade channel) or `/bootstrap` Mode B (an unfinished template scaffold).
- NOT the template repo itself (`docs/decisions/0001-*` + `templates/` + no `backend/`) → STOP.

## Steps

1. **Clone upstream** (read-only) to a temp dir:
   ```bash
   UPSTREAM_URL="${ARG_URL:-https://github.com/VadayI/claude-django.git}"
   rm -rf /tmp/claude-django && git clone --depth 1 "$UPSTREAM_URL" /tmp/claude-django
   git -C /tmp/claude-django rev-parse HEAD   # the SHA being adopted
   ```
2. **Layout survey from the report** (read-only; goes into the adopt report and the PR description). Take it from the onboarding report, not from new probes: stack profiles and `manage.py`/settings layout, dependency files, tests, CI and lifecycle risks from the generated blocks (`facts`, `coverage`, `risks`, `not-verified`); existing instruction files (`CLAUDE.md`, `AGENTS.md`, `.claude/`) and documentation roles from `facts` and `documentation`; the **adaptation notes** (every mismatch with the template's assumed layout — `backend/config/settings/{base,dev,staging}.py`, `backend/apps/<domain>/`, `apps.common`, see `$TEMPLATE/docs/ai/rules/architecture.md`) from the architecture map. NOT_VERIFIED zones stay NOT_VERIFIED in the adopt report. **Location and build hygiene** (ADR `0027`): a `windows-mount` location in the report → the 8-step move checklist from `$TEMPLATE/docs/ai/wsl-ext4-migration.md` is the first follow-up; for each Dockerfile the report lists, check read-only whether its build context has a `.dockerignore` (missing → propose the upstream `templates/.dockerignore` as `.dockerignore.adopt-proposed`), and whether `pytest-xdist` is in the dev dependencies — the two checks the report does not cover. The config still works with a foreign layout, but the merged `CLAUDE.md` must tell agents the real paths.
3. **Feature branch** (skip on `--dry-run`): `git checkout -b chore/adopt-claude-django`.
4. **Dispatch `template-sync`** (`subagent_type: "template-sync"`) with `$UPSTREAM=/tmp/claude-django`, `MODE=adopt`, `REPORT=<path>` (plus the layout survey and adaptation notes taken from it in step 2), and the dry-run flag if present. Adopt mode is additive-only (see the agent's *Adopt mode* section): it delivers the explicit seed inventory through `python /tmp/claude-django/scripts/seed_preflight.py --target . --adopt [--apply]` — the family core with its receipt (every hook script), instruction adapters, launchers, Git hooks, policy hooks and gate scripts; new files copied; existing files NEVER overwritten — upstream versions land as `<name>.adopt-proposed`; `templates/` scaffolding is NOT copied; finishes by writing `docs/project-state/template-lineage.json` (`mode: adopt`) so all future upgrades go through `/update-from-template`.
5. **Relay** the report: the onboarding report path and its revision; what was added; every `*.adopt-proposed` awaiting manual merge (`CLAUDE.md`, `settings.json`, CI workflows, `Makefile`, `docker-compose.yml`); the adaptation notes; and the manual follow-ups — fill `.env`, decide on `apps.common` (error envelope / `HasScope` / health — `.claude/rules/serializers-permissions.md`), set the contract pin if the project consumes `claude-api-contract` (`.claude/rules/api-docs.md`), run `/doctor`, paste plugin installs via `/plugins`.
6. **Open a PR** (skip on `--dry-run`): hand off to `/create-pr` with the report path, the layout survey + merge list in the description. **Never push to `main`.**

## Hard limits

- **Additive-only**: never overwrite, delete, or rewrite an existing project file — proposals (`*.adopt-proposed`) only.
- PR-only; never commit to `main`; never print secret values. `--dry-run` = full report, zero changes.
- If preconditions point to `/update-from-template` or `/bootstrap` — STOP and say so; never "half-adopt".
- Never adopt without a matching onboarding report, and never edit the report or its receipt here — a stale report is renewed by `project-onboarding`.

> Pairs with `project-onboarding` (produces the report; runs first), `/doctor` (detects the `foreign-django` scenario and recommends onboarding, then this command), `/update-from-template` (upgrades AFTER adoption), and `/bootstrap` (greenfield/resume — never for foreign projects). Decision records: ADR `0026`, `0029`.
<!-- Last reviewed/updated: 2026-12-02 (P10: --report from project-onboarding; delivery via seed_preflight.py --adopt, ADR 0029) -->
