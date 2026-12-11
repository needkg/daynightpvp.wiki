# Getting Started

## Install

1. Download the plugin from [Spigot](https://www.spigotmc.org/resources/daynightpvp-dynamic-pvp-for-day-night.102250/) or [Modrinth](https://modrinth.com/plugin/daynightpvp). If you build it yourself, use `build/libs/DayNightPvP-<version>.jar`, never the `-plain.jar`.
2. Put the jar in the `plugins` folder and start the server. It needs Minecraft 26.1 or newer, Spigot or Paper, and Java 25.
3. The plugin creates its files in `plugins/DayNightPvP/`. See [[Configuration]] for what each one does.

If you used 1.x before, the old `config.yml` and `lang/` are moved to `backup-1.x/` on the first start. The settings are not converted, so read [[Upgrading from 1.x]].

## Manage your first world

1. In the game, type `/dnp` as an administrator (permission `dnp.admin`). The [[Menu]] opens.
2. Open **Worlds** and then **Add a world**, and pick the world. It starts with the profile `default`.
3. PvP now follows the clock of that world: it is allowed at night and blocked by day.

Players who are not administrators can type `/dnp` to see the phase, the combat state and the time left of the world they are in (permission `dnp.status`).

## Next steps

- Make days and nights last any time you want, change when the night starts, or choose the notifications in the [[Menu]], or read the matching entries in the [[Settings Reference]].
- Decide how sleeping works in your worlds: [[Sleeping]].
- Give perks to your VIPs: [[Tiers]].
- Add the Nether or another world without a clock: see "How worlds, profiles and tiers relate" in the [[Menu]].
