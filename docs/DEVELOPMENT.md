# Руководство разработчика

## 1. Быстрый старт

1. Установите Godot 4.4.1 Standard и положите exe в `tools/` (см. [BUILD_AND_RELEASE.md](BUILD_AND_RELEASE.md)).
2. Соберите guard: `./native/build.cmd` (появится `game/mga_guard.dll`; без него проект не запустится из-за `guard.gdextension`). В редакторе блокировка снимается автоматически, но DLL должна быть на месте.
3. Откройте `game/project.godot` в Godot. Главная сцена — `main.tscn` (`main.gd`).
4. Для отладки без реальных профилей: запуск debug-сборки с пользовательским аргументом `qa` (`-- qa`) → профили в `user://qa-<pid>/`, настройки не трогаются, вызывается `main.gd:demo()` (сейчас пустая).
5. Полная сборка и локальная проверка: `./scripts/release.ps1 -Version <X.Y.Z> -Mode DryRun` (см. BUILD_AND_RELEASE).

## 2. Правила, которые нельзя нарушать

1. **Детерминизм симуляции.** Вся случайность — только `roll("combat")` / `roll("loot")` (LCG от `s.combat` / `s.loot`). Не используйте `randi()`, `randf()`, `Time`, `OS` в `items.gd` / `skills.gd` / `combat.gd`. Оффлайн-прогон (`offline.gd`) обязан давать тот же результат, что и живой бой за те же тики — это проверяют `storage_test.gd`, `tests/profiles.gd`, `tests/upgrade401.gd`.
2. **`model.s` — единственный источник истины профиля.** Всё, что должно сохраняться, живёт в `s` (и в `heroes/items`). Вспомогательные данные сессии (`skills.support`, `aims`, `pulses`, `band.feed/drops`, `main.measures/window_start/loadout`) намеренно не входят в профиль и должны оставаться вне `s`.
3. **Потоки не трогают чужое.** `profile_load.gd` до `join()` работает только со своим `repo` и своим `model`; главный поток не читает его результат раньше времени. `auto_writer` получает копии; во время записи `s` на главном потоке продолжает меняться, а `s.dirty` после запуска потока очищается — изменения уходят в следующее поколение. Не мутируйте `s` из потоков.
4. **Сохранение только через `repository.write`/`write_snapshot`.** Не пишите файлы профилей напрямую. Новые поля `s` должны быть сериализуемыми через `var_to_bytes` (базовые типы, Array, Dictionary).
5. **Совместимость сохранений.** Не ломайте чтение схем 1 и 2 и legacy-профили (`gear_revision < 4`, `xp_revision < 2`). Новые обязательные поля добавляйте с дефолтами через `.get(...)`. При изменении формата предметов/экипировки повышайте `gear_revision` и добавляйте миграцию (как `legacy` в `items.gd`/`offline.gd`). Экспорт/импорт `.afk` валидируется в `repository.transfer_data` — при новых полях обновляйте и её.
6. **Лаунчер и манифест.** Набор файлов в игровом ZIP жёстко ограничен `Engine.Names` (6 файлов) + `manifest.json`/`manifest.sig`. Не переименовывайте и не добавляйте файлы без обновления лаунчера и `scripts/package.ps1`. Игровые JSON/тексты должны попадать под `include_filter` пресета экспорта.
7. **JSON-данные — основной способ менять баланс.** Формулы читают поля по именам; при добавлении ключей сохраняйте типы и размеры массивов (например, `choices` — 72 записи по 3, `abilities` — 72).

## 3. Типовые задачи

### Изменить числовой баланс
- Опыт/веса редкости — `polish.json` (`xp`, `weights`; `catalog.json` перезаписывается ими при загрузке).
- Шансы дропа/руды/группы врагов/бонусы глав/мастерство — `polish.json`.
- Базовые статы героев, навыки, XP-порог, найм, зоны, враги — `catalog.json`.
- Аффиксы — `gear_rules.json` (`caps`, `critBase`, `ranges`, `flat`, `weights`, `minimum`).
- Таланты — `talents.json` (`rate`, `levels`, `points`, `branches`).
- Модификаторы рангов — `rank_options.json` (`thresholds`, `effects`, `choices`).
- После правок прогнать `storage_test.gd`, `check.gd`, `test.gd` (через DryRun или вручную).

### Добавить/изменить эффект навыка
1. Числа/описание — `catalog.json:abilities[key]` (`text` показывается в UI).
2. Логика — `skills.gd:use()` (ветка `match key`) или `trigger()` для ключевых талантов; визуал — `effects.json[key]` (или добавить ключ в `SIGNATURE_ROW` + `signatures.png`).
3. Если эффект должен отображаться в панели статусов — добавить тег в `EFFECTS` (`main.gd`, словарь `tag→[навык-источник, подпись]`) и обрабатывать его в `single_hit`/`suffer`/`strike`/`totem_cap` и т.д.
4. Проверить `game/check.gd` (каждый навык применяется без «miss»).

### Добавить аффикс
1. Дописать название в `items.gd:AFFIX` (индекс = новый id; массивы `a` в `refresh`/`bonuses` имеют фиксированную длину 22 — расширьте до нового числа, и `hero_values` при необходимости).
2. Добавить в пул `random_affixes`, при необходимости — в `gear_rules.ranges/flat/weights`.
3. Проверить формулу в `refresh(h)` и отображение в `aff_text`/`comparison_rows` (`caps` и множитель `%`).

### Добавить предмет/иконку
- Иконки не хранятся в предмете как путь. `band.loot_icon(v)` вычисляет id спрайта из `owner/slot/staff/q/sprite_id`; для новых предметов с `sprite_id` см. ветку `count<5` (реликвии `600+8*q+…`) или дорисуйте процедурный вариант в `gear_variants.gd` (`IDS`, `pixel()`, `texture()`).
- Уникальные предметы завязаны на `owner` и обрабатываются в `refresh`/`skills.gd`/`strike` по `v.unique` и `h.id`; тексты — `main.unique_text()` и `compare()`.

### Добавить героя
Потребуется: `catalog.json` (`heroes` + 12 `abilities` + `weapons`), `COLORS` и (при новом id) отрисовка в `band.gd` (`sprite`-листы `heroN.png`, `sprites`, `regions.json` через `regions.gd`), `row` в `items.hire` (`[1,0,0,2,0,2]`), обработка в `skills.gd` (условия `h.id`), `COMBO`-лимиты, уникальные эффекты, `talents.json` (3 ветки), `rank_options.choices` (12 записей), `h.id` в проверках (`[3,5]` — магические, и т.д.), лаунчер (`Main.cs` рисует 6 героев из `regions.json`/`acronus.png`). Практически проще менять существующих.

### Добавить зону (главы III+)
Сейчас игра рассчитана на 10 зон (2 главы): массив `zones`/`foes`, `points` в `world()`/`map_view()`, `range(10)`/`range(11)` в `repository.transfer_data`, `[6]`-группы врагов в `polish.groups` (индекс `2 if chapter else …`), `d.chapter`-выражения (`chapter*6 + kind`), `balance.chapter_bonus[chapter]`, `ore[2]` (две валюты; в `offline`/`dismantle` циклы `for i in 2`), длина `band.SHAMAN_BOXES`/цвета зон ≥5, `balance.regular_chance_by_zone`. Нужно расширять осторожно, синхронно с UI-координатами карты (`pts` в `world()`/`map_view`) и лаунчером (`regions.json` для 6 героев — не связан с зонами).

### Изменить интерфейс
- Вся отрисовка — immediate-mode: `surface.draw_*`, `box`, `panel`, `label`, `btn(text,x,y,w,h,callable,pressed,color,size)`. Кнопки добавляются в глобальный `buttons` (для основного окна) или `panel_buttons`/`c.actions` (для дочерних); клик обрабатывается в `click(buttons, pos)`.
- Панели: `compact_view(h)` в `main.gd` — диспетчер дочерних окон; `paint(c)` — рамка окна, заголовок, кнопка закрытия, тулбар и вызов `compact_view`. Размер логического холста задаётся в `present()` (словарь `dim`); фактический размер окна считается `fit_panel`/`bounded_size`/`restore_panel`.
- Новое окно: добавить в `dim` (`present()`), при необходимости в `toolbar`/`LEFT_TABS`, ветку в `compact_view` и обработку в `panel_input` (ввод) и `close_one` (очистка состояния).
- Крупные экраны вне док-системы (Профили, Выбор героя, Таверна, Возвращение, Отчёт) рисуются через `panel_content()` в основном окне.
- Устаревшие «широкие» функции `inventory()`, `skill_ui()`, `world()`, `party_ui()`, `compare()` в текущем потоке не вызываются (остались для формата 1220×432) — при правках ориентируйтесь на `compact_view`/`bag_view`/`book_view`/`talent_ui`/`map_view`.
- Для нового экрана/окна помните про масштабирование: DPI-фактор (`display_factor`), `factor` (масштаб UI), `zoom` (камера), узкие экраны (`fit_center_tab`), `sync_panel_mode` (topmost несовместим с transient).

### Добавить поле состояния
1. В `combat.gd:create()` добавить значение по умолчанию.
2. Использовать с `.get(...)` в старых профилях (или мигрировать в `migrate_xp`/`legacy`).
3. Если поле часто меняется и большое — вынести в отдельную страницу, иначе оно попадёт в заголовок поколения.
4. Для корректного `comparison_key`/`build_signature` (сброс замеров) — добавить в `build_signature()`, если от него зависит сборка.

### Добавить настройку/окно настроек
- `window.cfg`: `main.gd:setup()` (загрузка), `remember()` (сохранение), `option()`/`config()` (изменение).
- UI настроек основного окна — `preferences()` (широкое) и ветка `"Настройки"` в `compact_view` (актуальное окно 330×206).

## 4. Известные особенности и подводные камни

- **`main.gd` и `band.gd`** — один класс по цепочке наследования; `main.gd` переопределяет `model`, `sprites` берутся из `band.gd`, `surface` переключается между `self` (основное окно) и `canvas` (дочернее окно) в `paint()`. Любая функция отрисовки использует текущий `surface`.
- **`band.gd:make_bell()`** генерирует WAV на 15435 сэмплов при старте (звук редкого дропа); `muted`/`volume` применяются к мастер-шине `AudioServer` (глобально).
- **`_process`**: при `testing` FPS не ограничивается по свёрнутости; при активных окнах перерисовка распределяется (`panel_frame`, `interval`) — не ожидайте перерисовки каждый кадр.
- **`autosave()`** срабатывает при `dirty.size() + staged_pages.size() > 2` (в `save()`) или по таймеру 30 с; при >6500 мкс на копирование страниц возвращает управление и ждёт следующего кадра (страницы остаются в `s.dirty`). Не добавляйте тяжёлую работу в `save()`.
- **Массовые операции >1000 предметов** идут асинхронно (`task_busy`), блокируя ввод; для проверки используется отдельный экземпляр `combat.gd` с копией `items`. Не мутируйте `s.items` в это время.
- **`comparison_uid`, `marked`, `plan`, `cache_key`** — состояние UI, не сохраняется (кроме `s.filter`).
- **`inventory`-фильтр** хранится в `s.filter` (0..7): 0 Экипировка, 1 Подходит, 2 Материалы, 3 Избранное, 4 Уникальные, 5 Надето, 6 Расходники, 7 Новое; `filters=[-2,-1,-1,-1,0]` (класс, слот, редкость, аффикс, мин. уровень); `rare_mask` — битовая маска редкостей; `max_level`; `item_kind` (0 все, 1 оружие, 2 броня, 3 бижутерия); `sorting` 0 дата/1 редкость/2 уровень/3 имя.
- **`regions.json`** пересчитывается скриптом `game/regions.gd` (нужен доступ к PNG в `res://` и запуск в проекте); при замене атласов обновляйте разметку и `enemy_frames.json`/`foe_frames.json` (они заданы вручную, не генерируются).
- **`demo()`** в `main.gd` пуст — удобная точка для QA-сценариев.
- `game/README.txt` в корне обновляется сборочным скриптом (версия подставляется регэкспом).
- Лаунчер и игра используют один и тот же `%APPDATA%\MemeGhettoAFKAdventures` (guard, профили, `window.cfg`); лаунчер запрещает ставить игру внутрь этой папки.
- Проверка `instance.lock`: файл может остаться после выхода — это нормально, блокировка держится дескриптором, а не содержимым файла. Не удаляйте и не «лечите» его вручную в коде.
- `game/README.md` (корневой `README.md`) — пользовательская и разработческая документация верхнего уровня; `RELEASE.md` — процесс релиза.

## 5. Полезные команды

```powershell
# Собрать guard отдельно
./native/build.cmd

# Headless-тесты логики (нужен tools/Godot_v4.4.1-stable_win64_console.exe)
./tools/Godot_v4.4.1-stable_win64_console.exe --headless --path game --script res://storage_test.gd
./tools/Godot_v4.4.1-stable_win64_console.exe --headless --path game --script res://check.gd
./tools/Godot_v4.4.1-stable_win64_console.exe --headless --path game --script res://test.gd
./tools/Godot_v4.4.1-stable_win64_console.exe --headless --path game --script res://stress.gd

# Пересчитать regions.json после смены атласов
./tools/Godot_v4.4.1-stable_win64_console.exe --headless --path game --script res://regions.gd

# Локальная приёмка и упаковка без публикации
./scripts/release.ps1 -Version 0.4.2 -Mode DryRun
./scripts/release.ps1 -Version 0.4.2 -Mode DryRun -Previous dist/v0.4.1

# Проверка блокировки второго запуска (не от администратора)
./guard_test.ps1 -Release qa/lock/release
```

Публикация (`Draft`/`Publish`) требует одобрения владельца и настроенного `gh`; для обычной разработки достаточно `DryRun`.
