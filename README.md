# BitGN Challenge Workspace (Git Bash)

Этот репозиторий хранит твои заметки/наблюдения, а код агента подключается как `git submodule` в `external/sample-agents`.

Краткий порядок запуска sandbox, секреты и OpenRouter: см. [SANDBOX-RUN.md](SANDBOX-RUN.md).

Там же: как **подтягивать `.env` перед каждым `uv run`**, как выбирать **`MODEL_ID`** под стабильный structured output (`parse`), как гонять **одну задачу** или **весь бенчмарк**, и что значат **нулевые скоры** (например, удаление `AGENTS.MD` или неверные `grounding_refs`).

## Что уже сделано

```bash
git submodule add https://github.com/bitgn/sample-agents.git external/sample-agents
git commit -m "Add sample-agents as submodule"
```

Ошибка:

```bash
fatal: 'external/sample-agents' already exists in the index
```

означает, что сабмодуль уже добавлен. Повторно `git submodule add` запускать не нужно.

## Ежедневные команды (обновить текущий сабмодуль)

```bash
git submodule update --init --recursive
git submodule update --remote --merge external/sample-agents
git add external/sample-agents
git commit -m "Update sample-agents submodule"
```

Если пишет `nothing to commit`, значит новой версии пока нет.

## Перевести сабмодуль на твой fork

1) Сделай fork `bitgn/sample-agents` в GitHub (например, `yourname/sample-agents`).

2) Поменяй URL сабмодуля на fork:

```bash
git submodule set-url external/sample-agents https://github.com/<YOUR_GITHUB>/sample-agents.git
git submodule sync -- external/sample-agents
```

3) Внутри сабмодуля добавь `upstream` на оригинал автора:

```bash
cd external/sample-agents
git remote -v
git remote add upstream https://github.com/bitgn/sample-agents.git
git fetch upstream
cd ../..
git add .gitmodules external/sample-agents
git commit -m "Point sample-agents submodule to my fork"
```

После этого:
- `origin` в сабмодуле = твой fork
- `upstream` в сабмодуле = оригинальный `bitgn/sample-agents`

## Как подтягивать апстрим автора в твой fork

```bash
cd external/sample-agents
git fetch upstream
git checkout main
git merge upstream/main
git push origin main
cd ../..
git add external/sample-agents
git commit -m "Update submodule pointer after upstream sync"
```

## Что такое `upstream` (кратко)

- `origin` - твой fork (`github.com/<YOU>/sample-agents`)
- `upstream` - оригинальный репозиторий автора (`github.com/bitgn/sample-agents`)

Ты работаешь и пушишь в `origin`, а новые изменения автора подтягиваешь из `upstream`.

## Варианты работы

### Вариант A: только запуск, без кастомизации

- Сабмодуль просто обновляется до версии автора.
- Команды: `git submodule update --remote --merge external/sample-agents`.
- Никаких локальных изменений внутри сабмодуля обычно нет.

### Вариант B: кастомизируешь под себя (рекомендуется через fork)

1) Работаешь внутри `external/sample-agents`, коммитишь и пушишь в свой `origin`.
2) Периодически подтягиваешь `upstream/main` в свой `main`.
3) Если merge прошел - твои коммиты сохраняются + приходят изменения автора.
4) В корневом репо фиксируешь новый указатель сабмодуля (`git add external/sample-agents && git commit ...`).

## Сценарий 1: сделал свои правки и сохранил их в свой fork

```bash
# 1) работаешь в сабмодуле
cd external/sample-agents

# 2) делаешь изменения в коде
git add .
git commit -m "My custom changes"
git push origin main

# 3) возвращаешься в корень и фиксируешь новый указатель сабмодуля
cd ../..
git add external/sample-agents
git commit -m "Update submodule pointer to my custom commit"
```

Итог: твои правки сохранены в твоем fork + в текущем репо зафиксирована ссылка на нужный commit сабмодуля.

## Сценарий 2: позже подтянул обновления автора и не потерял свои правки

```bash
# 1) входишь в сабмодуль
cd external/sample-agents
git checkout main

# 2) подтягиваешь апстрим автора
git fetch upstream
git merge upstream/main

# 3) отправляешь объединенный результат в свой fork
git push origin main

# 4) в корневом репо обновляешь указатель сабмодуля
cd ../..
git add external/sample-agents
git commit -m "Update submodule pointer after upstream merge"
```

Если есть конфликт на шаге `merge`, Git остановится. Решаешь конфликтные файлы вручную, потом:

```bash
cd external/sample-agents
git add .
git commit
git push origin main
cd ../..
git add external/sample-agents
git commit -m "Update submodule pointer after resolving conflicts"
```

## Удалятся ли мои наработки при обновлении?

Коротко: **нет**, если ты коммитишь их в свой fork и обновляешься через `merge`.

- `git merge upstream/main` не "стирает" твои коммиты, а объединяет истории.
- Потеря возможна только при деструктивных командах (`reset --hard`, `checkout .`, и т.п.) - их не использовать.
- Если есть конфликт, Git остановится и попросит ручное решение; ничего автоматически не удаляется.

## Если случился конфликт при подтягивании апстрима

```bash
cd external/sample-agents
git fetch upstream
git checkout main
git merge upstream/main
# исправляешь конфликтные файлы
git add .
git commit
git push origin main
cd ../..
git add external/sample-agents
git commit -m "Update submodule pointer after conflict resolution"
```

Практика: держи свои кастомизации в отдельных файлах/модулях и маленьких коммитах - так слияния проходят заметно проще.

## Клонирование этого репо на новой машине

```bash
git clone <YOUR_REPO_URL>
cd bitgn-challenge
git submodule update --init --recursive
```

## Примечание про предупреждение `origin/main [gone]`

Если у корневого репо нет валидного upstream, можно отвязать:

```bash
git branch --unset-upstream
```

Или позже привязать к новому удаленному репозиторию:

```bash
git remote add origin <YOUR_REPO_URL>
git push -u origin main
```
