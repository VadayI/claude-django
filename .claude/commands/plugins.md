---
model: haiku
description: "[claude-django] Quick plugin setup + status — wrapper over /doctor's plugin checks with a paste-ready install block."
---

Quick **plugin** setup + status for this project — a thin wrapper over `/doctor`'s plugin checks plus the paste-ready install block from `/bootstrap` Step 6. Plugin installation can NOT be automated by an agent (it runs inside the Claude UI), so this command's job is to (a) report what is installed vs expected and (b) hand you the exact lines to paste.

## Behavior

1. **Runtime gate** as `/doctor` Step 0.5 (read `.ai-runtime/env-detect.json`; hard-STOP on `NO_ENV_DETECT` / `UNSUPPORTED_PLATFORM`).
2. **Status** — run the plugin portion of `/doctor`'s `claude` scope: compare installed plugins against the committed baseline defined **authoritatively in `@.claude/rules/environment.md` Scope 2** (read the list there — do NOT duplicate it here), plus the personal/global recommendations (`superpowers@claude-plugins-official`, `claude-hud@claude-hud`, `engineering@knowledge-work-plugins` — recommended, not in committed `enabledPlugins`, ADR `0031`; report them as personal, not missing). Report each as ✅ installed / ❌ missing.
3. **Paste-ready install block** — for any missing plugin (or always, if the user asks), print the lines to paste inside `claude` (keep identical to `/bootstrap` Step 6 — that block is the canonical copy):
   ```
   /plugin install github@claude-plugins-official
   /plugin install context7@claude-plugins-official
   /plugin install playwright@claude-plugins-official
   /plugin marketplace add jarrodwatts/claude-hud
   /plugin install claude-hud
   /claude-hud:setup
   ```
   Note clearly: these are typed by the **user** in the Claude UI — the agent cannot run them. Optional personal extras (not committed): `/plugin install superpowers@claude-plugins-official`, `/plugin install engineering@knowledge-work-plugins` — generic work skills overlapping the project agents (ADR `0024`/`0031`).

## Hard limits

Inherit `/doctor`'s hard limits: no `git commit`/`push`, never print secret values, no application source edits. Never claim a plugin was installed by the agent — installation is a manual UI action.

> Pairs with `/config-check` (settings/MCP audit) and the full `/doctor`.
