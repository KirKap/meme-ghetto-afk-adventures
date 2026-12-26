# Документация проекта Meme Ghetto · AFK Adventures

Версия в репозитории: **0.4.1** (Windows x64, Godot 4.4.1, GDScript + C# WPF-лаунчер + нативный модуль защиты).

## Состав документации

| Файл | Что описывает |
|---|---|
| [ARCHITECTURE.md](ARCHITECTURE.md) | Карта репозитория, слои, поток выполнения, окна и рендер, взаимодействие модулей |
| [GAMEPLAY.md](GAMEPLAY.md) | Все игровые механики и формулы: бой, герои, навыки, таланты, предметы, экономика, зоны, оффлайн |
| [DATA.md](DATA.md) | JSON-справочники, структура состояния `model.s`, формат сохранений, экспорт/импорт, настройки |
| [BUILD_AND_RELEASE.md](BUILD_AND_RELEASE.md) | Сборка игры и нативного модуля, лаунчер, подпись, тесты, релизный цикл |
| [DEVELOPMENT.md](DEVELOPMENT.md) | Как дорабатывать проект: точки расширения, инварианты, подводные камни, типовые рецепты |

## Кратко о продукте

- Групповая фэнтезийная AFK-RPG: бой, добыча и экипировка идут автоматически, игрок настраивает состав, ротацию, таланты и экипировку.
- Шесть героев, 10 зон (2 главы по 5 зон), 5 локальных профилей, до 24 часов оффлайн-фарма.
- Основное окно — узкая безрамочная полоса-«полоска» (viewpoint 1280×240) с видом боя и HUD. Остальные экраны (склад, умения, таланты, группа, карта, кузница, настройки, статистика, находки, сравнение, отчёт, таверна) открываются дочерними окнами `Window`.
- Хранение — локальные файлы в `%APPDATA%\MemeGhettoAFKAdventures\profiles`. Сеть нужна только лаунчеру для обновлений.
- Распространение — подписанный лаунчер (`AFK-Launcher-win-x64.zip`) и игровой ZIP (`AFK-Adventures-win-x64.zip`) с манифестом.

## Быстрая навигация по коду

- Игровая логика (чистая, без UI): `game/items.gd` → `game/skills.gd` → `game/combat.gd` (цепочка наследования `RefCounted`).
- Оффлайн-симуляция: `game/offline.gd` (использует `combat.gd`).
- Хранилище: `game/repository.gd`, фоновая загрузка: `game/profile_load.gd`.
- Интерфейс и оркестрация: `game/main.gd` (наследует `game/band.gd`, `Node2D`), отрисовка боя — `game/band.gd`.
- Данные баланса: `game/catalog.json`, `polish.json`, `talents.json`, `rank_options.json`, `gear_rules.json`, `effects.json`, `regions.json`, `enemy_frames.json`, `foe_frames.json`.
- Лаунчер: `launcher/Engine.cs`, `launcher/Main.cs`, `launcher/Main.xaml`.
- Защита от второго запуска: `native/guard.cpp` → `game/mga_guard.dll` через `game/guard.gdextension`.
- Сборка/релиз: `build.ps1`, `scripts/*.ps1`, `tests/*`, `guard_test.ps1`.
