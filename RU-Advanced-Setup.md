[🏠 Главная](RU-Home) · [◀ Назад: Конфигурация](RU-Configuration) · [Дальше: Интеграция Diorama ▶](RU-Diorama) · 🌐 [English](EN-Advanced-Setup)

---

# Продвинутая настройка

## 8.1 Шаблоны прав выделения

Для игрока выбирается шаблон с наибольшим `priority`, у которого
совпадает `permission` **или** `placeholder`:

```yaml
selection-templates:
  default:
    permission: ""            # пусто = не проверять
    placeholder: ""           # "%plasma_skill_power%>=60" или "true"/"false"
    priority: 1
    max-blocks: 10000
    min-blocks: 100
    chunks: 16
  vip:
    permission: "luckperms.vip"
    priority: 10
    max-blocks: 50000
    min-blocks: 200
    chunks: 32
```

Механика `placeholder` позволяет выдавать лимиты по любым числовым PAPI
(`>=`, `>`, `<=`, `<`, `==` или просто `true`/`false`).

## 8.2 Защита от лагов (guard)

Клики кнопок меню (и другие механики) отменяются, если сервер нагружен
или пинг игрока высок - защита от «дюпа» предметов при лагах:

```yaml
guard:
  enabled: true
  min-tps: 15.0
  max-ping: 5000
```

## 8.2а Задержка телепорта (teleport-delay)

Применяется к кнопке «Телепорт» в info-меню (§6.1) и к любому другому
отложенному телепорту плагина. Если выключить (`enabled: false`) -
телепорт мгновенный, как раньше; все настройки ниже тогда не действуют.

```yaml
teleport-delay:
  enabled: true
  seconds: 10                # сколько секунд ждать перед телепортом
  actionbar: '&eТелепорт через &f{seconds} &eсек...'
  cancel-message: '&cТелепорт отменён.'
  cancel:
    on-damage: true        # получил урон
    on-deal-damage: true   # сам кого-то ударил
    on-move: true          # сдвинулся (смена блочных X/Y/Z, поворот камеры не считается)
    on-quit: true          # вышел с сервера
    on-death: true         # умер
    on-teleport: true      # телепортирован чем-то другим (варп, /tp, плагин и т.п.)
```

Во время отсчёта игрок видит обновляющийся actionbar
(`{seconds}` - сколько секунд осталось), а при срабатывании любой из
включённых причин отмены получает `cancel-message` и телепорт не
происходит. `/region reload` честно отменяет все ожидающие телепорты
(с сообщением), а не просто обрывает отсчёт молча.

## 8.3 Рейды (JustTeams)

```yaml
raid:
  enabled: false
  min-attackers: 2
  online-percent: 50
  capture-time: 60
  thief-time: 60
  cooldown-time: 300
  blacklist: []
  owners-offline-required: true
  abort-on-owner-online: true
  economy:
    enabled: false
    source: CLAN            # PLAYER - с баланса вора (Vault), CLAN - с банка
    percent: 10
  display:
    mode: ACTIONBAR         # BOSSBAR | ACTIONBAR | NONE
    text: "&cЗахват {region}: &f{time}&c сек • нападающих &f{count}&c/&f{total}"
    thief-text: "&2Вор &f{thief}&2: &f{time}&2 сек"
  notify:
    start:
      message: "&8[&cКлан&8] &f{clan} &cнападает на регион &f{region}&7!"
      commands: []
```

Уведомления поддерживают `asConsole!...` и `asPlayer!...` команды с
подстановкой `{заполнителей}`.

## 8.4 Экономика

Формат чисел настраивается в `market.economy`:

```yaml
market:
  economy:
    symbol: "₽"
    symbol-position: AFTER     # AFTER = "1000 ₽", BEFORE = "₽ 1000"
    decimal-places: 0
    grouping: true
    group-separator: ","
    decimal-separator: "."
  rent:
    grant: MEMBER              # MEMBER | OWNER
    charge: PERIOD             # ONCE | PERIOD (периодическое списание)
    period-minutes: 1440
  list-duration-minutes: 10080 # срок публичного объявления аренды (по умолчанию 7 дней)
  auto-rent: true              # автовозврат с автопродлением после конца аренды
  multiowner: single           # single - вся сумма инициатору; split - всем владельцам поровну
  commission:
    enable: false              # комиссия сервера с продажи/аренды
    rate: 0.01                 # доля от суммы (0.01 = 1%, 0.05 = 5%). Списывается с получателя
  offer-timeout-minutes: 60    # срок жизни приватного предложения (0 = без ограничения)
  offer-timeout-action: RELIST # что сделать по истечении: RELIST - выставить публично; CANCEL - снять с рынка
  market-holo:
    enabled: true              # ОДНА голограмма-вывеска у периметра региона на время объявления
    view-distance: 24          # радиус (по X/Z), в котором голограмма ведёт игрока вдоль границы
    y-offset: 1.5              # сдвиг относительно уровня Y ИГРОКА (0 - ровно на Y игрока, 1.5 ≈ лицо)
    scale: 1.0                 # множитель размера текста
    line-width: 200            # макс. длина строки в блоках
```

---

## 8.5 Защита сессии выделения (`interactive.damage`)

Пока игрок в интерактивной сессии выделения, его настоящий инвентарь сохранён, поэтому урон и телепорты
обрабатываются отдельно. Старые ключи (`protect-from-damage`, `cancel-session`) работают как раньше.

| Ключ | Действие |
|---|---|
| `cancel-causes` | Список Bukkit `DamageCause`, который **прерывает** сессию. Пусто = любые причины. |
| `block-causes` | Причины, которые **не наносятся** игроку в сессии (`FALL`, `LAVA`, `FIRE`, `DROWNING`, `CACTUS`, `HOT_FLOOR`, `STARVATION`, `VOID` и т.п.). |
| `block-mob-damage` / `block-player-damage` | Входящий урон от мобов / игроков (включая снаряды). Нет ключа - берётся `protect-from-damage`. |
| `block-deal-player-damage` / `block-deal-mob-damage` | Игрок в сессии не наносит урон игрокам / мобам. |
| `mobs-ignore-player`, `mobs-ignore-radius` | Мобы перестают целиться в игрока (проверка раз в секунду; после сессии цель не «замораживается»). |
| `cancel-on-teleport` | Телепорт завершает сессию **до** перемещения (инвентарь возвращается). Отложенные телепорты самого плагина игнорируются. |
| `block-teleport` | Запрещает эндер-жемчуг и хорус в сессии. Порталы, `/spawn`, `/home` и телепорты плагинов не блокируются - для команд есть `interactive.blocked-commands`. |

Сессия также завершается при создании территории, `/region select cancel`, повторном `/region select`,
смерти, кике, выходе, смене мира, запрещённом мире, уроне из `cancel-causes` и телепорте.
При завершении возвращаются инвентарь/броня/вторая рука, чистятся подсветка и выделение WorldEdit.

Новый ключ сообщений: `select.teleport-blocked`.

## 8.6 Автофлаги при создании (`region-flags-on-create`)

```yaml
region-flags-on-create:
  enabled: true
  flags:                       # флаг:значение[:группа]
    - "creeper-explosion:deny"
    - "tnt:deny"
    - "other-explosion:deny"
    - "monsters-spawning:deny"
    - "territory-visible:allow:members"
```

Применяются одним сохранением при создании территории. Группа: `all|members|owners|nonmembers|nonowners`.
Поддерживаются только state/boolean-флаги; неизвестные имена пропускаются (предупреждение при `debug: true`).

## 8.7 Флаг `monsters-spawning`

Собственный флаг QQRegions (StateFlag, по умолчанию `allow`, право `qqregions.flags.use.monsters-spawning`).
Секция `monsters-spawning-control` в `config.yml`:

| Ключ | По умолчанию | Значение |
|---|---|---|
| `include-monsters` | `true` | применять к обычным `Monster` |
| `deny-reasons` | `[NATURAL]` | `SpawnReason`, которые блокируются при `deny` |
| `allow-reasons` | спавнер, trial-спавнер, яйцо, яйцо из раздатчика, команда | никогда не блокируются |
| `extra-entity-types` | `[]` | дополнительные `EntityType` (например `PHANTOM`), которые блокирует этот флаг |

## 8.8 Рейды - валюта клана, боссбар вора, таймеры

- `raid.clan-currency` (символ и формат числа): при `raid.economy.source: CLAN` везде, где рейд и кланы,
  используется собственная валюта клана (включая `{raid-balance}` / `{raid-balance-symbol}` в инфо-меню).
  При `source: PLAYER` берётся личный баланс вора (Vault). Рынок и аренда всегда используют Vault.
- `raid.display.thief-bar` (`enabled`, `color`, `style`, `text`): персональный боссбар только для вора,
  не зависит от `display.mode` (работает и при `ACTIONBAR`); полоса убывает от 1 до 0 за `thief-time`.
  Заполнители `{thief}`, `{time}`.
- `raid.notify.thief-end`: **приватное** уведомление/действия для вора по окончании таймера
  (`message` получает только вор; `commands` выполняются от его имени).
- В контексте `raid.notify.thief` есть `{cost}`, `{cost-symbol}`, `{currency}` (списанная сумма).
- `time-format.units: TWO | ONE` (глобально): компактные таймеры везде (месяцы→дни→часы→минуты→секунды;
  две старшие ненулевые единицы или только старшая). Названия единиц - из `lang.yml` (`menu.time-*`).
  `{time}` в текстах рейда теперь текст, а не число - при обновлении уберите старую подпись «сек» из
  `display.text` / `thief-text` (иначе получится «5 мин сек»).
- `thief-time` по умолчанию 300 с. Заполнители семейства `%qqregions_raid_time%` по-прежнему отдают секунды числом.

## 8.9 Меню: собственные команды открытия

В любом `menus/*.yml` можно указать `open-commands: [ myshop, ts ]` - тогда `/myshop` и `/ts` откроют это меню.
Регистрируется при `/region reload`. Подробнее - `menus/MENU_EDITOR.md`.

---

[🏠 Главная](RU-Home) · [◀ Назад: Конфигурация](RU-Configuration) · [Дальше: Интеграция Diorama ▶](RU-Diorama) · 🌐 [English](EN-Advanced-Setup)
