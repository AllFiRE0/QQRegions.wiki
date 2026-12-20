[🏠 Home](EN-Home) · [◀ Previous: Menus](EN-Menus) · [Next: Advanced setup ▶](EN-Advanced-Setup) · 🌐 [Русский](RU-Configuration)

---

# Configuration

## 7.1 config.yml

Main sections:

| Section | What it configures |
|---|---|
| `command` | command name and aliases |
| `restrictions` | `disabled-worlds`, `banned-regions` |
| `region-name` | validation `regex` and forced lowercase |
| `selection-templates` | selection permission templates (see section 8.1) |
| `interactive` | interactive select: wheel speed, buttons (material + hotbar slot), select-center-slot, blocked commands, `sync-worldedit`, `rebind-radius` (rebinding points on mode switch, farther - a full reset), view mode and auto-hide |
| `highlight` | region highlighting: type, `region-hide-seconds` (auto-hide timeout for a region's outline, independent of selections; legacy `auto-hide-seconds`/`show-seconds` as a fallback), cooldown, `hide-on-exit`/`show-on-exit`, `auto-show-radius` (own/foreign regions - only with the `territory-visible` flag), `territory` (fence + `ignore-blocks` + `fence-support` - support blocks for the fence, ice by default), `particles` |
| `outline` | common outline dotting: `max-gap` (point spacing of any line, e.g. 5), `max-points`, `rings` (rings by height), `grid` (squares on all 6 faces - regions only; a player's selection: 12 edges in the old style) |
| `particles` | selection particles |
| `bossbar` / `select-status` | selection status: boss bar/action bar, `normal/full/conflict` texts, extra info (`info.text`) |
| `guard` | protection from lag/high ping |
| `regions` | `max-regions` limit (0 = unlimited) |
| `flags-menu` | `whitelist` (free flags) and `shop-ignore` (not for sale) |
| `flags-names` | custom flag names |
| `flag-groups` | permission template groups for flags: the `qqregions.flags.group.<name>` permission unlocks the whole flag list at once (see section 4) |
| `menu-update` | menu auto-refresh: `ticks` (global redraw interval for open menus, default 20) and `debounce-after-click` (anti-autoclicker, OFF BY DEFAULT: when true, a button click delays the redraw by the menu's `update_interval`) |
| `placeholders` | PlaceholderAPI integration: `enabled` (toggle the `%qqregions_*%` expansion on/off), `owners-separator` / `members-separator` / `owned-separator` / `membered-separator` - separators for owner, member and player-region lists, `parse-nested` (expand nested `{...}`/`%...%` in arguments), `viewing-permission` (permission for `%qqregions_region_viewing%`) |
| `compat` | WorldEdit/FAWE compatibility: `block-worldedit-tools` (disarm WE tools for regular players), `command-overrides` (intercepted WE commands), `import-selection` / `import-permission` - importing an admin's WE selection, `import-interval-ticks` (how often to re-check the selection) |
| `search` | search in the "Territory" menu: `cyrillic` (search by Cyrillic text; off by default - territory names consist of Latin letters/digits/symbols) |
| `gps` | GPS to a territory: `enabled`, `type` (`BOSSBAR`/`COMPASS`), `block-flag` (the region flag that blocks GPS), compass and boss bar texts, boss bar color/style, arrow symbols |
| `market` | the market: `enabled`, `multiowner` (single/split), `commission` (server %), `offer-timeout-minutes` (private offer lifetime) and `offer-timeout-action` (RELIST - list publicly / CANCEL - withdraw), economy (symbol/grouping), rentals (`grant`, `charge`, `period-minutes`, `list-duration-minutes`, `auto-rent`), the listing sign hologram (`market-holo` - ONE floating hologram near the perimeter that "orbits" the region around the player and always faces them) |
| `raid` | raids: phases, charges, display, notify |

A highlighting example (outline + territory):

```yaml
highlight:
  type: PARTICLES            # PARTICLES | BLOCKS | TERRITORY
  region-hide-seconds: 60    # auto-hide timeout for a REGION's outline
  territory:
    ignore-blocks:           # blocks that TERRITORY treats as empty
      - BROWN_MUSHROOM
      - RED_MUSHROOM
      - TALL_GRASS
      - SHORT_GRASS
    display: BLOCKS          # PARTICLES | BLOCKS | LINE
    fence:                   # the "fence" (display: BLOCKS) and the line (display: LINE)
      material: OAK_PLANKS
      height: 1.0
      width: 0.3
      thickness: 0.3
      step: 1                # 1 = every border block, 2 = every other one...; corners always included
      radius-horizontal: 48  # only highlighted around the player (up to 128 = 8 chunks)
      radius-vertical: 32    # and by height (up to 128)
      move-recalc-blocks: 6  # recalculate when the player moves N blocks
      recalc-seconds: 10     # and at least once every N seconds
      along-offset: 0.0      # 0/0 = post sits exactly on the block
      across-offset: 0.0
      offset: 0.0
      glow: true
      line:                  # display: LINE - a line of DUST particles along the outer edge
        density: 2           # particles per block
        size: 0.8            # a bigger size = a longer-lived particle = less flicker
        lift: 0.05
        inset: 0.1           # shift inward into the region
        radius: 24
        max-particles: 800
        update-ticks: 5
        mode: STEADY         # STEADY - constant, PULSE - smooth fade in/out
        pulse-seconds: 3.0
        glow: { enabled: false, particle: GLOW, every: 3 }
        auto-seconds: 10     # after entering/leaving the region
        force-seconds: 30    # forced highlighting (menu, /region visible)
      owner:    { material: YELLOW_STAINED_GLASS, line-color: '#ffd700' }
      member:   { material: LIME_STAINED_GLASS,   line-color: '#32cd32' }
      foreign:  { material: WHITE_STAINED_GLASS,  line-color: '#ffffff' }

outline:                     # the common dotted outline (selection + regions)
  max-gap: 5                 # point spacing of any line (no more than 5 blocks)
  max-points: 3000           # the outline's point cap
  rings:
    enabled: true
    step: 8                  # a ring every 8 blocks of height
  grid:                      # squares on the top/bottom - regions ONLY
    enabled: true
    step: 25
```

## 7.2 shop.yml

```yaml
enabled: true
economy-enabled: true

flags:
  default-price: 1000
  # Whether to show bought flags as red glass (RED_GLASS) or hide them (HIDE).
  bought-display: HIDE
  prices:
    pvp: 500
    build: 800
    entry: 600

area-packs:
  big:
    name: "Large territory"
    blocks: 20000            # amount (also read as "amount"/"regions")
    price: 5000
    material: GOLD_INGOT
    priority: 0              # button order (lower - earlier)
    max-purchases: 1         # purchase limit (<=0 = repeatable)
    bought-display: HIDE     # RED_GLASS | HIDE

region-packs:
  extra1:
    name: "+1 region"
    regions: 1
    price: 1000
    priority: 10
    max-purchases: 0         # 0 = repeatable

custom-items:                # custom products (grant permissions/commands)
  vip:
    name: "VIP privilege"
    material: NETHER_STAR
    lore:
      - "&7Grants the VIP privilege"
    price: 5000
    max-purchases: 1
    bought-display: RED_GLASS
    priority: 20
    conditions:              # AND: all true -> allow-cmds, otherwise deny-cmds
      - "%vault_rank%==Default"
    commands:                # without conditions: commands run
      - "asConsole! lp user {player} parent add vip"
      - "message! &aVIP privilege activated!"
      - "sound! ENTITY_PLAYER_LEVELUP 1 1"
    allow-cmds:              # actions when the conditions are met
      - "message! &aPermissions granted"
    deny-cmds:
      - "message! &cCan't buy VIP twice."
```

**Common product fields** (`area-packs` / `region-packs` / `custom-items`):
`name`, `price` (0/negative = not for sale), `material`, `amount` (blocks/
regions/a number for the lore; `area` also reads `blocks`, `region` reads
`regions`), `max-purchases`, `bought-display`, `priority`, `conditions`,
`commands`, `allow-cmds`, `deny-cmds`, `lore` (custom-items only).

**Conditions** (`conditions`) - `placeholder operator value`: operators
`=` `!=` `>` `<` `>=` `<=` (numbers), string ones `<-` (contains), `!<-`,
`|-` (starts with), `!|-`, `-|` (ends with), `!-|`. Placeholders are
resolved by PlaceholderAPI for the buyer.

**Actions** (`commands`/`allow-cmds`/`deny-cmds`) support all the action
types (see the pseudo-command table in §6): `message!`, `gMessage!`,
`title!`/`title:…!`, `actionbar!`/`actionbar:N!`, `sound!`, `gSound!`,
`asConsole!`, `asPlayer!`, `delay:N!`. `{player}` → the buyer's nick.

## Already-owned check (before charging)

Paid products now check "already owned" **before** the money is taken.

New product keys (`custom-items`, `area-packs`, `region-packs`):

| Key | Meaning |
|---|---|
| `already-if` | list of conditions (AND): if true the purchase is cancelled **before** any charge, no purchase is recorded |
| `already-cmds` | actions run when the purchase is cancelled (message, sound, ...); without them `shop.already-pack` is shown |

An `already-if` product is shown as bought (`RED_GLASS`/`HIDE`) before the click, so after buying a
500k pack the 150k/200k/300k buttons disappear too.

```yaml
custom-items:
  area-big-500k:
    name: "Huge territory"
    price: 5000
    max-purchases: 1
    already-if:
      - "%qqregions_selection_max_blocks%>=500000"   # current effective limit
    already-cmds:
      - "message! &7You already have this or a bigger pack."
    commands:
      - "asConsole! lp user {player} permission set qqregions.template.donate4 true"
  flag-tnt:
    already-if:
      - "%luckperms_check_permission_qqregions.flags.use.tnt%"
    already-cmds:
      - "message! &7Already available - purchase cancelled, no coins charged."
      - "sound! ENTITY_VILLAGER_NO"
    commands:
      - "asConsole! lp user {player} permission set qqregions.flags.use.tnt true"
      - "sound! ENTITY_PLAYER_LEVELUP"
```

Notes:

- `allow-cmds` / `deny-cmds` + `conditions` are legacy: old files keep working, `conditions` are
  now checked **before** the charge, and `allow-cmds` are not run.
- `max-purchases` counts only purchases made in this shop. It does not know about permissions
  granted by a rank or by hand, so use `already-if` for anything that can be obtained elsewhere.
- `already-if` with `%luckperms_check_permission_...%` needs **PlaceholderAPI + the LuckPerms
  expansion**. If the placeholder stays unresolved, a non-empty string counts as true and every
  item will look "already bought".
- `qqregions.template.donate1..4` are ordinary LuckPerms nodes used in
  `config.yml → selection-templates.<name>.permission` (not declared in `plugin.yml`). The template with
  the highest `priority` wins. Check with `/papi parse me %qqregions_selection_max_blocks%`.
- `mergeDefaults` never re-adds products to `area-packs` / `region-packs` / `custom-items`
  if the section already exists in your `shop.yml`, so deleted products stay deleted.
- If players already bought old `area-packs` and you remove them from `shop.yml`, they no longer
  count - grant the matching `qqregions.template.donateN` permission instead.
- Flag products are named by the flag (`flag-monsters-spawning` = flag `monsters-spawning`). After
  buying, the owner must still switch the flag to `allow` in the flags menu.

## 7.3 replace.yml

Translates raw WorldGuard / WGEFP flag values into readable text:

```yaml
'%worldguard_region_has_flag_pvp%':
  - placeholder: 'yes'
    replacement: 'enabled'
  - placeholder: 'no'
    replacement: '&7disabled'
  - placeholder: 'ELSE'
    replacement: ''

flag-groups:
  - placeholder: 'all'
    replacement: 'everyone'
  - placeholder: 'ELSE'
    replacement: '{value}'

flag-values:
  - placeholder: 'allow'
    replacement: '&aenabled'
  - placeholder: 'deny'
    replacement: '&cdisabled'
  - placeholder: 'ELSE'
    replacement: '{value}'
```

`{value}` in `replacement` substitutes the original value.

## 7.4 lang.yml

All text shown to players. `&` colors, `&#RRGGBB`, a bare `#RRGGBB`
directly in text, and `{name}` placeholders are all supported.
**MiniMessage** is also supported: gradients
(`<gradient:#55ffff:#ff55ff>`), `<rainbow>`, `<color:#RRGGBB>`,
`<hover:...>`, `<click:...>`, etc. - in any item names/descriptions and in
messages. Strings with mini-markup are parsed by MiniMessage (legacy `&`
codes inside them are converted automatically), broken mini-strings don't
crash anything and fall back to plain legacy parsing.

**All color formats work the same way** - in `lang.yml`, in `menus/*.yml`
(button names/lore, window titles), in `config.yml`, and in GPS/boss bar
texts:

| Format | Example | Works |
|---|---|---|
| Legacy code | `&f`, `&c`, `&l` | yes |
| Legacy HEX | `&#FFFFFF`, `&x&F&F&F&F&F&F` | yes |
| Bare HEX in text | `#FFFFFFText` | yes |
| CMI wrapper | `{#FFFFFF}`, `{#FFFFFF>}` | yes |
| Square brackets | `[#FFFFFF]`, `[#lime]` | yes |
| Angle brackets | `<#FFFFFF>`, `<#lime>` | yes |
| MiniMessage | `<color:#FFFFFF>`, `<#FFFFFF>` | yes |
| Gradient | `<gradient:#55ffff:#ff55ff>Text</gradient>` | yes |
| Rainbow | `<rainbow>Text</rainbow>` | yes |

Colors from `config.yml` (e.g. `region-list.owner-color`) understand the
same formats as texts.

The special prefix **`actionbar:N!`** at the start of a translation sends
the text to the action bar for N seconds (with updates, without the
plugin prefix):

```yaml
prefix: "&8[&bQQRegions&8] "

guard:
  blocked: "actionbar:3!&cServer is under load - please wait."
```

The prefix works for **any** message the plugin outputs (commands, chat
prompts, menu click results, raid notifications): if the string starts
with `actionbar:N!`, the text goes to the action bar, otherwise - to chat.
The console always gets plain text.

In money templates, use the "number + symbol" placeholder pair
(`{price} {price-symbol}`, `{raid-balance} {raid-balance-symbol}`, etc.).
Detailed command syntax templates live in the `usage:` section (e.g. for
`/region help`), compact time keys are `menu.time-short-*`, "yes/no"
values in the selection status are `select-status.yes/no`. The file's
version is `config-version: 6`; when upgrading from an older version the
plugin only fills in **empty** values - templates missing from the old
`lang.yml` need to be approved manually (e.g. add `{price-symbol}` to
money messages, otherwise older versions keep showing the number without
a symbol).

## 7.5 data.yml

Automatic; don't edit it live:

```text
players.<UUID>.flags       - purchased flags
players.<UUID>.area-packs  - area packs
players.<UUID>.region-packs.<id> - number of "+region" packs
players.<UUID>.custom-items.<id> - number of custom product purchases
offers.*                   - market and rental offers
```

## 7.6 menus/*.yml

GUI layouts. Edits to buttons/texts/slots apply on `/region reload`.
Footer slots (45-53) of a menu never overlap `menu-slots` (10-43), so
duplicate buttons are impossible.

Every menu has `update_interval` (ticks) - how often an open menu
redraws (lore/prices/flags update live); `0` = disable that menu's
auto-refresh. The global default is `menu-update.ticks` in config.yml.
Button clicks redraw the menu immediately; the optional anti-autoclicker
`menu-update.debounce-after-click: true` (off by default) delays the
redraw of an open menu after a click by `update_interval` ticks -
navigation and button actions stay instant regardless.
Details are in `menus/MENU_EDITOR.md` §8.

---

---

[🏠 Home](EN-Home) · [◀ Previous: Menus](EN-Menus) · [Next: Advanced setup ▶](EN-Advanced-Setup) · 🌐 [Русский](RU-Configuration)
