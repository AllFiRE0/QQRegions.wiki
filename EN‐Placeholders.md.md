[🏠 Home](EN-Home) · [◀ Previous: Permissions](EN-Permissions) · [Next: Menus ▶](EN-Menus) · 🌐 [Русский](RU-Placeholders)

---

# Placeholders

The plugin supports two kinds of placeholders:

1. **Internal** - `{name}` - substituted by the plugin in `lang.yml`,
   `menus/*.yml`, `config.yml` texts and raid notifications.
2. **External PAPI** - `%qqregions_*%` - from QQRegions' own expansion, as
   well as any public ones (e.g. `%vault_eco_balance%`).

## 5.1 Common to menus

`{region}` `{world}` `{player}` `{role}` `{page}` `{pages}`

## 5.2 By context

| Context | Placeholders |
|---|---|
| Info menu | `{owners}` `{members}` `{type}` `{area}` `{volume}` `{priority}` `{status}` `{my-regions}` `{max-regions}` `{max-blocks}` |
| Flags menu | `{flag}` `{flag-name}` `{flag-value}` `{flag-value-label}` `{flag-raw}` `{group}` `{group-label}` `{groups-list}` `{flag-group}` `{flag-group-label}` `{flag-with-group}` `{next-state}` |
| Players menu | `{player}` `{role}` `{role-ru}` `{player-id}` |
| Player search | `{ps-group}` `{ps-balance}` `{ps-balance-symbol}` `{ps-regions}` `{ps-max}` `{ps-clan}` `{ps-sort-list}` |
| Confirmation (playerconfirm) | `{pc-player}` `{pc-role}` `{pc-action}` `{pc-balance}` `{pc-balance-symbol}` `{pc-clan}` `{pc-regions}` `{pc-reg-owner}` `{pc-reg-member}` `{pc-max}` |
| Territory picker | `{rp-world}` `{rp-type}` `{rp-people}` `{rp-area}` `{rp-dist}` `{rp-sort-list}` |
| Market menu | `{market-type}` `{market-region}` `{market-world}` `{market-price}` `{market-price-symbol}` `{market-who}` `{market-owner}` `{market-status}` |
| Market hologram (market-holo) | `{owner}` (seller/owner nick) `{price}` `{price-symbol}` `{nick}` `{time}` `{region}` |
| Flags shop | `{flag-name}` `{flag}` `{price}` `{price-symbol}` |
| Extensions shop | `{pack-name}` `{name}` `{pack-amount}` `{price}` `{price-symbol}` |
| Info menu (raid button) | `{raid-clan}` `{raid-balance}` `{raid-balance-symbol}` `{raid-online}` `{raid-total}` `{raid-in-region}` `{raid-needed}` |
| Selection boss bar | `{current}` `{max}` `{percent}` `{player}` `{value-color}` |
| Extra info action bar | `{height-top}` `{height-bottom}` `{conflict}` `{conflict-regions}` `{conflict-count}` `{current}` `{max}` `{percent}` `{player}` |
| Raid (bars/notifications) | `{region}` `{world}` `{clan}` `{count}` `{total}` `{thief}` `{time}` `{percent}` `{player}` |

> All money placeholders (`{price}`, `{market-price}`, `{raid-balance}`,
> `{ps-balance}`, `{pc-balance}`) return **a number only** (formatted per
> `market.economy`). Add the currency symbol separately - each one has a
> `-symbol` sibling: `{price} {price-symbol}`, etc. If `-symbol` is absent
> from the template, the number is shown without a symbol.

## 5.3 External PAPI placeholders `%qqregions_*%`

The expansion registers itself automatically if PlaceholderAPI is
installed. It can be fully disabled via `placeholders.enabled` in
`config.yml`; list separators (`owners-separator`, `members-separator`,
`owned-separator`, `membered-separator`) are in the same `placeholders`
section. Also there: `placeholders.parse-nested` (expand nested PAPI
placeholders `{...}`/`%...%` inside arguments, `true` by default) and
`placeholders.viewing-permission` (the permission for
`%qqregions_region_viewing%`, default `qqregions.region.view`).

**Selection**

| Placeholder | Value |
|---|---|
| `%qqregions_selection_active%` | `yes`/`no` - whether a selection exists |
| `%qqregions_selection_blocks%` | blocks in the selection |
| `%qqregions_selection_max_blocks%` | the template limit (or ∞ with bypass) |
| `%qqregions_selection_min_blocks%` | the minimum size |
| `%qqregions_selection_chunks%` | the template's chunk limit |
| `%qqregions_selection_percent%` | percent of the limit (0-100) |
| `%qqregions_selection_over_limit%` | `yes`/`no` |
| `%qqregions_selection_below_min%` | `yes`/`no` |
| `%qqregions_selection_conflict%` | `yes`/`no` - overlaps another player's regions |
| `%qqregions_selection_conflict_count%` | number of other players' regions |
| `%qqregions_selection_conflict_regions%` | their ids, comma-separated |
| `%qqregions_selection_height_top%` | blocks to the upper border |
| `%qqregions_selection_height_bottom%` | blocks to the lower border |
| `%qqregions_selection_pos1_x/y/z%` | coordinates of the first point (as set) |
| `%qqregions_selection_pos2_x/y/z%` | coordinates of the second point |
| `%qqregions_selection_size%` | alias of `selection_blocks` - blocks in the selection |
| `%qqregions_selection_pos1%` / `%qqregions_selection_pos2%` | the whole point: `100, 64, 200` |
| `%qqregions_selection_pos1_x,y,z%` | the point in its own format: comma |
| `%qqregions_selection_pos1_x;y;z%` | same - semicolon |
| `%qqregions_selection_pos1_x.y.z%` | same - dot |
| `%qqregions_selection_pos1_x y z%` | same - space |
| `%qqregions_selection_pos2_x,y,z%` | the second point in any of the formats above |
| `%qqregions_selection_pos2_<region>_x,y,z%` | region corners: `pos1` - the minimum one, `pos2` - the maximum one |

**Region context**

Any "regional" placeholder can be targeted at a specific territory:
`%qqregions_region_<context>_<field>%`, where the context is
`world:territory` (`world:spawn`), just a name (`spawn` - the player's
world) or a nested placeholder (`{worldguard_region_name}`). Nested
placeholders are expanded if `placeholders.parse-nested` is enabled in
`config.yml`.

| Placeholder | Value |
|---|---|
| `%qqregions_region_<region>_flags%` | all of the region's flags: `flag:value, ...` |
| `%qqregions_region_<region>_flag_<number>%` | the Nth flag alphabetically: `pvp:deny` |
| `%qqregions_region_<region>_flags_<number>%` | same (alias) |
| `%qqregions_region_<region>_flag_name_<number>%` | only the name of the Nth flag |
| `%qqregions_region_<region>_flag_value_<number>%` | only the value of the Nth flag |
| `%qqregions_region_<region>_flag_count%` | how many flags are set |
| `%qqregions_region_<region>_flag_<number>_r:pvp,build-allow%` | the Nth flag from the list, **excluding** the listed ones (comma-separated) |
| `%qqregions_region_<region>_flags_r:pvp,build-allow%` | the whole flag list excluding the listed ones |
| `%qqregions_region_<region>_owners%` | the region's owners |
| `%qqregions_region_<region>_owner_<number>%` | the Nth owner |
| `%qqregions_region_<region>_owners_count%` | number of owners |
| `%qqregions_region_<region>_members%` | the region's members |
| `%qqregions_region_<region>_member_<number>%` | the Nth member |
| `%qqregions_region_<region>_members_count%` | number of members |
| `%qqregions_region_<region>_size%` | region volume in blocks |
| `%qqregions_region_<region>_role%` | the player's role in this region: `OWNER`/`MEMBER`/`NONE` |
| `%qqregions_region_<region>_owner_is%` | `yes`/`no` - the player is an owner of this region |
| `%qqregions_region_<region>_owner_is_<nick>%` | `yes`/`no` - the given player is an owner |
| `%qqregions_region_<region>_member_is%` | `yes`/`no` - the player is a member of this region |
| `%qqregions_region_<region>_member_is_<nick>%` | `yes`/`no` - the given player is a member |
| `%qqregions_region_<region>_has_player%` | `yes`/`no` - the player is standing inside the region |
| `%qqregions_region_<region>_has_player_<nick>%` | `yes`/`no` - the given player is inside the region |
| `%qqregions_region_<region>_role_<nick>%` | the given player's role in the region |
| `%qqregions_region_<region>_players_count%` | how many players are online inside the region |
| `%qqregions_region_<region>_players%` | names of players online inside the region |
| `%qqregions_region_<region>_expelled%` | who was last expelled from the region |
| `%qqregions_region_<region>_name%` / `_world%` | the region's id and world |
| `%qqregions_region_<region>_for_sale%` / `_for_rent%` | `yes`/`no` - is for sale/rent |
| `%qqregions_region_<region>_price%` | the active offer's price |

Examples for DeluxeMenus/MythicMobs/CMI:

```
%qqregions_region_{worldguard_region_name}_flags%
%qqregions_region_spawn_flag_1_r:pvp,build-allow%
%qqregions_region_world:spawn_has_player_AllF1RE%
%qqregions_selection_pos2_{region_name}_x,y,z%
```

**Regions and economy**

| Placeholder | Value |
|---|---|
| `%qqregions_region_current%` | id of the region the player is standing in |
| `%qqregions_region_flags%` | flags set on the region: `flag:value, ...` |
| `%qqregions_region_flag_<flag>%` | the value of a specific flag (empty if not set) |
| `%qqregions_region_flag_<number>%` | the Nth flag of the current region: `pvp:deny` |
| `%qqregions_region_flags_<number>%` | same (alias) |
| `%qqregions_region_owners%` | names of the current region's owners |
| `%qqregions_region_members%` | names of members (excluding owners) of the current region |
| `%qqregions_region_owner_is%` | `yes`/`no` - the player owns the current region |
| `%qqregions_region_member_is%` | `yes`/`no` - the player is a member (owners count too) of the current region |
| `%qqregions_region_role%` | role in the current region: `OWNER` / `MEMBER` / `NONE` |
| `%qqregions_region_size%` | the current region's volume in blocks |
| `%qqregions_region_viewing%` | `yes`/`no` - whether the player has view permission (`placeholders.viewing-permission`) |
| `%qqregions_region_expelled%` | who was last expelled from the current region |
| `%qqregions_region_players_count%` | how many players are online inside the current region |
| `%qqregions_region_owners_count%` / `%qqregions_region_members_count%` | number of owners / members |
| `%qqregions_region_owned%` | regions where the player is an owner (alias `player_owned_regions`) |
| `%qqregions_region_owned_<number>%` | the Nth such region |
| `%qqregions_region_membed%` / `%qqregions_region_membered%` | regions where the player is a member (alias `player_membered_regions`) |
| `%qqregions_region_membed_<number>%` / `%qqregions_region_membered_<number>%` | the Nth such region |
| `%qqregions_region_price_<world:region>%` | the active offer's price (`0` if none); number only, no currency symbol |
| `%qqregions_region_for_sale_<world:region>%` | `yes`/`no` - is for sale |
| `%qqregions_region_for_rent_<world:region>%` | `yes`/`no` - is for rent |
| `%qqregions_region_owner_<world:region>%` | the region's owner |
| `%qqregions_region_rent_time_<world:region>%` | the region's rental term |
| `%qqregions_player_owned_regions%` | regions where the player is an owner (an admin - all of them), comma-separated |
| `%qqregions_player_owned_count%` | their count |
| `%qqregions_player_owned_regions_<number>%` | the Nth such region |
| `%qqregions_player_membered_regions%` | regions where the player is a member (not an owner), comma-separated |
| `%qqregions_player_membered_count%` | their count |
| `%qqregions_player_membered_regions_<number>%` | the Nth such region |
| `%qqregions_eco_balance%` | formatted balance - **a number only** (no currency symbol) |
| `%qqregions_eco_balance_symbol%` | the currency symbol from `market.economy.symbol` (empty if it's disabled) |
| `%qqregions_eco_balance_raw%` | the "raw" balance |
| `%qqregions_eco_has_<amount>%` | `yes`/`no` - whether the player has enough funds |
| `%qqregions_market_listings%` | number of active listings |

**Nearby regions**

Horizontal (2D) distance from the player's point to the region's border;
0 if the player is standing inside. Regions from
`restrictions.banned-regions` are not counted in the lists and totals.

| Placeholder | Value |
|---|---|
| `%qqregions_nearby_region%` | id of the nearest region (empty if none) |
| `%qqregions_nearby_region_distance%` | distance to the nearest region, in blocks |
| `%qqregions_nearby_region_count%` | number of regions within a 100-block radius |
| `%qqregions_nearby_region_count_<radius>%` | same, with an explicit radius |

**Raids**

| Placeholder | Value |
|---|---|
| `%qqregions_raid_active%` | `yes`/`no` - whether a raid is in progress |
| `%qqregions_raid_state%` | `idle` / `capturing` / `thief` / `cooldown` |
| `%qqregions_raid_region%` / `%qqregions_raid_world%` | the raid's region and world |
| `%qqregions_raid_clan%` / `%qqregions_raid_thief%` | the clan and the "thief" |
| `%qqregions_raid_count%` / `%qqregions_raid_players%` / `%qqregions_raid_total%` | number of attackers |
| `%qqregions_raid_remaining%` / `%qqregions_raid_time%` | seconds left in the phase |
| `%qqregions_raid_cooldown%` | the region's cooldown in seconds |

> Any third-party `%…%` can be written into menu texts - they're resolved
> for the specific player (an example with each player's balance is in
> `menus/players.yml`). In an owner's menu, the owner player's buttons are
> resolved against that specific player, not the one who opened the menu.

---

---

[🏠 Home](EN-Home) · [◀ Previous: Permissions](EN-Permissions) · [Next: Menus ▶](EN-Menus) · 🌐 [Русский](RU-Placeholders)
