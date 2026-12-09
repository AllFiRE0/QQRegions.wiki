## Конфигурация

### config.yml
Основные секции:
| Секция | Что настраивает |
|---|---|
| `command` | имя и алиасы команды |
| `restrictions` | `disabled-worlds`, `banned-regions` |
| `selection-templates` | шаблоны прав выделения |
| `interactive` | интерактивный select (кнопки, слоты) |
| `highlight` | подсветка регионов (частицы, блоки) |
| `regions` | `max-regions` лимит |
| `market` | рынок: цены, комиссии, аренда |
| `raid` | рейды: фазы, чардж, notify |

### shop.yml
Настройка магазина. 
```yaml
flags:
  default-price: 1000
  prices:
    pvp: 500
    build: 800

area-packs:
  big:
    name: "Большая территория"
    blocks: 20000
    price: 5000

replace.yml

Замена сырых значений флагов WorldGuard на читаемый текст.

lang.yml

Все тексты игроку. Поддерживает &-цвета, HEX и MiniMessage (градиенты, радуга).
