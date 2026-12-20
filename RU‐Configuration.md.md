[🏠 Главная](RU-Home) · [◀ Назад: Меню](RU-Menus) · [Дальше: Продвинутая настройка ▶](RU-Advanced-Setup) · 🌐 [English](EN-Configuration)

---

# Конфигурация

## 7.1 config.yml

Основные секции:

| Секция | Что настраивает |
|---|---|
| `command` | имя и алиасы команды |
| `restrictions` | `disabled-worlds`, `banned-regions` |
| `region-name` | `regex` валидации и принудительный нижний регистр |
| `selection-templates` | шаблоны прав выделения (см. раздел 8.1) |
| `interactive` | интерактивный select: скорость колеса, кнопки (материал + слот в хотбаре), центр-select-слота, запрещённые команды, `sync-worldedit`, `rebind-radius` (перепривязка точек при смене режима, дальше - полный сброс), view-режим и авто-скрытие |
| `highlight` | подсветка регионов: тип, `region-hide-seconds` (таймаут авто-исчезновения контура региона, независим от выделений; старые `auto-hide-seconds`/`show-seconds` - fallback), кулдаун, `hide-on-exit`/`show-on-exit`, `auto-show-radius` (свои/чужие - только по флагу `territory-visible`), `territory` (забор + `ignore-blocks` + `fence-support` - блоки-опоры забора, по умолчанию лёд), `particles` |
| `outline` | общий пунктир контура: `max-gap` (шаг точек любой линии, напр. 5), `max-points`, `rings` (кольца по высоте), `grid` (квадраты на всех 6 гранях - только для регионов; выделение игрока: 12 рёбер по старому виду) |
| `particles` | частицы выделения |
| `bossbar` / `select-status` | статус выделения: боссбар/экшнбар, тексты `normal/full/conflict`, доп. инфо (`info.text`) |
| `guard` | защита от лагов/пинга |
| `regions` | `max-regions` лимит (0 = без лимита) |
| `flags-menu` | `whitelist` (бесплатные флаги) и `shop-ignore` (не продаются) |
| `flags-names` | пользовательские названия флагов |
| `flag-groups` | группы-шаблоны прав на флаги: право `qqregions.flags.group.<имя>` открывает сразу весь список флагов (см. раздел 4) |
| `menu-update` | автообновление меню: `ticks` (глобальный интервал перерисовки открытых меню, по умолчанию 20) и `debounce-after-click` (анти-автокликер, ПО УМОЛЧАНИЮ ВЫКЛ: при true клик по кнопке откладывает перерисовку на `update_interval` меню) |
| `placeholders` | интеграция PlaceholderAPI: `enabled` (вкл/выкл расширение `%qqregions_*%`), `owners-separator` / `members-separator` / `owned-separator` / `membered-separator` - разделители списков владельцев, участников и регионов игрока, `parse-nested` (раскрывать вложенные `{...}`/`%...%` в аргументах), `viewing-permission` (право для `%qqregions_region_viewing%`) |
| `compat` | совместимость с WorldEdit/FAWE: `block-worldedit-tools` (обезвреживание инструментов WE для обычных игроков), `command-overrides` (перехватываемые команды WE), `import-selection` / `import-permission` - импорт выделения WE для админов, `import-interval-ticks` (как часто сверять выделение) |
| `search` | поиск в меню «Территория»: `cyrillic` (искать по кириллице; по умолчанию выключено - имена территорий состоят из латиницы/цифр/символов) |
| `gps` | GPS до территории: `enabled`, `type` (`BOSSBAR`/`COMPASS`), `block-flag` (флаг региона, запрещающий GPS), тексты компаса и боссбара, цвет/стиль боссбара, символы стрелок |
| `market` | рынок: `enabled`, `multiowner` (single/split), `commission` (% сервера), `offer-timeout-minutes` (срок приватного предложения) и `offer-timeout-action` (RELIST - выставить публично / CANCEL - снять), экономика (символ/группировка), аренда (`grant`, `charge`, `period-minutes`, `list-duration-minutes`, `auto-rent`), голограмма-вывеска (`market-holo` - ОДНА плавающая голограмма у периметра, «облетает» регион за игроком и всегда смотрит на него) |
| `raid` | рейды: фазы, чардж, display, notify |

Пример подсветки (контур + территория):

```yaml
highlight:
  type: PARTICLES            # PARTICLES | BLOCKS | TERRITORY
  region-hide-seconds: 60    # таймаут авто-исчезновения контура РЕГИОНА
  territory:
    ignore-blocks:           # блоки, которые TERRITORY считает пустотой
      - BROWN_MUSHROOM
      - RED_MUSHROOM
      - TALL_GRASS
      - SHORT_GRASS
    display: BLOCKS          # PARTICLES | BLOCKS | LINE
    fence:                   # «забор» (display: BLOCKS) и линия (display: LINE)
      material: OAK_PLANKS
      height: 1.0
      width: 0.3
      thickness: 0.3
      step: 1                # 1 = каждый блок границы, 2 = каждый второй...; углы всегда
      radius-horizontal: 48  # подсвечивается только вокруг игрока (до 128 = 8 чанков)
      radius-vertical: 32    # и по высоте (до 128)
      move-recalc-blocks: 6  # пересчёт при смещении игрока на N блоков
      recalc-seconds: 10     # и не реже раза в N секунд
      along-offset: 0.0      # 0/0 = столбик ровно на блоке
      across-offset: 0.0
      offset: 0.0
      glow: true
      line:                  # display: LINE - линия DUST-частиц по внешней грани
        density: 2           # частиц на блок
        size: 0.8            # больше размер = дольше живёт частица = меньше мерцание
        lift: 0.05
        inset: 0.1           # сдвиг внутрь региона
        radius: 24
        max-particles: 800
        update-ticks: 5
        mode: STEADY         # STEADY - ровно, PULSE - плавное угасание/появление
        pulse-seconds: 3.0
        glow: { enabled: false, particle: GLOW, every: 3 }
        auto-seconds: 10     # после входа/выхода из региона
        force-seconds: 30    # принудительная подсветка (меню, /region visible)
      owner:    { material: YELLOW_STAINED_GLASS, line-color: '#ffd700' }
      member:   { material: LIME_STAINED_GLASS,   line-color: '#32cd32' }
      foreign:  { material: WHITE_STAINED_GLASS,  line-color: '#ffffff' }

outline:                     # общий пунктир (выделение + регионы)
  max-gap: 5                 # шаг точек любой линии (не больше 5 блоков)
  max-points: 3000           # потолок точек контура
  rings:
    enabled: true
    step: 8                  # кольцо каждые 8 блоков по высоте
  grid:                      # квадраты на верхе/низу - ТОЛЬКО для регионов
    enabled: true
    step: 25
```

## 7.2 shop.yml

```yaml
enabled: true
economy-enabled: true

flags:
  default-price: 1000
  # Показывать ли купленные флаги красным стеклом (RED_GLASS) или скрывать (HIDE).
  bought-display: HIDE
  prices:
    pvp: 500
    build: 800
    entry: 600

area-packs:
  big:
    name: "Большая территория"
    blocks: 20000            # amount (читается и "amount"/"regions")
    price: 5000
    material: GOLD_INGOT
    priority: 0              # порядок кнопок (меньше - раньше)
    max-purchases: 1         # лимит покупок (<=0 = повторяемый)
    bought-display: HIDE     # RED_GLASS | HIDE

region-packs:
  extra1:
    name: "+1 регион"
    regions: 1
    price: 1000
    priority: 10
    max-purchases: 0         # 0 = повторяемый

custom-items:                # пользовательские товары (выдача прав/команд)
  vip:
    name: "VIP привилегия"
    material: NETHER_STAR
    lore:
      - "&7Выдаёт VIP-привилегию"
    price: 5000
    max-purchases: 1
    bought-display: RED_GLASS
    priority: 20
    conditions:              # AND: при всех истинных -> allow-cmds, иначе deny-cmds
      - "%vault_rank%==Default"
    commands:                # без conditions: выполняются commands
      - "asConsole! lp user {player} parent add vip"
      - "message! &aПрава VIP активированы!"
      - "sound! ENTITY_PLAYER_LEVELUP 1 1"
    allow-cmds:              # действия при выполненных условиях
      - "message! &aПрава выданы"
    deny-cmds:
      - "message! &cНельзя купить VIP дважды."
```

**Общие поля товаров** (`area-packs` / `region-packs` / `custom-items`):
`name`, `price` (0/отрицательная = не продаётся), `material`, `amount`
(блоки/регионы/число для лора; у area читаются также `blocks`, у region -
`regions`), `max-purchases`, `bought-display`, `priority`, `conditions`,
`commands`, `allow-cmds`, `deny-cmds`, `lore` (только у custom-items).

**Условия** (`conditions`) - `заполнитель оператор значение`: операторы
`=` `!=` `>` `<` `>=` `<=` (числа), строковые `<-` (содержит), `!<-`,
`|-` (начинается с), `!|-`, `-|` (заканчивается на), `!-|`. Заполнители
раскрываются PlaceholderAPI для покупателя.

**Действия** (`commands`/`allow-cmds`/`deny-cmds`) поддерживают все
action-типы (см. таблицу псевдокоманд в §6): `message!`, `gMessage!`,
`title!`/`title:…!`, `actionbar!`/`actionbar:N!`, `sound!`, `gSound!`,
`asConsole!`, `asPlayer!`, `delay:N!`. `{player}` → ник покупателя.

## Проверка «уже есть» (до списания)

Платные товары теперь проверяют «уже есть» **до** списания денег.

Новые ключи товаров (`custom-items`, `area-packs`, `region-packs`):

| Ключ | Значение |
|---|---|
| `already-if` | список условий (И): если истинно, покупка отменяется **до** списания, покупка не записывается |
| `already-cmds` | действия при отменённой покупке (сообщение, звук, ...); без них показывается `shop.already-pack` |

Товар с `already-if` показывается как купленный (`RED_GLASS`/`HIDE`) ещё до клика, поэтому после покупки
пакета 500k кнопки 150k/200k/300k тоже гаснут.

```yaml
custom-items:
  area-big-500k:
    name: "Огромная территория"
    price: 5000
    max-purchases: 1
    already-if:
      - "%qqregions_selection_max_blocks%>=500000"   # текущий эффективный лимит
    already-cmds:
      - "message! &7У вас уже есть этот или больший пакет."
    commands:
      - "asConsole! lp user {player} permission set qqregions.template.donate4 true"
  flag-tnt:
    already-if:
      - "%luckperms_check_permission_qqregions.flags.use.tnt%"
    already-cmds:
      - "message! &7Уже доступно - покупка отменена, монеты не списаны."
      - "sound! ENTITY_VILLAGER_NO"
    commands:
      - "asConsole! lp user {player} permission set qqregions.flags.use.tnt true"
      - "sound! ENTITY_PLAYER_LEVELUP"
```

Примечания:

- `allow-cmds` / `deny-cmds` + `conditions` - устаревшая схема: старые файлы работают, `conditions` теперь
  проверяются **до** списания, а `allow-cmds` не выполняются.
- `max-purchases` считает только покупки в этом магазине. Он не знает о правах, выданных рангом или вручную,
  поэтому для всего, что можно получить иначе, используйте `already-if`.
- `already-if` с `%luckperms_check_permission_...%` требует **PlaceholderAPI + расширение LuckPerms**.
  Если заполнитель не раскрылся, непустая строка считается истиной, и все товары будут выглядеть «уже купленными».
- `qqregions.template.donate1..4` - обычные узлы LuckPerms, которые указываются в
  `config.yml → selection-templates.<имя>.permission` (в `plugin.yml` не объявлены). Побеждает шаблон
  с наибольшим `priority`. Проверка: `/papi parse me %qqregions_selection_max_blocks%`.
- `mergeDefaults` не возвращает товары в `area-packs` / `region-packs` / `custom-items`, если секция уже есть
  в вашем `shop.yml`, поэтому удалённые товары остаются удалёнными.
- Если игроки уже покупали старые `area-packs`, а вы убрали их из `shop.yml`, они больше не учитываются -
  выдайте соответствующее право `qqregions.template.donateN`.
- Товар-флаг называется по флагу (`flag-monsters-spawning` = флаг `monsters-spawning`). После покупки владелец
  всё равно должен включить флаг (`allow`) в меню флагов.

## 7.3 replace.yml

Замена сырых значений флагов WorldGuard / WGEFP на читаемый текст:

```yaml
'%worldguard_region_has_flag_pvp%':
  - placeholder: 'yes'
    replacement: 'включено'
  - placeholder: 'no'
    replacement: '&7выключено'
  - placeholder: 'ELSE'
    replacement: ''

flag-groups:
  - placeholder: 'all'
    replacement: 'все'
  - placeholder: 'ELSE'
    replacement: '{value}'

flag-values:
  - placeholder: 'allow'
    replacement: '&aвключено'
  - placeholder: 'deny'
    replacement: '&cвыключено'
  - placeholder: 'ELSE'
    replacement: '{value}'
```

`{value}` в `replacement` подставляет исходное значение.

## 7.4 lang.yml

Все тексты игроку. Доступны `&`-цвета, `&#RRGGBB`, голый `#RRGGBB` прямо
в тексте и заполнители `{имя}`. Дополнительно поддерживается
**MiniMessage**: градиенты (`<gradient:#55ffff:#ff55ff>`), `<rainbow>`,
`<color:#RRGGBB>`, `<hover:...>`, `<click:...>` и пр. - в любых именах и
описаниях предметов и в сообщениях. Строки с мини-разметкой парсятся
MiniMessage (legacy `&`-коды в них переводятся автоматически), битые
мини-строки не роняют и откатываются на обычный legacy-разбор.

**Все форматы цветов работают одинаково** - в `lang.yml`, в `menus/*.yml`
(имена/лор кнопок, заголовки окон), в `config.yml` и в текстах GPS/боссбаров:

| Формат | Пример | Работает |
|---|---|---|
| Legacy-код | `&f`, `&c`, `&l` | да |
| Legacy HEX | `&#FFFFFF`, `&x&F&F&F&F&F&F` | да |
| Голый HEX в тексте | `#FFFFFFТекст` | да |
| Обёртка CMI | `{#FFFFFF}`, `{#FFFFFF>}` | да |
| Квадратные | `[#FFFFFF]`, `[#lime]` | да |
| Угловые | `<#FFFFFF>`, `<#lime>` | да |
| MiniMessage | `<color:#FFFFFF>`, `<#FFFFFF>` | да |
| Градиент | `<gradient:#55ffff:#ff55ff>Текст</gradient>` | да |
| Радуга | `<rainbow>Текст</rainbow>` | да |

Цвета из `config.yml` (например `region-list.owner-color`) понимают те же
форматы, что и тексты.

Спец-префикс **`actionbar:N!`** в начале перевода отправляет текст в
экшнбар на N секунд (с обновлением, без префикса плагина):

```yaml
prefix: "&8[&bQQRegions&8] "

guard:
  blocked: "actionbar:3!&cСервер нагружен - подождите."
```

Префикс работает для **любого** выводимого сообщения плагина (команды,
промпты чата, результаты кликов в меню, рейд-уведомления): если в начале
строки стоит `actionbar:N!`, текст идёт в экшнбар, иначе - в чат.
Консоль получает обычный текст.

В денежных шаблонах используйте пару заполнителей «число + символ»
(`{price} {price-symbol}`, `{raid-balance} {raid-balance-symbol}` и т.д.).
Подробные шаблоны синтаксиса команд лежат в секции `usage:` (например для
`/region help`), ключи компактного времени - `menu.time-short-*`, значения
«да/нет» в статусе выделения - `select-status.yes/no`. Версия файла -
`config-version: 6`; при переезде со старой версии плагин дополняет только
**пустые** значения - шаблоны, отсутствующие в старом `lang.yml`, нужно
доутвердить вручную (например добавить `{price-symbol}` к денежным
сообщениям, либо ранние версии продолжат показывать число без символа).

## 7.5 data.yml

Автоматическая; не редактируйте на лету:

```text
players.<UUID>.flags       - купленные флаги
players.<UUID>.area-packs  - пакеты площади
players.<UUID>.region-packs.<id> - количество «+регион»
players.<UUID>.custom-items.<id> - количество покупок пользовательских товаров
offers.*                   - оферты рынка и аренды
```

## 7.6 menus/*.yml

Раскладки GUI. Правки кнопок/текстов/слотов применяются при
`/region reload`. Слоты футера (45-53) у меню не пересекаются с
`menu-slots` (10-43), так что дубли кнопок невозможны.

У каждого меню есть `update_interval` (тики) - как часто перерисовывается
открытое меню (lore/цены/флаги обновляются на лету); `0` = выключить
автообновление этого меню. Глобальный дефолт - `menu-update.ticks` в
config.yml. Клики по кнопкам перерисовывают меню сразу; опциональный
анти-автокликер `menu-update.debounce-after-click: true` (по умолчанию
выключен) откладывает перерисовку открытого меню после клика на
`update_interval` тиков - навигация и действия кнопок при этом мгновенные.
Подробности - в `menus/MENU_EDITOR.md` §8.

---

---

[🏠 Главная](RU-Home) · [◀ Назад: Меню](RU-Menus) · [Дальше: Продвинутая настройка ▶](RU-Advanced-Setup) · 🌐 [English](EN-Configuration)
