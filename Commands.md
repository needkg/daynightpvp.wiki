# Commands

Settings are changed in the [[Menu]]. The commands below are for information, for temporary changes and for the leaderboard, and they also work from the console where noted.

| Command | Who can use it | What it does |
|---|---|---|
| `/dnp` | Administrators (`dnp.admin`) in the game | Opens the menu |
| `/dnp` | The console | Shows the help |
| `/dnp` | Other players who have `dnp.status` | Shows the status of the world they are in |
| `/dnp help` | Administrators and the console | Lists the commands |
| `/dnp status [world]` | Administrators and the console | Shows the phase, the combat state and the time left of every managed world, or of the world you name |
| `/dnp status` | Other players who have `dnp.status` | Shows the status of the world they are in; a world name typed after it is ignored |
| `/dnp reload` | Administrators and the console | Reads the configuration, profiles, worlds, ranks and language files again, and creates the default files that were deleted |
| `/dnp pvp <world> always\|never\|auto [duration]` | Administrators and the console | Forces combat on or off in one world, or gives the world back to its normal rule with `auto`. The duration is written like `30m`, `2h` or `1h30m`, from one minute to seven days; without one the change lasts until `auto` or a restart. Players of the world are told when it starts and ends. Worlds that follow another world's time keep their own rule |
| `/dnp why [player]` | Administrators in the game | Turns on or off a monitor that shows in your chat the reason why each hit between players was blocked. A player name shows only the hits of that player |
| `/dnp top [week\|all] [world]` | Administrators and players who have `dnp.top` | Shows the ten best players of the leaderboard, for this week or all time, in every world or in the world you name |
| `/dnp stats <player>` | Administrators and the console | Shows the kills and deaths of a player in each world and in total |
| `/dnp ranking reset <week\|all> [world] [confirm]` | Administrators and the console | Deletes the results of this week or of all time, in every world or in one. Without `confirm` it only explains what would be deleted |
| `/dnp ranking remove <player> [confirm]` | Administrators and the console | Deletes the results of a player and stops counting them, for example after cheating |
| `/dnp ranking restore <player>` | Administrators and the console | Counts a removed player again; the deleted results do not come back |

A player's status has one labelled line each for the phase, the combat state and the time left, and does not show world names. In a world that the plugin does not manage it says that the world has no day and night rule. A managed world that has no day and night of its own and follows no other world shows only the combat line.
