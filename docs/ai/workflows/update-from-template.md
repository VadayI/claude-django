# Update from template — portable procedure

Read AGENTS.md. Coordinators delegate; an assigned worker executes within its scope. Runtime tool names below are Claude Code examples (`AskUserQuestion`, `subagent_type`, `/command`); in Codex use the equivalent question interface, role and skill. Preserve every substantive step with the capabilities you have.

Update a **derived project** (one bootstrapped from `claude-django`) to a newer version of the template config — agents, commands, skills, rules, and CI gate scripts — overwriting only template-owned files and preserving everything the project owns. Dispatches `template-sync`, then opens a **PR** (derived projects are PR-only, `docs/ai/rules/git-operations.md`). Background: ADR `0014`; derived projects carry a pinned copy with no automatic upgrade channel (ADR `0002`).

## Input

Request arguments (`ARGS`) (all optional):
- an **upstream repo URL or git ref** — optional. The **canonical upstream is `https://github.com/VadayI/claude-django.git`** (its default branch HEAD), and that is what runs with no argument. Pass a URL/ref ONLY to sync from a different source (e.g. your own fork or a pinned tag). The last-used URL is recorded in `docs/project-state/template-lineage.json` for the change report, but the default source is always the canonical repo above.
- **`--dry-run`** — report what WOULD change without writing any files.

## Preconditions

- This is a **derived project**, not the template itself: `.claude/` exists; treat the presence of `templates/` + `docs/decisions/0001-*` + no `backend/` as "this is the template repo" -> STOP.
- Working tree is clean (or only intended changes). If dirty -> STOP and ask the user to commit/stash first.
- `git` available; network access to clone the upstream.

## Steps

1. **Clone upstream** (read-only) to a temp dir:
   ```bash
   UPSTREAM_URL="${ARG_URL:-https://github.com/VadayI/claude-django.git}"
   rm -rf /tmp/claude-django && git clone --depth 1 "$UPSTREAM_URL" /tmp/claude-django
   git -C /tmp/claude-django rev-parse HEAD   # the SHA being synced to
   ```
2. **Feature branch** (skip on `--dry-run`): only when `python scripts/ai/git_lifecycle.py inspect` reports no other open working branch (one branch per repository, D13); off fresh `main` —
   ```bash
   git checkout main && git pull
   git checkout -b chore/sync-template-$(date +%Y%m%d)
   ```
3. **Dispatch `template-sync`** (`subagent_type: "template-sync"`) with `$UPSTREAM=/tmp/claude-django` and the dry-run flag if present. It performs the categorized sync (template-owned overwrite · merge-by-hand diff · project-owned untouched), wires any new gate scripts into the live `scripts/` + `.github/workflows/backend-ci.yml`, writes `docs/project-state/template-lineage.json`, and returns the change report.
4. **Relay** the report. Highlight the **merge-by-hand** items (CLAUDE.md / settings.json / live CI) so the user reviews those hunks, and the **Stale** section (template-owned files removed/renamed upstream) so the user can decide on manual cleanup — the sync never auto-deletes.
5. **Open a PR** (skip on `--dry-run`): hand off to `docs-writer` (or run `/create-pr`) with a description summarizing the synced SHA range and the merge-by-hand files to review. **Never push to `main`.**

## Hard limits

- **PR-only** — no direct commit/push to `main`; the sync lands as a reviewable PR.
- Never overwrite project-owned files (`docs/project-state/*`, `docs/ai/overrides/*`, `.claude/rules/output-language.md`, `docs/**`, `backend/**`, `.env`).
- Never replace `CLAUDE.md` / `.claude/settings.json` / `.mcp.json` / live CI wholesale — additive merge only.
- Never print secret values.

> Pairs with `/doctor` (run it after the PR merges to re-verify the environment against the refreshed `environment.md`).
<!-- Last reviewed/updated: 2026-11-30 (P08c: portable workflow for Claude and Codex, D25.3) -->
