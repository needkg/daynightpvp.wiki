# PlaceholderAPI

The plugin registers the PlaceholderAPI identifier `dnp` when PlaceholderAPI is installed.

## Phase of a world

```
%dnp_pvp_status_current_world%    %dnp_pvp_status_world:<world>%
%dnp_phase_current_world%         %dnp_phase_world:<world>%
%dnp_time_left_current_world%     %dnp_time_left_world:<world>%
```

## Leaderboard

Leaderboard placeholders answer instantly and show `-` when there is nothing to show or the leaderboard is off. Add `_world:<world>` at the end of any of them to count one world only.

```
%dnp_top_week_1_name%    %dnp_top_week_1_kills%    (position 1 to 10; use all instead of week for all time)
%dnp_stats_kills%        %dnp_stats_deaths%        %dnp_stats_kills_week%
%dnp_top_all_1_kills_world:<world>%
```
