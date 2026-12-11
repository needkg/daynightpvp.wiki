# Upgrading from 1.x

2.0 is a rewrite for Minecraft 26.1 and newer, on Spigot and Paper with Java 25. The 1.x configuration is not converted: on the first start the old `config.yml` and `lang/` are moved to `backup-1.x/` and 2.0 creates its own files, so copy your settings over by hand. For earlier Minecraft versions or Java before 25, stay on 1.x: see [[Documentation for 1.x|Legacy-1.x]].

## Settings renamed from 1.x
| 1.x (`worlds.<world>.`) | 2.0 |
|---|---|
| `automatic-pvp.enabled` | `pvp.mode` (`cycle`, or `always` when it was `false`) |
| `automatic-pvp.day-end` | `time.night-starts-at` |
| `day-night-duration.enabled` / `day-duration` / `night-duration` | `time.custom-cycle.enabled` / `day-seconds` / `night-seconds` |
| `pvp-settings.keep-inventory-when-killed-by-player` | `pvp.keep.*` (`true` is 100 on `hotbar`, `inventory`, `armor` and `offhand`) |
| `boss-bar.time-remaining` | `notify.boss-bar.enabled` |
| `automatic-difficulty.*` | `difficulty.*` |
| `notify-players.chat.day-night-starts` / `hit-another-player-during-day` | `notify.chat.phase-change` / `notify.chat.pvp-blocked` |
| `notify-players.title.*` | `notify.title.*` (now in seconds, not ticks: 20 ticks become `1`) |
| `notify-players.sound.enabled` | `notify.sound.enabled` |
| `notify-players.sound.{day,night}.sound` / `.volume` | `notify.sound.{day,night}.name` / `.volume` (a registry key, see [[Sounds]]) |
| `vault.lose-money-on-death.*` | `death-penalty.*` (`killer-reward-money` is now `killer-gets-money`) |
| `grief-prevention.pvp-in-land` | `protection.allow-pvp-in-claims` (same meaning: `false` protects claims at night) |

New in 2.0: `time.follow-world`, `protection.newbie-seconds`, `protection.respawn-seconds`, `notify.countdown.*`, `notify.boss-bar.*`, `notify.sound.{day,night}.pitch`. Language files are nested by context (`phase.day.chat`, `commands.help.title`, ...), so customized 1.x messages must be copied by hand.

