[🏠 Home](EN-Home) · [◀ Previous: Configuration](EN-Configuration) · [Next: Diorama integration ▶](EN-Diorama) · 🌐 [Русский](RU-Advanced-Setup)

---

# Advanced setup

## 8.1 Selection permission templates

For each player, the template with the highest `priority` whose
`permission` **or** `placeholder` matches is selected:

```yaml
selection-templates:
  default:
    permission: ""            # empty = don't check
    placeholder: ""           # "%plasma_skill_power%>=60" or "true"/"false"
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

The `placeholder` mechanism lets you grant limits based on any numeric
PAPI placeholder (`>=`, `>`, `<=`, `<`, `==`, or simply `true`/`false`).

## 8.2 Lag protection (guard)

Menu button clicks (and other mechanics) are cancelled if the server is
under load or the player's ping is high - protection against item
"duping" during lag:

```yaml
guard:
  enabled: true
  min-tps: 15.0
  max-ping: 5000
```

## 8.2a Teleport delay (teleport-delay)

Applies to the "Teleport" button in the info menu (§6.1) and to any other
delayed teleport in the plugin. If disabled (`enabled: false`), the
teleport is instant as before; all the settings below have no effect
then.

```yaml
teleport-delay:
  enabled: true
  seconds: 10                # how many seconds to wait before the teleport
  actionbar: '&eTeleporting in &f{seconds} &esec...'
  cancel-message: '&cTeleport cancelled.'
  cancel:
    on-damage: true        # took damage
    on-deal-damage: true   # hit someone
    on-move: true          # moved (a block X/Y/Z change; turning the camera doesn't count)
    on-quit: true          # left the server
    on-death: true         # died
    on-teleport: true      # teleported by something else (a warp, /tp, a plugin, etc.)
```

During the countdown the player sees an updating action bar
(`{seconds}` - how many seconds remain), and if any enabled cancel reason
triggers, they get the `cancel-message` and the teleport doesn't happen.
`/region reload` genuinely cancels every pending teleport (with a
message) rather than silently cutting the countdown off.

## 8.3 Raids (JustTeams)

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
    source: CLAN            # PLAYER - from the thief's balance (Vault), CLAN - from the clan bank
    percent: 10
  display:
    mode: ACTIONBAR         # BOSSBAR | ACTIONBAR | NONE
    text: "&cCapturing {region}: &f{time}&c sec • attackers &f{count}&c/&f{total}"
    thief-text: "&2Thief &f{thief}&2: &f{time}&2 sec"
  notify:
    start:
      message: "&8[&cClan&8] &f{clan} &cis attacking region &f{region}&7!"
      commands: []
```

Notifications support `asConsole!...` and `asPlayer!...` commands with
`{placeholder}` substitution.

## 8.4 Economy

Number formatting is configured in `market.economy`:

```yaml
market:
  economy:
    symbol: "$"
    symbol-position: AFTER     # AFTER = "1000 $", BEFORE = "$ 1000"
    decimal-places: 0
    grouping: true
    group-separator: ","
    decimal-separator: "."
  rent:
    grant: MEMBER              # MEMBER | OWNER
    charge: PERIOD             # ONCE | PERIOD (periodic charge)
    period-minutes: 1440
  list-duration-minutes: 10080 # public rental listing lifetime (7 days by default)
  auto-rent: true              # auto-renewal with auto-extension after the rental ends
  multiowner: single           # single - whole amount to the initiator; split - split evenly among all owners
  commission:
    enable: false              # server commission on sales/rentals
    rate: 0.01                 # share of the amount (0.01 = 1%, 0.05 = 5%). Deducted from the recipient
  offer-timeout-minutes: 60    # private offer lifetime (0 = unlimited)
  offer-timeout-action: RELIST # what to do when it expires: RELIST - list publicly; CANCEL - withdraw from the market
  market-holo:
    enabled: true              # ONE listing-sign hologram near the region's perimeter for the duration of the listing
    view-distance: 24          # radius (X/Z) within which the hologram guides the player along the border
    y-offset: 1.5              # offset relative to the PLAYER's Y level (0 - exactly at the player's Y, 1.5 ≈ face height)
    scale: 1.0                 # text size multiplier
    line-width: 200            # max line length in blocks
```

---

## 8.5 Selection-session protection (`interactive.damage`)

While a player is in an interactive selection session their real inventory is stored, so
damage and teleports are handled explicitly. Old keys (`protect-from-damage`,
`cancel-session`) still work.

| Key | Effect |
|---|---|
| `cancel-causes` | Bukkit `DamageCause` list that **ends** the session. Empty = any cause. |
| `block-causes` | Causes that are **not applied** to a player in a session (`FALL`, `LAVA`, `FIRE`, `DROWNING`, `CACTUS`, `HOT_FLOOR`, `STARVATION`, `VOID`, ...). |
| `block-mob-damage` / `block-player-damage` | Incoming damage from mobs / players (projectiles included). Missing key = `protect-from-damage`. |
| `block-deal-player-damage` / `block-deal-mob-damage` | The player in a session cannot hurt players / mobs. |
| `mobs-ignore-player`, `mobs-ignore-radius` | Mobs stop targeting the player (re-checked once a second; targets are not "frozen" after the session). |
| `cancel-on-teleport` | A teleport ends the session **before** moving the player (inventory restored). The plugin's own delayed teleports are ignored. |
| `block-teleport` | Forbids ender pearls and chorus fruit during a session. Portals, `/spawn`, `/home`, plugin teleports are not blocked - use `interactive.blocked-commands` for commands. |

A session also ends on region creation, `/region select cancel`, repeated `/region select`,
death, kick, quit, world change, a disabled world, damage from `cancel-causes` and teleport.
Ending a session returns inventory/armor/off-hand and clears highlights and the WorldEdit selection.

New message key: `select.teleport-blocked`.

## 8.6 Automatic flags on creation (`region-flags-on-create`)

```yaml
region-flags-on-create:
  enabled: true
  flags:                       # flag:value[:group]
    - "creeper-explosion:deny"
    - "tnt:deny"
    - "other-explosion:deny"
    - "monsters-spawning:deny"
    - "territory-visible:allow:members"
```

Applied in one save when a region is created. Group: `all|members|owners|nonmembers|nonowners`.
Only state/boolean flags are supported; unknown names are skipped (a warning with `debug: true`).

## 8.7 `monsters-spawning` flag

A QQRegions flag (StateFlag, default `allow`, permission `qqregions.flags.use.monsters-spawning`).
`monsters-spawning-control` in `config.yml`:

| Key | Default | Meaning |
|---|---|---|
| `include-monsters` | `true` | apply to regular `Monster` entities |
| `deny-reasons` | `[NATURAL]` | `SpawnReason`s blocked when the flag is `deny` |
| `allow-reasons` | spawner, trial spawner, spawn egg, dispenser egg, command | never blocked |
| `extra-entity-types` | `[]` | extra `EntityType` names (e.g. `PHANTOM`) blocked by this flag |

## 8.8 Raids - clan currency, thief bar, timers

- `raid.clan-currency` (symbol and number format): with `raid.economy.source: CLAN` the clan's
  own currency is used for every raid/clan amount (including `{raid-balance}` /
  `{raid-balance-symbol}` in the info menu). With `source: PLAYER` the thief's Vault balance is used.
  Market and rent always use Vault.
- `raid.display.thief-bar` (`enabled`, `color`, `style`, `text`): a personal boss bar only for
  the thief, independent of `display.mode` (works with `ACTIONBAR` too); the bar drains from 1 to 0 over
  `thief-time`. Placeholders `{thief}`, `{time}`.
- `raid.notify.thief-end`: a **private** message/actions for the thief when the timer ends
  (`message` goes only to the thief; `commands` run as the thief).
- `raid.notify.thief` context also has `{cost}`, `{cost-symbol}`, `{currency}` (amount charged).
- `time-format.units: TWO | ONE` (global): compact timers everywhere (months→days→hours→minutes→seconds;
  two largest non-zero units or only the largest). Unit names come from `lang.yml` (`menu.time-*`).
  `{time}` in raid texts is now text, not a number - remove the old "sec" suffix from
  `display.text` / `thief-text` when upgrading (otherwise "5 min sec").
- Default `thief-time` is 300 s. The `%qqregions_raid_time%` family still returns plain seconds.

## 8.9 Menus: your own open commands

Any `menus/*.yml` may declare `open-commands: [ myshop, ts ]`; `/myshop` and `/ts` then open that
menu. Registered on `/region reload`. See `menus/MENU_EDITOR.md`.

---

[🏠 Home](EN-Home) · [◀ Previous: Configuration](EN-Configuration) · [Next: Diorama integration ▶](EN-Diorama) · 🌐 [Русский](RU-Advanced-Setup)
