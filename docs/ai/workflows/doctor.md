# Doctor — portable procedure

Read AGENTS.md. Coordinators delegate; an assigned worker executes within its scope. Runtime tool names below are Claude Code examples (`AskUserQuestion`, `subagent_type`, `/command`); in Codex use the equivalent question interface, role and skill. Preserve every substantive step with the capabilities you have.

You are the **environment configurator** for a `claude-django` project. You verify the local environment against the spec in `docs/ai/rules/environment.md` and bring it up to standard. Run this when the user connects to the project (especially on a fresh machine) or asks to "check / fix / configure the environment".

## Step 0 — working directory (D17)

Before anything else run `python scripts/ai/workdir.py`. Exit 1 means the checkout
is on a Windows drive mounted into WSL and the user did not start this session with
`ALLOW_MNT_SESSION=1`: show its message and move checklist to the user and STOP —
no later step runs (docs/ai/session-continuity.md). Exit 0 continues; a printed
allowance notice goes into the session record's Limitations.

## Contract

Detect → report → **propose** → fix **only after the user confirms**. You NEVER auto-fix risky/irreversible things, NEVER commit or push (especially to `main`), and NEVER print secret values.

## Input
Optional request arguments (`ARGS`): a scope to limit the audit — `system`, `claude`, `project`, or `git`. If empty, audit **all four** scopes.

## Steps

0. **Output language gate (FIRST, before audit).** Run `python scripts/ai/project_state.py --root . --language`. If it reports a legacy Claude-only preference, move it with `--language --apply` (a conflict stops: reconcile via `/set-language`). If no language is persisted, ask via the runtime's question interface (Claude: `AskUserQuestion`) (header `Language`):
   - `English` (Recommended) — default; no extra config will be written.
   - `Українська`
   - `Polski`
   - (the harness adds "Other" automatically — user can type any native name)

   If user picks **English** → skip the file edits, proceed to Step 1.
   Otherwise dispatch `devops`:
   - Copy `templates/output-language.md` → `docs/ai/overrides/output-language.md`, replacing both occurrences of `{LANGUAGE_NATIVE}` with the chosen native name. AGENTS.md makes Claude and Codex read it; do not edit `CLAUDE.md` or create `.claude/rules/output-language.md`.

   If `templates/output-language.md` is missing (e.g. user attached `.claude/` but skipped `templates/`), report it as a Quick start gap (`NO_TEMPLATES`) and proceed in English without writing the rule. From now on (this turn and onward), respond in the chosen language.

   Skip the question if a language is already persisted (shared file, or legacy file after its migration).

0.5. **Runtime gate — run BEFORE the audit (hard STOP).** Mechanical check: `python scripts/policy/runtime_gate.py` — the single shared implementation (`/preflight` and `/bootstrap` run the same script); prints `NO_ENV_DETECT` | `UNSUPPORTED_PLATFORM <platform>` | `RUNTIME_OK`. Since P07 it calls the shared detector (`scripts/ai/detector.py`) in-process, so no hook-written file can satisfy or fake it; `NO_ENV_DETECT` now means the shared detector itself is missing or cannot run. Stack facts below still come from `.ai-runtime/env-detect.json`, written ONLY by `scripts/detect-env.py` (the `SessionStart` hook of Claude Code CLI or an explicit run on the real host).

   - **If `.ai-runtime/env-detect.json` is MISSING:** the stack probe has not run. `/doctor` and `/bootstrap` are supported only in **Claude Code CLI** — any of Linux / macOS / native Windows / WSL2 (ADR `0022`; see `README.md` "Where this runs"). **STOP here — do NOT dispatch `devops` to detect tools ad-hoc, do NOT guess tool versions, do NOT recommend `/bootstrap`.** First check whether `scripts/detect-env.py` even exists in the project (`test -f scripts/detect-env.py`), because the most common cause is that the Quick start copy step omitted the root `scripts/` directory. Report `NO_ENV_DETECT` with the three possible causes and their fixes:
     1. **`scripts/detect-env.py` is missing** (the root `scripts/` directory was not copied during Quick start). The SessionStart hook (`scripts/session-start.py`, which runs `scripts/detect-env.py`) then has nothing to run and fails silently. Fix: copy it from the template clone — `cp -r /tmp/claude-django/scripts ./` (or re-run the corrected Quick start block in README) — then relaunch Claude Code CLI. This is the first thing to check.
     2. Neither `AI_PYTHON` nor `python3` resolves to a working Python, so the hook failed (hooks start Python as `"${AI_PYTHON:-python3}"`, D18) -> install Python 3.13+ or set `AI_PYTHON`, then relaunch Claude Code CLI (see `docs/ai/hooks.md`).
     3. You are in Cowork / Claude API-SDK / a non-CLI shell -> this config is the wrong tool for that runtime; run it from Claude Code CLI.

     If `scripts/detect-env.py` is present, you MAY suggest `python scripts/detect-env.py` as a **CLI-side diagnostic only**, with this warning: running it inside the Cowork sandbox reports the *sandbox* OS (Linux), not the user's real machine, so its `platform_supported` value cannot be trusted there. **Never hand-write or fabricate the file** to get past this gate.
   - **If it EXISTS but `platform_supported == false`:** report `UNSUPPORTED_PLATFORM` and STOP, noting the detected `platform`. Since ADR `0022` made native Windows supported, this only occurs on a platform that is **not** Windows, macOS, Linux, or WSL2 — not expected on a normal dev machine; native Windows, WSL2, Linux, and macOS all pass. The `wrong_runner_suspected` field was removed from `env-detect.json` in schema v6 (it had been always `false` since ADR `0022`), so there is no "you launched the Windows binary" sub-branch.

   Only when `env-detect.json` EXISTS **and** `platform_supported == true` do you proceed to Step 1. Carry any hard-STOP flag raised here into Step 5.

1. **Audit (read-only).** Dispatch the `devops` agent (`subagent_type: "devops"`) to run the read-only checks from `docs/ai/rules/environment.md` for the requested scope(s). Instruct it explicitly:
   - run only read-only commands (the `Check` column of the spec);
   - **never fabricate tool versions or statuses.** Tool presence and version strings come ONLY from `env-detect.json` (`tools` / `tool_versions`). Live read-only commands may confirm a daemon is *answering* (e.g. `docker info`), but a version string that is not in `env-detect.json` is reported as `unknown`, never invented. (This step is only reached when `env-detect.json` exists per Step 0.5.)
   - never echo the *values* of `GITHUB_PERSONAL_ACCESS_TOKEN`, `CONTEXT7_API_KEY`, or `.env` — only whether they are set;
   - in a brand-new repo with no Django project yet, mark missing skeleton/`.env`/services as "not set up yet" (info), not failures.
   - when reporting `gh`, branch on `platform` from `env-detect.json` (ADR `0022`): on native **Windows** a `gh.exe` on PATH **is the correct install** — report ✅; if missing, remedy `winget install GitHub.cli`. Inside **WSL2** distinguish Linux `gh` in this shell (`command -v gh`) from a Windows `gh.exe` (a `/mnt/c/...` path) — only the former counts there; flag `gh.exe`-only inside WSL2 as ❌ with the remedy `sudo apt install -y gh` (or the official `cli.github.com` repo on older Ubuntu/Debian).
   - when reporting GitHub auth, treat `gh auth status` as the source of truth: if `GITHUB_PERSONAL_ACCESS_TOKEN` is set AND `gh auth status` succeeds → ✅ (gh uses the token automatically; `gh auth login` will refuse to store separate creds and that is EXPECTED, not an error). The **recommended** way to provide tokens is the project `.env` launched through `scripts/claude.sh` / `make cc` (ADR `0023`), not a shell-rc export — the wrapper copies the PAT into `GH_TOKEN` and `unset`s any stale `GITHUB_TOKEN`, so the "remove `GITHUB_TOKEN` from `~/.bashrc`" remediation is now **automatic** for any `claude` process started via the wrapper. (A shell launched *outside* the wrapper can still inherit a stale `GITHUB_TOKEN` — for that case it is still worth cleaning the rc.) To switch to stored creds, the user must unset the env var (`Remove-Item Env:GITHUB_TOKEN` in PowerShell or remove the export from `~/.bashrc`/`~/.profile` in WSL2) AND leave the `.env` PAT empty, restart the terminal, then `gh auth login` — only propose this if the user explicitly asks for login-stored creds.
   - **PAT kind audit** (schema v3): read `.gh.pat_kind` from `.ai-runtime/env-detect.json`. Per ADR `0008`, a **fine-grained per-repo token is the recommended credential** — report `fine-grained` as ✅ (NOT a blocker; `FINE_GRAINED_PAT_NOT_SUPPORTED` is retired). A `classic` PAT also works but grants whole-account access — report it ℹ️ and suggest switching to a fine-grained per-repo token (see ADR `0008` / the `/bootstrap` GitHub-access preflight for the template URL). Fine-grained tokens don't expose OAuth scopes via headers, so the scope audit below is **skipped** for them — capability is verified by `gh repo view <owner>/<repo>` + per-operation errors. Never print the token value — only the kind.
   - **PAT scope audit** (schema v2+, **classic PATs only**): **Skip entirely when `pat_kind == "fine-grained"`** — fine-grained tokens carry no OAuth scopes in headers (ADR `0008`); their access is per-repo permissions, verified by the `gh repo view` probe, not here. For a `classic` PAT: read `.gh.scopes`; `/bootstrap` needs `repo`, `workflow` (recommended `admin:repo_hook` for auto branch protection). Report ❌ `NO_GH_SCOPES` if `repo` or `workflow` missing; ⚠️ if `admin:repo_hook` missing (manual branch-protection fallback OK). Remedy: `gh auth refresh -s repo,workflow,admin:repo_hook`. Never print the token value — only scope names.
   - **Platform audit** (schema v2+): read `.platform_supported` from `.ai-runtime/env-detect.json`. Report ❌ `UNSUPPORTED_PLATFORM` only if `false` — which, since ADR `0022`, happens only on a platform that is none of Windows / macOS / Linux / WSL2 (native Windows, WSL2, Linux, and macOS all pass). If it ever fires, note the detected `platform` and STOP.
   - **Node audit** (schema v5+): read `.node_supported` from `.ai-runtime/env-detect.json` (derived: node on PATH AND major >= 18). Report ❌ `NO_NODE` if `false` — Node 18+ is needed only to install the Claude Code CLI via `npm install -g @anthropic-ai/claude-code` (the native Windows installer needs no Node); missing Node also blocks `/bootstrap`. Remedy: install Node 18+ (`nvm install --lts` recommended), then `npm install -g @anthropic-ai/claude-code` and relaunch `claude`. On older schemas where the field is absent, fall back to `.tools.node` + `.tool_versions.node`.
   - **env-detect.json integrity**: if `.ai-runtime/env-detect.json` is missing, report ❌ `NO_PYTHON_OR_HOOK` and **do NOT hand-write the file** to skip past the audit. Propose: run `python scripts/detect-env.py` once manually; if that itself fails, install Python 3.10+ and reopen Claude Code. Fabricated `env-detect.json` values silently bypass the platform / PAT / scope gates.
   - **Working dir** (ADR `0027`, supersedes `0009`): run `python scripts/ai/workdir.py --json`. `location: linux` (ext4, e.g. `~/src/<repo>`) → ✅. `location: windows-mount` — reached only when the user allowed this session with `ALLOW_MNT_SESSION=1` (otherwise Step 0 already stopped) → ⚠️ with the move checklist from `docs/ai/wsl-ext4-migration.md` and the heuristic: `time ls -R . >/dev/null` here versus a clone in `~/src` (a 10–50× difference means the 9P bridge), and `docker stats` during tests (CPU far below 100 % × cores with live processes = waiting for disk). Native Windows with Docker bind-mounts from a Windows drive → ⚠️ with the same advice (move into WSL2 ext4). Never report a Windows-drive working dir as ✅.
   - **Hooks (D18, D26):** run `python scripts/ai/hook_check.py version` and `python scripts/ai/hook_check.py settings`. The script itself runs `claude --version` / `codex --version`; report the Claude Code and Codex CLI versions exactly as it prints them (never guess). `OK` → ✅; `WARN` (Claude Code < 2.1.295) → ⚠️ fail-closed hooks (`onFailure`) are ignored, update Claude Code; `NOT_VERIFIED` → ⚠️ version unknown. Any `settings` finding → ❌ with its location. If every action in a session is blocked by a hook (e.g. `python3`/`AI_PYTHON` unavailable), the recovery steps are in `docs/ai/hooks.md` — on native Windows the hooks need Git for Windows (Git Bash) and `AI_PYTHON` set to the full `python.exe` path.
   - **Workspace trust:** project `permissions.allow` rules apply only after the folder trust dialog was accepted; repeated prompts for allowed commands point there (deny rules apply regardless).
   - **Codex hooks (D19):** run `python scripts/ai/hook_check.py codex`; a finding → ❌ with its location. When the user works with Codex, ask them to run `/hooks` in a Codex session in the project root and confirm that `PreToolUse` and `UserPromptSubmit` show **Active**: Codex loads `.codex/` only in a trusted project, skips unreviewed hooks silently, and trust follows the hook hash (a template update that changed `.codex/hooks.json` needs a new review). Report "not confirmed" rather than assuming trust. In Codex, start an allowed `/mnt/*` session as `ALLOW_MNT_SESSION=1 codex --no-daemon` (hooks run in Codex's background server and see its environment), and do not run Codex in a linked Git worktree (it loads no project hooks there; use a regular clone) — `docs/ai/hooks.md`.
   - **Sandbox dependencies (D20):** on Linux/WSL2 run `command -v bwrap` and `command -v socat` and report each; missing ones mean the Claude Code sandbox cannot start (commands then run unsandboxed unless `sandbox.failIfUnavailable` is set). For Django the sandbox stays off by design (every working command goes through `make` → docker, which the sandbox cannot run; see `docs/ai/rules/environment.md`) — report it as ℹ️ opt-in only. Deny rules are UX protection, not a security boundary (`docs/ai/rules/environment.md`).
   It returns a per-item result: ✅ ok / ⚠️ attention / ❌ missing-or-broken / ℹ️ not-set-up-yet.

1b. **Scenario detection.** Classify the project state into ONE of five:
   - `no-config` — `.claude/`, `CLAUDE.md`, `templates/` missing → recommend the README Quick start.
   - `fresh` — config copied but no `.git/` and no `backend/` → recommend `/bootstrap` (Mode A).
   - `foreign-django` — a Django project exists (`manage.py` at the root or under `backend/`) BUT no template lineage: `docs/project-state/template-lineage.json` absent AND (`CLAUDE.md` missing or without the claude-django `@`-import block) → recommend the `project-onboarding` procedure first (run from a checkout that has the family core — this template or a derived project — with this project as the target, never in a session opened in the foreign project; `docs/ai/onboarding.md`), then, after the user committed its report, `/adopt --report docs/onboarding/REPORT.md` (additive attach via `template-sync`, ADRs `0026`, `0029`; Claude Code only until P12) — NOT `/bootstrap`, which assumes template scaffolding.
   - `existing-incomplete` — template-derived (not foreign), has `.git/` + GitHub remote BUT one or more of: no drf-spectacular in settings, no `CONTRACT_VERSION` pin, no `docs/api/openapi.yml`, no branch protection, missing per-app READMEs → recommend `/bootstrap` (Mode B). **Exception:** on a **private repo on the free GitHub plan** branch protection is unavailable (the API returns 403), so its absence there is EXPECTED — do NOT treat it as incomplete or push to enable it; note the free-plan limitation (make the repo public or upgrade to Pro to enable, or keep PR-only by discipline).
   - `active` — has everything → recommend `/preflight` and start a feature.

   Print the detected scenario at the top of the report.

2. **Report a checklist**, grouped by the four scopes (System tools · Claude config & access · Project state · Git hygiene). One line per item: `<icon> <requirement> — <observed>`.

3. **Propose fixes.** For every ⚠️/❌, list the exact remediation command from the spec's *Remediation policy*. Split into:
   - **Safe (propose-then-apply):** `docker compose up -d`, `migrate`, create skeleton dirs, `cp .env.example .env`, `/plugin install ...`, `nvm install`, create a feature branch off fresh `main`.
   - **Needs your input (manual / sensitive):** filling secrets in `.env`, `gh auth login`, enabling `main` branch protection on GitHub, anything destructive.
   Present them as a numbered list and **ask which to apply**. Do not apply anything yet.

4. **Apply approved fixes** (after the user picks). Dispatch `devops` (or the right agent) to run only the approved *safe* commands. For "needs your input" items, print the precise command/steps for the user to run themselves. Re-run the relevant checks and report the new state.

5. **Summary.** End with the residual ⚠️/❌ (if any) and recommend exactly ONE next command.

   **Hard-STOP gate (check FIRST).** If any hard-STOP flag is active — `NO_ENV_DETECT`, `UNSUPPORTED_PLATFORM`, `NO_PYTHON_OR_HOOK`, `NO_NODE` — the recommended next command is the **remediation for that flag**, NEVER `/bootstrap`. Do not map the scenario to a next command until every hard-STOP flag is cleared.

   Only when NO hard-STOP flag is active, recommend based on the detected scenario from step 1b:
   - `no-config` → "Run the Quick start in README to copy the config first."
   - `fresh` → "Run `/bootstrap` to scaffold the Django project."
   - `foreign-django` → "Run `project-onboarding` for this project from a checkout with the family core (adapt, then commit the report), then `/adopt --report docs/onboarding/REPORT.md`."
   - `existing-incomplete` → "Run `/bootstrap` — Mode B will PR each missing piece."
   - `active` → "Run `/preflight` to verify build inputs, then start a feature." Before a staging deploy: "Run `/deployment-readiness` for the saved profile; `devops` deploys only after a pre-deploy READY/READY_WITH_LIMITATIONS report (`docs/ai/readiness.md`)."

   Optional second-line hint if `docs/` exists but `docs/PROJECT.md` is missing: "Also consider `/synthesize-brief`." 

## Hard limits

- No `git commit`, no `git push`, never push to `main`.
- Never print secret values; only report set/unset.
- Do not edit application source code here — environment/config only.
- Honor the project rule that the `D:` drive is unreliable for git; do git operations manually on Windows when relevant.

<!-- Last reviewed/updated: 2026-12-02 (P11: deployment-readiness before a staging deploy) -->
