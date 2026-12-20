[🏠 Home](EN-Home) · [◀ Previous: Installation](EN-Installation) · [Next: Commands ▶](EN-Commands) · 🌐 [Русский](RU-Quick-Start)

---

# Quick start

## Step 1. Selection

```text
/region select
```

The player is given hotbar buttons: **"Create region"**, **"Points (LMB=1,
RMB=2)"**, **"Axe (//pos1|2)"**, **"Select area"**, **"Cancel"**.
Button slots are configured in `config.yml`
(`interactive.buttons.<id>.slot`; `slot: -1` hides a button). The session
saves the player's inventory and restores it on exit.

![Interactive selection](https://raw.githubusercontent.com/AllFiRE0/QQRegions/main/docs/screenshots/02.png)

- **LMB / RMB** with the button item in hand - run the button's action
  (both in the air and on a block);
- **"Points" button** - quickly set both points via the crosshair (up to
  1000 blocks, `interactive.select-point-max-distance`), otherwise at the
  player's position; **LMB - point 1, RMB - point 2** (like `//hpos1|2`);
- **"Axe" button** - set a point on the block clicked (a block adjacent to
  the player); **LMB - point 1, RMB - point 2** (like `//pos1|2`);
- **LMB / RMB** with an empty hand - switch the active point (1 or 2);
- **mouse wheel or keys 4/6** - move the point (in select mode the selected
  slot is always held at the center - `interactive.select-center-slot`, so
  hotbar key switching works just like the wheel);
- **Shift + wheel** - movement at ×`wheel-shift-speed`;
- **Shift + LMB** - confirm the selection.

During the session, commands from `interactive.blocked-commands` are
blocked (by default `ah`, `sell`, `shop`, `baltop`) - protection against
"throwing out" the buttons via an auction/shop.

Names and descriptions of buttons, panels and any items support
**MiniMessage**: gradients (`<gradient:#55ffff:#ff55ff>`), `<rainbow>`,
`<color:#RRGGBB>`; a bare `#RRGGBB` directly in text is also colored.

## Step 2. Creating a region

```text
/region create <name>
```

After confirming the selection, the plugin will ask for a name in chat
(`cancel` - cancel, the selection is kept). The name is validated:

- against `region-name.regex` (default `[A-Za-zА-Яа-я0-9_-]{3,32}`);
- against banned regions from `restrictions.banned-regions`;
- against the `regions.max-regions` limit + purchased "+region" packs.

![Entering a region name](https://raw.githubusercontent.com/AllFiRE0/QQRegions/main/docs/screenshots/04.png)

## Selecting via WorldEdit/FAWE (for admins)

An admin with `qqregions.admin` (or `qqregions.bypass.external-tools`)
permission can select an area with a regular WorldEdit/FAWE axe - and
QQRegions picks up that selection:

- **points** - the first axe click = point 1, the second = point 2 (exactly
  like the "Points" LMB/RMB button in `/region select`);
- **highlighting** - the area outline and markers for both points are drawn
  immediately, just like with `/region select pos1|pos2`;
- **commands** `//pos1`, `//pos2`, `//hpos1`, `//hpos2`, `//chunk`,
  `//expand`, `//contract`, `//outset`, `//inset`, `//shift` - after each of
  these the selection and highlight in QQRegions are updated;
- **`/region create <name>`** - creates a region from the WorldEdit/FAWE
  selection, no separate `/wg rg claim` command needed.

Synchronization is instant: an axe click or a command is processed on the
next tick. Additionally, once every `compat.worldedit.import-interval-ticks`
ticks (default 20 = one second), the plugin re-checks the selection, in
case it changed outside of events.

Regular players (without bypass) cannot use WE commands: they are
intercepted and get a "Try `/rg select …`" hint.

**What exactly gets intercepted** is configured in `config.yml`, section
`compat.worldedit`:

| Key | What it does |
|---|---|
| `override-commands` | `false` - intercept nothing |
| `command-overrides` | your own list of commands (`//wand`, `//w`, `/wand`, …); write them with any number of slashes - `//expand`, `/expand` and `expand` are equivalent |
| `built-in-overrides` | `true` (default) - additionally intercept the built-in WE/FAWE list: `//expand`, `//contract`, `//outset`, `//inset`, `//shift`, `//chunk`, `//pos1`, `//pos2`, `//hpos1`, `//hpos2`, `//sel`, `//deselect`, `//gsel`, `//set`, `//replace`, `//walls`, `//outline`, `//smooth`, `//move`, `//stack`, `//regen`, `//undo`, `//redo`, `//copy`, `//cut`, `//paste`, `//rotate`, `//flip`; `false` - intercept **only** your own list |

Admins (`qqregions.admin`, `qqregions.bypass.external-tools`) run these
commands as usual - interception doesn't touch them.

## Step 3. Flags and members

```text
/region flags <region>     - flags menu (LMB - on/off/default, RMB - group)
/region add <nick> <region> - grant a member
/region add owner <nick> <region>
```

A flag is shown to a player only with the `qqregions.flags.use.<flag>`
permission (an admin sees everything; the legacy `qqregions.flags.<flag>`
permission is also accepted). A flag bought in the shop is shown to the
owner without needing the permission.

## Step 4. Border highlighting

```text
/region visible <region> [particles|blocks|territory]
/region visible off        - hide all highlights
```

Highlighting can be bound to a region through the `territory-visible` flag
(in the flags menu): when a player enters the region the borders light up
by themselves and fade after `highlight.region-hide-seconds`. The region
timeout is independent from selections (`interactive.view-hide-after`).
A player's own regions (owner/member) within `highlight.auto-show-radius`
are highlighted the same way - **only** with the `territory-visible: allow`
flag.

![Region border highlighting](https://raw.githubusercontent.com/AllFiRE0/QQRegions/main/docs/screenshots/07.png)

## Step 5. Market and shop

```text
/region market                - market menu
/region market flags          - flags shop
/region market blocks         - extensions (area, "+region")
/region sell <amount> [region] - list a region for sale (public listing)
/region rent <amount> <time> [region] - list for rent (public listing)
/region buy [region]          - buy a region from a public listing
/region tenant [region]       - rent from a public listing
```

---

---

[🏠 Home](EN-Home) · [◀ Previous: Installation](EN-Installation) · [Next: Commands ▶](EN-Commands) · 🌐 [Русский](RU-Quick-Start)
