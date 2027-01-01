# AGENTS.md — Meme Ghetto · AFK Adventures

## Проект и границы

- Это форк `Acronus1x/meme-ghetto-afk-adventures`; изменения форка ведутся в `KirKap/meme-ghetto-afk-adventures`. `upstream` не изменять.
- Игровая часть на Godot 4.4.1 (каталог `game/`, `native/`) не переписывается при задачах по .NET-части; поведение игры не менять.
- .NET-часть: `launcher/` (WPF + WinForms, `net10.0-windows`, версия 1.2.2), `tests/` (`net10.0-windows`), сборочные скрипты и документация.
- Локально закреплённый SDK: `tools/dotnet` — .NET SDK 10.0.405, рантаймы 10.0.16 (LTS). Обновление выполняется официальным `tools/dotnet-install.ps1` (например, `pwsh -File ./tools/dotnet-install.ps1 -Version 10.0.405 -Architecture x64 -InstallDir ./tools/dotnet -NoPath`). Каталог `tools/` не входит в git.
- Сборка лаунчера: `./tools/dotnet/dotnet.exe publish launcher -c Release -o build/launcher`.
- Сборка тестов: `./tools/dotnet/dotnet.exe build tests -c Release`.
- Приёмочные тесты: `./tools/dotnet/dotnet.exe run --project tests -- <dist/vX> <dist/vPrevious>` (для полного сценария нужны два каталога).
- Штатный релиз: `./scripts/release.ps1 -Version X.Y.Z -Mode DryRun [-Previous dist/vPrev]`; скрипт использует `tools/dotnet/dotnet.exe` и требует MSVC Build Tools с C++ x64 для `native/build.cmd`.
- Секреты, ключи и пользовательские данные в репозиторий и журнал не записывать.

## Журнал сборок

### 2027-01-01 14:32 (MSK) — игра 0.4.1 / лаунчер 1.2.1 — сборка (.NET 10), не опубликована

- **Статус:** собран и проверен локально; публикация и коммит не выполнялись.
- **Изменения и причины:**
  - `launcher/Launcher.csproj`, `tests/Tests.csproj`: `net8.0-windows` → `net10.0-windows` (перевод .NET-части на .NET 10 LTS без изменения кода и поведения).
  - `tools/dotnet`: локальный SDK 8.0.428 / рантайм 8.0.34 заменён на SDK 10.0.405 / рантайм 10.0.16 (последний стабильный .NET 10 на 01.01.2027, релиз 2026-12-08); установлен официальным `tools/dotnet-install.ps1`.
  - `scripts/release.ps1`: `publish` и `run tests` переведены на закреплённый `tools/dotnet/dotnet.exe` (с откатом на `dotnet`, если локального SDK нет).
  - `README.md`, `docs/BUILD_AND_RELEASE.md`: обновлены требования (.NET SDK 10 x64, закреплён в `tools/dotnet`), `net10.0-windows`, `Version=1.2.1` и команды запуска через локальный SDK.
  - Создан корневой ярлык `AFK.lnk` → `build/AFK.exe` (рабочая папка `build`, значок `build/AFK.exe,0`); цель и параметры проверены.
- **Затронутые файлы:** `launcher/Launcher.csproj`, `tests/Tests.csproj`, `scripts/release.ps1`, `README.md`, `docs/BUILD_AND_RELEASE.md`, `AGENTS.md`, `AFK.lnk`; локально (вне git) — `tools/dotnet/`.
- **Артефакты:**
  - `build/AFK.exe` (97 529 344 байт), `build/AFK.pck`, `build/mga_guard.dll` (существующий guard без пересборки), `Meme_Ghetto_AFK_Adventures_0.4.1_Windows_x64.zip`.
  - `build/launcher/AFK-Launcher.exe` (83 976 244 байт, FileVersion 1.2.1.0, один self-contained файл .NET 10.0.16).
  - `dist/v0.4.1/`: `AFK-Adventures-win-x64.zip` SHA-256 `AA7C747DBA174D5B901880992DCB009EBE7D50F56D542005C41271720E28E2B2`, `AFK-Launcher-win-x64.zip` SHA-256 `89DA1E27D1AAAAA0541AB2EB5DEEA2616987C9950B78E25586C10BBE1D94C8F8`, `manifest.json` SHA-256 `B1DFE29AB16F536464D68A55FB1B53A6824E96DFD11ABFC98158B35CA1F43FC4`, `manifest.sig` SHA-256 `E29382B97AD905A440F050E29857E592C91719681889BE4DB053418D5159EFC1`. Манифест: game 0.4.1, launcher 1.2.1, подпись ECDSA P-256 проверена.
  - `build/launcher/packages/` синхронизирован с четырьмя файлами `dist/v0.4.1/`.
- **Проверки:**
  - `dotnet publish launcher -c Release -o build/launcher`: успешно; `tests` Release: 0 предупреждений, 0 ошибок.
  - Headless Godot-тесты `storage_test.gd`, `check.gd`, `test.gd` с изолированным APPDATA: `PASS`, `crit OK`.
  - Приёмочные тесты `dotnet run --project tests -- dist/v0.4.1 qa/prev-v0.2.2`: exit 0, 14 × `OK`, 14 × `REJECT`, `ACCEPTANCE_PASS` (установка, запуск, guard, блокировки, подписи, ZIP/Zip Slip, докачка с Range, ремонт, запрет понижения и несовместимого отката, неизменность профилей). Предыдущий комплект 0.2.2 — временная локальная фикстура в `qa/` с манифестом, подписанным локальным ключом форка; в репозиторий не входит.
  - Сверены лицензии .NET 10.0.16 в `build/launcher` с NuGet-кэшем и хеши/размеры файлов манифеста.
- **Ограничения и оставшаяся работа:**
  - В этом окружении отсутствует MSVC Build Tools (`vswhere` не находит workload C++ x64), поэтому `./build.ps1` и `./scripts/release.ps1 -Mode DryRun` останавливаются на `native/build.cmd`. Шаги экспорта Godot (`--editor --import`, `licenses.gd`, `--export-release`, `icon.ps1`, сборка ZIP), публикация лаунчера, `package.ps1` и тесты выполнены штатными командами по отдельности с существующим `game/mga_guard.dll`; для полного `DryRun` нужна машина с MSVC.
  - `tests/Program.cs` с одним аргументом (без `<Previous>`) упирается в тестовый `Sim`, отдающий без Range только первые 1 МБ; это существующая особенность тестового сценария, не связанная с .NET 10. Полный прогон выполнен с двумя каталогами.
  - Публикация релиза в GitHub и фиксация изменений в git не выполнялись.
