# Данные, состояние и хранение

## 1. JSON-справочники (`game/`)

Все файлы читаются через `JSON.parse_string(FileAccess.get_file_as_string("res://..."))` в `_init`/полях классов `items.gd`, `offline.gd` (`combat.gd`), `band.gd`; `regions.json`, `enemy_frames.json`, `foe_frames.json` — в `band.gd`/`regions.gd`.

### `catalog.json` (база игры)

| Ключ | Тип | Описание |
|---|---|---|
| `heroes` | 6 объектов | `{id, name, job, weapon, stats:[hp, power, armor, interval, crit]}` |
| `abilities` | 72 объекта | `{id, name, text, k, hits, cd, cost, level, targets}` — 12 навыков на героя, индекс `hero*12+j` |
| `xp` | 100 чисел | порог опыта для перехода с уровня `i` на `i+1` (`xp[0]=0`; при загрузке заменяется из `polish.json`) |
| `hire` | 6 чисел | цена найма по порядку вступления (`0,300,2000,12000,60000,250000`) |
| `levels` | 6 чисел | требуемый `peak` уровня для найма (`1,10,25,40,60,80`) |
| `zones` | 10 строк | названия зон (2 главы по 5) |
| `foes` | 12 строк | названия врагов (6 на главу: 3 обычных, элита 1, элита 2, босс) |
| `slots` | 10 строк | названия слотов экипировки |
| `weapons` | 12 строк | названия оружия: `[6*slot + owner]` для слотов 0/1 (кинжал/меч/кастет/сфера/святой меч/булава; кинжал/меч/кастет/фокус/щит/тотем) |
| `rare` | 5 строк | названия редкостей |
| `weights` | 5 чисел | веса редкостей (`[45,35,16,3.5,0.5]`; перезаписываются из `polish.json`) |
| `scale` | число | шаг масштаба уровня `1.075` |
| `travel` | число | длительность пути в тиках `28` |
| `hp` | число | база HP обычных врагов `56` |
| `enemy_power` | число | база силы врага `4` |

`items.gd._init()` дополнительно копирует `balance.xp` в `d.xp` и `balance.weights` в `d.weights` — фактически **опыт и веса редкости берутся из `polish.json`**.

### `polish.json` (тюнинг баланса)

| Ключ | Назначение |
|---|---|
| `xp[100]`, `weights[5]` | актуальные таблицы опыта и весов редкости |
| `regular_chance_by_zone` | `{"5": 0.0033}` — шанс дропа с обычных врагов зоны 5 |
| `chance[4]` | шанс дропа предмета с врага tier 0..3 (`[0.005,0.025,0.1,1]`) |
| `repeat` | шанс доп. дропа с повторного босса (`0.1`) |
| `groups[3]` | `[[min,max]]` числа врагов: зоны 0–1, 2–4, глава II |
| `ore[4]` | шанс выпадения руды с врага tier 0..3 |
| `materials[5]` | сколько руды даёт разбор предмета редкости `q` (`[1,2,3,5,8]`) |
| `previous_xp[20]`, `xp_v1[30]` | старые таблицы опыта для миграции `migrate_xp()` (`xp_revision < 2`) |
| `chapter_bonus[2]` | `{gold, ore}` за первую победу над боссом главы |
| `mastery` | `{limit:50, fraction:0.2, growth:1.08, interval:5, bonuses:[0.01,0.01,0.005]}` |
| `guard_priority` | `{threshold:0.5, margin:0.1, critical:0.25}` — правило выбора цели «лечить танка или раненого» в `skills.lowest()` |

### `talents.json`

- `effects[11]` — названия эффектов (см. GAMEPLAY, раздел 4).
- `rate[11]` — процент за ранг каждого эффекта.
- `levels[4]`, `points[4]` — требования уровней и очков в ветке для tier 0..3 (`[1,10,25,40]`, `[0,6,15,24]`).
- `branches[18]` — по 3 ветки на героя: `{name, key, nodes[11]}`; `nodes[j]` — индекс эффекта (0..10) для `j`-го узла ветки; `key` — текст ключевого таланта.

### `rank_options.json`

- `thresholds[4]` = `[5,10,15,20]` — ранги открытия строк выбора.
- `effects`: словарь `kind → [название, значение_на_ранге5, ..._10, ..._15, ..._20]`; `kind`: `power, cool, cost, time, life, barrier, restore, focus, strength, armor, speed, crit, vital, income, aura`.
- `choices[72]` — по 3 варианта (`kind`) на каждый навык (4 строки = 4 порога).

### `gear_rules.json`

- `caps`: `[0.4, 0.15, 0.7]` — потолки `double_hit`, `triple_hit`, `cdr`.
- `critBase`: `1.75`.
- `weights`: веса аффиксов при генерации (для части аффиксов; по умолчанию 1, для 9 — 0.35 не на оружии).
- `ranges`: границы значений по тирам для аффиксов 4,8,9,10,11 (6 значений = 5 тиров).
- `flat`: базовые значения для остальных аффиксов.
- `minimum`: минимальные задержки умений (сек) для ключей 5, 17, 30, 52, 59, 71.

### `effects.json`

Массив 72 записей `[kind, "#rrggbb", count]` для визуального эффекта навыка (`band.gd:cast_effect`): `slash, poison, fan, lightning, beam, sky, impact, wave, heal, guard, chant, summon, passive`. Для 12 ключей (`2, 13, 31, 46, 58, 71, 4, 15, 25, 42, 57, 69`) вместо процедурного эффекта рисуется спрайт-сигнатура из `signatures.png` (`SIGNATURE_ROW`).

### JSON разметки спрайтов

- `regions.json` — 27 массивов (по числу листов в `band.gd:sprites`), каждый — список прямоугольников кадров `[x, y, w, h]`, вычисленных `regions.gd`. Индекс листа = позиция в `sprites`: `0 trail(36), 1 grove(16), 2 forest(16), 3 sigils(36), 4 cat(16), 5 wild(16), 6 shaman(36), 7-9 motion0-2(36), 10-11 rest0-1(36), 12-13 pose0-1(36), 14-18 gear1-5(81), 19-20 fall0-1(32), 21-26 hero0-5(40)`.
- `enemy_frames.json` — 2 массива: `[0]` 48 кадров обычных врагов (6 видов × 8 кадров), `[1]` 24 кадра боссов (2 вида × 12 кадров).
- `foe_frames.json` — 2 массива: `[0]` 32 кадра `elite_walk.png` (4 ряда × 8), `[1]` 20 кадров `foe_attack.png` (5 анимаций × 4?).

### Графика и прочие ресурсы

- Шрифт `RussoOne.ttf` (лицензия `OFL.txt`).
- Иконки/баннеры: `emblem.png/.ico`, `crest.png` (boot splash), `acronus.png` (арт шамана, 16 кадров `SHAMAN_BOXES`), `valley.png` (фон/небо), `atlas.png` (карта), `tools.png` / `tools_alpha.png` (иконки UI, 6×4 тайлов), `relics.png` (8×8), `art0_alpha.png`, `art1_alpha.png`, `art2_alpha.png` (арт навыков, по 24 кадра), `signatures.png` (12 сигнатур × 8 кадров в 64×64), `companion.png` (кошка 8+8 кадров), `boss_moves.png`, `mob_stride.png`, `elite_walk.png`, `foe_attack.png`, `gear1..5.png` (81 кадр), `hero0..5.png`, `shaman.png`, `trail/grove/forest/sigils/cat/wild/motion*/rest*/pose*/fall*.png`.
- Процедурные иконки: `gear_variants.gd` (id `123,124,168,175,242,360,575`) — 33×33 пиксель-арт → 64×64 `ImageTexture`, кэш `gear_textures` в `band.gd`.

## 2. Состояние `model.s` (единый словарь игры)

Создаётся в `combat.gd:create()`; дополняется по ходу. Хранится в сохранении целиком (кроме `items`/`dirty`, которые выносятся в страницы).

### Верхний уровень

| Поле | Тип | Смысл |
|---|---|---|
| `gear_revision` | int | версия правил экипировки (текущая 4; <4 — legacy-режим ресурсов/старых аффиксов) |
| `xp_revision` | int | версия таблицы опыта (2) |
| `save_schema_version` | int | 1 или 2 (2 при `gear_revision >= 4`) |
| `combat`, `loot` | int | состояния двух ГПСЧ (`roll("combat")`, `roll("loot")`); сид задаётся при создании |
| `tick` | int | общий счётчик тиков (100 мс) |
| `party` | int[] | id героев в активном составе (порядок = «Первым») |
| `heroes` | dict id→hero | герои (см. ниже) |
| `items` | dict uid→item | все предметы (в файл пишутся страницами) |
| `serial` | int | следующий uid предмета |
| `gold` | int | золото |
| `ore` | int[2] | руда: медь (глава I), лесной кристалл (глава II) |
| `peak` | int | максимальный достигнутый уровень |
| `focus` | int | id приоритетного героя для добычи или -1 |
| `zone` | int | текущая зона 0..9 |
| `open` | int | максимальная открытая зона 0..10 |
| `advance` | bool | режим автопохода |
| `paused` | bool | пауза (останавливает бой и оффлайн) |
| `wave` | int | текущая волна 0..6 |
| `cycle` | int | номер цикла волн в зоне |
| `walk` | int | оставшиеся тики пути |
| `road` | int | пройденный путь (для анимаций) |
| `en` | enemy[] | враги текущей встречи |
| `lost` | int[] | тики поражений за последние 300 с |
| `started` | int | тик начала встречи (для таймаута и появления) |
| `totems` | dict j→[expiry, nextPulse, power] | активные тотемы |
| `notice` | string | текущее уведомление о добыче |
| `notice_end` | int | тик окончания уведомления |
| `report`, `last_report` | dict | последний оффлайн-отчёт и его копия для «Повторного просмотра» |
| `counts` | `{wins,deaths,kills,gear,boss,rarity[5]}` | счётчики профиля |
| `log` | string | последняя запись о смерти героя (`"враг → герой • урон"`) |
| `profile` | int | номер слота (0..4) |
| `title` | string | имя отряда |
| `utc` | int | unix-время последней записи (для оффлайн-расчёта) |
| `filter` | int | сохранённый фильтр склада |
| `seen`, `seen_count` | int | маркеры «новых» предметов |
| `finds` | `[uid, name, q][]` | последние 40 находок q≥2 |
| `master_bonuses` | float[3] | профильные бонусы мастерства (золото, опыт навыков, редкость) |
| `transaction` | int | счётчик успешных массовых операций |
| `boss_ticks`, `boss_samples`, `aura_ticks` | int | статистика боссов и аур |
| `job` | string | идентификатор последнего оффлайн-отчёта |
| `pages`, `dirty`, `profile_id`, `item_count` | — | служебные поля сохранения (см. ниже); в `items` не входят в файл-заголовок |

### Герой (`heroes[id]`)

| Поле | Смысл |
|---|---|
| `id`, `lvl`, `xp`, `earned` | id, уровень 1..100, текущий опыт, всего получено опыта |
| `hp`, `energy` | текущие; `maximum`, `capacity` — производные |
| `combo`, `next` (тик атаки), `busy` (тик доступности), `action` (тик последнего действия), `last` (последний навык / -1) | тайминги боя |
| `eq` | dict слот→uid |
| `slots` | int[] активная ротация; `pending_slots` — отложенная |
| `cd` | dict j→тик готовности |
| `rank`, `practice` | dict j→ранг (1..20) и накопленная практика |
| `options`, `pending_options` | dict j→[4 столбца выбора] для модификаторов |
| `tal` (36 чисел), `planned`, `plans` | таланты, отложенный план, шаблоны по веткам |
| `preset` | сохранённая ротация для «Применить» |
| `dmg`, `heal`, `prevented`, `totem_damage` | счётчики для статистики |
| `buff` | dict тег→тик окончания; `slow` (сила замедления на врага) |
| `shield` | текущий щит |
| `row` | 0/1/2 — ряд |
| `sources` | dict тег→код источника эффекта (для иконок/подписей) |
| `second_wind`, `hot`, `res_used`, `counter`, `gift`, `swings`, `hurt`, `healed` | служебные боевые поля |
| производные (`power, physical, magical, attributes, crit_mult, raw_cd, cdr, double_hit, triple_hit, capacity, wisdom, resist, maximum, armor, speed, crit, block, inc, gold, learning, mods, unique, spec`) | пересчитываются `refresh()`, в файл попадают как есть (не критичны при загрузке, `refresh` вызывается при входе) |
| `mastery`, `master_picks` | ранг мастерства (уровень 100+) и выбранные бонусы |

### Предмет (`items[uid]`)

`{uid, owner (-1..5), slot (0..9), lvl, q (0..4), name, staff (bool), plus (0..10), locked (bool), aff: [[affixId, tier, value], ...], time (тик создания), base, sprite_id, unique?, allow_salvage?}`. Для уникальных `unique=true`, `locked=true`.

### Враг (`en[]`)

`{id, enter (тик входа), spawn, kind (0..11), lvl, tier (0..3), hp, maximum, power, armor, next (тик след. атаки), burn: [[owner, power, nextTick, count, key]], hit (тик последнего урона для всплывающего числа), action, buff, turn, slow?, damage, crit}`.

### Отчёт (`s.report` / `last_report`)

`{duration (сек), away (сек отсутствия), zone, gold, ore[2], xp: [[id, gained, lvlBefore, lvlAfter]], gear, kills, wins, losses, boss, rarity[5], best: [uid...]}`.

## 3. Формат сохранений (`%APPDATA%\MemeGhettoAFKAdventures\profiles\`)

- Путь: `user://profiles/` (Godot `custom_user_dir_name="MemeGhettoAFKAdventures"`).
- Блокировка запуска: `%APPDATA%\MemeGhettoAFKAdventures\instance.lock` (дескриптор держит `mga_guard.dll`).
- **Поколение профиля**: `{slot}-{16 цифр}.save`, `slot` 0..4. Формат файла: `SHA-256(32 байта) || var_to_bytes(record)`.
  - `record` = состояние `s` без `items`/`dirty`, но с `pages` (dict page→имя файла), `item_count`, `save_schema_version` (1 или 2), `utc`.
  - `profile_id` — 32 hex-символа, генерируется при первой записи; привязан к профилю.
  - История: при записи хранятся 4 последних поколения (`files.size() >= 4` → старейшее удаляется вместе со страницами предметов, не используемыми оставшимися поколениями); при загрузке перебираются от новых к старым.
- **Страницы предметов**: `items-{slot}-{sha256}.bin` — `SHA-256 || var_to_bytes({id, items: {uid: item}, save_schema_version:1})`; одна страница = 1024 uid (`page = int(uid/1024)`). Имя файла = хэш содержимого (дедупликация). `pages[page]` — ссылка из заголовка. `dirty[page]=true` — страница требует перезаписи.
- **Запись** (`write`): только грязные страницы, атомарно через `.tmp` + rename; заголовок пишется в `{slot}-{nextNum}.save.tmp` → rename. Проверка записанного файла перечитыванием.
- **Чтение**: проверка хэша, схемы (`1|2`), полноты страниц (`items.size()==item_count`); при ошибке — следующее поколение (`warning`), при отсутствии валидных — запрет записи. `deleted-{sha256(profile_id)}.done` — профиль удалён.
- **Удаление**: `erase-{slot}.pending` (содержит `profile_id`) → `recover_delete` удаляет все файлы поколений и страниц слота (после проверки, что `profile_id` совпадает), затем переименовывает маркер в `deleted-{sha256(profile_id)}.done`. Незавершённое удаление дозавершается в `acquire()` при каждом запуске.
- **Legacy (схема 1, до 0.4)**: перед работой `backup_legacy(slot)` копирует все поколения и страницы с префиксом `pre04-` (проверяя SHA-256).
- **Экспорт `.afk`**: `hash || var_to_bytes(data)`, где `data` = полный профиль без `pages, dirty, profile_id, profile, item_count`, с `transfer="MGA-04"`. **Импорт**: строгая валидация `transfer_data` (схема 1|2, типы `items/heroes/counts/totems/report`, `party/ore/en/lost`, `title` String, `utc` int, `zone` 0..9, `open` 0..10, `1..6` героев, `ore.size()==2`, ссылочная целостность `heroes→eq→items`, уникальность `uid` и `aff`), затем запись только в пустой слот с новой генерацией и `profile_id`.
- **Фоновая загрузка**: `profile_load.gd` в отдельном `Thread` читает, считает оффлайн, записывает результат и возвращает `model`.

## 4. Настройки (`user://window.cfg`)

`ConfigFile` в `%APPDATA%\MemeGhettoAFKAdventures\window.cfg`:

| Секция | Ключи |
|---|---|
| `window` | `top` (поверх окон), `screen` (монитор), `dpi` (Dpi на момент сохранения) |
| `v2` | `geom` (Rect2i основного окна), `framed`, `pref` (15/30/60 FPS), `factor` (масштаб UI 1.0..1.5), `zoom` (камера 1.0..1.5), `pinned` (у нижнего края), `effects` (0 — вся добыча, 1 — ценная, 2 — выкл.), `particles`, `numbers`, `compact`, `chime` |
| `sound` | `volume` (0..100), `muted` |
| `panels` | Rect2i окна «Склад» |
| `panel_monitor` | монитор окна склада |
| `panel_dpi`, `panel_logical` | DPI и логический размер окна склада |

В `testing`-режиме (`OS.is_debug_build()` и аргумент `qa`) настройки не читаются/не пишутся, профили — `user://qa-<pid>/`.

## 5. Лаунчер: файлы и манифест

- Установка по умолчанию: `<EXE>\Game` (или выбранная папка). Структура: `active.json` → `{active: "<версия>-<guid>", previous: "<версия>-<guid>"|null}`, папки версий с 8 файлами: `AFK.exe, AFK.pck, mga_guard.dll, README.txt, Godot.txt, OFL.txt, manifest.json, manifest.sig`; `update.lock`; кэш загрузки `<sha256>.part`; рядом с EXE — `LauncherData/settings.json` (`{folder, auto}`), `Downloads/`, `packages/` (локальный комплект из 4 файлов).
- `manifest.json` (UTF-8, подписываются точные байты): `schema_version=1`, `game_version`, `launcher_version`, `min_launcher_version`, `release_tag="v<game_version>"`, `platform="win-x64"`, `entrypoint="AFK.exe"`, `save_schema=1`, `profile_format=1|2`, `notes`, `game{name,size,sha256}`, `launcher{...}`, `files[6]{name,size,sha256}`.
- `manifest.sig`: 64 байта `r||s` (IEEE P1363), ECDSA P-256 / SHA-256; открытый ключ — `launcher/public.key`.
