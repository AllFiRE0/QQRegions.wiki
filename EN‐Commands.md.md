[🏠 Home](EN-Home) · [◀ Previous: Quick start](EN-Quick-Start) · [Next: Permissions ▶](EN-Permissions) · 🌐 [Русский](RU-Commands)

---

# Commands

The full list is also available in-game: `/region help` (text output) or
the **"Help"** button in the menu (all templates).

## 3.1 Selection

| Command | Description |
|---|---|
| `/region select` | Interactive mode (hotbar buttons) |
| `/region select pos <1\|2>` | Set a point at the player's position |
| `/region select point <1\|2>` | Synonym for `pos` |
| `/region select max` | The maximum area allowed by the template, around the player |
| `/region select chunk [N]` | Select an area of N chunks (default - the template's limit) |
| `/region select expand [side] <N>` | Expand by N blocks (or `-N` - shrink) |
| `/region select outset <N> [h\|v]` | Expand in all directions (h - horizontal, v - vertical) |
| `/region select view <nick>` | View another player's selection |

**Sides** for `expand`: `north`, `south`, `east`, `west`, `up`, `down`.

The result of command-based selections is visible: a status bar at the end
of `select`, plus `interactive.command-selection-view` highlighting and
auto-hide via `command-selection-hide-after`.

## 3.2 Regions

| Command | Description |
|---|---|
| `/region create <name>` | Create a region from the current selection |
| `/region delete [name]` | Delete your region (or the one you're standing in) |
| `/region info [name]` | Open the region info menu |
| `/region flags [name]` | Open the region flags menu |
| `/region gps <territory> [player] [1s\|1m\|1h\|1d\|1w] [-s]` | GPS to a territory (boss bar/compass with an arrow), with a timer; `-s` - no chat messages |
| `/region gps <x> <y> <z> [world] [player] [time] [-s]` | GPS to given coordinates |
| `/region gps off [player]` | Turn off GPS |
| `/region reload` | Reload all configs (+ aliases, + language) |
| `/region open <shop\|market> [player] -s` | **Hidden** admin command (see below) |

## 3.1a Hidden `/region open` command (for DeluxeMenus etc.)

`/region open <shop|market> [player] -s` opens the flag/block shop menu
(`shop`) or the market menu (`market`) for a player (yourself, if no name is
given) - with **zero** feedback in chat or console, whatever happens
(success, player offline, no permission, etc.). The `-s` flag is
**mandatory** - without it the command does nothing and says nothing. It
works from both console and in-game, and requires `qqregions.admin`.

The command is deliberately **not advertised**: it's absent from
`/region help` and from tab-completion (`/region <Tab>` won't suggest it).
This is intentional - the command exists purely so a DeluxeMenus (or any
other menu plugin) button can silently open QQRegions' shop/market for a
player, without the command's own existence hinting to players that such a
button exists. If you want to expose this to players, don't mention the
command itself - just wire a DeluxeMenus button to run
`[console] region open shop %player_name% -s`.

## 3.2a GPS to a territory

```text
/region gps <territory>                 - navigate yourself (qqregions.gps permission)
/region gps <territory> 10m             - same, but GPS turns off by itself after 10 minutes
/region gps 100 64 -200 [world]         - GPS to coordinates (world defaults to the player's)
/region gps <territory> <player> [1h]   - set GPS for another player (qqregions.gps.other or qqregions.admin)
/region gps <territory> [player] 1h -s  - silent mode: no chat messages (for scripts); -s goes last
/region gps off [player]                - turn off GPS (yourself / a player)
```

Time: `30s`, `5m`, `2h`, `1d`, `1w`, can be combined (`1h30m`). Without a
time value, `gps.default-duration` from `config.yml` is used. The console
can run the variant with a player nickname. GPS leads to the nearest point
of the territory's border (or to the given coordinates) and stops when the
player is closer than `gps.arrive-radius` (16 blocks = one chunk, by
default; instantly if already inside the territory). Distance is measured
horizontally (X/Z), so "arrival" works for tall territories too.

The whole setting lives in `config.yml` → `gps`:

| Key | Value |
|---|---|
| `enabled` | enable/disable GPS |
| `type` | `BOSSBAR` - a boss bar; `COMPASS` - no boss bar, arrow text comes from `%qqregions_gps%` |
| `default-duration` | how long to show GPS if no time is given in the command (`30s`/`5m`/`2h`/`1d`/`1w`); `0` = unlimited |
| `arrive-radius` / `arrived-hold` | "arrival" radius to the target (16 blocks = a chunk, by default; for a territory - to its border) and how long to hold "You've arrived" before auto-turning-off (`4s`) |
| `block-flag` | the region flag that blocks GPS (`allow` = GPS disabled) - `gps-blocked` |
| `compass.text` / `compass.arrived-text` | text for `%qqregions_gps%` (COMPASS mode) |
| `bossbar.title` / `bossbar.arrived-title` | boss bar title (**fully configurable**) |
| `bossbar.color` / `bossbar.style` | color (`PINK`…`WHITE`) and style (`SOLID`, `SEGMENTED_10`…) |
| `bossbar.update-ticks` | how often to update the boss bar |
| `arrows.*` | arrow symbols: `forward`, `forward-right`, `right`, `back-right`, `back`, `back-left`, `left`, `forward-left`, `arrived` (⬆ ⬈ ⮕ ⬊ ⬇ ⬋ ⬅ ⬉ by default) |

Substitutions in texts: `{arrow}` `{distance}` `{distance-chunks}` `{chunks}`
`{blocks}` `{auto}` `{time}` `{region}` `{world}` `{x}` `{y}` `{z}` `{player}`
`{player_x}` `{player_y}` `{player_z}` `{player_world}`.

## 3.3 Members and owners

| Command | Description |
|---|---|
| `/region add <nick> [region]` | Add a player as a member |
| `/region add member <nick> [region]` | Same, explicitly |
| `/region add owner <nick> [region]` | Add as an owner |
| `/region remove <nick> [region]` | Remove a member |
| `/region remove owner <nick> [region]` | Remove an owner (the last one can't be removed) |

## 3.4 Highlighting

| Command | Description |
|---|---|
| `/region visible [name] [type]` | Show a region's borders |
| `/region visible off` | Hide all active highlights |
| `/region visible type [type]` | Default type (no argument - show the current one) |
| `/region visible self on\|off` | Personal "for me" highlighting: affects only the `territory-visible` flag (the command and menu always show it) |
| `/region visible true\|allow\|false\|deny [type] [region]` | The region's highlight flag |
| `/region view [name] [type]` | Temporarily show borders (without changing the flag) |

**Types:** `particles`, `blocks` (glowing displays), `territory` (an
outline following the terrain). For `particles`/`blocks` regions the
internal `outline.grid` works - squares on **all 6 faces** (top, bottom
and the four sides); a player's selection draws **only 12 edges** (exactly
as before, no rings or grid - see `outline.rings`/`grid`, which only apply
to region highlighting). `territory` + `blocks` - only a fence made of the
specified blocks.

## 3.5 Market (Vault)

| Command | Description |
|---|---|
| `/region market` | Market menu: listings, search, sorting |
| `/region market flags` | Flags shop |
| `/region market blocks` | Extensions: area packs and "+region" |
| `/region sell <amount> [region]` | List a region for sale - **public listing** (anyone buys instantly) |
| `/region sell <nick> <amount> [region]` | Offer a purchase to a specific player (private offer) |
| `/region rent <amount> <time> [region]` | List a region for rent - **public listing** (anyone rents instantly) |
| `/region rent <nick> <amount> <time> [region]` | Offer a rental to a specific player |
| `/region rent dur <minutes> [region]` | How long the rental listing lasts (default - `market.list-duration-minutes`) |
| `/region buy [region]` | Buy a region from a public listing |
| `/region tenant [region]` | Rent a region from a public listing |
| `/region sell\|rent\|buy\|tenant accept\|decline\|cancel <id>` | Accept/decline/cancel an offer or a listing |
| `/region market myflags` | Purchased flags menu |

**Rental time:** `30` (minutes), `2h` (hours), `7d` (days), `1w` (weeks),
`1m` (months), `1y` (years). Default - 1 week.

**Public listings** are accepted by any player except the seller/owner.
If auto-renew is enabled (`market.rent.auto-rent`, the auto-renew button in
the market menu), once the rental ends the listing reappears on the market
for `list-duration-minutes`.

## 3.6 Clan raids (JustTeams)

| Command | Description |
|---|---|
| `/region raid [region]` | Start a raid (the "Raid" button in the info menu is only available to outsiders) |

---

## 3.2b GPS - additional options

```text
/region gps <territory|x y z [world]> [player] [time] [-s] [-c:<#RRGGBB|NAME>] [-msg[:text_with_underscores]]
/region gps stop [player] [-s]
```

| Option | Meaning |
|---|---|
| `-c:<#RRGGBB\|NAME>` | colour of the marker |
| `-msg[:text]` | your own action-bar text (underscores = spaces) |
| `stop [player] [-s]` | stop GPS (alias of `off`) |

Config (`gps`):

- `type: LOCATOR` - the target is a marker on the locator bar (client 1.21.6+). Needs
  **PacketEvents** (soft dependency, used via reflection; if its API is incompatible the
  locator disables itself with one warning and GPS keeps working). `gps.locator.{enabled,color,style,debug}`.
- `gps.arrived.{actionbar,title,chat,bossbar}` - arrival notifications (`enabled`, `text`, ...),
  independent of `type`.
- `gps.actionbar.{enabled,text}` - a permanent action bar ("distance to target").
- `{target}` - region name, or `gps.coords-symbol` for coordinates.
- `gps.arrive-radius` - arrival counts when the player is within a chunk (16) of the target
  (for territories - of its border).

Permissions: `qqregions.gps` - own territories and coordinates; `qqregions.gps.regions` -
other players' territories (tab-completion and command); `qqregions.gps.other` - GPS for another player.
Banned regions are never suggested.

## 3.4a Highlighting - new settings

- **`highlight.manual-type`** (`PARTICLES` | `BLOCKS` | `TERRITORY` | `AUTO`, default `PARTICLES`):
  the type used by the info-menu "Highlight" button and by `/region view` without an
  explicit type. `PARTICLES`/`BLOCKS` draw a volumetric outline (visible for regions in the air);
  `TERRITORY` follows the terrain; `AUTO` = the player's own `/region visible type`.
- **`PARTICLES` now looks like `LINE`**: 12 edges on the **outer faces** of the border blocks,
  coloured by role (`fence.owner/member/foreign.line-color`), density/size/pulse/glow from
  `highlight.territory.fence.line.*`, drawn only within `fence.line.radius` of the player.
- **`LINE`** (`display: LINE`): follows the terrain surface, never below the region's lowest
  Y. If the region has no terrain inside (floor is air), the line is drawn on the region's
  bottom plane.
- **Selection conflicts** (`interactive.conflict-view`): `enabled: true`, `color: '#FF0000'`,
  `block: RED_CONCRETE`. Parts of the selection outline that lie inside another region turn
  red (BLOCKS mode). The action bar's `{conflict-*}` placeholders list **all** regions that
  block creation (own, member and foreign, including `banned-regions`). Admins may still
  create over them; they only see the warning.

---

[🏠 Home](EN-Home) · [◀ Previous: Quick start](EN-Quick-Start) · [Next: Permissions ▶](EN-Permissions) · 🌐 [Русский](RU-Commands)
