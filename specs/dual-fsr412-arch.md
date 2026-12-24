# Архитектура: dual FSR 4.1.2 — «полная» и Lite в Basic-выборе

- Репозиторий: форк `decky-optiscaler-fsr412lite/decky-optiscaler`, ветка `fsr412-lite-20261122`
- Upstream: `danielcamilo1/decky-optiscaler`, OptiScaler 0.9.5
- Входы: `specs/dual-fsr412.md` (спецификация), `specs/dual-fsr412-design.md` (дизайн UI)
- Статус: проектирование только. Код не менялся.

## Архитектурные решения

1. **Не вводить новую чистую архитектуру.** Проект уже имеет прагматичные слои
   (см. «Слои и модули»), а задача — два пресета поверх существующего
   `installer._replace_fsr4` / `service.set_fsr4_build` / `useConfig.enableFsr4`.
   Выделение отдельного domain-слоя, репозиториев и интерфейсов портов для
   одной транзакции DLL+ini не даст выигрыша и раздует дифф. Отвергнуто:
   «учебная» чистая архитектура; выбран эволюционный подход — новые операции
   ложатся в те же слои, где живут аналогичные, зависимости не переворачиваются.

2. **Новый RPC `enable_fsr4_full`, а не перегрузка `restore_fsr4_build` и не
   `set_fsr4_build(..., "bundled")`.**
   - `restore_fsr4_build` (кнопка в `Fsr4Panel`) по контракту восстанавливает
     **только DLL**, не трогает ini и не требует restore point. Перегрузка
     параметром `preset` смешала бы два разных сценария в один эндпоинт и
     заставила бы менять поведение кнопки Restore.
   - `set_fsr4_build` — путь скачивания: `fsr4build.fetch("bundled")` бросает
     `ValueError("the bundled build comes from the release, not from the
     mirror")`. Спецкейс для bundled внутри скачивающей функции загрязнил бы
     её: bundled берётся из payload, а не из сети, и его ini-набор не
     выводится из `FSR4_BUILDS`.
   - Новый метод зеркалит существующий Lite-путь (`enableFsr4` →
     `set_fsr4_build` → `install_fsr4_build` → `_replace_fsr4`), но источник
     DLL — payload. Имя фиксируется здесь, чтобы core и frontend работали
     параллельно без ожидания друг друга.

3. **`_replace_fsr4` обобщается явным ini-набором, а не вторым булевым
   флагом.** Сейчас сигнатура `(target, source, recorded, enable_int8=False,
   fsr4_update="auto")` хардкодит `Fsr4ForceEnableInt8="1"`. Добавлять
   `enable_full` рядом с `enable_int8` — размножать магические ветки.
   Предлагается параметр `ini_changes: dict[str, dict[str, str]] | None`
   (полный набор `{section: {key: value}}`); `None` = DLL-only (legacy
   restore). Вызывающие стороны собирают набор сами: `install_fsr4_build` —
   из `build` (Int8 `"1"`, `Fsr4Update` из `build["fsr4_update"]`, как сейчас),
   новый `installer.enable_fsr4_full` — из константного набора полной
   (Int8 `"0"`, `Fsr4Update="true"`). Валидация через `schema.option` /
   `schema.valid` перед записью сохраняется как есть. Функция приватная,
   внешних вызывающих только два — переименование безопасно.

4. **Один вызов = DLL + ini + manifest в одной `target_transaction`.** Вся
   атомарность уже есть в `_replace_fsr4`: `require_stopped_install` до
   транзакции, `target_transaction(require_stopped=True)` (журнал откатывает
   DLL, ini и manifest при ошибке), `_backup_items` первым шагом, ini
   пишется в staging-файл и заменяется `atomic_copy`. Новый путь не
   изобретает транзакционности — он переиспользует эту функцию с другим
   ini-набором. Запрещено: писать ini отдельным `write_config`/`applyChanges`
   после копирования DLL.

5. **Идемпотентность — на бэкенде, в `installer`, до транзакции.** Повторный
   выбор активного пресета проверяет (а) `fsr4build.identify` по SHA-256
   (не manifest) и (б) точное совпадение ini с набором пресета; при совпадении
   возвращается успех без транзакции и без переписывания 57 МБ. Фронт
   (`matches` + `fsr4Build`) — лишь подсказка, не гарантия. Проверка должна
   быть внутри `service._mutation_lock`, а не только в хуке: только тогда
   она атомарна относительно другого мутирующего RPC.

6. **Manifest для «полной» пишет запись о bundled, а не `{}`.** Legacy
   `restore_fsr4_build` продолжает писать `{}`, чтобы не менять поведение
   кнопки Restore и не ломать `scripts/selftest.py:351`. Новый
   `installer.enable_fsr4_full` пишет запись вида `install_fsr4_build`:
   `{id: "bundled", label, file, sha256, reaches_fsr4_by}` из
   `fsr4build.BUNDLED_BUILD`. Безопасно: `installer.install` при reinstall
   делает `fsr4build.find("bundled")` + проверку digest, а `verify_install`
   при отсутствии `fsr4_build` тоже дефолтит на `"bundled"`. Итог: reinstall
   сохраняет выбор «полная», а не теряет его как «не выбранную сборку».
   Отвергнуто: `{}` (потеря выбора при reinstall) и изменение legacy
   restore (ненужный побочный эффект для кнопки).

7. **Структурированных кодов ошибок не вводим.** Конвенция проекта:
   service ловит исключение → `{"ok": False, "error": str(exc)}`; UI
   показывает строку verbatim под общим заголовком `FSR 4.1.2 switch failed`
   (дизайн §179–182). Сохраняем: frontend в первой итерации не различает
   «игра запущена» / «нет restore point» по кодам — только по тексту.

8. **`fsr4Build` (по SHA) остаётся единственным источником правды о DLL.**
   `identify()` не заменять чтением manifest (риск §10.5 спецификации).
   `read_config` уже возвращает `fsr4_build: identify(...).id` — новых полей
   чтения не нужно.

9. **Пресеты в TS — документация и распознавание, бэкенд — источник правды
   для записи.** `changes` у `fsr4-full`/`fsr4-lite` (как и у нынешнего
   `fsr4-int8`) описывают, что должно оказаться в ini; фактическую запись
   делает `installer`. Дублирование набора значений между `src/config/basic.ts`
   и `installer.py` не устраняем (устранить нельзя без codegen между Python
   и TS); контроль — `selftest.py` (таблица пресетов) и `test_fsr4.py`
   (записанные значения), которые обновляет `test-writer`.

## Слои и модули

Текущая структура (факт, не идеал): нет формальных domain/application/
adapter слоёв — есть прагматичные слои по транспорту и ответственности.
Зависимости направлены от внешнего к внутреннему и в этой задаче не
переворачиваются.

### Python (core)

| Слой | Модули | Роль | Изменения |
|---|---|---|---|
| Транспорт | `main.py` (`Plugin`) | Тонкий диспетчер Decky RPC: метод → `service.*` | + `enable_fsr4_full` (3 строки) |
| Application | `py_modules/optiscaler/service.py` (`OptiScalerService`) | Оркестрация: `_mutation_lock`, `ensure_payload`, `restorepoint.info` + `_validate_restore_metadata`, `runtime_current`, `_run` (offload в поток) | + `enable_fsr4_full(target_dir)` |
| Домен/данные (IO) | `py_modules/optiscaler/installer.py` | Транзакции, `atomic_copy`, `_backup_items`, запись ini через `IniFile`/`schema`, manifest | `_replace_fsr4(ini_changes=...)`; `install_fsr4_build` — идемпотентность; + `enable_fsr4_full(target_dir, payload_root, logger)` |
| Домен (идентификация) | `py_modules/optiscaler/fsr4build.py` | `identify()` по SHA, `BUNDLED_BUILD`, `fetch` для скачиваемых | Без изменений (идемпотентность использует `identify`/`digest`) |
| Данные/константы | `py_modules/optiscaler/constants.py`, `restorepoint.py`, `schema.py`, `inifile.py` | Пиннутые SHA/ID, restore point, валидация опций | Без изменений |

### TypeScript (frontend)

| Слой | Модули | Роль | Изменения |
|---|---|---|---|
| Транспорт | `src/api.ts` | `callable<...>`-биндинги Decky RPC | + `enableFsr4Full` |
| Каталог/домен UI | `src/config/basic.ts` | `UPSCALER_PRESETS`, `Preset.matches`/`changes`, GPU-предикаты | `fsr4` удалён; `fsr4-int8` → `fsr4-lite`; + `fsr4-full` |
| Application | `src/hooks/useConfig.ts` | Очередь/сериализация записи ini, `flush`, `preserveExistingInstall`, reload | + `enableFsr4Full` (общий внутренний helper с `enableFsr4`) |
| UI | `src/components/BasicPanel.tsx` | Секция Upscaler: видимость, Notices, `onPick` | Предикаты `fullMatches`/`liteMatches`/`isManualFsr4`, `fsr4RestartOnly`, новый `onPick`-ветка |
| UI | `src/components/GameDetail.tsx`, `QuickPanel.tsx`, `NowPlaying.tsx` | Прокидывание пропов `BasicPanel` | + `onEnableFsr4Full={config.enableFsr4Full}` в трёх местах |
| UI | `src/components/Fsr4Panel.tsx` | Панель «Installed Files & FSR 4» | Только тексты (поведение Restore не трогать) |

Границы: `basic.ts` не делает IO; компоненты не вызывают RPC напрямую
(только через `useConfig`/`api.ts`); Python не импортирует TS-сущности —
пресетные значения заданы в обоих языках намеренно (п. 9 решений).
Новых файлов не заводим.

**Не трогать:** `asi/live.cpp`, `live_fields.json`, generated-схемы
(`schema_generated.py` — опции `Fsr4ForceEnableInt8` `"0".."3"` уже есть),
`defaults/OptiScaler.reference.ini`, `FSR4_BUILDS`, `constants.py`,
`set_fsr4_build`/`install_fsr4_build` по смыслу (только идемпотентность
внутри `install_fsr4_build`), legacy `installer.restore_fsr4_build` /
`service.restore_fsr4_build` (поведение и manifest `{}`), тесты
(`test-writer`).

## Модели данных

### Пресеты (TS, `UPSCALER_PRESETS`; нормативный порядок)

| # | id | label | DLL | `Fsr4ForceEnableInt8` | Остальное |
|---|---|---|---|---|---|
| 1 | `auto` | Auto (leave the game alone) | — | `auto` | без изменений |
| 2 | `fsr4-full` | FSR 4.1.2 (full) | bundled, SHA-256 `aad4fccc…ccace` | `"0"` | бэкенды `fsr31`/`fsr31_12`/`fsr31_12`, `Fsr4Update="true"`, `UpscalerIndex="0"`, `Fsr4Preset="auto"` |
| 3 | `fsr4-lite` | FSR 4.1.2 Lite | community `4.1.2-lite-exact-20261122`, SHA-256 `b0bcbcac…7c07` | `"1"` | те же бэкенды/`Fsr4Update`/`UpscalerIndex`/`Fsr4Preset` |
| 4–7 | `fsr31`, `fsr22`, `xess`, `dlss` | — | — | — | без изменений |

- `fsr4-full` и `fsr4-lite` — явные литералы (как нынешний `fsr4-int8`),
  **не** через `upscalerPreset()`: хелпер не проверяет `Fsr4Preset` и
  `UpscalerIndex` в `matches`, а для этих пресетов требуется строгое
  распознавание (взаимная исключительность, manual-состояния). `matches`
  проверяет только ini (сигнатура `Preset.matches(values)` не меняется);
  DLL-часть (`fsr4Build === "bundled"` / `=== STEAM_DECK_FSR4_BUILD_ID`)
  добавляет `BasicPanel` в `fullMatches`/`liteMatches`.
- `fsr4-lite.changes` без изменений; `fsr4-full.changes` — как у удалённого
  `fsr4`, но `Fsr4ForceEnableInt8: "0"` (не `auto`) и `Fsr4Preset: "auto"`.
- `STEAM_DECK_FSR4_BUILD_ID = "4.1.2-lite-exact-20261122"` — без изменений;
  `FSR4_BUNDLED_BUILD_ID = "bundled"` (Python) — без изменений.

### Backend: ini-наборы (Python, единственное место записи)

- `FSR4_FULL_INI` (в `installer.py`): `Upscalers` → `fsr31`/`fsr31_12`/
  `fsr31_12`; `FSR` → `Fsr4Update="true"`, `Fsr4ForceEnableInt8="0"`,
  `UpscalerIndex="0"`, `Fsr4Preset="auto"`.
- `FSR4_LITE_INI` собирается из `build` в `install_fsr4_build` (как сейчас):
  те же бэкенды, `Fsr4Update=build.get("fsr4_update", "auto")` (у community
  `"true"`), `Fsr4ForceEnableInt8="1"`, `UpscalerIndex="0"`,
  `Fsr4Preset="auto"`. Не выносить в константу с захардкоженным `"true"` —
  `fsr4_update` берётся из записи сборки намеренно.
- `_replace_fsr4(target, source, recorded, ini_changes=None)`: `ini_changes`
  валидируется (`schema.option`/`valid`) для всех ключей до записи;
  `None` — только DLL + manifest.

### Прочее

- `ConfigResult.fsr4_build` (Python `read_config`) → TS `fsr4Build`:
  `"bundled"` | `"4.1.2-lite-exact-20261122"` | `null` (файла нет или
  неизвестная сборка). Тип `string | null` не меняется. См. уточнение ниже
  про «загружено/не загружено».
- `manifest["fsr4_build"]`: для «полной» — запись `BUNDLED_BUILD`
  (см. решение 6); для Lite — как сейчас; legacy restore — `{}`.
- Новые типы TS не вводятся: результат RPC — существующий `ActionResult`
  (+ опциональные поля по аналогии с `install_fsr4_build`).

## Контракт core ↔ frontend (если применимо)

### Новый RPC: `enable_fsr4_full`

- **Метод/путь:** Decky callable `enable_fsr4_full` (`main.py` →
  `service.enable_fsr4_full`).
- **Запрос:** `enableFsr4Full(targetDir: string)`.
- **Успех:** `{"ok": true, "path": str, "file": "amd_fidelityfx_upscaler_dx12.dll",
  "build": {"id": "bundled", "label": str, "file": str, "sha256": str,
  "reaches_fsr4_by": "int8"}, "already_applied": bool}`.
  `already_applied: true` — состояние уже было полным (DLL + ini), файлы не
  переписывались. Frontend флаг игнорирует.
- **Ошибка:** `{"ok": false, "error": str}` — строка показывается verbatim
  (см. таблицу ниже). Исключений наружу нет: `service` оборачивает всё в
  try/except, как `set_fsr4_build`.
- **Предусловия (порядок, все до мутации):** `ensure_payload()` →
  `_mutation_lock` → `require_stopped_install` → `runtime_current` →
  `restorepoint.info` (available + `_validate_restore_metadata`) →
  `installer.enable_fsr4_full` (внутри: SHA bundled в payload,
  `_replace_fsr4` с повторными проверками stopped/runtime).
  Нет restore point — ошибка, файлы не меняются (та же семантика, что у
  `set_fsr4_build`). Без restore point переход запрещён — это отличие от
  legacy restore осознанное.
- **Идемпотентность:** проверка DLL+ini внутри `installer.enable_fsr4_full`
  (под `_mutation_lock`), до `target_transaction`.

### Изменённые RPC

- **`set_fsr4_build(targetDir, buildId)`** — сигнатура и семантика без
  изменений (только community-сборки через `fsr4build.fetch`). Новое:
  `install_fsr4_build` возвращает `already_applied: bool` и не делает
  транзакцию, если DLL (SHA) и ini уже точно Lite-набор. Frontend не
  зависит от флага.
- **`restore_fsr4_build(targetDir)`** — без изменений: только DLL,
  ini не трогает, restore point не требует. `Fsr4Panel` продолжает
  вызывать его; после Restore при ini `Int8="1"` UI покажет manual-состояние
  (это честно, дизайн §Компоненты).

### Неизменённый RPC, на который опирается UI

- **`read_config(targetDir)`** → `fsr4_build: "bundled" |
  "4.1.2-lite-exact-20261122" | null`. Все `matches`/видимость/Notices
  строятся только на этом + ini (`values`). Никаких новых полей.

### Ошибки (строки, без кодов)

| Ситуация | Источник | Текст (сохранить дословно, где уже существует) |
|---|---|---|
| Нет targetDir | `useConfig` | `Install OptiScaler first.` |
| Runtime не актуален (фронт) | `useConfig` | `Upgrade runtime in Setup first.` |
| Runtime не актуален (бэкенд) | `service` | `Upgrade the game runtime before choosing this FSR preset.` |
| Нет restore point | `service` | `Create a restore point before changing the FSR build.` |
| Игра запущена | `installer` | `Close the game before changing files in this game directory.` |
| Нет `gamePath` для preserve | `useConfig` | `Open Setup to preserve this game before changing its FSR build.` |
| SHA bundled не совпал | `installer` | `Bundled FSR 4 DLL checksum mismatch` |
| Невалидный ini-набор | `installer` | `Invalid FSR 4 preset setting: {section}.{key}={value}` |
| Нет `OptiScaler.ini` | `installer` | `OptiScaler.ini not found` |
| Нет restore point / preserve не удался | `useConfig` (fallback) | `Could not enable FSR 4.1.2 (full)` / `Could not preserve the previous install.` |

### Хук `enableFsr4Full` (зеркало `enableFsr4`)

Порядок тот же, что у `enableFsr4`: guard `targetDir`/`runtimeCurrent` →
`flushTarget` → `preserveExistingInstall` → `serializeTargetWrite` →
RPC → `forgetWrites` → `readTarget(authoritative)` →
`clearTargetLiveActions` → `updateView(dirty: false)`. Оптимистичного
обновления ini нет. Рекомендуется вынести общую последовательность в
внутренний helper в `useConfig` (параметр — только RPC и fallback-текст
ошибки), чтобы `enableFsr4` и `enableFsr4Full` не разошлись.

### Что считать готовым с каждой стороны

- **Core готов:** `enable_fsr4_full` отвечает `ok` при переходе
  community→bundled с ini полной; `already_applied` на повторном вызове;
  ошибки без restore point / при запущенной игре; `set_fsr4_build` по-прежнему
  ставит Lite; legacy restore не трогает ini.
- **Frontend готов:** оба пресета видны/скрыты по GPU и `fsr4Build`,
  `onPick` обоих идёт в хуки без `applyChanges`, Notices по дизайну,
  `onEnableFsr4Full` прокинут в `GameDetail`, `QuickPanel`, `NowPlaying`.

## Известное / неизвестное

**Известное (проверено по коду):** все SHA-256 и размеры DLL; значения
`Fsr4ForceEnableInt8` (`"0".."3"`, схема уже содержит опции); механизм
транзакции/журнала и `_backup_items`; проверки `require_stopped_install` /
`runtime_current` / `restorepoint.info`; `identify()` по SHA и значение
`fsr4_build` в `read_config`; порядок шагов `enableFsr4`; точки прокидывания
`onEnableFsr4` (три компонента); дизайн (порядок, тексты Notices,
видимость, `manual-fsr4`).

**Неизвестное (не блокер, зафиксировано):**

1. Семантика `Fsr4ForceEnableInt8="0"` на RDNA2/RDNA3 без FP8-модели:
   `FSR4ModelSelection` в репозитории отсутствует. Митигация — warning-Notice
   и ручная проверка на устройстве (критерий приёмки §9 спецификации).
2. В `useConfig` `fsr4Build` не различает «ещё не загружено» и
   «неизвестная сборка» — оба дают `null` (дизайн §Состояния 8 предполагает
   `undefined`). Уточнение для frontend: считать `manual`-состояние только
   при уже загруженном ini (`values.Upscalers` определён); `fullMatches` /
   `liteMatches` при `null` корректно `false` в обоих случаях. API менять не
   надо.
3. `reaches_fsr4_by: "int8"` в записи bundled оставлен из `BUNDLED_BUILD`;
   UI его не читает — косметика, не семантика пресета.
4. Формы мока `enable_fsr4_full` в `testharness/use-config.tsx` /
   `mock-decky-api.ts` — зона frontend; core их не трогает.
5. Структурированные коды ошибок — отложены сознательно (решение 7).

## План параллелизации

- **Параллельно: `core` и `frontend` (полный контракт).** Контракт выше
  фиксирует имя RPC, сигнатуру, форму ответа, предпосылки, ошибки и
  поведение `read_config` — frontend может писать `callable` в `api.ts`
  сразу (Decky callable — рантайм-вызов, бэкенд не нужен для сборки), а
  core — не зависит от TS. `STUB:`-маркеры не нужны. Интеграция проверяется
  только после готовности обеих сторон.
- **Последовательно внутри core (в порядке):**
  1. `installer.py` — `_replace_fsr4(ini_changes)` + `enable_fsr4_full` +
     идемпотентность в `install_fsr4_build` (service зависит от сигнатуры).
  2. `service.py` + `main.py` — `enable_fsr4_full` с проверками.
- **Последовательно внутри frontend (в порядке):**
  1. `src/config/basic.ts` — пресеты (фундамент для всех остатков).
  2. `src/api.ts` + `src/hooks/useConfig.ts` — `enableFsr4Full`.
  3. `src/components/BasicPanel.tsx` — предикаты/видимость/Notices/`onPick`,
     прокидывание `onEnableFsr4Full` в три компонента.
  4. `src/components/Fsr4Panel.tsx` — тексты (независим, можно в любой момент).
- **После обеих сторон:** `reviewer` ревьюит всё изменение сразу (включая
  согласованность core/frontend по контракту). Тесты пишет только
  `test-writer`, если запущен (обновление `scripts/selftest.py` — ключи
  `fsr4`/`fsr4-int8` и добавление `Fsr4Preset` в таблицу пресетов;
  `scripts/test_fsr4.py` — новый путь «полная», идемпотентность,
  restore-point/stopped). Кодеры тесты не пишут.

## Заметки для разработчиков

- **Для core:**
  - Не менять `installer.restore_fsr4_build` / `service.restore_fsr4_build`:
    поведение (DLL-only, manifest `{}`, без restore point) — осознанный
    отдельный сценарий, а не недоработка.
  - Идемпотентность — до `target_transaction`, внутри `_mutation_lock`
    (service) и без учёта manifest; источник правды — `fsr4build.identify`
    + чтение ini через `IniFile`.
  - Ошибки поднимать как `ValueError`/`GameRunningError` с существующими
    текстами; service оборачивает в `{"ok": False, "error": str(exc)}`.
    Новые тексты — только где помечено в таблице контракта.
  - `fsr4_update` для Lite брать из `build`, а не захардкоживать `"true"`.
  - Не менять `fsr4build.BUNDLED_BUILD["reaches_fsr4_by"]` ради пресета.
- **Для frontend:**
  - `fsr4-full`/`fsr4-lite` — литералы, а не `upscalerPreset()`; `matches`
    только ini; DLL-часть — `fullMatches`/`liteMatches` в `BasicPanel`.
  - `onPick` обоих пресетов: `installingFsr4` типа `"fsr4-full" |
    "fsr4-lite" | null`, никакой `applyChanges`; нет обработчика →
    `fsr4Error: "FSR 4.1.2 switching is not available here."`.
  - `fsr4RestartOnly` (бывший `int8RestartOnly`) — для обоих пресетов;
    `canSwitchNow`/`switchNotReady` менять не надо.
  - `manual-fsr4` (бывший `manual-int8`): guard по загруженному ini,
    см. «Неизвестное» п. 2.
  - `fsr4-full` виден, если `!gpu?.vendor || gpu.vendor === "amd" ||
    fullMatches`; `fsr4-lite` — если `isRdna2Apu(gpu) || fsr4Build ===
    STEAM_DECK_FSR4_BUILD_ID || liteMatches`.
  - `Fsr4Panel`: только тексты; кнопка Restore и её поведение — без изменений.
  - В `useConfig` общий helper для обоих хуков; fallback-ошибка полной —
    `Could not enable FSR 4.1.2 (full)`.
