<p align="center">
  <img src="assets/readme/hero.svg" alt="GitHub-AI-MCP — локальное управление AI-разработкой; Python 3.12+, Windows, MCP, MIT, v1.0.2" width="100%">
</p>

# GitHub-AI-MCP

<p align="center">
  <a href="https://glama.ai/mcp/servers/fireaideveloper/GitHub-AI-MCP"><img src="https://glama.ai/mcp/servers/fireaideveloper/GitHub-AI-MCP/badges/score.svg" alt="GitHub AI MCP — оценка качества и поддержки на Glama"></a>
  <a href="https://pypi.org/project/github-ai-mcp/"><img src="https://img.shields.io/pypi/v/github-ai-mcp?label=PyPI" alt="PyPI version"></a>
  <a href="https://registry.modelcontextprotocol.io/v0.1/servers?search=io.github.fireaideveloper%2Fgithub-ai-mcp"><img src="https://img.shields.io/badge/MCP-Official%20Registry-5B5BD6" alt="Official MCP Registry"></a>
  <a href="https://mcpservers.org/servers/fireaideveloper/github-ai-mcp"><img src="https://mcpservers.org/badge.svg" alt="Listed on MCPServers.org" /></a>
  <a href="https://mcprush.com/fireaideveloper/github-ai-mcp"><img src="https://img.shields.io/badge/MCPRush-Listed-34D399" alt="Listed on MCPRush" /></a>
  <a href="https://github.com/mcpHQ/awesome-mcp-servers/pull/1122"><img src="https://img.shields.io/badge/mcpHQ-Merged-8957E5?logo=github" alt="mcpHQ catalog contribution merged" /></a>
  <a href="https://github.com/Sagargupta16/awesome-mcp-servers/pull/610"><img src="https://img.shields.io/badge/Awesome_MCP-Merged-8957E5?logo=github" alt="Sagargupta16 catalog contribution merged" /></a>
  <a href="https://launchmcp.co/mcp/servers/fireaideveloper/github-ai-mcp?utm_source=badge&amp;utm_medium=referral" target="_blank" rel="nofollow noopener noreferrer"><img src="https://launchmcp.co/featured-badge.png?v=1" alt="Featured on Launch MCP" width="200" height="52"></a>
</p>

<p align="center"><strong>AI-разработка на GitHub с локальной проверкой и контролируемой публикацией.</strong></p>
<p align="center">
  <a href="README.md">English</a> ·
  <a href="docs/QUICKSTART_RU.md">Быстрый старт</a> ·
  <a href="docs/USER_GUIDE_RU.md">Руководство</a> ·
  <a href="docs/API_REFERENCE.md">API</a> ·
  <a href="docs/SECURITY_MODEL.md">Безопасность</a> ·
  <a href="LICENSE">MIT</a>
</p>

---

GitHub-AI-MCP — настольное приложение и сервер Model Context Protocol для управляемой работы AI с GitHub. Оно объединяет локальную проверку изменений, защиту учётных данных, диагностику и управление фоновыми службами. Встроенной языковой модели нет; для локальных операций Git/MCP ключ OpenAI API не требуется.

**Дистрибутивы:** Python-пакет на PyPI для CLI/MCP и отдельный `GitHub-AI-MCP.exe` для Windows. Пользователю готового EXE не нужно отдельно устанавливать Python или Git.

## Быстрый старт

### Установка из PyPI (CLI / MCP)

Требуются Python 3.12+, Git и системное хранилище учётных данных. Для приватных Git-операций также нужен GitHub CLI (`gh`). Python-пакет не включает Windows EXE, Git или tunnel-client.

С установленным [uv](https://docs.astral.sh/uv/):

```bash
uvx github-ai-mcp==1.0.2 init
uvx github-ai-mcp==1.0.2 serve
```

Либо в активированном виртуальном окружении Python:

```bash
python -m pip install github-ai-mcp==1.0.2
github-ai-mcp init
github-ai-mcp serve
```

Команда `init` нужна только при первой настройке; существующий конфиг не перезаписывайте. До запуска настройте список разрешённых репозиториев и при необходимости выполните локальный `github-ai-mcp login` (или `uvx github-ai-mcp==1.0.2 login`). По умолчанию — READ_ONLY, без разрешённых репозиториев и прав записи.

Пример конфигурации локального MCP-клиента (при наличии uvx в PATH):

```json
{"mcpServers":{"github-ai-mcp":{"command":"uvx","args":["github-ai-mcp==1.0.2","serve"]}}}
```

Не добавляйте токены в JSON клиента и не открывайте loopback HTTP или приватный туннель публично. [Подключение MCP](docs/MCP_CONNECTION.md) · [Модель безопасности](docs/SECURITY_MODEL.md) · [Релизы](https://github.com/fireaideveloper/GitHub-AI-MCP/releases).

### Windows EXE

[![Начать — подготовка, сборка, настройка и подключение](assets/readme/quickstart-ru.svg)](docs/QUICKSTART_RU.md)

**[Открыть пошаговую инструкцию Windows →](docs/QUICKSTART_RU.md)** · [English version](docs/QUICKSTART_EN.md)

| Ваша цель | С чего начать |
| --- | --- |
| Собрать собственный EXE | [Инструменты, загрузки и vendor](docs/QUICKSTART_RU.md) |
| Работать с GitHub локально | [Первый запуск и авторизация](docs/QUICKSTART_RU.md#4--первый-запуск-и-доступ-к-github) |
| Подключить ChatGPT приватно | [Secure MCP Tunnel](docs/QUICKSTART_RU.md#5--создайте-необязательный-приватный-secure-mcp-tunnel) |

Для локальной работы туннель необязателен. Текущий сборщик требует все vendor-компоненты; наличие публичного EXE зависит от релиза и лицензионной проверки.

## Возможности

| Компонент | Назначение |
| :--- | :--- |
| **MCP** | Локальный stdio, защищённый loopback HTTP, опциональный официальный приватный туннель с существующим профилем. |
| **Проверка изменений** | Предпросмотр и привязка одобрения к конкретному снимку изменений. |
| **Git** | Один действительно изменённый путь на коммит; проверка итогового дерева. |
| **Политика доступа** | Разрешённые репозитории и пути, проверка секретов, контролируемые push и PR. |
| **Интерфейс** | Настройки, диагностика, фоновые службы, трей и опциональный автозапуск Windows. |
| **Восстановление** | Сохранение состояния заданий, сверка Git-ссылок и метаданные аудита. |

## Архитектура

![MCP-клиенты, локальный сервис, политики, Git CLI и GitHub API](assets/readme/architecture.svg)

GUI и CLI используют общий сервис. Локальный HTTP и stdio через туннель независимы. Туннель необязателен и требует существующего авторизованного профиля поставщика. Подробнее: [архитектура](docs/ARCHITECTURE.md), [подключение MCP](docs/MCP_CONNECTION.md).

## Процесс изменений

![Планирование, предпросмотр, одобрение, коммиты, проверка и публикация](assets/readme/workflow.svg)

Движок фиксирует желаемое дерево, проверяет каждый коммит и итоговый результат. Для публикации дополнительно необходимы настроенные проверки, права и соответствие ожидаемому состоянию удалённой ветки. Приложение запрещает push в основную ветку и force-push, не создаёт пустых коммитов и искусственных дат. Подробнее: [семантика коммитов](docs/COMMIT_SEMANTICS.md).

## Безопасность

![Политика репозиториев, локальные одобрения, изоляция секретов и восстановление](assets/readme/security.svg)

Учётные данные хранятся в системном хранилище, HTTP использует отдельный токен и привязан к loopback. MCP не предоставляет изменения административных настроек или одобрений. Настроенные команды выполняются на хосте, **не в песочнице**; локальный пользователь ОС — доверенная сторона. Обнаружение секретов эвристическое. См. [модель безопасности](docs/SECURITY_MODEL.md) и [SECURITY.md](SECURITY.md).

## Сборка на Windows

> [!IMPORTANT]
> Это исходный проект. Нативная Windows-сборка и живые проверки GitHub/туннеля не были выполнены при исходной Linux-поставке. Успешные тесты исходников не являются сертификацией Windows. См. [чек-лист](docs/WINDOWS_SMOKE_TEST.md).

1. Подготовьте одобренные Git, GitHub CLI и официальный tunnel-client по [инструкции сборки](docs/RELEASE_BUILD.md). Бинарники не входят в исходный архив; при их отсутствии сборка намеренно завершается ошибкой.
2. Выполните в PowerShell из корня репозитория:

```powershell
uv sync --frozen --extra gui --extra dev
uv pip install --python .venv/Scripts/python.exe -r launcher/build-requirements.txt
.venv/Scripts/python.exe scripts/build.py
```

Внешний набор runtime можно указать через `--runtime-dir C:/approved-runtime`. Результат — только `dist\GitHub-AI-MCP.exe`, без установщиков, дополнительных ZIP и отчётов.

## Запуск

Откройте EXE двойным щелчком и настройте необходимые службы через Setup. Автозапуск включается по желанию пользователя и использует одну запись HKCU Run. После переноса EXE повторно включите автозапуск и исправьте MCP-команду профиля туннеля. Для полной остановки служб используйте Exit, а не только закрытие окна.

Программы из дистрибутива извлекаются автоматически во временную папку PyInstaller; настройки, база и журналы находятся в `%LOCALAPPDATA%\GitHub-AI-MCP`. Секреты остаются в системном хранилище.

| Задача | Команда / инструкция |
| :--- | :--- |
| Запуск из исходников | `.venv/Scripts/python.exe -m github_ai_mcp.desktop.entry` |
| Тесты | `uv run --frozen --extra gui --extra dev pytest -q` |
| Диагностика EXE | `GitHub-AI-MCP.exe --cli --config <path> doctor` |
| Подключение MCP | [Инструкция](docs/MCP_CONNECTION.md) |

EXE не открывает консоль: вывод CLI необходимо перенаправить или захватить. Начинайте с режима чтения; работающий туннель сам по себе не подтверждает доступность удалённого MCP.

## Документация

| Для пользователя | Для разработчика |
| :--- | :--- |
| [Руководство RU](docs/USER_GUIDE_RU.md) · [EN](docs/USER_GUIDE_EN.md) | [Архитектура](docs/ARCHITECTURE.md) |
| [Подключение MCP](docs/MCP_CONNECTION.md) | [Справочник API](docs/API_REFERENCE.md) |
| [Сборка](docs/RELEASE_BUILD.md) | [Семантика коммитов](docs/COMMIT_SEMANTICS.md) |
| [Диагностика](docs/TROUBLESHOOTING_RU.md) | [Модель безопасности](docs/SECURITY_MODEL.md) |
| [Авторизация GitHub](docs/GITHUB_AUTH.md) | [Имена веток](docs/BRANCH_NAMING.md) |
| [Проверка Windows](docs/WINDOWS_SMOKE_TEST.md) | [Лицензии компонентов](docs/LICENSE_COMPLIANCE.md) |

## Сообщество и обратная связь

Попробовали GitHub-AI-MCP? Расскажите об опыте сборки Windows или настройки MCP в [теме обратной связи](https://github.com/fireaideveloper/GitHub-AI-MCP/issues/8). Предложения и воспроизводимые ошибки можно оставлять в [Issues](https://github.com/fireaideveloper/GitHub-AI-MCP/issues).

Если проект оказался полезен, поставьте ему звезду на GitHub. Не публикуйте ключи, данные приватных репозиториев и необработанные журналы.

## Участие в проекте и лицензия

[Правила участия](CONTRIBUTING.md) · [История изменений](CHANGELOG.md) · [MIT](LICENSE). Сторонние компоненты имеют собственные лицензионные условия.

---

<p align="center"><sub>GitHub-AI-MCP · Локальный контроль. Явное одобрение. Проверяемые изменения.</sub></p>
