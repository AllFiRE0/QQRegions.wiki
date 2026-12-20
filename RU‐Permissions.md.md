[🏠 Главная](RU-Home) · [◀ Назад: Команды](RU-Commands) · [Дальше: Заполнители ▶](RU-Placeholders) · 🌐 [English](EN-Permissions)

---

# Права

Базовые права выдаются всем автоматически; служебные и `bypass` -
только операторам.

| Право | По умолчанию | Описание |
|---|---|---|
| `qqregions.use` | `true` | Базовый доступ к командам |
| `qqregions.create` | `true` | Создание регионов |
| `qqregions.delete` | `true` | Удаление регионов |
| `qqregions.select` | `true` | Выделение |
| `qqregions.info` | `true` | Информация о регионе |
| `qqregions.manage` | `true` | Управление участниками/владельцами |
| `qqregions.flags` | `true` | Меню флагов |
| `qqregions.visible` | `true` | Подсветка границ |
| `qqregions.market` | `true` | Рынок (sell/rent/buy/tenant/market) |
| `qqregions.raid` | `true` | Рейды клана (JustTeams) |
| `qqregions.reload` | `op` | Перезагрузка конфигов |
| `qqregions.admin` | `op` | Полный доступ, включая чужие регионы |
| `qqregions.bypass.selection-limits` | `op` | Игнор `max-blocks`/`min-blocks` шаблонов |
| `qqregions.bypass.disabled-worlds` | `op` | Работа в мирах из `disabled-worlds` |
| `qqregions.bypass.banned-regions` | `op` | Работа с `banned-regions` |
| `qqregions.region.view` | `op` | Право просмотра регионов (проверяется в `%qqregions_region_viewing%`; узел меняется в `placeholders.viewing-permission`) |
| `qqregions.gps` | `true` | GPS до территории (`/region gps`) |
| `qqregions.gps.other` | `op` | GPS другому игроку (`/region gps <регион> <игрок>`) |

`qqregions.admin` включает: `reload`, `create`, `delete`, `select`,
`info`, `manage`, `flags`, `visible`, `market`, `raid`.

Дополнительно для меню флагов используется динамическое право
**`qqregions.flags.use.<флаг>`** (например `qqregions.flags.use.pvp`):
показывает флаг в меню флагов **и в магазине флагов** и разрешает его
менять/покупать. Право `qqregions.admin` видит/меняет/покупает всё.
Простой вариант - выдать привилегию `qqregions.flags.use.*` (например в
LuckPerms группе игроков): тогда игрок получит доступ ко всем флагам.
Legacy-право `qqregions.flags.<флаг>` также принимается (для совместимости).

Пример такого платного флага - **`teleport-owners`** (магазин, §6.6):
покупка выдаёт право `qqregions.flags.use.teleport-owners` автоматически,
но сам флаг на регионе остаётся `deny`, пока владелец не включит его
вручную (allow) в меню флагов (§6.2) - без этого кнопка «Телепорт» в
info-меню (§6.1) рядовому владельцу телепортировать не даст.

**Группы-шаблоны (`config.yml` → `flag-groups`)** - выдача флагов «пачкой»:
игроку с правом `qqregions.flags.group.<имя>` автоматически открываются все
флаги из списка этой группы (видеть/менять/покупать). Несколько групп
суммируются; `["*"]` в списке = все флаги. Работает вместе с отдельными
`qqregions.flags.use.<флаг>`.

> Пример с группами: группе «новички» выдайте `qqregions.flags.group.newbie`
> (в конфиге - `pvp`, `build`), а группе «старожилы» - `qqregions.flags.group.veteran`
> (широкий список) - у новичков в магазине и меню флагов будет виден только
> их набор, у старожилов - свой; общее право можно докинуть точечно через
> `qqregions.flags.use.<флаг>`.

> Примечание: пары `bypass.*` и `admin` полезно выдавать в LuckPerms
> конкретным группам (см. раздел о шаблонах).

---

Дополнительное право GPS: `qqregions.gps.regions` - GPS к чужим территориям (подсказки и команда). Забаненные территории не подсказываются.

---

[🏠 Главная](RU-Home) · [◀ Назад: Команды](RU-Commands) · [Дальше: Заполнители ▶](RU-Placeholders) · 🌐 [English](EN-Permissions)
