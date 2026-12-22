# 0031 — База плагінів і MCP за D24: `superpowers` — персональний, pins у `.mcp.json`, ключ context7 через `env`

- Статус: прийнято (змінює ADR `0011` і `0024`; обидва лишаються історією)
- Дата: 2026-12-10 (P12 W1, план v2)
- Відображає: рішення сімейства D24 (ГП §21.1, варіант B); contract — ADR `0012`, React — ADR `0032`

## Контекст

ADR `0011` і `0024` зробили `superpowers@claude-plugins-official` частиною committed-бази
(`.claude/settings.json` `enabledPlugins`). Шаблон тим часом отримав власні нейтральні
процедури (`docs/ai/workflows/`) і ролі (`docs/ai/catalog.json`), які працюють без жодного
плагіна (ГП §13.3); скіли `superpowers` (brainstorming, writing-plans) — особисті звички
роботи, а не вимога проєкту. Сесійна модель була закріплена як `"model": "opusplan"`, хоча
D22.3 лишає вибір моделі сесії користувачу.

`.mcp.json` запускав `ghcr.io/github/github-mcp-server` і `@upstash/context7-mcp` без версій,
а ключ context7 передавав аргументом `--api-key ${CONTEXT7_API_KEY}` (видно в списку процесів
і журналах).

## Рішення

1. **Committed-база:** `github@claude-plugins-official`, `context7@claude-plugins-official`,
   `playwright@claude-plugins-official` (є браузерний E2E — агент `qa`) у `.claude/settings.json`
   `enabledPlugins`.
2. **Персональні плагіни:** `superpowers`, `engineering@knowledge-work-plugins`, `claude-hud` —
   лише в налаштуваннях користувача. `/plugins` і `/config-check` показують їх як персональні,
   а не як відсутні.
3. **`.mcp.json` — закріплений fallback,** ніколи разом із плагіном для того самого MCP:
   `ghcr.io/github/github-mcp-server:v2.3.0`, `@upstash/context7-mcp@4.9.8`. Pins змінюються
   лише з релізом шаблону (reviewable diff).
4. **Секрети — через середовище:** `GITHUB_PERSONAL_ACCESS_TOKEN` і `CONTEXT7_API_KEY` — з
   `.env` (gitignored); context7 читає ключ з `env`, аргументу `--api-key` більше немає.
5. **Модель сесії не закріплюється:** `"model"` прибрано з `.claude/settings.json` (D22.3);
   ролі оголошують `effort` (`docs/ai/model-effort.md`, ADR ядра `0004`).
6. **Ядро не залежить від плагінів:** кожен гейт, процедура й роль працюють без плагінів;
   плагіни додають лише MCP-інструменти.

## Наслідки

- **+** Одна база в трьох шаблонах; тексти (`environment.md` Scope 2, `mcp-stack.md`,
  `/bootstrap` крок 6, `/plugins`, `/config-check`, `docs/reference/inventory.md`), settings і
  `.mcp.json` узгоджені.
- **+** Відтворювані MCP-сервери; ключа немає в аргументах процесу.
- **−** Хто користувався `superpowers` з проєкту, ставить його особисто
  (`/plugin install superpowers@claude-plugins-official`).
- **−** Pins старіють; оновлюються разом із релізами шаблону.
- **NOT_VERIFIED:** свіжий derived-проєкт показує базу D24 у `/plugin`, context7 стартує з
  ключем з `env` — ручне приймання W1 (e).
