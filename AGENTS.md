# AGENTS.md — Public portfolio — Codex

Инструкции для Codex в этой папке. Пути ниже относительны к ней; команды выполняются из корня соответствующего Git-репозитория.

Общий контракт и источники описаны в [CLAUDE.md](CLAUDE.md). При изменении страниц или медиа проверь затронутые манифесты и их потребителей.

## Рабочий контракт

- This is an independent public repository. Only approved public copy and media belong here; keep private source materials and operator notes outside it.
- Review main, v2, en and agency together when changing shared assets. The English manifest is maintained manually. The main, v2 and agency manifests come from their respective source workflows.
- A manifest reference is a delivery dependency. Keep full video, preview and poster consistent; do not remove assets based on size or duplication alone.
- Push to the publishing branch can publish the site. Require authorization covering publication and verify Pages separately from the local preview.

## Проверка

Для ревизии доступности и поведения открой [web-design-guidelines](.claude/skills/web-design-guidelines/SKILL.md). Правила входят в состав навыка. Для проверки клавиатуры, диалогов и плеера в локальном предпросмотре используй [playwright-cli](.claude/skills/playwright-cli/SKILL.md).

Parse [main](videos/manifest.json), [v2](v2/manifest.json), [en](en/manifest.json) and [agency](agency/projects.json) and check their local media paths. For UI and media changes, inspect playback, posters, dialogs and routes on desktop and mobile. Preserve `noindex` on v2, en and agency. Run `git diff --check`.
