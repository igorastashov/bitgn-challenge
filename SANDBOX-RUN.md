# Запуск sandbox-агента BitGN (краткий порядок работ)

## Что изменилось после обновления upstream (sample-agents)

- Папка **`sandbox/py` переименована в `sandbox-py`** — все команды и пути ниже используют новое имя.
- В репозитории sample появились **исходные protobuf**: каталог **`proto/bitgn/`** (`harness.proto`, `vm/mini.proto`, `vm/pcm.proto`) — для чтения контракта; Python по-прежнему тянет готовые пакеты с Buf Registry из `pyproject.toml`.
- Добавлен второй пример **`pac1-py`** — тот же стиль harness, но бенчмарк **`bitgn/pac1-dev`** и рантайм **PCM** (`bitgn.vm.pcm`), не mini-sandbox. Стартовать с него необязательно; сначала логично **`sandbox-py`**.
- В **`sandbox-py`** и **`pac1-py`** есть **`Makefile`** (`make sync`, `make run`, `make task`).
- Версии Buf SDK в **`pyproject.toml`** подняты (например connect/protobuf пины новее).

---

## Установка `uv` на Windows и PATH

1. **Поставить uv** (один раз), в PowerShell:

   ```powershell
   irm https://astral.sh/uv/install.ps1 | iex
   ```

   По умолчанию бинарники попадают в **`%USERPROFILE%\.local\bin`** (у тебя: `C:\Users\igora\.local\bin`).

2. **Добавить в PATH** (иначе в Git Bash будет `uv: command not found`):

   - **Постоянно:** «Параметры» → «О системе» → «Дополнительные параметры» → «Переменные среды» → в **PATH** пользователя добавить `C:\Users\igora\.local\bin` (подставь свой профиль при необходимости). Закрыть и снова открыть терминал.
   - **Только текущая сессия Git Bash:**

     ```bash
     export PATH="$HOME/.local/bin:$PATH"
     ```

   - **Только текущая сессия PowerShell:**

     ```powershell
     $env:Path = "$env:USERPROFILE\.local\bin;$env:Path"
     ```

3. **`make` не обязателен:** в Git Bash часто нет `make` — используй **`uv sync`** и **`uv run python main.py`** вместо `make sync` / `make run`.

4. **`.env` лежит в корне репо**, а не в `sandbox-py`. Если ты уже в `external/sample-agents/sandbox-py`:

   ```bash
   set -a && source ../../../.env && set +a
   ```

   **Частая ошибка:** путь `../../.env` из `sandbox-py` ведёт в `external/sample-agents`, файла там нет — `source` молча не сработает, и дальше `uv run` пойдёт **без ключей / со старым `MODEL_ID` из окружения**. Перед запуском имеет смысл проверить:

   ```bash
   echo "$MODEL_ID"
   test -n "$OPENAI_API_KEY" && echo "OPENAI_API_KEY ok" || echo "OPENAI_API_KEY пусто"
   ```

5. Если **`uv sync` падает при скачивании Python** (`connection reset`, `Invalid tar file`) — чаще всего обрыв сети или антивирус. Повтори **`uv sync`**; при необходимости очисти кэш интерпретаторов и попробуй снова: `uv python dir` (папка кэша в `%APPDATA%\uv\python`). Либо поставь **Python 3.14** вручную и укажи: `set UV_PYTHON=C:\path\to\python3.14.exe` перед `uv sync` ([документация uv](https://docs.astral.sh/uv/)).

6. Если **`uv sync` даёт 403** на пакеты с **`buf.build/gen/python`** — нужен **вход в Buf Schema Registry** (это не ключ BitGN-челленджа). См. следующий раздел.

---

## Установка `buf` и `buf registry login` (Windows + Git Bash)

Ошибка **`bash: buf: command not found`** значит, что **Buf CLI** не в `PATH`. Это отдельная утилита от `uv`.

### Шаг 1 — установить Buf (один раз)

В **PowerShell** (не обязательно в Git Bash):

```powershell
winget install --id bufbuild.buf -e --accept-source-agreements --accept-package-agreements
```

(Альтернатива: [Scoop](https://scoop.sh/) — `scoop install buf`.)

### Шаг 2 — чтобы Git Bash видел `buf`

После `winget` Windows обновляет PATH; **полностью закрой все окна Git Bash** и открой новое. Проверка:

```bash
buf --version
```

Если команды всё ещё нет, добавь каталог с `buf.exe` в PATH **на эту сессию**. У `winget` он обычно лежит так (имя папки может чуть отличаться — посмотри в проводнике под `%LOCALAPPDATA%\Microsoft\WinGet\Packages\`):

```bash
export PATH="$PATH:/c/Users/ВАШ_ЛОГИН/AppData/Local/Microsoft/WinGet/Packages/bufbuild.buf_Microsoft.Winget.Source_8wekyb3d8bbwe/buf/bin"
buf --version
```

Подставь свой логин Windows вместо `ВАШ_ЛОГИН` (у тебя на машине путь вида `...\igora\...`).

### Шаг 3 — войти в Buf (откроется браузер)

```bash
buf registry login
```

Подтверди вход на [buf.build](https://buf.build). На Windows учётные данные для `pip`/`uv` попадают в файл **`%USERPROFILE%\_netrc`** ([документация Buf](https://buf.build/docs/bsr/authentication/)).

### Шаг 4 — снова зависимости и запуск

```bash
export PATH="$HOME/.local/bin:$PATH"   # uv, если ещё не в PATH
cd /d/__projects__/bitgn-challenge/external/sample-agents/sandbox-py
uv sync
set -a && source ../../../.env && set +a
uv run python main.py
```

### Вариант без `buf` в консоли

1. Зайди на [buf.build/settings/user](https://buf.build/settings/user) → **Create New Token**.
2. В Git Bash перед `uv sync`:

   ```bash
   export BUF_TOKEN="вставь_токен_сюда"
   ```

   Токен не коммить; при желании держи его в `.env` как `BUF_TOKEN=...` (файл уже в `.gitignore`) и делай `source ../../../.env`.

Если после логина всё ещё **403**, возможен **гео-блок IP** со стороны Buf — тогда пробуют другую сеть/VPN ([раздел про IP в доках Buf](https://buf.build/docs/bsr/authentication/)).

---

## Секреты: как хранить и откуда подтягивать

- **Никогда не коммить** ключи в Git. Файл **`.env` в корне `bitgn-challenge`** у тебя уже в **`.gitignore`** — так и оставляй; перед пушем проверяй `git status`, что `.env` не попал в индекс.
- **Важно:** Python sample **сам не читает** `.env` из корня проекта. Перед `uv run` нужно **экспортировать переменные в shell** (см. ниже) или положить `.env` рядом с `main.py` и подгружать вручную / через обёртку.
- **Где код sandbox:** `external/sample-agents/sandbox-py/` (сабмодуль).

### Переменные для прямого OpenAI

- `OPENAI_API_KEY`

### Переменные для OpenRouter (совместимый OpenAI API)

Код в `sandbox-py/agent.py` создаёт клиент через **`openai-python`**: достаточно env, без `@openrouter/sdk` (он для JS).

- `OPENAI_BASE_URL=https://openrouter.ai/api/v1`
- `OPENAI_API_KEY` — ключ OpenRouter **или** отдельно `OPENROUTER_API_KEY` (если задан, он важнее для ключа).
- `MODEL_ID` — slug модели на OpenRouter (переключение без правок кода).
- По желанию для OpenRouter: `OPENROUTER_HTTP_REFERER`, `OPENROUTER_X_TITLE`.

**Модель и structured output (`parse`):** sample по умолчанию вызывает `client.beta.chat.completions.parse(...)` с pydantic-схемой `NextStep`. Это жёстче, чем «модель в целом умеет JSON»:

- У **бесплатных** роутов часто другой набор `supported_parameters` на OpenRouter; ответ может ломать `parse` — шаг завершится **ошибкой** (в `agent.py` нет повторного запроса с «исправь JSON»).
- Для режима **только `parse`** (по умолчанию, без `AGENT_LLM_JSON_ONLY`) на практике стабильно подходят slug’и вроде **`openai/gpt-4.1-mini`**, **`openai/gpt-4.1`**, **`openai/gpt-4o-2024-08-06`** (проверяй биллинг на OpenRouter).
- Отдельные модели (например, часть **Qwen** на free) могут давать ответ, с которым **openai-python** падает при `parse` (`TypeError` и т.п.) — смени модель или включи **`AGENT_LLM_JSON_ONLY=1`**.

Список моделей с явной поддержкой `structured_outputs` на OpenRouter: [models с фильтром](https://openrouter.ai/models?order=newest&supported_parameters=structured_outputs).

Пример строк в `.env`:

```bash
OPENAI_BASE_URL=https://openrouter.ai/api/v1
OPENAI_API_KEY=<openrouter-key>
# стабильный parse под sample (пример; подставь свой slug и смотри цену на OpenRouter)
MODEL_ID=openai/gpt-4.1-mini
# опционально: дешевле на «капризных» моделях — один запрос на шаг, JSON в тексте (не «чистый» parse)
# AGENT_LLM_JSON_ONLY=1
```

**Замечание:** многие модели на OpenRouter **не** дают ответ, который стабильно разбирается под `parse`. Тогда либо другой **`MODEL_ID`**, либо **`AGENT_LLM_JSON_ONLY=1`** — один запрос на шаг и разбор JSON из текста (без `beta.chat.completions.parse`).

### Подтянуть корневой `.env` в Git Bash

Из корня `bitgn-challenge`:

```bash
set -a
source .env
set +a
cd external/sample-agents/sandbox-py
uv run python main.py
```

(В `.env` не должно быть пробелов вокруг `=`. Для OpenRouter добавь в тот же файл строку `OPENAI_BASE_URL=...`.)

### Windows PowerShell (разовый запуск)

```powershell
cd D:\__projects__\bitgn-challenge\external\sample-agents\sandbox-py
$env:PATH = "$env:USERPROFILE\.local\bin;$env:PATH"
Get-Content D:\__projects__\bitgn-challenge\.env | ForEach-Object {
  if ($_ -match '^\s*#' -or $_ -match '^\s*$') { return }
  $p = $_ -split '=', 2
  if ($p.Count -eq 2) { Set-Item -Path ("Env:" + $p[0].Trim()) -Value $p[1].Trim() }
}
uv run python main.py
```

(Ключ лучше не вставлять в командную строку вручную — держи его в `.env` и подгружай как выше.)

---

## Как гонять тесты (бенчмарк)

- **Все задачи** `bitgn/sandbox` (как на платформе — последовательно):

  ```bash
  uv run python main.py
  ```

- **Одна задача** (быстрая отладка модели / промпта):

  ```bash
  uv run python main.py t01
  ```

В конце печатается таблица `t01: 0.xx` … и **`FINAL: …%`**. Нули по задаче не обязательно значат «сломался API» — часто это **политика оценки**: неверный ответ, лишние изменения в vault, неверные ссылки в `grounding_refs`. Пример из логов: агент **удалил `AGENTS.MD`**, хотя инструкция требовала только ответить — грейдер вернул что-то вроде `unexpected change FileDeleted` и **0.00**.

---

## Пошагово: что делать дальше (после merge сабмодуля)

1. **Убедиться, что сабмодуль на нужном коммите** (уже сделано): на другой машине — `git submodule update --init --recursive`.
2. **Python ≥ 3.14** — в терминале у тебя был `pyenv shell 3.10.11`; для **`sandbox-py`** в `requires-python = ">=3.14"` это **не подойдёт**. Поставь 3.14+ (`pyenv install 3.14.x` и т.п.) или доверь версию **`uv`**: `cd external/sample-agents/sandbox-py && uv sync` (uv может скачать нужный интерпретатор, если настроен).
3. **`cd external/sample-agents/sandbox-py`** → **`uv sync`** (на Windows без `make` — только `uv`).
4. **Секреты:** заполнить корневой `.env` (без коммита) или экспортировать переменные; для OpenRouter не забудь **`OPENAI_BASE_URL`**.
5. **Запуск:** после `source` проверь `MODEL_ID`, затем **`uv run python main.py`** (все задачи) или **`uv run python main.py t01`** (одна задача). Альтернатива: `make run` / `make task`, если установлен `make`.
6. **Опционально:** когда sandbox стабилен — **`pac1-py`** по его [README](external/sample-agents/pac1-py/README.md) (`BENCHMARK_ID` по умолчанию `bitgn/pac1-dev`).
7. **Челлендж на платформе:** регистрация и правила — [bitgn.com](https://bitgn.com/); схема API — [buf.build/bitgn/api](https://buf.build/bitgn/api).

---

## Сводка

| Что | Где |
|-----|-----|
| Sandbox sample | `external/sample-agents/sandbox-py/` |
| PAC1 sample | `external/sample-agents/pac1-py/` |
| Proto (справочно) | `external/sample-agents/proto/bitgn/` |
| Ключи | `.env` в корне (в `.gitignore`) + экспорт в shell перед запуском |
| Модель | Переменная **`MODEL_ID`** (или дефолт в `sandbox-py/main.py`) |
| Минимальный Python | **3.14+** для sandbox sample |
