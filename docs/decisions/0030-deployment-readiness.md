# 0030 — готовність до розгортання (P11): `deployment-readiness` перед і після staging deploy

- Статус: прийнято
- Дата: 2026-12-02
- Відображає: ADR ядра сімейства `0003` (`docs/ai/decisions/0003-deployment-readiness.md`, рішення P11-1…P11-14)

## Контекст

`devops` розгортав staging за кроками `docs/ai/rules/docker-commands.md` § Staging
(`check --deploy`, `up -d --build`, `migrate`, `curl`-smoke), але ніщо не прив'язувало ці
результати до конкретної ревізії й конфігурації, і жоден звіт не вирішував, чи можна
розгортати. P11 доставив у ядро резолвер каталогу v2, докази (`readiness_evidence.py`),
CLI прогону (`readiness_run.py`) і звіт (`readiness_report.py`).

## Рішення

1. **Workflow і роль `deployment-readiness`** у цьому шаблоні: `docs/ai/workflows/deployment-readiness.md`,
   `docs/ai/roles/deployment-readiness.md`; згенеровані агенти Claude/Codex, skill і команда
   `/deployment-readiness`. Роль пише лише `.ai-runtime/readiness/**`, `docs/deploy/**` і
   `deployment.<name>` у `project.json` після згоди користувача; код застосунку не змінює.
2. **Прив'язки стеку** `templates/ai/readiness-bindings.json`: `full_profile`, `contract_integrity`,
   `django_permissions`, `django_conformance` → `templates/ai/checks/django-backend.json`.
   Повний runner запускає користувач (D12) або бере artifact GitHub Actions того самого коміту.
3. **Target-докази:** `manage.py check --deploy` і `showmigrations --plan` на цілі з її справжнім
   середовищем — `pre_deploy` (`django_check_deploy`, `django_database`); health-`curl` із
   розгорнутою ревізією і TLS — `post_deploy` (`target_smoke` з TTL 1 год, `tls_ingress`).
   Runnable `check --deploy` у runner'і з синтетичним env — поза P11.
4. **Handoff (P11-12):** `devops` розгортає лише після звіту `docs/deploy/readiness/<profile>.md`
   з pre-deploy `READY`/`READY_WITH_LIMITATIONS` для тієї самої ревізії й config digest;
   інакше STOP → `/deployment-readiness`. Після розгортання — post-deploy прогін того самого
   workflow.
5. **Роль `project-onboarding`** (P11 Q2) доповнює наявний workflow P10; `/adopt` (ADR `0029`)
   без змін.

## Наслідки

- Розгортання staging має перевірювану передумову, прив'язану до ревізії, артефакту й конфігу;
  будь-яка зміна файлу з `config_files` вимагає нових доказів.
- Ручні й target-докази лишаються самозвітними (нотатки, роль, скан секретів, TTL), і звіт
  позначає їх окремо від runner'а.
- Агент нічого не розгортає й не запускає `docker`/`ssh` на машині користувача; команди
  виконує користувач.
- Переписування `project-maturity.md` і агентів `ba`/`brief-synthesizer` на нову таксономію —
  P12; для readiness стадія береться лише з `project.json` (`migrate-maturity` пропонує її
  зі старого `PROJECT.md`).
