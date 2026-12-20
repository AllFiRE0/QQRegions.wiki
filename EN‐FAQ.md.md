[🏠 Home](EN-Home) · [◀ Previous: Diorama integration](EN-Diorama) · 🌐 [Русский](RU-FAQ)

---

# FAQ

**The menu doesn't open / the command replies "menu not configured".**
Check the files in `menus/` and run `/region reload`. Individual menus can
be disabled by removing their `dynamic-*` / `purchased-*` sections - the
plugin will then offer a fallback.

**The market doesn't work.**
`market.enabled: true` + Vault installed + an economy plugin. Without
Vault the commands reply "economy (Vault) unavailable".

**The flags shop is empty.**
Flags are only sold if they are **not** in `flags-menu.whitelist` (those
are free) and not in `flags-menu.shop-ignore`. An empty `whitelist` means
"all flags are for sale".

**A purchased flag isn't visible in the menu.**
If you're the region's owner, the flag will appear without needing the
permission. For outsiders, a purchased flag doesn't grant rights to other
players' regions.

**I don't see the selection points.**
Check `particles.enabled: true` (or `interactive.view-mode: BLOCKS`) and
whether the world is disabled in `restrictions.disabled-worlds`.

**Highlighting doesn't trigger from the flag.**
The `territory-visible` flag must be `allow`, and it won't trigger more
often than `highlight.cooldown-seconds`. With `territory-visible: false`
the flag is registered, but entering doesn't highlight (the
`/region visible` command still works). A player's own regions within
`auto-show-radius` also only light up with the `allow` flag - without the
flag they don't light up either nearby or when entering a neighboring
region that has the flag. The outline fades by itself after
`highlight.region-hide-seconds` (independent of selection timeouts).

**The raid doesn't start.**
Check JustTeams (all attackers need a clan), `min-attackers`,
`online-percent`, the blacklist, and whether the owners are offline (if
`owners-offline-required: true`).

---

---

[🏠 Home](EN-Home) · [◀ Previous: Diorama integration](EN-Diorama) · 🌐 [Русский](RU-FAQ)
