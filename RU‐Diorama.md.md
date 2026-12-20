[🏠 Главная](RU-Home) · [◀ Назад: Продвинутая настройка](RU-Advanced-Setup) · [Дальше: FAQ ▶](RU-FAQ) · 🌐 [English](EN-Diorama)

---

# Интеграция с картой Diorama

QQRegions умеет показывать территории на карте у игроков с модом **Diorama**
(Fabric / NeoForge / Forge, Diorama 0.14+). Модуль встроен в плагин: отдельный плагин-мост
и DioramaBridge не нужны. Работа идёт напрямую по каналу `diorama:share`, namespace `qqregions`.

Если у игроков нет Diorama, модуль ничего не отправляет. `diorama.enabled: false` отключает его
полностью; `/region reload` применяет изменение (оверлеи снимаются, канал освобождается).

## Что рисуется

| Что | Подробности |
|---|---|
| Оверлеи территорий | Прямоугольники для кубоидных регионов, полигоны для полигональных (до 256 углов; сложнее - прямоугольник по границам). `global`, нефизические и забаненные регионы пропускаются. До 256 оверлеев на игрока. |
| Правило видимости | Как у `/region visible`: флаг `territory-visible: allow` **и** его группа (`all/owners/members/nonmembers/nonowners`). |
| Цвета | По роли зрителя: `owner` / `member` / `foreign` (настраивается). |
| Подпись при наведении | Одна строка, строится **на каждого игрока** в момент отправки (PAPI и поля роли верны для каждого зрителя). |
| Ручная подсветка | Кнопка в инфо-меню и `/region visible` показывают территорию и на личной карте игрока на `highlight.region-hide-seconds`, игнорируя группу флага. Видна только ему. |
| Цель GPS | Активная цель GPS QQRegions рисуется отдельной меткой. |
| Радар | Необязательный фильтр NPC (ниже). Настоящие игроки видны всегда. |

## Настройка (`config.yml` → `diorama`)

```yaml
diorama:
  enabled: true
  refresh-seconds: 3        # минимальный интервал обновления на игрока
  max-regions: 256
  show-labels: true
  label-format: '%region% | %owners_short% | %members_short% | %size% | %pvp%'
  label-values:             # empty, separator, pvp-on, pvp-off, pvp-inherit, short-names
    short-names: 2
  worlds: []                # фильтр миров
  colors:
    owner:   { fill: ..., fill-alpha: ..., outline: ..., outline-alpha: ..., priority: ... }
    member:  { ... }
    foreign: { ... }
  region-filter:
    enabled: true
    type: blacklist         # blacklist = скрыть перечисленные | whitelist = только они
    regions: [global, spawn, jail, pvp, ...]   # ID без учёта регистра
  npc-filter:
    enabled: true
    type: whitelist         # whitelist = только перечисленные NPC | blacklist = скрыть их
    names: []               # пустой whitelist = скрыть ВСЕХ NPC
  highlight:
    shape: terrain          # terrain | markers
    # markers: spacing, y (auto|число), icon, color (auto|#RRGGBB), max (256), keep-fill
  gps-marker:
    enabled: true           # icon, color, text
```

(Точные значения по умолчанию - в `config.yml` внутри jar.)

## Поля подписи

Одна строка, **не больше 64 символов** (ограничение протокола Diorama: без переносов и цветов).
Всё, что осталось в `%...%` после подстановки полей QQRegions, уходит в PlaceholderAPI.

`%region% %world% %owners% %members% %owners_short% %members_short% %owner_count%
%member_count% %width% %length% %height% %size% %area% %volume% %pvp% %priority%
%type% %player% %uuid%`

- `%size%` - ширина x длина в блоках (от точки 1 до точки 2);
- `%area%` - площадь по горизонтали (для полигона - формула шнурков);
- `%volume%` - общее число блоков внутри региона (объём WorldGuard);
- `%pvp%` - флаг PvP региона (тексты - в `label-values`);
- `*_short` - первые N имён и «+N» (`label-values.short-names`, по умолчанию 2).

## Ровные границы (`highlight.shape`)

- `terrain` - заливка и контур идут по рельефу; из-за наклона камеры карты края могут выглядеть скруглёнными.
- `markers` - ровный пунктир из точек-маркеров на одной высоте (4 линии у кубоида, вершины у полигона).
  Лимит - 256 маркеров на игрока; если точек больше, шаг увеличивается автоматически.

## Фильтр NPC

Строит правило радара Diorama (`kind 13`, «только перечисленные») из всех **настоящих онлайн-игроков**
плюс разрешённых имён, поэтому NPC Citizens и «фейковые игроки» пропадают с карты и радара.
При первом построении плагин пишет в лог найденных NPC - удобно копировать имена в `names`.
Пакетного NPC (без серверной сущности) показать по имени нельзя - его UUID серверу неизвестен.
Имена сравниваются без учёта регистра и цветовых кодов (`&`, `§`, hex).

## Известные ограничения (нужна правка клиента Diorama, а не QQRegions)

Многострочные и цветные подписи, плоский контур и заливка региона, кликабельные кнопки
(«Телепортироваться к региону») и окна от сервера в текущем протоколе невозможны.
Запрос разработчикам Diorama - в `DIORAMA-FEATURE-REQUEST.md`. Серверная проверка телепорта
(владелец + купленный и включённый флаг `teleport-owners`) уже готова.

---

[🏠 Главная](RU-Home) · [◀ Назад: Продвинутая настройка](RU-Advanced-Setup) · [Дальше: FAQ ▶](RU-FAQ) · 🌐 [English](EN-Diorama)
