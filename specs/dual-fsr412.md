# Dual FSR 4.1.2 в Basic-выборе апскейлера: «полная» и Lite

- Репозиторий: форк `decky-optiscaler-fsr412lite/decky-optiscaler`, ветка `fsr412-lite-20261122`
- Upstream: `danielcamilo1/decky-optiscaler`, OptiScaler 0.9.5
- Статус: спецификация для кодера. Код не менялся при её подготовке.

## 1. Цель

В Basic-выборе апскейлера (`UPSCALER_PRESETS`, `src/config/basic.ts`) должны
одновременно присутствовать **два** пресета FSR 4.1.2:

1. **«FSR 4.1.2 (полная)»** — официальный bundled-билда из payload 0.9.5,
   модель FP8 (полная), без принудительного INT8.
2. **«FSR 4.1.2 Lite»** — существующий community-билда 4.1.2l-exact,
   только Lite-модель.

Сейчас в Basic есть только Lite (`fsr4-int8`) и общий `fsr4` (FSR 3.X/4,
`Fsr4ForceEnableInt8=auto`), который на RDNA2 APU может разрешиться не в
INT8 и не является выбором конкретной модели. Цель — обе модели доступны
к выбору явно, и выбор пресета однозначно описывает, что установлено в
папке игры и что записано в ini.

## 2. Проверенные факты и гипотезы

| # | Гипотеза | Статус | Доказательство |
|---|----------|--------|----------------|
| 1 | `Fsr4ForceEnableInt8`: 0=Disabled, 1=Force INT8, 2=Force INT8 RDNA2, 3=Force INT8 Lite | Подтверждена | `asi/optiscaler_ref/menu_common.cpp:3396-3430` (комбо «FSR4 Model»), `py_modules/optiscaler/schema_generated.py:998-1014` (опции `"0".."3"` уже есть — регенерация схемы не нужна), `defaults/OptiScaler.reference.ini:570` (дефолт `auto`) |
| 2 | Bundled DLL (payload 0.9.5) — официальный FSR 4.1.2, содержит и полную, и Lite-модели; для APU Lite по умолчанию (3) | Подтверждена (частично) | `py_modules/optiscaler/constants.py:232-235` (SHA-256 `aad4fccc…ccace`, 57664272 байт), `fsr4build.py:22-31` (BUNDLED_BUILD, `reaches_fsr4_by: "int8"`), `menu_common.cpp:3411-3413` (Auto на APU → volatile 3). Тело `FSR4ModelSelection` в репозитории отсутствует — только вызовы; семантика `0` на железе без FP8-модели не проверена (см. риски) |
| 3 | Community 4.1.2l-exact (`4.1.2-lite-exact-20261122`) — только Lite, в старом общем INT8-слоте, нужен `Fsr4ForceEnableInt8=1` (не 3) | Подтверждена | `constants.py:237-255` (`fsr4_update: "true"`, SHA-256 `b0bcbcac…7c07`), комментарий `src/config/basic.ts:115-116`, `installer.py:1790` (хардкод `"1"`) |
| 4 | Lite идёт через `enableFsr4 → set_fsr4_build → install_fsr4_build(enable_int8=True) → _replace_fsr4`, который пишет ini и копирует DLL | Подтверждена | `src/hooks/useConfig.ts:826-859`, `py_modules/optiscaler/service.py:486-508`, `installer.py:1767-1813` |
| 5 | `restore_fsr4_build` возвращает bundled DLL, но НЕ трогает ini | Подтверждена | `installer.py:1816-1823` (`_replace_fsr4(..., enable_int8=False)` → блок записи ini пропускается) |
| 6 | Live-контроль не умеет переключать модель FSR 4 | Подтверждена | `asi/live.cpp:52-63` (`fields[]` без `Fsr4ForceEnableInt8`), `py_modules/optiscaler/live_fields.json:248-252` (read-only `Int`), `asi/tests/live_tests.cpp:292` (батч с `Fsr4ForceEnableInt8` явно отклоняется) |
| 7 | Пресет `fsr4` (auto) на RDNA2 APU ненадёжен | Подтверждена как риск | `src/config/basic.ts:296-298` (`needsForcedInt8`), `BasicPanel.tsx:398-399, 421` (`int8Route`, `needsInt8`) |
| 8 | `service.restore_fsr4_build` не требует restore point, в отличие от `set_fsr4_build` | Подтверждена (найдено при анализе) | `service.py:510-520` (нет проверки `restorepoint.info`) vs `service.py:496-499` |

## 3. Маппинг пресетов (нормативный)

Оба пресета пишут одинаковые бэкенды и `UpscalerIndex=0` (FSR 4 внутри
`fsr31`-бэкенда) и `Fsr4Preset=auto`. Отличаются **только DLL** и
**только `Fsr4ForceEnableInt8`**.

| Пресет (id) | Метка | DLL в папке игры | `Fsr4ForceEnableInt8` | `Fsr4Update` | `UpscalerIndex` | `Fsr4Preset` | Бэкенды Dx12 / Dx11 / Vulkan |
|---|---|---|---|---|---|---|---|
| `fsr4-full` (новый) | FSR 4.1.2 (полная) | bundled `amd_fidelityfx_upscaler_dx12.dll` (payload, SHA-256 `aad4fccc…ccace`) | `"0"` (Disabled — без принудительного INT8, SDK выбирает полную FP8-модель там, где GPU её поддерживает) | `"true"` | `"0"` | `auto` | `fsr31` / `fsr31_12` / `fsr31_12` |
| `fsr4-lite` (переименованный `fsr4-int8`) | FSR 4.1.2 Lite | community `4.1.2-lite-exact-20261122` (SHA-256 `b0bcbcac…7c07`) | `"1"` (Force INT8 — Lite в старом общем слоте) | `"true"` | `"0"` | `auto` | `fsr31` / `fsr31_12` / `fsr31_12` |

Правила:

- **Не использовать `auto` для ни одного из двух пресетов.** `auto` — это
  поведение OptiScaler по умолчанию, а не выбор модели: на APU оно может
  разрешиться в Lite (3), и пресет «полная» перестал бы быть полным.
  Явный `"0"` делает пресет распознаваемым по ini и честно означает
  «не форсить INT8».
- **Не использовать bundled + `"3"` (официальный Lite) в этой задаче.**
  Bundled + `3` — третья комбинация, а не один из двух запрошенных
  пресетов; замена community-Lite на bundled-Lite меняет семантику Lite
  без проверки, что провайдер SDK 2.4 на железе ведёт себя как pinned
  byte-exact сборка. Это отдельный follow-up (см. §9), а не часть этой
  спецификации.
- **`Fsr4Update` для обоих — `"true"`**, в т.ч. на RDNA2 APU, где
  `ffxUpscalerChanges(..., int8Route)` для FFX-версии отключает его:
  пресеты пишутся не через `applyChanges`/`ffxUpscalerChanges`, а через
  бэкенд, как сейчас `fsr4-int8`.
- **Пресет `fsr4` (FSR 3.X/4, auto) убирается из `UPSCALER_PRESETS`.**
  Он дублирует `fsr4-full` по бэкендам, но с неявной моделью и
  ненадёжен на RDNA2 (факт 7). Ини с `Fsr4ForceEnableInt8=auto` после
  удаления не должны автоматически отображаться ни как «полная», ни как
  Lite — это «ручная» конфигурация (см. §6, замечание Manual INT8).
  Schema/Advanced-панель и значения `auto` не трогаются.

## 4. Переходы bundled ↔ Lite

Оба перехода — замена DLL + запись ini **атомарно, одной транзакцией
бэкенда**, при остановленной игре. Обычный путь `applyChanges` для
этих двух пресетов запрещён: он пишет ini без DLL (и наоборот).

### 4.1. Lite → Полная (новый путь, зеркало `enableFsr4`)

Текущий `restore_fsr4_build` непригоден для этого: он не пишет ini
(факт 5) и `service.restore_fsr4_build` не требует restore point
(факт 8). Кодер должен расширить бэкенд так, чтобы выбор «полная»
за one вызов:

1. проверил `runtime_current` (иначе ошибка «Upgrade runtime in Setup first»);
2. проверил `restorepoint.info` (available + валидные metadata), как
   `set_fsr4_build` — **без restore point переход запрещён**;
3. проверил `require_stopped_install` (и пере-проверку внутри
   `target_transaction(require_stopped=True)` — игра могла стартовать
   во время проверки);
4. проверил SHA-256 bundled DLL в payload;
5. внутри транзакции: `_backup_items` → атомарная замена DLL →
   запись ini-пресета `fsr4-full` (§3) → обновление manifest
   (`fsr4_build` = запись о bundled, см. `fsr4build.identify`).

Рекомендуемый механизм — обобщить `installer._replace_fsr4` явным
параметром набора изменений ini (вместо флага `enable_int8` с хардкодом
`"1"`) и добавить сервисную операцию вида `enable_fsr4_full` /
расширенный `restore_fsr4_build(target_dir, preset="fsr4-full")` —
конкретная форма на усмотрение кодера, но контракт: **один вызов =
DLL + ini + manifest, всё или ничего**. `install_fsr4_build` и
`set_fsr4_build` для community-Lite при этом не меняются по смыслу.

Frontend: новый хук (аналог `enableFsr4` в `useConfig.ts`) с тем же
порядком: flush pending → `preserveExistingInstall` → сериализованный
вызов бэкенда → `forgetWrites` → reload → `clearTargetLiveActions`.
Оптимистичного обновления ini до ответа бэкенда нет.

### 4.2. Полная → Lite (существующий путь)

`enableFsr4` / `set_fsr4_build(STEAM_DECK_FSR4_BUILD_ID)` /
`install_fsr4_build(..., enable_int8=True)` — как сейчас. Добавить
только: идемпотентную проверку (см. §4.4) и переименование id/метки.

### 4.3. Состояния «не один из пресетов»

- Community DLL + ini не в точности `fsr4-lite` (например, вручную
  изменён `Fsr4ForceEnableInt8`): пресет не отображается выбранным,
  показывается замечание о ручной конфигурации (обобщение существующего
  `manual-int8` в `BasicPanel.tsx:1223-1228`).
- Bundled DLL + `auto` / `"2"` / `"3"`: тоже не отображается выбранным;
  ни один из двух пресетов не притянут.
- Выбор пресета не-FSR (fsr31, fsr22, xess, dlss) DLL **не трогает**
  (как сейчас): это вне scope. Но если community DLL при этом стоит —
  существующее предупреждение Fsr4Panel («selecting a settings preset
  alone does not restore this DLL») остаётся актуальным и не должно
  удаляться.

### 4.4. Идемпотентность

Повторный выбор уже активного пресета (DLL по SHA-256 — та же, ini —
та же) должен завершаться успехом **без** переписывания DLL и без
перезаписи ini. Проверка — до мутации, на бэкенде (или, минимум,
`fsr4Build` + `matches()` на фронте + бэкендная проверка SHA). Это
важно для «Полная»: без неё каждый повторный клик копировал бы 57 МБ.

## 5. Видимость и предупреждения по железу

Классификации — из `py_modules/optiscaler/sysinfo.py:46-52` и
`src/config/basic.ts` (`isRdna2Apu`, `needsForcedInt8`,
`supportsOfficialInt8`, `supportsInt8Override`):

| Пресет | Показывать когда | Предупреждение |
|---|---|---|
| `fsr4-full` | `gpu.vendor === "amd"`, GPU неизвестна, или уже выбран (`matches`) | На RDNA2 / RDNA3 (`fsr4: "experimental"` / `"int8"`) — «полная» FP8-модель может не поддерживаться и OptiScaler откатится на FSR 3; для этих GPU обычно подходит Lite. На RDNA4 — без предупреждения |
| `fsr4-lite` | `isRdna2Apu(gpu)`, или community DLL уже установлена (`fsr4Build === STEAM_DECK_FSR4_BUILD_ID`) | Как сейчас: experimental community DLL, не в anti-cheat играх. На RDNA3/RDNA4 и discrete RDNA2 — скрыть (сборка настроена под RDNA2 APU) |

Оба пресета — **restart-only** (см. §7): расширить `int8RestartOnly`
(`BasicPanel.tsx:512`) на оба id. Подписи в стиле существующих:
«Close the game first. Applies on next launch.»

## 6. Распознавание (`matches`) и замечания в UI

- `fsr4-full.matches`: бэкенды как в §3 + `Fsr4Update==="true"` +
  `UpscalerIndex==="0"` + `Fsr4ForceEnableInt8==="0"` + `fsr4Build === "bundled"`.
  Требование bundled — по SHA, не по manifest (`fsr4build.identify` —
  источник правды, как в `fsr4_status`).
- `fsr4-lite.matches`: как сейчас у `fsr4-int8` (ini) + `fsr4Build === STEAM_DECK_FSR4_BUILD_ID`.
- `matches` двух пресетов должны быть **взаимно исключающими** по
  любому достижимому состоянию ini/DLL.
- `BasicPanel`: `fsr4Selected`/`needsInt8` перецеливаются с удалённого
  `fsr4` на `fsr4-full` (предупреждение о возможном откате на FSR 3
  на RDNA2/RDNA3). Замечания «FSR 4 selected» заменить на текст по
  активному пресету: для полной — «bundled 4.1.2, FP8 model; verify
  watermark»; для Lite — существующий community-текст.
- `Fsr4Panel`: подсказки «Restore bundled upscaler» обновить: возврат
  к полной теперь делается выбором пресета в Basic (один вызов), а
  кнопка Restore остаётся только как восстановление DLL без записи ini
  (или удаляется, если кодер докажет, что дублирует новый путь — тогда
  убрать и из `service.restore_fsr4_build`? Нет: кнопка Restore —
  отдельный сценарий, не трогать её поведение, только тексты).
- `ffxUpscalerChanges(..., int8Route)`: не должен затирать
  `Fsr4ForceEnableInt8` (сейчас не затирает — сохранить).

## 7. Live — честное ограничение

Модель **не переключается в работающей игре**: `Fsr4ForceEnableInt8`
читается при создании апскейлера, а live-ASI не принимает это поле
(факты 6). Обе модели переключаются только выбором пресета в Basic
при закрытой игре; эффект — со следующего запуска. UX обязан это
говорить прямо:

- В описании обоих пресетов: «Close the game first. Takes effect on
  next launch — not live.»
- `onPick` для обоих: тот же restart-only путь, что сейчас у
  `fsr4-int8` (нет live backend-switch, нет `applyChanges`).
- Если игра запущена: бэкенд откажет (`require_stopped_install`),
  ошибка показывается через существующий `fsr4Error` Notice; ini и DLL
  остаются как были (не «половинчатое» применение).

Live-возможность добавления `Fsr4ForceEnableInt8` в `asi/live.cpp` —
вне scope: это перестройка ABI (offsets, schema, тесты), а чтение при
создании апскейлера может не дать эффекта без rebuild.

## 8. Что менять (по слоям, «что», не «как»)

- **Domain/config (TS):** `src/config/basic.ts` — два пресета §3,
  удаление `fsr4` из `UPSCALER_PRESETS`, rename `fsr4-int8` →
  `fsr4-lite`, обновить `needsForcedInt8`/`int8Route` потребители.
- **Frontend:** `src/components/BasicPanel.tsx` (видимость,
  restart-only, замечания, маршрутизация `onPick` обоих пресетов на
  бэкенд-хуки), `src/hooks/useConfig.ts` (новый хук «полная»,
  зеркало `enableFsr4`), `src/components/Fsr4Panel.tsx` (тексты),
  `src/api.ts` (новый callable, если введён новый метод).
- **Backend (Python):** `py_modules/optiscaler/installer.py`
  (`_replace_fsr4` — явный ini-набор; `restore_fsr4_build` или новый
  путь записи пресета), `py_modules/optiscaler/service.py`
  (restore-point/runtime/stopped проверки на пути «полная»),
  `py_modules/optiscaler/fsr4build.py`/`constants.py` — только если
  потребуется запись bundled в manifest (сейчас `restore` пишет
  `manifest["fsr4_build"] = {}` — решить, оставлять или нормализовать
  к `BUNDLED_BUILD`-записи; критерий: `identify()` по SHA — источник
  правды для UI, manifest — для отката).
- **НЕ трогать:** `asi/live.cpp`, `live_fields.json`, generated-схемы
  (опции `0..3` уже есть), `defaults/OptiScaler.reference.ini`,
  `FSR4_BUILDS` (community-сборка одна), `set_fsr4_build`/
  `install_fsr4_build` по смыслу.
- **Тесты (только `test-writer`, если запущен):** `scripts/test_fsr4.py`,
  `scripts/selftest.py` (таблица валидности пресетов §3), TS-тесты
  matching/видимости. Кодеры тесты не пишут.

## 9. Критерии приёмки

- [ ] В Basic одновременно видны оба пресета: «FSR 4.1.2 (полная)» и
      «FSR 4.1.2 Lite» (на железе, где оба применимы по §5).
- [ ] Выбор «полная» из состояния community: DLL в папке — bundled
      (SHA-256 `aad4fccc…ccace`), ini: `Fsr4ForceEnableInt8=0`,
      `Fsr4Update=true`, `UpscalerIndex=0`, бэкенды `fsr31/fsr31_12/fsr31_12`.
- [ ] Выбор «полная» при уже bundled+`0`: успех без переписывания
      файлов (идемпотентность).
- [ ] Выбор «полная» без restore point: ошибка, файлы не меняются.
- [ ] Выбор «полная» при запущенной игре: ошибка, файлы не меняются.
- [ ] Выбор Lite из состояния bundled: DLL — community
      (SHA-256 `b0bcbcac…7c07`), ini `Fsr4ForceEnableInt8=1`,
      `Fsr4Update=true`, `UpscalerIndex=0` (как сейчас).
- [ ] Переход Lite → Полная → Lite → Полная повторяется без
      ручных правок ini/DLL.
- [ ] `matches` двух пресетов взаимно исключающи; ini с `auto`/`2`/`3`
      не отображается ни как «полная», ни как Lite.
- [ ] Пресет `fsr4` (auto) отсутствует в Basic; Advanced-схема не
      затронута (`selftest` по валидности пресетов §3 зелёный).
- [ ] Оба пресета помечены restart-only; live backend-switch для них
      не предлагается; текст «Close the game first / next launch»
      присутствует в описаниях.
- [ ] `scripts/test_fsr4.py` и `scripts/selftest.py` зелёные
      (если тесты писал test-writer; иначе — минимум: сборка
      `pnpm build`/`npm run build` + ручной прогон `scripts/selftest.py`).
- [ ] Ручная проверка на устройстве (не автоматизируемо здесь):
      RDNA4 — полная (watermark FP8), RDNA2 APU — Lite работает,
      полная на APU — либо работает, либо честный fallback на FSR 3
      с предупреждением (не «молча Lite»).

## 10. Риски

1. **Семантика `Fsr4ForceEnableInt8=0` на железе без FP8-модели
   (RDNA2/RDNA3) не проверена** — `FSR4ModelSelection` нет в
   репозитории. Если `0` ведёт не в fallback, а в INT8 Lite по
   умолчанию, «полная» на APU будет ложной. Митигация: предупреждение
   §5 + ручная проверка критерия; не заявлять полную как рабочую на
   RDNA2/RDNA3 до проверки на устройстве.
2. **Атомарность «полная»**: если ini запишется отдельно от DLL,
   crash/ошибка между шагами оставит bundled DLL с `Fsr4ForceEnableInt8=1`
   (или наоборот). Требование §4.1 (одна транзакция) — обязательное.
3. **Community DLL**: anti-cheat, experimental; сохраняется статус-кво,
   риск не растёт.
4. **Удаление `fsr4`**: сохранённые конфигурации с `auto` теряют
   подсветку пресета в Basic (не теряют сами настройки). Приемлемо —
   они уже не выбирали модель.
5. **`fsr4Build` по SHA, а не по manifest**: ручная подмена DLL без
   обновления manifest должна распознаваться как «неизвестная сборка»,
   а не как «полная». Не менять `identify()` на чтение manifest.
6. **Restore-point parity**: если путь «полная» забудет проверку
   restore point, откат к предыдущей DLL станет недоступен именно
   после первого перехода — регрессия против `set_fsr4_build`.

## 11. Открытые вопросы / follow-up (не блокеры)

- Bundled + `Fsr4ForceEnableInt8=3` (официальный Lite без community
  DLL): проверить на устройстве, совпадает ли поведение провайдера
  SDK 2.4 с pinned 4.1.2l-exact. Если да — будущая спецификация может
  заменить community-Lite на bundled+3 и убрать download. В этой задаче
  не делать.
- Должен ли выбор не-FSR пресета при установленной community DLL
  предлагать возврат к bundled? Сейчас — нет; решение отложено.
- Стоит ли `restore_fsr4_build` (кнопка в Fsr4Panel) тоже писать ini?
  Нет — она по контракту восстанавливает только DLL; полная — через
  Basic-пресет.
