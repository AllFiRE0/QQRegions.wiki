## Права (permissions)

Базовые права выдаются всем автоматически; служебные и `bypass` — только операторам.

| Право | По умолчанию | Описание |
|---|---|---|
| `qqregions.use` | `true` | Базовый доступ к командам |
| `qqregions.create` | `true` | Создание регионов |
| `qqregions.delete` | `true` | Удаление регионов |
| `qqregions.manage` | `true` | Управление участниками |
| `qqregions.flags` | `true` | Меню флагов |
| `qqregions.market` | `true` | Рынок |
| `qqregions.raid` | `true` | Рейды клана |
| `qqregions.reload` | `op` | Перезагрузка конфигов |
| `qqregions.admin` | `op` | Полный доступ |
| `qqregions.bypass.selection-limits` | `op` | Игнор лимитов выделения |
| `qqregions.gps` | `true` | GPS до территории |

**Динамические права на флаги:**
`qqregions.flags.use.<флаг>` (например, `qqregions.flags.use.pvp`) — позволяет видеть и менять конкретный флаг. 
Выдать все флаги: `qqregions.flags.use.*`.