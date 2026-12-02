# 0029 — `/adopt` бере звіт `project-onboarding` замість власного layout survey

- Статус: прийнято
- Дата: 2026-12-01
- Частково замінює: п. 1 рішення [0026](0026-adopt-foreign-project.md) (layout survey усередині `/adopt`); решта 0026 чинна

## Контекст

`/adopt` (ADR `0026`) сам робив layout survey чужого проєкту: читав розташування `manage.py`,
settings, файли залежностей, CI, наявні `CLAUDE.md`/`Makefile`/`docker-compose.yml`. Сесія
агента для цього відкривалась у самому чужому проєкті, а `git status` і подібні виклики
працювали з його `.git/config`.

P10 додав у ядро сімейства процедуру `project-onboarding` (ADR ядра `0002`,
`docs/ai/onboarding.md`): read-only inventory через загартований git (без `status`, `archive`,
`checkout`; `core.fsmonitor`, hooks і фільтри цілі не виконуються), контрольований export,
перевірка ізоляції Docker до старту, `docs/onboarding/REPORT.md` з квитанцією і моделлю
власності блоків, адаптація лише через `onboarding.py apply --plan` з очікуваними хешами.
Сесія агента ніколи не стартує в цілі, поки триває аудит.

Тримати поруч другий, слабший survey у `/adopt` означало б два джерела правди про той самий
проєкт і аудит, що виконується в недовіреному каталозі. Рецензія плану P10 (№2) показала ще
одну проблему: звіт тієї самої ревізії й чисте дерево не можуть бути одночасно — після коміту
звіту HEAD уже інший.

## Рішення

1. **`/adopt --report <шлях>`** — обов'язковий аргумент: `REPORT.md` від `project-onboarding`
   з квитанцією `.receipt.json` поруч (зазвичай закомічений `docs/onboarding/REPORT.md`; копія
   з run-каталогу теж підходить). Без звіту → STOP з інструкцією запустити `project-onboarding`.
2. **Правило відповідності.** `revision` із квитанції — повний SHA коміту, предок HEAD
   (`git merge-base --is-ancestor`), а `git diff --name-only <rev>..HEAD` торкається лише
   `docs/onboarding/**`, `docs/project-state/project.json` і `*.onboarding-proposed`. Інакше
   → STOP: проєкт змінився після аудиту, звіт треба оновити. Так цикл «adapt → коміт → adopt»
   замикається.
3. **Послідовність:** `project-onboarding` (аудит, adapt) з checkout'у, де вже є ядро →
   перегляд і коміт/PR користувача в чужому проєкті → `/adopt --report` у сесії Claude Code в чужому
   проєкті, запущеній як `claude --add-dir <checkout claude-django>`: доданий checkout дає команду,
   агента `template-sync` і скрипти (`$TEMPLATE/scripts/ai/… --root .`), бо в чужому проєкті
   `scripts/ai/` немає.
4. **Layout survey, adaptation notes і пункти ADR `0027`** беруться зі звіту: розташування
   (`windows-mount` → чек-лист перенесення першим follow-up), профілі стеку, settings, тести,
   CI, ризики, ролі документації, архітектурна карта. Лише дві перевірки, яких звіт не має
   (`.dockerignore` у build-контексті кожного Dockerfile зі звіту, `pytest-xdist` у
   dev-залежностях), лишаються read-only перевірками в `/adopt`. `template-sync` у режимі adopt
   приймає звіт і власного survey не робить.
5. **D17:** ціль на `/mnt/*` без `ALLOW_MNT_SESSION=1` → STOP (те саме правило, що в
   `onboarding.py apply`).
6. Без змін: адитивність, `*.adopt-proposed`, lineage `mode: adopt`, PR-only, `--dry-run`.
   Набір файлів adopt (уточнення 2026-12-02, приймання P10 (d)) — той самий явний інвентар, що
   й у `install.sh`, через `scripts/seed_preflight.py --adopt`: ядро з квитанцією
   `docs/ai/core-source.json`, адаптери, launchers, Git-хуки, policy-хуки і скрипти воріт.
   Ручний список adopt mode не містив `scripts/ai/*`, хоча хуки `settings.json` і
   `.codex/hooks.json` їх викликають; fail-closed хуки в адоптованому проєкті блокували б кожен
   інструмент. Риштування `/bootstrap` у `templates/` (крім `templates/ai/`) не копіюється.
7. `/doctor` (`foreign-django`), `/bootstrap` (guard Mode B), `docs/ai/rules/workflow.md`,
   README і `docs/reference/inventory.md` вказують на onboarding перед adopt.

## Відоме обмеження

**`/adopt` існує лише в Claude Code до P12.** Це команда `.claude/commands/adopt.md` і агент
`template-sync`, а не переносний workflow з `docs/ai/catalog.json`, тож Codex skill для неї не
генерується. `project-onboarding` доступний в обох runtime; у Codex чужий Django-проєкт можна
аудитувати й адаптувати, але приєднання конфігу виконується в Claude Code. Перенесення adopt у
переносні workflows і adopt для React і contract — P12.

## Наслідки

- Один аудит чужого проєкту — у ядрі, з тими самими гарантіями для Claude і Codex; `/adopt`
  стає тоншим, а сесія в чужому проєкті відкривається лише після аудиту й перегляду звіту.
- `/adopt` без звіту більше не працює — це свідомий злам старого сценарію (`/adopt [url|ref]`).
- Застарілий звіт (код змінився після аудиту) блокує adopt, доки `project-onboarding` не
  оновить звіт; блоки агента в повторному звіті зберігаються (модель власності ядра).
