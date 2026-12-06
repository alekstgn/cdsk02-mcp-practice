# ACCEPTANCE — практика MCP: Yonote + GitHub (CDsk02)

Дата: 2026-12-05. Реальные сервисы: Yonote (пространство zerocoder-alexey) и GitHub
(аккаунт alekstgn). Токены — в переменных окружения/.env; на скриншотах и в файлах
секретов нет.

## Yonote (MCP yonote-mcp, STDIO)

| # | Проверка | Результат |
|---|---|---|
| 1 | Аккаунт зарегистрирован, email подтверждён по ссылке из письма | OK |
| 2 | Пространство zerocoder-alexey создано | OK |
| 3 | API-токен создан (Настройки → Токены API, имя mail-triage-homework), сохранён в .env | OK |
| 4 | MCP-сервер собран (dist/index.js) и отвечает на tools/list (56+ инструментов) | OK |
| 5 | Коллекция «Quiet Light — база знаний» создана через collections_create | OK |
| 6 | 6 страниц созданы через documents_create (publish), перечитаны documents_info | OK |
| 7 | Страница «Обзор» открыта в браузере: содержание соответствует задаче | OK (скриншот) |
| 8 | Портфолио: таблица «проект — задача — результат — изображение — ссылка»; изображение — вручную (MCP-загрузка недоступна) | OK |

## GitHub (официальный MCP, Streamable HTTP)

| # | Проверка | Результат |
|---|---|---|
| 9 | initialize/tools/list — сервер отвечает (api.githubcopilot.com/mcp/) | OK |
| 10 | get_me — подключён аккаунт alekstgn | OK |
| 11 | get_file_contents — чтение README учебного репо mail-triage-skill | OK |
| 12 | Запись: create_repository cdsk02-mcp-practice | OK |
| 13 | Запись: create_or_update_file mcp-check.md + перечитывание | OK |
| 14 | Профильный README alekstgn/alekstgn сохранён без изменений (существующее содержание) | OK |
| 15 | Секреты: в конфиге только имя переменной (bearer_token_env_var); в файлах и на скриншотах токенов нет | OK |

## Что НЕ проверялось

- GUI Codex (Settings → MCP servers): подключение выполнено конфиг-файлом и
  драйвером MCP по тому же протоколу (STDIO/HTTP)
- Playwright MCP: в базовый вариант практики не входит (серверы описаны в разборе)
- Загрузка изображений через MCP Yonote: недоступна по возможностям сервера —
  изображение портфолио помечено «вставить вручную»

## Ручная сверка (выполнена)

- Открыть https://zerocoder-alexey.yonote.ru/doc/gEvyxKRFHc — заголовок «Обзор», 6
  страниц в коллекции
- Открыть https://github.com/alekstgn/cdsk02-mcp-practice — файл mcp-check.md
- Открыть https://github.com/alekstgn — профиль без изменений курса
