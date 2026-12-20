[🏠 Home](EN-Home) · [◀ Previous: Commands](EN-Commands) · [Next: Placeholders ▶](EN-Placeholders) · 🌐 [Русский](RU-Permissions)

---

# Permissions

Basic permissions are granted to everyone automatically; service and
`bypass` ones - to operators only.

| Permission | Default | Description |
|---|---|---|
| `qqregions.use` | `true` | Basic access to commands |
| `qqregions.create` | `true` | Creating regions |
| `qqregions.delete` | `true` | Deleting regions |
| `qqregions.select` | `true` | Selection |
| `qqregions.info` | `true` | Region information |
| `qqregions.manage` | `true` | Managing members/owners |
| `qqregions.flags` | `true` | Flags menu |
| `qqregions.visible` | `true` | Border highlighting |
| `qqregions.market` | `true` | Market (sell/rent/buy/tenant/market) |
| `qqregions.raid` | `true` | Clan raids (JustTeams) |
| `qqregions.reload` | `op` | Reloading configs |
| `qqregions.admin` | `op` | Full access, including other players' regions |
| `qqregions.bypass.selection-limits` | `op` | Ignore template `max-blocks`/`min-blocks` |
| `qqregions.bypass.disabled-worlds` | `op` | Works in worlds from `disabled-worlds` |
| `qqregions.bypass.banned-regions` | `op` | Works with `banned-regions` |
| `qqregions.region.view` | `op` | Permission to view regions (checked by `%qqregions_region_viewing%`; the node changes in `placeholders.viewing-permission`) |
| `qqregions.gps` | `true` | GPS to a territory (`/region gps`) |
| `qqregions.gps.other` | `op` | GPS for another player (`/region gps <region> <player>`) |

`qqregions.admin` includes: `reload`, `create`, `delete`, `select`,
`info`, `manage`, `flags`, `visible`, `market`, `raid`.

Additionally, the flags menu uses a dynamic permission
**`qqregions.flags.use.<flag>`** (e.g. `qqregions.flags.use.pvp`): it
shows the flag in the flags menu **and in the flags shop** and allows
changing/buying it. The `qqregions.admin` permission sees/changes/buys
everything. The simple approach - grant the `qqregions.flags.use.*`
privilege (e.g. to a LuckPerms player group): the player then gets access
to all flags. The legacy `qqregions.flags.<flag>` permission is also
accepted (for compatibility).

An example of such a paid flag is **`teleport-owners`** (shop, §6.6):
purchasing it grants the `qqregions.flags.use.teleport-owners` permission
automatically, but the flag itself on the region stays `deny` until the
owner manually turns it on (allow) in the flags menu (§6.2) - without
that, the "Teleport" button in the info menu (§6.1) won't let a regular
owner teleport.

**Template groups (`config.yml` → `flag-groups`)** - granting flags in a
"bundle": a player with the `qqregions.flags.group.<name>` permission
automatically gets all the flags listed in that group (see/change/buy).
Multiple groups are combined; `["*"]` in the list = all flags. Works
alongside individual `qqregions.flags.use.<flag>` grants.

> Example with groups: give the "newcomers" group `qqregions.flags.group.newbie`
> (configured as `pvp`, `build`), and the "veterans" group
> `qqregions.flags.group.veteran` (a wider list) - newcomers will only see
> their own set in the shop and flags menu, veterans - theirs; a shared
> permission can be added individually via `qqregions.flags.use.<flag>`.

> Note: the `bypass.*` and `admin` pairs are handy to grant to specific
> LuckPerms groups (see the templates section).

---

Additional GPS permission: `qqregions.gps.regions` - GPS to other players' territories (tab-completion and command). Banned regions are never suggested.

---

[🏠 Home](EN-Home) · [◀ Previous: Commands](EN-Commands) · [Next: Placeholders ▶](EN-Placeholders) · 🌐 [Русский](RU-Permissions)
