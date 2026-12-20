[🏠 Home](EN-Home) · [◀ Previous: Placeholders](EN-Placeholders) · [Next: Configuration ▶](EN-Configuration) · 🌐 [Русский](RU-Menus)

---

# Menus

GUIs are built from `menus/*.yml`. Each menu can have several **templates**
by player role (`role-required`) and priority:

| Role | Who it fits |
|---|---|
| `owner` | the region's owner |
| `member` | the region's member |
| `other` | an outsider |
| (empty) | anyone |

Each template defines: a title, size, fill panels, static buttons (with
`lore`, a click command, an optional `permission` and `tooltip: false` -
hides the hover tooltip for a specific button; on `fill`, the
`tooltip: false` key hides the tooltip for the background too), dynamic
slots and pagination. Dynamic buttons are built in code (WorldGuard flags,
region players, market offers, purchases) and laid out according to
`slots`/`menu-slots`.

**Button pseudo-commands:**

| Pseudo-command | Action |
|---|---|
| `@page:prev` / `@page:next` | page navigation |
| `@menu:<name>` | open another menu (info, flags, players, market, flagshop, blocks, myflags, help) |
| `@back` | return to the previous menu |
| `@teleport` | teleport to the center of the region |
| `@highlight` | highlight the region's borders |
| `@flag:<name>:<allow\|deny\|default>` | toggle a flag (`default` = unset, like `/rg flag -r`) |
| `@flag-search` / `@market-search` | search flags / search the market |
| `@region-filter` | search by territory name right in the "Territory" menu (filters the list) |
| `@mrsort` / `@mrrole` | sorting / filtering by role in the "Territory" menu |
| `@sort` | change the market sorting |
| `@add:owner` / `@add:member` | add a player (nick input in chat) |
| `@player-del:<uuid\|nick>:owner\|member` | remove a player |
| `@pf:all\|owners\|members` | filter the players list |
| `@raid:start` | start a raid |
| `@region-info-or-pick` | "My territory": info if inside a region, otherwise - territory picker |
| `@region-delete` | confirmed territory deletion (WG) |
| `@select` | start interactive selection ("Create territory" from the main menu) |
| `@ps-sort` | cycle the player search sort (A-Z/Z-A/balance/regions±/distance±) |
| `@rpsort` | cycle the territory picker sort (closest/farthest/A-Z/Z-A/people±/area±) |
| `@rinfo:<world>:<region>` | open info for a specific region |
| `@menu:help` | open help |
| `@menu:main` | return to the main menu (the "Return to main menu" button in the info menu, slot 0) |
| `message!<text>` | a message to the player without the plugin prefix |
| `gMessage!<text>` | a message to everyone on the server |
| `title:<stay>:<substay>:<fade>!<text>` | a title with timings in ticks (without `:…!` - defaults to 20/40/20) |
| `title!<text>` | a title (20/40/20) |
| `actionbar:<ticks>!<text>` | an action bar for N ticks (no number - 60 ticks) |
| `sound!<sound> [volume] [pitch]` / `gSound!…` | a sound for the player / for everyone |
| `asConsole!<command>` / `asPlayer!<command>` | run as console / as the player |
| `delay:<ticks>!<action>` | run an action after a delay |
| `close` | close the menu |

All action types (except `close`) are available not only to menu buttons,
but also to `commands`/`allow-cmds`/`deny-cmds` of shop products
(`shop.yml`) and raid notifications (`config.yml` →
`raid.notify.*.commands`).

## 6.0a "Territory" menu

Opened by `/region list` and the "Territory" button in the main menu.
Shows territories of the player's **current world** (except banned ones
from `restrictions.banned-regions`), one button per region, colored by
role (`region-list.owner-color/member-color/other-color`).

Top-row buttons:

- **"Role"** (`@mrrole`) - all / owned only / membership only;
- **"Sort"** (`@mrsort`) - closest → farthest → **A-Z** → **Z-A** →
  **А-Я** → **Я-А** → "digits/symbols first" → biggest (by area);
- **"Search"** (`@region-filter`) - click and enter a query in chat: the
  list is filtered **by name** in place. Searches by Latin letters, digits
  and symbols (`_ -` etc.), case-insensitive, a space = any number of
  spaces. Cyrillic search is **off by default** (`config.yml` →
  `search.cyrillic`, because territory names follow `region-name.regex` =
  `[A-Za-z0-9_-]`). An empty query or `cancel` clears the filter.

## 6.1 Region info menu
Opened by `/region info`. Merged info buttons: **Region** (world, type,
status, area, volume, priority, role + for owner/member, the player's
limits `{my-regions}/{max-regions}` and `{max-blocks}`; `∞` with no
limit/admin permission) and **Players** (owners + members). Slot 0 has the
**"Return to main menu"** button (`@menu:main`): it's added automatically
to the default `menus/info.yml` on install, and inserted automatically by
the code into customized files too (only if slot 0 is free). The owner
gets a row of buttons: **Flags**, **Players**, **Teleport**,
**Highlight**, **Market**, **Delete**
(goes to the confirmation menu), and **Raid** - only for an outsider
(`role-required: other`, the `qqregions.raid` permission), with clan lore
`{raid-clan}` `{raid-balance}` `{raid-online}/{raid-total}`
`{raid-in-region}/{raid-needed}`. With `raid.enabled: false` the raid
button is fully hidden.

**Teleport.** Visible to all owners and admins (`qqregions.admin`), but
only teleports a regular owner if the paid `teleport-owners` flag has been
bought **and** manually turned on (allow) on the region (see §6.2 and
§6.6) - otherwise the player gets a refusal in the action bar
(`lang.menu.teleport-flag-required`). Admins always teleport, regardless
of the flag. The teleport itself isn't instant: with
`teleport-delay.enabled: true` (default) the player waits
`teleport-delay.seconds` seconds (10 by default) with a countdown shown in
the action bar, and this wait is cancelled on taking damage, hitting
someone, moving, dying, leaving the server, or being teleported by
something else - each reason is enabled/disabled separately in
`config.yml` → `teleport-delay.cancel.*` (see §7.1 and §8.2a). The landing
spot is a safe point near the center of the region (not in the air, not
in lava/water, not inside a block).

![Region info menu](https://raw.githubusercontent.com/AllFiRE0/QQRegions/main/docs/screenshots/01.png)

## 6.1a Delete confirmation

Opened by the "Delete territory" button from the owner's info menu.
**Yes, delete** (`@menu:confirmdelete` → `@region-delete`, deletes the
region via WG) / **Cancel** (`@back` - back to info).

## 6.1b Territory picker menu

The "My territory" button in the main menu: if the player is inside a
region - straight to info; otherwise - a picker across all regions in all
worlds. Each region has lore (world/type/players/area/distance), clicking
it opens info. The `@rpsort` sort cycles: closest → farthest → A-Z → Z-A →
by people count (asc/desc) → by area (asc/desc); the current mode is
highlighted green in the "Sort" button's lore.

The **"Create territory"** button (slot 31 of the main menu, `@select`)
starts interactive selection - like `/region select` with no arguments:
the menu closes, and the "Points" (LMB - point 1, RMB - point 2), "Axe"
(on a block, like `//pos1|2`), "Select with wheel", "Create" (name input)
and "Cancel" buttons are placed on the hotbar.

## 6.2 Flags menu

Opened by `/region flags`. Dynamic buttons - one per WorldGuard flag
(excluding those in `ignore-flags`). Names come from `config.yml`
(`flags-names`), values - from `replace.yml`. LMB cycles values: on → off
→ **default** (unset, falls back to the WorldGuard default, like
`/rg flag -r`) → on; RMB - change the **group**
(all/members/owners/nonmembers/nonowners). When a flag is shown without
its own value, the button shows "not set" and a 3rd click removes the
flag.

A flag is shown to a player only with permission for it:
`qqregions.flags.use.<flag>` (via LuckPerms or granted individually to the
player), legacy `qqregions.flags.<flag>`, or a template group
`qqregions.flags.group.<name>` from `config.yml` → `flag-groups`. An
admin/op sees everything. Flags bought in the shop are always visible.

**Search and sorting** (buttons in the top row of the flags menu):

- **"Search flags"** (a book, slot 4) - click, then a query in chat.
  Searches by the English name (`pvp`, `teleport-on-exit`) and by the
  Russian translation from `replace.yml`/`config.yml` (`флаги` →
  `flags-names`), case-insensitive; a space in the query = any number of
  spaces. An empty query or `cancel` clears the filter and returns to the
  menu.
- **"Sort"** (slot 5) - cycles through modes: **A-Z** (by English name) →
  **А-Я** (by translation) → **Z-A** → **Я-А**. The current mode and the
  list of modes are shown in the button's tooltip.

**Flags with a value (input).** Not all flags are simple on/off: string,
set, and numeric flags (`allowed-cmds`, `deny-message`, `spawn`, etc.) have
their value entered by the player. For such flags, **LMB** opens a chat
input - WorldGuard itself parses the value (just like
`/rg flag <flag> <value>`), so set-type flags accept several
comma-separated values (`/gamemode creative, /time set day`), and an
invalid value is rejected with an error. **RMB** still changes the flag's
group, as before.

**Groups (region groups)** work exactly as in WorldGuard: the group is
written to the region separately (`<flag>-group`), the value - next to it
(`<flag>`); if the flag's default group is selected, the group entry is
**removed** (as WG does), so no stray line appears in `regions.yml`. The
default group for `entry`/`exit` is `nonmembers`, for `spawn` - `members`
(also as in WG).

**Distance to a territory/coordinates**

| Placeholder | Value |
|---|---|
| `%qqregions_distance_<territory>_blocks%` | distance in blocks (integer) |
| `%qqregions_distance_<territory>_chunks%` | distance in chunks (integer) |
| `%qqregions_distance_<territory>_auto%` | in chunks if over 16 blocks, otherwise in blocks |
| `%qqregions_distance_<territory>_<player>_auto/blocks/chunks%` | same, but to the given player |
| `%qqregions_distance_<x,y,z[,world]>_auto/blocks/chunks%` | distance to coordinates |
| `%qqregions_nearby_region_count_<radius>%` | number of regions within the radius (blocks) |

Nested placeholders can be used:
`%qqregions_distance_{worldguard_region_name}_AllF1RE_auto%`,
`%qqregions_distance_testregion_{player_name}_blocks%`.

The output format is set right in the placeholder:

| Placeholder | Result |
|---|---|
| `..._auto` | an integer (blocks/chunks) |
| `..._auto_##.##` | a number formatted with `DecimalFormat` (e.g. `12.34`) |
| `..._auto_##.##_&dYou're here` | same + a suffix |
| `..._auto_default_&dYou're here` | an integer (or the suffix if the player is already there) |

Coordinates can come from nested placeholders:
`%qqregions_distance_{player_x},{player_y},{player_z},{player_world}_auto%`
(the plugin's own `{player_x}`/`{player_y}`/`{player_z}`/`{player_world}`
are supported out of the box, as are `{player_name}` and `{region_name}`).

**GPS**

| Placeholder | Value |
|---|---|
| `%qqregions_gps%` | arrow text (`compass.text`); empty if GPS isn't active |
| `%qqregions_gps_active%` | `yes`/`no` - whether GPS is running |
| `%qqregions_gps_time%` | seconds left on a timed GPS (empty without a timer) |
| `%qqregions_gps_distance%` | distance to the GPS target |
| `%qqregions_gps_region%` | the GPS target's name |
| `%qqregions_gps_target_x/y/z%` | the GPS target's coordinates |
| `%qqregions_gps_target_world%` | the GPS target's world |

![Flags menu](https://raw.githubusercontent.com/AllFiRE0/QQRegions/main/docs/screenshots/05.png)

## 6.3 Players menu

Dynamic buttons - owners (DIAMOND) and members (GOLD_INGOT). The
**+ Owner / + Member** buttons, "Remove members / remove owners" filters,
**Add players** (opens the player search menu). Managed by owners and
admins only.

## 6.3a Player search menu

The "Add players" button in the players menu. All players on the server:
online first, then offline, excluding yourself; player-skin heads. Each
head shows the selected add-group, balance (Vault), number of regions
(owner+member) and the player's maximum, and clan (JustTeams). LMB - add
to the selected group (with confirmation), RMB - remove (with
confirmation), Shift+LMB - change the add-group. Sorting via the "Sort"
button (slot 4): A-Z/Z-A/by balance/by region count (asc/desc)/by distance
(farther/closer). The last owner can't be removed. Adding/removing is
confirmed via the playerconfirm.yml menu.

![Players menu](https://raw.githubusercontent.com/AllFiRE0/QQRegions/main/docs/screenshots/06.png)

## 6.4 Market menu

A list of active listings (search, sorting: name → price → default).
Buttons: **Extensions**, **Flags shop**, **My flags**, **Help**. For each
listing:

- **yours** - LMB "auto-renew" (for rentals) / cancel, RMB - cancel;
  your own public rentals additionally get a **listing duration** button
  (`rent dur`);
- **someone else's** - LMB - instantly buy/rent (public) or accept
  (private offer).

![Market menu](https://raw.githubusercontent.com/AllFiRE0/QQRegions/main/docs/screenshots/08.png)

## 6.5 Flags shop

Flags for sale (every flag from the WorldGuard registry - including flags
from any other plugin, e.g. WGEFP - except those in `flags-menu.whitelist`
and `flags-menu.shop-ignore`), with prices from `shop.yml`. A player
**sees and can buy** a flag only with permission for it:
`qqregions.flags.use.<flag>` (individually or via a LuckPerms group) **or**
a template group `qqregions.flags.group.<name>` from `config.yml` →
`flag-groups` - without the permission, the flag isn't in the shop and
can't be bought; after it's granted, it appears. The legacy
`qqregions.flags.<flag>` permission is also accepted. An admin/op sees and
buys everything. Search works by name or by translation.

![Flags shop](https://raw.githubusercontent.com/AllFiRE0/QQRegions/main/docs/screenshots/09.png)

## 6.6 Extensions shop

Buttons are built from `shop.yml` and sorted by the `priority` field
(lower - earlier). **"+area"** packs (increase `max-blocks`, one-time) and
**"+region"** packs (increase the region limit, repeatable or capped by
`max-purchases`), plus custom `custom-items` products - a one-time grant
of permissions/commands after purchase (conditions, `allow-cmds`/
`deny-cmds`, see §7.2).

Every product has **`max-purchases`** (purchase limit; `<=0` = unlimited)
and **`bought-display`**: `HIDE` (default) - a bought, limit-exhausted
product disappears, and the remaining buttons shift forward; `RED_GLASS` -
it's replaced with red glass "&cname" with the lore "&7Already purchased".
The overall switch for flags is `shop.yml` → `flags.bought-display`
(HIDE | RED_GLASS).

Among the default `custom-items`: flag "hacks" (deny creeper explosion,
other explosions, TNT, fire spread, enderman griefing, lava/water flow,
mob spawning - each one charges money and, if the permission has already
been granted (through a LuckPerms rank), refunds it via `allow-cmds`,
otherwise grants the permission via `deny-cmds` - see §7.2 for this
scheme), and **"Teleport to Property"** (`flag-teleport-owners`, 200,000
coins, `max-purchases: 1`, `ENDER_PEARL` icon, bought = red glass): it
grants the `qqregions.flags.use.teleport-owners` permission, which the
owner then enables (allow) themselves on their region in the flags menu
(§6.2), so the "Teleport" button in the info menu (§6.1) works for them
too, not just for admins. For this product, `max-purchases: 1` by itself
already prevents charging twice (the purchase counter is checked BEFORE
the charge), so it doesn't need the charge-then-refund scheme - one
unconditional `commands` block.

![Extensions shop](https://raw.githubusercontent.com/AllFiRE0/QQRegions/main/docs/screenshots/10.png)

## 6.7 My flags

Only flags purchased by the player. Opening it with no purchases replies
with a message (in `lang.yml` → `shop.none-owned`).

![My flags](https://raw.githubusercontent.com/AllFiRE0/QQRegions/main/docs/screenshots/11.png)

## 6.8 Help menu

Static buttons with the plugin's commands, grouped by section (templates
`default` and `compact`).

![Help menu](https://raw.githubusercontent.com/AllFiRE0/QQRegions/main/docs/screenshots/13.png)

---

## 6.9 Additional notes

- Market: `market.teleport-enabled: true` - the "view in person" teleport from listings; set
  `false` to stop listings from acting as free warps. Rent term limits: `market.rent.min-duration-minutes`
  (60) and `market.rent.max-duration-days` (365).
- You can add **yourself** in "Players → Add players" (the search no longer hides the viewer).

---

[🏠 Home](EN-Home) · [◀ Previous: Placeholders](EN-Placeholders) · [Next: Configuration ▶](EN-Configuration) · 🌐 [Русский](RU-Menus)
