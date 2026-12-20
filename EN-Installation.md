[🏠 Home](EN-Home) · [◀ Previous: Home](EN-Home) · [Next: Quick start ▶](EN-Quick-Start) · 🌐 [Русский](RU-Installation)

---

# Installation

## 1.1 Requirements

| Dependency | Type | What for |
|---|---|---|
| [WorldGuard](https://dev.bukkit.org/projects/worldguard) | **required** | the regions core |
| Vault + an economy plugin (EssentialsX, CMI…) | soft | market and shop |
| PlaceholderAPI | soft | `%qqregions_*%` and any `%…%` inside menus |
| JustTeams | soft | clan raids |
| LuckPerms | soft | selection permission templates |
| WorldGuardExtraFlagsPlus | soft | extra flags / placeholders |

The plugin works without the soft dependencies: an unavailable mechanic
simply replies to the player with the corresponding message from `lang.yml`.

## 1.2 Installation

1. Install **WorldGuard** (required).
2. Drop `QQRegions.jar` into `plugins/`.
3. Restart the server - `config.yml`, `lang.yml`, `replace.yml`, `shop.yml`,
   `menus/*.yml` are created (and `data.yml` on the first action).
4. Configure the plugin and run `/region reload`.

## 1.3 First run

After the first run, in the plugin's folder:

| File | Purpose |
|---|---|
| `config.yml` | all plugin settings |
| `lang.yml` | all text for player/admin/console (a single plugin language) |
| `replace.yml` | translation of "raw" flag values (yes/no, allow/deny) |
| `shop.yml` | the shop: flag prices, "+area" and "+region" packs |
| `data.yml` | player purchases, offers, rentals (created automatically) |
| `menus/*.yml` | all GUIs: info, flags, players, playerconfirm, market, marketconfirm, flagshop, blocks, myflags, help, etc. |

## 1.4 Aliases

The command name and aliases are set in `config.yml`:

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

Aliases are picked up on `/region reload` without restarting the server.
Everywhere below, `/region` means any alias.

---

---

[🏠 Home](EN-Home) · [◀ Previous: Home](EN-Home) · [Next: Quick start ▶](EN-Quick-Start) · 🌐 [Русский](RU-Installation)
