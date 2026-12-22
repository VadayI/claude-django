# Role effort and models (D22) — claude-django

Source of truth: `docs/ai/catalog.json` (`effort`, `model`, `model_decision` of each
role). The generator writes them into `.claude/agents/<role>.md` (`effort:`,
`model:` only when set) and `.codex/agents/<role>.toml`
(`model_reasoning_effort`; `max` → `xhigh`, no model). Policy: ADR core
`docs/ai/decisions/0004-model-effort-policy.md`; drift check:
`python scripts/ai/model_policy.py --root .`.

| Role | Model | Effort | Basis |
|---|---|---|---|
| `api-architect` | inherited | high | D22.1 (architect) |
| `reviewer` | inherited | high | D22.1 (reviewer) |
| `django-developer` | inherited | medium | D22.1 (developer) |
| `tester` | inherited | medium | D22.1 (tester) |
| `deployment-readiness` | inherited | medium | plan P12 §6 |
| `project-onboarding` | inherited | medium | plan P12 §6 |

The session model is never set in `.claude/settings.json` (D22.3; `opusplan` was
removed in P12 W1, ADR `0031`). Procedures inherit the session model; only
mechanical procedures (`preflight`, `config-check`, `plugins`) may pin `haiku`
(D22.4–D22.5).

Legacy agents and commands in `.claude/agents/` and `.claude/commands/` that are
not generated from the catalog still carry their old `model:` lines. They move to
the catalog in P12 W2 with the table of plan P12 §6 (`ba` — `opus` + `high`;
`devil` and `security-scanner` — `fable` with `model_decision: D22.2`; `auditor`
— `haiku` + `low`; others — inherited model with the effort from the table).
Until then `model_policy.py` reports them as warnings.
