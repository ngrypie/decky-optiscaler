# Дизайн UI: две модели FSR 4.1.2 в Basic-выборе апскейлера

- Репозиторий: форк `decky-optiscaler-fsr412lite/decky-optiscaler`, ветка `fsr412-lite-20261122`
- Источник требований: `specs/dual-fsr412.md` (пресеты `fsr4-full` и `fsr4-lite`, пресет `fsr4` (auto) удалён, переключение только с закрытой игрой)
- Статус: проектирование только UI. Код не менялся.
- Язык интерфейса: английский, как весь существующий UI. Русские названия из спецификации («полная») в UI не использовать.

## 0. Что реально есть в проекте (точка опоры)

- UI-стек: React 18 + `@decky/ui` 4.11.0, `@decky/api`. Других UI-библиотек нет; иконок в списке апскейлера нет и быть не может (см. ниже).
- `BasicPanel.tsx`: секция **Upscaler**, `ValueDropdown` над `DropdownItem` (`rgOptions: {data, label}[]`, `selectedOption`, `onChange`). В `rgOptions` нет описания и иконки — пункт списка это только текст.
- Описание пресета (`preset.description`) показывается только в `description` самого dropdown, и только на полной странице: `hint()` в `BasicPanel.tsx` возвращает `undefined` в компактном Quick Access (~310px). Поэтому различия между пресетами в компактном режиме не могут жить только в `description` — их несут `Notice` под dropdown (они `hint()`-ом не гейтятся).
- `Notice` из `src/components/Common.tsx`: `tone: "info" | "warn" | "error" | "success"`, опциональный `title`, левая полоса цвета тона, `Focusable` (обязательно, иначе D-pad не доскроллит). Это единственный декоративный примитив — новых компонентов не заводить.
- `Pill` / `Mono` / `KeyValue` — только для `Fsr4Panel.tsx`.
- `src/config/basic.ts`: `UPSCALER_PRESETS: Preset[]`, `Preset.matches(values)` видит только ini, а не DLL. Факт `fsr4Build` приходит пропом в `BasicPanel` (идентификация DLL по SHA-256, `identify()` — источник правды, не manifest).
- Текущие точки расширения: `fsr4Selected` (пресет `fsr4`), `int8Selected` / `int8PresetMatches` (ini + `STEAM_DECK_FSR4_BUILD_ID`), `int8RestartOnly`, `installingFsr4` / `fsr4Error`, ветка `onPick` для `fsr4-int8` (без `applyChanges`, через `onEnableFsr4`), `manual-int8` sentinel, цепочка Notices в конце секции Upscaler (строки 1216–1242).

## UX-сценарии

### Сценарий 1. RDNA2 APU (Steam Deck): выбор Lite
1. Пользователь открывает Basic → Upscaler. В списке оба пресета: `FSR 4.1.2 (full)` и `FSR 4.1.2 Lite` (см. порядок ниже).
2. Выбирает `FSR 4.1.2 Lite`. Dropdown блокируется (`installingFsr4`), под ним `Notice tone="info"`: «Switching to FSR 4.1.2 Lite…». Никакого live-переключения и кнопки «Switch now, without restarting».
3. Бэкенд скачивает/устанавливает community DLL и пишет ini (`Int8=1`) атомарно. После reload `fsr4-lite` подсвечен, показывается Notice Lite (experimental, anti-cheat, проверка провайдера в overlay, «next launch»).
4. При запущенной игре бэкенд отказывает — `Notice tone="error"` с текстом ошибки бэкенда, ini и DLL не меняются, пользователь закрывает игру и выбирает пресет заново (повторного клика по уже выбранному пункту нет — dropdown не disabled навсегда, только на время установки).

### Сценарий 2. RDNA4 / desktop AMD: выбор полной
1. В списке `FSR 4.1.2 (full)` есть, `FSR 4.1.2 Lite` скрыт (см. §Видимость).
2. Выбирает `FSR 4.1.2 (full)` из состояния community DLL. Notice «Switching to FSR 4.1.2 (full)…», затем success/info Notice полной: bundled 4.1.2, FP8-модель, проверить watermark.
3. Повторный выбор уже активной полной — бэкенд отвечает успехом без переписывания файлов (идемпотентность, §4.4 спецификации); UI при этом не должен показывать ложное «устанавливается» дольше одного reload-цикла.

### Сценарий 3. Переключение Lite → Полная → Lite
Оба перехода — через тот же dropdown, один вызов бэкенда на переход. Никаких промежуточных состояний «DLL заменена, ini не записан»: при ошибке (игра запущена, нет restore point, runtime не актуален) — только error-Notice, состояние не меняется.

### Сценарий 4. Ручная конфигурация (не пресет)
Пользователь вручную (Advanced или правкой ini) поставил `Int8=auto/2/3` на bundled DLL, или `Int8=1` без community DLL, или `Int8=0` с community DLL. Dropdown показывает не пресет, а sentinel «FSR 4.1.2 (manual)…», под ним warn-Notice с объяснением и подсказкой «выберите пресет — он выставит DLL и Int8 вместе, или правьте в Advanced». Пресет не «притягивается» ни к полной, ни к Lite.

### Сценарий 5. Не-FSR пресет при установленной community DLL
Выбор `FSR 3.X`, `XeSS` и т.п. DLL не трогает (как сейчас). В Basic — ничего особенного; предупреждение «выбор пресета сам DLL не восстанавливает» остаётся в `Fsr4Panel`. Если пользователь хочет вернуться к полной — он выбирает `FSR 4.1.2 (full)` в Basic (один вызов), а не кнопку Restore.

## Экраны и состояния

Экран один — секция **Upscaler** в `BasicPanel` (полная страница и Quick Access, `compact`). Отдельного экрана/вкладки не заводить. `Fsr4Panel` («Installed Files & FSR 4») меняется только текстами (§Компоненты).

### Порядок и подписи в списке «Override upscaler with»

`ValueDropdown` строит `rgOptions` из `upscalerChoices.map(p => ({data: p.id, label: p.label}))`. Иконок нет (ограничение Decky): различие — только текст пункта + `description` dropdown + `Notice` под ним.

| # | id | label (пункт списка) | description (dropdown, только не-compact) |
|---|---|---|---|
| 1 | `auto` | `Auto (leave the game alone)` | без изменений |
| 2 | `fsr4-full` | `FSR 4.1.2 (full)` | «Official bundled FSR 4.1.2, FP8 model (Int8 disabled). Close the game first. Takes effect on next launch — not live.» |
| 3 | `fsr4-lite` | `FSR 4.1.2 Lite` | «Experimental community Lite Exact build for RDNA2 APUs. Close the game first. Takes effect on next launch — not live.» |
| 4 | `fsr31` | `FSR 3.X` | без изменений |
| 5 | `fsr22` | `FSR 2.2.1` | без изменений |
| 6 | `xess` | `XeSS` | без изменений |
| 7 | `dlss` | `DLSS` | без изменений |

Порядок: полная перед Lite — официальная сборка является дефолтным выбором, Lite — нишевая community-сборка; соседство двух FSR 4.1.2 рядом делает сравнение очевидным. Слово «(full)» — единственное визуальное отличие в списке; не добавлять суффиксы «— official / — community» в label: в 310px колонке строка обрежется, а описание уже различает происхождение.

### Видимость по железу

Источник: `gpu.vendor`, `gpu.generation`, `gpu.fsr4` (`"native"|"int8"|"experimental"|"unsupported"|"unknown"`), `isRdna2Apu(gpu)` из `src/config/basic.ts`, `fsr4Build`.

| Пресет | Показывать, когда | Скрывать, когда |
|---|---|---|
| `fsr4-full` | `vendor === "amd"`; GPU неизвестна (`!gpu?.vendor`); уже выбран (`fullMatches`, см. ниже — по ini **и** `fsr4Build === "bundled"`) | `vendor` — не AMD и пресет не выбран (например, Nvidia с `fsr31` в ini). |
| `fsr4-lite` | `isRdna2Apu(gpu)`; community DLL уже установлена (`fsr4Build === STEAM_DECK_FSR4_BUILD_ID` — тогда пресет остаётся доступен, чтобы можно было вернуться к нему сознательно и чтобы dropdown не «терял» текущий выбор) | RDNA3, RDNA4, discrete RDNA2 (не APU), Intel, неизвестная GPU — если community DLL не установлена. |

Иными словами: на не-RDNA2 APU Lite **скрыт** (это не «виден, но с предупреждением» — сборка настроена под RDNA2 APU, а на RDNA3/RDNA4 official bundled уже покрывает INT8/Lite-поведение). Исключение — только уже установленная community DLL. Если `fsr4Build` ещё не загружен (`undefined`), не прятать Lite по build-причине: решение только по GPU, как сейчас в `upscalerChoices`.

Предупреждения по железу при выбранной полной (см. Notices): на `gpu.fsr4 === "experimental"` / `"int8"` / `"unsupported"` (RDNA2/RDNA3 и не покрытые GPU) — FP8-модель может не поддерживаться, возможен откат на FSR 3; на RDNA2 APU дополнительно «для этих GPU обычно подходит Lite». На `native` (RDNA4) — без предупреждения. На `unknown` — нейтральный info-Notice полной без заявления о работе FP8.

### Состояния секции Upscaler

1. **Обычное (ни один FSR-4.1.2 пресет не выбран)** — только dropdown. `Notice` про FSR 4 не показываются.
2. **Выбрана полная (`fullMatches`)** — см. Notices ниже; без кнопки live-переключения.
3. **Выбрана Lite (`liteMatches`)** — см. Notices ниже; без кнопки live-переключения.
4. **Ручная конфигурация** — sentinel + warn-Notice.
5. **Установка/переключение в процессе** (`installingFsr4` не null) — dropdown `disabled`, `Notice tone="info"`, заголовок по цели: «Switching to FSR 4.1.2 (full)…» / «Switching to FSR 4.1.2 Lite…». Тело: для Lite — «Downloading and enabling the Steam Deck upscaler.» (существующий текст), для полной — «Restoring the bundled upscaler and setting the FP8 model.» Не использовать `toaster` — как сейчас, только Notice.
6. **Ошибка переключения** (`fsr4Error`) — `Notice tone="error"`, заголовок единый: «FSR 4.1.2 switch failed», тело — строка ошибки бэкенда verbatim (см. §Заметки для кодера: что должно прийти от API). Кнопки «Retry» не заводить: повтор — повторный выбор пресета в dropdown (dropdown не disabled). Существующий `switchError` (live-переключение) к этим двум пресетам не относится.
7. **Пропущенный обработчик** — если `onEnableFsr4Full`/`onEnableFsr4` не передан (QuickPanel/NowPlaying/GameDetail обязаны прокидывать оба), вместо молчаливого `return` показать `fsr4Error` «FSR 4.1.2 switching is not available here.» (первая итерация: это защитная ветка, не основной сценарий).
8. **Загрузка `fsr4Build`** — пока `fsr4Build === undefined`, `fullMatches`/`liteMatches` не считаются: dropdown показывает ini-пресет по `activeUpscalerPreset` как сейчас, Notice про полную/Lite не показываются. Не показывать manual-Notice на пустой загрузке.
9. **Игра запущена при выборе пресета** — UI не блокирует выбор и не проверяет сам: откат делает бэкенд (`require_stopped_install`), UI показывает error-Notice (состояние 6). Текст «Close the game first» присутствует в обоих `description` и в Notices, чтобы пользователь понял причину без чтения кода ошибки.

### Notices при выбранной полной

Показываются сразу под dropdown (вместе с существующим plain-текстом про community, который при полной скрыт — он только про Lite). Цепочка приоритетов — одна Notice, как сейчас в конце секции (убрать `!compact` с ветки полной):

| Условие | tone | title | Текст |
|---|---|---|---|
| `fullMatches` и `gpu.fsr4` ∈ `experimental/int8/unsupported` | `warn` | «FSR 4.1.2 (full) — may fall back to FSR 3» | «This GPU may not support the full FP8 model. OptiScaler may fall back to FSR 3. Verify the in-game FSR watermark. Close the game first to switch — takes effect on next launch.» + только на RDNA2 APU: «For RDNA2 APUs, FSR 4.1.2 Lite is usually the working choice.» |
| `fullMatches` и `gpu.fsr4` ∈ `native/unknown` или `gpu` неизвестна | `info` | «FSR 4.1.2 (full) selected» | «Bundled official 4.1.2 with the FP8 model. Verify the active model with the in-game FSR watermark. Close the game first to switch — takes effect on next launch.» |

### Notices при выбранной Lite

| Условие | tone | title | Текст |
|---|---|---|---|
| `liteMatches` | `info` | «FSR 4.1.2 Lite (community)» | «Experimental community Lite Exact build. Avoid games with anti-cheat. Confirm the 4.1.2l-exact provider in OptiScaler's overlay. Close the game first to switch — takes effect on next launch.» |

Дополнительно, пока Lite виден в списке (но не выбран), существующий plain-текст под dropdown сохраняется как есть: «The Steam Deck preset downloads a modified game DLL redistributed by the community. Avoid using it in games with anti-cheat.» (гейт: `upscalerChoices.some(p => p.id === "fsr4-lite")`). Не дублировать его в Notice при выбранной Lite — достаточно одного из двух текстов.

### Ручная (не пресетная) конфигурация Int8

Распознавание — по совокупности ini (`Dx12Upscaler=fsr31`, `Fsr4Update=true`, `UpscalerIndex=0`, `Fsr4Preset=auto`) и DLL (`fsr4Build`). Пресет считается выбранным только при полном совпадении; иначе — manual:

| `Fsr4ForceEnableInt8` | DLL | Что показывает UI |
|---|---|---|
| `"0"` | bundled | `fsr4-full` |
| `"1"` | community (`STEAM_DECK_FSR4_BUILD_ID`) | `fsr4-lite` |
| `auto` | bundled | manual — «Int8: auto (manual)» |
| `"2"` / `"3"` | bundled | manual — «Int8: RDNA2-forced / Lite-forced (manual)» |
| `"0"` / `"1"` | не та DLL (bundled+`1`, community+`0`, неизвестная/иная сборка) | manual — «DLL and Int8 do not match a preset» |
| любое из `auto/2/3` + community DLL | community | manual |

Механика: один sentinel `manual-fsr4` (замена существующего `manual-int8`, который покрывал только `Int8=1`). `describe(code)` для sentinel строит подпись по фактическому `Int8`: `FSR 4.1.2 — Int8: auto (manual)`, `FSR 4.1.2 — Int8: forced (manual)`, иначе `FSR 4.1.2 (manual)`. `description` dropdown при manual: «Manual FSR 4.1.2 configuration — not one of the presets above. Choose a preset to set the DLL and Int8 together, or edit in Advanced.» (существующий `int8Selected && !int8PresetMatches` гейт заменяется на `isManualFsr4`).

Notice (приоритет выше, чем Notices полной/Lite):

- tone `warn`, title «Manual FSR 4.1.2 configuration»
- Текст: «This file does not match either FSR 4.1.2 preset (bundled + Int8 off, or community Lite + Int8 forced). Choose FSR 4.1.2 (full) or FSR 4.1.2 Lite to set the DLL and Int8 together, or edit Fsr4ForceEnableInt8 in Advanced.»

Ini с `auto` после удаления пресета `fsr4` **не** отображается ни как полная, ни как Lite — только как manual. Schema/Advanced и значения `auto/2/3` не трогаются.

### Что не меняется

- Пресет `auto` и все не-FSR пресеты: поведение, `applyChanges` + live-переключение backend — без изменений. `int8RestartOnly` расширяется до `fsr4RestartOnly` (см. Компоненты), но `canSwitchNow`/`switchNotReady` для не-FSR пресетов ведут себя как раньше.
- `ffxUpscalerChanges(..., int8Route)` не трогает `Fsr4ForceEnableInt8` — сохранить. Ветка `needsInt8 || ffxUpsNeedsInt8` Notice «FSR 4 on Steam Deck» перецеливается: `fsr4Selected` → `fullMatches`; текст — «Official 4.1.2 is bundled. Select FSR 4.1.2 (full) in Basic settings; recognized RDNA2 APUs can also try the experimental FSR 4.1.2 Lite preset.» Показывается только когда FSR-4 версия выбрана через «FSR version»-dropdown, а не через пресет — при выбранной полной/Lite Notices выше имеют приоритет.

## Компоненты

Новых компонентов не заводить. Все изменения — внутри существующих, в терминах проекта.

### `src/config/basic.ts` — пресеты

- `UPSCALER_PRESETS`: убрать `fsr4` (auto, `upscalerPreset(..., "auto")`). `fsr4-int8` → `fsr4-lite` (label `FSR 4.1.2 Lite`, description по таблице выше, `changes` без изменений, `matches` по ini без изменений). Вставить `fsr4-full` перед `fsr4-lite` (порядок таблицы).
- `fsr4-full`: `changes` как у удалённого `fsr4`, но `int8: false` (явный `"0"`, **не** `"auto"`) и `Fsr4Preset: AUTO`. `matches(values)` — ini-часть: `fsr31/fsr31_12/fsr31_12`, `Fsr4Update="true"`, `UpscalerIndex="0"`, `Fsr4ForceEnableInt8="0"`, `Fsr4Preset="auto"`. **DLL не проверяется в `matches`**, т.к. `Preset.matches` не получает `fsr4Build` — полная проверка живёт в `BasicPanel` (см. ниже). Не менять сигнатуру `Preset.matches` ради одного пресета; не менять `activeUpscalerPreset()` для остальных вызовов.
- `fsr4-lite.matches` — как сейчас по ini (`Int8="1"` + `Fsr4Update` + `UpscalerIndex="0"`), DLL-часть в `BasicPanel`.
- `needsForcedInt8` / `isRdna2Apu` / `supportsOfficialInt8` / `supportsInt8Override` — не менять определения; потребители перецеливаются в `BasicPanel`.

### `src/components/BasicPanel.tsx` — секция Upscaler

- **Предикаты** (локально, рядом с `fsr4Selected`/`int8Selected`):
  - `fullMatches = upscalerPreset?.id === "fsr4-full" && fsr4Build === "bundled"` (ini уже проверен `matches`; `fsr4Build === undefined` → `false`, см. состояние «Загрузка»).
  - `liteMatches = upscalerPreset?.id === "fsr4-lite" && fsr4Build === STEAM_DECK_FSR4_BUILD_ID`.
  - `fsr4Selected` заменяется на `fullMatches` (предупреждение о откате на FSR 3 на RDNA2/RDNA3 теперь относится к полной). `int8Selected`/`int8PresetMatches` заменяются на `liteMatches` + `isManualFsr4` (ниже).
  - `isManualFsr4`: `Dx12Upscaler=fsr31 && Fsr4Update=true && UpscalerIndex=0 && Fsr4Preset=auto` и `!fullMatches && !liteMatches` и `fsr4Build !== undefined`. Если `fsr4Build` неизвестен (не `bundled`, не community, не null) — manual с текстом «DLL and Int8 do not match a preset».
  - `needsInt8 = fullMatches && int8Route`; `ffxUpsNeedsInt8` — как сейчас, но с `!liteMatches && !fullMatches` вместо `!int8Selected`.
- **Видимость** (`upscalerChoices`): добавить фильтры по таблице §Видимость: `fsr4-full` — `!gpu?.vendor || gpu.vendor === "amd" || fullMatches`; `fsr4-lite` — `isRdna2Apu(gpu) || fsr4Build === STEAM_DECK_FSR4_BUILD_ID || liteMatches` (последний — страховка, пока `fsr4Build` не загружен).
- **`fsr4RestartOnly`** (переименовать `int8RestartOnly`): `fullMatches || liteMatches || picked === "fsr4-full" || picked === "fsr4-lite"`. Все потребители (`canSwitchNow`, `switchNotReady`, `switchSelectionStale`-ветка, `stale:`-ветка) — без изменений логики. Кнопка «Switch now, without restarting» для обоих пресетов не появляется.
- **State установки**: `installingFsr4: boolean` → `installingFsr4: "fsr4-full" | "fsr4-lite" | null` (или два флага — на усмотрение кодера, но Notice/заголовок должны различать цель). `busy` — как сейчас (`installingFsr4 !== null`). `fsr4Error` — без изменений (строка).
- **Props**: добавить `onEnableFsr4Full?: () => Promise<void>`; `onEnableFsr4` остаётся для Lite (не переименовывать — меньше churn в `GameDetail`/`QuickPanel`/`NowPlaying`). Прокидывать оба во всех трёх местах.
- **`onPick`**: ветка `if (preset.id === "fsr4-lite")` — как сейчас через `onEnableFsr4`; добавить зеркальную ветку `fsr4-full` через `onEnableFsr4Full`. Обе: `setFsr4Error(null)`, сброс `pickedBinding`/`picked`, `installingFsr4 = preset.id`, после успеха `setPicked(preset.id)`, после ошибки `setFsr4Error(String(error))`, `finally` — сброс installing. **Никакого `applyChanges`** для обоих. Если обработчик не передан — `setFsr4Error("FSR 4.1.2 switching is not available here.")` (см. состояние 7).
- **Dropdown**: `selected` — приоритет: `stale:`-ветка (только не-restartOnly) → `isManualFsr4 ? "manual-fsr4"` → `upscalerPreset?.id ?? rawUpscaler`. `describe` — sentinel-ветка по фактическому `Int8` (см. §Ручная конфигурация); `stale:`-ветка без изменений. `description` — приоритет: manual → `preset.description` (полная/Lite — с «Close the game first. Takes effect on next launch — not live.») → дефолт.
- **Notices** (цепочка в конце секции, порядок приоритетов): 1) installing/error; 2) manual; 3) fullMatches (warn/info по GPU); 4) liteMatches; 5) `needsInt8 || ffxUpsNeedsInt8`. Убрать `!compact` с ветки полной/Lite/manual. Plain-текст про community под dropdown — оставить, гейт `fsr4-lite` (см. §Notices при выбранной Lite).

### `src/components/Fsr4Panel.tsx` — только тексты

- Success-Notice «FSR 4 is present»: «Select **FSR 4.1.2 (full)** in Basic settings to use the installed library, then verify the active model with the in-game watermark. The FSR 4.1.2 Lite preset replaces this DLL only when selected.» (было «FSR 3.X/4»).
- Info-Notice «Return to official FSR 4.1.2»: «Close the game, then choose **FSR 4.1.2 (full)** in Basic settings — it restores the bundled DLL and sets the FP8 model in one step. Selecting another settings preset alone does not restore this DLL.»
- Кнопка «Restore bundled upscaler»: `description` уточнить — «Close the game first. Restores only the DLL — your upscaler preset and Int8 setting are unchanged.» Поведение не трогать.
- Notice «Community Lite (experimental)», `GPU_NOTE`, кнопка «Re-check installed files» — без изменений.

## Визуальные правила

- Только существующие примитивы Decky: `PanelSection`, `PanelSectionRow`, `DropdownItem` (через `ValueDropdown`), `ButtonItem`, `ToggleField`; `Notice`/`Pill`/`Mono`/`KeyValue` из `Common.tsx`. Новых CSS-классов, токенов и тем не заводить — в проекте нет дизайн-токенов (стили — инлайновые в `Common.tsx`).
- Цвета: только через `tone` у `Notice` (info `#1a9fff`, warn `#e8a33d`, error `#e05c5c`, success `#5ba85b`). `success` для FSR-4.1.2 Notices не использовать — полная/Lite это выбор с оговорками, а не «всё готово».
- Типографика: как у соседей — `Notice` 13px/1.45, plain-текст под dropdown 12px `#b8bcbf` (существующий стиль, не менять).
- `description` dropdown — только не-compact (`hint()`). В compact все смысловые тексты живут в `Notice` под dropdown; Notices для полной/Lite/manual не гейтить по `compact`.
- Никаких иконок/бейджей рядом с пресетами: Decky `rgOptions` не поддерживает; различение — label `(full)` vs `Lite` + description + Notice.
- `Focusable` у `Notice` уже встроен — не оборачивать дополнительно.

## Заметки для кодера

Приоритеты первой итерации:

1. `src/config/basic.ts` (два пресета, порядок, удаление `fsr4`) → `BasicPanel.tsx` (видимость, `fsr4RestartOnly`, Notices, `onPick` обеих веток) → прокидывание `onEnableFsr4Full` из `useConfig` в три точки → тексты `Fsr4Panel.tsx`. Хук «полная» (зеркало `enableFsr4`) — зона `useConfig`/`api`, дизайн его не определяет; UI ждёт только проп `onEnableFsr4Full?: () => Promise<void>`.
2. Не менять `asi/live.cpp`, `live_fields.json`, generated-схемы, `defaults/OptiScaler.reference.ini`, `FSR4_BUILDS`, `set_fsr4_build`/`install_fsr4_build` по смыслу (спецификация §8).

Требования к данным от API/бэкенда (учтёт architect):

- `fsr4Build` должен различать `"bundled"`, `STEAM_DECK_FSR4_BUILD_ID` (`4.1.2-lite-exact-20261122`), неизвестную сборку и `undefined` (не загружено). UI не должен угадывать DLL по версии файла — только по этому значению.
- Ошибка переключения должна прийти как строка, пригодная для показа пользователю: игра запущена («Close the game first…»), нет restore point, runtime не актуален, контрольная сумма bundled DLL не совпала. UI показывает её verbatim под общим заголовком «FSR 4.1.2 switch failed» — структурированных кодов ошибок UI в первой итерации не требует; если architect введёт коды, UI их игнорирует (строка обязательна).
- Идемпотентность (повторный выбор активного пресета — успех без переписывания) — свойство бэкенда; UI при успехе просто обновляет Notices по reload, никаких optimistic-обновлений `selected` до ответа бэкенда (как у Lite сейчас).

Можно упростить в первой итерации:

- Manual-подпись в `describe()` — только три варианта (`auto`, `forced`, прочее), без перечисления каждого значения `Int8` по отдельности.
- Предупреждение «may fall back to FSR 3» для `unknown` GPU — не показывать (нейтральный info полной), пока нет данных о железе.
- Не делать отдельный `Notice` для «picked, но ещё не подтверждён reload» — `installingFsr4` Notice + `picked` после успеха покрывают это; если после `onEnableFsr4Full` reload не подтвердил `fullMatches`, пользователь увидит manual Notice — это честное состояние, а не баг UI.
- Не трогать `GPU_NOTE` в `Fsr4Panel` и логику `ffxUpscalerChanges`.
