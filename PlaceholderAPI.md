# PlaceholderAPI

The plugin registers the PlaceholderAPI identifier `dnp` when PlaceholderAPI is installed.

## Phase of a world

```
%dnp_pvp_status_current_world%    %dnp_pvp_status_world:<world>%
%dnp_phase_current_world%         %dnp_phase_world:<world>%
%dnp_time_left_current_world%     %dnp_time_left_world:<world>%
```

## Leaderboard

These placeholders show `-` when there is nothing to show or the leaderboard is turned off.

### Top players

```
%dnp_top_week_<N>_name%
%dnp_top_week_<N>_kills%
%dnp_top_all_<N>_name%
%dnp_top_all_<N>_kills%
```

Replace `<N>` with the position you want, a number from `1` to `10`. `week` is the current week and `all` is all time. For example, `%dnp_top_week_1_name%` is the best player of the week.

### Stats of the player who sees the text

```
%dnp_stats_kills%
%dnp_stats_deaths%
%dnp_stats_kills_week%
```

These show the numbers of whoever is looking at the text, so they work on scoreboards and tab lists. They do not work on a hologram that has no viewer.

### One world only

Add `_world:<world>` at the end of any leaderboard placeholder and replace `<world>` with the name of the world.

```
%dnp_top_week_<N>_name_world:<world>%
%dnp_stats_kills_world:<world>%
```

For example, `%dnp_top_week_1_name_world:world_nether%`.

### Example: hologram of the top 3 of the week

```
1. %dnp_top_week_1_name% - %dnp_top_week_1_kills% kills
2. %dnp_top_week_2_name% - %dnp_top_week_2_kills% kills
3. %dnp_top_week_3_name% - %dnp_top_week_3_kills% kills
```

Use a hologram plugin that reads PlaceholderAPI. To turn the leaderboard on or off, see [[Leaderboard]].
