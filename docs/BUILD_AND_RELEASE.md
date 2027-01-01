# Сборка, поставка и релиз

## 1. Требования (из README.md)

- Windows x64, PowerShell 7.2+, Git, .NET SDK 10 (x64) (закреплён в `tools/dotnet`, загрузчик `tools/dotnet-install.ps1`), Visual Studio Build Tools с компонентом C++ x64 и Windows SDK, `tar.exe`.
- Godot **4.4.1 Standard** (не .NET): положить в `tools/`:
  - `Godot_v4.4.1-stable_win64.exe`
  - `Godot_v4.4.1-stable_win64_console.exe`
  - `tools/templates/windows_release_x86_64.exe` (из `export_templates.tpz` той же версии).
- Для подписи релиза (только владелец форка): Windows CNG-ключ `MemeGhetto.AFK.Release.KirKap.1`, `gh` CLI с аккаунтом `KirKap`; обновления и релизы ведутся в форке `KirKap/meme-ghetto-afk-adventures` (оригинал — `Acronus1x/meme-ghetto-afk-adventures`).
- Каталоги `tools/`, `build/`, `dist/`, `qa/` в `.gitignore` и в репозиторий не входят.

## 2. Сборка игры — `./build.ps1`

1. Читает версию из `game/project.godot` (`config/version`).
2. Копирует оба бинарника Godot в `build/editor/` (создаёт `build/editor/_sc_` — self-contained режим, чтобы настройки редактора и кэш импорта не смешивались с пользовательскими).
3. `./native/build.cmd` — собирает `game/mga_guard.dll` (MSVC `cl`: `/std:c++17 /EHsc /O2 /MT /LD /W4 /utf-8`, линковка в `build/guard.obj`, `build/guard.lib`, `game/mga_guard.dll`).
4. Headless-шаги редактора (`Godot_..._console.exe --headless --path game ...`), любой `ERROR:` или `Safe save failed`/код ≠0 — остановка:
   - `--editor --import --quit` — импорт ресурсов;
   - `--script res://licenses.gd` — пишет `build/Godot.txt` (лицензии движка и сторонних компонентов);
   - `--export-release Windows ../build/AFK.exe` — экспорт по `game/export_presets.cfg`.
5. `./scripts/icon.ps1` — встраивает `game/emblem.ico` в `build/AFK.exe` (Win32 `BeginUpdateResource`).
6. Копирует `game/OFL.txt` в `build/`, подставляет версию в `build/README.txt`.
7. `tar.exe -acf Meme_Ghetto_AFK_Adventures_<ver>_Windows_x64.zip -C build AFK.exe AFK.pck mga_guard.dll README.txt Godot.txt OFL.txt` — промежуточный ZIP в корне.

### `game/export_presets.cfg`

- `platform="Windows Desktop"`, `x86_64`, `embed_pck=false` → рядом с `AFK.exe` идёт `AFK.pck`.
- `include_filter="*.json,*.txt"` (JSON и тексты попадают в PCK).
- `exclude_filter="test.gd,stress.gd,check.gd,regions.gd,storage_test.gd,licenses.gd"` — служебные SceneTree-скрипты в релиз не входят (но `repository.gd`, `profile_load.gd`, `offline.gd`, `gear_variants.gd`, `combat.gd`, `skills.gd`, `items.gd` — входят).
- Шаблон `../tools/templates/windows_release_x86_64.exe`.

### Нативный guard

- `native/build.cmd` ищет VS через `vswhere.exe`, вызывает `VsDevCmd.bat -arch=x64`.
- Заголовок `native/gdextension_interface.h` (MIT-уведомление Godot) используется для сигнатуры `mga_guard_init`.
- `game/guard.gdextension`: `entry_symbol="mga_guard_init"`, `compatibility_minimum="4.4"`, `reloadable=false`, библиотека `res://mga_guard.dll` для `windows.x86_64`.
- Если открываете проект в редакторе напрямую — сначала соберите guard, иначе GDExtension не загрузится (в редакторе блокировка сразу освобождается, но DLL должна существовать).

## 3. Лаунчер — `./tools/dotnet/dotnet.exe publish launcher -c Release -o build/launcher`

- `launcher/Launcher.csproj`: `net10.0-windows`, WPF + WinForms (для `FolderBrowserDialog`), `win-x64`, self-contained, single-file, compressed, `Version=1.2.2`, `AssemblyName=AFK-Launcher`, `DebugType=none`.
- Встроенные ресурсы: `Game/valley.png, acronus.png, crest.png, trail.png, tools.png, regions.json`, `emblem.png`, EmbeddedResource `public.key` (имя `Public`).
- Итог: `build/launcher/AFK-Launcher.exe` (один файл).

### Упаковка и подпись — `./scripts/package.ps1 -Version X.Y.Z [-OutDir dist/vX.Y.Z] [-Files build] [-Notes PATCHNOTES.md]`

1. Копирует `Meme_Ghetto_AFK_Adventures_<ver>_Windows_x64.zip` в `dist/vX/` под каноническим именем `AFK-Adventures-win-x64.zip`.
2. Достаёт лицензии .NET runtime из NuGet-кэша (`Microsoft.NETCore.App.Runtime.win-x64.txt`, `Microsoft.WindowsDesktop.App.Runtime.win-x64.txt`, `THIRD-PARTY-NOTICES.TXT`) в `build/launcher`.
3. Пакует `AFK-Launcher-win-x64.zip`.
4. Формирует `manifest.json` (`schema_version=1`, `game_version`, `launcher_version`, `min_launcher_version="1.0.0"`, `release_tag="vX.Y.Z"`, `platform="win-x64"`, `entrypoint="AFK.exe"`, `save_schema=1`, `profile_format=2`, `notes`, `game`, `launcher`, `files[6]` с размерами и SHA-256).
5. Подписывает точные байты UTF-8 `manifest.json` через `key.ps1` (ECDSA P-256 / SHA-256 / IEEE P1363) и пишет `manifest.sig`.
6. Печатает хеши файлов в `dist/vX/` (ровно 4 канонических ассета: `AFK-Adventures-win-x64.zip`, `AFK-Launcher-win-x64.zip`, `manifest.json`, `manifest.sig`).

### Ключ — `./scripts/key.ps1 [-Initialize]`

- Имя ключа в CNG: `MemeGhetto.AFK.Release.KirKap.1`, провайдер `MicrosoftSoftwareKeyStorageProvider`, неэкспортируемый (`ExportPolicy=None`), ECDSA P-256. Ключ форка был создан с `-Initialize` при замене `launcher/public.key` на публичную часть нового ключа.
- Проверяет совпадение публичной части с `launcher/public.key`.
- `-Initialize` создаёт ключ и `launcher/public.key` только если ключа и файла ещё нет; в существующем проекте запускать нельзя (иначе лаунчеры перестанут принимать подписи).

## 4. Релизный цикл — `./scripts/release.ps1`

### `-Mode DryRun` (локально, без сети)

1. `./build.ps1` → `./tools/dotnet/dotnet.exe publish launcher -c Release -o build/launcher` → `./scripts/package.ps1 -Version X.Y.Z`.
2. С временным `APPDATA` в `qa/` запускает headless Godot-тесты: `storage_test.gd`, `check.gd`, `test.gd`; падение при `ERROR|^miss `.
3. `./tools/dotnet/dotnet.exe run --project tests -- <dist/vX> [<Previous>]` — приёмочные тесты лаунчера.
4. Пишет локальную квитанцию `qa/vX.checked.json` (`commit`, хеши 4 ассетов, `tag`, хеш `PATCHNOTES.md`). Ничего не загружает.

### `-Mode Draft -Approve Draft-vX`

Требует: совпадение имени `X.Y.Z` с `project.godot`, чистый HEAD = квитанции, неизменность ассетов/`PATCHNOTES.md`, аккаунт `gh` = `KirKap`, репозиторий `KirKap/meme-ghetto-afk-adventures` публичный, HEAD в `main` совпадает. Создаёт черновик GitHub Release с тегом `vX` и 4 ассетами (запрещено перезаписывать существующий тег/релиз, версия должна превышать latest).

### `-Mode Publish -Approve Publish-vX`

Проверяет черновик (не prerelease, commit, 4 ассета), скачивает и сверяет SHA-256 всех 4 файлов, затем публикует `--draft=false --latest`.

### Чек-лист перед версией

1. Изменить код/данные, обновить `game/project.godot` (`config/version`), `PATCHNOTES.md`, при необходимости версию лаунчера в `Launcher.csproj`.
2. Убедиться, что нет секретов и локальных профилей; закоммитить.
3. Сохранить предыдущий комплект из 4 файлов в `dist/v<old>` для проверки обновления/отката.
4. `./scripts/release.ps1 -Version X.Y.Z -Mode DryRun [-Previous dist/v<old>]`.
5. Отдельно согласовать push в `main`; затем Draft → проверка → Publish.
6. Не публиковать GitHub `Source code.zip` как пакет игры. Имена файлов внутри игрового ZIP ограничены списком `Engine.Names`.

### Совместимость

- Манифест: `profile_format` 2 разрешён; `save_schema` 1 (лаунчер пока принимает только его).
- Сохранения схемы 2 требуют игры 0.4.0+; откат на версию с меньшим `profile_format` лаунчер блокирует (`Rollback()` проверяет `old.profile_format >= new.profile_format`).
- Изменение состава файлов в игровом ZIP требует обновления `Engine.Names` и нового лаунчера.

## 5. Тесты

| Тест | Запуск | Что проверяет |
|---|---|---|
| `game/storage_test.gd` | `Godot_..._console.exe --headless --path game --script res://storage_test.gd` | запись 5 раз → остаются 4 поколения; повреждение последнего файла → откат на предыдущее поколение; оффлайн-симуляция на −30, 60, 3600, 28800, 86400, 172800 с: тики, совпадение с живым `run()` (до 3600 с), идемпотентность повторного оффлайна, пауза |
| `game/check.gd` | то же, `--script res://check.gd` | все 72 навыка срабатывают без «miss»; прогон составов 1..6 по зоне 4 (1800 тиков); статистика крита |
| `game/test.gd` | то же, `--script res://test.gd` | скорость прогресса до 10 уровня по 6 стартовым героям (20 сидов) |
| `game/stress.gd` | то же, `--script res://stress.gd` | 100 000 предметов: генерация, запись, догрузка, память |
| `tests/profiles.gd` | `Godot --headless --path game --script res://../tests/profiles.gd -- create|check` (APPDATA должен содержать `/qa/`) | 5 слотов: create — живой прогон 8000 тиков + запись; check — совпадение прочитанного, оффлайн на +3600 с эквивалентен живому `run(36000)`, повторный оффлайн = 0 |
| `tests/upgrade401.gd` | запускается в `Program.cs` (или вручную) старой (0.3.17) и новой сборкой | профили 0.3.17 мигрируют в схему 2 с тем же результатом, что живой прогон; повторный запуск не начисляет награды |
| `tests/Program.cs` | `./tools/dotnet/dotnet.exe run --project tests -- <dir-new> [<dir-old>]` | полный приёмочный сценарий: установка, запуск, блокировка, подделка подписи, нехватка места, параллельная установка, битый ZIP/Zip Slip, отказ от схемы, оффлайн, докачка, миграция, повреждение и восстановление, запрет понижения и отката, неизменность профилей |
| `guard_test.ps1` | `./guard_test.ps1 [-Release qa/lock/release]` (без прав администратора, APPDATA подменяется на `qa/lock/...`) | первый запуск создаёт `instance.lock`; второй получает exit code 2; kill первого освобождает; устаревший lock не мешает и не изменяется; read-only lock → exit code 3; в логах `AFK_READY` |

Коды выхода игры при старте: `0` — успех; `2` — профиль занят (`MGA_GUARD_* = 32`); `3` — не загрузился guard / не открылся `instance.lock` / нет доступа к папке профилей.

## 6. Отладочный/QA-режим

- В debug-сборке Godot с пользовательским аргументом `qa` (`-- qa`): `repo.root = "user://qa-<pid>/"`, настройки не читаются, в конце `_ready()` вызывается `demo()` (в текущем коде пустой — точка для наполнения тестовыми данными), `top` не выставляется.
- Логи игры (`--log-file`) содержат строку `AFK_READY <версия> profiles=<путь> slots=<n>`.
- В релизной сборке `testing=false` всегда: `OS.is_debug_build()` ложен.
