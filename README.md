# 🤠 BANG! Tabletop Companion

> Less bookkeeping. More shootouts.

A cross-platform companion app for playing the physical BANG! card game. It keeps every player in sync while the cards, hidden intentions, and Wild West chaos stay where they belong—on the table.

[English](#english) · [Русский](#русский) · [Rules and implementation specification](./bang_rules_and_implementation.md)

> **Project status:** the game rules and implementation specification are complete. Development of the Flutter MVP is the next milestone.

---

## English

### What is it?

BANG! Tabletop Companion handles the routine parts of a physical game without replacing its cards. The app synchronizes seating order, turns, life points, characters, public distance modifiers, eliminations, and victory conditions across phones and tablets.

Physical cards, hands, the draw and discard piles, card checks, negotiations, and hidden intentions remain under the players' control.

### Core features

- Create a room on one device and join from others via QR code.
- Play locally over Wi-Fi without accounts, cloud services, or internet access.
- Support the 4–7 player role distribution of the base game.
- Keep the clockwise seating order and clearly show the active player.
- Track current and maximum life, including the Sheriff's bonus life point.
- Guide each turn through Dynamite, Jail, draw, play, and discard reminders.
- Calculate distances between living players and update them after eliminations.
- Optionally account for weapons, Mustang, Scope, and character modifiers.
- Handle lethal damage, last-moment survival, role reveal, rewards, and penalties.
- Determine the winning side after every confirmed elimination.
- Restore the current game state after a temporary disconnect.
- Target Android and iOS/iPadOS from one Flutter codebase.

### Companion, not a digital replacement

The MVP intentionally does not track cards in hand, reproduce the physical deck, or resolve every card automatically. Players continue to draw, play, discard, and reveal real cards at the table.

Physical role cards are the recommended mode for the first release. A future digital-role mode will use recipient-specific snapshots so that each client receives only its own hidden role.

### Local-first architecture

One device creates the room and becomes the authoritative host. It validates every command, owns the complete game state, resolves turn order and victory conditions, and sends a personalized snapshot to each connected player.

```mermaid
flowchart LR
    H["Host device<br/>Flutter + WebSocket server<br/>Authoritative game state"]
    H <-->|"Local Wi-Fi"| A["Android / iPhone<br/>Public state + own secrets"]
    H <-->|"Local Wi-Fi"| B["iPad<br/>Public state + own secrets"]
```

Game rules are separated from the transport layer. A common connection interface will allow a future online backend to be added without rebuilding the core UI or rule engine.

### Technology

| Area | Choice |
| --- | --- |
| UI and platforms | Flutter / Dart |
| State management | Riverpod |
| Navigation | `go_router` |
| Local networking | `dart:io`, `HttpServer`, WebSocket |
| Protocol | Versioned JSON messages with revisions |
| Room sharing | QR code and manual PIN |
| Models | Freezed + JSON serialization |
| Local storage | Preferences, secure storage, and game snapshots |
| Localization | English and Russian |

### Roadmap

- [x] Base-game rules and implementation specification
- [ ] Flutter project foundation, Material 3 UI, navigation, Riverpod, and EN/RU localization
- [ ] Public and private domain models, commands, validation, and state machine
- [ ] Role distribution, life, distance, elimination, and victory rule engine
- [ ] Recipient-specific snapshots and hidden-role privacy tests
- [ ] Authoritative local host and client connections over WebSocket
- [ ] Room creation, QR/manual joining, settings, and player lobby
- [ ] Clockwise seating, character selection, and synchronized turns
- [ ] Life tracking, lethal-damage confirmation, elimination, rewards, and penalties
- [ ] Public-card tracking and automatic distance calculation
- [ ] Reconnection, command deduplication, and snapshot recovery
- [ ] Testing on real Android and iOS/iPadOS devices and mixed local networks
- [ ] Optional post-MVP digital roles, online rooms, and game history

### Product principle

The app should stay quick and unobtrusive. It provides one trustworthy view of the table, but never asks players to record every card or replace the social deduction at the heart of the game.

---

## Русский

### Что это?

BANG! Tabletop Companion — кроссплатформенный помощник для физической карточной игры «Бэнг!». Он берёт на себя рутинные действия, не заменяя колоду: синхронизирует посадку, очерёдность ходов, жизни, персонажей, открытые модификаторы расстояния, выбывание и условия победы.

Карты на руках, колода и сброс, проверки верхней карты, переговоры и скрытые намерения остаются за игровым столом.

### Основные возможности

- Создание комнаты на одном устройстве и подключение остальных по QR-коду.
- Локальная игра по Wi-Fi без аккаунтов, облачного сервера и интернета.
- Поддержка распределения ролей базовой игры для 4–7 участников.
- Фиксация посадки по часовой стрелке и наглядное отображение активного игрока.
- Учёт текущих и максимальных жизней, включая дополнительную жизнь шерифа.
- Сопровождение хода: «Динамит», «Тюрьма», добор, розыгрыш и сброс карт.
- Расчёт расстояния между живыми игроками и его обновление после выбывания.
- Опциональный учёт оружия, «Мустанга», «Прицела» и способностей персонажей.
- Обработка смертельного урона, спасения, раскрытия роли, наград и штрафов.
- Определение победившей стороны после каждого подтверждённого выбывания.
- Восстановление состояния партии после краткого отключения.
- Поддержка Android и iOS/iPadOS из общей кодовой базы Flutter.

### Помощник, а не цифровая замена

MVP намеренно не хранит карты на руках, не воспроизводит физическую колоду и не разрешает автоматически каждую карту. Игроки продолжают брать, разыгрывать, сбрасывать и открывать настоящие карты за столом.

Для первой версии рекомендуется использовать физические карты ролей. В будущем цифровые роли можно добавить через персональные снимки: каждый клиент будет получать только собственную скрытую роль.

### Локальная архитектура

Одно устройство создаёт комнату и становится главным хостом. Оно проверяет все команды, хранит полное состояние партии, определяет следующего игрока и победившую сторону, а затем отправляет каждому участнику персональный снимок.

```mermaid
flowchart LR
    H["Устройство-хост<br/>Flutter + WebSocket-сервер<br/>Главное состояние партии"]
    H <-->|"Локальная сеть Wi-Fi"| A["Android / iPhone<br/>Общее состояние + свои секреты"]
    H <-->|"Локальная сеть Wi-Fi"| B["iPad<br/>Общее состояние + свои секреты"]
```

Игровая логика отделена от сетевого транспорта. Благодаря общему интерфейсу подключения онлайн-бэкенд можно будет добавить позже, не переписывая основные экраны и движок правил.

### Технологии

| Область | Решение |
| --- | --- |
| Интерфейс и платформы | Flutter / Dart |
| Управление состоянием | Riverpod |
| Навигация | `go_router` |
| Локальная сеть | `dart:io`, `HttpServer`, WebSocket |
| Протокол | Версионированные JSON-сообщения с ревизиями |
| Подключение к комнате | QR-код и ручной PIN |
| Модели | Freezed + JSON-сериализация |
| Локальное хранение | Настройки, защищённое хранилище и снимки партии |
| Локализация | Русский и английский |

### План разработки

- [x] Правила базовой игры и спецификация реализации
- [ ] Основа Flutter-проекта, Material 3, навигация, Riverpod и локализация EN/RU
- [ ] Публичные и приватные доменные модели, команды, проверки и машина состояний
- [ ] Движок распределения ролей, жизней, расстояния, выбывания и победы
- [ ] Персональные снимки состояния и тесты приватности скрытых ролей
- [ ] Авторитетный локальный хост и клиентские подключения по WebSocket
- [ ] Создание комнаты, вход по QR-коду/вручную, настройки и лобби
- [ ] Посадка по часовой стрелке, выбор персонажей и синхронные ходы
- [ ] Жизни, подтверждение смертельного урона, выбывание, награды и штрафы
- [ ] Учёт открытых карт и автоматический расчёт расстояния
- [ ] Переподключение, дедупликация команд и восстановление снимка
- [ ] Тестирование на реальных Android- и iOS/iPadOS-устройствах и смешанных локальных сетях
- [ ] Цифровые роли, онлайн-комнаты и история партий после MVP

### Принцип продукта

Приложение должно оставаться быстрым и ненавязчивым. Оно создаёт единое достоверное состояние стола, но не заставляет участников вводить каждую карту и не заменяет социальную дедукцию, ради которой игра собирает людей вместе.

---

> This is an independent companion project and is not affiliated with or endorsed by the owners of the BANG! trademark. Original card artwork and other copyrighted assets are not included.
