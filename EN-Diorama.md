[🏠 Home](EN-Home) · [◀ Previous: Advanced setup](EN-Advanced-Setup) · [Next: FAQ ▶](EN-FAQ) · 🌐 [Русский](RU-Diorama)

---

# Diorama map integration

QQRegions can show regions on the map of players who have the **Diorama** mod
(Fabric / NeoForge / Forge, Diorama 0.14+). It is built into the plugin: no bridge
plugin and no DioramaBridge dependency. It talks to the client directly over the
`diorama:share` plugin channel, namespace `qqregions`.

Without Diorama clients the module sends nothing. `diorama.enabled: false` disables it
completely; `/region reload` applies the change (overlays are removed, the channel is released).

## What is drawn

| Item | Details |
|---|---|
| Region overlays | Rectangles for cuboid regions, polygons for polygonal ones (up to 256 corners; more complex shapes fall back to the bounding rectangle). `global`, non-physical and banned regions are skipped. Up to 256 overlays per player. |
| Visibility rule | Same as `/region visible`: flag `territory-visible: allow` **and** its region group (`all/owners/members/nonmembers/nonowners`). |
| Colours | By the viewer's role: `owner` / `member` / `foreign` (configurable). |
| Hover label | One line, built **per player** at send time (so PAPI and role fields are correct for every viewer). |
| Manual highlight | The info-menu button and `/region visible` also show the region on the player's own map for `highlight.region-hide-seconds`, ignoring the flag group. Visible only to that player. |
| GPS target | The active QQRegions GPS target is drawn as a separate map marker. |
| Radar | Optional NPC filter (see below). Real players are always kept visible. |

## Configuration (`config.yml` → `diorama`)

```yaml
diorama:
  enabled: true
  refresh-seconds: 3        # minimum interval between updates per player
  max-regions: 256
  show-labels: true
  label-format: '%region% | %owners_short% | %members_short% | %size% | %pvp%'
  label-values:             # empty, separator, pvp-on, pvp-off, pvp-inherit, short-names
    short-names: 2
  worlds: []                # world filter
  colors:
    owner:   { fill: ..., fill-alpha: ..., outline: ..., outline-alpha: ..., priority: ... }
    member:  { ... }
    foreign: { ... }
  region-filter:
    enabled: true
    type: blacklist         # blacklist = hide listed | whitelist = show only listed
    regions: [global, spawn, jail, pvp, ...]   # IDs, case-insensitive
  npc-filter:
    enabled: true
    type: whitelist         # whitelist = only listed NPCs | blacklist = hide listed
    names: []               # empty whitelist = hide ALL NPCs
  highlight:
    shape: terrain          # terrain | markers
    # markers: spacing, y (auto|number), icon, color (auto|#RRGGBB), max (256), keep-fill
  gps-marker:
    enabled: true           # icon, color, text
```

(Exact defaults are in the `config.yml` shipped in the jar.)

## Label fields

One line, **64 characters max** (a Diorama protocol limit - no line breaks or colours).
Anything left in `%...%` after QQRegions' own fields is passed to PlaceholderAPI.

`%region% %world% %owners% %members% %owners_short% %members_short% %owner_count%
%member_count% %width% %length% %height% %size% %area% %volume% %pvp% %priority%
%type% %player% %uuid%`

- `%size%` - width x length in blocks (point 1 to point 2);
- `%area%` - horizontal area (polygons: shoelace formula);
- `%volume%` - total blocks inside the region (WorldGuard volume);
- `%pvp%` - the region's PvP flag (texts from `label-values`);
- `*_short` - first N names plus "+N" (`label-values.short-names`, default 2).

## Straight borders (`highlight.shape`)

- `terrain` - fill and outline follow the ground; because of the map's tilted camera
  the edges can look rounded.
- `markers` - a straight dotted line of point markers at one height (4 lines for a cuboid,
  the vertices for a polygon). Limited to 256 markers per player; if there are more, the
  step grows automatically.

## NPC filter

Builds a Diorama radar rule (`kind 13`, "only listed") from all **real online players**
plus the allowed names, so Citizens NPCs / fake players disappear from the map and radar.
The first time it runs, the plugin logs the NPCs it found - handy for copying names into
`names`. A packet-only NPC cannot be whitelisted (its UUID is unknown to the server).
Names are matched ignoring case and colour codes (`&`, `§`, hex).

## Known limits (need a Diorama client change, not QQRegions)

Multi-line / coloured labels, flat region outlines and fill, clickable buttons
("Teleport to region") and server-driven windows are not possible with the current protocol.
See `DIORAMA-FEATURE-REQUEST.md` for the upstream request. The server-side teleport check
(owner + bought and enabled `teleport-owners` flag) is already in place.

---

[🏠 Home](EN-Home) · [◀ Previous: Advanced setup](EN-Advanced-Setup) · [Next: FAQ ▶](EN-FAQ) · 🌐 [Русский](RU-Diorama)
