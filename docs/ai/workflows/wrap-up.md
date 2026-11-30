# Wrap-up — portable procedure

Read AGENTS.md. Coordinators delegate; an assigned worker executes within its scope. Runtime tool names below are Claude Code examples (`AskUserQuestion`, `subagent_type`, `/command`); in Codex use the equivalent question interface, role and skill. Preserve every substantive step with the capabilities you have.

You wrap up the current work session: summarize, persist context to Git-tracked files, run checks, and prepare for commit. Invoke this when the user wants to finish work in this session / context window. This operationalizes principle 5 (Context in Git).

## Step 0 — working directory (D17)

Before anything else run `python scripts/ai/workdir.py`. Exit 1 means the checkout
is on a Windows drive mounted into WSL and the user did not start this session with
`ALLOW_MNT_SESSION=1`: show its message and move checklist to the user and STOP —
no later step runs (docs/ai/session-continuity.md). Exit 0 continues; a printed
allowance notice goes into the session record's Limitations.

## Input
Optional request arguments (`ARGS`): a short note about the session focus/outcome. If empty, infer from the session.

## Steps

1. **Summarize the session** — concise: what changed, key decisions, open items / blockers.

2. **Verify Git and PR state BEFORE writing anything** (never record intent as fact):
   ```bash
   python scripts/ai/git_lifecycle.py inspect --fetch
   ```
   It reports the state (for example `BRANCH_SYNCED / MERGE_PENDING`, `MERGED / CLEANUP_PENDING`, `NOT_VERIFIED`), the PR and the next step (docs/ai/git-lifecycle.md). Describe a branch as merged only when the report shows a MERGED PR; `git branch --merged` is not evidence (squash merges). If gh is unavailable the report says `NOT_VERIFIED` — record it that way.

3. **Persist context** (delegate to `docs-writer`, or do it directly if trivial):
   - Create this session's record (docs/ai/session-continuity.md) and fill every section — Task, Changes, Decisions (ADR links), Checks (exact commands, results, candidate/base), Limitations, Next step — using the verified status from step 2:
     ```bash
     python scripts/ai/session_context.py --root . --new-record --agent <runtime>   # claude, codex, ...
     ```
     The record carries branch and the known HEAD; parallel sessions get separate files. `docs/WORKLOG.md` stays as history — do not append concurrent session entries there.
   - Move durable project facts from Claude auto memory, Codex memories (and any other runtime-private notes) into the mapped documents with their source; never copy transcripts, env values or tokens.
   - If the user corrected your approach this session, add a note to `docs/lessons.md`.
   - If durable project facts changed, update `docs/project-state/` (registries, lineage); legacy `.claude/memory/` copies are migrated with `python scripts/ai/project_state.py --root . --apply`, never edited in parallel.
   - If a notable architectural decision was made, add an ADR in `docs/decisions/NNNN-*.md`.
   - **Regenerate `docs/HANDOFF.md` by running `/handoff`** — the single source of HANDOFF generation. Do NOT restate or duplicate its logic here. This is mandatory: a wrap-up that leaves `HANDOFF.md` full of `{TODO}` placeholders has not finished. After `/handoff` returns, verify its output — confirm `grep -c '{TODO}' docs/HANDOFF.md` is `0` (the carry-over `## Open questions` / `## Environment notes` sections may legitimately keep a `{TODO}`, but the state sections must be filled).

4. **Run quick checks** and report status (skip silently if the `backend` container is down). Tests: only the subset this session touched — never the full suite (D12, docs/ai/rules/testing.md):
   ```bash
   docker compose exec -T backend ruff check . || true
   docker compose exec -T backend pytest -q -n auto --dist loadfile <changed app/test paths> || true
   bash scripts/check_stubs.sh || true   # residual stubs vs docs/STUBS.md
   ```
   Then give the user the full-suite command to run themselves when it is due (at most twice a day): `make ci`. Record its result only when the user reports it; otherwise the full suite is `NOT_VERIFIED` in the session record.
   Report any residual `# STUB:` / `NotImplementedError` and whether each is logged in `docs/STUBS.md` (per `docs/ai/rules/no-stubs.md`).

5. **Show the working state** and enumerate the doc files this command touched so none is silently left behind (the `docs/sessions/` record, `docs/HANDOFF.md`, and any `docs/lessons.md` / ADR / `docs/project-state/` edits):
   ```bash
   git status -sb
   git --no-pager diff --stat
   ```

6. **Propose** a Conventional-Commits message for the pending changes (it MUST include the doc files from step 5 — session record + HANDOFF + lessons/ADR). Do NOT commit or push automatically; the user reviews the diff and commits. When the user authorizes it, commit exactly the task paths with `python scripts/ai/git_lifecycle.py commit --path <path> ... --message "..."` (other staged work stays staged; staged task hunks need `--staged`) and share with `git_lifecycle.py share --title ... --body-file ...` (push without force, one PR). After that commit, `python scripts/ai/session_context.py --root . --check` must PASS (an uncommitted record is invisible to another machine or agent).

7. **Remind the rules:** never push to `main`; open work via `/create-pr`. Finish with a one-line "session wrapped" summary and the suggested next step.

> Pair with `/create-pr` when ready to open a PR. Tests/lint/stub failures here are informational — fix via the normal pipeline, not inside this command.

<!-- Last reviewed/updated: 2026-11-30 (P08c: portable workflow for Claude and Codex, D25.3) -->
