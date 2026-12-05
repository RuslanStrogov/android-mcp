# android-mcp

> MCP-сервер для управления Android-устройствами из ИИ-агентов.
> Написан с нуля: async, мультидевайс, агент **видит экран**, approval-gate на опасные действия.

[![CI](https://img.shields.io/github/actions/workflow/status/RuslanStrogov/android-mcp/ci.yml?branch=main&label=CI)](.github/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Python](https://img.shields.io/badge/python-3.11%2B-blue.svg)](https://www.python.org/)

## Что это

`Model Context Protocol` (MCP) — открытый стандарт, по которому ИИ-клиент
(Claude Desktop, Claude Code, Cursor, Cline, VS Code, **Hermes Agent** и др.)
подключает внешние инструменты. Этот сервер даёт агенту полноценный доступ к
Android-устройству: скриншоты, UI-дерево, жесты, ввод, управление приложениями.

Работает через `adb` — **на телефоне ставить ничего не нужно**.

## Что уже работает

| Инструмент MCP | Описание |
|----------------|----------|
| `device_list` | Список подключённых устройств (USB или wireless ADB): серийник, состояние, модель |
| `screenshot` | Скриншот экрана, возвращается **как изображение PNG** (модель видит экран напрямую), опционально `serial` |

## В планах (roadmap)

- 🖱️ Жесты: tap, swipe, long-press, drag, multi-touch (через `sendevent`)
- ⌨️ Ввод текста, аппаратные кнопки, макросы (`unlock`, `home`, `back`…)
- 🤖 Управление приложениями: install / start / stop / uninstall / list
- 🏪 Поиск и загрузка APK из RuStore и F-Droid
- 📱 Мультидевайс и wireless ADB (`pair` / `connect`)
- 🔒 Approval-gate на опасные операции

## Статус

🚧 **В разработке.** Активная работа — см. [`PLAN.md`](PLAN.md).

- [x] Этап 0 — каркас, план, CI
- [ ] Этап 1 — MVP
- [ ] Этап 2 — жесты и макросы
- [ ] Этап 3 — приложения и магазины
- [ ] Этап 4 — безопасность и мультидевайс
- [ ] Этап 5 — релиз

## Установка

```bash
git clone https://github.com/RuslanStrogov/android-mcp.git
cd android-mcp
python -m venv .venv && . .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -e .
```

Требования: Python 3.11+, `adb` (Android platform-tools), устройство с включённой
отладкой по USB или Wi-Fi.

Wireless ADB (на телефоне включить «Отладка по Wi-Fi»):

```bash
adb pair <ip>:<pair-port>      # код покажет телефон
adb connect <ip>:<port>
```

### Переменные окружения

| Переменная | По умолчанию | Описание |
|------------|--------------|----------|
| `ANDROID_MCP_ADB` | `adb` | Путь к бинарнику `adb` |
| `ANDROID_MCP_SERIAL` | *(пусто)* | Серийник устройства по умолчанию (если подключено несколько) |
| `ANDROID_MCP_ADB_TIMEOUT` | `30` | Таймаут вызова adb, секунды |

## Подключение к клиенту

```jsonc
// вариант 1 — после pip install -e .
{
  "mcpServers": {
    "android": { "command": "android-mcp" }
  }
}

// вариант 2 — запуск модулем из исходников
{
  "mcpServers": {
    "android": {
      "command": "python",
      "args": ["-m", "android_mcp"],
      "env": { "ANDROID_MCP_SERIAL": "R58M123456X" }
    }
  }
}
```

## Архитектура

См. [`PLAN.md`](PLAN.md) и [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md).

## Лицензия

[MIT](LICENSE) © Ruslan Strogov
