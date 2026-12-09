## Заполнители

Плагин поддерживает два вида заполнителей:
1. **Внутренние** — `{имя}` — подставляются плагином в `lang.yml`, `menus/*.yml`.
2. **Внешние PAPI** — `%qqregions_*%` — из расширения QQRegions.

### Внешние PAPI-заполнители
| Заполнитель | Значение |
|---|---|
| `%qqregions_selection_active%` | `yes`/`no` — есть ли выделение |
| `%qqregions_selection_blocks%` | блоков в выделении |
| `%qqregions_region_current%` | id региона, в котором стоит игрок |
| `%qqregions_region_owners%` | имена владельцев текущего региона |
| `%qqregions_region_members%` | имена участников текущего региона |
| `%qqregions_region_role%` | роль в текущем регионе (`OWNER`/`MEMBER`/`NONE`) |
| `%qqregions_player_owned_regions%` | список регионов игрока (владелец) |
| `%qqregions_eco_balance%` | баланс игрока (только число) |
| `%qqregions_raid_active%` | `yes`/`no` — идёт ли рейд |
| `%qqregions_gps%` | текст со стрелкой GPS |

*(Полный список всех 100+ плейсхолдеров смотрите в файле README.md в репозитории).*