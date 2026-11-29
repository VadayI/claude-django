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
