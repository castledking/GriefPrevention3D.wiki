# Metrics

GriefPrevention3D reports anonymous usage statistics to two services:

- **[bStats](https://bstats.org)** on Spigot, Paper, Purpur and Folia (all Java versions).
- **[FastStats](https://faststats.dev)** on every loader — Bukkit-family (Java 17 or newer only),
  Fabric, Quilt and NeoForge — into one project page broken down by platform.

No player names, claim data, or other personal information is sent by either service. Settings are
read on the server thread at startup and on `/gpreload` (and when visualization glow is toggled),
so values can lag a config edit until the next reload or restart.

## bStats

The [Bukkit project](https://bstats.org/plugin/bukkit/GriefPrevention3D/36062) uses plugin ID
`36062`. To opt out, set `enabled: false` in `plugins/bStats/config.yml` and restart. That turns off bStats for every plugin on the server.

bStats supplies server and player totals, plugin and Minecraft versions, system architecture, core
count, online mode, and Java and operating-system breakdowns. These use the site's built-in charts,
including Java and OS drilldowns where available. Any server location chart uses bStats' own
aggregation.

The custom charts below use **Simple pie**. The bStats project editor matches each chart ID to
the same ID in the plugin. Settings charts show server configuration, and claim mode charts show
whether each mode is configured for at least one world.

## FastStats

The [FastStats project](https://faststats.dev/project/griefprevention3d) receives data from all
loaders under one token:

- **Bukkit-family:** only on Java 17 or newer (the SDK is compiled for Java 17; older runtimes
  report to bStats only). Config and opt-outs live in `plugins/faststats/config.properties`:
  `enabled=false` turns FastStats off for every project using it, `submitMetrics=false` stops
  metrics only, and `submitAdditionalMetrics=false` stops the custom settings below.
- **Fabric, Quilt and NeoForge:** the shared config is `config/faststats/config.properties` in the
  game directory, with the same opt-out keys. The adapters report the built-in metrics (servers,
  players, Minecraft, loader and mod versions, online mode) plus the subset of the settings below
  that exists on those loaders — Bukkit-only settings such as spam, siege, storage mode and ban
  commands are not sent. On these loaders `bukkit_impl` reads `Fabric`, `Quilt` or `NeoForge`.

FastStats supplies the same built-in breakdowns as bStats (servers, players, versions, platform,
Java, OS), aggregated across loaders on the project page.

Custom metrics use the **same IDs** as the bStats charts below, declared as data sources in the
FastStats project settings with these types: boolean for every chart except `storage_mode`,
`pistons_only_work_in_claims`, `claim_tool`, `claim_inspect_tool`, `bukkit_impl` and
`build_version_format` (string), and `manual_delivery_delay` (number, seconds). The dashboard
only stores a custom metric whose data source exists, so each ID needs a matching data source.

## Charts based on GriefPrevention legacy

| Chart title | Chart ID | Meaning where useful |
| --- | --- | --- |
| Uses claims | `uses_claims` |  |
| Uses PvP | `uses_pvp` |  |
| Uses spam | `uses_spam` |  |
| Uses siege | `uses_siege` |  |
| Storage mode | `storage_mode` |  |
| Fire spreads | `fire_spreads` |  |
| Fire destroys | `fire_destroys` |  |
| Lock wooden doors | `lock_wooden_doors` |  |
| Lock fence gates | `lock_fence_gates` |  |
| Lock trapdoors | `lock_trapdoors` |  |
| Prevent buttons or switches | `prevent_buttons_switches` |  |
| Villager trading requires trust | `villager_trading_requires_trust` |  |
| Restore nature on expired survival claims | `survival_nature_restoration` |  |
| Block sky trees | `block_sky_trees` |  |
| Portals require build permission | `portals_require_build_permission` | Player-created portals are checked in worlds where claims apply. |
| Limit Tree Growth | `limit_tree_growth` |  |
| Pistons only work in claims | `pistons_only_work_in_claims` |  |
| Protect horses | `protect_horses` |  |
| Claim tool | `claim_tool` |  |
| Claim inspect tool | `claim_inspect_tool` |  |
| Creatures Trample Crops | `creatures_trample_crops` |  |
| Block surface creeper explosions | `block_surface_creeper_explosions` |  |
| Block surface other explosions | `block_surface_other_explosions` |  |
| Endermen move blocks | `endermen_move_blocks` |  |
| Ban spam offenders | `ban_spam_offenders` |  |
| Use custom ban command | `use_ban_command` |  |
| No PvP in player claims | `no_pvp_in_player_claims` |  |
| Protect pets in PvP worlds | `protect_pets_pvp` |  |
| Protect fresh spawns in PvP worlds | `protect_fresh_spawns_pvp` |  |
| Lock Death Drops in PvP worlds | `lock_death_drops_pvp` |  |
| Lock Death Drops in non-PvP worlds | `lock_death_drops_nonpvp` |  |
| Bukkit Implementation | `bukkit_impl` |  |
| Build version format | `build_version_format` | Uses the version string format in place of the legacy private-fork label. It does not identify forks or establish build provenance. |
| uses_claims_survival | `uses_claims_survival` |  |
| uses_claims_survival_req_claim | `uses_claims_survival_req_claim` |  |
| uses_claims_creative | `uses_claims_creative` |  |
| Prevent Theft | `prevent_theft` |  |
| Prevent Portals | `prevent_portals` | Whether non-player portal creation is blocked in claims. |
| Supply Player Manual | `supply_player_manual` |  |
| Manual Delivery Delay | `manual_delivery_delay` | Configured delay in seconds. |
| Uses Claimblock Economy | `uses_claimblock_economy` | Claim block trading is enabled and has a positive buy or sell price. |
| Silverfish Break Blocks | `silverfish_break_blocks` |  |
| Rabbits Eat Crops | `rabbits_eat_crops` |  |
| Zombies Break Doors | `zombies_break_doors` |  |
| Mob Projectiles Change Blocks | `mob_projectiles_change_blocks` |  |
| Protect Creatures | `protect_creatures` |  |
| Ender Pearls Require Access Trust | `ender_pearls_require_accesstrust` |  |
| Raid Triggers Require Build Trust | `raid_triggers_require_buildtrust` |  |
| Lectern Reading Requires Access Trust | `lectern_reading_requires_accesstrust` |  |
| Ravagers Break Blocks | `ravagers_break_blocks` |  |

## GP3D feature charts

| Chart title | Chart ID | Meaning where useful |
| --- | --- | --- |
| Allow 3D subdivisions | `allow_3d_subdivisions` |  |
| Allow 3D admin claims | `allow_3d_admin_claims` |  |
| Allow shaped claims | `allow_shaped_claims` |  |
| Allow shaped subdivisions | `allow_shaped_subdivisions` |  |
| Allow nested subdivisions | `allow_nested_subdivisions` |  |
| Claim selection sessions | `claim_selection_sessions` |  |
| Visualization glow | `visualization_glow` |  |
| AutoIgnoreClaims | `auto_ignore_claims` |  |
| Claim PvP toggle | `claim_pvp_toggle` |  |
| Subdivision PvP toggle | `subdivision_pvp_toggle` |  |
| PvP trust | `pvp_trust` |  |
| PvE trust | `pve_trust` |  |
| Signs require build trust | `signs_require_build_trust` |  |
| Vehicles require build trust | `vehicles_require_build_trust` |  |
| Protect brittle ice | `protect_brittle_ice` |  |
