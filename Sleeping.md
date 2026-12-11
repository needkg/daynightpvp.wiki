# Sleeping

For each world you choose whether sleeping makes the night pass, how many players must be asleep, whether players see how many are asleep, and whether the night passes quickly under a title instead of jumping to the morning at once.

These settings only apply to worlds that have a clock of their own. The Nether and worlds that follow another world are not affected. In the worlds that are affected, the plugin counts the sleeping players itself and uses `sleep.players-needed-percent` instead of the game rule `players_sleeping_percentage`.

## Settings

Set them in the `sleep` section of a profile or a world file, or in the [[Menu]].

| Setting | Default | What it does |
|---|---|---|
| `sleep.allowed` | `true` | When `false`, players can still lie in a bed and set their respawn point, but the night does not pass. They are told that sleep does not come. |
| `sleep.players-needed-percent` | `100` | The percentage of the players in the world who must be asleep for the night to pass, from `1` to `100`. For example, `50` means that half of the players must be asleep. Spectators are not counted. |
| `sleep.progress.chat` | `true` | Tells the players of the world how many players are asleep out of how many are needed. |
| `sleep.progress.action-bar` | `false` | Shows the same count above the hotbar, with a shorter text. |
| `sleep.animation.enabled` | `false` | When `true`, the night passes quickly in front of the players, under a title that shows the time of day, instead of jumping to the morning at once. |
| `sleep.animation.seconds` | `10` | How many real seconds the night takes to pass when the animation is on, from `1` to `120`. |
| `sleep.animation.clock-format` | `24h` | How the time of day is written in the title: `24h` shows `18:30` and `12h` shows `6:30 PM`. |

## Examples

Half of the players must be asleep, and the night passes in 15 seconds:

```yaml
sleep:
  players-needed-percent: 50
  animation:
    enabled: true
    seconds: 15
```

Sleeping does not make the night pass in this world, so PvP time cannot be skipped:

```yaml
sleep:
  allowed: false
```

## Good to know

- The animation works in any world that has a clock of its own, with or without the custom day length. When the night ends, the weather clears as it does when the game skips the night.
- The title uses the `notify.title.*` settings for its fade times and follows `notify.title.enabled`. With the title turned off, the night still passes quickly, but players see no title.
- The game may also show its own messages while players sleep, based on the game rule `players_sleeping_percentage`. If you see a count that disagrees with the one from the plugin, set that rule to the same percentage.
