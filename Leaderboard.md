# Leaderboard

It is on by default and stores its results in SQLite, which needs no setup. To change the database or turn the leaderboard off, edit `config.yml` and type `/dnp reload`.

```yaml
ranking:
  enabled: true        # false turns the leaderboard off
  timezone: UTC        # decides when a week starts (Monday)
  retention-weeks: 12  # weekly results older than this are deleted
database:
  type: sqlite         # sqlite (the file data/dnp.db), mysql or mariadb
  host: localhost      # the next lines are used only by mysql and mariadb
  port: 3306
  name: daynightpvp
  user: root
  password: ""
  table-prefix: dnp_
```

- Only a player killing another player in a managed world counts, at any time of day. Falls, lava and mobs do not.
- The same killer killing the same player again within `ranking.repeat-kill-minutes` minutes (profile setting, default 10, `0` counts everything) counts neither as a kill nor as a death.
- Every result is stored with its world, so the leaderboard of one world and the one of all worlds both work.
- If the database cannot be reached, only the leaderboard stops; the rest of the plugin keeps working and the log says why.
- The SQLite and MySQL drivers come with Spigot and Paper, so nothing is downloaded.
- Administrators manage the results with `/dnp ranking reset`, `remove` and `restore` (see [[Commands]]). Deleting asks for confirmation: in the game you click the **Confirm** button, and in the console you type the word `confirm` at the end of the command.
- `/dnp top` shows the ten best players of this week. Type `all` for all time, the name of a world to see only that world, or the name of a player to see the kills and deaths of that player in each world and in total. Anyone who has `dnp.top` can use it.
- To show the results on a scoreboard, tab list or hologram, see [[PlaceholderAPI]].
