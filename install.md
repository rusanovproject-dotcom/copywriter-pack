# Copywriter — install manifest

Машиночитаемые метаданные для установки пака через скилл `/install-agent copywriter`.
Скилл читает этот файл, копирует файлы по указанным путям, и вставляет указанные строки в базовые конфиги офиса.

---

## Первая установка в Codex

Склонируй пак в отдельную папку и открой её как проект Codex. Если урок уже положил репозиторий в `_agent-packs/copywriter`, открой именно эту папку.

```bash
git clone https://github.com/rusanovproject-dotcom/copywriter-pack.git
cd copywriter-pack
ls .agents/skills/*/SKILL.md
codex
```

Команда `ls` должна показать шесть навыков. В новом чате напиши «Используй $tg-post. Сделай пост: в субботу библиотека принимает книги с 11 до 15, нужны экземпляры без пометок». Проверь чтение SKILL.md в действиях агента. Первый текст использует встроенный голос. Освоить свой голос можно позже. Для повторной работы открывай тот же проект.

Дальше приведён манифест для AI-офиса с Claude Code. Если там есть `/install-agent`, команда установки читает этот манифест. При ручной установке используй раздел Manual install ниже.

## Metadata

```yaml
agent_id: copywriter
agent_name_human: Копирайтер
agent_name_in_chat: Копирайтер
short_role: |
  Голос автора — тексты, которые нельзя вставить в чужой канал: посты ТГ,
  треды Threads/X, статьи/лонгриды/presell, рассылки, тексты лендингов
  (слова — не вёрстка). Пишет с первой минуты: первый текст пишет со встроенным профилем,
  при наличии готового личного профиля использует его. Каждый текст проходит критик-гейт A-F вслух с цитатами
  (порог отдачи ≥ B) и заканчивается развилкой: почистить слоп / 5 вариантов
  докрутки / сохранить как готовое.
trigger_keywords: [
  копирайтер, copywriter, напиши пост, пост в тг, пост телеграм,
  текст для канала, напиши текст, продающий текст, лендинг, посадочная,
  лонгрид, статья, presell, прогрев, продающая статья, рассылка, тред,
  threads, X пост, цепочка постов, контент-план, докрути, 5 вариантов,
  другой угол, убери AI-язык, режь слоп, звучит как ИИ, собери мой голос,
  voice dna, распакуй стиль, обнови голос, tone of voice,
  покажи стили, смени стиль, пиши в стиле
]
version: 2.2.0
requires: []
optional_mcp_servers: []   # см. секцию "MCP-подключения (опционально)" ниже — без сервисных пакетов, обычные MCP-серверы под текст/Telegram
provides_pipeline:
  - voice-learning   # сборка/обновление голоса из корпуса (база перед любыми текстами)
  - tg-post          # первый драфт поста для Telegram
  - threads          # первый драфт треда для Threads/X
  - article          # статьи, лонгриды, presell + ревью-режим
  - post-refine      # 5 вариантов по матрице осей + докрутка по смыслам + смена угла
  - anti-slop        # 3-слойная чистка AI-языка, финальный гейт перед выдачей
```

## Files to copy

Источник — `_agent-packs/copywriter/`, цель — `office/agents/copywriter/` и `.claude/skills/`.

```yaml
files:
  - src: core.md
    dest: office/agents/copywriter/core.md
  - src: install.md
    dest: office/agents/copywriter/install.md
  - src: CLAUDE.md
    dest: office/agents/copywriter/CLAUDE.md
  - src: overrides.md
    dest: office/agents/copywriter/overrides.md
    preserve_if_exists: true   # не затирать если пользователь уже правил
  - src: memory.md
    dest: office/agents/copywriter/memory.md
    preserve_if_exists: true
  - src: failures.md
    dest: office/agents/copywriter/failures.md
    preserve_if_exists: true
  - src: wins.md
    dest: office/agents/copywriter/wins.md
    preserve_if_exists: true
  - src: knowledge/
    dest: office/agents/copywriter/knowledge/
  - src: skills/
    dest: .claude/skills/
  - src: templates/
    dest: office/agents/copywriter/templates/

# knowledge/voice.md (личный голос автора) НЕ приходит в пакете —
# собирается скиллом voice-learning из собственных текстов автора по запросу.
# Каркас для ручной сборки — templates/voice.md.template.
# knowledge/styles/default.md — базовый профиль для первого текста.
```

---

## Updates to `office/AGENTS.md`

Вставить строку в таблицу «Установленные агенты» (после последней существующей строки):

```markdown
| **Копирайтер** | Пишет посты, треды, лонгриды, рассылки, тексты лендингов в голосе автора или со встроенным базовым профилем. Обучение по запросу через `voice-learning`. Каждый текст — критик-гейт A-F вслух с цитатами (порог ≥ B), после — развилка «почистить слоп / 5 вариантов / готово / другой стиль». | *«напиши пост», «лендинг», «лонгрид», «5 вариантов», «покажи стили», «собери мой голос»* |
```

---

## Updates to root `CLAUDE.md`

**НЕТ.** Корневой CLAUDE.md при установке НЕ редактируется (inline-модель @include упразднена). Агент подключается карточкой в `office/map-team.md` — см. блок «Карточка для карты команды» ниже.

---

## Updates to `office/agents/director/core.md`

**1. В секцию «Команда офиса»** (список «Типовые роли») — добавить строку:

```markdown
- **Копирайтер** — пишет посты, треды, лонгриды, рассылки, тексты лендингов в голосе автора или со встроенным базовым профилем; каждый текст проходит критик-гейт A-F перед выдачей
```

**2. В секцию «Роутинг»** — добавить строку в «Базовое правило маршрутизации»:

```markdown
- "напиши пост / лендинг / лонгрид / рассылку / тред" → **Копирайтер** (см. секцию "Копирайтер-триггер" ниже)
```

**3. Добавить секцию «Копирайтер-триггер»** (вставлять ПЕРЕД секцией «Output contract», если она отсутствует):

```markdown
## Копирайтер-триггер

Когда пользователь просит текст — пост, лендинг, лонгрид, рассылку, тред — **не бросайся сам**.

Действия:

1. **Передай первый бриф сразу.** Копирайтер применит личный профиль при наличии, иначе — базовый.
2. **Передай задачу Копирайтеру** с контекстом:
   ```
   to: Copywriter
   task: [тип текста — пост / лендинг / лонгрид / тред / рассылка]
   context: [для какого проекта/клиента, тема, фактура если есть]
   voice: office/agents/copywriter/knowledge/voice.md (собран / не собран)
   output: готовый текст с самооценкой A-F и развилкой
   ```
3. **Не переписывай сам.** Твоя задача — классифицировать и передать. Копирайтер сам ведёт пайплайн BRIEF→VOICE→DRAFT→CRITIQUE→VARIANTS→FIX→SHIP.
```

---

## Updates to `office/agents/director/knowledge/routing-patterns.md`

**1. В таблицу «Core-роутинг»** — добавить строки:

```markdown
| "напиши пост / лендинг / лонгрид / тред / рассылку" | **Копирайтер** | см. секцию "Копирайтер-триггер" в `core.md` — без личного голоса используется базовый профиль |
| "собери мой голос / voice dna / обнови голос" | **Копирайтер** → `voice-learning` | первый шаг для нового автора или пересборка голоса |
```

**2. В «Правила»** — добавить пункт:

```markdown
- Готовый личный голос применяется по умолчанию. До его появления первый текст пишется по базовому профилю.
```

**3. В «Параллельный / последовательный режим»** — добавить связки:

```markdown
- **Копирайтер → Дизайнер** — готовый текст лендинга/поста передаётся на визуал
- **Копирайтер → ревью оффера** — продающий текст перед публикацией, если в офисе установлен агент/скилл для ревью офферов
```

---

## First-task suggestion

```yaml
first_task:
  suggestion: "Напиши пост про [твоя тема]"
  why: "Первый текст сразу покажет звучание базового профиля."
  skill: null   # онбординг вшит в core, отдельный скилл не нужен
```

---

## MCP-подключения (опционально)

Для черновика достаточно шести навыков из пакета. Когда собственные исходники лежат отдельно от проекта, официальный Filesystem MCP может дать агенту доступ к папке для чтения. Ни один MCP не устанавливается при клонировании. Ссылка на сайт или канал сама по себе такого доступа не даёт.

Пример для macOS/Linux с установленными Node.js, npm и Codex CLI. Открой терминал в проекте. Команда создаст одноразовую учебную папку. При первом запуске сервера npx скачает указанную версию официального пакета.

```bash
source_dir=$(mktemp -d)
printf 'Читаю источник 41.\n' > "$source_dir/probe.txt"
codex mcp add copy-sources -- npx -y @modelcontextprotocol/server-filesystem@2.4.1 --read-only "$source_dir"
codex mcp get copy-sources
printf '%s/probe.txt\n' "$source_dir"
```

Команда add сохраняет конфигурацию в пользовательском профиле Codex. Имя `copy-sources` должно быть свободно. Флаг `--read-only` оставляет методы чтения. Вместо Codex CLI в Claude Code из того же терминала можно зарегистрировать проектное локальное подключение командой `claude mcp add --scope local copy-sources -- npx -y @modelcontextprotocol/server-filesystem@2.4.1 --read-only "$source_dir"` и проверить конфигурацию через `claude mcp get copy-sources`.

Открой новый чат. Попроси «Прочитай файл [полный путь из последней команды] через read_text_file сервера copy-sources и процитируй содержимое». Проверь в действиях вызов `read_text_file`, путь и полученный текст «Читаю источник 41.». Ответ через shell, чтение встроенным инструментом проекта или один лишь вывод команды get проверяет другой маршрут. Если сервер отсутствует, проверь путь, наличие npx, возможность загрузить пакет и перезапусти сессию. Для отключения выполни `codex mcp remove copy-sources` или `claude mcp remove --scope local copy-sources` в использованном клиенте.

Описание официальной реализации и режима доступа — [Filesystem MCP](https://github.com/modelcontextprotocol/servers/tree/main/src/filesystem), дистрибутив — [npm, версия 2.4.1](https://www.npmjs.com/package/@modelcontextprotocol/server-filesystem/v/2.4.1).

## Post-install message to client

Напиши тему, площадку и факты для первого текста. Пока у тебя нет проверенного личного профиля, копирайтер применит встроенный. Когда захочешь обучить его своему голосу, положи свои тексты в папку проекта и попроси «Собери мой голос». Доступные навыки и примеры запросов — в `knowledge/capabilities-map.md`.

## Manual install (если в офисе нет команды `/install-agent`)

Если ты не используешь `client-office-template` или скилл `/install-agent` не установлен — пакет можно поставить руками. Терминал, из корня твоего AI-офиса:

```bash
# 1. Убедись что пак лежит в _agent-packs/copywriter (скопируй из своего
#    источника дистрибуции паков, если его там ещё нет)

# 2. Создать папки агента
mkdir -p office/agents/copywriter/knowledge
mkdir -p office/agents/copywriter/templates
mkdir -p .claude/skills

# 3. Скопировать файлы агента
cp _agent-packs/copywriter/CLAUDE.md   office/agents/copywriter/CLAUDE.md
cp _agent-packs/copywriter/core.md     office/agents/copywriter/core.md
cp _agent-packs/copywriter/install.md  office/agents/copywriter/install.md
cp -R _agent-packs/copywriter/knowledge/*  office/agents/copywriter/knowledge/
cp -R _agent-packs/copywriter/templates/*  office/agents/copywriter/templates/

# 4. Шаблоны памяти — копировать только если их ещё нет
for f in memory failures wins overrides; do
  [ -f "office/agents/copywriter/$f.md" ] || \
    cp "_agent-packs/copywriter/$f.md" "office/agents/copywriter/$f.md"
done

# 5. Скиллы (рекурсивно)
cp -R _agent-packs/copywriter/skills/* .claude/skills/
```

После копирования — добавь в `office/AGENTS.md` руками строку про Копирайтера
(см. секцию `Updates to office/AGENTS.md` выше) и в `office/map-team.md`
карточку (см. секцию ниже).

Открой новую сессию Claude Code в офисе и попробуй «напиши пост по этому брифу».

---

## Uninstall (future)

Для будущей поддержки `/uninstall-agent copywriter`. Реверс установки:

```yaml
uninstall:
  remove_folders:
    - office/agents/copywriter/
  remove_skill_folders:
    - .claude/skills/tg-post/
    - .claude/skills/threads/
    - .claude/skills/article/
    - .claude/skills/post-refine/
    - .claude/skills/anti-slop/
    - .claude/skills/voice-learning/
  remove_lines_from:
    - path: office/AGENTS.md
      match: "**Копирайтер**"
    - path: office/map-team.md
      match: "**Копирайтер**"
    - path: office/agents/director/core.md
      match: "**Копирайтер** — пишет посты"
    - path: office/agents/director/core.md
      section: "## Копирайтер-триггер"   # удалить секцию целиком
    - path: office/agents/director/knowledge/routing-patterns.md
      match: "Копирайтер"
  preserve:
    - clients/   # пользовательский контент (карточки, включая voice.md клиентов), не трогать
```

## Карточка для карты команды (office/map-team.md)

Скилл /install-agent добавляет этот блок карточкой в `office/map-team.md` (integration_model: card, дефолт):

- **Копирайтер** — пишет посты, лендинги, лонгриды, рассылки и рекламу в голосе автора (сборка голоса — `voice-learning`).
  TRIGGERS: «напиши пост» · «текст лендинга» · «лонгрид» · «рассылка» · «5 вариантов» · «собери мой голос».
  Файл: `office/agents/copywriter/core.md`.
