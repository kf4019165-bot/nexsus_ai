# Nexus AI Official Modules & Skills Catalog

Репозиторий официальных модов и модульных скиллов Nexus (`SKILL.md`, `https://github.com/kf4019165-bot/nexsus_ai`), совместимый с `PINNED_GITHUB_REPO` в `nexus_app/mod_router.py`.

## Структура каталога
- `manifest.json` — индекс для `_fetch_remote_manifest()` и каталога в клиенте.
- `registry.json` — расширенный реестр с версиями, уровнями `L1–L5`, `task_type`, `allowed_tools` и `sha256`.
- `skills/<skill_name>/SKILL.md` — модули Nexus с YAML frontmatter.

## Правила безопасной публикации
1. Каждый скилл обязан проходить статический сканер `scan_mod_security()` без предупреждений (запрещены `eval()`, `exec()`, `os.system()`, `shell=True`, доступ к `.env`/`.vault_secret`, а также prompt-injection паттерны).
2. Для каждого скилла явно указываются минимальные права (`allowed-tools`), `task_level` (`1–5`), `task_type` и `dependencies`.
3. При отсутствии внешних зависимостей скилл должен корректно переходить в статус `degraded` (`needs_deps`) без падения клиента.
