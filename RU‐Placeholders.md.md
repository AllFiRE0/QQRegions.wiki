[🏠 Главная](RU-Home) · [◀ Назад: Права](RU-Permissions) · [Дальше: Меню ▶](RU-Menus) · 🌐 [English](EN-Placeholders)

---

# Заполнители

Плагин поддерживает два вида заполнителей:

1. **Внутренние** - `{имя}` - подставляются плагином в `lang.yml`,
   `menus/*.yml`, текстах `config.yml` и raid-уведомлениях.
2. **Внешние PAPI** - `%qqregions_*%` - из собственного расширения
   QQRegions, а также любые общедоступные (например `%vault_eco_balance%`).

## 5.1 Общие для меню

`{region}` `{world}` `{player}` `{role}` `{page}` `{pages}`

## 5.2 По контексту

| Контекст | Заполнители |
|---|---|
| Меню info | `{owners}` `{members}` `{type}` `{area}` `{volume}` `{priority}` `{status}` `{my-regions}` `{max-regions}` `{max-blocks}` |
| Меню флагов | `{flag}` `{flag-name}` `{flag-value}` `{flag-value-label}` `{flag-raw}` `{group}` `{group-label}` `{groups-list}` `{flag-group}` `{flag-group-label}` `{flag-with-group}` `{next-state}` |
| Меню игроков | `{player}` `{role}` `{role-ru}` `{player-id}` |
| Поиск игроков | `{ps-group}` `{ps-balance}` `{ps-balance-symbol}` `{ps-regions}` `{ps-max}` `{ps-clan}` `{ps-sort-list}` |
| Подтверждение (playerconfirm) | `{pc-player}` `{pc-role}` `{pc-action}` `{pc-balance}` `{pc-balance-symbol}` `{pc-clan}` `{pc-regions}` `{pc-reg-owner}` `{pc-reg-member}` `{pc-max}` |
| Выбор территории | `{rp-world}` `{rp-type}` `{rp-people}` `{rp-area}` `{rp-dist}` `{rp-sort-list}` |
| Меню рынка | `{market-type}` `{market-region}` `{market-world}` `{market-price}` `{market-price-symbol}` `{market-who}` `{market-owner}` `{market-status}` |
| Голограмма рынка (market-holo) | `{owner}` (ник продавца/владельца) `{price}` `{price-symbol}` `{nick}` `{time}` `{region}` |
| Магазин флагов | `{flag-name}` `{flag}` `{price}` `{price-symbol}` |
| Магазин расширений | `{pack-name}` `{name}` `{pack-amount}` `{price}` `{price-symbol}` |
| Меню info (рейд-кнопка) | `{raid-clan}` `{raid-balance}` `{raid-balance-symbol}` `{raid-online}` `{raid-total}` `{raid-in-region}` `{raid-needed}` |
| Боссбар выделения | `{current}` `{max}` `{percent}` `{player}` `{value-color}` |
| Доп. инфо-экшнбар | `{height-top}` `{height-bottom}` `{conflict}` `{conflict-regions}` `{conflict-count}` `{current}` `{max}` `{percent}` `{player}` |
| Рейд (бары/уведомления) | `{region}` `{world}` `{clan}` `{count}` `{total}` `{thief}` `{time}` `{percent}` `{player}` |

> Все денежные заполнители (`{price}`, `{market-price}`, `{raid-balance}`,
> `{ps-balance}`, `{pc-balance}`) отдают **только число** (по формату
> `market.economy`). Символ валюты подставляйте отдельно - у каждого есть
> `-symbol` брат: `{price} {price-symbol}` и т.п. Если `-symbol` в шаблоне
> нет, число выводится без символа.

## 5.3 Внешние PAPI-заполнители `%qqregions_*%`

Расширение регистрируется автоматически, если установлен
PlaceholderAPI. Отключить полностью можно через `placeholders.enabled`
в `config.yml`; разделители списков (`owners-separator`,
`members-separator`, `owned-separator`, `membered-separator`) - там же,
в секции `placeholders`. Там же: `placeholders.parse-nested` (раскрывать
вложенные плейсхолдеры PAPI `{...}`/`%...%` внутри аргументов, по умолчанию
`true`) и `placeholders.viewing-permission` (право для
`%qqregions_region_viewing%`, по умолчанию `qqregions.region.view`).

**Выделение**

| Заполнитель | Значение |
|---|---|
| `%qqregions_selection_active%` | `yes`/`no` - есть ли выделение |
| `%qqregions_selection_blocks%` | блоков в выделении |
| `%qqregions_selection_max_blocks%` | лимит по шаблону (или ∞ при bypass) |
| `%qqregions_selection_min_blocks%` | минимальный размер |
| `%qqregions_selection_chunks%` | лимит чанков по шаблону |
| `%qqregions_selection_percent%` | процент от лимита (0-100) |
| `%qqregions_selection_over_limit%` | `yes`/`no` |
| `%qqregions_selection_below_min%` | `yes`/`no` |
| `%qqregions_selection_conflict%` | `yes`/`no` - пересекает чужие регионы |
| `%qqregions_selection_conflict_count%` | число чужих регионов |
| `%qqregions_selection_conflict_regions%` | их id через запятую |
| `%qqregions_selection_height_top%` | блоков до верхней границы |
| `%qqregions_selection_height_bottom%` | блоков до нижней границы |
| `%qqregions_selection_pos1_x/y/z%` | координаты первой точки (как поставлена) |
| `%qqregions_selection_pos2_x/y/z%` | координаты второй точки |
| `%qqregions_selection_size%` | алиас `selection_blocks` - блоков в выделении |
| `%qqregions_selection_pos1%` / `%qqregions_selection_pos2%` | точка целиком: `100, 64, 200` |
| `%qqregions_selection_pos1_x,y,z%` | точка в своём формате: запятая |
| `%qqregions_selection_pos1_x;y;z%` | то же - точка с запятой |
| `%qqregions_selection_pos1_x.y.z%` | то же - точка |
| `%qqregions_selection_pos1_x y z%` | то же - пробел |
| `%qqregions_selection_pos2_x,y,z%` | вторая точка в любом из форматов выше |
| `%qqregions_selection_pos2_<регион>_x,y,z%` | углы региона: `pos1` - минимальный, `pos2` - максимальный |

**Контекст региона**

Любой «региональный» заполнитель можно перенести на конкретную территорию:
`%qqregions_region_<контекст>_<поле>%`, где контекст - это
`мир:территория` (`world:spawn`), просто имя (`spawn` - мир игрока) или
вложенный плейсхолдер (`{worldguard_region_name}`). Вложенные плейсхолдеры
раскрываются, если в `config.yml` включён `placeholders.parse-nested`.

| Заполнитель | Значение |
|---|---|
| `%qqregions_region_<регион>_flags%` | все флаги региона: `флаг:значение, ...` |
| `%qqregions_region_<регион>_flag_<номер>%` | N-й флаг по алфавиту: `pvp:deny` |
| `%qqregions_region_<регион>_flags_<номер>%` | то же (алиас) |
| `%qqregions_region_<регион>_flag_name_<номер>%` | только имя N-го флага |
| `%qqregions_region_<регион>_flag_value_<номер>%` | только значение N-го флага |
| `%qqregions_region_<регион>_flag_count%` | сколько флагов установлено |
| `%qqregions_region_<регион>_flag_<номер>_r:pvp,build-allow%` | N-й флаг из списка **без** перечисленных (через запятую) |
| `%qqregions_region_<регион>_flags_r:pvp,build-allow%` | весь список флагов без перечисленных |
| `%qqregions_region_<регион>_owners%` | владельцы региона |
| `%qqregions_region_<регион>_owner_<номер>%` | N-й владелец |
| `%qqregions_region_<регион>_owners_count%` | сколько владельцев |
| `%qqregions_region_<регион>_members%` | участники региона |
| `%qqregions_region_<регион>_member_<номер>%` | N-й участник |
| `%qqregions_region_<регион>_members_count%` | сколько участников |
| `%qqregions_region_<регион>_size%` | объём региона в блоках |
| `%qqregions_region_<регион>_role%` | роль игрока в этом регионе: `OWNER`/`MEMBER`/`NONE` |
| `%qqregions_region_<регион>_owner_is%` | `yes`/`no` - игрок владелец этого региона |
| `%qqregions_region_<регион>_owner_is_<ник>%` | `yes`/`no` - указанный игрок владелец |
| `%qqregions_region_<регион>_member_is%` | `yes`/`no` - игрок участник этого региона |
| `%qqregions_region_<регион>_member_is_<ник>%` | `yes`/`no` - указанный игрок участник |
| `%qqregions_region_<регион>_has_player%` | `yes`/`no` - игрок стоит внутри региона |
| `%qqregions_region_<регион>_has_player_<ник>%` | `yes`/`no` - указанный игрок внутри региона |
| `%qqregions_region_<регион>_role_<ник>%` | роль указанного игрока в регионе |
| `%qqregions_region_<регион>_players_count%` | сколько игроков онлайн внутри региона |
| `%qqregions_region_<регион>_players%` | имена игроков онлайн внутри региона |
| `%qqregions_region_<регион>_expelled%` | кого последним исключили из региона |
| `%qqregions_region_<регион>_name%` / `_world%` | id и мир региона |
| `%qqregions_region_<регион>_for_sale%` / `_for_rent%` | `yes`/`no` - продаётся/сдаётся |
| `%qqregions_region_<регион>_price%` | цена активной оферты |

Примеры для DeluxeMenus/MythicMobs/CMI:

```
%qqregions_region_{worldguard_region_name}_flags%
%qqregions_region_spawn_flag_1_r:pvp,build-allow%
%qqregions_region_world:spawn_has_player_AllF1RE%
%qqregions_selection_pos2_{region_name}_x,y,z%
```

**Регионы и экономика**

| Заполнитель | Значение |
|---|---|
| `%qqregions_region_current%` | id региона, в котором стоит игрок |
| `%qqregions_region_flags%` | установленные флаги региона: `флаг:значение, ...` |
| `%qqregions_region_flag_<флаг>%` | значение конкретного флага (пусто, если не задан) |
| `%qqregions_region_flag_<номер>%` | N-й флаг текущего региона: `pvp:deny` |
| `%qqregions_region_flags_<номер>%` | то же (алиас) |
| `%qqregions_region_owners%` | имена владельцев текущего региона |
| `%qqregions_region_members%` | имена участников (без владельцев) текущего региона |
| `%qqregions_region_owner_is%` | `yes`/`no` - игрок владелец текущего региона |
| `%qqregions_region_member_is%` | `yes`/`no` - игрок участник (владелец тоже) текущего региона |
| `%qqregions_region_role%` | роль в текущем регионе: `OWNER` / `MEMBER` / `NONE` |
| `%qqregions_region_size%` | объём текущего региона в блоках |
| `%qqregions_region_viewing%` | `yes`/`no` - есть ли у игрока право просмотра (`placeholders.viewing-permission`) |
| `%qqregions_region_expelled%` | кого последним исключили из текущего региона |
| `%qqregions_region_players_count%` | сколько игроков онлайн внутри текущего региона |
| `%qqregions_region_owners_count%` / `%qqregions_region_members_count%` | количество владельцев / участников |
| `%qqregions_region_owned%` | регионы игрока, где он владелец (алиас `player_owned_regions`) |
| `%qqregions_region_owned_<номер>%` | N-й такой регион |
| `%qqregions_region_membed%` / `%qqregions_region_membered%` | регионы, где игрок участник (алиас `player_membered_regions`) |
| `%qqregions_region_membed_<номер>%` / `%qqregions_region_membered_<номер>%` | N-й такой регион |
| `%qqregions_region_price_<мир:регион>%` | цена активной оферты (`0`, если нет); только число, без символа валюты |
| `%qqregions_region_for_sale_<мир:регион>%` | `yes`/`no` - продаётся |
| `%qqregions_region_for_rent_<мир:регион>%` | `yes`/`no` - сдаётся |
| `%qqregions_region_owner_<мир:регион>%` | владелец региона |
| `%qqregions_region_rent_time_<мир:регион>%` | срок аренды региона |
| `%qqregions_player_owned_regions%` | регионы игрока, где он владелец (админ - все), через запятую |
| `%qqregions_player_owned_count%` | их количество |
| `%qqregions_player_owned_regions_<номер>%` | N-й такой регион |
| `%qqregions_player_membered_regions%` | регионы, где игрок участник (не владелец), через запятую |
| `%qqregions_player_membered_count%` | их количество |
| `%qqregions_player_membered_regions_<номер>%` | N-й такой регион |
| `%qqregions_eco_balance%` | отформатированный баланс - **только число** (без символа валюты) |
| `%qqregions_eco_balance_symbol%` | символ валюты из `market.economy.symbol` (пусто, если она отключена) |
| `%qqregions_eco_balance_raw%` | «сырой» баланс |
| `%qqregions_eco_has_<сумма>%` | `yes`/`no` - хватает ли средств |
| `%qqregions_market_listings%` | число активных предложений |

**Регионы рядом**

Горизонтальное (2D) расстояние от точки игрока до границы региона;
0, если игрок стоит внутри. Регионы из `restrictions.banned-regions`
в списках и подсчётах не учитываются.

| Заполнитель | Значение |
|---|---|
| `%qqregions_nearby_region%` | id ближайшего региона (пусто, если нет) |
| `%qqregions_nearby_region_distance%` | расстояние до ближайшего региона в блоках |
| `%qqregions_nearby_region_count%` | число регионов в радиусе 100 блоков |
| `%qqregions_nearby_region_count_<радиус>%` | то же с явным радиусом |

**Рейды**

| Заполнитель | Значение |
|---|---|
| `%qqregions_raid_active%` | `yes`/`no` - идёт ли рейд |
| `%qqregions_raid_state%` | `idle` / `capturing` / `thief` / `cooldown` |
| `%qqregions_raid_region%` / `%qqregions_raid_world%` | регион и мир рейда |
| `%qqregions_raid_clan%` / `%qqregions_raid_thief%` | клан и «вор» |
| `%qqregions_raid_count%` / `%qqregions_raid_players%` / `%qqregions_raid_total%` | число нападающих |
| `%qqregions_raid_remaining%` / `%qqregions_raid_time%` | секунд до конца фазы |
| `%qqregions_raid_cooldown%` | секунд кулдауна региона |

> Любые сторонние `%…%` можно вписывать в тексты меню - они резолвятся
> на конкретного игрока (пример с балансом каждого игрока - в
> `menus/players.yml`). В меню владельца кнопки игрока-владельца
> резолвятся по конкретному игроку, а не по открывшему меню.

---

---

[🏠 Главная](RU-Home) · [◀ Назад: Права](RU-Permissions) · [Дальше: Меню ▶](RU-Menus) · 🌐 [English](EN-Placeholders)
