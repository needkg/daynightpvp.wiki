# Commands

Settings are changed in the [[Menu]]. The commands below are for information, for temporary changes and for the leaderboard, and they also work from the console where noted.

| Command | Who can use it | What it does |
|---|---|---|
| `/dnp` | Administrators (`dnp.admin`) in the game | Opens the menu |
| `/dnp` | The console | Shows the help |
| `/dnp` | Other players who have `dnp.status` | Shows the status of the world they are in |
| `/dnp help` | Administrators and the console | Lists the commands, one line each, showing only how to type them |
| `/dnp status [world]` | Administrators and the console | Shows the phase, the combat state and the time left of every managed world, or of the world you name |
| `/dnp status` | Other players who have `dnp.status` | Shows the status of the world they are in; a world name typed after it is ignored |
| `/dnp reload` | Administrators and the console | Reads the configuration, profiles, worlds, tiers and language files again, and creates the default files that were deleted |
| `/dnp pvp <world> always\|never\|auto [duration]` | Administrators and the console | Forces combat on or off in one world, or gives the world back to its normal rule with `auto`. The duration is written like `30m`, `2h` or `1h30m`, from one minute to seven days; without one the change lasts until `auto` or a restart. Players of the world are told when it starts and ends. Worlds that follow another world's time keep their own rule |
| `/dnp why [player]` | Administrators in the game | Turns on or off a monitor that shows in your chat the reason why each hit between players was blocked or allowed. A player name shows only the hits of that player. See [The hit monitor](#the-hit-monitor) |
| `/dnp top [week\|all] [world]` | Administrators and players who have `dnp.top` | Shows the ten best players of the leaderboard, for this week or all time, in every world or in the world you name |
| `/dnp top <player>` | Administrators and players who have `dnp.top` | Shows the kills and deaths of a player in each world and in total. A single word that is not `week`, `all` or the name of a managed world is read as a player |
| `/dnp ranking reset <week\|all> [world]` | Administrators and the console | Deletes the results of this week or of all time, in every world or in one. It first explains what would be deleted and asks you to confirm (see below) |
| `/dnp ranking remove <player>` | Administrators and the console | Deletes the results of a player and stops counting them, for example after cheating. It asks you to confirm first (see below) |
| `/dnp ranking restore <player>` | Administrators and the console | Counts a removed player again; the deleted results do not come back |

Deleting results cannot be undone, so `ranking reset` and `ranking remove` ask you to confirm. In the game the warning ends with a green **Confirm** button: click it to run the command. In the console, type the same command again with the word `confirm` at the end, for example `/dnp ranking reset week confirm`. If you leave out a required word, such as the player's name, the plugin explains only the command you typed.

A player's status has one labelled line each for the phase, the combat state and the time left, and does not show world names. In a world that the plugin does not manage it says that the world has no day and night rule. A managed world that has no day and night of its own and follows no other world shows only the combat line.

## The hit monitor

`/dnp why` tells you, in your chat, what decided each hit between two players. It stays on until you type the command again, and it turns off by itself when you leave the server. Nothing is shown to the players.

| Result | Reason shown |
|---|---|
| Blocked | The attacker or the target is immune (`dnp.immune`), the target is protected as a newcomer or after respawning, combat is only allowed at night or is turned off in the world, or one of them is inside land protected by GriefPrevention |
| Blocked by another plugin | WorldGuard when a region's `pvp` flag is set to deny at that place; GriefPrevention when the hit is inside protected land (the plugin cannot be sure, so this is its best guess); otherwise the message says that another plugin blocked it and that it could not be identified |
| Allowed | The attacker has `dnp.bypass`, the WorldGuard flag `allow-pvp-on-day` is turned on for both players, or combat is allowed in the world (at night, or always) |
| Allowed by another plugin | The plugin blocked the hit, or another plugin had cancelled it, and a different plugin allowed it afterwards. The plugin that did it cannot be identified, so check the arena and duel plugins of the server |

A repeated hit between the same two players for the same reason is not shown again right away, so a long fight does not fill your chat. Hits in worlds that the plugin does not manage are not shown.
