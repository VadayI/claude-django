# Claude Code configuration for Django REST Framework projects

A ready-made Claude Code configuration for **Django REST Framework** backend projects with **Test-Driven Development** discipline, an **API-first (contract-first)** process, an **external API contract** (authored in `claude-api-contract`, consumed here and validated by a CI conformance gate), and work done **exclusively through Pull Requests**. A real production frontend, if needed, lives in a separate repository. This config turns Claude Code into a development team: an orchestrator delegates tasks to specialized agents through a clear pipeline.

**Stack:** Python 3.13 · Django 6 · Django REST Framework · PostgreSQL 18 · Docker · pytest + pytest-django · ruff · drf-spectacular (Swagger UI) · schemathesis + django-contract-tester (contract conformance) · djangorestframework-simplejwt (auth). REST API contract authored externally in `claude-api-contract`, pinned via `CONTRACT_VERSION`.
**Environment:** native Windows (PowerShell / Git Bash) or WSL2, + Docker Desktop · Linux / macOS · Staging — Debian VPS · GitHub as the source of truth

---

## Shared Claude/Codex runtime delivery

The vendored family core is pinned to integrated contract main commit
`8a7b08021bc0370582a62b0940f36a8b5b206c32` (`docs/ai/core-source.json`,
`pin_status: integrated`); `python scripts/ai/core_sync.py --check` verifies it.
Python 3.13+ and its standard library
are sufficient; no sibling checkout or marketplace is needed for core tooling.
Run `python scripts/ai/core_sync.py --check` to verify installed file digests.
The receipt and ownership manifest are `docs/ai/core-source.json`.

The stack-owned `templates/ai/checks/django.json` catalogs the four existing
family-core workflow checks as literal argv arrays: receipt drift, autonomous
delivery unittest, adapter drift, and instruction-manifest drift. Run an exact
committed candidate with a new output path below `.ai-runtime`:

```text
python scripts/ai/runner.py --repository . --candidate FULL_COMMIT_SHA --base FULL_BASE_SHA --catalog templates/ai/checks/django.json --output .ai-runtime/results/django.json
```

The runner exports a pristine tree per check. Missing mandatory implementations
or prerequisites produce `NOT_VERIFIED` and a nonzero exit, never PASS. The
catalog is delivered by the instruction component manifest, not duplicated in
the seed inventory.

Fresh `scripts/install.sh` includes the runtime and its docs. Bootstrap now
requires an explicit `local` or `github` CI choice before linking the remote or
pushing. `python scripts/ci_mode.py --target . --mode local --apply` materializes
manual-only backend workflows; `--mode github` enables their automatic triggers.
The choice is saved in `docs/project-state/project.json`, and customized active
workflows block replacement. Local mode does not register or require hosted
backend statuses. To update only this
component in an existing project, use the reviewed template checkout:

```text
python scripts/install_ai.py --target "../existing project"
python scripts/install_ai.py --target "../existing project" --apply
```

Preview makes no changes. Apply refuses customized/unowned conflicts before any
runtime write, preserves project README/settings/notes, and repeats without a diff.
This command updates the core component only; it does not migrate all legacy rules,
activate CI, or scaffold a Django application. Legacy `install.sh --force` is not
the ownership-aware update path for the entire template.

Use `make ai-claude` / `make ai-codex` or `python scripts/ai/launch.py codex`.
For a version probe add `--probe` (Make: `AI_ARGS=--probe`). PowerShell and Git Bash
wrappers live in `scripts/ai/launch.ps1` and `scripts/ai/launch.sh`. These launchers
never execute `.env`; optional credentials must be supplied explicitly from the
process environment as described in [launcher configuration](docs/ai/launchers.md).
The `cc` launcher now uses the compatibility adapter described below; legacy bootstrap remains pending migration.

Core delivery is not full Django/Codex support: legacy role/procedure migration,
full CI-mode materialization and runnable derived-backend/DB acceptance remain outstanding.
The older support statements below describe the legacy Claude workflow.

---

## Where this runs (supported runtime)

This config runs in **Claude Code CLI** (the terminal `claude` command) on **native Windows** (PowerShell or Git Bash), **WSL2 Ubuntu**, **Linux**, or **macOS**. The per-session hooks are cross-platform Python (ADR `0022`, which amends ADR `0005`), so `platform_supported` is `true` on all four.

**Not supported:** Claude Desktop / Cowork / Code mode and the Claude API/SDK — these do not run the `SessionStart` hook, so `.ai-runtime/env-detect.json` is never refreshed; `python scripts/policy/runtime_gate.py` still evaluates the platform in-process via the shared detector, but stack facts (`gh`, WSL2) stay unverified until `python scripts/detect-env.py` runs on the real host. On native Windows, ensure `python` resolves on PATH (not the Microsoft Store alias); Docker Desktop still needs a WSL2 or Hyper-V backend.

Startup and `/doctor` hard-stops (e.g. `python` not on PATH, missing `gh` or PAT) and their fixes live in **[Troubleshooting](#troubleshooting-startup--doctor-hard-stops)** below.

---

## Using Claude Code CLI (the only supported runner)

Everything here — agents, slash-commands, environment gates — runs in **Claude Code CLI**, started by typing `claude`. On Windows that means **PowerShell or Git Bash** (native) or **WSL2 Ubuntu** — all supported since ADR `0022`; not the Desktop app.

**1. Install the CLI** (one-time). On **native Windows**, use the Claude Code Windows installer (or `npm install -g @anthropic-ai/claude-code`) and confirm `claude --version` works in PowerShell or Git Bash. On **WSL2 / Linux / macOS**, install inside that shell:

```bash
node --version                       # need Node 18+ (install via nvm if missing)
npm install -g @anthropic-ai/claude-code
which claude                         # MUST be /home/... or /usr/...  — NOT /mnt/c/...
```

> **WSL2 only:** installing the CLI on the Windows side does **not** give you a WSL2 `claude`; if `which claude` shows `/mnt/c/...` the Windows binary is shadowing it on PATH — fix per [Troubleshooting](#troubleshooting-startup--doctor-hard-stops), or run `bash scripts/setup-wsl.sh` (whole toolchain: Python / Node / `claude` / `gh` + PATH fix; idempotent, never touches secrets or git). On **native Windows** there is no shadowing — a `C:\...\claude.exe` on PATH is the correct runner.

**2. Where to put the project — the WSL2 filesystem, not a Windows drive** (ADR `0027`, supersedes `0009`). Keep the clone in ext4: `~/src/<slug>`. On a Windows drive (`/mnt/c`, `/mnt/d`) every Docker bind-mount read crosses the 9P bridge — measured: full pytest 55 min vs 1 min 37 s on ext4, image build 36 min vs 41 s. Agent sessions there are **blocked** (D17): start `claude` with `ALLOW_MNT_SESSION=1` only if you knowingly accept that for this one session. Moving an existing clone: [`docs/ai/wsl-ext4-migration.md`](docs/ai/wsl-ext4-migration.md) (8 steps). Open the code from Windows via VS Code Remote-WSL or `\\wsl$\...`.

**3. Launch and verify the runner.** From the project root, launch `claude` — on native Windows that is `claude` in PowerShell or Git Bash; on WSL2 / Linux / macOS it is `claude` in your shell. Both are correct (ADR `0022`). On start the `SessionStart` hook runs `scripts/session-start.py` (through `"${AI_PYTHON:-python3}"` — on native Windows install Git for Windows and set `AI_PYTHON`, see `docs/ai/hooks.md`) and writes `.ai-runtime/env-detect.json` with `platform_supported: true` and the detected `platform` / `shell` — exactly what `/doctor` needs to pass the platform gate. (Backslash paths in the banner are normal on native Windows and no longer signal a "wrong runner".)

> Run shell fixes in the **bash terminal**, not Claude's `❯` prompt. When `/doctor` says to run `npm install …`, that goes in the terminal — pasting it into the `❯` chat just sends Claude a message.

**4. Drive the work with slash-commands.** `/doctor` first on a new machine (audits the environment, proposes fixes); `/preflight` before the first feature (brief, stack, **maturity stage**, Context7, **contract link**, GitHub access). Then describe a feature in plain language and the orchestrator runs `ba → api-architect → tester(RED) → django-developer(GREEN) → Quality Gate → docs-writer`. End each session with `/wrap-up`, commit, and `git pull` on the other machine.

**5. GitHub access** — create the repo by hand + a fine-grained per-repo token (ADR `0008`). Create an **empty** repo at https://github.com/new (no README/.gitignore/license), then mint a **fine-grained token scoped to just that repo** (`/bootstrap` and `/doctor` print a ready-made template URL). Put the token in the project `.env` (alongside `CONTEXT7_API_KEY`) and launch Claude through the wrapper so it reaches the MCP servers and `gh` **without touching your shell rc** (ADR `0023`):

```bash
cp .env.example .env   # then edit .env: GITHUB_PERSONAL_ACCESS_TOKEN, CONTEXT7_API_KEY
bash scripts/claude.sh    # or:  make cc    (native PowerShell:  pwsh scripts/claude.ps1)
```

The wrapper copies your PAT into `GH_TOKEN` for `gh` and clears any stale `GITHUB_TOKEN` (a common cause of `gh` 401 on Windows). Minimal token permissions: **Contents** RW, **Metadata** RO (auto), **Pull requests** RW, **Workflows** RW, **Administration** RW (the last enables auto branch protection; omit it and protection becomes a manual UI step). A classic PAT works too but grants whole-account access.

Short version: **install the CLI (native Windows or WSL2) → seed the config → `claude` → `/doctor` → `/bootstrap` → `/preflight` → first feature.** If you must use Claude Desktop, treat it as an editor / chat companion **after** running these from the CLI.

---

## Troubleshooting startup & /doctor hard-stops

**The golden path (memorize this):** *install the CLI (native Windows installer / npm, or inside WSL2) → `claude --version` works → launch `claude` from the project → `/doctor` → `/bootstrap`.* Almost every "it doesn't work" is one of the runner / PAT issues below. `/doctor` is doing its job when it HARD-STOPs — the message tells you exactly which gate failed; match the symptom here.

| Symptom (what you see) | What it actually means | Fix (run in a **bash shell**, not the `❯` prompt) |
|---|---|---|
| `🔴 UNSUPPORTED_PLATFORM` (now rare) | `platform_supported: false` only occurs on a platform that is **not** Windows, macOS, Linux, or WSL2 — ADR `0022` made native Windows a supported runner, so all four pass. | Note the detected `platform` in `env-detect.json`; if it is one of the supported four, re-run `python scripts/detect-env.py`. |
| `🔴 NO_ENV_DETECT` — the shared detector (`scripts/ai/detector.py`) is missing or cannot run | Usually `scripts/` wasn't copied during Quick start, or Python isn't on PATH. Since P07 the gate probes in-process; a missing `.ai-runtime/env-detect.json` only means the stack probe (`scripts/detect-env.py`) has not run. | Confirm `scripts/detect-env.py` exists in the project; run `python scripts/detect-env.py` once by hand. If it errors, fix the cause (install Python 3.10+). **Never hand-write this file** — fabricated values bypass the safety gates. |
| `🔴 NO_PYTHON_OR_HOOK` — only `python3` exists, no `python` | The hook calls `python`; Ubuntu ships it as `python3`. | `sudo apt install -y python-is-python3`, then reopen `claude`. |
| `✗ REPO_NOT_FOUND` — `/bootstrap` can't see the repo | Per ADR `0008` you create the GitHub repo **by hand**; either the empty repo wasn't created or your fine-grained token isn't scoped to it. (`FINE_GRAINED_PAT_NOT_SUPPORTED` is retired — fine-grained tokens are now the recommended credential.) | Create the empty repo at https://github.com/new, mint a fine-grained token via the template URL `/bootstrap` prints (Only select repositories → your repo; Contents/Pull requests/Workflows/Administration = RW), put it in `.env` as `GITHUB_PERSONAL_ACCESS_TOKEN=github_pat_…` and relaunch via `scripts/claude.sh` / `make cc` (ADR `0023`), re-run. |
| `🔴 NO_GH_SCOPES` — classic PAT missing scopes | **Classic PATs only** — fine-grained tokens are not scope-gated (ADR `0008`). The classic token lacks `repo`/`workflow`. | `gh auth refresh -s repo,workflow,admin:repo_hook` — or better, switch to a fine-grained per-repo token (see the GitHub access step above). |
| You pasted a shell command (e.g. `npm install …`) and **nothing changed** | You typed it into Claude's `❯` chat prompt, not the terminal — Claude just replied with a note. | `/exit` (or open a second WSL2 tab), run the command in **bash**, then relaunch `claude`. |
| PowerShell: `wsl2: The term 'wsl2' is not recognized` | The command is `wsl`, not `wsl2`. | `wsl` (or `wsl -d Ubuntu`) to enter WSL2 from PowerShell. |
| `which claude` stays `/mnt/c/...` even after the `$(npm config get prefix)/bin` PATH fix | Your `npm` is the **Windows** npm (Linux `node` is present but Linux `npm` is missing), so `npm install -g` put `claude` in the Windows prefix — the PATH trick can't help because that prefix is itself a `C:\...` path. | Confirm with `which node npm`. Let `nvm` own node+npm in WSL2: `curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.40.1/install.sh \| bash` → `nvm install --lts` → `npm install -g @anthropic-ai/claude-code`; `which node npm claude` must all be `/home/…`. Or just run `bash scripts/setup-wsl.sh`. |
| `BLOCKED (D17)` on every prompt; or tests/builds take tens of minutes, `rm` fails, CRLF↔LF flips, `git index.lock` — project under `/mnt/c` or `/mnt/d` | The repo lives on a Windows drive (9P mount): every file access crosses the Windows → WSL bridge (ADR `0027`, supersedes `0009`). Check: `time ls -R . >/dev/null` here vs `~/src` (10–50×), `docker stats` during tests (CPU far below 100 % × cores). | Move the clone to `~/src/<slug>` per [`docs/ai/wsl-ext4-migration.md`](docs/ai/wsl-ext4-migration.md). For one deliberate session only: `ALLOW_MNT_SESSION=1 claude`. |

After applying a fix, just re-run `/doctor` — the `SessionStart` hook rewrites `.ai-runtime/env-detect.json` and `.ai-runtime/environment.json` on each launch, so a corrected runner/PAT shows up immediately. Full runtime guidance (native Windows vs WSL2): `.claude/rules/environment.md` → *"Windows: native or WSL2"*.

---

## Process philosophy

1. **API-first (contract-first).** The REST API contract is authored externally in `claude-api-contract` and pinned via `CONTRACT_VERSION`; pull it, then build the backend test-first against it (models → serializers → views → routes → permissions → tests → docs). Everything else hangs off the contract.
2. **TDD in Python.** No production code without a failing test first. Red → Green → Refactor cycle.
3. **External REST API contract.** The canonical OpenAPI schema is authored in `claude-api-contract` and pinned via `CONTRACT_VERSION`; `scripts/pull_contract.sh` vendors it to `docs/api/openapi.yml`. A CI **conformance gate** (`scripts/check_contract_conformance.sh` — schemathesis + django-contract-tester) validates the implementation against the pinned contract, so **the backend can't drift from the published API** (it never regenerates the canon). Swagger UI (`/api/schema/swagger/`) and Redoc (`/api/schema/redoc/`) are the interactive client. A full production frontend, if needed, lives in a **separate repository**.
4. **Pull Requests only.** Branch → PR → review → merge. Direct commits to `main` are forbidden (branch protection).
5. **Context in Git.** Claude's work history (`CLAUDE.md`, `docs/project-state/`, `docs/WORKLOG.md`, ADRs) is committed to the repo — so it stays in sync between the two machines via a plain `git pull`.
6. **Maturity-scaled process.** Each project declares a maturity stage (demo / prototype / PoC / MVP / production) in `docs/PROJECT.md` that scales pipeline depth and review rigour — never relaxing TDD, the CI gates, or contract conformance (`.claude/rules/project-maturity.md`). The brief also records a **Definition of Done** (§​7) — the gate checklist a feature must pass before merging.

---

## What's inside

- **Agents (22)** — 11 core (`ba`, `api-architect`, `django-developer`, `tester`, `dba`, `reviewer`, `security-scanner`, `debugger`, `devops`, `ci-cd-engineer`, `docs-writer`) + 11 optional opt-in (`auditor`, `brief-synthesizer`, `qa`, `celery-specialist`, `integration-architect`, `devil`, `django-refactoring-expert`, `domain-architect`, `guide-writer`, `code-structure-auditor`, `template-sync`)
- **Rules (22)** — `workflow.md` (pipeline), `tdd.md`, `no-stubs.md`, `api-docs.md`, `project-maturity.md` (maturity stage scales process depth; never relaxes TDD/gates), `preflight.md` (6-blocker kickoff gate), `architecture.md`, `code-style.md`, `simplicity-surgical.md`, `testing.md`, `git-operations.md`, `docker-commands.md`, `serializers-permissions.md`, `migrations-tasks.md`, `mcp-stack.md`, `output-language.md`, `environment.md`, and 5 more.
- **Skills (7)** — 5 core + 2 strategy in `.claude/skills/` (review/security methodology lives in the `reviewer`/`security-scanner` agents; browser tooling in the playwright plugin).
- **Commands (20)** — `/bootstrap`, `/doctor`, `/preflight`, `/audit`, `/wrap-up`, `/synthesize-brief`, `/handoff`, `/verify`, `/guides`, and 11 more in `.claude/commands/`.
- **Templates** — Docker, CI, pyproject.toml with linting + test deps, docs seeds, scaffolding with `{SLUG}` tokens.
- **Plugins** — `github`, `context7`, `playwright` (auto-enabled via `.claude/settings.json`, ADR 0031); `superpowers`, `engineering`, `claude-hud` are personal installs.
- **MCP servers** — `github` (PR data) + `context7` (up-to-date Django/DRF docs), provided by the official plugins.
- **Project settings** — `.claude/settings.json`: tool permissions, `DJANGO_SETTINGS_MODULE`, plugin baseline, `Stop` hook (ruff after each turn).

> Full inventory (every agent, rule, skill, command, template, MCP server, setting) → [docs/reference/inventory.md](docs/reference/inventory.md).

### Development pipeline

```
Feature:   ba → api-architect → tester(RED) → django-developer(GREEN)
              → [reviewer | security-scanner | dba] → docs-writer (INDEX + verify, contract-pinned)
Bug fix:   debugger → tester(regression) → django-developer → reviewer
CI/CD:     ci-cd-engineer / devops → [reviewer | security-scanner]
```

---

## Prerequisites

- [Claude Code](https://code.claude.com) CLI
- **Python 3.13+ on PATH as `python`** (hard requirement for the ownership-safe installer and shared runtime). On Ubuntu install `python-is-python3` if only `python3` is present.
- Docker Desktop (WSL2 or Hyper-V backend)
- **Shell:** PowerShell or Git Bash on native Windows, bash in WSL2 Ubuntu, or bash/zsh on Linux/macOS — all supported (ADR `0022`).
- WSL2 (Ubuntu) — **optional on Windows** (one of two runners; the other is native PowerShell / Git Bash). Docker Desktop still needs a WSL2 or Hyper-V backend. Keep the project in the WSL2 filesystem (`~/src/<slug>`, ext4 — ADR `0027`): on a Windows drive Docker bind-mounts go through 9P and agent sessions are blocked (D17)
- **Node.js 18+ (via `nvm`; the native Windows installer needs none)** — needed to install the Claude Code CLI via `npm install -g @anthropic-ai/claude-code` and for `npx`-based skills (e.g. the Context7 MCP). `/doctor` reports `NO_NODE` if it is missing or below 18
- A GitHub account

## Quick start (seed the config into a new project folder)

> **First time on this Windows machine?** Two options. **(a) Native Windows:** install Python 3.13+ (make sure `python --version` works — not the Microsoft Store alias), Node 18+ (only if installing the CLI via npm), `git`, `gh`, and Docker Desktop; run everything from PowerShell or Git Bash. **(b) WSL2:** from PowerShell `wsl --install -d Ubuntu` then `wsl --set-default Ubuntu`, set a Unix user/password, and install Python 3.13+ plus the remaining toolchain (verify `ID=ubuntu` in `/etc/os-release`, 24.04+).
>
> Then open your shell at the project: `wsl` and `mkdir -p ~/src/<slug> && cd ~/src/<slug>` — the clone lives in the WSL2 filesystem, not on `D:` (ADR `0027`; agent sessions on `/mnt/...` are blocked, D17). `which claude` must resolve to `/home/...` (not `/mnt/c/...`). Native PowerShell / Git Bash remains a supported runner, but Docker bind-mounts from a Windows drive are just as slow there — `/doctor` warns about it.

**Fastest — one-line seed.** From the root of your project folder in **Git Bash or WSL2**, this clones the template and applies its explicit per-file seed inventory. It never creates or overwrites `.env`, project memory/language, or active workflows. A seeded folder is rejected unless `--force` is supplied; `--force` only permits a checked repeat and never bypasses ownership conflicts:

```bash
bash <(curl -fsSL https://raw.githubusercontent.com/VadayI/claude-django/main/scripts/install.sh)
# optional args:  install.sh [TARGET_DIR] [--ref GIT_REF] [--url FORK_URL] [--force]
```

**On a corporate network (Git Bash) and hitting `CRYPT_E_NO_REVOCATION_CHECK`?** schannel can't reach the revocation server. Turn off revocation checking for **both** git and curl — the certificate is still validated, only the CRL/OCSP step is skipped (`git config` covers the `git clone` inside `install.sh`; the `curl` flag covers fetching the script):

```bash
git config --global http.schannelCheckRevoke false
bash <(curl -fsSL --ssl-no-revoke https://raw.githubusercontent.com/VadayI/claude-django/main/scripts/install.sh)
```

If deep TLS inspection still blocks it, seed from **WSL2** instead (it uses OpenSSL, not schannel): `wsl` → `cd ~/src/<your-project>` → run the plain one-liner above (no flag), then launch `claude` there.

Then launch `claude` → `/doctor` → `/bootstrap`. To upgrade an *already-seeded* project use `/update-from-template` instead (it preserves your edits, ADR `0014`).

**Reviewable manual equivalent** (the same manifest/preflight/apply path used by `install.sh`):

```bash
# Git Bash or WSL2, from the reviewed template clone. Preview first, then apply.
python scripts/seed_preflight.py --target "/path/to/new project"
python scripts/seed_preflight.py --target "/path/to/new project" --apply

# Workflow definitions stay under templates/.github/workflows/. This seed does not
# activate them; after the explicit CI choice run
#   python scripts/ci_mode.py --target . --mode local|github --apply

# WSL2 only: confirm `claude` is the Linux-native CLI, not the Windows `claude.exe` (no shadowing on native Windows).
which claude    # WSL2/Linux/macOS: expect /home/... or /usr/...  (if /mnt/c/..., see step 1 / step 5 above)
```

Then install any needed optional plugins (see below). Mixed-owned instruction files are not edited silently; reconcile any reported conflict as a reviewed diff. Run **`/doctor`** inside `claude` — it detects the scenario and recommends the next command. If `/doctor` HARD-STOPs, jump to **[Troubleshooting startup](#troubleshooting-startup--doctor-hard-stops)** below.

---

## Step-by-step: a NEW project from scratch

1. **Quick start** (above) — copy `.claude/`, `CLAUDE.md`, `.mcp.json`, `.gitignore`, `scripts/`, `templates/` into the new project folder — on Windows a WSL2 ext4 folder such as `~/src/<slug>` (a Windows drive blocks agent sessions, ADR `0027`).
2. `claude` → `/doctor` — verifies environment and detects scenario `fresh`; recommends `/bootstrap`.
3. `claude` → `/bootstrap` — runs the hard preflight (Python / `gh` / `docker` / templates + GitHub access), then scaffolds the project: links `origin` to the empty repo you created (Mode A never runs `gh repo create`), builds the skeleton + drf-spectacular config, brings Docker up, migrates, pulls the external contract to `docs/api/openapi.yml` (when published), makes the first commit + push to `main`, and enables branch protection. Each step has a `⏸ Checkpoint — Resume` marker; Mode B resumes a failed run. This is the only command that direct-pushes to `main` (documented exception in `.claude/rules/git-operations.md`). Full behaviour: the `/bootstrap` entry under *Commands* above.
4. (manual) Drop your input documents into `docs/` — briefs, ТЗ, PDFs, .docx, screenshots — keeping `docs/api/`, `docs/decisions/`, `docs/plans/` for their existing purpose.
5. `claude` → `/synthesize-brief` — recursively reads `docs/**` (excluding service folders), delegates to `brief-synthesizer`, writes `docs/PROJECT.md` via feature branch + PR. Records **maturity stage**, **`CONTRACT_VERSION`** (contract link), and **Definition of Done (§7)** — the brief is incomplete until all three are set.
6. `claude` → `/doctor` → `/preflight` — re-verify environment and build inputs (six blockers: brief, stack, maturity stage, Context7, contract link, GitHub access).
7. First feature through the standard pipeline (`ba → api-architect → ...`).

For an existing project from a second machine: skip step 1 (clone instead), run `/doctor` — it detects `active` / `existing-incomplete` (template-derived) or `foreign-django` (→ `project-onboarding`, then `/adopt`) and tells you what to run next.

---

## Adopting into an existing (foreign) Django project

The Quick start above seeds a **new/greenfield** folder. For a project that already has its own code, CI, and `CLAUDE.md`, the path is **onboarding → adopt** (ADRs `0026`, `0029`):

1. **`project-onboarding`** — from a checkout that already has the family core (this template or a derived project, on ext4 or native Windows), with the foreign project as the target; never open a session in the foreign project before the audit is finished. A read-only inventory, a controlled export, an optional Docker isolation check that you run yourself, and `docs/onboarding/REPORT.md` (`docs/ai/onboarding.md`). In `adapt` mode a reviewed plan writes only the report, its receipt and `docs/project-state/project.json` into the project.
2. **Review and commit** the onboarding files in the foreign project (a PR if it uses them).
3. **`/adopt --report docs/onboarding/REPORT.md`** — in a Claude Code session in the project started as `claude --add-dir <claude-django checkout>` (the added checkout provides `/adopt`, the `template-sync` agent and the scripts; Codex has no `/adopt` until P12). It checks that the report's revision is an ancestor of HEAD and that only onboarding files changed since, takes the layout survey and adaptation notes from the report, and attaches the config **additively** via the `template-sync` machinery and `scripts/seed_preflight.py --adopt` (the same explicit inventory `install.sh` seeds, including the family core every hook calls; `templates/` scaffolding stays out): new files are copied, existing files are never overwritten (conflicts arrive as `*.adopt-proposed` copies + a merge report), and the whole change lands as a **PR**. Without a matching report it stops and points to `project-onboarding`. `install.sh` deliberately refuses to seed into such a project so nothing gets clobbered. After the adopt-PR merges, the project has template lineage — upgrades flow through `/update-from-template` like any derived project.

## Updating an existing project from the template

A project bootstrapped from `claude-django` carries a **pinned copy** of the config from the moment it was forked (ADR `0002`) — there is no automatic upgrade channel. When the template gains new agents, rules, commands, skills, or CI gates, pull them in deliberately with **`/update-from-template`** — by default it syncs from the canonical upstream **`https://github.com/VadayI/claude-django`**:

```bash
# Git Bash or WSL2, from the root of the DERIVED project
claude
> /update-from-template --dry-run     # preview: what would change, what stays
> /update-from-template                # branch chore/sync-template-<date>, sync, open a PR
```

What it does (via the `template-sync` agent): **overwrites** template-owned files (`.claude/agents/`, `commands/`, `skills/`, `rules/*.md` except your `output-language.md`, the `scripts/` helpers), **preserves** project-owned ones (`CLAUDE.md`, `settings.json`, `.mcp.json`, `docs/project-state/`, all of `docs/` and `backend/`, `.env`), shows merge-by-hand items (`CLAUDE.md` / `settings.json` / `.mcp.json` / `backend-ci.yml`) as additive-only diffs, copies in any new gate scripts, and records the synced commit in `docs/project-state/template-lineage.json`. Full rules: ADR `0014` and the `/update-from-template` entry under *Commands* above.

It lands as a **PR** (the PR-only rule applies to derived projects); review the merge-by-hand diffs, merge, then run `/doctor` to re-verify the environment against the refreshed spec. If you maintain your own fork of the template, pass its URL: `/update-from-template https://github.com/<you>/claude-django.git`.

> Manual fallback (if you prefer not to use the command): clone the template to `/tmp`, copy the template-owned folders over your project's `.claude/`, and `diff` `CLAUDE.md` / `settings.json` / the CI workflow by hand. The command just automates this with the ownership rules baked in.

---

## When to run each command

| Command | When to run | How often |
|---|---|---|
| `/bootstrap [slug]` | Once per new project (Mode A) after copying this config; or in Mode B to ship missing pieces of an in-progress repo | Once for Mode A; as needed for Mode B |
| `/synthesize-brief` | When input documents accumulate in `docs/` (briefs/ТЗ/PDFs); after Mode A bootstrap; whenever the source documents change | Once per project initially, as needed for updates |
| `/doctor [scope]` | On a fresh machine; whenever environment feels off | Rare; ~once per machine |
| `/preflight [scope]` | Before the first feature on a project; after long pauses | Once per project, rare repeats |
| `/audit [focus]` | Start of a session; whenever you ask "what should I do now?" | Each session |
| `/wrap-up [note]` | End of every working session | Each session |
| `/create-pr [title]` | When a feature branch is ready to share | Once per feature |
| `/fix-ci <PR>` | As soon as CI goes red on a PR | As needed |
| `/review-pr <PR>` | Before merging any PR | Once per PR |
| `/security-check [path]` | On any change to auth, permissions, sensitive endpoints | As needed |
| `/simplify [path]` | When a freshly-landed diff feels dense | Occasionally |
| `/update-docs [scope]` | When `docs/api/`, ADRs, or WORKLOG need refresh; often automated via `/wrap-up` | As needed |
| `/verify [feature] [--run]` | After a feature is green, to (re)generate or run its manual endpoint checklist | Once per feature; auto at pipeline end |
| `/config-check` | Quick check that `.claude/settings.json` / `.mcp.json` / MCP keys / hooks are correct | As needed |
| `/plugins` | Check installed vs expected plugins; get the paste-ready install block | Once per machine, as needed |

The `auditor` agent (invoked by `/audit`) reads `.ai-runtime/command-log.jsonl` and the live state, then suggests the right one for the moment — you don't need to memorize the table.

---

## Working from a SECOND computer

The environment lives entirely in Git, so the second machine picks up everything with a single clone:

```bash
# one-time on the new machine: Claude Code CLI + Docker Desktop (native Windows, or WSL2) (+ nvm if you use npx skills)
mkdir -p ~/src && cd ~/src          # WSL2 ext4, not /mnt/d (ADR 0027)
git clone https://github.com/<your-username>/my-project.git
cd my-project
docker compose up -d && docker compose exec backend pytest   # make sure it's green
# inside claude: install the plugins (Step 5), then run /doctor + /preflight to verify the environment
```

**Daily ritual on any machine:** start with `/audit` to see what's pending → work through PRs → at the end of the session run `/wrap-up` → commit → `git pull` on the other machine. This way the Claude work history is never lost between computers.

---

## First-prompt template (non-trivial task)

Paste this when starting a non-trivial task so Claude plans before touching code:

```text
Work in Plan Mode.

Task:
[describe the task]

Context:
- Stack: Django 6 / DRF / PostgreSQL 18 / Docker; drf-spectacular for Swagger UI; REST contract consumed from claude-api-contract
- Constraints: [what must not change]
- Expected result: [what should work]

Rules:
1. Analyze first; if non-trivial, break into sub-tasks.
2. Do NOT change files until I approve the plan.
3. Minimal impact — don't refactor unrelated code.
4. TDD: failing test first, then minimal code to green.
5. Check current docs via Context7 if an API is uncertain.
6. After implementing, run pytest + ruff and self-review; validate against the pinned contract (`bash scripts/check_contract_conformance.sh`).
```

## How to use (commands · agents · skills)

**Commands** are slash-commands typed inside `claude` (e.g. `/bootstrap my-project`, `/doctor`, `/wrap-up "notes"`, `/review-pr 42`); the full list is the *Commands* subsection above. PR-scoped ones need the `github` MCP + an authenticated `gh`. Every call is logged to `.ai-runtime/command-log.jsonl` for `auditor`.

**Agents** you don't call directly — describe the task and the orchestrator routes it through the pipeline in `.claude/rules/workflow.md`. You *can* name one explicitly (`"use ba to draft user stories for X"`). Each agent's triggers live in `.claude/agents/<name>.md`.

**Skills** activate automatically when an agent's task matches a skill's `description:` in `.claude/skills/<name>/SKILL.md` (e.g. `pytest-tdd` for `tester`, `drf-api-design` for `api-architect`). Standalone Anthropic skills (`mcp-builder`, `web-artifacts-builder`) are enabled per machine, not vendored into the repo.

---

## Worked example: one feature, end to end

The pipeline is easiest to grasp on a single feature. Suppose the brief asks for a
**"create resource"** endpoint with deduplication — e.g. importing a record that must
not be inserted twice. You do **not** call agents by hand; you describe the feature and
the orchestrator runs the pipeline. Here is what each phase produces.

**0. You describe the task (Plan Mode for anything non-trivial).**

```text
Work in Plan Mode.

Task: a POST endpoint that imports a resource and refuses to create a duplicate
(returns the existing one instead).

Context:
- Stack: Django 6 / DRF / PostgreSQL 18 / Docker; drf-spectacular for Swagger UI; REST contract consumed from claude-api-contract.
- Dedup key: a content hash, unique at the DB level.
- Roles: only authenticated editors may import; read-only users get 403.

Rules: TDD (failing test first), minimal change, then pytest + ruff and validate
against the pinned contract (`bash scripts/check_contract_conformance.sh`).
```

**1. `ba` — requirements.** Turns the request into user stories + an explicit scope and
edge-case list (happy path, duplicate, unauthorized, malformed input). What's IN and
what's deferred to a later feature.

**2. `api-architect` — the contract.** Locks the endpoint *before* any code: method,
path, request body, response shapes and status codes, permissions, and the serializer
fields with `@extend_schema` annotations. For our example:

```text
POST /api/v1/<resource>/import/
  201 Created  → new record {id, ...}
  200 OK       → duplicate: return the existing record (deduplicated: true)
  400          → validation error (field-keyed)
  401 / 403    → anonymous / read-only role
  Permissions: IsAuthenticated + editor role
```

**3. `tester` — RED.** Writes *failing* DRF `APIClient` tests for the contract, using
**triangulation** (2–3 distinct cases so a hardcoded return can't pass): create-new
(201), duplicate-returns-existing (200), validation (400), anonymous (401), wrong-role
(403). Runs them — all fail because the endpoint doesn't exist yet. This is the expected
RED state. (The `pytest-tdd` skill activates automatically.)

**4. `django-developer` — GREEN.** Adds the model + migration + serializer + thin view +
route — just enough to turn the tests green. Any temporary stub is marked `# STUB:` and
logged in `docs/STUBS.md` so it can't silently reach `main`.

**5. Quality Gate — parallel.** Three independent reviews at once: `reviewer` (code
quality, thin views / fat models, no unlogged stubs), `security-scanner` (401/403, roles,
IDOR, secrets), `dba` (model/migration/indexes, the unique constraint at the DB level,
N+1). Any 🔴/🟡 sends it back to `django-developer`, then the gate re-runs (max 2 cycles).

**6. `docs-writer` — docs + PR.** Updates `docs/api/INDEX.md` (pointing at the external
contract + `CONTRACT_VERSION`; the CI conformance gate must pass), the app's `README.md`
and `docs/WORKLOG.md`, then opens a PR via `gh` — never a direct commit to `main`.

The result is one reviewed PR for one feature, with tests, docs, and an up-to-date schema.
For the next feature you repeat from step 0. If a feature would touch more than ~3 files,
split it into smaller features and run each through the pipeline separately.

### Safe legacy launcher migration

`make cc`, `scripts/claude.sh` and `scripts/claude.ps1` now use a shared Python
compatibility launcher. Selected dotenv values are literal data: shell statements,
substitutions and unknown application environment keys are not executed or passed.
The PAT/GH_TOKEN precedence and blank-placeholder fallback are preserved only in
the child process; PowerShell caller variables remain unchanged. CLI arguments and
exit status are forwarded. Applications load their own runtime environment.

The launcher ships with the integrated core pin described in "Shared
Claude/Codex runtime delivery" above. Delivery was regenerated and checked. Exact known template wrappers migrate by
hash; custom wrappers conflict and remain unchanged. Full bootstrap/CI migration
remains pending.

## Shared Django instructions (P04)

For a derived project, connect the delivered staged-index and per-ref push
hooks after `git init` with `python scripts/ai/install_git_hooks.py --target .
--apply`. The installer preserves existing Git hook configuration. Set
`AI_PYTHON` to Python 3.13+ when the default interpreter is older. The
`django.json` core catalog covers delivery integrity; derived projects use
`django-backend.json` for code and policy gates.

The canonical `backend-ci.yml` includes a `family-core` job invoking the same
P05 exact-candidate runner in local manual and GitHub modes. The derived
catalog maps all eight blocking backend code gates and the PR pin policy.
PostgreSQL, a live conformance target, and a checked-in public contract pin
are explicit prerequisites; absent inputs report NOT_VERIFIED and block a
required runner job. Existing bespoke jobs remain until hosted parity is
verified. A manual dispatch must supply an exact `base` commit; a first push
with a zero previous OID fails honestly.
The runner currently has no verified run-owned DB/server identity. Its pytest
and conformance catalog checks therefore always report NOT_VERIFIED and never
probe arbitrary localhost services. Full backend parity needs an isolated
service handle and hosted evidence before replacing the bespoke jobs.

Claude and Codex read `AGENTS.md` and `docs/ai/catalog.json`. Four selected roles
have full generated packs and runtime entry points; legacy roles and procedures
remain available. Python 3.13+ is required for tooling (stdlib only).
Run `make ai-check` or the explicit commands in
[production structure](docs/ai/production-structure.md).

The fresh seeder delivers canonical sources/adapters and preflights every legacy
copy. `--force` no longer bypasses conflicting content or replaces project memory,
language, MCP or personal settings. For instruction updates use
`python <reviewed-template>/scripts/install_ai.py --target <project>` to preview,
then `--apply`; reconcile conflicts as a reviewed diff. No automatic merge.
Codex can invoke the bootstrap skill or read `docs/ai/workflows/bootstrap.md`
explicitly. The P05 detector and exact-candidate runner, the P06 explicit CI
choice (`scripts/ci_mode.py`) and owned Git hooks are delivered; a hosted run of
the derived backend catalog passed 13/13 on a representative fixture (2026-09-24).
P07 shared project state and the P08 Git lifecycle CLI
(`scripts/ai/git_lifecycle.py`, docs/ai/git-lifecycle.md) are delivered; P12 full
role migration remains pending; delivery alone does not establish deployment readiness —
that is the P11 `deployment-readiness` workflow (`docs/ai/readiness.md`, ADR `0030`):
`devops` deploys to staging only after a pre-deploy `READY`/`READY_WITH_LIMITATIONS`
report in `docs/deploy/readiness/<profile>.md` for the same revision and config.
