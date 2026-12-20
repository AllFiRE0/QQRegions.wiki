[🏠 Главная](RU-Home) · [◀ Назад: Главная](RU-Home) · [Дальше: Быстрый старт ▶](RU-Quick-Start) · 🌐 [English](EN-Installation)

---

# Установка

## 1.1 Требования

| Зависимость | Тип | Зачем |
|---|---|---|
| [WorldGuard](https://dev.bukkit.org/projects/worldguard) | **обязательная** | ядро регионов |
| Vault + плагин экономики (EssentialsX, CMI…) | мягкая | рынок и магазин |
| PlaceholderAPI | мягкая | `%qqregions_*%` и любые `%…%` внутри меню |
| JustTeams | мягкая | рейды кланов |
| LuckPerms | мягкая | шаблоны прав выделения |
| WorldGuardExtraFlagsPlus | мягкая | доп. флаги / заполнители |

Плагин работает без мягких зависимостей: недоступная механика просто
отвечает игроку соответствующим сообщением из `lang.yml`.

## 1.2 Установка

1. Установите **WorldGuard** (обязательно).
2. Положите `QQRegions.jar` в `plugins/`.
3. Перезапустите сервер - создадутся `config.yml`, `lang.yml`,
   `replace.yml`, `shop.yml`, `menus/*.yml` (и `data.yml` при первом
   действии).
4. Настройте плагин и выполните `/region reload`.

## 1.3 Первый запуск

После первого запуска в папке плагина:

| Файл | Назначение |
|---|---|
| `config.yml` | все настройки плагина |
| `lang.yml` | все тексты для игрока/админа/консоли (один язык плагина) |
| `replace.yml` | перевод «голых» значений флагов (yes/no, allow/deny) |
| `shop.yml` | магазин: цены флагов, пакеты «+площадь», «+регион» |
| `data.yml` | покупки игроков, оферты, аренды (создаётся автоматически) |
| `menus/*.yml` | все GUI: info, flags, players, playerconfirm, market, marketconfirm, flagshop, blocks, myflags, help и др. |

## 1.4 Алиасы

Имя команды и алиасы задаются в `config.yml`:

```yaml
command:
  name: "region"
  aliases:
    - "territory"
    - "tr"
    - "rg"
    - "private"
    - "zone"
```

Алиасы подхватываются при `/region reload` без перезапуска сервера.
Везде ниже под `/region` подразумевается любой алиас.

---

---

[🏠 Главная](RU-Home) · [◀ Назад: Главная](RU-Home) · [Дальше: Быстрый старт ▶](RU-Quick-Start) · 🌐 [English](EN-Installation)
